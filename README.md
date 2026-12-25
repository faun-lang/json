# json

JSON for [Faun](https://github.com/faun-lang/faun), as RFC 8259 writes it:
parse JSON text into a `Json` tree, render a tree as text, and decode a
tree into your own types or build one from them.

A record is written out to JSON and read back by a codec of one line a
member:

```ruby
import json {Json, Fields, Decode}

Point : {x: Int, y: Int}.(
  to_json : Point -> Json
  to_json(Point(point)) -> Json.object([
    ("x", Json.of_int(point.x)),
    ("y", Json.of_int(point.y)),
  ])

  from_json : Json -> Decode(Point)
  from_json(value) -> (
    fields = Fields.of(value)
    fields.finish(Decode.sequence.{
      x: fields.int("x").required(),
      y: fields.int("y").required(),
    }).map(Point)
  )

  equals : (Point, Point) -> Bool
)

expect Point({x: 1, y: -2}).to_json().encode() == "{\"x\":1,\"y\":-2}"
expect Json.decode_str("{\"x\":1,\"y\":-2}", Point.from_json) == Ok(Point({x: 1, y: -2}))
expect Json.decode_str("{\"x\":1}", Point.from_json).map_error(.message()) ==
  Error("missing field `y`")
```

A document can also be read without a type for it. `get`, `at` and a leaf
decoder fail with the same `DecodeError`, so a path chains, and a parse error
gives the line and column:

```ruby
document : Json
document = Json.from_str("{\"user\":{\"tags\":[\"a\",\"b\"]}}").ok_or(Json.Null)

expect document.get("user").try_map(.get("tags")).try_map(.at(1)).try_map(.string().result()) ==
  Ok("b")
expect document.get("user").try_map(.get("name")).map_error(.message()) ==
  Error("missing field `name`")
expect Json.decode_str("[1,]", Json.nat).map_error(.message()) ==
  Error("unexpected JSON token at line 1, column 4")
```

[`examples/round_trip.fn`](examples/round_trip.fn) has the record round
trip and its errors, [`examples/nested.fn`](examples/nested.fn) reads nested
values and changes an object, and [`examples/basic.fn`](examples/basic.fn)
shows a tagged union, a record holding other codecs, maps and `null`. The
[documentation](https://faun-lang.github.io/json/) lists the API.

## Speed

Each figure is how long this library takes, as a multiple of the time
[serde_json](https://docs.rs/serde_json) takes for the same work. Below 1 is
faster.

| Work                                    | Time  |
| --------------------------------------- | ----: |
| Parse a message                         | 0.43x |
| Parse floats                            | 0.95x |
| Parse text with escapes                 | 0.80x |
| Parse a message, lean Rust tree         | 0.85x |
| Parse floats, lean Rust tree            |  1.3x |
| Parse text with escapes, lean Rust tree |  1.6x |
| Parse and decode records                |  2.1x |
| Encode records                          |  3.0x |
| Encode floats                           |  2.6x |
| Encode text with escapes                |  3.1x |
| Encode a message, indented              |  1.3x |

The parsing rows compare with `serde_json::Value`, which copies each string
and hashes each name. The lean tree does neither, as this library does not.
[The benchmark](https://github.com/faun-lang/benchmarks/tree/main/libraries/json)
has both programs. Rust is built with link-time optimization, since Faun
optimizes a program and its libraries together. These figures need a compiler with
[faun#835](https://github.com/faun-lang/faun/pull/835).

## How to add to your project

Each [release](https://github.com/faun-lang/json/releases)'s notes give the
line to add to your package's `uses`.

## Releasing

Push a version tag. The release workflow tests the library, bundles it,
publishes the bundle on the tag's release, and publishes the documentation
that `faun docs` writes to GitHub Pages.

Versions follow semver as Faun reads it for 0.x: a breaking change bumps
the minor version, anything else (a new function, a fix, a documentation
change) the patch version.

## Decisions

You write each codec yourself, with one line for each member. The line gives the
member's name in the JSON, its default and its kind, so renaming a field in Faun
doesn't change the format. The library finds a type's decoder through a `where`
bound, in the same way as `inspect`, so you can use one codec inside another.

`encode` writes a tree as JSON text, and an error's `message` describes it in
words. `"${value}"` uses `inspect`, which writes the value as Faun source, so
that a failing `expect` can show it.

A codec has each name twice, once for reading and once for writing, and the
compiler can't check that they match. Write an `expect` that encodes a value and
decodes it again, to catch a name that is misspelled in one of them.

Elm has decoder values that you combine. Faun can't store functions, so here you
call decoders directly. Each read looks through the object's members for its
name. The result records which members you have read, so `finish` can tell which
were left.

For each member, you choose what happens if it's missing: an error, a default,
or an explicit missing value.

Unknown and repeated members are errors by default. `finish_loose` accepts them,
and takes the last value of a repeated name, as `get` and most other parsers do.

An object is a list of its members, in order, including any repeated names. Most
objects are small, so searching the list is fine. To look up many names in a
large object, decode it to a `Map` with `object_of`.

A decode error gives the path to the value, what was expected and what was
found, as in "`events[1].x`: expected an integer from 0 to 65535, found 70000".

The parser accepts exactly the grammar in RFC 8259, so `[1,]` and `01` are
rejected. A parse error gives the line and column where parsing stopped.

A number without a fraction or an exponent is an `Int`, which can be any size.
An identifier above 2^53 comes back unchanged, while JavaScript and many
libraries round it. A number with a fraction or an exponent becomes the nearest
`F64`.

Nested arrays and objects use the stack. A document with more than 512 levels is
an error, so that it can't overflow the stack and stop your program. A float too
large to be finite is also an error, because it couldn't be written back.

A float that isn't finite is written as `null`, because JSON has no way to write
it.

## License

[Zero-Clause BSD](LICENSE), as Faun is.
