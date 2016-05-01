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
Here is an [example][example-format-00]:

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

```


[example-format-00]: examples/format-00
[Data::Dumper]: https://metacpan.org/pod/Data::Dumper
