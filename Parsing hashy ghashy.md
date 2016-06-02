If you're lucky, your input data will have some kind of reasonable
structure that allows you to easily parse it. Sometimes this *reasonable
structure* comes dressed as data that resembles a sequence of key-value
pairs, or what we call *hashy*.

[Data::Tubes::Plugin::Parser] has two functions to deal with this kind of
lucky input data: [hashy][] and [ghashy][], where the *g* in the latter
stands for *generalized*. As a quick rule of thumb, first try to see if
the former suits your need and use it if possible, otherwise take a look
at the latter.

### `hashy`

The first tool to parse *hashy* data is [hashy][]. It puts some
(reasonable) restrictions on the input data, but it should come handy in
many situations. Let's take a look.

First of all, the model of the input data is the following:

- parts to be parsed are key-value pairs called *chunks*;
- chunks are separated by a *single character* called `chunks_separator`;
- in each chunk, the *key* and the *value* are separated by a *single
  character* called `key_value_separator`;
- one of the chunks might miss the `key_value_separator`, in which case a
  `default_key` will be assumed;
- no two chunks can eventually lead to the same *key*.

Some examples to fix ideas, assuming that `chunks_separator` is a space
character, `key_value_separator` is the equal sign and `default_key` is
not set, defaulting to the empty string

- the following lines are valid:

    ```
    whatever what=ever hey=you
    foo bar=baz
    one=1 two=2 three=3
    ```

- the following line is invalid because chunks are separated by more
  than one single `chunks_separator`

    ```
    whatever   what=ever  hey=you
    ```

- the following lines are invalid because the same key is specified
  multiple times (in the first case, remember that the empty string is the
  default key, so value `whatever` is associated to it as well as value
  `ever`):

    ```
    whatever =ever
    foo=bar foo=baz
    ```

If you think that your inputs will (or will have to) comply, it's easy to
use [hashy][], as in the following [example][examples-hashy-00]:

```perl
#!/usr/bin/env perl
# vim: sts=3 ts=3 sw=3 et ai :
use strict;
use warnings;
use Data::Dumper;
$Data::Dumper::Indent = 1;
use Data::Tubes qw< pipeline >;
use Try::Tiny;

my $input = <<'END';
whatever what=ever hey=you
foo bar=baz
one=1 two=2 three=3
END

pipeline(
   'Source::iterate_files',
   'Reader::by_line',
   'Parser::hashy',
   sub { $_[0]{rendered} = Dumper($_[0]{structured}); return shift },
   'Writer::to_files',
   {tap => 'sink'},
)->([\$input]);
```

The output is easily computed:

```
shell$ ./hashy-00
$VAR1 = {
  'hey' => 'you',
  '' => 'whatever',
  'what' => 'ever'
};
$VAR1 = {
  '' => 'foo',
  'bar' => 'baz'
};
$VAR1 = {
  'two' => '2',
  'one' => '1',
  'three' => '3'
};
```

One additional feature you might want to exploit is `defaults`, which
allows you to set some default values for things that might appear in the
input records or not, like in the following [example][examples-hashy-01]:

```perl
#!/usr/bin/env perl
# vim: sts=3 ts=3 sw=3 et ai :
use strict;
use warnings;
use Data::Dumper;
$Data::Dumper::Indent = 1;
use Data::Tubes qw< pipeline >;
use Try::Tiny;

my $input = <<'END';
whatever what=ever hey=you
foo bar=baz
one=1 two=2 three=3
END

pipeline(
   'Source::iterate_files',
   'Reader::by_line',
   ['Parser::hashy', defaults => { what => 'Aloha World!' }],
   sub { $_[0]{rendered} = Dumper($_[0]{structured}); return shift },
   'Writer::to_files',
   {tap => 'sink'},
)->([\$input]);
```

In the output, you can note that string `Aloha World!` is set for key
`what` in all records except the first one, that comes with its own value
for that key:

```
shell$ ./hashy-01
$VAR1 = {
  '' => 'whatever',
  'what' => 'ever',
  'hey' => 'you'
};
$VAR1 = {
  'what' => 'Aloha World!',
  '' => 'foo',
  'bar' => 'baz'
};
$VAR1 = {
  'two' => '2',
  'one' => '1',
  'what' => 'Aloha World!',
  'three' => '3'
};
```


### `ghashy`

If [hashy][] is a bit too strict for you, [ghashy][] migth come in help. It is
intended as a completely DWIM evolution that allows you to sacrifice exactness
for real guessing on the code side, thus opening a plethora of occasions for
shooting either of your feet. It can actually come handy, though.

The model is more or less an extension ofthat for [hashy][], only without
restrictions like one-character separators and additional goodies for
describing your input and avoid the shooting above:

- the string is considered a sequence of *chunks*, optionally marked at the
  beginning by an `open` sequence, and at the end by a `close` sequence;
- chunks are separated by a `chunk_separator`
- each chunk can be either a *stand-alone value* or a *key-value pair*, much
  like [hashy][];
- in a chunk with a key-value pair, the *key* is separated from the *value* by
  a `key_value_separator`
- there are options that let you define what a valid *key* and a valid *value*
  look like
- there are additional options that let you transform both the *key* and the
  *value* (independently) before they are used to populate the parsed hash.

And, much like [hashy][], you have `defaults` to set keys that you wouldn't
otherwise get from the input data.

That's a lot of options! Let's start using them...

#### Emulate `hashy`

If we want to *just* replicate what [hashy][] does, we can do something like
this (see [full example][examples-ghashy-00] too):

```perl
#!/usr/bin/env perl
# vim: sts=3 ts=3 sw=3 et ai :
use strict;
use warnings;
use Data::Dumper;
$Data::Dumper::Indent = 1;
use Data::Tubes qw< pipeline >;
use Try::Tiny;

my $input = <<'END';
whatever what=ever hey=you
foo bar=baz
one=1 two=2 three=3
END

pipeline(
   'Source::iterate_files',
   'Reader::by_line',
   [
      'Parser::ghashy',
      default_key => 'aloha',
      defaults    => {what => 'Hello World!'},

      chunks_separator    => qr{[ ]},
      key_value_separator => qr{=},

      key   => qr{[^= ]*},
      value => qr{[^= ]*},
   ],
   sub { $_[0]{rendered} = Dumper($_[0]{structured}); return shift },
   'Writer::to_files',
   {tap => 'sink'},
)->([\$input]);
```

The output is as you would expect:

```perl
shell$ ./ghashy-00
$VAR1 = {
  'aloha' => 'whatever',
  'hey' => 'you',
  'what' => 'ever'
};
$VAR1 = {
  'bar' => 'baz',
  'what' => 'Hello World!',
  'aloha' => 'foo'
};
$VAR1 = {
  'two' => '2',
  'one' => '1',
  'three' => '3',
  'what' => 'Hello World!'
};
```

Some remarks:

- instead of providing a single character for the separators, we are providing
  regular expressions for matching those characters instead, not too big a
  change;
- we're expressely stating that neither *keys* nor *values* can contain those
  two separators, via options `key` and `value`.

The last bullet also exposes another restriction from [hashy][]: your keys and
values cannot contain the separator characters. Many times this applies - e.g.
if you're in control of the data and you were able to select *out-of-band*
characters to serve as separators. Sometimes you're not so lucky, so... read
on!


#### Generalized Separators

One first move that we can do is to generalize our separators, e.g. by getting
rid of spacing characters (they might be there for clarity). We will suppose
that our input *chunks* are separated by a comma in the following
[example][examples-ghashy-02]:

```perl
#!/usr/bin/env perl
# vim: sts=3 ts=3 sw=3 et ai :
use strict;
use warnings;
use Data::Dumper;
$Data::Dumper::Indent = 1;
use Data::Tubes qw< pipeline >;
use Try::Tiny;

my $input = <<'END';
whatever ,  what = ever,   hey = you
foo, bar = baz
one= 1,    two = 2  ,  three =3
END

pipeline(
   'Source::iterate_files',
   'Reader::by_line',
   [
      'Parser::ghashy',
      default_key => 'aloha',
      defaults    => {what => 'Hello World!'},

      chunks_separator    => qr{\s*,\s*},
      key_value_separator => qr{\s*=\s*},

      key   => qr{[^=,\s]+},
      value => qr{[^=,\s]+},
   ],
   sub { $_[0]{rendered} = Dumper($_[0]{structured}); return shift },
   'Writer::to_files',
   {tap => 'sink'},
)->([\$input]);
```

Note that our inputs now have commas as separators. This will mean that our
keys and values will be trimmed from now on:

```
shell$ ./ghashy-02
$VAR1 = {
  'what' => 'ever',
  'aloha' => 'whatever',
  'hey' => 'you'
};
$VAR1 = {
  'bar' => 'baz',
  'what' => 'Hello World!',
  'aloha' => 'foo'
};
$VAR1 = {
  'three' => '3',
  'what' => 'Hello World!',
  'two' => '2',
  'one' => '1'
};
```


#### Generalized Keys and Values

*But wait! I read the previous section hoping to solve the real problem... how
on earth can I have a comma, or an equal sign, or a spacing character
**inside** my keys or values?*

On the one hand, you should already know the answer... just make `key` and
`value` complicated enough, they're there for this reason!

On the other hand, what's the value of a toolkit if you have to turn screws
with bare hands? This is where `key_admitted` and `value_admitted` come handy,
because they allow you to jump to the following model for either one
(independently, although they work in the same way):

- you can quote your *key* (or *value*) with in single quotes, in which case
  whatever comes from the initial quotation mark up to the following one is
  taken. It can contain whatever, except of course a single quote!
- You can quote your *key* (or *value*) with double quotes. In this case,
  whatever comes after the first double quote can be a character representing
  itself (except for the backslash and the double quote character), or an
  escaped sequence using the backslash. In short terms, whatever you would
  consider a double quoted string with escaping facilities in Perl;
- as a last alternative, you can provide `key_admitted` (or `value_admitted`)
  as a list of characters that you consider *good to find*. Whatever else MUST
  be escaped with a backslash.

So, you can have equal signs and space characters at will in your keys and
values, like in the following [example][examples-ghashy-03]:

```perl
#!/usr/bin/env perl
# vim: sts=3 ts=3 sw=3 et ai :
use strict;
use warnings;
use Data::Dumper;
$Data::Dumper::Indent = 1;
use Data::Tubes qw< pipeline >;
use Try::Tiny;

my $input = <<'END';
\ w\ \=\ hat\ \\ever\  ,  what = ' spaces everyone! ',   hey = " , ' = and \" too!"
foo, bar = baz
one= 1,    two = 2  ,  three =3
END

pipeline(
   'Source::iterate_files',
   'Reader::by_line',
   [
      'Parser::ghashy',
      default_key => 'aloha',
      defaults    => {what => 'Hello World!'},

      chunks_separator    => qr{\s*,\s*},
      key_value_separator => qr{\s*=\s*},

      key_admitted        => qr{[\w]}, # everything else quoted/escaped
      value_admitted      => qr{[\w]}, # everything else quoted/escaped
   ],
   sub { $_[0]{rendered} = Dumper($_[0]{structured}); return shift },
   'Writer::to_files',
   {tap => 'sink'},
)->([\$input]);
```

Note how the input is much more complicated now, with all escape sequences and
quoted strings. Here's the output:

```
shell$ ./ghashy-03
$VAR1 = {
  'what' => ' spaces everyone! ',
  'hey' => ' , \' = and " too!',
  'aloha' => ' w = hat \\ever '
};
$VAR1 = {
  'aloha' => 'foo',
  'bar' => 'baz',
  'what' => 'Hello World!'
};
$VAR1 = {
  'what' => 'Hello World!',
  'one' => '1',
  'two' => '2',
  'three' => '3'
};
```

#### Wait! Where Are My Quotes?!?

By default, [ghashy][] tries to be as *do what I mean* as possible, which means
it will try to:

- remove quotes from your keys and values, and
- replace escape sequences with the appropriate character.

This means that:

- single-quoted strings will be preserved as-is, except the two surrounding
  quotes will be stripped away;
- double-quotes strings will have the initial and final quoting characters
  removed, then the rest of the string undergoes through unescaping (removal of
  backslashes where due)
- unquoted strings undergo through unescaping (removal of backslashes where
  due).

With *removal of backslashes where due* we mean that when a backslash is hit,
the backslash is removed and the following character is preserved whatever it
is and not analyzed (so, it might be a backslash itself, but this would be
preserved as you expect).

If you *don't* want this magic to happen, you can override options
`key_decoder` and `value_decoder` with your own decoding functions, which might
be as simple as passing their input to the output, like we set in the
following [example][examples-ghashy-04]:

```perl
#!/usr/bin/env perl
# vim: sts=3 ts=3 sw=3 et ai :
use strict;
use warnings;
use Data::Dumper;
$Data::Dumper::Indent = 1;
use Data::Tubes qw< pipeline >;
use Try::Tiny;

my $input = <<'END';
\ w\ \=\ hat\ \\ever\  ,  what = ' spaces everyone! ',   hey = " , ' = and \" too!"
foo, bar = baz
one= 1,    two = 2  ,  three =3
END

pipeline(
   'Source::iterate_files',
   'Reader::by_line',
   [
      'Parser::ghashy',
      default_key => 'aloha',
      defaults    => {what => 'Hello World!'},

      chunks_separator    => qr{\s*,\s*},
      key_value_separator => qr{\s*=\s*},

      key_admitted        => qr{[\w]}, # everything else quoted/escaped
      value_admitted      => qr{[\w]}, # everything else quoted/escaped

      key_decoder         => sub { return shift },
      value_decoder       => sub { return shift },
   ],
   sub { $_[0]{rendered} = Dumper($_[0]{structured}); return shift },
   'Writer::to_files',
   {tap => 'sink'},
)->([\$input]);
```

Of course, if you set some other esotic rules for `key` and/or `value`, you
might also want to put something a bit more sophisticated here. It's up to you!
In the meantime, let's look at the output:

```
shell$ ./ghashy-04
$VAR1 = {
  'hey' => '" , \' = and \\" too!"',
  'what' => '\' spaces everyone! \'',
  'aloha' => '\\ w\\ \\=\\ hat\\ \\\\ever\\ '
};
$VAR1 = {
  'what' => 'Hello World!',
  'aloha' => 'foo',
  'bar' => 'baz'
};
$VAR1 = {
  'what' => 'Hello World!',
  'two' => '2',
  'one' => '1',
  'three' => '3'
};
```

Now... that's something complicated! Note that quotes and escape characters
were preserved in all places... is this really what you were after?!?

#### What If I Don't Set Anything?

So you would like for the *default package*, uh? Nice choice, very quick to
implement and so very *prototype-friendly*, but something you might want to
revisit at a second read!

By default, this is what happens (more or less):

- `chunks_separator` is set to `qr{(?mxs: \s* [\s,;\|/] \s*)}`, which means
  that it will eat up spaces before and after a single-character separator,
  that can itself be a spacing character, a comma, semicolon, pipe character or
  a forward slash (note: *any* of them, even *every* of them in the same input
  line/string);
- `key_value_separator` is set to `qr{(?mxs: \s* [:=] \s*)}`, which means that
  all spaces are eaten up (again) and that either the colon or the equal sign
  can act as separators (even both of them in the same line!);
- `key_admitted` and `value_admitted` are set to `qr{[^\\'":=\s,;\|/]}`, i.e.
  whatever cannot be mistaken for a separator. This also means that quoted
  strings are handled as described in the previous section (note that both
  quote characters are in the reversed character class too);
- `key_decoder` and `value_decoder` are set to a sub reference that will do the
  unquoting/unescaping action described in the previous section.

So... as weird as it can appear, the following [example][examples-ghashy-01]
works!

```perl
#!/usr/bin/env perl
# vim: sts=3 ts=3 sw=3 et ai :
use strict;
use warnings;
use Data::Dumper;
$Data::Dumper::Indent = 1;
use Data::Tubes qw< pipeline >;
use Try::Tiny;

my $input = <<'END';
'  whatever  '    what = ever , hey: you
foo bar= "baz = 3"
one = 1   |   two:'2 + 1 = 3'/three = \ 3\ plus\ 1\ \=\ 4\ 
END

pipeline(
   'Source::iterate_files',
   'Reader::by_line',
   'Parser::ghashy',
   sub { $_[0]{rendered} = Dumper($_[0]{structured}); return shift },
   'Writer::to_files',
   {tap => 'sink'},
)->([\$input]);
```

Output:

```
shell$ ./ghashy-01
$VAR1 = {
  'hey' => 'you',
  'what' => 'ever',
  '' => '  whatever  '
};
$VAR1 = {
  'bar' => 'baz = 3',
  '' => 'foo'
};
$VAR1 = {
  'three' => ' 3 plus 1 = 4 ',
  'two' => '2 + 1 = 3',
  'one' => '1'
};
```

I tend to classify this *on the weird side*, but admittedly the input is weird
as well!

### Final Remarks

If you have good control over the inputs (e.g. you also control the data
source), you should try to use [hashy][]: it's sufficiently limited in scope
and precise to avoid you trouble in the medium-long run, while also being
reasonably efficient (it leverages C<split>).

On the other hand, if [hashy][] is too strict for your inputs, but you are
still confident that these inputs will stay stable in time, you can give
[ghashy][] as shot. When used in the right way, it can be both powerful and
safe; it's only that it implies using a lot of regular expressions, and we all
know how easy it can be to get them wrong. Caveat emptor.

Another interesting use case for [ghashy][] is when you need to whip up
something very quickly. Its out-of-the-box flexibility probably requires you to
configure absolutely nothing to get the job done. For anything that requires
being run unsupervised on a big input, though, I'd suggest re-reading very
carefully what you're coding and possibly substitute the default [ghashy][]
with something safer (even a stricter [ghashy][] configuration).


[Data::Tubes::Plugin::Parser]: https://metacpan.org/pod/Data::Tubes::Plugin::Parser
[hashy]: https://metacpan.org/pod/Data::Tubes::Plugin::Parser#hashy
[ghashy]: https://metacpan.org/pod/Data::Tubes::Plugin::Parser#ghashy
[examples-hashy-00]: examples/hashy-00
[examples-hashy-01]: examples/hashy-01
[examples-ghashy-00]: examples/ghashy-00
[examples-ghashy-01]: examples/ghashy-01
[examples-ghashy-02]: examples/ghashy-02
[examples-ghashy-03]: examples/ghashy-03
[examples-ghashy-04]: examples/ghashy-04
