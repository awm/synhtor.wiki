This is the proposed design to meet the outlined [[requirements|Requirements]].

# Input Format

[YAML 1.2](http://www.yaml.org/spec/1.2/spec.html) is used for readability and
ease of editing.  The [Sublime Text syntax definition format](https://www.sublimetext.com/docs/3/syntax.html)
is used as the basis of the input format, with the following extensions and
changes.

Using the Sublime Text format has a number of advantages:

* It is fairly easy to read and understand.
* It provides a pool of already available syntax files that require little or no
  modification to be used by synhtor.
* Sublime has a syntax testing feature that can be used to evaluate newly
  created syntax files.

## Header

* The `name` field is the human-readable name of the language.  The header can
  also include a `type` field, which is a short name (a single word) to use when
  referencing the language in file names, variables, etc.  If the `type` field
  is absent, then the value is generated from the `name`, and vice versa.  If
  both are absent, then the syntax file name is used.
* In addition to `file_extensions`, the header may also include a `media_types`
  list, containing the media types (e.g. `text/html`) that correspond to the
  language.
* The header may also include a `first_line_match` field, which can either be a
  single regular expression, or a list of regular expressions that are matched
  against the beginning of the content to determine if the language applies.
  The Sublime Text format only supports the first of these two cases (a single
  regex).

**Example:**
```yaml
%YAML 1.2
---
type: xml   # Short name for programmatic identification.
name: XML   # Human-readable name for display purposes.
file_extensions:    # List of file extensions corresponding to this language,
    - xml           # without leading dot.
media_types:        # List of media types corresponding to this language.
    - text/xml
    - application/xml
first_line_match:   # List of regular expression(s) to match from the beginning
    - <\?xml\b      # of the first line of the content.
```
