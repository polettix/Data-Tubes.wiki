One of the aims of `Data::Tubes` is to provide a toolset that, in the
author's wildest dreams, might be used by people with little to no
knowledge of Perl. Hence, instead of requiring to know all the details
about how to open a file, iterate through it, etc. etc., you just take a
look at the toolset.

One of the most challenging parts is how to parse the inputs. Depending
on what you have to read, different strategies might apply. Here we will
explore one of the simplest, i.e. when you can describe your inputs with
some kind of "format".

### What's a Format Anyway?

Every time you have data that fits in some *columns* it is almost surely
eligible to be handled with a format. What's a *format*, you might ask?
It's a sequence like this:

```
<key1><separator1><key2><separator2>...<keyn>
```

i.e. a sequence of some *keys*, interlaced with a sequence of
*separators*. All *keys* MUST be different from one another and composed
of word-characters only; all separators can be whatever sequence of
*non-word* characters. For example, the following is an example of a
valid `format`, in which we are using two different separators (the
colon and the comma, in specific positions):

```
name:address:mobile,fixed,fax:email:website
```

The following records apply to the format above:

```
Foo Bar:Via Baz, 10:+39 348 1234567,,:foo@example.com:
John Doe::1234,456,7890::http://www.example.com
```

As you can see, the last entry includes a semicolon in the website, but
this appears *after* the last separator so it's fine to have it there.


### What's in for Me?

If you happen to have a format, [by\_format][] is the tool for you.
Let's see it at work in an [example][example-format-00]:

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
   ['Parser::by_format' => 'name:address:mobile,fixed,fax:email:website' ],
   sub {
      $_[0]{rendered} = Dumper($_[0]{structured});
      return $_[0];
   },
   'Writer::to_files',
   {tap => 'sink'},
)->(\$input);
```

The rendering is a simple wrapper around [Data::Dumper][], just to show
you what's going on:

```
shell$ ./format-00 
$VAR1 = {
  'name' => 'Foo Bar',
  'website' => '',
  'email' => 'foo@example.com',
  'mobile' => '+39 348 1234567',
  'address' => 'Via Baz, 10',
  'fax' => '',
  'fixed' => ''
};
$VAR1 = {
  'name' => 'John Doe',
  'website' => 'http://www.example.com',
  'fixed' => '456',
  'fax' => '7890',
  'address' => '',
  'mobile' => '1234',
  'email' => ''
};
```

### *Any* Separator?

As long as a separator is composed of a sequence of *non-word
characters*, it is considered a valid separator. In this context,
*non-word character* means *anything that a Perl regular expression
would not consider a word character*, alias `\W`.

The other implicit constraint in a *format* is that the format is
provided as a single string carrying both the name of the extracted keys
*and* the separators. So, you can only work with fixed separators, and
you cannot pass regular expressions for them.

### Trimming

When your input comes from some machine-generated data, it's not
difficult to have something that is already *well-formatted*. As humans,
though, we like to see things clearly, and we might want to add some
spacing here and there just to understand things better.

As of release 0.730 - which is still not be out yet! - you can get rid
of leading and trailing whitespaces by using option `trim`. Hence, the
following [example][example-format-01] gives the equivalent output of
the one provided before, even though the input is different because of
added spacing:

```perl
#!/usr/bin/env perl
# vim: sts=3 ts=3 sw=3 et ai :
use strict;
use warnings;
use Data::Dumper;
$Data::Dumper::Indent = 1;
use Data::Tubes qw< pipeline >;

my $input = <<'END';
Foo Bar  :Via Baz, 10:+39 348 1234567,   ,    :foo@example.com:
John Doe :           :1234           ,456,7890::http://www.example.com
END

pipeline(
   'Source::open_file',
   'Reader::by_line',
   [
      'Parser::by_format' => 'name:address:mobile,fixed,fax:email:website',
      trim                => 1
   ],
   sub {
      $_[0]{rendered} = Dumper($_[0]{structured});
      return $_[0];
   },
   'Writer::to_files',
   {tap => 'sink'},
)->(\$input);
```

The output is *equivalent* because [Data::Dumper][] does not provide a
specific ordering in the serialization of hashes; here's the output from
one run:

```
shell$ ./format-01 
$VAR1 = {
  'fixed' => '',
  'name' => 'Foo Bar',
  'website' => '',
  'address' => 'Via Baz, 10',
  'email' => 'foo@example.com',
  'mobile' => '+39 348 1234567',
  'fax' => ''
};
$VAR1 = {
  'name' => 'John Doe',
  'fixed' => '456',
  'website' => 'http://www.example.com',
  'address' => '',
  'email' => '',
  'mobile' => '1234',
  'fax' => '7890'
};
```

If you have a previous version of `Data::Tubes`... you will get spaces
instead. Time to ask to upgrade!


### Flexible Format

Sometimes you might have a *flexible format*, in that only some of the
fields are always present, while other ones might be missing instead. By
default, [by\_format][] is picky in these cases, requiring each input
record to strictly adhere to the format, but you can be forgiving if one
or more fields at the end of the format are missing through option
`allow_missing`.

For example, suppose to have the following input, in which you're
actually only interested into the first two fields:

```
John:Doe:44:married
Jeah:Doe
```

A suitable format for this case might be the following:

```
first:last:rest
```

Here's an [example][example-format-02]:

```perl
#!/usr/bin/env perl
# vim: sts=3 ts=3 sw=3 et ai :
use strict;
use warnings;
use Data::Dumper;
$Data::Dumper::Indent = 1;
use Data::Tubes qw< pipeline >;

my $input = <<'END';
John:Doe:44:married
Jean:Doe
END

pipeline(
   'Source::open_file',
   'Reader::by_line',
   [
      'Parser::by_format' => 'first:last:rest',
      allow_missing => 1,
   ],
   sub {
      $_[0]{rendered} = Dumper($_[0]{structured});
      return $_[0];
   },
   'Writer::to_files',
   {tap => 'sink'},
)->(\$input);
```

Output:

```
shell$ ./format-02 
$VAR1 = {
  'first' => 'John',
  'last' => 'Doe',
  'rest' => '44:married'
};
$VAR1 = {
  'rest' => undef,
  'last' => 'Doe',
  'first' => 'Jean'
};
```

Here, we can just disregard `rest` and focus on `first`/`last`.

[example-format-00]: examples/format-00
[example-format-01]: examples/format-01
[example-format-02]: examples/format-02
[Data::Dumper]: https://metacpan.org/pod/Data::Dumper
[by\_format]: https://metacpan.org/pod/Data::Tubes::Plugin::Parser#by_format
