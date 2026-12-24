# valk-toml

TOML 1.1 (and strict 1.0) for [Valk](https://valk-lang.dev): ergonomic high-level config
decoding/encoding alongside zero-copy, streaming, allocation-light performance APIs. Purely
written in Valk with zero `@unsafe` and no external dependencies.

Requires Valk 0.12.0 or newer.

## Install

```
vman install github.com/0xlorenz/valk-toml
```

## Quick start (Simple APIs)

```rust
use toml

class Server {
    host: String ("127.0.0.1")
    port: uint (8080)
}

class Settings {
    name: String
    debug: bool (false)
    server: Server
}

fn main() {
    let settings = toml.decode_file_to[Settings]("config.toml", deny_unknown_fields: true) ! panic(E.message)
    println(settings.server.port)

    let text = toml.encode_of(settings)
    println(text)
}
```

Every field of the class must be in the file, unless it is nullable or has a default. The
error names the key: `'server.host' is missing`, `'server.port' should be an integer that fits the
field`, or `'server.typo' is an unknown field` when `deny_unknown_fields: true` is enabled. A
syntax error also sets `E.line` and `E.column` pointing to the start of the offending token.

### Field tags & custom hooks

Field metadata tags customize how fields are encoded and decoded:

```rust
class Server {
    host: String ("127.0.0.1") `toml: "bind-host"`
    port: uint (8080)
    tls_cert: ?String (null) `toml: "tls-cert", omitempty`
    cached_addr: String ("") `toml: "-"`
}
```

- `` `toml: "name"` `` or `$tag(toml: "name")`: maps the field to a different TOML key.
- `` `toml: "-"` `` or `$tag(toml: "-")`: skips the field on encode and fills its default value on decode.
- `$tag(omitempty)` (or `` `toml: "name", omitempty` ``): omits zero, empty, or null values on encode, and allows missing keys on decode when the field has a default value.
- `$tag(default)`: allows missing keys on decode using the field's default value without omitting on encode.

Custom types can implement public TOML hooks:
- `to_toml() toml.Value` / `static from_toml(value: toml.Value) SELF !toml.Error`
- `to_toml_string() String` / `static from_toml_string(raw: String) SELF !toml.Error`
- `to_json_string()` / `from_json_value(value: json.Value)` (also supported for JSON interop)

Supported containers include `Array`, `HashMap` (String and integer keys), `FlatMap` (String
and integer keys), `HashSet`, `Deque`, and integer- or string-backed `enum` types.

### Dynamic & lossless documents

- **JSON-compatible**: `toml.decode(text)` returns a `json.Value` (dates/times stay as their
  original text), and `toml.encode(document)` writes one back out. `toml.Value.from_json(jv)`
  and `val.to_json()` convert between `json.Value` and `toml.Value`.
- **Lossless TOML**: `toml.parse(text)` returns a `toml.Value` preserving native `toml.Date`,
  `toml.Time`, `toml.LocalDateTime`, and `toml.OffsetDateTime` values alongside strings,
  integers, floats, booleans, arrays, and tables. Supports dotted path lookup and mutation
  (`get_path`, `has_path`, `set_path`, `remove_path`), table/array mutation (`set`, `remove`,
  `push`, `set_at`), deep `merge`, `clone`, and structural `==`. `toml.encode_value(value)`
  writes dates and times back unquoted.
- **Formatting options**: Pass `toml.EncodeOptions` (`sort_keys`, `compact`, `inline_tables`,
  `multiline_strings`, `pretty_arrays`) to any `encode*` or `write_file*` function.
- **Files & streams**: `decode_file`, `decode_file_to`, `parse_file`, `read_file`,
  `decode_reader`, `decode_reader_to`, `parse_reader`, and `read_reader` stream with bounded
  `max_bytes` enforcement and return a `toml.ReadError` (`.io(io.IoError)` or
  `.toml(toml.Error)`). Write files directly with `write_file`, `write_file_of`, and
  `write_file_value`.

## High-performance APIs

Alongside the simple `String` APIs, `valk-toml` provides safe, allocation-light primitives:

- **Zero-copy `local &[u8]` inputs**: `decode`, `decode_to`, `parse`, `read`, `validate`, and
  `Scanner.new` all accept `String` or borrowed `local &[u8]` (`ByteBuffer`, byte slices).
- **Zero-copy `View`**: `toml.read(text)` parses into a compact flat-arena `View` with no
  `json.Value` boxing, no `HashMap` allocations for small tables, zero-copy slicing for
  unescaped strings on `String` inputs, zero-allocation dotted path lookup (`get_path`,
  `has_path`), callback iteration (`each_entry`, `each_item`), and direct encoding
  (`view.encode`, `view.encode_into`):
  ```rust
  let view = toml.read(text) ! panic(E.message)
  let port = view.get_path("server.port").int
  let host = view["server"]["host"].string
  ```
- **Reusable handles**: `toml.Parser` and `toml.Encoder` retain internal scratch buffers and
  configuration across calls with `reset()`.
- **Fast validation**: `toml.validate(text)` validates UTF-8, TOML syntax, duplicate
  keys/tables, and DoS limits without materializing value trees.
- **Streaming `Scanner`**: `toml.Scanner.new(text)` is a zero-copy pull-parser yielding
  `toml.Event` tokens in O(depth) memory without allocating a document tree, with `reset()`,
  `reuse(text)`, and `skip_value()`.
- **Streaming & buffer-reusing encoders**:
  - `encode_into(value, writer)` / `encode_of_into(value, writer)` / `encode_value_into(value, writer)` write directly into `ByteBuffer` or any `io.Writer`.
  - `encode_in(value, out_slice)` / `encode_of_in(value, out_slice)` / `encode_value_in(value, out_slice)` encode into a caller-provided `local mut &[u8]` buffer.
- **Direct typed encoding & decoding**: `decode_to[T]` decodes directly from the compact `Doc`
  without building a `json.Value` tree, and `encode_of(value)` writes `T` directly into a
  single output buffer with push/pop path tracking.

## Native dates and times

- `toml.Date` (`YYYY-MM-DD`) — with ordering (`<`, `<=`, `>`, `>=`, `compare`), `unix_seconds`,
  `from_unix_seconds`, `from_datetime`, `is_leap_year`, `day_of_year`, `day_of_week`, and
  zero-alloc `format_in` / `format_into`.
- `toml.Time` (`HH:MM:SS[.fffffffff]`, including leap second `60` and nanosecond precision) —
  with ordering, `total_seconds`, `total_nanoseconds`, `from_datetime`, and `format_in` /
  `format_into`.
- `toml.LocalDateTime` (`YYYY-MM-DDTHH:MM:SS[.fffffffff]`) — with ordering, `unix_seconds`,
  `unix_millis`, `from_unix_seconds`, `with_offset`, `from_datetime`, and `format_in` /
  `format_into`.
- `toml.OffsetDateTime` (`YYYY-MM-DDTHH:MM:SS[.fffffffff](Z|±HH:MM)`) — with UTC-instant
  ordering, `same_instant`, `to_utc`, `to_offset`, `unix_seconds`, `unix_millis`,
  `from_unix_seconds`, `from_datetime`, and `format_in` / `format_into`.
- `time.DateTime`: accepts TOML `Date` (midnight UTC), `LocalDateTime` (treated as UTC), and
  `OffsetDateTime` (converted to UTC; leap second `60` is clamped to `59` since `time.DateTime`
  does not represent leap seconds), and encodes as ISO-8601 UTC.

## Safety & DoS limits

All parsers and encoders enforce safe defaults against untrusted input:

- `max_depth` (default `256`, clamped to `512`): bounds nesting across arrays, inline tables,
  dotted keys (`a.b.c = 1`), table headers (`[a.b.c]`), and array-of-tables headers.
- `max_bytes` (default `64 MiB`, `0` disables): bounds input size before parsing and while
  streaming from `io.Reader` / files.
- `max_entries` (default `1_000_000`, `0` disables): bounds total keys, tables, and array items.
- `strict_v1_0` (default `false`): rejects TOML 1.1 additions (`\e`, `\xHH`, multi-line inline
  tables, trailing commas in inline tables, and omitted seconds in times).
- **Encoder guards**: recursion depth cap (`512`) and cycle detection emit `"(too deep)"` or
  `"(recursion)"` without overflowing the coroutine stack, while encoding shared non-cyclic
  references in full. All `String` values are always quoted and escaped.

## Errors

`toml.Error` is a tagged union with variants `.syntax(message, line, column)`,
`.duplicate(message, line, column)` (a key or table given twice), and `.type(message)` (the
document does not fit the target type), with `E.message`, `E.line`, `E.column`, `E.to_string()`,
and `E.format_snippet(source)` (rendering line numbers, context lines, and a caret under the
offending column):

```rust
toml.decode(text) ! {
    println(E.format_snippet(text))
    return
}
```

## Notes

- Floats too large for a 64-bit IEEE-754 float, such as `1e400`, are rejected as syntax errors
  rather than silently converted to `inf`.
- TOML has no null type: `encode` omits null keys and writes nulls inside arrays as `""`. Use
  lossless `toml.Value` / `encode_value` when nulls are not needed.

## Development

`make test` runs the suite, `make example` runs the example, `make lint` checks the sources
with `--deny-warnings`, and `make docs` regenerates the API documentation.

## License

[MIT](LICENSE).
