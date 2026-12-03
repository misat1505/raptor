# Derive macros

The macro expander runs between import resolution and the semantic checker. It
adds the built-in `StringBuilder` type and generates methods for `derives`.

Source: `src/macro-expander/`.

```raptor
enum Role derives Debug, Json, Clone {
    Admin,
    Guest(str)
};

struct User derives Debug, Json, Clone {
    i64 id,
    str name,
    Role[] roles
};

let user = User { id: 1, name: "Ada", roles: [Role::Admin, Role::Guest("x")] };

println(user.debug());
println(user.json_encode());

let copy = user.clone();
copy.roles.push(Role::Admin);
println(user.roles.size() as str);
```

Output:

```text
User { id: 1, name: "Ada", roles: [Role::Admin, Role::Guest("x")] }
{"id":1,"name":"Ada","roles":["Admin",{"Guest":"x"}]}
2
```

## Generated methods

| Derive  | Methods                                                              |
| ------- | -------------------------------------------------------------------- |
| `Debug` | `debug(): str`, `debug_sb(&StringBuilder): StringBuilder`            |
| `Json`  | `json_encode(): str`, `json_encode_sb(&StringBuilder): StringBuilder` |
| `Clone` | `clone(): T` (deep copy)                                             |

The `_sb` forms append to an existing builder, which avoids building temporary
strings for nested values.

Declaring a method with the same name as a generated one is an error.

## Member types

Every user type reachable through a member or payload must be printable,
encodable or cloneable too. It can satisfy this in one of these ways, shown for a
type named `MyType`:

| Derive  | Accepted                                                                    |
| ------- | --------------------------------------------------------------------------- |
| `Debug` | `derives Debug`; method `debug` or `debug_sb`; function `my_type_debug` or `my_type_debug_sb` |
| `Json`  | `derives Json`; method `json_encode` or `json_encode_sb`; function `my_type_json_encode` or `my_type_json_encode_sb` |
| `Clone` | `derives Clone`; method `clone`; function `my_type_clone`                    |

Free functions take the value by reference: `fn my_type_debug(&MyType value): str`.

## Output format

- `Debug`: `Name { field: value }`, `Enum::Variant(value)`. Strings are in double
  quotes, characters in single quotes. A vector inside a vector is shown as
  `<vector>`.
- `Json`: structs become objects, a variant without payload becomes a string, and
  a variant with a payload becomes `{"Variant":payload}`. Nested vectors are
  encoded fully.
- **Neither format escapes string contents.** A string containing `"` or `\`
  produces invalid JSON.
- There is no JSON decoder.

## Other names after `derives`

A name that is not a built-in derive is treated as an interface: `derives Shape`
means the same as `implements Shape`. An unknown name is reported by the semantic
checker. An interface may not be called `Debug`, `Json` or `Clone`.

## How expansion works

The expander builds AST nodes directly (no source text is generated) and appends
them to the type's methods. `StringBuilder` is the exception: its source is
embedded in `prelude.rp`, parsed and added to the program.
