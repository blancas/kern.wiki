### Release 0.6.1
* Added profiles to lein project; removed samples from distribution jar.

### Release 0.6.0

#### Fixes
* Parser ending with (many p) may result in :empty as true.
* Haskell-style identifier parser not using :identifier-start configuration.
* Functions (parser-file) and (run-f) ignoring encoding argument.

#### Enhancements
* Allow reserved words to act as delimiters.
* Two-arity version of (between) if open/close is the same parser.
* New parser: mark, for punctuation marks.
* New parser: predict, if it succeeds it consumes no input.
