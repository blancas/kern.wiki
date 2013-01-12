Parsers are high-order functions that are applied indirectly to the input text. We start with various ways to execute primitive parsers using functions designed for interactive development.
```clojure
(use 'blancas.kern.core)
```
Loading the library with `use` makes it easier if you'll be typing. Now let's parse a digit:
```clojure
(run digit "123")
;; \1
```
`run` prints the result of the parsing; the rest of the input is left unprocessed. You can look at the parser state with the `run*` function:
```clojure
(run* digit "123")
;; {:input (\2 \3),
;;  :pos {:src "", :line 1, :col 2},
;;  :value \1,
;;  :ok true,
;;  :empty false,
;;  :user nil,
;;  :error nil}
```
`run*` prints the parser state after the parser `digit` was applied. The fields are as follows:

<table>
<tr><td>input</td><td>the input text as a sequence</td></tr>
<tr><td>pos</td><td>the parser's position within the input</td></tr>
<tr><td>value</td><td>the result of the parsing</td></tr>
<tr><td>ok</td><td>whether the parsing was successful</td></tr>
<tr><td>empty</td><td>whether the parser consumed any input</td></tr>
<tr><td>user</td><td>any arbitrary client data</td></tr>
<tr><td>error</td><td>a list of error-message records</td></tr>
</table>

The full form of both `run` functions take an additional name for the input and a value, for use by a custom parser.
```clojure
(run* digit "123" "repl" {:foo 1 :bar 2})
;; {:input (\2 \3),
;;  :pos {:src "repl", :line 1, :col 2},
;;  :value \1,
;;  :ok true,
;;  :empty false,
;;  :user {:foo 1, :bar 2},
;; :error nil}
```
Functions `runf` and `runf*` perform similar duties but with input coming from a file.
```clojure
$ cat file
abc

(runf letter "file")
;; \a

(runf* letter "file")
;; {:input (\b \c \newline),
;;  :pos {:src "file", :line 1, :col 2},
;;  :value \a,
;;  :ok true,
;;  :empty false,
;;  :user nil,
;;  :error nil}
```
