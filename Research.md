This page collects some (non-exhaustive) information about syntax highlighting
in several popular editors and related tools.

# Editors/Highlighters

* Atom
* Brackets
* Eclipse
* Emacs
* Gedit (and GtkSourceView widget)
* GNU Source-highlight
* highlight.js
* Kate
* Nano
* Prism
* Pygments
* Rainbow
* Scintilla (used by several editors including SciTE and Notepad++)
* Sublime Text
* SyntaxHighlighter
* TextMate
* Vim
* Visual Studio
* Visual Studio Code
* Xcode

# Sources

* Atom, Sublime Text, TextMate, and VS Code all use a closely related structure
  for syntax definitions, though they vary in format (CSON/JSON, YAML, Property
  List).  Some details for each follow:
  * https://code.visualstudio.com/docs/extensions/themes-snippets-colorizers#_adding-a-new-language-colorizer
  * https://flight-manual.atom.io/hacking-atom/sections/creating-a-grammar/
  * https://manual.macromates.com/en/language_grammars
  * https://www.sublimetext.com/docs/3/syntax.html
* Visual Studio and Eclipse implement syntax highlighting as custom plugins to
  the IDE using languages such as C#, and Java:
  * http://help.eclipse.org/oxygen/index.jsp?topic=/org.eclipse.platform.doc.isv/guide/editors_highlighting.htm
  * https://docs.microsoft.com/en-us/visualstudio/extensibility/internals/implementing-syntax-coloring
  * https://docs.microsoft.com/en-us/visualstudio/extensibility/walkthrough-highlighting-text
* Xcode uses plugins based on the (poorly documented) xclangspec format.  Some
  examples:
  * https://github.com/apollographql/xcode-graphql/blob/master/GraphQL.xclangspec
  * https://github.com/bastos/lua-xcode-coloring/blob/master/Lua.xclangspec
  * https://github.com/golang/go/blob/release-branch.go1.3/misc/xcode/4/go.xclangspec
* Emacs language modes are written in Emacs Lisp:
  * http://ergoemacs.org/emacs/elisp_syntax_coloring.html
  * https://www.emacswiki.org/emacs/ModeTutorial
* GtkSourceView and Kate use different XML language definition files:
  * https://developer.gnome.org/gtksourceview/stable/pt03.html
  * https://docs.kde.org/trunk5/en/applications/katepart/highlight.html
* GNU Source-highlight uses another format of definition file:
  * https://www.gnu.org/software/src-highlite/source-highlight.html#Language-Definitions
* Highlight.js, Prism, Rainbow, SyntaxHighlighter, and Brackets (via CodeMirror
  modes) all implement language parsers in JavaScript:
  * http://alexgorbatchev.com/SyntaxHighlighter/manual/brushes/custom.html
  * http://codemirror.net/doc/manual.html#modeapi
  * http://highlightjs.readthedocs.io/en/latest/language-guide.html
  * http://prismjs.com/extending.html#language-definitions
  * https://github.com/adobe/brackets/wiki/Language-Support
  * https://github.com/ccampbell/rainbow
* Nano uses a regex-based syntax highlighting subset of its configuration file
  format:
  * https://www.nano-editor.org/dist/v2.9/nanorc.5.html#SYNTAX%20HIGHLIGHTING
* Pygments uses lexers written in Python with a collection of regexes:
  * http://pygments.org/docs/lexerdevelopment/
* Scintilla lexers are written directly in C++:
  * http://www.scintilla.org/ScintillaDoc.html
* Vim has many features for syntax files, which can be written in vimscript:
  * http://learnvimscriptthehardway.stevelosh.com/chapters/45.html
  * http://vimdoc.sourceforge.net/htmldoc/syntax.html

# Common Features

Most syntax handlers share a set of common features:

* A method of identifying the types of applicable content by file name matching,
  mime type, or scanning the contents of the file.
* A method of identifying the different lexical tokens in the scanned content,
  either by using some form of pattern matching or by using a state machine
  (which is really all that pattern matching is for the most part).
* A method of classifying the tokens into different groups.

In addition, they may also provide:

* A method of identifying the scope of various features of the content, for
  example brace and tag matching.
* The ability to apply other lexers to certain scopes within the content (the
  common example is JavaScript embedded in HTML).
* Styles and/or colour schemes to apply to different token classes or scopes.
  Often these may be defaults that a user can override in other configuration
  settings.
