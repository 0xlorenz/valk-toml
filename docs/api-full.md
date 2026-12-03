
# Documentation

Namespaces: [main](#main)

---

# main

## Aliases for 'main'

```js
// Default maximum input size in bytes (64 MiB). Pass `0` to disable.
+ value DEFAULT_MAX_BYTES (64 * 1024 * 1024)
// Default maximum nesting depth for arrays, inline tables, dotted keys, and table headers.
+ value DEFAULT_MAX_DEPTH (256)
// Default maximum total entries (keys, tables, and array items). Pass `0` to disable.
+ value DEFAULT_MAX_ENTRIES (1_000_000)
// Hard upper bound on `max_depth` to prevent coroutine stack overflow.
+ value MAX_DEPTH_CEILING (512)
```

### DEFAULT_MAX_BYTES

Default maximum input size in bytes (64 MiB). Pass `0` to disable.

### DEFAULT_MAX_DEPTH

Default maximum nesting depth for arrays, inline tables, dotted keys, and table headers.

### DEFAULT_MAX_ENTRIES

Default maximum total entries (keys, tables, and array items). Pass `0` to disable.

### MAX_DEPTH_CEILING

Hard upper bound on `max_depth` to prevent coroutine stack overflow.

## Functions for 'main'

```js
// Reads TOML and returns it as a `json.Value`, so everything that works with JSON works with it.
+ fn decode(text: String | local &[u8], max_depth: uint (DEFAULT_MAX_DEPTH), max_bytes: uint (DEFAULT_MAX_BYTES), max_entries: uint (DEFAULT_MAX_ENTRIES), strict_v1_0: bool (false)) Value !Error
// Reads TOML from a file at `path` (enforcing `max_bytes` while streaming) and returns a `json.Value`.
+ fn decode_file(path: String, max_depth: uint (DEFAULT_MAX_DEPTH), max_bytes: uint (DEFAULT_MAX_BYTES), max_entries: uint (DEFAULT_MAX_ENTRIES), strict_v1_0: bool (false)) Value !ReadError
// Reads TOML from a file at `path` (enforcing `max_bytes` while streaming) and decodes into `T`.
+ fn decode_file_to[T](path: String, max_depth: uint (DEFAULT_MAX_DEPTH), max_bytes: uint (DEFAULT_MAX_BYTES), max_entries: uint (DEFAULT_MAX_ENTRIES), deny_unknown_fields: bool (false), strict_v1_0: bool (false)) T !ReadError
// Reads TOML from an `io.Reader` (enforcing `max_bytes` while reading) and returns a `json.Value`.
+ fn decode_reader(reader: Reader, max_depth: uint (DEFAULT_MAX_DEPTH), max_bytes: uint (DEFAULT_MAX_BYTES), max_entries: uint (DEFAULT_MAX_ENTRIES), strict_v1_0: bool (false)) Value !ReadError
// Reads TOML from an `io.Reader` (enforcing `max_bytes` while reading) and decodes into `T`.
+ fn decode_reader_to[T](reader: Reader, max_depth: uint (DEFAULT_MAX_DEPTH), max_bytes: uint (DEFAULT_MAX_BYTES), max_entries: uint (DEFAULT_MAX_ENTRIES), deny_unknown_fields: bool (false), strict_v1_0: bool (false)) T !ReadError
// Reads TOML directly into a class, struct, or value of type `T`.
+ fn decode_to[T](text: String | local &[u8], max_depth: uint (DEFAULT_MAX_DEPTH), max_bytes: uint (DEFAULT_MAX_BYTES), max_entries: uint (DEFAULT_MAX_ENTRIES), deny_unknown_fields: bool (false), strict_v1_0: bool (false)) T !Error
// Writes a `json.Value` as TOML.
+ fn encode(value: Value) String
// Encodes a `json.Value` as TOML into a caller-provided mutable byte slice `out` and returns the number of bytes written.
+ fn encode_in(value: Value, out: local mut &[u8]) uint !io:IoError
// Writes a `json.Value` encoded as TOML to `out` and returns the bytes written.
+ fn encode_into(value: Value, out: Writer) uint !io:IoError
// Writes a class, struct, or value of type `T` directly as TOML without building an intermediate `json.Value` tree.
+ fn encode_of(value: $T) String
// Encodes `value` as TOML into a caller-provided mutable byte slice `out` and returns the bytes written.
+ fn encode_of_in(value: $T, out: local mut &[u8]) uint !io:IoError
// Writes `value` encoded as TOML directly to `out` and returns the bytes written.
+ fn encode_of_into(value: $T, out: Writer) uint !io:IoError
// Writes a lossless `toml.Value` as TOML, preserving unquoted dates and times.
+ fn encode_value(value: Value) String
// Encodes a lossless `toml.Value` as TOML into `out` and returns the bytes written.
+ fn encode_value_in(value: Value, out: local mut &[u8]) uint !io:IoError
// Writes a lossless `toml.Value` encoded as TOML to `out` and returns the bytes written.
+ fn encode_value_into(value: Value, out: Writer) uint !io:IoError
// Parses TOML into a lossless `toml.Value` preserving native `Date`, `Time`, `LocalDateTime`, and `OffsetDateTime` values alongside strings, numbers, booleans, arrays, and tables.
+ fn parse(text: String | local &[u8], max_depth: uint (DEFAULT_MAX_DEPTH), max_bytes: uint (DEFAULT_MAX_BYTES), max_entries: uint (DEFAULT_MAX_ENTRIES), strict_v1_0: bool (false)) Value !Error
// Reads TOML from a file at `path` (enforcing `max_bytes` while streaming) into a lossless `toml.Value`.
+ fn parse_file(path: String, max_depth: uint (DEFAULT_MAX_DEPTH), max_bytes: uint (DEFAULT_MAX_BYTES), max_entries: uint (DEFAULT_MAX_ENTRIES), strict_v1_0: bool (false)) Value !ReadError
// Reads TOML from an `io.Reader` (enforcing `max_bytes` while reading) into a lossless `toml.Value`.
+ fn parse_reader(reader: Reader, max_depth: uint (DEFAULT_MAX_DEPTH), max_bytes: uint (DEFAULT_MAX_BYTES), max_entries: uint (DEFAULT_MAX_ENTRIES), strict_v1_0: bool (false)) Value !ReadError
// Parses TOML into a compact, read-only, zero-copy `View`.
+ fn read(text: String | local &[u8], max_depth: uint (DEFAULT_MAX_DEPTH), max_bytes: uint (DEFAULT_MAX_BYTES), max_entries: uint (DEFAULT_MAX_ENTRIES), strict_v1_0: bool (false)) View !Error
// Validates that `text` is well-formed TOML (UTF-8, syntax, duplicate keys/tables, and limits) without allocating a full value tree.
+ fn validate(text: String | local &[u8], max_depth: uint (DEFAULT_MAX_DEPTH), max_bytes: uint (DEFAULT_MAX_BYTES), max_entries: uint (DEFAULT_MAX_ENTRIES), strict_v1_0: bool (false)) void !Error
```

### decode

Reads TOML and returns it as a `json.Value`, so everything that works with JSON works with it.

Accepts either a `String` or a borrowed `local &[u8]` (such as a `ByteBuffer` or byte slice).
Dates and times come through as the text they were written as; TOML has types for them and
JSON does not. Use `parse` for lossless TOML dates/times, `read` for a zero-copy `View`, or
`decode_to` to read directly into classes/structs with `time.DateTime`, `toml.Date`,
`toml.Time`, `toml.LocalDateTime`, or `toml.OffsetDateTime` fields.

Enforces safety limits: `max_depth` (default `256`, capped at `512`), `max_bytes`
(default 64 MiB; `0` disables), and `max_entries` (default `1_000_000`; `0` disables).
Set `strict_v1_0` to `true` to reject TOML 1.1-only syntax.

```valk
let config = toml.decode(fs.read("config.toml") !!) ! panic("%{E.message}")
println(config["server"]["port"].int)
```

### decode_file

Reads TOML from a file at `path` (enforcing `max_bytes` while streaming) and returns a `json.Value`.

### decode_file_to

Reads TOML from a file at `path` (enforcing `max_bytes` while streaming) and decodes into `T`.

### decode_reader

Reads TOML from an `io.Reader` (enforcing `max_bytes` while reading) and returns a `json.Value`.

### decode_reader_to

Reads TOML from an `io.Reader` (enforcing `max_bytes` while reading) and decodes into `T`.

### decode_to

Reads TOML directly into a class, struct, or value of type `T`.

Accepts either a `String` or a borrowed `local &[u8]` and decodes directly from the compact
parsed document without building an intermediate `json.Value` tree.

Every field must be in the text, unless it is nullable or has a default. Field tags control
decoding: `$tag(toml: "name")` (or `` `toml: "name"` ``) matches a renamed key,
`$tag(toml: "-")` skips a field (using its default value), and `$tag(omitempty)` allows
missing values when the field has a default. Set `deny_unknown_fields` to `true` to reject
unrecognized keys in config tables, and `strict_v1_0` to `true` for TOML 1.0 compatibility.

```valk
class Settings {
    name: String
    port: uint (8080)
}

let settings = toml.decode_to[Settings](text) ! panic("%{E.message}")
```

### encode

Writes a `json.Value` as TOML.

Plain values come first, then sub-tables, then arrays of tables. Keys that are not bare
TOML keys are quoted, and all strings are properly escaped. Cyclic containers are written
as `"(recursion)"` and containers nested deeper than 512 levels as `"(too deep)"`.

```valk
fs.write("config.toml", toml.encode(settings)) ! panic("%{E.message}")
```

### encode_in

Encodes a `json.Value` as TOML into a caller-provided mutable byte slice `out` and returns
the number of bytes written.

Throws `.write` if `out` is too small to hold the encoded output.

### encode_into

Writes a `json.Value` encoded as TOML to `out` and returns the bytes written.

A `ByteBuffer` is written directly without an extra copy; any other `io.Writer` receives
all bytes via `io.write_all`.

### encode_of

Writes a class, struct, or value of type `T` directly as TOML without building an
intermediate `json.Value` tree.

`time.DateTime`, `toml.Date`, `toml.Time`, `toml.LocalDateTime`, and `toml.OffsetDateTime`
fields are written natively as unquoted TOML dates/times; `String` fields are always quoted
and escaped. Field tags control encoding: `$tag(toml: "name")` (or `` `toml: "name"` ``)
renames a key, `$tag(toml: "-")` skips a field, and `$tag(omitempty)` omits zero, empty,
or null values.

### encode_of_in

Encodes `value` as TOML into a caller-provided mutable byte slice `out` and returns the
bytes written.

Throws `.write` if `out` is too small.

### encode_of_into

Writes `value` encoded as TOML directly to `out` and returns the bytes written.

### encode_value

Writes a lossless `toml.Value` as TOML, preserving unquoted dates and times.

### encode_value_in

Encodes a lossless `toml.Value` as TOML into `out` and returns the bytes written.

Throws `.write` if `out` is too small.

### encode_value_into

Writes a lossless `toml.Value` encoded as TOML to `out` and returns the bytes written.

### parse

Parses TOML into a lossless `toml.Value` preserving native `Date`, `Time`, `LocalDateTime`,
and `OffsetDateTime` values alongside strings, numbers, booleans, arrays, and tables.

### parse_file

Reads TOML from a file at `path` (enforcing `max_bytes` while streaming) into a lossless `toml.Value`.

### parse_reader

Reads TOML from an `io.Reader` (enforcing `max_bytes` while reading) into a lossless `toml.Value`.

### read

Parses TOML into a compact, read-only, zero-copy `View`.

Avoids `json.Value` boxing and `HashMap` allocations for small tables, and keeps unescaped
strings from `String` inputs as zero-copy slices.

### validate

Validates that `text` is well-formed TOML (UTF-8, syntax, duplicate keys/tables, and limits)
without allocating a full value tree.

## Classes for 'main'

```js
// A TOML local date (`YYYY-MM-DD`) without a time of day or timezone offset.
+ struct Date {
    + day: u8
    + month: u8
    + year: u16

    + fn equals(other: Date) bool
    // Creates a validated TOML local date.
    + static fn new(year: uint, month: uint, day: uint) Date !Error
    // Parses a TOML local date (`YYYY-MM-DD`).
    + static fn parse(text: String | local &[u8]) Date !Error
    // Converts this date to midnight UTC as a `time.DateTime`.
    + fn to_datetime() DateTime !Error
    + fn to_string() String
}
```

### Date

A TOML local date (`YYYY-MM-DD`) without a time of day or timezone offset.

#### new

Creates a validated TOML local date.

#### parse

Parses a TOML local date (`YYYY-MM-DD`).

#### to_datetime

Converts this date to midnight UTC as a `time.DateTime`.

```js
// Thrown when text is not TOML.
+ union Error {
    syntax(String, uint, uint)
    duplicate(String, uint, uint)
    type(String)

    + get column: uint
    + get line: uint
    + get message: String
    + fn to_string() String
}
```

### Error

Thrown when text is not TOML.

- `syntax(message, line, column)`: the text does not read as TOML or exceeds a parser limit.
- `duplicate(message, line, column)`: a key or a table is given twice, which TOML does not allow.
- `type(message)`: a value is not what the type it is read into needs.

`line` and `column` say where the reader stopped, counting from one (or `0` when not
applicable), so the message can be shown against the file.

```js
// A streaming event yielded by `Scanner.next()`.
+ union Event {
    table(Array[String])
    array_table(Array[String])
    key(Array[String])
    string(String)
    int(int)
    float(float)
    bool(bool)
    date(Date)
    time(Time)
    local_datetime(LocalDateTime)
    offset_datetime(OffsetDateTime)
    array_start
    array_end
    inline_table_start
    inline_table_end
    eof
}
```

### Event

A streaming event yielded by `Scanner.next()`.

```js
// A TOML local date-time (`YYYY-MM-DDTHH:MM:SS[.fff]`) without a timezone offset.
+ struct LocalDateTime {
    + date: Date
    + time: Time

    + fn equals(other: LocalDateTime) bool
    // Creates a validated TOML local date-time.
    + static fn new(year: uint, month: uint, day: uint, hour: uint, minute: uint, second: uint (0), nanosecond: uint (0)) LocalDateTime !Error
    // Parses a TOML local date-time.
    + static fn parse(text: String | local &[u8], strict_v1_0: bool (false)) LocalDateTime !Error
    // Converts this local date-time to a UTC `time.DateTime`.
    + fn to_datetime() DateTime !Error
    + fn to_string() String
}
```

### LocalDateTime

A TOML local date-time (`YYYY-MM-DDTHH:MM:SS[.fff]`) without a timezone offset.

#### new

Creates a validated TOML local date-time.

#### parse

Parses a TOML local date-time.

When `strict_v1_0` is `true`, seconds are required.

#### to_datetime

Converts this local date-time to a UTC `time.DateTime`.

Because `time.DateTime` does not represent leap seconds, `second == 60` is clamped to `59`.

```js
// A TOML offset date-time (`YYYY-MM-DDTHH:MM:SS[.fff](Z|±HH:MM)`).
+ struct OffsetDateTime {
    + date: Date
    // Whether the offset is written as `Z` (when `offset_minutes == 0`) rather than `+00:00`.
    + is_utc: bool
    // Offset from UTC in minutes (`-1439..1439`).
    + offset_minutes: i16
    + time: Time

    + fn equals(other: OffsetDateTime) bool
    // Creates a UTC `OffsetDateTime` from a `time.DateTime`.
    + static fn from_datetime(dt: DateTime) OffsetDateTime
    // Creates a validated TOML offset date-time.
    + static fn new(year: uint, month: uint, day: uint, hour: uint, minute: uint, second: uint (0), nanosecond: uint (0), offset_minutes: int (0), is_utc: bool (true)) OffsetDateTime !Error
    // Parses a TOML offset date-time.
    + static fn parse(text: String | local &[u8], strict_v1_0: bool (false)) OffsetDateTime !Error
    // Converts this offset date-time to a UTC `time.DateTime`.
    + fn to_datetime() DateTime !Error
    + fn to_string() String
}
```

### OffsetDateTime

A TOML offset date-time (`YYYY-MM-DDTHH:MM:SS[.fff](Z|±HH:MM)`).

#### is_utc

Whether the offset is written as `Z` (when `offset_minutes == 0`) rather than `+00:00`.

#### offset_minutes

Offset from UTC in minutes (`-1439..1439`).

#### from_datetime

Creates a UTC `OffsetDateTime` from a `time.DateTime`.

#### new

Creates a validated TOML offset date-time.

#### parse

Parses a TOML offset date-time.

When `strict_v1_0` is `true`, seconds are required.

#### to_datetime

Converts this offset date-time to a UTC `time.DateTime`.

Because `time.DateTime` does not represent leap seconds, `second == 60` is clamped to `59`.

```js
// Thrown when reading TOML from a file or `io.Reader` fails.
+ union ReadError {
    io(IoError)
    toml(Error)

    + get column: uint
    + get line: uint
    + get message: String
    + fn to_string() String
}
```

### ReadError

Thrown when reading TOML from a file or `io.Reader` fails.

- `io(error)`: reading the underlying stream or opening the file failed.
- `toml(error)`: the bytes read were not valid TOML, exceeded limits, or did not fit the target type.

```js
// A pull-based streaming TOML scanner over a `String` or borrowed `local &[u8]`.
+ local struct Scanner {
    // Current 1-based column number of the scanner cursor.
    + get column: uint
    // Current 1-based line number of the scanner cursor.
    + get line: uint
    // Creates a streaming scanner over `text` (accepts `String`, `ByteBuffer`, or `local &[u8]`).
    + static fn new(text: local &[u8], max_depth: uint (DEFAULT_MAX_DEPTH), max_bytes: uint (DEFAULT_MAX_BYTES), max_entries: uint (DEFAULT_MAX_ENTRIES), strict_v1_0: bool (false)) Scanner !Error
    // Reads and returns the next TOML `Event`, or `.eof` at the end of input.
    + fn next() Event !Error
}
```

### Scanner

A pull-based streaming TOML scanner over a `String` or borrowed `local &[u8]`.

Streams TOML tokens (`Event`) in O(depth) memory without building a document tree.
Enforces UTF-8 validity, TOML syntax, `max_depth`, `max_bytes`, `max_entries`, and
optional `strict_v1_0` mode.

```valk
let scanner = toml.Scanner.new(text) ! panic(E.message)
while true {
    let ev = scanner.next() ! panic(E.message)
    if ev is .eof : break
}
```

#### column

Current 1-based column number of the scanner cursor.

#### line

Current 1-based line number of the scanner cursor.

#### new

Creates a streaming scanner over `text` (accepts `String`, `ByteBuffer`, or `local &[u8]`).

#### next

Reads and returns the next TOML `Event`, or `.eof` at the end of input.

```js
// A TOML local time of day (`HH:MM:SS[.fffffffff]`) without a date or timezone offset.
+ struct Time {
    + hour: u8
    + minute: u8
    + nanosecond: u32
    + second: u8

    + fn equals(other: Time) bool
    // Creates a validated TOML local time.
    + static fn new(hour: uint, minute: uint, second: uint (0), nanosecond: uint (0)) Time !Error
    // Parses a TOML local time (`HH:MM`, `HH:MM:SS`, or `HH:MM:SS.fff`).
    + static fn parse(text: String | local &[u8], strict_v1_0: bool (false)) Time !Error
    + fn to_string() String
}
```

### Time

A TOML local time of day (`HH:MM:SS[.fffffffff]`) without a date or timezone offset.

Supports leap seconds (`second == 60`) and nanosecond fractional precision.

#### new

Creates a validated TOML local time.

#### parse

Parses a TOML local time (`HH:MM`, `HH:MM:SS`, or `HH:MM:SS.fff`).

When `strict_v1_0` is `true`, seconds are required.

```js
// A lossless TOML value that preserves native TOML dates and times alongside strings, integers, floats, booleans, arrays, and tables.
+ union Value {
    string(String)
    int(int)
    float(float)
    bool(bool)
    date(Date)
    time(Time)
    local_datetime(LocalDateTime)
    offset_datetime(OffsetDateTime)
    array(Array[Value])
    table(Map[Value])

    + fn as_array() Array[Value] !LookupError
    + fn as_bool() bool !LookupError
    + fn as_date() Date !LookupError
    + fn as_float() float !LookupError
    + fn as_int() int !LookupError
    + fn as_local_datetime() LocalDateTime !LookupError
    + fn as_offset_datetime() OffsetDateTime !LookupError
    + fn as_string() String !LookupError
    + fn as_table() Map[Value] !LookupError
    + fn as_time() Time !LookupError
    // Looks up item `index` in an array value.
    + fn at(index: uint) Value !LookupError
    // Encodes this value back to TOML text.
    + fn encode() String
    // Looks up `key` in a table value.
    + fn get(key: String) Value !LookupError
    // Returns whether this value is a table containing `key`.
    + fn has(key: String) bool
    + get is_array: bool
    + get is_bool: bool
    + get is_date: bool
    + get is_float: bool
    + get is_int: bool
    + get is_local_datetime: bool
    + get is_offset_datetime: bool
    + get is_string: bool
    + get is_table: bool
    + get is_time: bool
    // Returns the number of entries in a table, items in an array, bytes in a string, or `0`.
    + get length: uint
    // Converts this lossless TOML value into a `json.Value`.
    + fn to_json() Value
    // Decodes this lossless TOML value into a typed Valk class, struct, or value `T`.
    + fn to_type[T](deny_unknown_fields: bool (false)) T !Error
}
```

### Value

A lossless TOML value that preserves native TOML dates and times alongside strings,
integers, floats, booleans, arrays, and tables.

Returned by `parse`, `parse_reader`, `parse_file`, and `View.to_value`. Encodes back to
TOML with `encode_value`, `encode_value_into`, or `encode_value_in` without quoting dates
or times.

#### at

Looks up item `index` in an array value.

#### encode

Encodes this value back to TOML text.

#### get

Looks up `key` in a table value.

#### has

Returns whether this value is a table containing `key`.

#### length

Returns the number of entries in a table, items in an array, bytes in a string, or `0`.

#### to_json

Converts this lossless TOML value into a `json.Value`.

Dates and times become their TOML string representation, matching `decode`.

#### to_type

Decodes this lossless TOML value into a typed Valk class, struct, or value `T`.

```js
// A read-only zero-copy view into a parsed TOML document returned by `toml.read`.
+ struct View {
    // Looks up item `index` in an array; throws `.missing` if out of bounds or not an array.
    + fn at(index: uint) View !LookupError
    // Returns the boolean held, or `false` when not a boolean.
    + get bool: bool
    // Returns the boolean held; throws `.missing` when not a boolean.
    + fn bool_value() bool !LookupError
    // Returns the TOML local `Date`; throws `.missing` when not a local date.
    + fn date_value() Date !LookupError
    // Converts a TOML `Date`, `LocalDateTime`, or `OffsetDateTime` view to a UTC `time.DateTime`.
    + fn datetime_value() DateTime !Error
    // Returns the number held as a `float` (converting integers), or `0.0` when not a number.
    + get float: float
    // Returns the number held as a `float`; throws `.missing` when not a number.
    + fn float_value() float !LookupError
    // Returns the table member named `key` or the array item at index `key`.
    + fn get(key: String | uint) View
    // Returns the table member named `key` or the array item at index `key`; throws `.missing` if absent.
    + fn get_required(key: String | uint) View !LookupError
    // Returns whether this view is a table containing `key`.
    + fn has(key: String) bool
    // Returns the integer held, or `0` when not an integer.
    + get int: int
    // Returns the integer held; throws `.missing` when not an integer.
    + fn int_value() int !LookupError
    + get is_array: bool
    + get is_bool: bool
    + get is_date: bool
    + get is_float: bool
    + get is_int: bool
    + get is_local_datetime: bool
    + get is_missing: bool
    + get is_number: bool
    + get is_offset_datetime: bool
    + get is_string: bool
    + get is_table: bool
    + get is_time: bool
    // Returns the keys of a table in insertion order, or an empty array if not a table.
    + fn keys() Array[String]
    // Returns the number of entries in a table, items in an array, bytes in a string, or `0`.
    + get length: uint
    // Returns the TOML `LocalDateTime`; throws `.missing` when not a local date-time.
    + fn local_datetime_value() LocalDateTime !LookupError
    // Returns the TOML `OffsetDateTime`; throws `.missing` when not an offset date-time.
    + fn offset_datetime_value() OffsetDateTime !LookupError
    // Returns the string value (or raw text for dates/times), or `""` if not a string/date/time.
    + get string: String
    // Returns the string held; throws `.missing` when not a string.
    + fn string_value() String !LookupError
    // Returns the TOML local `Time`; throws `.missing` when not a local time.
    + fn time_value() Time !LookupError
    // Materializes this view as a `json.Value` (dates and times become their original text).
    + fn to_json() Value
    // Decodes this view directly into `T` without creating an intermediate `json.Value`.
    + fn to_type[T](deny_unknown_fields: bool (false)) T !Error
    // Materializes this view as a lossless `toml.Value`.
    + fn to_value() Value
}
```

### View

A read-only zero-copy view into a parsed TOML document returned by `toml.read`.

Unescaped strings and keys from `String` inputs reference the original text without copying,
and small tables avoid `HashMap` allocations. Missing keys or out-of-range array indices
return a missing view (`is_missing == true`) so chained lookups like
`view["server"]["port"].int` are always safe.

#### at

Looks up item `index` in an array; throws `.missing` if out of bounds or not an array.

#### bool

Returns the boolean held, or `false` when not a boolean.

#### bool_value

Returns the boolean held; throws `.missing` when not a boolean.

#### date_value

Returns the TOML local `Date`; throws `.missing` when not a local date.

#### datetime_value

Converts a TOML `Date`, `LocalDateTime`, or `OffsetDateTime` view to a UTC `time.DateTime`.

#### float

Returns the number held as a `float` (converting integers), or `0.0` when not a number.

#### float_value

Returns the number held as a `float`; throws `.missing` when not a number.

#### get

Returns the table member named `key` or the array item at index `key`.

Returns a missing view (`is_missing == true`) when absent or the kind does not match.

#### get_required

Returns the table member named `key` or the array item at index `key`; throws `.missing` if absent.

#### has

Returns whether this view is a table containing `key`.

#### int

Returns the integer held, or `0` when not an integer.

#### int_value

Returns the integer held; throws `.missing` when not an integer.

#### keys

Returns the keys of a table in insertion order, or an empty array if not a table.

#### length

Returns the number of entries in a table, items in an array, bytes in a string, or `0`.

#### local_datetime_value

Returns the TOML `LocalDateTime`; throws `.missing` when not a local date-time.

#### offset_datetime_value

Returns the TOML `OffsetDateTime`; throws `.missing` when not an offset date-time.

#### string

Returns the string value (or raw text for dates/times), or `""` if not a string/date/time.

#### string_value

Returns the string held; throws `.missing` when not a string.

#### time_value

Returns the TOML local `Time`; throws `.missing` when not a local time.

#### to_json

Materializes this view as a `json.Value` (dates and times become their original text).

#### to_type

Decodes this view directly into `T` without creating an intermediate `json.Value`.

#### to_value

Materializes this view as a lossless `toml.Value`.
