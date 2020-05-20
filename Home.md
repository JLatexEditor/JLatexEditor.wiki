# What is JLatexEditor

JLatexEditor is a cross-platform open source LaTeX editor. The editor is in constant development. It is well-tested on Linux and Mac OS X, but has to be considered pre-alpha version, and only for experimental use for Windows.

The set of useful shortcuts to write LaTeX in JLatexEditor faster can be configured via the `Settings` menu. 

## Default Shortcuts
JLatexEditor has several default shortcuts implemented for the user convenience that are not visible in the menu. Here is the list of them:

 * set the main document by **double clicking** (left mouse button) on the tab
 * completion (`control+space`) of
   * LaTeX commands
   * BibTeX entries after `\cite{}`
   * labels after `\ref{}` and `\eqref{}`
   * referenced labels after `\label{}`
   * directories and files after `\include{}`, `\input{}`, `\includegraphics{}`, and `\bibliography{}`
   * words
   * entries in BibTeX files
 * expansion of [wiki:LiveTemplates live templates] (`tab` after template name)
 * quick help for LaTeX commands (`control+q` on a LaTeX command)
 * quick jump to element definition under cursor (`control+b`) (works with file names, labels, user defined commands, and bibtex key)
 * correction of misspellings (`alt+enter`)
 * (un)comment code (`control+d` / `control+shift+d`)
 * (un)indent code (`tab` / `shift+tab`)
 * switch to previous / next tab (`alt+left` / `alt+right`)
 * go to previous / next differences in a diff view (`alt+up` / `alt+down`)

Other shortcuts can be configured via the Settings menu. 