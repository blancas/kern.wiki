The facilities for working with expressions come in two forms: evaluation and parsing. The first group contains parsers that produce results by applying operators to operands and produce a final result as a calculator would. The second group has parsers that return a data structure representing operators and operands in a hierarchy that corresponds to the rules of precedence and associativity that the grammar defines. 

The expressions supported by Kern are binary infix, and unary prefix and postfix.

In this tutorial we'll cover parsers of the first form. There are two dimensions for evaluating an expression. One is precedence, which determines which operators evaluate first, the typical case being multiplication and division running before addition and subtraction. The other is associativity, which determines how the operations are grouped. We start with associativity as it is the simpler case.

Expression parsers are located in the `blancas.kern.expr` namespace.
```clojure
(use 'blancas.kern.core
     'blancas.kern.lexer.c-style
     'blancas.kern.expr)
```
The combinator `chainl1` that takes two parsers as arguments; one is for reading operands and the other for reading operators. Actually, it can work on even a single operand, though it's not very useful:
```clojure
(run (chainl1 dec-lit add-op) "99")  ;; 99
```
It starts paying off when we have a binary operator.
```clojure
(run (chainl1 dec-lit add-op) "3 + 4")  ;; 7
```
