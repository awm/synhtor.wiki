The goal of this project is to produce a tool that can convert a language syntax
definition in a single, well-specified format into implementation-specific
descriptions that are as closely equivalent as possible to each other and to the
source.  It will not be possible to cover all features in all cases due to the
limitations of each output format, so a best-effort approach should be taken to
achive reasonable results.

# Requirements

* Each input language specification shall be a human-readable text file.
* Output files shall be as human readable and editable as possible within the
  constraints of the output format, to allow for manual adjustment after
  generation if desired.
* An input specification shall allow both file patterns and mime types to be
  provided to match content to the syntax file.
* An input specification shall allow tokens to be identified using a regular
  expression format.
  * Token matching shall be dependent on the current scopes in effect.
* An input specification shall allow a scope to be associated with a matched
  token.
  * The scope shall be used to identify the context in which the token occurs.
  * A scope may begin and end with a single token, or begin with one token and
    end with a later one.
* An input specification shall allow style information to be provided and mapped
  to a pattern identifying one or more scopes.
  * Depending on the output format, the style information may or may not be
    used.
  * It shall be possible to specify the following style properties:
    * Background colour.
    * Forground (text) colour.
    * Bold, italic, underline, or normal text styling.
