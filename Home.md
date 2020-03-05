Welcome to the scratch wiki!

## **Idea:** Additional File Formats for intl_translation

 - **Possible Mentor(s)**: `alan.knight@gmail.com`
 - **Difficulty**: medium to advanced
 - **Skills**: Dart; some parsing; some knowledge of internationalization helpful

**Description**:
The Dart [intl_translation](https://github.com/dart-lang/intl_translation) package supports the [ARB](https://github.com/google/app-resource-bundle/wiki/ApplicationResourceBundleSpecification) format for reading and writing text and translations. ARB is a simple format, as it is mostly a wrapper around the ICU [MessageFormat](http://userguide.icu-project.org/formatparse/messages#TOC-MessageFormat) syntax, but it is not widely used. It would be good to support one or more additional formats. It would also be good to allow users to add formats in their own packages, without modifying intl_translation. XLIFF is one obvious choice, both because it is widely used, and because it is quite a different format. XLIFF has a lot of flexibility, so we would want to look at it in the context of a particular usage, for example, iOS. But other formats are widely used as well.

**Getting Started**
Use intl and intl_translation to produce a small program that runs with translated messages, so you understand the workflow. The parsing is done using a grammar written in [petitparser](https://github.com/petitparser/dart-petitparser), take a look at that and try writing a simple grammar. Take a brief look at the ARB, MessageFormat and XLIFF (much larger) documentation.

For the proposal, it would be valuable to include:
 - References to the documentation for the format(s) to be supported.
 - An example of a complex message (e.g. a plural with several clauses) in both the existing format and in the other format(s)
 - Discussion of any changes that would need to be made in intl_translation to support writing these in a separate package.
 - Discussion of how to test the translation workflow.

