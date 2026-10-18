This document covers the features of gitinspector, it's options and how to use them.

## Requirements
  * Git executable defined somewhere in your PATH, otherwise gitinspector will not be able to run git.
  * Python 2.7, or Python 3.5 or later. The exact versions that gitinspector is kept working on are listed in [docs/REQUIREMENTS.txt](https://github.com/ejwa/gitinspector/blob/master/docs/REQUIREMENTS.txt).

## Running gitinspector
The program can be executed using two different methods.
  * By _changing directory_ to a GIT repository and running the command <code>gitinspector.py [OPTION]...</code>
  * By running the command <code>gitinspector.py [OPTION]... [GIT REPOSITORY]...</code>

Several repositories can be given at once *(new since 0.5.0)*. Their statistics are then merged into one unified report.

Unless told otherwise, the report covers the currently checked out branch of a repository, and names it in its header *(new since 0.5.0)*. When the repository has a detached HEAD, the commit is named instead. In the JSON output the branch is found under *branch* (or *branches* for several repositories), and in the XML output as the *branch* attribute of each *repository* element.

### Analyzing a branch (new since 0.5.2)
Append a colon and a branch name to a repository to analyze that branch instead of the checked out one:

<code>gitinspector.py [OPTION]... [GIT REPOSITORY]:[BRANCH]...</code>

The branch is read straight from the repository, so nothing is checked out and the working tree is left alone. A repository that is a URL is cloned on that branch, and a branch that does not exist there ends the run with git's own error.

A few things to know:
  * The colon is only taken as a branch separator when the text before it can be a repository. Drive letters (<code>C:\repo</code>), the port of a URL (<code>ssh://host:22/repo.git</code>) and a path that really exists with a colon in its name are used as given.
  * A branch that does not exist in a local repository is reported as an error before anything is analyzed.
  * Give a repository once. Giving it again with another branch merges both histories as if they were separate repositories, so the commits the branches share are counted twice.
  * In a URL a colon in the path, such as <code>https://host/a:b/repo.git</code>, is taken as the start of a branch name.
  * *--since* and *--until* bound the history of the given branch. With *rev:REV* as bound the revision must be a commit on that branch, otherwise it is reported as an error.
  * Without a branch after the repository, *--until=rev:BRANCH* still makes the history end at that branch, but the header keeps naming the checked out branch. Prefer the *REPOSITORY:BRANCH* form.

## The gitinspector options
The gitinspector script itself accepts a number of options that modifies it's behavior and how statistics are generated. It is possible to get a brief explanation of all available options by supplying **-h** or **--help** when running the program. *Boolean arguments can only be given to long options.*

### Below is a table of the available options and their compatibility

The versions in the availability column are inclusive: *>= 0.2.0* means the option exists from 0.2.0 onwards, and *<= 0.3.1* means it existed up to and including 0.3.1. An empty cell means the option has been there in every release.

| Option | Availability | Description |
|---|:-:|---|
| -c,--checkout-missing[=BOOL] | **<= 0.3.1** | By default, gitinspector will just print out missing files in a list and skip the inclusion of certain statistics from those files. With this option, gitinspector will try to checkout any missing files before computing statistics. |
| -f, --file-types=EXTENSIONS || A comma separated list of file extensions to include when computing statistics. The default file extensions used are: *java,c,cc,cpp,h,hh,hpp,py,glsl,rb,js,sql,go,swift,ts,tsx* *(go, swift, ts and tsx are new since 0.5.0)*.<br><br>*(New since 0.4.2):*<br>Specifying a single '\*' asterisk character includes files with no extension. Specifying two consecutive '\*\*' asterisk characters includes all files regardless of extension. |
| -F, --format=FORMAT | **>= 0.2.0** | Defines in which format output should be generated; the default format is *"text"* and the available formats are: *html,htmlembedded,json,text,xml*. Refer to [Output Formats](#supported-output-formats-new-since-020) section for more information about each format available. |
| --grading[=BOOL] | **>= 0.2.0** | Show statistics and information in a way that is formatted for grading of student project; this is the same as supplying *-HlmrTw*. |
| -H, --hard[=BOOL] || Track lines and look for duplicates harder. In essence, this passes additional *-C* (and *-M*) options to the git executable. |
| -l, --list-file-types[=BOOL] || List all the file extensions available in the current branch of the repository. This can be very useful when you want to check what extensions are available in the repository. These can later be passed to gitinspector using the *-f* or *--file-types* options. |
| -L, --localize-output[=BOOL] | **>= 0.3.0** | By default; the generated statistics are always in English. This flag localizes the generated output to the selected system language if a translation is available. |
| -m, --metrics[=BOOL] || Include checks for certain metrics during the analysis of commits. Metrics can be considered in a number of languages. Please refer to [Supported languages](#supported-languages) for more information. |
| -M, --forcemonths[=BOOL] | **>= 0.5.0** | Show statistics in months as well as in weeks when *-w* is used. The blame output then gets both a monthly and a weekly age column, and the timeline is printed both monthly and weekly. |
| -r, --responsibilities[=BOOL] || Show which files the different authors seem most responsible for. |
| --since=DATE\|rev:REV | **>= 0.2.1** | Show statistics for commits more recent than a specific date. The date format is in approxidate; the same as the format used in git itself. *(New since 0.5.2):* Given as *rev:REV*, where REV is a commit hash, tag or branch, the statistics start at that revision and include it. |
| -T, --timeline[=BOOL] || Show commit timeline, including author names. the timeline shows a statistical analysis where the amount of changes is calculated in relation to all other changes made by all other authors a specific month. Using the *-w* option, it is possible to get this output specified in weeks instead.  |
| --until=DATE\|rev:REV | **>= 0.2.1** | Show statistics for commits made up to a specific date. The date format is in approxidate; the same as the format used in git itself. *(New since 0.5.2):* Given as *rev:REV* the statistics end at that revision and include it. A *--since* that lies after *--until* is reported as an error. |
| --tda367 | **<= 0.1.0** | Show statistics and information in a way that is formatted for the course TDA367/DIT211; this parameter equals *-lmrTw*. |
| -w, --weeks[=BOOL] || Show all statistical information in weeks instead of in months. |
| -x, --exclude=PATTERN || An exclusion filtering expression describing file paths, revisions, revisions with certain commit messages, author names or author emails that should be excluded from the statistics. Works in the same manner as an inverted grep, meaning that any matched expressions will be excluded from the generated statistics. Refer to the [Filtering](#filtering) section about possible expressions. Can be specified multiple times. *(New since 0.3.0: Support for regular expressions.)* ||
| -h, --help || Display this help and exit. |
| --version || Output version information and exit. |

## Supported output formats (new since 0.2.0)
There is support for multiple output formats in gitinspector. An output format can be selected using the *-F/--format* flags when running the main gitinspector script.

### Text (Plain Text)
Plain text with some very simple ANSI formatting, suitable for console output. This is the format chosen by default in gitinspector.

### HTML  (new theme since 0.5.0)
HTML with external links. The generated page has a responsive layout that adapts to phones and tablets, a light and a dark mode, sortable tables and a search box, and it can be opened in a given view straight from the link (see *View parameters* below). It loads the report font from Google Fonts and the author avatars from Gravatar, and therefore requires an active Internet connection to look the way it is meant to. Example reports are published at https://ejwa.github.io/gitinspector/.

### HTMLEmbedded  (new since 0.3.0)
HTML with no external links. Similar to the HTML output format, but requires no active Internet connection. As a consequence; the generated pages are bigger (as the scripts and stylesheets have to be embedded into the generated output).

### JSON  (new since 0.5.0)
JSON suitable for machine consumption. If you want to parse the output generated by gitinspector in a script or application of your own; this format or the XML format is suitable.

### XML
XML suitable for machine consumption. If you want to parse the output generated by gitinspector in a script or application of your own; this format or the JSON format is suitable.

*Since 0.5.0, the JSON and XML output use the keys "lines" and "modified_lines" where earlier versions used "rows" and "modified_rows". When the -M option is combined with -w, the blame output carries "age_months" and "age_weeks" instead of "age".*

## View parameters (new since 0.5.0)
The HTML reports remember how you left them; the theme, the light or dark mode and whether the minor authors are folded away. A link can pick that view up front by adding parameters to the address;
  * <code>report.html?theme=terminal</code>&nbsp;&nbsp;Open the report in the terminal theme; the themes are *"default"* and *"terminal"*.
  * <code>report.html?mode=dark</code>&nbsp;&nbsp;Open the report in dark mode; the modes are *"light"* and *"dark"*.
  * <code>report.html?minor=shown</code>&nbsp;&nbsp;Open the report with the minor authors listed; the values are *"shown"* and *"hidden"*, and *"true"/"false"* and *"yes"/"no"* are accepted just as well.

The parameters can be combined and a value outside the listed ones is ignored;
  * <code>report.html?theme=terminal&mode=dark&minor=shown</code>

They only decide how the report opens; whatever you pick afterwards is remembered as usual and is never overwritten by a link. The example reports at https://ejwa.github.io/gitinspector/ each open in a view of their own this way.

## Filtering
Gitinspector offers several different ways of filtering out unwanted information from the generated statistics.
  * <code>gitinspector -x myfile</code>&nbsp;&nbsp;Filter out and exclude statistics from all files (or paths) with the string *"myfile"*.
  * <code>gitinspector -x file:myfile</code>&nbsp;&nbsp;Filter out and exclude statistics from all files (or paths) with the string *"myfile"*.
  * <code>gitinspector -x author:John</code>&nbsp;&nbsp;Filter out and exclude statistics from all authors containing the string *"John"*.
  * <code>gitinspector -x email:@gmail.com</code>&nbsp;&nbsp;Filter out and exclude statistics from all authors with a gmail account.
  * <code>gitinspector -x revision:8755fb33</code>&nbsp;&nbsp;Filter out and exclude statistics from all revisions containing the hash *"8755fb33"*.
  * <code>gitinspector -x message:BUGFIX</code>&nbsp;&nbsp;Filter out and exclude statistics from all revisions containing "BUGFIX" in the commit message. 

The gitinspector command also lets you add multiple filtering rules by simply specifying the *-x* option several times or by separating each filtering rule with a comma;
  * <code>gitinspector -x author:John -x email:@gmail.com</code>
  * <code>gitinspector -x author:John,email:@gmail.com</code>

Sometimes, sub-string matching (as described above) is simply not enough. Therefore, gitinspector let's you specify regular expressions as filtering rules. This makes filtering much more flexible;
  * <code>gitinspector -x "author:\^(?!(John Smith))"</code>&nbsp;&nbsp;Only show statistics from author *"John Smith"*.
  * <code>gitinspector -x "author:\^(?!([A-C]))"</code>&nbsp;&nbsp;Only show statistics from authors starting with the letters *"A/B/C"*.
  * <code>gitinspector -x "email:.com$"</code>&nbsp;&nbsp;Filter out statistics from all email addresses ending with *".com"*.

The same works for file paths, which limits the statistics to one or more sub directories of a repository;
  * <code>gitinspector -x "\^(?!(subdir/))"</code>&nbsp;&nbsp;Only show statistics from files in the directory *"subdir"*.
  * <code>gitinspector -x "\^(?!(src/|lib/))"</code>&nbsp;&nbsp;Only show statistics from files in the directories *"src"* and *"lib"*.

## Supported languages
While gitinspector can include any textual data in reports by just specifying file extensions with *"-f"*, it only supports a given number of languages when calculating comments and metrics. As of the current version, these are the currently supported languages and file extensions:

| Language | Comments | Metrics | File extensions | Included in analysis by default |
|---|---|---|---|---|
| ADA | Yes | No | ada, adb, ads | No |
| C | Yes | Yes | c, h | Yes |
| C++ | Yes | Yes | cc, h, hh, hpp | Yes |
| C# | Yes | Yes | cs | No |
| CSV and TSV *(new since 0.5.0)* | Yes | No | csv, tsv | No |
| GNU Gettext | Yes | No | po, pot | No |
| Go *(new since 0.5.0)* | Yes | Yes | go | Yes |
| Haskell | Yes | No | hs | No |
| HTML | Yes | No | html, xhtml | No |
| Java | Yes | Yes | java | Yes |
| JavaScript | Yes | Yes | js | Yes |
| JSX *(new since 0.5.0)* | Yes | No | jsx | No |
| LaTeX | Yes | No | tex | No |
| LilyPond *(new since 0.5.0)* | Yes | No | ly, ily | No |
| OCaml | Yes | No | ml, mli | No |
| OpenGL Shading Language | Yes | No | glsl | Yes |
| Perl | Yes | No | pl | No |
| PHP | Yes | No | php | No |
| Python | Yes | Yes | py | Yes |
| Robot Framework *(new since 0.5.0)* | Yes | No | robot | No |
| Ruby | Yes | No | rb | Yes |
| Rust *(new since 0.5.0)* | Yes | No | rs, rlib | No |
| Scala | Yes | No | scala | No |
| SQL | Yes | No | sql | Yes |
| Swift *(new since 0.5.0)* | Yes | Yes | swift | Yes |
| TypeScript *(new since 0.5.0)* | Yes | Yes | ts, tsx | Yes |
| XML | Yes | No | xml, jspx | No |

If you are missing support for a language, patches or pull requests are highly welcome. Adding support for comments or metrics is very easy and briefly described in issue [#59](/ejwa/gitinspector/issues/59).

## Using git config to configure gitinspector (new since 0.3.0)
Options in gitinspector can be set using git config. Consequently, it is possible to configure gitinspector behavior globally (in all git repositories) or locally (in a specific git repository). It also means that settings will be permanently stored. All the long options that can be given to gitinspector can also be configured via git config (and take the same arguments).

To configure how gitinspector should behave in all git repositories, execute the following git command:

<code>git config --global inspector.*option* *setting*</code>

To configure how gitinspector should behave in a specific git repository, execute the following git command (with the current directory standing inside the repository in question):

<code>git config inspector.*option* *setting*</code>

## Windows support

If you want to run gitinspector under Windows, there are a few things to consider. Refer to the following page for more information: http://docs.python.org/using/windows.html
