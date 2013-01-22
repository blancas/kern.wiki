The expressions supported by Kern make use of binary infix, and unary prefix and postfix operators. The predefined parsers come in two forms depending on the desired result: evaluation or data structures. In this tutorial we'll cover parsers of the second form. Their names end with an asterirsk and have a usage similar to those that return a computed result.

Both type of parsers are intended to evaluate expressions. The reason for having a second set of parsers that return an abstract syntax tree (AST) is that this is more efficient when evaluations may be done many times, as in the case of a programming language. This way we parse the text just once and afterwards reuse the results.

Expression parsers are located in the `blancas.kern.expr` namespace. `core` is always needed; `c-style` provides lexer parsers that skip over whitespace and comments.
```clojure
(use 'blancas.kern.core
     'blancas.kern.lexer.c-style
     'blancas.kern.expr)
```

## Chain Left

The combinator `chainl1*`, like its counterpart `chainl1`, reads either an operand or a sub-expression and associates to the left. It takes a token and two parsers; the token identifies the AST node; the first parser reads the operands and the other reads the operators. Reading a single operand is important when we define operator precedence, since reading operands is delegated to sub-expressions.
```clojure
(run (chainl1* :bin-op dec-lit add-op) "99")  ;; 99
```
It starts paying off when we have a binary operator.
```clojure
(run (chainl1* :bin-op dec-lit add-op) "3 + 4")
;; {:token :bin-op,
;;  :op #<...>,
;;  :left 3,
;;  :right 4}

```
The resulting AST node is suitable for running the expression through an interpreter, as opposed to compilation or language-to-language translation. Field `:token` refers to the operator, in this case a binary operator. The value of field `:op` is the actual function parsed by `add-op`, thus an interpreter routine might produce a value like so:
```clojure
(defn calc [s]
  (let [ast (value (chainl1* :bin-op dec-lit add-op) s)]
    ((:op ast) (:left ast) (:right ast))))

(calc "3 + 4")  ;; 7
(calc "5 - 3")  ;; 2
```
In this example it wasn't necessary to check for the type of the expression. In more elaborate cases, the value of the `:token` field, in this case `:bin-op`,  would determine how the evaluation form must be constructed.

The combinator `chainl*` works like `chainl1*` but takes a default value. This parser works in cases where the input expression is optional. If no operand is found in the input, the default value is returned.
```clojure
(run (chainl* :bin-op dec-lit mul-op 737) "foo")  ;; 737
```

## Chain Right

The combinator `chainr1*` works like `chainl1*` but associates to the right. For associative operators, like addition and multiplication, this makes no difference.
```clojure
(run (chainr1* :bin-op dec-lit add-op) "5 + 8 + 10")
;; {:token :bin-op,
;;  :op #<...>,
;;  :left 5,
;;  :right
;;   {:token :bin-op,
;;    :op #<...>,
;;    :left 8,
;;    :right 10}}

```
`chainr1*` parsers the above input expression grouping operands starting from the right.

    5 + (8 + 10)

Thus we should be mindful of the rules or conventions regarding operator associativity. 

The combinator `chainr*` works like `chainr1*` but takes a default value. This parser works in cases where the input expression is optional. If no operand is found in the input, the default value is returned.
```clojure
(run (chainr* :bin-op float-lit add-op 3.1416) "xyz")  ;; 3.1416
```

## Unary Prefix and Postfix Operators

Parsing prefix and postfix operators works in a similar way to the binary operators, including the ability to chain them. The predefined operator parser `uni-op` supports prefix logical negation (!) and unary minus (-). There are no predefined postfix operator parsers.

The combinator `prefix1*` takes a token value and two parsers; the token identifies the AST node; the first parser reads an operand and the second one reads an operator. Like `chainl1*`, it can work on a single operand:
```clojure
(run (prefix1* :pre dec-lit uni-op) "99")  ;; 99
```
The prefix operators can be parsed on single or chained applications.
```clojure
(run (prefix1* :pre dec-lit uni-op) "-100")
;; {:token :pre, :op #<...>, :right 100}
(run (prefix1* :pre dec-lit uni-op) "--100")
;; {:token :pre,
;;  :op #<...>,
;;  :right
;;   {:token :pre, 
;;    :op #<...>, 
;;    :right 100}}

```
The combinator `prefix*` works like `prefix1*` but takes a default value. This parser works in cases where the input expression is optional. If no operand is found in the input, the default value is returned.
```clojure
(run (prefix* :pre float-lit uni-op 3.1416) "xyz")  ;; 3.1416
```
The combinator `postfix1*` takes a token value and two parsers; the token identifies the AST node; the first parser reads an operand and the second one reads an operator. This parser also supports chained operations.
```clojure
(def plus-one (bind [op (times 2 (sym \\+))] (return inc)))
(run (postfix1* :post dec-lit plus-one) "5++")
;; {:token :post, :op #<...>, :left 5}
```
The combinator `postfix*` works like `postfix1*` but takes a default value. This parser works in cases where the input expression is optional. If no operand is found in the input, the default value is returned.
```clojure
(run (postfix* :post dec-lit plus-one -101) "xyz")  ;; -101
```
