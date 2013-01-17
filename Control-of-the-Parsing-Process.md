When we have multiple data objects to extract from a text, it is useful to break the parsing job into smaller pieces; both for modularity and for identifying any patterns of repetition. What keeps a parser going are its subordinate parsers working on repeating patterns in the text, which may vary from single characters to complex constructs. Kern offers various combinators that will apply one or more parsers as long as they succeed, such as `many`, `sep-by`, `comma-sep`, `semi-sep` and several others.

Let's start with this simple text: /Users/blancas/dev/tools. The result should be a list of path segments and we'll ignore things like root directory or trailing slashes. The repeating pattern is straight-forward: a slash and a name. Since we don't need the slash, we use the `>>` operator, which applies all its parsers but only returns the result of the last one:
```clojure
(>> (sym \\/) (field "/"))

(run (>> (sym \\/) (field "/")) "/Users")  ;; "Users"
```
Now we an define out operator by repeating the pattern:
```clojure
(def path
  "Parses a path and produces a list of segments."
  (many1 (>> (sym \\/) (field "/"))))

(run path "/Users/blancas/dev/tools")  ;; ["Users" "blancas" "dev" "tools"]
```

## Collection vs. Evaluation

A parser may construct a new value or return a data structure populated with the parsed data. It is possible that both kinds of parsers coexist as parts of a bigger parsing process, which itself may be of either type.
