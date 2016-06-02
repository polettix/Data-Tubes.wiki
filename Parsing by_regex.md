Is your *raw* input something that is easily tackled by a regular
expression? Are you comfortable using captures? Are you aware that regular
expressions will suck up everything around them and never release anything
back, as opposed to a black hole? Don't tell us you were not warned...

### A Quick Recap on Capturing Groups

Regular expressions in Perl are a very handy thing. In addition to let you
validate something (a-la *does this comply with this regular expression*),
they also allow you to extract valuable information while ditching the
rest.

For example, let's assume that your input records are lines like this ():

```
my @inputs = split /\n/, <<'END';
There are 10 cats, black.
There is 1 dog, gray.
There are 2 parrots, green, but none of them is relevant.
END
```

We're aiming at getting the *number*, the *color* and the *type* of
animal. We'll just assume plural forms are formed by simply adding an `s`
and there is no special case to take care of. One possible way of parsing
the inputs above is the following [example][examples-by\_regex-00]:

```perl
my @structured;
for my $line_text (@inputs) {
   push @structured, \my %record;
   @record{qw< number type color >} = $line_text =~ m{

        \A There \s+ (?:is|are) \s+ # preamble, for validation
        (\d+) \s+                   # number
        (\w+?) s?\b .*?             # type (\w+)                       #
        color

    }mxs;
}
print Dumper \@structured;
```

which yields:

```
shell$ ./by_regex-00
$VAR1 = [
  {
    'type' => 'cat',
    'number' => '10',
    'color' => 'black'
  },
  {
    'color' => 'gray',
    'number' => '1',
    'type' => 'dog'
  },
  {
    'number' => '2',
    'type' => 'parrot',
    'color' => 'green'
  }
];
```

There are a few things to observe about the regular expression:

- we make use of the *capturing groups*, but also of the *non-capturing
  groups*. The latter as as important as the former to avoid cluttering
  your results (or worse collecting data you're not actually interested
  into;
- even in this simple example, things might get complicated, like the
  alternative between the singular and plural form of verb *to be* (I
  initially forgot to mark that group as *non-capturing*) or the way used
  to eliminate the trailing `s` for plurals (took me a while);
- we have to explicitly collect the data and put them as values in a
  hypothetical output record.

The first two observations are just a repetition of: do you really want to
use a regular expression?!? The last is something we can work on though,
using *named captures* like in the following
[example][examples-by\_regex-01]:

```perl
my @structured;
for my $line_text (@inputs) {
   $line_text =~ m{

        \A There \s+ (?:is|are) \s+ # preamble, for validation
        (?<number>\d+) \s+
        (?<type>\w+?) s?\b .*?
        (?<color>\w+)

    }mxs;
   push @structured, { %+ };
}
print Dumper \@structured;
```

The output is the same as before. It's interesting that named captures are
somehow *self-documenting* (you immediately "know" what a capture is there
for).

The most powerful trait, from our perspective, is the fact that you don't
have to know the extracted fields independently of the regular expression:
it's all there, compact, so we just have to copy whatever ends up in the
capture hash `%+` and we're done.

### Parsing `by_regex`

So, [by\_regex][] leverages exactly on this property of *named captures*:
not knowing beforehand which fields are there and in which order. At the
cost of providing a regular expression with named captures, you get your
record parsed back at the right time in the pipeline.

Let's evolve the [example][examples-by\_regex-02]:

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
There are 10 cats, black.
There is 1 dog, gray.
There are 2 parrots, green, but none of them is relevant.
END

pipeline(
   'Source::iterate_files',
   'Reader::by_line',
   [
      'Parser::by_regex' => qr{(?mxs:

        \A There \s+ (?:is|are) \s+ # preamble, for validation
        (?<number>\d+) \s+
        (?<type>\w+?) s?\b .*?
        (?<color>\w+)
      
      )},
   ],
   [
      'Renderer::with_template_perlish',
      "[% type %]: [% number %] of them, [% color %]\n"
   ],
   'Writer::to_files',
   {tap => 'sink'},
)->([\$input]);
```

Output:

```
shell$ ./by_regex-02
cat: 10 of them, black
dog: 1 of them, gray
parrot: 2 of them, green
```

### Things You Have To Be Aware Of

There's really not much more to add to this explanation of [by\_regex][],
except a couple of caveats:

- it uses `%+` like in the example above. This means that it will contain
  only one single value for each capture group, and you are not going to
  know from where it came in a regular expression with the same name used
  multiple times (what `%-` would give you instead). This is considered a
  feature;
- when the regular expression fails, an exception is thrown in the form of
  a hash reference with fields `message`, `input` and `record`. You can
  guess what they contain;
- there are no additional options you can set, apart from `name` (useful
  for debugging), `input` and `output` like any other parser (these two
  allowing you to change the field taken from the input record for
  parsing, and the field set in the output record).


[by\_regex]: https://metacpan.org/pod/Data::Tubes::Plugin::Parser#by_regex
[examples-by\_regex-00]: examples/by_regex-00
[examples-by\_regex-01]: examples/by_regex-01
[examples-by\_regex-02]: examples/by_regex-02
