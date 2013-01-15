Lexer refers to lexical analysis, typically in the context of a programming language, or a subset like JSON. Kern's lexer library offers predefined combinators for parsing literal values of the usual data types. It can also handle whitespace, comments (regular or nested), and line-continuation. As a convention, all parsing functions in the `lexer` namespace will end their work by skipping over any whitespace and comments, thus leaving the input ready for the next parser. Because of that, client code must clear any such content at the start of the parsing.

Because of differences between languages or even personal preferences, the lexer library can be configured on various parameters:

<table>
<tr><td>comment-start</td><td>A string that marks the start of a block comment.</td></tr>
<tr><td>comment-end</td><td>A string that marks the end of a block comment.</td></tr>
<tr><td>comment-line</td><td>A string that marks the start of a line comment.</td></tr>
<tr><td>nested-comments</td><td>Whether the lexer accepts nested comments; a boolean.</td></tr>
<tr><td>identifier-start</td><td>A parser for the start of an identifier.</td></tr>
<tr><td>identifier-letter</td><td>A parser for the subsequent characters of an identifier.</td></tr>
<tr><td>reserved-names</td><td>A list of names that cannot be identifiers.</td></tr>
<tr><td>case-sensitive</td><td>Whether tokens are case-sensitive; a boolean.</td></tr>
<tr><td>line-continuation</td><td>A parser for the token that concatenates two lines.</td></tr>
<tr><td>trim-newline</td><td>Treats newline character(s) as whitespace.</td></tr>
</table>

The library can be configured by setting any of the above fields in a definition record and calling a function that return the configured functions. To make this process easier, there are predefined namespaces with configurations that comply with C, Java, Haskell, and the Shell, plus a basic one that supports no comments.

The following sample usage follows the Java specifications for literals and comments; the parser are defined in the namespace `blancas.kern.lexer.java-style`. Note that most of these parsers are more capable versions of primitive parsers and combinators in the `blancas.kern.core` namespace.

`trim` removes any leading whitespace and comments.
```clojure
(:input (parse trim "/* here we go */\\n\\nXYZ"))  ;; (\\X \\Y \\Z)
```
`lexeme` applies the supplied parser; then calls `trim` on the input.
```clojure
(:input (parse (lexeme digit) "9   0"))  ;; (\\0)
```
*The rest of the parsers will skip any whitespace and comments after the input they consume.*

`sym` parses the specified character; the comparison is case-sensitive.
```clojure
(run (sym \\:) ":foo")  ;; \\:
```
`new-line` parses a new-line character.
```clojure
(run new-line "\\n")  ;; \\newline
```
`one-of` succeeds if the next character is in the supplied string.
```clojure
(run (one-of "$@*") "@ref")  ;; \\@
```

