This documentation covers how to contribute to gitinspector. If you want to contribute to gitinspector, there are many ways to help; writing documentation, adding translations and contributing code in the form of new features or bug fixes. Any help is appreciated.

## Contributing documentation
Contact the the current maintainer and inform that person about the documentation you want to add and why you think it is a good idea. If accepted you will be added as an official contributor to the project and given responsibility for the documentation you add.

## Contributing new translations
Currently, gitinspector supports the following languages:
  * Chinese
  * Dutch
  * English
  * French
  * German
  * Italian
  * Korean
  * Polish
  * Russian
  * Spanish
  * Swedish

If you have good language skills in any unsupported language, you can help with translation of gitinspector to that language. The best way is to simply open a new issue of type "Translation" and tell us about the translation you want to add. If accepted, you will be become an official contributor to the project. Whenever the translation needs updating; someone will re-open the issue and you will be informed if any updates are needed.

The translations live in *gitinspector/translations*. The template *messages.pot* is generated from the sources with the *xgettext* command noted in its header, each language has a *messages_xx.po* catalog, and the compiled *messages_xx.mo* files next to them are what gitinspector loads at run time. To update a catalog after the sources changed, merge the template into it and compile it again:

<code>msgmerge --no-wrap -w 140 --update messages_xx.po messages.pot</code><br>
<code>msgfmt --statistics -o messages_xx.mo messages_xx.po</code>

Entries that *msgmerge* marks as fuzzy need a look from the translator before the flag is removed, since fuzzy entries are left out of the compiled catalog.

## Adding a language
Support for a programming language, meaning which lines are comments and how the metrics measure its code, lives in *gitinspector/languages* with one JSON file per language. Adding a language is a matter of adding a file there; gitinspector reads them all when it starts. As an example, this is *python.json*:

```json
{
	"extensions": ["py"],
	"comment": {"block": ["\"\"\"", "\"\"\""], "line": "#"},
	"eloc": 500,
	"cyclomatic": {
		"branches": ["^\\s+elif .*:$", "^\\s+else:$", "^\\s+for .*:", "^\\s+if .*:$", "^\\s+while .*:$"],
		"exits": ["^\\s+assert", "break", "continue", "return"]
	},
	"cognitive": {
		"nesting": ["\\bif\\s+.*:", "\\bfor\\s+.*:", "\\bwhile\\s+.*:", "\\bexcept\\b"],
		"continuation": ["\\belif\\b", "\\belse\\b"]
	}
}
```

Only *extensions* is required; leave out whatever the language has no use for.

  * **extensions**: the file extensions the definition applies to, without the dot. An extension may only be defined by one file.
  * **comment**: the comment markers. *block* is a pair of the markers that open and close a block comment, *line* the marker that starts a line comment, and *at_line_start* set to *true* only recognizes the block markers at the very start of a line, as LaTeX needs. Comment lines are counted in the blame statistics and left out of the metrics.
  * **eloc**: the estimated lines of code a file may hold before the metrics report it.
  * **cyclomatic**: regular expressions for the cyclomatic complexity metric. Each line matching one of the *branches* adds two and each line matching one of the *exits* adds one.
  * **cognitive**: regular expressions for the cognitive complexity metric. A line matching one of the *nesting* tokens opens a structure and costs more the deeper it is nested, judged by indentation; a line matching one of the *continuation* tokens, such as *else*, costs one.
  * **overrides**: values that differ for some of the extensions, keyed by extension. An override replaces a whole value and *null* removes it, as in *"overrides": {"h": {"cyclomatic": null}}*.
  * **note**: free text explaining a choice in the definition, since JSON has no comments. gitinspector ignores it.

The expressions are Python regular expressions searched for in every line of code, so a backslash has to be doubled to survive JSON: `\b` is written `"\\b"`. A file that does not follow this format stops gitinspector at start with an error naming the file.

Defining a language does not make gitinspector analyze it by default. Its files are included when the extension is given with *-f* or *--file-types*; the default list is *DEFAULT_EXTENSIONS* in *gitinspector/extensions.py*. Please add a commented sample and a metrics sample to *tests/resources* along with tests in *tests/test_comment.py* and *tests/test_metrics.py*, like the ones for the languages already there.

## Contributing bug fixes and/or new features
If you are a developer and want to contribute code to gitinspector, the best  approach is to post patches in the issue tracker or submit a pull request. When the patch or request is accepted; it will be committed under your name to the master branch of the project by one of the developers. Before you start working on a substantial changes, it might be a good idea to start an issue about it to make sure that the maintainer or somebody else isn't already working on the same thing.

Submitted pull requests should generally be rebased onto the master branch, unless they are very substantial and contain a lot of work with many commits. In that case, it might be beneficial and interesting to keep the full history of the pull request intact. If all the commits of a pull request are very small, it might someties be preferable to squash the commits of a pull request into one bigger commit before submitting. The maintainer will guide you if any changes need to be made to your pull request.

If you really want to contribute to gitinspector but can't think of anything to do, you should check out the [list of open issues](https://github.com/ejwa/gitinspector/issues). Just drop a message in an issue to inform the maintainer that you want to work on that issue and he will assign it to you. All the accepted issues that have not yet been started by anyone are up for grabs.

If your work is substantial enough; we might eventually add you to the project as an official code contributor. Consequently; this means that you also get access the the git repository and can push changes on your own.

### Python versions
gitinspector keeps working on Python 2.7 as well as on the Python 3 versions listed in [docs/REQUIREMENTS.txt](https://github.com/ejwa/gitinspector/blob/master/docs/REQUIREMENTS.txt), currently 3.5 and later. Contributed code must run on both lines, so avoid syntax and library features that only one of them offers; the same file describes the practices the existing code follows.

### Running the tests
The tests live in the *tests* directory and run with the unittest module that ships with Python:

<code>python -m unittest discover -s tests -t .</code>

Most of them build a small git repository in a temporary directory through *tests/harness.py*, with chosen authors, dates, branches and merges, and then run the changes and blame analyses on it. This is also the easiest way to reproduce a reported problem: write a test that builds a repository showing the behaviour, watch it fail, and fix the code until it passes. Please add such a test with every bug fix or feature that touches the analysis.

The tests in *tests/test_repositories.py* go further and analyze real repositories of some size: the gitinspector checkout itself and pinned releases of requests, jq and cobra. Those three are cloned on the first run into a cache directory under the system's temporary directory (set *GITINSPECTOR_TEST_REPOSITORIES* to keep it somewhere else) and are skipped when they cannot be reached. Every number in the resulting reports is compared with statistics that *tests/reference.py* gathers straight from git using other commands and other parsing, and the text, HTML, XML and JSON outputs are compared with each other.

### What to consider when writing code for new statistics
When coming up with a new code statistic or code metric to add to gitinspector, always consider the original (and main) use case of gitinspector; *the grading of student projects*. Is the statistics or metric you are about to add of any use when evaluating the performance of an author? If it's not, then it's probably not worth adding and won't be accepted into the code base. A good statistic is a statistic that can be used when evaluating someone.
