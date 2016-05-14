Do you have some competing sub-tubes to handle records? Do you have some
precise rules to decide who should handle that precise record? Would you
be able to generate these tubes on the fly? In this case... [dispatch][]
might be what you're after.

### What Is This About?

During the handling of records in a pipeline, you might run into the need
to choose some alternatives based on what's inside each specific record.
For example, you might want to use different templates based on a specific
field in the record.

In the [article][article-alternatives] about [alternatives][] we saw a way
to solve this problem: you provide a sequence of tubes, each of which is
tried until one of them produces an output. This has the advantage of
allowing each tube to be self-contained (you can put the selection logic
and the management inside the same tube, promoting reuse) and flexible
(you can add/remove each tube without generally needing to do anything
else in some other part of the code). On the other hand, this approach can
become cumbersome and scale badly as soon as your potential tubes grow in
number and are not properly ordered, because in average you will call half
of them for each record.

The [dispatch][] factory, on the other hand, centralizes the decision of
*which tube goes*, ensuring you that there will be no toll to pay if the
number of possible alternatives grow. Additionally, it also allows you to
lazily defer the actual creation of the tube for a specific situation, so
that in some conditions you might even avoid creating tubes in the first
place (as opposed to always creating all the alternative tubes in
[alternatives][]).

### Example Anyone?

We will start from the example seen in [the article about
alternatives][article-alternatives], i.e. we have some data about people
we know:

```perl
my $input = <<'END';
couple:Carla e Franco
single:Marcello
couple:Mario e Francesco
relative:Aunt Mirella
single:Federica
relative:Uncle Ferdinando
relative:Elisabetta e Giulio
acquaintance:Vladimiro
END
```

and we want to use different templates depending on the first field (that
we will call `status`):

```perl
my %template_for = (
   couple => <<'END',
Hi [% name %]!

We'll be giving a party on the coming Sunday! Would you be with us?

Yours,

   S&F.
END

   single => <<'END',
Hi [% name %]!

We'll be giving a party on the coming Saturday! Would you join us?

Cheers,

   S&F
END

   relative => <<'END',
Hi [% name %]!

We'll be giving a party on the coming Friday! Please come!

Cheers,

   S&F
END
);
```

Thus, we have a template for `couple`s, one for `single`s and one for
`relatives`. None for the `acquaintance`s, though!

The skeleton for the solution is the same as before:

```perl
pipeline(
   'Source::iterate_files',
   'Reader::by_line',
   ['Parser::by_format' => 'status:name'],

   # ... here goes our solution...

   ['Writer::to_files', interlude => "\n---\n"],
   {tap => 'sink'},
)->([\$input]);
```


### Sunny Days

Let's start with a slightly modified input where there is no
`acquaintance`, i.e. all input lines are actually valid lines. We'll
remove this restriction later.

```perl
my $input = <<'END';
couple:Carla e Franco
single:Marcello
couple:Mario e Francesco
relative:Aunt Mirella
single:Federica
relative:Uncle Ferdinando
relative:Elisabetta e Giulio
END
```

In this initial example, we'll assume that we already have all the tubes
available from the beginning. We'll put them in a hash:

```perl
use Data::Tubes qw< tube >;
my %tube_for = map {
   $_ => tube('Renderer::with_template_perlish' => $template_for{$_});
} keys %template_for;
```

Our dispatcher can now be shaped as follows:

```perl
[
   'Plumbing::dispatch',
   key => [qw< structured status >],
   handlers => \%tube_for,
]
```

This is really it: `key` provides a *path* inside each record to go and
take the relevant selection parameter; this parameter will then be used to
access the hash reference provided via `handlers` to get the right tube.

Here is the complete [example][examples-dispatch-00]:

```perl
#!/usr/bin/env perl
# vim: sts=3 ts=3 sw=3 et ai :
use strict;
use warnings;
use Data::Dumper;
$Data::Dumper::Indent = 1;
use Data::Tubes qw< pipeline tube >;

my $input = <<'END';
couple:Carla e Franco
single:Marcello
couple:Mario e Francesco
relative:Aunt Mirella
single:Federica
relative:Uncle Ferdinando
relative:Elisabetta e Giulio
END

my %template_for = (
   couple => <<'END',
Hi [% name %]!

We'll be giving a party on the coming Sunday! Would you be with us?

Yours,

   S&F.
END

   single => <<'END',
Hi [% name %]!

We'll be giving a party on the coming Saturday! Would you join us?

Cheers,

   S&F
END

   relative => <<'END',
Hi [% name %]!

We'll be giving a party on the coming Friday! Please come!

Cheers,

   S&F
END
);

my %tube_for = map {
   $_ => tube('Renderer::with_template_perlish' => $template_for{$_});
} keys %template_for;

pipeline(
   'Source::iterate_files',
   'Reader::by_line',
   ['Parser::by_format' => 'status:name'],
   [
      'Plumbing::dispatch',
      key      => [qw< structured status >],
      handlers => \%tube_for,
   ],
   ['Writer::to_files', interlude => "\n---\n"],
   {tap => 'sink'},
)->([\$input]);

```

The output of the example [can be found here][examples-dispatch-00-out].

### Sunny Day... On The Fly

Our last row of parties was a big success, to the extent that we don't
have single friends any more! Now the question is... should we create a
tube for them in the first place?

Sometimes it's just better to be lazy and generate things on the fly. Our
[dispatch][] factory allows us to provide a way to do this via argument
`factory`, so we can get rid of `%alternatives` and transform the section
as follows:

```perl
[
   'Plumbing::dispatch',
   key => [qw< structured status >],
   factory => sub {
      my ($key, $record) = @_;
      return tube('Renderer::with_template_perlish', $template_for{$key});

      # As of 0.734, it is possible to avoid calling tube() explicitly:
      return ['Renderer::with_template_perlish', $template_for{$key}];
   },
]
```

We're ignoring the input `$record` here, and using the selected `$key` to
get the right template and generate the output tube.

Again, you can take a look at the [example][examples-dispatch-01]:

```perl
#!/usr/bin/env perl
# vim: sts=3 ts=3 sw=3 et ai :
use strict;
use warnings;
use Data::Dumper;
$Data::Dumper::Indent = 1;
use Data::Tubes qw< pipeline tube >;

my $input = <<'END';
couple:Carla e Franco
single:Marcello
couple:Mario e Francesco
relative:Aunt Mirella
single:Federica
relative:Uncle Ferdinando
relative:Elisabetta e Giulio
END

my %template_for = (
   couple => <<'END',
Hi [% name %]!

We'll be giving a party on the coming Sunday! Would you be with us?

Yours,

   S&F.
END

   single => <<'END',
Hi [% name %]!

We'll be giving a party on the coming Saturday! Would you join us?

Cheers,

   S&F
END

   relative => <<'END',
Hi [% name %]!

We'll be giving a party on the coming Friday! Please come!

Cheers,

   S&F
END
);

pipeline(
   'Source::iterate_files',
   'Reader::by_line',
   ['Parser::by_format' => 'status:name'],
   [
      'Plumbing::dispatch',
      key     => [qw< structured status >],
      factory => sub {
         my ($key, $record) = @_;
         return tube('Renderer::with_template_perlish',
            $template_for{$key});
      },
   ],
   ['Writer::to_files', interlude => "\n---\n"],
   {tap => 'sink'},
)->([\$input]);
```

The [output of the example][examples-dispatch-00-out] is the same as
before.

Note that `handlers` and `factory` are not competing, but integrating
actually. When you use `factory`, it is called only the first time the
associated `$key` is found, otherwise the tube is cached for later reuse
on records having the same `$key`. If you also provide `handlers`, these
are used to initialize the cache used by `factory`, so you might
pre-define a few tubes you are sure about, and let `factory` do the rest
of the work for the less-used ones.


### Coping With Acquaintances

Now that we know what `factory` does, we can put it to work so that
`acquaintance`s can be addressed too. We're going back to the original
input then:

```perl
my $input = <<'END';
couple:Carla e Franco
single:Marcello
couple:Mario e Francesco
relative:Aunt Mirella
single:Federica
relative:Uncle Ferdinando
relative:Elisabetta e Giulio
acquaintance:Vladimiro
END
```

It's easy to tweak `factory` to return the same logging tube we already
saw in [the article about alternatives][article-alternatives]:

```perl
[
   'Plumbing::dispatch',
   key => [qw< structured status >],
   factory => sub {
      my ($key, $record) = @_;
      return tube('Renderer::with_template_perlish', $template_for{$key})
         if exists $template_for{$key};

      return sub {
         my $record = shift;
         my $line = $record->{source}{fh}->input_line_number();
         warn "$record->{source}{name} line $line <$record->{raw}>:\n"
           . " -> unknown status $record->{structured}{status}\n";
         return;    # nothing more
      },
   },
]
```

Again, you can see the full [example][examples-dispatch-02]:

```perl
#!/usr/bin/env perl
# vim: sts=3 ts=3 sw=3 et ai :
use strict;
use warnings;
use Data::Dumper;
$Data::Dumper::Indent = 1;
use Data::Tubes qw< pipeline tube >;
use IO::Handle;

my $input = <<'END';
couple:Carla e Franco
single:Marcello
couple:Mario e Francesco
relative:Aunt Mirella
single:Federica
relative:Uncle Ferdinando
relative:Elisabetta e Giulio
acquaintance:Vladimiro
END

my %template_for = (
   couple => <<'END',
Hi [% name %]!

We'll be giving a party on the coming Sunday! Would you be with us?

Yours,

   S&F.
END

   single => <<'END',
Hi [% name %]!

We'll be giving a party on the coming Saturday! Would you join us?

Cheers,

   S&F
END

   relative => <<'END',
Hi [% name %]!

We'll be giving a party on the coming Friday! Please come!

Cheers,

   S&F
END
);

pipeline(
   'Source::iterate_files',
   'Reader::by_line',
   ['Parser::by_format' => 'status:name'],
   [
      'Plumbing::dispatch',
      key     => [qw< structured status >],
      factory => sub {
         my ($key, $record) = @_;
         return tube('Renderer::with_template_perlish',
            $template_for{$key})
           if exists $template_for{$key};

         return sub {
            my $record = shift;
            my $line   = $record->{source}{fh}->input_line_number();
            warn "$record->{source}{name} line $line <$record->{raw}>:\n"
              . " -> unknown status $record->{structured}{status}\n";
            return;    # nothing more
         },;
      },
   ],
   ['Writer::to_files', interlude => "\n---\n"],
   {tap => 'sink'},
)->([\$input]);
```

The output can be seen [here][examples-dispatch-02-out], you can note that
the output is the same as [the other ones][examples-dispatch-00-out], but
with the following at the end:

```
...
scalar:SCALAR(0x8f24d90) line 8 <acquaintance:Vladimiro>:
 -> unknown status acquaintance
```

which shows that our warning tube works.

### Additional Goodies

The sections above provide you a pretty complete overview of the main
features of [dispatch][], but there are a few more you might want to know
about.

#### No `key`? You might still party with `selector`!

What if you don't have a way to get the right key from the record? This
might e.g. depend on the fact that your key depends on more than one
single position, or that you have to do some adaptation (e.g. suppose that
you want to allow case-insensitive `status` values in the input file).

One possible alternative is to DIY and pre-pend a key-computing tube
before [dispatch][] is called. In our case-insensitive example it might be
something like this:

```perl
...
sub { $_[0]{key} = lc $_[0]{structured}{status}; return shift; },
[
   'Plumbing::dispatch',
   key => 'key'
...
```

One alternative is to set a `selector` function instead of `key`:

```perl
[
   'Plumbing::dispatch,
   selector => sub {
      my ($record) = @_;
      return lc $record->{structured}{status};
   },
   ...
```

So, `selector` is passed the record as input, and can access all its
contents to produce a string that will be used as the *key*.

#### Missing something? You might `default`!

Sometimes, you might have an optional field in your record that you still
want to use as *key* for dispatching. If this is the case, you can set a
`default` *key* that is used whenever no one is found (i.e. when the
specific `key` path is not present or `undef`, or `selector` returns
`undef`):

```perl
[
   'Plumbing::dispatch,
   selector => sub {
      my ($record) = @_;
      return unless exists $record->{structured}{status};
      return lc $record->{structured}{status};
   },
   default => 'who is?!?',
   ...
```

By default it is set to `undef`, which means that an exception will be
thrown when no key can be found.



[article-alternatives]: Alternatives
[alternatives]: https://metacpan.org/pod/Data::Tubes::Plugin::Plumbing#alternatives
[dispatch]: https://metacpan.org/pod/Data::Tubes::Plugin::Plumbing#dispatch
[examples-dispatch-00]: examples/dispatch-00
[examples-dispatch-01]: examples/dispatch-01
[examples-dispatch-02]: examples/dispatch-02
[examples-dispatch-00-out]: examples/dispatch-00.out
[examples-dispatch-02-out]: examples/dispatch-02.out
