The pre-canned helper for rendering stuff is [Data::Tubes::Plugin::Renderer](https://metacpan.org/pod/distribution/Data-Tubes/lib/Data/Tubes/Plugin/Renderer.pod).

Up to, and including, version 0.728 the main logic is:

- you create a tube [`with_template_perlish`](https://metacpan.org/pod/distribution/Data-Tubes/lib/Data/Tubes/Plugin/Renderer.pod#with_template_perlish) passing a *template*, that is either a string or something that can be transformed into a string (or something else, the docs have all the gory details)
- you put the tube in some pipeline
- the pipeline pumps records with data, which are fit into your *template*.

This fits nicely with the use case: records contain data, fit that data in a template.

There is another common use case though: you might have a lot of templates, and you have to adapt those templates depending on one single configuration. So we have the reverse case: records contain templates, and you want to provide data only once.

Hence, starting from release 0.730 (which is still not out!), the interface has been extended to allow for the record to ship a template in addition to the data. While I was there, I thought that it might be useful to be able to pass the [Template::Perlish](https://metacpan.org/pod/Template::Perlish) object too, for reasons that will be explained below.

### Input Interface

Most of the Data::Tubes toolkit of plugins adhere to a convention where you can specify argument `input` to set the name of the part of the input record that contains the specific data used by the tube. In the case of the renderer this defaults to `structured`, which is the same as the default output of pre-canned parsers (and this, of course, is not by chance). In case of [`with_template_perlish`](https://metacpan.org/pod/distribution/Data-Tubes/lib/Data/Tubes/Plugin/Renderer.pod#with_template_perlish), this is supposed to point to the *data* that should be fit into a template.

There is more to it, anyway. As of release 0.730, you can also specify the following:

- `template_input`: the name of a field in the input record that holds the template to expand;
- `template_perlish_input`: the name of a field in the input record that holds the [Template::Perlish](https://metacpan.org/pod/Template::Perlish) instance to use for the expansion.

By default these fields are not defined, meaning that whatever used during the creation of the tube will be used and nothing will be searched in the input record. This is both for backwards compatibility and for avoiding too many checks if they are not needed.

Additionally, even if these arguments are defined when creating the tube, they might still be missing in the record. In this case, whatever available from the tube creation is used instead, so in this case they act as a *default*.

### What's a Template?

There are different ways to provide a template for expansion:

- at the tube creation, by providing it either as the first unnamed parameter, or via argument name `template`
- inside the record, whenever creation argument `template_input` is defined and whatever it is set is present as a key inside the input record.

The following examples are equivalent:

    $tube = with_template_perlish($template);
    $tube = with_template_perlish(template => $template);
    $tube = with_template_perlish({template => $template});

Whatever (more or less) the source of your template (i.e. coming from the tube creation, or taken record by record), an input template can take different shapes, in the DWIM spirit that Data::Tubes tries to convey.

At the very basic level, it's just a string that complies with the rules for a valid template in [Template::Perlish](https://metacpan.org/pod/Template::Perlish). What you have to remember in this case is that defaults markers are `[%` and `%]` for respectively starting and ending a special section (subject to expansion), but they might be overridden as we will see below.

What if your template is in a file? In this case, you can provide an array reference, that will be expanded in a list and passed to [`read_file`](https://metacpan.org/pod/distribution/Data-Tubes/lib/Data/Tubes/Plugin/Util.pod#read_file).

The last shape that a template can take is a hash reference. If you want to use this, you *cannot* use the unnamed parameter alternative, otherwise it will be mistaken as the input arguments themselves. In this case, the template is assumed to be a *compiled template* (as it would produced by [method compile in Template::Perlish](https://metacpan.org/pod/distribution/Template-Perlish/lib/Template/Perlish.pod#compile)), which allows you to save the compilation process.

### Options for [Template::Perlish](https://metacpan.org/pod/Template::Perlish)

As you might have guessed by now, [Template::Perlish](https://metacpan.org/pod/Template::Perlish) is at the heart of this tool. The basic philosophy is that your template is mostly text, whereas there are some sections inside that take a special meaning and are *expanded* according to code or variables you provide. These sections are delimited by two markers (*start* and *stop*). Example:

    Hi [% name %], you're [% age %] today! Happy birthday!

[Template::Perlish](https://metacpan.org/pod/Template::Perlish) allows you to set a few options, that are properly exposed by `with_template_perlish` too:

- `start` indicates the start marker for a special section, and defaults to `[%`
- `stop` indicates the end marker for a special section, and defaults to `%]`
- `variables` is a hash reference containing variables that should be used during the expansion (in particular, these assume the role of *default values* whenever the keys are not present in the input record). By default it is an empty hash.

An instance is created automatically with the parameters above, but you can override this too. If you already happen to have a [Template::Perlish](https://metacpan.org/pod/Template::Perlish) object, you can reuse that passing it through argument `template_perlish`. Additionally, if `template_perlish_input` is defined, and the corresponding key is present in the input record, *that* will be used. In these cases, the parameters above for `start`, `stop` and `variables` will be ignored of course.

There is one caveat about `variables` and its interaction with `template`. When this is a text string, or a file loading array reference, there should be no problem. If you instead pass a pre-compiled template, depending on *how much* it has been compiled (according to option `no_check`), the `variables` might be ignored because other variables have already been pre-compiled in the template. See docs for [Template::Perlish](https://metacpan.org/pod/Template::Perlish) for the details.