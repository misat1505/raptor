# Memory management

Chosen at compile time:

| Mode    | Default | Behaviour                          |
| ------- | ------- | ---------------------------------- |
| `arc`   | yes     | Automatic reference counting       |
| `leak`  | no      | Allocate with `malloc`, never free |

```bash
./bootstrap/raptor --memory arc  file.rp
./bootstrap/raptor --memory leak file.rp
```

Both are built directly on libc; the helpers are emitted into each program's IR.
Source: `src/backend/llvm/arc.rp`, `ir-builder.rp`, `compiler-core.rp`.

The language-level rules (what is copied and what is shared) are the same in both
modes; see
[Value and reference semantics](language.md#value-and-reference-semantics).

## What lives where

Numbers, `bool` and `char` are plain values in registers and stack slots. `str`,
vectors, structs and enums are heap objects referred to by pointer.

## Object header (`arc`)

Every managed object has 16 bytes in front of the pointer:

```text
p - 16   i64 refcount     negative = immortal
p -  8   ptr drop         releases children, or null
p        object
```

In `leak` mode there is no header.

## Object layouts

Offsets are from `p`.

**String**

```text
0    i64 size          bytes, without the terminator
8    bytes ..., NUL    p + 8 is a valid C string
```

**Vector** (32 bytes, with a separate data buffer)

```text
0    i64 kind          0 = plain 8-byte values, 1 = managed pointers, 2 = bytes
8    ptr data
16   i64 length
24   i64 capacity
```

Elements take 8 bytes each, except `char[]`, which stores one byte per element.

**Struct** (`(fields + 1) * 8` bytes)

```text
0 …           one 8-byte slot per field, in declaration order
fields * 8    i64, set to 1 (not used by ARC, which counts in the header)
```

**Enum** (24 bytes)

```text
0    i64, set to 1 (not used by ARC)
8    i64 tag           position of the variant in the declaration
16   i64 / ptr payload
```

A variant without a payload is not allocated: each is one immortal constant
shared by all uses.

## Runtime helpers

| Function        | Purpose                                                        |
| --------------- | -------------------------------------------------------------- |
| `rt_alloc`      | Allocate header and object, refcount 1                         |
| `rt_retain`     | Increment; ignores null and immortal objects                   |
| `rt_release`    | Decrement; at zero run `drop` and `free`                       |
| `rt_drop_vec`   | Release elements and the data buffer                           |
| `rt_str_copy`   | Copy a string                                                  |
| `rt_str_unique` | Private copy of a string before writing to it                  |
| `rt_vec_copy`   | Shallow vector copy (retains managed elements under `arc`)     |
| `drop.struct.*`, `drop.enum.*` | Release a type's managed members                |
| `copy.struct.*` | Shallow struct copy                                            |

## Ownership rules (`arc`)

- A **new value** (literal, call result, concatenation) arrives with one
  reference owned by whoever stores it.
- Storing a **borrowed** value (variable, field, element) retains it. Strings are
  copied instead.
- Owned locals are released at the end of their scope, and on `return`, `break`,
  `continue` and `lift`.
- **Parameters borrow.** The caller keeps ownership and releases temporaries
  after the call.
- `return local;` moves the local's reference to the caller.
- A `match` binding of a managed payload holds its own reference for the arm.
- Assignment releases the old value after the new one is stored.

## String optimisation

`let s = "literal";` binds an immortal constant without copying. A private copy
is made only before `s` is written to in place (`s[0] = 'x'`) or lent out with
`&s`.

## Limits

- **Reference cycles are never freed.** Break them by hand if memory matters.
- Reference counts are not atomic; there is no threading.
- Strings received from `extern` functions are copied; the C allocation is left
  to the library.

## Checking for leaks

The test runner runs successful cases under Valgrind when it is installed:

```bash
./scripts/run-tests.sh
```
