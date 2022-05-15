# Overview

Query Expression is a shorthand for queries on MongoDB.

# Literals

Query Expression supports following types of literals:

- strings, quoted with `'` or `"` for normal use, `` ` `` for escaped string
- integer
- float, in forms of decimal fraction
- boolean, given with `true` and `false`, case-insensitive
- None, given with `none` or `null`, case-insensitive
- datetime or timestamp, given in forms of:
  - yyyy-mm-dd
  - mm/dd/yyyy
  - [+|-|][integral interval value][unit, H|M|S|d|m|y]
- ObjectId, prefxing with `$id:`

All unquoted strings, when not maching any of operators and not in the form of a function call, will be interpreted as a string literal.

# Operators

- `=` for omitted equal comparision
- `>`, `<`, `>=`, `<=`, `!=` for arithmetic comparision
- `%` for regular expression matching (`'$regex'`)
- `%%` for text search (`'$search'`)
- `=>` and `;` for concatenating lists or forming a list from elements
- `|` for logical _or_
- `&` for logical _and_

NB: `;` and `=>` are different when the operand is a list. `a; [b]` will give `[a, [b]]` while `a => [b]` will give `[a, b]`. We recommend to use `=>` when describing aggregation pipeline.

# Brackets

- `[` and `]` marks the starting and ending of a list
- `(` and `)` marks a literal, a dict, or a function call

# Use of Comma `,`

Use of comma in Query Expression is tricky for that it is (in most cases) essentially a logical _and_. However, as conditions referring to different fields can be merged into one dict, `(field1=val1, field2=val2)` can represent a dict like `{'field1': 'val1', 'field2': 'val2'}`. We use this in function calls. For instance, `replaceAll(input=$content, replacement='@', find='#')`.

However, when commas are placed directly in a list, marked with `[]`, it will be interpreted as a `;` operator. Therefore, `[a, b, c]` is equivalent to `[a; b; c]`. This do not influence commas placed in nested `()` brackets as is the case for function calls or dicts. `[a, (x=1, y=2)]` will give `['a', {'x': 1, 'y': 2}]`.

# External Function

Query Expression may call external function registered to the parser. The external function should accept one optional parameter, be it a `MongoOperand`, a dict, or a above-listed literal value, and returning a dict or above-listed literal value.

For example, the following external function returns currently logined user name:

```python
def _me(param=''):
    return request.user
```

# Error Handling

For unmatched brackets, function calls, and other types of syntactical error, an `EvaluationError` will be raised, containing the position of the operator where unrecoverable error take place. For errors like dismatching type conversion, native errors will be raised or None will be returned.
