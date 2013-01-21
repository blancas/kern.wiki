The facilities for working with expressions come in two forms: evaluation and parsing. The first group contains parsers that produce results by applying operators to operands and produce a final result as a calculator would. The second group has parsers that return a data structure representing operators and operands in a hierarchy that corresponds to the rules of precedence and associativity that the grammar defines. 

The expressions supported by Kern are binary infix, and unary prefix and postfix.

In this tutorial we'll cover parsers of the first form. There are two dimensions for evaluating an expression. One is precedence, which determines which operators evaluate first, the typical case being multiplication and division running before addition and subtraction. The other is associativity, which determines how the operations are grouped. We start with associativity as it is the simpler case.

Expression parsers are located in the `blancas.kern.expr` namespace. `core` is always needed; `c-style` provides lexer parsers that skip over whitespace and comments.
```clojure
(use 'blancas.kern.core
     'blancas.kern.lexer.c-style
     'blancas.kern.expr)
```

## Chain Left

The combinator `chainl1` that takes two parsers as arguments; one is for reading operands and the other for reading operators. Actually, it can work on even a single operand, though it's not very useful:
```clojure
(run (chainl1 dec-lit add-op) "99")  ;; 99
```
It starts paying off when we have a binary operator.
```clojure
(run (chainl1 dec-lit add-op) "3 + 4")  ;; 7
```
In this case, operands are just decimal literals parsed with `dec-lit`. Parser `add-op` (for additive operators) accepts a plus or minus sign and returns the corresponding Clojure function to be applied on the operands. `chainl1` owes its name to three reasons. One, it will chain operations as it find more to work on; two, associates to the left; three, it expects to read at least one operand. In the current example we can chain addition and subtraction:
```clojure
(run (chainl1 dec-lit add-op) "15 + 20 + 4 - 13")  ;; 26
```
`chainl1` associates to the left, thus the above input expression would be equivalent to:

    ((15 + 20) + 4) - 13

Another operator parser is `mul-op` for multiplication, division, and modulo (*, /, %).
```clojure
(run (chainl1 dec-lit mul-op) "5 * 10 * 2 / 4")  ;; 25
```
In the above call, all operators have the same precedence and the associativity is left to right:

    ((5 * 10) * 2) / 4
 
The combinator `chainl` works like `chainl1` but takes a default value. This parser works in cases where the input expression is optional. If no operand is found in the input, the default value is returned.
```clojure
(run (chainl dec-lit mul-op 737) "foo")  ;; 737
```

## Custom Operator Parsers

You may write your own parser for infix binary operators. For example, we may define *%%* as a *percent* operator; the first operand is the amount and the second is the ratio. (Note than *%* is already used by the predefined `mul-op` parser for *modulo*.)
```clojure
(defn percent-fun [n x]
  "Computes x percent of n."
  (quot (* n x) 100))

(def percent-op
  "Parses the percent operator %%."
  (bind [c (times 2 (sym \%))] (return percent-fun)))

(run (chainl1 dec-lit percent-op) "300 %% 20")  ;; 60
```

## Chain Right

The combinator `chainr1` works like `chainl1` but associates to the right. For associative operators, like addition and multiplication, this makes no difference.
```clojure
(run (chainr1 dec-lit add-op) "5 + 8 + 10")  ;; 23
(run (chainr1 dec-lit mul-op) "5 * 8 * 10")  ;; 400
```
`chainr1` parsers the input expressions grouping operands starting from the right.

    5 + (8 + 10)
    5 * (8 * 10)

There is a big difference, however, for operators that are not associative, like subtraction and division. In the following examples `chainr1` gives the wrong result:
```clojure
(run (chainl1 dec-lit add-op) "15 - 8 - 2")  ;;  5 --> (15 - 8) - 2 = 7 - 2 = 5
(run (chainr1 dec-lit add-op) "15 - 8 - 2")  ;;  9 --> 15 - (8 - 2) = 15 - 6 = 9

(run (chainl1 dec-lit mul-op) "48 / 12 / 2")  ;;  2 --> (48 / 12) / 2 = 4 / 2 = 2
(run (chainr1 dec-lit mul-op) "48 / 12 / 2")  ;;  8 --> 48 / (12 / 2) = 48 / 6 = 8
```
Thus we should be mindful of the rules or conventions regarding operator associativity. `chainr1` is necessary for operators that are well-known to associate to the right, like power (^), assignment (=), and conditional expressions (?).

    a ^ b ^ c  ==  a ^ (b ^ c)
    a = b = c  ==  a = (b = c)
    b1 ? v1 : b2 ? v2 : v3  ==  b1 ? v1 : (b2 ? v2 : v3)

The predefined `pow-op` parser supports the power-of (^) operator. According to convention we use `chainr1` to make it associate to the right.
```clojure
(run (chainr1 dec-lit pow-op) "10^2^3")  ;; 1.0E8
```
The combinator `chainr` works like `chainr1` but takes a default value. This parser works in cases where the input expression is optional. If no operand is found in the input, the default value is returned.
```clojure
(run (chainr float-lit add-op 3.1416) "xyz")  ;; 3.1416
```

## Unary Prefix and Postfix Operators

Parsing prefix and postfix operators works in a similar way to the binary operators, including the ability to chain them. The predefined operator parser `uni-op` supports prefix logical negation (!) and unary minus (-). There are no predefined postfix operator parsers.

The combinator `prefix1` that takes two parsers as arguments; one is for reading operands and the other for reading operators. Like `chainl1`, it can work on even a single operand:
```clojure
(run (prefix1 dec-lit uni-op) "99")  ;; 99
```
The prefix operators can be parsed on single or chained applications.
```clojure
(run (prefix1 dec-lit uni-op) "-100")  ;; -100
(run (prefix1 dec-lit uni-op) "--100")  ;; 100
```
The combinator `prefix` works like `prefix1` but takes a default value. This parser works in cases where the input expression is optional. If no operand is found in the input, the default value is returned.
```clojure
(run (prefix float-lit uni-op 3.1416) "xyz")  ;; 3.1416
```
To illustrate the use of postfix opertors, we can define one similar to C's increment. Note that `postfix1` allows the chaining of operations.  
```clojure
(def plus-one (bind [op (times 2 (sym \+))] (return inc)))
(run (postfix1 dec-lit plus-one) "5++")  ;; 6
(run (postfix1 dec-lit plus-one) "5++++")  ;; 7
```
The combinator `postfix` works like `postfix1` but takes a default value. This parser works in cases where the input expression is optional. If no operand is found in the input, the default value is returned.
```clojure
(run (postfix dec-lit plus-one -1) "xyz")  ;; -1
```
