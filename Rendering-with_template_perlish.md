The pre-canned helper for rendering stuff is
[Data::Tubes::Plugin::Renderer][renderer], with its own manual page
covering all the gory details. For a few hints on using it... read on!

[renderer]: https://metacpan.org/pod/distribution/Data-Tubes/lib/Data/Tubes/Plugin/Renderer.pod

### What's in for Me?

[Data::Tubes::Plugin::Renderer][renderer] contains one single tube
factory function, i.e. [`render_with_template_perlish`][with_tp] (also
accessible as [`with_template_perlish`][with_tp] of course).

[with_tp]: https://metacpan.org/pod/distribution/Data-Tubes/lib/Data/Tubes/Plugin/Renderer.pod#with_template_perlish

The main goal of this tube is to streamline joining some *data* with a
*template*. Here, *data* refers to a data structure that will mostly be
contained in a hash (or hash reference), and *template* refers to a text
with special markers inside that delimit portions of plain text from
sections where some *actions* can happen. In shorts, it allows to use
[Template::Perlish][tp] inside `Data::Tubes`.

[tp]: https://metacpan.org/pod/Template::Perlish

This function accepts, like most of what's in `Data::Tubes`, key/value
pairs either as a list or inside an anonymous hash, in the so-called
*named arguments* calling convention. In order to make your life easier,
it is also possible to avoid naming a specific parameter, `template`, if
you pass it as the first one. Hence, the following invocations are
exactly the same:

    my $template = 'Hey [% name %]! You're [% age %], happy birthday!';
    
    my $r1 = with_template_perlish($template); # unnamed first parameter
    my $r2 = with_template_perlish(template => $template);
    my $r3 = with_template_perlish({template => $template});


### Templates

The template is a central concept in [`with_template_perlish`][with_tp],
so there is more than one way to provide it, in more than one sense
(wow, bi-dimensional TIMTOWTDI-ness!):

- regarding what is passed as template;
- regarding where/when the template is provided.

The former bullet will be addressed in the following four subsections,
the latter in the fifth one.

#### String Template

At the very basic level, a *template* is just a string that complies
with the rules for a valid template in [Template::Perlish][tp]. Relying
on the defaults, the following text represents what you think:

    my $template_default = <<'END';
    [% place %], [% date %]

    Dear [% name %],

       you turn [% age %] today, congratulations and happy birthday!
    [%
        if (V('spouse')) {
    %]
    Please say hello to [% spouse %] for us.[%
        }
    %]

    Yours,

       the Data::Tubes team.
    END

[Template::Perlish][tp] allows you to customize both the `start` and
`stop` markers for the *special sections*. These options are reflected
in [`with_template_perlish`][with_tp] too, so the template might look
like this instead:

    my $template_braces = <<'END';
    {{ place }}, {{ date }}

    Dear {{ name }},

       you turn {{ age }} today, congratulations and happy birthday!
    {{
        if (V('spouse')) {
    }}
    Please say hello to {{ spouse }} for us.{{
        }
    }}

    Yours,

       the Data::Tubes team.
    END

When you create a tube that expands the template above, you can specify
which delimiters to use via options `start` and `stop`. Hence, the
following tubes all do the same thing:

    my $tube_default_markers = with_template_perlish($template_default);

    my $tube_brackets = with_template_perlish(
        $template_default,
        start => '[%',
        stop  => '%]'
    );

    my $tube_braces = with_template_perlish(
        $template_braces,
        start => '{{',
        stop  => '}}'
    );

#### File Template

What if you want to place your template is in a file? This is generally
a good idea, in that it allows you to separate logic from presentation.

The rules for formatting the template remain the same as explained
before: use the `start` and `stop` markers to delimit *special sections*
in your template, stored in a file.

In the example before, assume that you save `$template_default` into
file `template-default.tp` and `$template_braces` into
`template-braces.tp`. This is how you can auto-load them:

    my $tube_default_markers = with_template_perlish(['template-default.tp']);

    my $tube_brackets = with_template_perlish(
        ['template-default.tp'],
        start => '[%',
        stop  => '%]'
    );

    my $tube_braces = with_template_perlish(
        ['template-braces.tp'],
        start => '{{',
        stop  => '}}'
    );

This is it: just put the file name in an array reference, and use the
array reference as the template argument for calling the factory
function.

You might be wondering: why an array reference? Simple: it is expanded
into a list of arguments that is eventually passed to
[`read_file`][read-file] to automatically load the file's contents. This
allows you to e.g. set the `binmode` before reading the file.

[read-file]: https://metacpan.org/pod/distribution/Data-Tubes/lib/Data/Tubes/Plugin/Util.pod#read_file


#### Pre-Compiled Templates

[Template::Perlish][tp] allows you to pre-compile templates using method
[compile][tp-compile]. This avoids compiling the same template over and
over again, thus bypassing the associated performance hit. As an
example, when you pass a template to the factory method, it is usually
pre-compiled so that you don't have to suffer re-compiling it for every
input record (although there can be exceptions).

[tp-compile]: https://metacpan.org/pod/distribution/Template-Perlish/lib/Template/Perlish.pod#compile

The output of [compile from Template::Perlish][tp-compile] is a hash
reference and this hash reference can be provided as parameter
`template` too. If you go this way, please be careful to avoid the
*unnamed* calling convention, because otherwise the hash reference will
not be interpreted as being the template, but as being the input
argument.

Example usage:

    my $text = 'Hi, [% name %]!';
    my $template = Template::Perlish->new()->compile($text);
    my $tube = with_template_perlish(template => $template);

There are a few pitfalls that you have to be aware of when providing a
pre-compiled template. First, there is compilation and compilation,
based on parameter `no_check` that can be passed to
[compile][tp-compile]. This affects which variables will be available
when expanding the template.

The second thing you have to be aware of is that a pre-compiled template
has no more notion of `start` and `stop` markers. Hence, whatever you
pass will be ignored. In other terms, the substring `[% name %]` in the
following example will be expanded even if you are trying to set
different markers when creating the `tube`:

    # the template uses the default markers
    my $text = 'Hi, [% name %]!';
    my $template = Template::Perlish->new()->compile($text);
    my $tube = with_template_perlish(
        template => $template,
        start    => '{{', # this is ignored for the template
        stop     => '}}', # this is ignored for the template
    );

#### Code Reference

The last way you can provide a template is with a code reference. This
is your exit valve if the options above are too stiff for you.

The code reference will be passed all the available arguments, which
varies from case to case: templates considered at tube build time get
different arguments than templates taken from records. You can anyway
count on the presence of the [Template::Perlish][tp] instance of choice,
anyway. The rest is up to you.

What is this code reference supposed to return when invoked? Any of the
previously described template flavors. The following examples would all
do:

    sub { return 'Hey [% name %]!' };
    sub { return [@filenames[rand @filenames]] };
    sub {
        my $args = shift;
        return $args->{template_perlish}->compile(
            'Hoo [% foo %] aah [% bar %]',
            no_check => 1,
        );
    };


#### Where Does the Template Come From?

In all the examples above we assumed that the template is set at tube
creation via argument `template`. This is a sane assumption, and one
that works most of the times, but it is not a hard and fast rule.

As of release 0.730 it is also possible to provide the template *in the
record* in addition to the standard tube creation. This means that,
potentially, each record that passes through the tube might carry its
own template. Scary, huh?!?

This capability stems from the consideration that a typical use case is
filling one template with data coming from multiple records; an
equivalently valid use case, albeit probably less common, would have the
same input data to be used to fill in different templates. E.g. consider
a collection of configuration files that have to be populated on the
base of a single, master configuration file.

Time for an example:

    Data::Tubes::pipeline(
        'Source::iterate_array',
        sub { return {tmpl => shift} }, # wrapping
        [
            'Renderer::with_template_perlish',
            template_input => 'tmpl',
            variables => {
                name   => 'Foo,
                spouse => 'Bar',
                school => 'University',
            },
        ],
        'Writer::to_files', # STDOUT by default
        {tap => 'sink'},
    )->([
        'Hi [% name %], how are you?',
        '[% name %]'s spouse is [% spouse %]',
        '[% name %] attended [% school %]
    ]);

As you might have guessed by now, the above prints the following lines
on standard output:

    Hi Foo, how are you?
    Foo's spouse is Bar
    Foo attended University

The basic trick is to set a field in the record to hold the template
(which we do in the *wrapping* tube) and then specify the name of this
field via argument `template_input` when creating the
`with_template_perlish` tube. In this case, the
[`variables`](#variables) parameter in the same factory allows setting
those parameters that will be used across all the templates, so we don't
need to set anything in the record that traverses the pipeline.

Setting the template inside the record is orthogonal to the *shape* of
the template, i.e. you can use the text, file or pre-compiled forms that
we saw before:


    Data::Tubes::pipeline(
        'Source::iterate_array',
        sub { return {tmpl => shift} }, # wrapping
        [
            'Renderer::with_template_perlish',
            template_input => 'tmpl',
            variables => {
                name   => 'Foo,
                spouse => 'Bar',
                school => 'University',
            },
        ],
        'Writer::to_files', # STDOUT by default
        {tap => 'sink'},
    )->([
        'Hi [% name %], how are you?',
        ['template-file.tp'],
        Template::Perlish->new()->compile('[% spouse %] FTW'),
    ]);

By default `template_input` is undefined, meaning that the template is
*not* searched inside the record.


### Variables

The *expansion* of a template usually happens for filling in some
variables in the right place. It is not strictly mandatory - the
*special sections* can actually contain whatever Perl code - but you are
supposed to avoid putting too much logic in your template, aren't you?

Variables for expansion can come from two different sources. First of
all, you can pass some variables as key/value pairs of a hash reference
upon creating the tube, like this:

    my $template = <<'END';
    Hey what[% what %]! I [% you %] this! Tell you...
       [% some.1 %]-[% hash.for %]!!!
    END
    my $tube = with_template_perlish($template,
        variables => {
            what => 'ever',
            you  => 'do',
            some => [qw< ar ra y >],
            hash => { for => 'the win' },
        }
    );

These variables are passed over to the creator of
[Template::Perlish][tp], which (not surprisingly) supports an argument
with the same name. As a matter of fact, they serve as *default values*
upon expansion, i.e. take take place whenever no other key overrides
them.

The second source is the *record* during the execution of the tube.
Factory argument `input` (defaulting to `structured`, which is the same
as the `output` for the pre-canned parsers) allows selecting a sub-part
of the input record - or the whole record, when undefined - as a set of
key/value pairs that would override the default ones.

With the example tube above, this is what would happen:

    $tube->({}); # returns record where "rendered" is set to:
    # Hey whatever! I do this! Tell you...
    #    ra-the win!!!

    $tube->({structured => {what => 'EEEEVAH', you => 'learned'}});
    # Hey whatEEEEVAH! I learned this! Tell you...
    #    ra-the win!!!

The variables provided when creating a tube will be considered *only*
when the template comes as a text or as a file input (OK, also when it
comes as a pre-compiled template but with `no_check` set). Additionally,
they will be considered only if the [Template::Perlish][tp] instance is
created by `with_template_perlish` and is not provided externally.
Hence, your odds are probably better if you don't mix options
`variables` with `template_perlish` or pre-compiled templates.


### [`Template::Perlish`][tp] Instance

To perform the expansion of a template, whatever the form it comes from,
a [Template::Perlish][tp] instance is needed. This instance is also used
to compile the template, when it needs to (i.e. in the string or file
form).

You can avoid providing one, in which case it will be created
automatically. This automatic creation is performed based on the
following input arguments:

- `start`
- `stop`
- `variables`

which you already know by now.

If you already have an instance and you want to use that, you can pass
it through argument `template_perlish`. If you pass this the three
options above will be ignored.

The following invocations yield the same tube:

    my $r1 = with_template_perlish(start => '<<', stop => '>>');

    my $tp = Template::Perlish->new(start => '<<', stop => '>>');
    my $r2 = with_template_perlish(template_perlish => $tp);

Whether it is automatically created or passed upon tube creation, this
instance is the *default* instance used unless anything other is
available. If you need to use a different instance for each record...
you can! First of all, you have to tell the tube that one of the input
fields in the record *might* be a [Template::Perlish][tp] instance,
using argument `template_perlish_input`:

    my $r = with_template_perlish(
        template => 'Hey [% name %], are you << name >>?',
        template_perlish_input => 'tp',
        variables => { name => 'FooBarBaz' },
    );

This means that whenever the input record contains a key `tp`, the
corresponding value is supposed to be an instance to be used for the
expansion of the template. You only have to call them now:

    my $rec1 = $r->({});
    # rendered => 'Hey FooBarBaz, are you << name >>?'

    my $rec2 = $r->(
        {
            tp => Template::Perlish->new(
                start => '<<',
                stop => '>>',
                variables => { name => 'TizioCaio' },
            )
        }
    );
    # rendered => 'Hey [% name %], are you TizioCaio?'

When you set an instance through the record like this, any `variables`
you set upon tube creation will be ignored, much like what happens when
you set the [Template::Perlish][tp] instance directly.

By default `template_perlish_input` is not defined, meaning that no
field will be looked into the record to override whatever defined at the
tube creation level.

### Output

There is really little to say about the output delivered by the
renderer: it is controlled by argument `output` during tube creation,
and it defaults to `rendered`, which is the same that is used by the
pre-canned writers by default. Example:

    $rec = with_template_perlish('Hey [% name %]')
        ->({structured => {name => 'foo'}});
    # $rec->{rendered} = 'Hey foo';

    $rec = with_template_perlish('Hey [% name %]', output => 'bar')
        ->({structured => {name => 'foo'}});
    # $rec->{bar} = 'Hey foo';
