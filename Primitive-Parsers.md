We call primitive parsers those that process a single character or word. These parsers are building the blocks of the parser combinators, some of which we'll also see in this tutorial since not much can be done without them.

`any-char` accepts the next character in the input.
```clojure
(run any-char "x")  ;; \\x
```
`letter` accepts any lowercase or uppercase letter.
```clojure
(run letter "z")  ;; \\z
```
`lower` accepts any lowercase letter.
```clojure
(run lower "a")  ;; \\a
```
`upper` accepts any uppercase letter.
```clojure
(run upper "M")  ;; \\M
```
`white-space` accepts a whitespace character.
```clojure
(run white-space "\t")  ;; \\tab
```
`space` accepts a space character.
```clojure
(run space " ")  ;; \space
```
`tab` accepts a tab character.
```clojure
(run tab "\t")  ;; \\tab
```
`digit` accepts a decimal digit character.
```clojure
(run digit "9")  ;; \\9
```
`hex-digit` accepts a hex digit character.
```clojure
(run hex-digit "F")  ;; \\F
```
`oct-digit` accepts an octal digit character.
```clojure
(run oct-digit "7")  ;; \\7
```
`alpha-num` accepts any letter or digit.
```clojure
(run (many alpha-num) "9A")  ;; [\\9 \\A]
```
