In the [article about by\_format][article-by\_format] we saw that it's easy to
handle cases where you are able to provide an *example* of how the line is
expected to be. We also saw that you have some aces in the sleeve if you want
to manage escaped and quoted text.

Most of the times, anyway, you will probably be expecting to have a single
separator, which possibly can be specified either as a fixed string or as a
regular expression. You might also have additional needs:

- you might not know in advance how many parts there will be, maybe just
  knowing some lower or upper bound;
- you might be looking for an array, not a hash of key-value pairs.

In this case, [by\_value\_separator][by\_value\_separator] is probably the
right function for you. Before you go on, anyway, a caveat: this function
relies upon regular expression construct `(?{...})`, which had a difficult life
through different perl releases. If you would rather avoid it... look
elsewhere! On the other hand, in fairly recent perl versions this has been
stabilyzed and exited the experimental status, so it should be pretty fine to
use it.

### Let's Just Start

We will start from the same example as in the [article about
`by_format`][article-by\_format]:

```
Foo Bar:Via Baz, 10:+39 348 1234567,,:foo@example.com:
John Doe::1234,456,7890::http://www.example.com
```

If you just want to work with arrays, you can do like this
[example][example-valsep-00]:

```perl
#!/usr/bin/env perl
# vim: sts=3 ts=3 sw=3 et ai :
use strict;
use warnings;
use Data::Dumper; $Data::Dumper::Indent = 1;
use Data::Tubes qw< pipeline >;

my $input = <<'END';
Foo Bar:Via Baz, 10:+39 348 1234567,,:foo@example.com:
John Doe::1234,456,7890::http://www.example.com
END

pipeline(
   'Source::open_file',
   'Reader::by_line',
   ['Parser::by_value_separator => ':' ],
   sub {
      $_[0]{rendered} = Dumper($_[0]{structured});
      return $_[0];
   },
   'Writer::to_files',
   {tap => 'sink'},
)->(\$input);
```

This is what we get back:

```
shell$ ./valsep-00
$VAR1 = [
  'Foo Bar',
  'Via Baz, 10',
  '+39 348 1234567,,',
  'foo@example.com',
  ''
];
$VAR1 = [
  'John Doe',
  '',
  '1234,456,7890',
  '',
  'http',
  '//www.example.com'
];
```

We can notice that there is no "sub-parsing" of the phone numbers, which might
be something we want actually, depending on what we want to do later with the
data. Also, and this is worse, the colon after `http` was split! We can use the
same escaping mechanisms as in [by\_format][article-by\_format] though, like in
the following [example][example-valsep-01]:


```perl
#!/usr/bin/env perl
# vim: sts=3 ts=3 sw=3 et ai :
use strict;
use warnings;
use Data::Dumper; $Data::Dumper::Indent = 1;
use Data::Tubes qw< pipeline >;

my $input = <<'END';
Foo Bar:Via Baz, 10:+39 348 1234567,,:foo@example.com:
John Doe::1234,456,7890::http\://www.example.com
END

pipeline(
   'Source::open_file',
   'Reader::by_line',
   ['Parser::by_value_separator => ':' ],
   sub {
      $_[0]{rendered} = Dumper($_[0]{structured});
      return $_[0];
   },
   'Writer::to_files',
   {tap => 'sink'},
)->(\$input);
```

This is what we get back:

```
shell$ ./valsep-01
$VAR1 = [
  'Foo Bar',
  'Via Baz, 10',
  '+39 348 1234567,,',
  'foo@example.com',
  ''
];
$VAR1 = [
  'John Doe',
  '',
  '1234,456,7890',
  '',
  'http://www.example.com'
];
```

It does not seem like we gained too much, but first of all we're getting an
(anonymous) array back, secondly there is virtually no bound on the number of
fields. Which might be exactly what you need in your program.

### Associating Keys

If you don't want to receive an array back, but prefer key/value pairs, you can
provide a `keys` parameter holding the... *keys*, like in the
[example][example-valsep-02] below:

```perl
#!/usr/bin/env perl
# vim: sts=3 ts=3 sw=3 et ai :
use strict;
use warnings;
use Data::Dumper;
$Data::Dumper::Indent = 1;
use Data::Tubes qw< pipeline >;

my $input = <<'END';
Foo Bar:Via Baz, 10:+39 348 1234567,,:foo@example.com:
John Doe::1234,456,7890::http\://www.example.com
END

pipeline(
   'Source::open_file',
   'Reader::by_line',
   [
      'Parser::by_value_separator' => ':',
      value                        => 'escaped',
      keys => [qw< name address phones email website >]
   ],
   sub {
      $_[0]{rendered} = Dumper($_[0]{structured});
      return $_[0];
   },
   'Writer::to_files',
   {tap => 'sink'},
)->(\$input);
```

This results in something like this:

```
shell$ ./valsep-02
$VAR1 = {
  'email' => 'foo@example.com',
  'website' => '',
  'address' => 'Via Baz, 10',
  'phones' => '+39 348 1234567,,',
  'name' => 'Foo Bar'
};
$VAR1 = {
  'address' => '',
  'website' => 'http://www.example.com',
  'email' => '',
  'name' => 'John Doe',
  'phones' => '1234,456,7890'
};
```

When we provide a list of keys, though, we somehow lose the possibility to get
more or less elements from an input record. Or do we?

### Take N, Leave M

It turns out that you can be somehow liberal about the number of elements even
when you provide keys. In particular, you can either accept to get less
elements than anticipated (in which case some keys will be associated to
`undef`), or more (that will be tossed away). This is explained in the
following [example][example-sepval-03]:

```perl
#!/usr/bin/env perl
# vim: sts=3 ts=3 sw=3 et ai :
use strict;
use warnings;
use Data::Dumper;
$Data::Dumper::Indent = 1;
use Data::Tubes qw< pipeline >;

my $input = <<'END';
Foo Bar:Via Baz, 10:+39 348 1234567,,:foo@example.com
John Doe::1234,456,7890::http\://www.example.com:these:are:ignored
END

pipeline(
   'Source::open_file',
   'Reader::by_line',
   [
      'Parser::by_value_separator' => ':',
      value                        => 'escaped',
      keys => [qw< name address phones email website >],
      allow_missing => 1,
      allow_surplus => 10,
   ],
   sub {
      $_[0]{rendered} = Dumper($_[0]{structured});
      return $_[0];
   },
   'Writer::to_files',
   {tap => 'sink'},
)->(\$input);
```

As we can see, the first line is missing the separator between the email and
the website, while the last line contains three elements more than we need.
Thanks to `allow_missing` and `allow_surplus`, though, these differences are
negligible:

```
shell$ ./valsep-03
$VAR1 = {
  'website' => undef,
  'name' => 'Foo Bar',
  'email' => 'foo@example.com',
  'phones' => '+39 348 1234567,,',
  'address' => 'Via Baz, 10'
};
$VAR1 = {
  'website' => 'http://www.example.com',
  'name' => 'John Doe',
  'email' => '',
  'phones' => '1234,456,7890',
  'address' => ''
};
```

### Conclusions?

To draw some conclusions, [by\_value\_separator][] comes handy when you want to
parse inputs based on a separator and possibly getting a variable-length array
back. Other situations are probably better covered by alternatives, but you're
still allowed to fall in love!



[article-by\_format]: Parsing-by_format
[by\_value\_separator]: https://metacpan.org/pod/Data::Tubes::Plugin::Parser#by_value_separator
[example-valsep-00]: examples/valsep-00
[example-valsep-01]: examples/valsep-01
[example-valsep-02]: examples/valsep-02
[example-valsep-03]: examples/valsep-03
