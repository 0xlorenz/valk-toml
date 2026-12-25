# valk-toml

Fast, spec-compliant TOML 1.1 and 1.0 for Valk — typed config decoding, native dates, and zero-copy streaming with zero external dependencies.

**[Example](example/) · [API Reference](docs/api.md) · [Full API](docs/api-full.md)**

## Install

Requires Valk 0.12.0 or newer.

```sh
vman install github.com/0xlorenz/valk-toml
```

## Quick start

```rust
use toml

class Server {
    host: String ("127.0.0.1") `toml: "bind-host"`
    port: uint (8080)
    tls_cert: ?String (null) `toml: "tls-cert", omitempty`
}

class Settings {
    name: String
    debug: bool (false)
    server: Server
}

fn main() {
    let settings = toml.decode_file_to[Settings]("config.toml", deny_unknown_fields: true) ! {
        panic(E.message)
    }
    println(settings.server.host + ":" + settings.server.port)

    let text = toml.encode_of(settings)
    println(text)
}
```

Syntax and duplicate-key errors report exact locations and caret-annotated source snippets:

```rust
toml.decode(text) ! {
    println(E.format_snippet(text))
    return
}
```

## Highlights

- **Typed decoding & encoding** — Decode straight into classes, structs, enums, and containers (`Array`, `HashMap`, `FlatMap`, `HashSet`, `Deque`) with `toml` field tags, custom hooks, and `deny_unknown_fields`.
- **Dynamic & lossless documents** — Parse into JSON-compatible `json.Value` (`decode`) or lossless `toml.Value` (`parse`) with dotted path access/mutation, deep `merge`, structural `==`, and `EncodeOptions`.
- **Native dates & times** — First-class `Date`, `Time` (nanosecond precision + leap seconds), `LocalDateTime`, `OffsetDateTime`, and `time.DateTime` interop with ordering, Unix timestamps, and zero-alloc formatting.
- **Zero-copy & streaming** — Inspect flat-arena `View` (`toml.read`) with zero-copy strings, pull-parse in O(depth) memory via `Scanner`, validate without allocating (`validate`), or encode directly to `io.Writer` / `local mut &[u8]`.
- **Actionable diagnostics** — Tagged `toml.Error` (`.syntax`, `.duplicate`, `.type`) exposes `E.message`, `E.line`, `E.column`, and `E.format_snippet(source)`.
- **Hardened by default** — Pure Valk with zero `@unsafe`, strict TOML 1.0 mode (`strict_v1_0`), cycle-safe encoding, and configurable `max_depth`, `max_bytes`, and `max_entries` DoS limits.

<details>
<summary><strong>Ergonomic vs. high-performance APIs</strong></summary>

All parsing APIs accept both `String` and borrowed `local &[u8]` slices (`ByteBuffer`, byte slices):

| Task | Ergonomic API | High-Performance API |
| :--- | :--- | :--- |
| Typed decode | `toml.decode_to[T](text)`, `decode_file_to[T](path)` | Direct `Doc` decoding (no `json.Value` tree), `decode_reader_to[T]` |
| Dynamic / lossless | `toml.decode(text)` (`json.Value`), `toml.parse(text)` (`toml.Value`) | `toml.read(text)` -> flat-arena `View` (`get_path`, `each_entry`, `each_item`) |
| Pull-parse & validate | `toml.parse_reader(r)` | `toml.Scanner.new(text)` (O(depth) `Event` stream), `toml.validate(text)` |
| Encode | `toml.encode(doc)`, `encode_of(v)`, `encode_value(v)`, `write_file*` | `encode*_into(v, writer)` (`io.Writer`), `encode*_in(v, out_slice)` (`local mut &[u8]`) |
| Reuse scratch buffers | Top-level one-shot helpers | `toml.Parser` & `toml.Encoder` with `reset()`; `Scanner.reuse(text)` & `skip_value()` |

```rust
let view = toml.read(text) ! panic(E.message)
let port = view.get_path("server.port").int
let host = view["server"]["host"].string
```

</details>

<details>
<summary><strong>Field tags, custom hooks, native dates &amp; safety limits</strong></summary>

- **Field tags**: `` `toml: "name"` `` / `$tag(toml: "name")` renames keys; `` `toml: "-"` `` skips on encode and uses default on decode; `omitempty` omits zero/empty/null on encode and permits missing keys with defaults; `$tag(default)` permits missing keys without omitting on encode.
- **Custom hooks**: Implement `to_toml() toml.Value` / `static from_toml(toml.Value) SELF !toml.Error`, `to_toml_string()` / `static from_toml_string(String)`, or `to_json_string()` / `from_json_value(json.Value)`.
- **Formatting & I/O**: Pass `toml.EncodeOptions` (`sort_keys`, `compact`, `inline_tables`, `multiline_strings`, `pretty_arrays`) to any `encode*` or `write_file*`. File/reader helpers (`*_file`, `*_reader`) enforce `max_bytes` and throw `toml.ReadError` (`.io` or `.toml`).
- **Lossless `toml.Value`**: Supports `get_path`, `has_path`, `set_path`, `remove_path`, `set`, `remove`, `push`, `set_at`, `merge`, `clone`, `==`, `Value.from_json(jv)`, and `val.to_json()`.
- **Dates & times**: `toml.Date`, `toml.Time`, `toml.LocalDateTime`, and `toml.OffsetDateTime` support ordering, `unix_seconds` / `from_unix_seconds`, `from_datetime`, `to_utc` / `to_offset`, and zero-alloc `format_in` / `format_into`. `time.DateTime` decodes `Date`/`LocalDateTime`/`OffsetDateTime` to UTC (clamping leap second `60` to `59`) and encodes ISO-8601 UTC.
- **Safety & DoS limits**: `max_depth` (default `256`, max `512`), `max_bytes` (default `64 MiB`, `0` disables), `max_entries` (default `1_000_000`, `0` disables), and `strict_v1_0` (default `false`). Encoders cap recursion at `512` and detect cycles without overflowing the stack.
- **Edge cases**: Floats overflowing IEEE-754 f64 (e.g. `1e400`) throw a syntax error. Because TOML has no null type, `encode` omits null keys and writes nulls in arrays as `""`.

</details>

## Development

```sh
make test     # Run the test suite
make example  # Run the included example
make lint     # Lint with --deny-warnings
make docs     # Regenerate docs/api.md and docs/api-full.md
```

## License

[MIT](LICENSE).
