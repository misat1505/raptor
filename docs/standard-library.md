# Standard library

There are two layers:

1. **Built-in functions**, always available, implemented by the compiler on top
   of libc.
2. **Library sources** in `stdlib/`, written in Raptor and added with `import`.

## Built-in functions

`T[]` below means a vector of any element type. A `&` means the argument must be
passed by reference.

### Console and process

| Function                 | Description                                                        |
| ------------------------ | ------------------------------------------------------------------ |
| `print(str): void`       | Write to stdout                                                    |
| `println(str): void`     | Write to stdout with a newline                                     |
| `input(str): str`        | Print the prompt, read one line (up to 4095 bytes) without newline |
| `cli_args(): str[]`      | Command-line arguments; element 0 is the program                   |
| `sleep_ms(i64): void`    | Sleep for the given number of milliseconds                         |

`input` returns an empty string at end of input.

### Files

| Function                          | Description                               |
| --------------------------------- | ----------------------------------------- |
| `read_file(str): str`             | Whole file; empty string if it cannot be read |
| `write_file(str, str): void`      | Create or overwrite                       |
| `append_file(str, str): void`     | Append                                    |
| `delete_file(str): void`          | Remove                                    |
| `exists_file(str): bool`          | Whether the path exists                   |

Failures are not reported. Check with `exists_file` where it matters.

```raptor
write_file("notes.txt", "one\n");
append_file("notes.txt", "two\n");
print(read_file("notes.txt"));
delete_file("notes.txt");
println(exists_file("notes.txt") as str);
```

### Strings and vectors

| Function                           | Method form | Description                  |
| ---------------------------------- | ----------- | ---------------------------- |
| `str_len(str): i64`                | `s.size()`  | Length in bytes              |
| `str_to_char_vector(&str): char[]` |             | Copy the bytes into a vector |
| `char_vector_to_str(&char[]): str` |             | Build a string from bytes    |
| `vector_push(&T[], T): void`       | `v.push(x)` | Append one element           |
| `vector_size(&T[]): i64`           | `v.size()`  | Number of elements           |
| `vector_extend(&T[], &T[]): void`  | `v.ext(&w)` | Append all of `w` to `v`     |
| `vector_stringify(T[]): str`       |             | Readable text form           |

`vector_stringify` formats numbers, booleans and strings, including nested
vectors of them. It does not format structs or enums; use `derives Debug`.

```raptor
let text = "abc";
let chars = str_to_char_vector(&text);
chars.push('d');
println(char_vector_to_str(&chars));
println(vector_stringify([[1, 2], [3]]));
```

### TCP

| Function                       | Description                                        |
| ------------------------------ | -------------------------------------------------- |
| `tcp_listen(i64 port): i64`    | Listen on all IPv4 interfaces; returns a socket    |
| `tcp_accept(i64 sock): i64`    | Wait for a client; returns its socket              |
| `tcp_connect(str, i64): i64`   | Connect to an IPv4 address or `"localhost"`        |
| `tcp_read(i64 sock): str`      | One `recv` of up to 4096 bytes; `""` on error/end  |
| `tcp_write(i64, str): void`    | Send the string                                    |
| `tcp_close(i64): void`         | Close the socket                                   |

Hostnames other than `localhost` are not resolved. One `tcp_read` does not
promise a whole message. See `examples/tcp-server.rp` and
`examples/tcp-client.rp`.

## `StringBuilder`

`StringBuilder` is defined by the compiler in every program, so its name cannot
be reused. Prefer it to repeated `+=` when assembling long text.

| Method                            | Description                    |
| --------------------------------- | ------------------------------ |
| `StringBuilder.new()`             | Empty builder                  |
| `push_char(char)`                 | Append a byte                  |
| `push_str(&str)`                  | Append a string                |
| `push_char_vector(&char[])`       | Append a byte vector           |
| `push_builder(&StringBuilder)`    | Append another builder         |
| `to_string(): str`                | Copy the content into a string |

```raptor
let sb = StringBuilder.new();
let part = "abc";
sb.push_str(&part);
sb.push_char('!');
println(sb.to_string());
```

## Importing library sources

There is no library search path. The import is relative to your file, like any
other:

```text
# from a file in examples/
import "../stdlib/string.rp";
import "../stdlib/vector.rp";
```

## `stdlib/string.rp`

### `str`

| Group      | Methods                                                                                  |
| ---------- | ---------------------------------------------------------------------------------------- |
| Inspect    | `is_empty()`, `is_blank()`, `first()`, `last()`, `char_at(i)`                            |
| Search     | `index_of(str)`, `last_index_of(str)`, `index_of_char(char)`, `last_index_of_char(char)` |
| Test       | `contains(str)`, `contains_char(char)`, `starts_with(str)`, `ends_with(str)`             |
| Compare    | `equals(str)`, `equals_ignore_case(str)`                                                 |
| Count      | `count(str)`, `count_char(char)`                                                         |
| Slice      | `substring(start, end)`, `split(sep)`, `remove_prefix(str)`, `remove_suffix(str)`        |
| Trim       | `trim()`, `trim_left()`, `trim_right()`, `remove_whitespace()`                           |
| Case       | `to_lower()`, `to_upper()`, `capitalize()`, `uncapitalize()`                             |
| Build      | `replace_first(old, new)`, `replace_all(old, new)`, `reverse()`, `repeat(n)`             |
| Pad        | `pad_left(length, char)`, `pad_right(length, char)`                                      |
| Numbers    | `is_i64()`, `to_i64()`, `is_hex()`, `to_hex_i64()`                                       |

Behaviour worth knowing:

- Methods return new strings; the original is unchanged.
- `substring` clamps its bounds; `end` is exclusive.
- `first`, `last` and `char_at` return `'\0'` when there is no such byte.
- Searches return `-1` when nothing is found.
- `split("")` returns the whole string as one element.
- `to_i64` and `to_hex_i64` return `0` for invalid input.

### `char`

`is_digit`, `is_hex_digit`, `is_letter`, `is_lower`, `is_upper`,
`is_alphanumeric`, `is_whitespace`, `to_lower`, `to_upper`, `to_digit`,
`to_hex_digit` (the last two return `-1` for other characters). All are ASCII
only.

### `i64`

`to_str()`, `to_digit_char()` (for 0 to 9, otherwise `'\0'`).

## `stdlib/vector.rp`

Raptor has no generics, so each element type has its own methods.

| Method                                          | `str[]` | `i64[]` | `bool[]` |
| ----------------------------------------------- | :-----: | :-----: | :------: |
| `contains(x)`, `count(x)`                       |   yes   |   yes   |   yes    |
| `is_empty()`, `first()`, `last()`               |   yes   |   yes   |          |
| `index_of(x)`, `last_index_of(x)`               |   yes   |   yes   |          |
| `copy()`, `reverse()`, `distinct()`             |   yes   |   yes   |          |
| `take(n)`, `skip(n)`, `slice(start, end)`       |   yes   |   yes   |          |
| `concat(&other)`                                |   yes   |   yes   |          |
| `remove_at(i)`, `remove_value(x)`               |   yes   |   yes   |          |
| `insert_at(i, x)`, `join(sep)`, `concat_all()`  |   yes   |         |          |
| `sum()`, `min()`, `max()`, `average()`          |         |   yes   |          |
| `sort()`, `sort_desc()`                         |         |   yes   |          |
| `reverse_in_place()`, `swap(a, b)`              |         |   yes   |          |
| `all(expected)`, `any(expected)`, `negate()`    |         |         |   yes    |

Only `reverse_in_place` and `swap` modify the vector; the others return a new
value. `first`, `last`, `min` and `max` of an empty vector return `""` or `0`.
Sorting is a bubble sort.

`i64[]` also declares the static functions `fill`, `range` and `range_step`,
which cannot be called with the current syntax (see
[limitations.md](limitations.md)).
