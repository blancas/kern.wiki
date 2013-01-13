Numeric parsers return values of the appropriate numeric type, not strings. These parsers support fewer numeric formats than those in the `lexer` namespace and won't skip over whitespace or comments. As such, they're intended for data formats or as lower-level support functions. The following sample usage calls function `value`, which returns the actual number.

`dec-num` parsers a decimal integer and returns a boxed long.
```clojure
(value dec-num "8086")  ;; 8086
```
`oct-num` parsers an octal integer and returns a boxed long. A leading zero is optional.
```clojure
(value oct-num "747")  ;; 487
```
`hex-num` parsers a hex integer and returns a boxed long. Note that the prefix 0x is not allowed.
```clojure
(value hex-num "FEED")  ;; 65261
```
`float-num` parser a floating-point number and returns a boxed double. Scientific notation is not allowed (but it is in the `lexer` namespace with `float-lit`).
```clojure
(value float-num "3.1415927")  ;; 3.1415927
(value float-num "0.333")  ;; 0.333
(value float-num "747")  ;; 747.0
```
