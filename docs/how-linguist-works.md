# How Linguist works

Linguist takes the list of languages it knows from [`languages.yml`](/lib/linguist/languages.yml) and uses a number of methods to try and determine the language used by each file, and the overall repository breakdown.

Linguist starts by going through all the files in a repository and excludes all files that it determines to be binary data, [vendored code](/docs/overrides.md#vendored-code), [generated code](/docs/overrides.md#generated-code), [documentation](/docs/overrides.md#documentation), or are defined as `data` (e.g. SQL) or `prose` (e.g. Markdown) languages, whilst taking into account any [overrides](/docs/overrides.md).

If an [explicit language override](/docs/overrides.md#using-gitattributes) has been used, that language is used for the matching files.
The language of each remaining file is then determined using the following strategies, in order, with each step either identifying the precise language or reducing the number of likely languages passed down to the next strategy:

| # | Strategy | What it looks at | Defined in |
|---|----------|------------------|------------|
| 1 | Modeline | A Vim or Emacs modeline such as `# vim: set ft=ruby:` or `-*- mode: ruby -*-` | [`strategy/modeline.rb`](/lib/linguist/strategy/modeline.rb) |
| 2 | Filename | Commonly used filenames such as `Makefile` or `Gemfile` | `filenames` in [`languages.yml`](/lib/linguist/languages.yml) |
| 3 | Shebang | The interpreter on a `#!` line, such as `#!/usr/bin/env python3` | `interpreters` in [`languages.yml`](/lib/linguist/languages.yml) |
| 4 | Extension | The file extension, such as `.rb` | `extensions` in [`languages.yml`](/lib/linguist/languages.yml) |
| 5 | XML | An `<?xml` header in files without a more specific match | [`strategy/xml.rb`](/lib/linguist/strategy/xml.rb) |
| 6 | Man page | A man page section extension such as `.1` or `.3pm` | [`strategy/manpage.rb`](/lib/linguist/strategy/manpage.rb) |
| 7 | Heuristics | Regular expressions that disambiguate languages sharing an extension | [`heuristics.yml`](/lib/linguist/heuristics.yml) |
| 8 | Classifier | A statistical classifier trained on the files in [`samples/`](/samples) | [`classifier.rb`](/lib/linguist/classifier.rb) |

Detection stops as soon as a strategy returns exactly one language.
If a strategy returns several candidates, only those candidates are passed to the next strategy.
You can see which strategy determined the language of each file by running `github-linguist` with the [`--strategies`](/README.md#--strategies) flag.

The result of this analysis is used to produce the language stats bar which displays the languages percentages for the files in the repository.
The percentages are calculated based on the bytes of code for each language as reported by the [List Languages](https://docs.github.com/rest/reference/repos#list-repository-languages) API.

![language stats bar](https://user-images.githubusercontent.com/2346707/91533656-9768b300-e953-11ea-808d-994cd50e6273.png)

## How Linguist works on GitHub.com

When you push changes to a repository on GitHub.com,
a low priority background job is enqueued to analyze the [default branch](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-branches#about-the-default-branch) of your repository as explained above.
The results of this analysis are cached for the lifetime of your repository and are only updated when the repository is updated.
As this analysis is performed by a low priority background job, it can take a while, particularly during busy periods, for your language statistics bar to reflect your changes.
