# Moving to using MyST Markdown

[MyST Markdown](https://myst-parser.readthedocs.io/en/latest/) allows us to write Sphinx documentation entirely in Markdown. This is simpler to learn and use (most people already know _some_ Markdown, as it is used in so many other places), and has the added benefit that the pages can be opened as Jupyter notebooks using [MyST-NB](https://myst-nb.readthedocs.io/en/latest/index.html) and [`jupytext`](https://github.com/mwouts/jupytext/blob/master/README.md). This means that it'll be easy to execute the tutorial material (no more copy pasting), which makes running and testing the tutorial a lot easier.

 All of the modules in the `tutorial-2021-intro-week` have already been converted to MyST Markdown using the [`rst-to-myst`](https://github.com/executablebooks/rst-to-myst) converter from @chrisjsewell. However, there may still be some issues in the conversion, so carefully check for any problems with the rendered versions. Below I'll make a list of conventions which we'll adopt for the tutorial materials. This is still very much a work in progress, but hopefully we'll converge on something we can stick to by the end of the July tutorial.

The baseline for our documentation style is to follow [the conventions from the executable books project](https://github.com/executablebooks/.github/blob/master/CONTRIBUTING.md#documentation). These are also consistent with the `aiida-core` docs ["Style guide" from the wiki](https://github.com/aiidateam/aiida-core/wiki/Writing-documentation#style-guide), for everything that is not related to syntax.

Many of the directives have been converted into their MyST version using colons `:::` instead of backticks `` ``` `` for the code fences. This was done automatically by the converter, but it's a good convention for non-code directives since this way they are also rendered correctly when working in any standard Markdown editor. This is possible because we have activated [the `"colon_fence"` extension of MyST](https://myst-parser.readthedocs.io/en/latest/using/syntax-optional.html#code-fences-using-colons).

## Resources

- [MyST Cheatsheet](https://jupyterbook.org/reference/cheatsheet.html)
