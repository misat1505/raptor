# Grammar

The concrete syntax accepted by the parser in `src/frontend/parser/`. The parser
sources are the authority; this page summarises them. For meaning and examples,
see the [language guide](language.md).

Notation: `{ x }` is zero or more, `[ x ]` is optional, `|` is a choice, quoted
text is literal.

## Program

```ebnf
program = { interface_declaration
          | extend_block
          | struct_declaration
          | enum_declaration
          | function_declaration
          | extern_function_declaration
          | top_level_statement } ;

top_level_statement = import_declaration
                    | assignment_or_call, ";"
                    | let_statement
                    | if_statement
                    | while_statement
                    | for_statement
                    | switch_statement
                    | match_statement ;
```

`return`, `break`, `continue` and `lift` cannot appear directly at the top
level. `import` can appear **only** there.

## Declarations

```ebnf
function_declaration = "fn", identifier, "(", [ parameters ], ")",
                       ":", return_type, block ;

extern_function_declaration = "extern", "fn", identifier, "(", [ parameters ], ")",
                              ":", return_type, [ "as", identifier ], ";" ;

parameters  = parameter, { ",", parameter } ;
parameter   = [ "&" ], type, identifier ;
return_type = type | "void" ;

struct_declaration = "struct", identifier, [ derives ], [ implements ],
                     "{", [ struct_member, { ",", struct_member } ], { method }, "}", ";" ;
struct_member      = type, identifier ;

enum_declaration = "enum", identifier, [ derives ], [ implements ],
                   "{", [ enum_member, { ",", enum_member } ], { method }, "}", ";" ;
enum_member      = identifier, [ "(", type, ")" ] ;

derives    = "derives", identifier, { ",", identifier } ;
implements = "implements", identifier, { ",", identifier } ;

method            = "fn", identifier, "(", [ method_parameters ], ")",
                    ":", return_type, block ;
method_parameters = "self", [ ",", parameters ] | parameters ;

extend_block = "extend", type, "{", { method }, "}", ";" ;

interface_declaration = "interface", identifier, "{", { method_signature }, "}", ";" ;
method_signature      = "fn", identifier, "(", [ signature_parameters ], ")",
                        ":", return_type ;
signature_parameters  = "self", [ ",", signature_parameter_list ]
                      | signature_parameter_list ;
signature_parameter_list = signature_parameter, { ",", signature_parameter } ;
signature_parameter   = [ "&" ], type ;

import_declaration = "import", string_literal, ";" ;
```

`self` is an ordinary identifier that is treated specially when it is the first
method parameter.

## Types

```ebnf
type           = ( primitive_type | identifier ), { "[", "]" } ;
primitive_type = "i8" | "i16" | "i32" | "i64"
               | "u8" | "u16" | "u32" | "u64"
               | "f64" | "bool" | "char" | "str" ;
```

## Statements

```ebnf
block = "{", { statement }, "}" | statement ;

statement = assignment_or_call, ";"
          | let_statement
          | if_statement
          | while_statement
          | for_statement
          | switch_statement
          | match_statement
          | return_statement
          | lift_statement
          | "break", ";"
          | "continue", ";" ;

let_statement    = let_declaration, ";" ;
let_declaration  = "let", identifier, [ ":", type ], "=", value_expression ;
value_expression = expression | match_statement | if_statement ;

assignment_or_call = identifier, { accessor }, "=", value_expression
                   | identifier, { accessor }, compound_operator, expression
                   | identifier, "(", [ arguments ], ")"
                   | identifier, { accessor }, method_call ;

compound_operator = "+=" | "-=" | "*=" | "/=" | "%=" ;
accessor          = "[", expression, "]" | ".", identifier | method_call ;
method_call       = ".", identifier, "(", [ arguments ], ")" ;

return_statement = "return", [ expression ], ";" ;
lift_statement   = "lift", expression, ";" ;
```

When the `value_expression` of a `let` or `=` is a `match` or `if`, the
terminating `";"` is optional.

A call result cannot be assigned to (`a.get() = 1;` is rejected), and a
statement cannot start by chaining on a free function call (`make().run();`).

### Conditionals and loops

```ebnf
if_statement    = "if", "(", condition, ")", block, [ "else", block ] ;
while_statement = "while", "(", condition, ")", block ;

condition = expression, [ [ "not" ], "matches", pattern ] ;
pattern   = identifier, "::", identifier, [ "(", identifier, ")" ] ;

for_statement = "for", "(", [ let_declaration ], ";", expression, ";",
                [ assignment_or_call ], ")", block ;

switch_statement  = "switch", "(", switch_expression, { ",", switch_expression }, ")",
                    "{", { switch_case }, "}" ;
switch_expression = expression, [ ":", identifier ] ;
switch_case       = "(", expression, ")", "->", block ;

match_statement = "match", "(", expression, ")", "{", [ match_body ], "}" ;
match_body      = match_arm, { ",", match_arm }, [ ",", rest_arm ]
                | rest_arm ;
match_arm       = pattern, block ;
rest_arm        = "rest", block ;
```

`if (a matches E::V)` and `while (a matches E::V)` are rewritten into `match`
by the parser. A pattern after `not matches` cannot bind a payload.

## Expressions

```ebnf
expression      = and_expression, { "||", and_expression } ;
and_expression  = relation, { "&&", relation } ;
relation        = additive, [ relation_operator, additive ] ;
additive        = multiplicative, { ( "+" | "-" ), multiplicative } ;
multiplicative  = cast, { ( "*" | "/" | "%" ), cast } ;
cast            = unary, [ "as", type ] ;
unary           = [ "-" | "!" ], factor ;

relation_operator = "==" | "!=" | "<" | "<=" | ">" | ">=" ;

factor = literal
       | "(", expression, ")"
       | vector_literal
       | struct_literal
       | enum_literal
       | name_expression ;

name_expression = identifier, [ "(", [ arguments ], ")" ], { accessor } ;

vector_literal = "[", [ expression, { ",", expression } ], "]" ;

struct_literal = identifier, "{", [ field_value, { ",", field_value } ], "}" ;
field_value    = identifier, [ ":", expression ] ;

enum_literal = identifier, "::", identifier, [ "(", expression, ")" ] ;

arguments = argument, { ",", argument } ;
argument  = [ "&" ], expression ;
```

Accessors can only follow a name or a free function call, not a literal or a
parenthesised expression. No list allows a trailing comma.

## Lexical grammar

```ebnf
identifier = letter, { letter | digit | "_" } ;
letter     = "a" … "z" | "A" … "Z" ;
digit      = "0" … "9" ;

literal         = integer_literal | float_literal | "true" | "false"
                | string_literal | char_literal ;
integer         = "0" | non_zero_digit, { [ "'" ], digit } ;
integer_literal = integer ;
float_literal   = integer, ".", digit, { [ "'" ], digit } ;

string_literal = '"', { character | escape }, '"' ;
char_literal   = "'", ( character | escape ), "'" ;
escape         = "\", ( "n" | "r" | "t" | '"' | "\" | "e" | "0" ) ;

comment = "#", { any character except newline } ;
```

### Reserved words

```text
as       bool     break    char     continue  derives  else     enum
extend   extern   f64      false    fn        for      i8       i16
i32      i64      if       implements         import   interface
let      lift     match    matches  not       rest     return   str
struct   switch   true     u8       u16       u32      u64      void
while
```
