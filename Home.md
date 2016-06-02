[[images/pipes-1039482_640.jpg]]<br />
[image by Dyanap](https://pixabay.com/it/tubi-impianto-idraulico-tubazioni-1039482/)

[![Build Status](https://travis-ci.org/polettix/Data-Tubes.svg?branch=master)](https://travis-ci.org/polettix/Data-Tubes)

There is a [site about Data::Tubes](http://github.polettix.it/Data-Tubes/),
including a [manual](http://github.polettix.it/Data-Tubes/manual) that will
keep you busy for some time.

**If you want to get started quickly**, you might want to [download
tubergen](https://github.com/polettix/Data-Tubes/raw/master/script/tubergen)
(info [here](http://github.polettix.it/Data-Tubes/tubergen)) and take a look at
a few examples:

- [Let's Marry!](Let's Marry!) - a full-fledged example where a template
  and a data source are blended to produce wedding invitations!

If you're curious about specific topics, the following pages might help
you better. They try to describe the different components more from a
usage point of view (with examples) than to provide a comprehensive
description (that you would find in the modules documentation anyway).

- [Handling Sources](Handling Sources) - a few ways you
  might use to iterate on your inputs, if you're lucky enough to have
  them in an array or stored in files.
- [Reading Text Inputs](Reading Text Inputs) - if your input
  is text, you might want to chunk it before parsing. Is your data
  arranged line by line? We've got you covered. Paragraphs maybe? We've
  got you covered. Some fancy separator? You guess. A regular
  expression? Ehr... you will have to wait for this...
- Parsing has a lot of cards up the sleeve:
    - [Parsing `by_format`](Parsing-by_format) - if your
      lines have a clean, fixed structure, this might be your best shot
    - [Parsing `by_value_separator`](Parsing-by_value_separator) - let's
      just say that you have something similar to a `format`, but you
      want to keep the separator under control!
    - [Parsing `by_regex`](Parsing-by_regex) - are you a
      regular expression guru? Do you know how to use capturing groups
      in regular expressions? And, more than this: are you aware that to
      solve one problem with regular expressions means having two
      problems?
    - (unwritten) [Parsing *hash*y stuff](Parsing-hashy-ghashy) - is your
      input sort-of-hashy, but it's complicated? Take a look at what
      [`hashy`][hashy] and [`ghashy`][ghashy] have to offer!
- (unwritten) [Validating](validating) - adding validation in a pipeline
  is as easy as just adding a sub reference in the middle, but there
  might be some value in using what's shipped with `Data::Tubes`, so
  don't skip over this too quickly.
- [Rendering `with_template_perlish`](Rendering-with_template_perlish) -
  an in-depth overview of the rendering process via
  [Data::Tubes::Plugin::Renderer][renderer].
- Writing is possibly one of the most flexible tools that `Data::Tubes`
  has to offer, so it's definitely worth a look:
    - [Writing `to_files`](Writing-to_files) helps you to send out data
      to files and handles as well, in a quite flexible way
    - [Writing with `dispatch_to_files`](Writing-dispatch_to_files) if
      you need some extra flexibility on top of [`to_files`][to_files], we might
      have something for you, be sure to check it out!
- What if you need some help distributing water here and there? Like...
    - trying successive [`alternatives`](Alternatives) until one succeeds;
    - trying successive [`fallback`s](Fallback) when exceptions are thrown;
    - [`dispatch`ing](Dispatch) to sub-tubes based on custom rules that
      you control;
    - (unwritten) [`cache`-ing](Cache) things so you don't have to
      load/fetch/compute them over and over?

You're encouraged to contribute yours... just create new pages in this Wiki!

[renderer]: https://metacpan.org/pod/Data::Tubes::Plugin::Renderer
[hashy]: https://metacpan.org/pod/Data::Tubes::Plugin::Parser#hashy
[ghashy]: https://metacpan.org/pod/Data::Tubes::Plugin::Parser#ghashy
[to_files]: https://metacpan.org/pod/Data::Tubes::Plugin::Writer#to_files
