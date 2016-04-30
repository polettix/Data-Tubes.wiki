There might be an intermediate step between managing your sources and
parsing them, especially if you have multiple items inside a single
source (e.g. each record is a line in a file).

The available readers are pretty basic but effective, allowing you to
read by line, paragraph or based on a separator. At the very basics,
it's just a way to set the [input record separator][RS] and read one
*record* at a time.


### Reading Alternatives

Reading line by line is as easy as using [by\_line][]. As you will
probably use it with [pipeline][], you will most probably just put the
string `Reader::by_line` at the right place, and let `Data::Tubes` do
the heavy lifting. As you might have guessed by now, it draws its input
from something opened by [source handlers](Handling Sources) and
provides something useable by the available parsers.

```perl
pipeline(
   'Source::iterate_files`,
   `Reader::by_line`,
   sub {
      my $record = shift;
      $record->{rendered} = "Line: [$record->{raw}]\n";
      return $record;
   },
   `Writer::to_files`,
   {tap => 'sink'},
)->(\@ARGV);
```

If your input happens to be *by the paragraph*, e.g. a bunch of HTTP
headers or an LDAP record inside an LDIF file, you can read it using
[by\_paragraph][]. We'll copy the example above for this one:

```perl
pipeline(
   'Source::iterate_files`,
   `Reader::by_paragraph`,
   sub {
      my $record = shift;
      # Indent the paragraph to make it more "visible"
      (my $para = $record->{raw}) =~ s{^}{   }gmxs;
      $record->{rendered} = "Paragraph:\n$para\n\n";
      return $record;
   },
   `Writer::to_files`,
   {tap => 'sink'},
)->(\@ARGV);
```

As already said, we're just leveraging standard input handling by Perl,
and this is done by setting the right [input record separator][RS]. This
is set automatically in the case of [by\_line][] and [by\_paragraph][],
but you can set yours too:

```perl
pipeline(
   'Source::iterate_files`,
   [`Reader::by_separator`, "\n---\n"],
   sub {
      my $record = shift;
      # Indent the paragraph to make it more "visible"
      (my $para = $record->{raw}) =~ s{^}{   }gmxs;
      $record->{rendered} = "Paragraph:\n$para\n\n";
      return $record;
   },
   `Writer::to_files`,
   {tap => 'sink'},
)->(\@ARGV);
```

As of now, you cannot set the separator to be a regular expression. In
the future, maybe...

### Chomping

By default, the readers in [Reading Alternatives](#reading-alternatives)
remove the separator before returning the read data, like when you use
`CORE::chomp`. You can turn this off by setting a *false* value for
parameter `chomp`:

```perl
pipeline(
   'Source::iterate_files`,
   [`Reader::by_line`, chomp => 0],
   sub {
      my $record = shift;
      $record->{rendered} = "Line:\n>>> $record->{raw}\n";
      return $record;
   },
   `Writer::to_files`,
   {tap => 'sink'},
)->(\@ARGV);
```

### End Of File Records

Sometimes, you might need to know when you hit the end-of-file marker
for a source, and act accordingly. For example, you might be generating
one output file for each input one, and you might want to close the
output file as soon as you can.

Option `emit_eof` allows you to receive a *fake record* each time the
end-of-file is hit. By default, when this happens you don't get any
record; if you set the option to a *true* value, anyway, you will get a
record with the output field (i.e. `raw` by default) set to `undef`:

```perl
pipeline(
   'Source::iterate_files`,
   [`Reader::by_line`, emit_eof => 1],
   sub {
      my $record = shift;
      if (defined($record->{raw})) {
         $record->{rendered} = "Line:\n>>> $$record->{raw}\n";
      }
      else {
         $record->{rendered} = "END-OF-FILE\n";
      }
      return $record;
   },
   `Writer::to_files`,
   {tap => 'sink'},
)->(\@ARGV);
```




### Reading via a `record reader`

If you already have a function that does the reading, you probably
already have your tube.


[by\_line]: https://metacpan.org/pod/Data::Tubes::Plugin::Reader#by_line
[by\_paragraph]: https://metacpan.org/pod/Data::Tubes::Plugin::Reader#by_paragraph
[pipeline]: https://metacpan.org/pod/Data::Tubes#pipeline
[RS]: http://perldoc.perl.org/perlvar.html#Variables-related-to-filehandles%24INPUT_RECORD_SEPARATOR
