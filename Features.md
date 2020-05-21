## Current Features

The list of current features includes:
* syntax highlighting:
    + red marking of undefined labels in `\ref`, non-existing .bib entries in `\cite`, and non-existing files in `\input`, ...
    + yellow marking of unused labels in `\label`
    + fast bracket identification (including highlighting of nested brackets)
    + user defined highlighting of LaTeX commands and their parameters 
* live spell checker (aspell and hunspell integration)
* multi-level completion of
    + LaTeX commands, environments, packages, and documentclasses (level 1 shows most frequently applied items, level 2 also the less frequent ones, and level 3 just all)
    + directories and files after `\input{`, `\include{`, and `\includegraphics{` (level 1 shows only suitable file types, level 2 all files) 
* completion of
    + bibtex entries after `\cite{`
    + labels after `\ref{`
    + referenced labels after `\label{`
    + package names after `\usepackage{`
    + environment names after `\begin{` and `\end{`
    + document class names after `\documentclass{`
    + bibliography styles after `\bibliographystyle{`
    + tikz packages after `\usetikzlibrary{`
    + beamer themes after `\usetheme{`, `\usecolortheme{`, `\usefonttheme{`, `\useinnertheme{`, `\useoutertheme{`
    + words which have already been used in the document 
* refactoring
    + command extraction: allows you to create a macro from existing LaTeX code
    + renaming of commands, labels, environments, and bibtex entries
    + realignment of table columns 
* [forward search](#fwd_search) and [inverse search](#inv_search)
* command templates and user defined live templates
* quick help for LaTeX commands
* LaTeX compiler integration
    + separate lists for errors, warnings, overfilled hboxes
    + jump to code position with one click
    + advanced LaTeX output parser (we usually point to the right error location) 
* diff integration (compare two files)
* version control
    + svn integration
    + local version history (see what you have changed in the last minutes, hours, and days) 
* show document structure and allow quick jump to sections
* quick jump to element under cursor (file, label, command, environment, bibtex entry)
* fast file creation: just press alt+enter over an non-exsisting file after an `\input{`, `\include{`, and `\includegraphics{` command
* shortcut for closing current environment
* new environments are closed automatically (if not yet done)
* automatic indentation when starting a new block (opening bracket, opening environment, continuing item text)
* support for scripting (Haskell) within LaTeX documents (svn version)
* tree magic helps to create beautiful tikz trees within seconds (svn version) 

![Tree magic feature](https://github.com/JLatexEditor/JLatexEditor/blob/wiki/assets/features/tree.png)

* [features by screenshots](#fscreen).

<a name="fscreen"></a>
## Features by screenshots 


 * syntax highlighting:
   * user configurable highlighting of LaTeX commands
   * fast bracket identification (including highlighting of nested brackets)
 ![Nested brackets feature](https://github.com/JLatexEditor/JLatexEditor/blob/wiki/assets/features/JLatexEditor_NestedBrackets.png)
 * live spell checker (aspell and hunspell integration)
 * completion of
   * LaTeX commands
   * bibtex entries after `\cite{}`
   * labels after `\ref{}`
   * directories and files after `\include{}` and `\input{}`
   * words
     ![JLE cite feature](https://github.com/JLatexEditor/JLatexEditor/blob/wiki/assets/features/JLatexEditor_Cite.gif)
 * command templates and user defined [Live Templates](https://github.com/JLatexEditor/JLatexEditor/wiki/Live-templates)
 * quick help for LaTeX commands
 * LaTeX compiler integration
   * separate lists for errors, warnings, overfilled hboxes
   * jump to code position with one click
   * advanced LaTeX output parser (we usually point to the right error location)
 * diff integration (compare two files)
 * version control
   * svn integration
   * local version history (see what you have changed in the last minutes, hours, and days)
     ![JLE svn up](https://github.com/JLatexEditor/JLatexEditor/blob/wiki/assets/features/JLatexEditor_SvnUp.gif)
 * show document structure and allow quick jump to sections
 * quick jump to file under cursor

<a name="fwd_search"></a>
## Forward Search 

Forward search allows you to jump from a certain position in your TeX project to the corresponding position in the dvi, ps, or pdf file.

### Set up document viewer
Several modern document viewers support the forward search, e.g.:
 * okular
 * kdvi
 * Skim
 * xdvi

If you are using one of these viewers, you can set up the forwards search in the JLatexEditor by choosing one of the viewers under _Settings -> Forward Search_.
For other viewers you have to specify the viewer command in the global.properties.  Thereto select _Settings -> Global Settings_ and search for _forward\ search.viewer_.  Here you can specify the command to open your favorite document viewer at a certain position.  Use
 * _%file_ to refer to the file name of the master TeX file without extension (e.g. use _%file.pdf_ to specify the generated pdf file)
 * _%texfile_ to refer to the TeX file you are currently working in
 * _%line_ to refer to the line number in the currently open TeX file

### Use the forward search 
The default shortcut for initiating the forward search is `control+shift+F`, but you can change the shortcut in the global.settings.


<a name="inv_search"></a>
## Inverse Search

The inverse search allows you to jump from a certain position in your dvi, ps, or pdf file to the corresponding position in your TeX sources.  A lot of document viewers support the inverse search, e.g.
 * kdvi
 * okular
 * Skim

### Set up inverse search in your document viewer

#### okular
Go to _Settings -> Configure Okular -> Editor_.  Choose ''Custom Text Editor'' and enter the following as editor command:
```sh
jlatexeditor "%f:%l"
```

You can initiate the inverse search by pressing `shift + left mouse button`.

#### kdvi
Go to _Settings -> Configure KDVI -> KDVI Specials_.  Choose _User-Defined Editor_ and enter the following as shell command:

```sh
jlatexeditor "%f:%l"
```

#### Skim 
Go to _Skim -> Preferences -> Sync_.  For _PDF-Tex Sync Support_ choose _Custom_ and for _Command_ enter:

```sh
jlatexeditor
```
and for _Arguments_ enter:
```sh
"%f:%l"
```

## Work in progress

* multi-language support (partially available) 
* for more features and fixed coming soon, see [the list of ​open tickets for milestone 0.3 ](https://web.archive.org/web/20161029221958/https://jle.cc/trac/JLatexEditor/query?status=assigned&status=new&status=accepted&status=reopened&group=status&milestone=0.3)