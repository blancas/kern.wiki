A parser combinator takes one or more parsers and controls how, or whether, each parser is applied for a the work it does. Kern's predefined combinators provide generic functionality like sequencing, repetition, selection, and bracketing.

`skip-ws` skips all whitespace characters at the start of the input text.
```clojure
(run (skip-ws letter) "\t \n x")  ;; \\x
```
`<|>` allows for alternative parsers to be tried in order, as long as failing parsers don't consume any input. Stops and succeeds with the first parser that succeeds; fails if all alternatives fail or with the first failure that consumes input.
```clojure
(run (<|> digit letter) "x")  ;; \\x
(run (<|> digit letter) "9")  ;; \\9
(run (<|> digit letter tab) "?")
;; line 1 column 1
;; unexpected \\?
;; expecting digit, letter or tab
```
`>>` applies one or more parsers; keeps only the last result.
```clojure
(run (>> digit digit letter) "91x")  ;; \\x
```
`<<` applies one or more parsers; keeps only the first result.
```clojure
(run (<< upper (sym* \\-) digit digit) "F-16")  ;; \\F
```
`<$>` applies the given parser on the input; then applies the given function on the parsed value and returns the result.
```clojure
(run (<$> #(* % %) dec-num) "12")  ;; 144
```
`<*>` Applies two or more parsers in sequence; returns a vector of the results.
```clojure
(run (<*> dec-num tab oct-num tab hex-num) "737\t747\tA340")  ;; [737 \\tab 487 \\tab 41792]
```
`<:>` Look-ahead parser; on failure it returns the parser state as having consumed no input.
```clojure
(:input (parse (<:> float-num) "5005.a"))  ;; (\\5 \\0 \\0 \\5 \\. \\a)
```
`many` applies a parser zero, one, or more times until it fails. Since this failure tells when to stop, `many` still succeeds.
```clojure
(run (many letter) "123")  ;; []
(run (many letter) "xyz")  ;; [\\x \\y \\z]
```
`many1` applies a parser one or more times until it fails. `many1` will fail if it can't apply the supplied parser at least once; otherwise it succeeds.
```clojure
(run (many1 letter) "xyz")  ;; [\\x \\y \\z]
(run (many1 letter) "123")
;; line 1 column 1
;; unexpected \\1
;; expecting letter
```
`optional` succeeds if the supplied parser succeeds or if it fails consuming no input.
```clojure
(run (<+> (optional (sym* \-)) dec-num) "-45")  ;; "-45" optional succeeds
(run (<+> (optional (sym* \-)) dec-num) "45")   ;; "45"  optional fails, consumes no input
(run (<+> (optional float-num) letter) "45.A")  ;; optional fails, consumes input
;; line 1 column 4
;; unexpected \\A
;; expecting digit
```