# Lexer

The lexer turns source bytes into tokens, one at a time, as the parser asks for
them.

Source: `src/frontend/lexer/lexer.rp`, `src/frontend/lexer/lazy-stream-reader.rp`,
token types in `src/frontend/tokens.rp`.

The compiler, the LSP backend, the formatter and the macro prelude all use it.

## Interface

```text
LazyStreamReader.new(&source, &OptionStr::Some(path))
Lexer.new(&reader, &LexerOptions { max_comment_length, max_identifier_length })
lexer.next(): ResultOptionToken
```

A `Token` has a `category` (`TokenCategory`), a `value` (`TokenValue`: `I64`,
`F64`, `String`, `Char` or `Null`) and a `span`.

## Character stream

`LazyStreamReader` hands out one byte at a time and tracks the position.

- The stream starts with a synthetic `STX` byte and ends with `ETX`. The parser
  consumes the `STX` token when it is created and requires `ETX` at the end of
  the program.
- `\r\n`, `\r` and `\n` are all reported as `\n`; byte offsets still count the
  original bytes.
- The lexer works on **bytes**, not Unicode code points. Non-ASCII text is fine
  inside strings and comments, but not in identifiers.

## Positions and spans

A `Position` holds `line` and `column` (both starting at 1), `offset` (bytes) and
the file name. A `Span` is a start and end position. Every later stage uses
spans for error underlines, runtime diagnostics, hovers and go-to-definition.

## Tokenising order

After skipping whitespace, a token starting with a letter goes straight to the
identifier/keyword path. Otherwise the lexer tries, in turn: punctuation,
operators, comment, string, character, number.

- Comments are recognised and dropped; the parser never sees them.
- Keywords are recognised by `keyword_category` (see the list in
  [grammar.md](grammar.md#reserved-words)).
- Identifiers start with an ASCII letter. A leading `_` is not allowed.

## Numbers

- Integers are accumulated as `i64`; a value above `i64::MAX` is an error.
- A leading zero followed by a digit is an error.
- `'` may separate digits (`1'000'000`) and must be followed by a digit.
- A `.` after the integer part makes an `f64`.

## Limits

| Option                  | Value used by the compiler |
| ----------------------- | -------------------------- |
| `max_comment_length`    | 500 bytes                  |
| `max_identifier_length` | 100 bytes                  |

Exceeding either is an error.

## Errors

Errors are returned as `LexerError { message, level, span }` through
`ResultOptionToken::Err`. The parser converts them to `ParserError` and stops.

Hard errors include: comment or identifier too long, integer overflow, leading
zeros, empty or unterminated character literal, an invalid escape in a character
literal, a newline inside a string, and an unexpected byte.

A few problems are only warnings. They are printed immediately and lexing
continues:

| Problem                          | What the lexer does              |
| -------------------------------- | -------------------------------- |
| A single `\|`                    | Treats it as `\|\|`              |
| Unknown escape inside a string   | Keeps the backslash and the byte |
| End of file inside a string      | Closes the string                |

## Skipping function bodies

`skip_braced()` advances to the brace that closes a block, stepping over
comments, strings and character literals, without building tokens. The parser
uses it in "skeleton mode", which the LSP backend turns on for files other than
the one being edited (see [parser.md](parser.md#skeleton-mode)).
