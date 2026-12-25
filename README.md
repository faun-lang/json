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
  Error("missing JSON field `y`")
```

A document can also be read without a type for it. `get`, `at` and a leaf
decoder fail with the same `DecodeError`, so a path chains, and a parse
error says where it stopped:

```ruby
document : Json
document = Json.from_str("{\"user\":{\"tags\":[\"a\",\"b\"]}}").ok_or(Json.Null)

expect document.get("user").try_map(.get("tags")).try_map(.at(1)).try_map(.string().result()) ==
  Ok("b")
expect document.get("user").try_map(.get("name")).map_error(.message()) ==
  Error("missing JSON field `name`")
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
| Parse a message                         | 0.41× |
| Parse floats                            | 0.96× |
| Parse text with escapes                 | 0.76× |
| Parse a message, lean Rust tree         | 0.80× |
| Parse floats, lean Rust tree            | 1.23× |
| Parse text with escapes, lean Rust tree | 1.52× |
| Parse and decode records                | 1.70× |
| Encode records                          | 2.25× |
| Encode floats                           | 3.59× |
| Encode text with escapes                | 3.30× |
| Encode a message, indented              | 1.29× |

The parsing rows compare with `serde_json::Value`, which copies each string
and hashes each name. The lean tree does neither, as this library does not.
[The benchmark](https://github.com/faun-lang/benchmarks/tree/main/libraries/json)
has both programs. These figures need the compiler of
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
change) the patch version. Agents tag patch releases themselves when a merge
changes what users see; the minor version and 1.0 are the owner's decision.

## Decisions

- **Nothing is derived.** A codec is written out, one line for each
  member. It states every wire name, default and kind, so renaming a
  field in Faun does not change the format. A type's own decoder is found
  by its type through a `where` bound, as `inspect` is, so codecs compose
  and the library blesses no protocol.
- **Text is named for what it is.** `encode` writes a tree as JSON
  text, and an error's `message` describes it in words. Neither is
  `inspect`, which writes a value as Faun source does, so a `Json` or an
  error is not spliced into a string by itself: a splice names the text
  it wants, `"${value.encode()}"` or `"${error.message()}"`.
- **A codec is checked by a round trip.** A codec names each wire key
  twice, once in each direction, and nothing checks that the two agree.
  An `expect` that encodes a value and decodes it again catches a key
  misspelled in one direction.
- **An object's fields are bound once, and decoders are called, not
  stored.** A Faun function is passed and called but never kept in a
  value, so decoders are not values to combine as Elm's are. Each read
  scans the members for its name and returns at once. The names that were
  read travel with the result, which is how the strict finish knows which
  members nothing read.
- **Each member says what its absence means:** an error, a default, or an
  explicit missing value.
- **Unknown and repeated members are errors by default.** A loose finish
  accepts them and reads the last of a name written twice, as `get` and
  most other parsers do.
- **An object is a list of its members.** It keeps their order and every
  name written twice, and most objects are small. To look up many names in
  a large one, decode it to a `Map` with `object_of`.
- **A decode error says where it failed,** as a path of field names and
  array indices.
- **The grammar is RFC 8259's exactly,** so `[1,]` and `01` are rejected.
  A parse error gives the line and column where parsing stopped.
- **Integers keep every digit.** A number without a fraction or an
  exponent is an `Int`, which is arbitrary precision. An identifier
  larger than 2^53 survives a round trip, where JavaScript and many
  libraries round it. A number with a fraction or an exponent is the
  nearest `F64`.
- **A document cannot stop the program.** Nested arrays and objects use the
  stack, so more than 512 levels are an error. So is a float too big to be
  finite, which could not be written back.
- **A float that is not finite is written `null`,** since it has no JSON
  spelling.
