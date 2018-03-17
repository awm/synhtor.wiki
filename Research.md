This page collects some (non-exhaustive) information about syntax highlighting in several popular editors and related tools.

# Editors/Highlighters

* Atom
* Brackets
* Eclipse
* Emacs
* Gedit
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

# Notes

* Atom, Sublime Text, TextMate, and VS Code all use a closely related structure for syntax definitions, though they vary in format (CSON/JSON, YAML, Property List).  Some details for each follow:
  * https://flight-manual.atom.io/hacking-atom/sections/creating-a-grammar/
  * https://manual.macromates.com/en/language_grammars
  * https://www.sublimetext.com/docs/3/syntax.html
  * https://code.visualstudio.com/docs/extensions/themes-snippets-colorizers#_adding-a-new-language-colorizer
* Brackets uses CodeMirror modes, which are language parsers implemented in JavaScript:
  * https://github.com/adobe/brackets/wiki/Language-Support
  * http://codemirror.net/doc/manual.html#modeapi
* Visual Studio and Eclipse implement syntax highlighting as custom plugins to the IDE using languages such as C#, and Java:
  * http://help.eclipse.org/oxygen/index.jsp?topic=/org.eclipse.platform.doc.isv/guide/editors_highlighting.htm
  * https://docs.microsoft.com/en-us/visualstudio/extensibility/walkthrough-highlighting-text
  * https://docs.microsoft.com/en-us/visualstudio/extensibility/internals/implementing-syntax-coloring
* Xcode uses plugins based on the (poorly documented) xclangspec format.  Some examples:
  * https://github.com/apollographql/xcode-graphql/blob/master/GraphQL.xclangspec
  * https://github.com/bastos/lua-xcode-coloring/blob/master/Lua.xclangspec
  * https://github.com/golang/go/blob/release-branch.go1.3/misc/xcode/4/go.xclangspec
