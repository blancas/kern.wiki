In this tutorial we'll write a custom parser for a function call in the following form:

    funcall ::=  fname '(' (arg (, arg)*)* ')' ';'

    arg ::=  string | number | boolean

The result of the parsing should be a map with the following structure:

    { :fname "function name" :args [arg1 arg2 ... argn] }

We want to allow for whitespace and comments, so we'll use the C-style lexer.

```clojure
(use '[blancas.kern.core]
      '[blancas.kern.lexer.c-style])
```
By convention, Kern parsers that don't take any arguments are defined with `def` to save typing and avoid clutter, so that's how we'll define our parser. Fortunately, the lexer library offers parsers for all the parts of the syntax; our job is to put it together in a sequence.

`identifier` parses the function name.
`parens` parses input in parenthesis, like our argument list.
`comma-sep` parses a comma-separated list of items.
`semi` parses a semicolon.

## Sequencing and Binding

You may have seen the usage of the sequencing parser `<*>`. As a reminder:
```clojure
(run (<*> upper digit) "U2")  ;; [\\U \\2]
```
While this works, it's difficult to grab the results when there's more input to parse. What we really need is a couple of things. One is a way to sequence helper parsers and access their results directly. The other is a way to prepare our parser's result value. The second part is easier: use the `return` parser, which always produces what is given. The first one is done with special bindings.

Instead of listing a sequence of parsers, we use a syntax similar to that of `let`. To illustrate the sample above, we could do:
```clojure
(bind [x upper
       y digit]
  (return (str "first " x " then " y)))
```
This is similar to the above, but we specify that the result of the parser `upper` be bound to *x* and that the result of the parser `digit` be bound to *y*. Note that the above form is already a custom parser that we can run:
```clojure
(run
  (bind [x upper
         y digit]
    (return (str "first " x " then " y)))
  "U2")
;; "first U then 2"
```
