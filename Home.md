**Note**: This is a guide for Polymer 1.0, which is not yet released. You can play around with it today by using a git dependency on the `behaviors` branch of this repo. For information on Polymer <=0.16.x please visit [dartlang.org](https://www.dartlang.org/polymer/)

Use Polymer Dart—a Dart port of [Polymer](http://www.polymer-project.org)—to
build structured, encapsulated, client-side web apps with Dart and
web components.

With Polymer Dart, you can:

* Use Polymer custom elements.
* Design your own HTML tags to encapsulate style, structure, and behavior.
* Create live, two-way bindings between Dart objects and DOM nodes.
* Use emerging web standards—Custom Elements, HTML Imports, Shadow DOM,
  and more—today.

## Where to start

**Note:** These tutorials are not yet up to date, and reflect the 0.16.0 version of Polymer Dart.

You can get a quick start with any of the following:

[Polymer Dart Code Lab](https://www.dartlang.org/codelabs/polymer/)
: Follow this if you like to learn by coding.
This code lab walks you through building a single-page admin console and
the custom elements that it requires.

[Tutorial: Define a Custom Element](https://www.dartlang.org/docs/tutorials/polymer-intro/)
: Read this if you like a more structured walkthrough.
This tutorial provides a detailed introduction to using Polymer Dart
to create custom elements.

[Frequently Asked Questions (FAQ)](https://www.dartlang.org/polymer/faq.html)
: Get the answers to common questions about Polymer Dart.
This page has up-to-the-minute information that
hasn't yet made its way into the documentation.

Still here? Keep reading!


<hr>
## Structuring your app

Apps that use Polymer Dart follow the
[pub package layout conventions](https://www.dartlang.org/tools/pub/package-layout.html).
As a consequence, the source code for a Polymer Dart app
starts with a top directory containing a
`pubspec.yaml` file and a `web` directory:

![app/pubspec.yaml, app/web/index.html](https://www.dartlang.org/polymer/images/dir-simplest-structure.png)

The `web` directory contains HTML files that are
_entry points_—pages that users can visit.
Other files (Dart files, CSS, images, and so on)
can also be in the `web` directory.

The `pubspec.yaml` file has metadata about the app,
such as the pub packages that it depends on.

Learn more at
[Imports and Your App's Directory Structure](https://www.dartlang.org/polymer/app-directories.html).

<hr>
## Installing Polymer Dart

Get Polymer Dart from pub.dartlang.org,
the Dart package hosting service.

Edit your `pubspec.yaml` file
to depend on the `polymer` package and
use the `web_components` and `reflectable` transformers:

```yam;
dependencies:
  polymer: ^1.0.0
  web_components: ^0.12.0
  reflectable: ^0.1.0
transformers:
- web_components:
    entry_points:
      - web/index.html
- reflectable:
    entry_points:
      - web/index.dart
```

Then, run `pub get` to download the package and link it into your app.


<hr>
## Using custom elements

Here's an example of some HTML code
that uses a `<paper-input>` element
from the polymer_elements package:

<!-- from polymer/get_element/web/index.html -->
```html
<head>
  ...
  <link rel="import" href="packages/polymer_elements/paper_input.html">
  ...
</head>
<body unresolved>
  <paper-input label="Type something..."></paper-input>
  ...
  <script type="application/dart">export 'package:polymer/init.dart';</script>
</body>
```

For more information, see [Using Elements](https://www.dartlang.org/using-elements/).


<hr>
## Creating custom elements

You can extend the lexicon of HTML with your own custom elements,
as described in the [Feature Overview](feature-overview).


<hr>
### Building

Use `pub build` to compile your Polymer Dart app into JavaScript so that
it can run across the modern web. The build process also concatenates files
for faster loading.

You can use `entry_points` to specify which pages under `web`
the user can navigate to.
For example:

```yaml
transformers:
- web_components:
    entry_points: web/index.html
- reflectable:
    entry_points: web/index.dart
```

Run `pub build` from the root of your project to generate a `build`
directory.

```bash
> pub build
```

The `build` directory contains the HTML, JavaScript, and other assets
required to run the application. You can then deploy the `build` directory
to your favorite web server.

Learn more about [pub build](https://www.dartlang.org/tools/pub/cmd/pub-build.html).


<hr>

## Source code

You can view sample source code that _uses_ polymer.dart,
as well as the source code that _implements_ polymer.dart.


### Samples

Here are a few places to find polymer.dart sample code:

[polymer-dart-patterns](https://github.com/dart-lang/polymer-dart-patterns)
: Small, useful samples that show how to do things the polymer.dart way.

[polymer-and-dart-codelab](https://github.com/dart-lang/polymer-and-dart-codelab)
: A larger sample, implementing the app featured in
[Polymer Dart Code Lab](https://www.dartlang.org/codelabs/polymer/).


### Polymer Dart

Polymer Dart is open source. You can view and contribute to the source of
Polymer Dart and its many component packages on github.

  * [Polymer Dart](https://github.com/dart-lang/polymer-dart)
  * [Polymer Elements](https://github.com/dart-lang/polymer_elements)
  * [Polymer Interop](https://github.com/dart-lang/polymer_interop)
  * [Web Components](https://github.com/dart-lang/web-components)
  * [Custom Element Apigen](https://github.com/dart-lang/custom-element-apigen)

<hr>

## Support and more

We actively encourage your feedback and questions.

* Ask your [how-to questions][so] on StackOverflow.
* Join the [general discussion about polymer.dart][web-list] on our mailing
  list.
* Send [feedback on the web components family of specifications][polymer-dev-list]
  to the polymer-dev mailing list.
  (Note: That list isn't Dart specific.)
* Please file [bugs and feature requests][new-issue] for polymer.dart.

Keep an eye on this page and the [FAQ](https://www.dartlang.org/polymer/faq.html)
for the latest information about polymer.dart.

## Developer Guide

* [Feature Overview](https://github.com/dart-lang/polymer-dart/wiki/feature-overview)
* [Registration and Lifecycle](https://github.com/dart-lang/polymer-dart/wiki/registration-and-lifecycle)
* [Properties](https://github.com/dart-lang/polymer-dart/wiki/properties)
* [Local DOM](https://github.com/dart-lang/polymer-dart/wiki/local-dom)
* [Styling](https://github.com/dart-lang/polymer-dart/wiki/styling)
* [Events](https://github.com/dart-lang/polymer-dart/wiki/events)
* Data Binding
  * [Syntax](https://github.com/dart-lang/polymer-dart/wiki/data-binding-syntax)
  * [Helper Elements](https://github.com/dart-lang/polymer-dart/wiki/data-binding-helper-elements)
* [Behaviors](https://github.com/dart-lang/polymer-dart/wiki/behaviors)
* [Utility Functions](https://github.com/dart-lang/polymer-dart/wiki/utility-functions)
* [Global Settings](https://github.com/dart-lang/polymer-dart/wiki/global-settings)
* [Experimental Features](https://github.com/dart-lang/polymer-dart/wiki/experimental)

## Past design docs	
* [Transparently consume material elements in Dart][0]		
  * [Declarative initialization][1]		
  * [Initialization from HTML][2]		
  * [Dart-to-HTML imports][3]		
	
[0]: https://github.com/dart-lang/polymer-dart/wiki/Transparently-consume-material-elements-in-Dart		
[1]: https://github.com/dart-lang/polymer-dart/wiki/Declarative-initializers		
[2]: https://github.com/dart-lang/polymer-dart/wiki/Initialization-from-HTML		
[3]: https://github.com/dart-lang/polymer-dart/wiki/Dart-to-HTML-imports
[so]: http://stackoverflow.com/tags/dart
[web-list]: https://groups.google.com/a/dartlang.org/forum/#!forum/web
[polymer-dev-list]: https://groups.google.com/forum/?fromgroups=#!forum/polymer-dev
[new-issue]: https://github.com/dart-lang/polymer-dart/issues/new