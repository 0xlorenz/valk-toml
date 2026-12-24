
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
+ fn encode(value: Value, options: EncodeOptions (.{})) String
// Encodes a `json.Value` as TOML into a caller-provided mutable byte slice `out` and returns the number of bytes written.
+ fn encode_in(value: Value, out: local mut &[u8], options: EncodeOptions (.{})) uint !io:IoError
// Writes a `json.Value` encoded as TOML to `out` and returns the bytes written.
+ fn encode_into(value: Value, out: Writer, options: EncodeOptions (.{})) uint !io:IoError
// Writes a class, struct, or value of type `T` directly as TOML without building an intermediate `json.Value` tree.
+ fn encode_of(value: $T, options: EncodeOptions (.{})) String
// Encodes `value` as TOML into a caller-provided mutable byte slice `out` and returns the bytes written.
+ fn encode_of_in(value: $T, out: local mut &[u8], options: EncodeOptions (.{})) uint !io:IoError
// Writes `value` encoded as TOML directly to `out` and returns the bytes written.
+ fn encode_of_into(value: $T, out: Writer, options: EncodeOptions (.{})) uint !io:IoError
// Writes a lossless `toml.Value` as TOML, preserving unquoted dates and times.
+ fn encode_value(value: Value, options: EncodeOptions (.{})) String
// Encodes a lossless `toml.Value` as TOML into `out` and returns the bytes written.
+ fn encode_value_in(value: Value, out: local mut &[u8], options: EncodeOptions (.{})) uint !io:IoError
// Writes a lossless `toml.Value` encoded as TOML to `out` and returns the bytes written.
+ fn encode_value_into(value: Value, out: Writer, options: EncodeOptions (.{})) uint !io:IoError
// Parses TOML into a lossless `toml.Value` preserving native `Date`, `Time`, `LocalDateTime`, and `OffsetDateTime` values alongside strings, numbers, booleans, arrays, and tables.
+ fn parse(text: String | local &[u8], max_depth: uint (DEFAULT_MAX_DEPTH), max_bytes: uint (DEFAULT_MAX_BYTES), max_entries: uint (DEFAULT_MAX_ENTRIES), strict_v1_0: bool (false)) Value !Error
// Reads TOML from a file at `path` (enforcing `max_bytes` while streaming) into a lossless `toml.Value`.
+ fn parse_file(path: String, max_depth: uint (DEFAULT_MAX_DEPTH), max_bytes: uint (DEFAULT_MAX_BYTES), max_entries: uint (DEFAULT_MAX_ENTRIES), strict_v1_0: bool (false)) Value !ReadError
// Reads TOML from an `io.Reader` (enforcing `max_bytes` while reading) into a lossless `toml.Value`.
+ fn parse_reader(reader: Reader, max_depth: uint (DEFAULT_MAX_DEPTH), max_bytes: uint (DEFAULT_MAX_BYTES), max_entries: uint (DEFAULT_MAX_ENTRIES), strict_v1_0: bool (false)) Value !ReadError
// Parses TOML into a compact, read-only, zero-copy `View`.
+ fn read(text: String | local &[u8], max_depth: uint (DEFAULT_MAX_DEPTH), max_bytes: uint (DEFAULT_MAX_BYTES), max_entries: uint (DEFAULT_MAX_ENTRIES), strict_v1_0: bool (false)) View !Error
// Reads TOML from a file at `path` (enforcing `max_bytes` while streaming) into a compact read-only `View`.
+ fn read_file(path: String, max_depth: uint (DEFAULT_MAX_DEPTH), max_bytes: uint (DEFAULT_MAX_BYTES), max_entries: uint (DEFAULT_MAX_ENTRIES), strict_v1_0: bool (false)) View !ReadError
// Reads TOML from an `io.Reader` (enforcing `max_bytes` while reading) into a compact read-only `View`.
+ fn read_reader(reader: Reader, max_depth: uint (DEFAULT_MAX_DEPTH), max_bytes: uint (DEFAULT_MAX_BYTES), max_entries: uint (DEFAULT_MAX_ENTRIES), strict_v1_0: bool (false)) View !ReadError
// Validates that `text` is well-formed TOML (UTF-8, syntax, duplicate keys/tables, and limits) without allocating a full value tree.
+ fn validate(text: String | local &[u8], max_depth: uint (DEFAULT_MAX_DEPTH), max_bytes: uint (DEFAULT_MAX_BYTES), max_entries: uint (DEFAULT_MAX_ENTRIES), strict_v1_0: bool (false)) void !Error
// Writes a `json.Value` encoded as TOML directly to the file at `path`.
+ fn write_file(path: String, value: Value, options: EncodeOptions (.{})) void !io:IoError
// Writes a typed value `T` encoded as TOML directly to the file at `path`.
+ fn write_file_of(path: String, value: $T, options: EncodeOptions (.{})) void !io:IoError
// Writes a lossless `toml.Value` encoded as TOML directly to the file at `path`.
+ fn write_file_value(path: String, value: Value, options: EncodeOptions (.{})) void !io:IoError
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

### read_file

Reads TOML from a file at `path` (enforcing `max_bytes` while streaming) into a compact read-only `View`.

### read_reader

Reads TOML from an `io.Reader` (enforcing `max_bytes` while reading) into a compact read-only `View`.

### validate

Validates that `text` is well-formed TOML (UTF-8, syntax, duplicate keys/tables, and limits)
without allocating a full value tree.

### write_file

Writes a `json.Value` encoded as TOML directly to the file at `path`.

### write_file_of

Writes a typed value `T` encoded as TOML directly to the file at `path`.

### write_file_value

Writes a lossless `toml.Value` encoded as TOML directly to the file at `path`.

## Classes for 'main'

```js
// A TOML local date (`YYYY-MM-DD`) without a time of day or timezone offset.
+ struct Date {
    + day: u8
    + month: u8
    + year: u16

    // Compares two dates chronologically, returning `-1`, `0`, or `1`.
    + fn compare(other: Date) int
    // Returns the day of the week (`0` = Sunday, `1` = Monday, ..., `6` = Saturday).
    + fn day_of_week() uint
    // Returns the 1-based day of the year (`1..366`).
    + fn day_of_year() uint
    + fn equals(other: Date) bool
    // Formats this date (`YYYY-MM-DD`) into `out` with zero heap allocations and returns bytes written (`10`).
    + fn format_in(out: local mut &[u8]) uint !io:IoError
    // Writes this date (`YYYY-MM-DD`) to `out` and returns bytes written (`10`).
    + fn format_into(out: Writer) uint !io:IoError
    // Creates a `Date` from the calendar date of a `time.DateTime`.
    + static fn from_datetime(dt: DateTime) Date
    // Creates a `Date` from Unix epoch seconds (UTC).
    + static fn from_unix_seconds(seconds: int) Date !Error
    + fn gt(other: Date) bool
    + fn gte(other: Date) bool
    // Returns whether this date's year is a leap year in the proleptic Gregorian calendar.
    + fn is_leap_year() bool
    + fn lt(other: Date) bool
    + fn lte(other: Date) bool
    // Creates a validated TOML local date.
    + static fn new(year: uint, month: uint, day: uint) Date !Error
    // Parses a TOML local date (`YYYY-MM-DD`).
    + static fn parse(text: String | local &[u8]) Date !Error
    // Converts this date to midnight UTC as a `time.DateTime`.
    + fn to_datetime() DateTime !Error
    + fn to_string() String
    // Returns Unix epoch seconds at midnight UTC (`00:00:00Z`) for this date.
    + fn unix_seconds() int
}
```

### Date

A TOML local date (`YYYY-MM-DD`) without a time of day or timezone offset.

#### compare

Compares two dates chronologically, returning `-1`, `0`, or `1`.

#### day_of_week

Returns the day of the week (`0` = Sunday, `1` = Monday, ..., `6` = Saturday).

#### day_of_year

Returns the 1-based day of the year (`1..366`).

#### format_in

Formats this date (`YYYY-MM-DD`) into `out` with zero heap allocations and returns bytes written (`10`).

#### format_into

Writes this date (`YYYY-MM-DD`) to `out` and returns bytes written (`10`).

#### from_datetime

Creates a `Date` from the calendar date of a `time.DateTime`.

#### from_unix_seconds

Creates a `Date` from Unix epoch seconds (UTC).

#### is_leap_year

Returns whether this date's year is a leap year in the proleptic Gregorian calendar.

#### new

Creates a validated TOML local date.

#### parse

Parses a TOML local date (`YYYY-MM-DD`).

#### to_datetime

Converts this date to midnight UTC as a `time.DateTime`.

#### unix_seconds

Returns Unix epoch seconds at midnight UTC (`00:00:00Z`) for this date.

```js
// Formatting options for TOML encoding.
+ struct EncodeOptions {
    // Omit blank lines between sections and extra spaces around `=`, `,`, `{`, and `}`.
    + compact: bool
    // Encode nested sub-tables and arrays of tables as inline tables (`{ ... }`) instead of `[section]` headers.
    + inline_tables: bool
    // Encode strings containing newlines as triple-quoted multi-line basic strings (`"""..."""`) outside inline tables.
    + multiline_strings: bool
    // Format non-empty arrays across multiple lines with 2-space indentation outside inline tables.
    + pretty_arrays: bool
    // Sort table keys lexicographically for deterministic output.
    + sort_keys: bool
}
```

### EncodeOptions

Formatting options for TOML encoding.

All fields default to `false`, producing standard readable TOML output.

#### compact

Omit blank lines between sections and extra spaces around `=`, `,`, `{`, and `}`.

#### inline_tables

Encode nested sub-tables and arrays of tables as inline tables (`{ ... }`) instead of `[section]` headers.

#### multiline_strings

Encode strings containing newlines as triple-quoted multi-line basic strings (`"""..."""`) outside inline tables.

#### pretty_arrays

Format non-empty arrays across multiple lines with 2-space indentation outside inline tables.

#### sort_keys

Sort table keys lexicographically for deterministic output.

```js
// Reusable TOML encoder that retains output buffer and path/cycle-stack capacity across calls.
+ class Encoder {
    + options: EncodeOptions

    // Encodes a `json.Value` as TOML.
    + fn encode(value: Value) String
    // Encodes a `json.Value` into `out` and returns the bytes written.
    + fn encode_in(value: Value, out: local mut &[u8]) uint !io:IoError
    // Writes a `json.Value` encoded as TOML to `out` and returns the bytes written.
    + fn encode_into(value: Value, out: Writer) uint !io:IoError
    // Encodes a typed value `T` directly as TOML.
    + fn encode_of(value: $T) String
    // Encodes a typed value `T` into `out` and returns the bytes written.
    + fn encode_of_in(value: $T, out: local mut &[u8]) uint !io:IoError
    // Writes a typed value `T` encoded as TOML to `out` and returns the bytes written.
    + fn encode_of_into(value: $T, out: Writer) uint !io:IoError
    // Encodes a lossless `toml.Value` as TOML.
    + fn encode_value(value: Value) String
    // Encodes a lossless `toml.Value` into `out` and returns the bytes written.
    + fn encode_value_in(value: Value, out: local mut &[u8]) uint !io:IoError
    // Writes a lossless `toml.Value` encoded as TOML to `out` and returns the bytes written.
    + fn encode_value_into(value: Value, out: Writer) uint !io:IoError
    // Encodes a `View` directly as TOML.
    + fn encode_view(view: View) String
    // Writes a `View` encoded as TOML to `out` and returns the bytes written.
    + fn encode_view_into(view: View, out: Writer) uint !io:IoError
    // Creates a reusable encoder with the given `options`.
    + static fn new(options: EncodeOptions (.{})) Encoder
    // Updates formatting options and clears/shrinks internal buffers for reuse.
    + fn reset(options: EncodeOptions (.{})) void
}
```

### Encoder

Reusable TOML encoder that retains output buffer and path/cycle-stack capacity across calls.

Use in hot loops to avoid repeated buffer allocations. Call `reset()` to change formatting
options and release oversized buffers.

#### encode

Encodes a `json.Value` as TOML.

#### encode_in

Encodes a `json.Value` into `out` and returns the bytes written.

#### encode_into

Writes a `json.Value` encoded as TOML to `out` and returns the bytes written.

#### encode_of

Encodes a typed value `T` directly as TOML.

#### encode_of_in

Encodes a typed value `T` into `out` and returns the bytes written.

#### encode_of_into

Writes a typed value `T` encoded as TOML to `out` and returns the bytes written.

#### encode_value

Encodes a lossless `toml.Value` as TOML.

#### encode_value_in

Encodes a lossless `toml.Value` into `out` and returns the bytes written.

#### encode_value_into

Writes a lossless `toml.Value` encoded as TOML to `out` and returns the bytes written.

#### encode_view

Encodes a `View` directly as TOML.

#### encode_view_into

Writes a `View` encoded as TOML to `out` and returns the bytes written.

#### new

Creates a reusable encoder with the given `options`.

#### reset

Updates formatting options and clears/shrinks internal buffers for reuse.

```js
// Thrown when text is not TOML.
+ union Error {
    syntax(String, uint, uint)
    duplicate(String, uint, uint)
    type(String)

    + get column: uint
    // Formats this error with a source code snippet showing the offending line, caret, and optional context lines.
    + fn format_snippet(source: String | local &[u8], context_lines: uint (1)) String
    // Writes a formatted error snippet directly to `out` and returns the bytes written.
    + fn format_snippet_into(source: String | local &[u8], out: Writer, context_lines: uint (1)) uint !io:IoError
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

#### format_snippet

Formats this error with a source code snippet showing the offending line, caret, and optional context lines.

#### format_snippet_into

Writes a formatted error snippet directly to `out` and returns the bytes written.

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

    // Compares two local date-times chronologically, returning `-1`, `0`, or `1`.
    + fn compare(other: LocalDateTime) int
    + fn equals(other: LocalDateTime) bool
    // Formats this local date-time into `out` with zero heap allocations and returns bytes written.
    + fn format_in(out: local mut &[u8]) uint !io:IoError
    // Writes this local date-time to `out` and returns bytes written.
    + fn format_into(out: Writer) uint !io:IoError
    // Creates a `LocalDateTime` from a `time.DateTime`.
    + static fn from_datetime(dt: DateTime) LocalDateTime
    // Creates a `LocalDateTime` from Unix epoch seconds (treated as UTC) and optional nanoseconds.
    + static fn from_unix_seconds(seconds: int, nanosecond: uint (0)) LocalDateTime !Error
    + fn gt(other: LocalDateTime) bool
    + fn gte(other: LocalDateTime) bool
    + fn lt(other: LocalDateTime) bool
    + fn lte(other: LocalDateTime) bool
    // Creates a validated TOML local date-time.
    + static fn new(year: uint, month: uint, day: uint, hour: uint, minute: uint, second: uint (0), nanosecond: uint (0)) LocalDateTime !Error
    // Parses a TOML local date-time.
    + static fn parse(text: String | local &[u8], strict_v1_0: bool (false)) LocalDateTime !Error
    // Converts this local date-time to a UTC `time.DateTime`.
    + fn to_datetime() DateTime !Error
    + fn to_string() String
    // Returns Unix epoch milliseconds treating this local date-time as UTC.
    + fn unix_millis() int
    // Returns Unix epoch seconds treating this local date-time as UTC.
    + fn unix_seconds() int
    // Attaches a timezone offset (`-1439..1439` minutes) to produce an `OffsetDateTime`.
    + fn with_offset(offset_minutes: int (0), is_utc: bool (true)) OffsetDateTime !Error
}
```

### LocalDateTime

A TOML local date-time (`YYYY-MM-DDTHH:MM:SS[.fff]`) without a timezone offset.

#### compare

Compares two local date-times chronologically, returning `-1`, `0`, or `1`.

#### format_in

Formats this local date-time into `out` with zero heap allocations and returns bytes written.

#### format_into

Writes this local date-time to `out` and returns bytes written.

#### from_datetime

Creates a `LocalDateTime` from a `time.DateTime`.

#### from_unix_seconds

Creates a `LocalDateTime` from Unix epoch seconds (treated as UTC) and optional nanoseconds.

#### new

Creates a validated TOML local date-time.

#### parse

Parses a TOML local date-time.

When `strict_v1_0` is `true`, seconds are required.

#### to_datetime

Converts this local date-time to a UTC `time.DateTime`.

Because `time.DateTime` does not represent leap seconds, `second == 60` is clamped to `59`.

#### unix_millis

Returns Unix epoch milliseconds treating this local date-time as UTC.

#### unix_seconds

Returns Unix epoch seconds treating this local date-time as UTC.

Leap seconds (`second == 60`) are clamped to `59`.

#### with_offset

Attaches a timezone offset (`-1439..1439` minutes) to produce an `OffsetDateTime`.

```js
// A TOML offset date-time (`YYYY-MM-DDTHH:MM:SS[.fff](Z|±HH:MM)`).
+ struct OffsetDateTime {
    + date: Date
    // Whether the offset is written as `Z` (when `offset_minutes == 0`) rather than `+00:00`.
    + is_utc: bool
    // Offset from UTC in minutes (`-1439..1439`).
    + offset_minutes: i16
    + time: Time

    // Compares two offset date-times by UTC instant, returning `-1`, `0`, or `1`.
    + fn compare(other: OffsetDateTime) int
    // Structural equality (date, time, offset, and `Z` vs `+00:00` representation).
    + fn equals(other: OffsetDateTime) bool
    // Formats this offset date-time into `out` with zero heap allocations and returns bytes written.
    + fn format_in(out: local mut &[u8]) uint !io:IoError
    // Writes this offset date-time to `out` and returns bytes written.
    + fn format_into(out: Writer) uint !io:IoError
    // Creates a UTC `OffsetDateTime` from a `time.DateTime`.
    + static fn from_datetime(dt: DateTime) OffsetDateTime
    // Creates an `OffsetDateTime` from UTC Unix epoch seconds, optional nanoseconds, and offset minutes.
    + static fn from_unix_seconds(seconds: int, nanosecond: uint (0), offset_minutes: int (0), is_utc: bool (true)) OffsetDateTime !Error
    + fn gt(other: OffsetDateTime) bool
    + fn gte(other: OffsetDateTime) bool
    + fn lt(other: OffsetDateTime) bool
    + fn lte(other: OffsetDateTime) bool
    // Creates a validated TOML offset date-time.
    + static fn new(year: uint, month: uint, day: uint, hour: uint, minute: uint, second: uint (0), nanosecond: uint (0), offset_minutes: int (0), is_utc: bool (true)) OffsetDateTime !Error
    // Parses a TOML offset date-time.
    + static fn parse(text: String | local &[u8], strict_v1_0: bool (false)) OffsetDateTime !Error
    // Returns whether two offset date-times represent the exact same UTC instant (even if written with different offsets).
    + fn same_instant(other: OffsetDateTime) bool
    // Converts this offset date-time to a UTC `time.DateTime`.
    + fn to_datetime() DateTime !Error
    // Converts this instant to another timezone offset (`-1439..1439` minutes), preserving leap seconds and nanoseconds.
    + fn to_offset(offset_minutes: int, is_utc: bool (false)) OffsetDateTime !Error
    + fn to_string() String
    // Converts this offset date-time to UTC (`Z` suffix), preserving leap seconds and nanoseconds.
    + fn to_utc() OffsetDateTime !Error
    // Returns Unix epoch milliseconds in UTC.
    + fn unix_millis() int
    // Returns Unix epoch seconds in UTC (leap second `60` is clamped to `59`).
    + fn unix_seconds() int
}
```

### OffsetDateTime

A TOML offset date-time (`YYYY-MM-DDTHH:MM:SS[.fff](Z|±HH:MM)`).

#### is_utc

Whether the offset is written as `Z` (when `offset_minutes == 0`) rather than `+00:00`.

#### offset_minutes

Offset from UTC in minutes (`-1439..1439`).

#### compare

Compares two offset date-times by UTC instant, returning `-1`, `0`, or `1`.

#### equals

Structural equality (date, time, offset, and `Z` vs `+00:00` representation).

#### format_in

Formats this offset date-time into `out` with zero heap allocations and returns bytes written.

#### format_into

Writes this offset date-time to `out` and returns bytes written.

#### from_datetime

Creates a UTC `OffsetDateTime` from a `time.DateTime`.

#### from_unix_seconds

Creates an `OffsetDateTime` from UTC Unix epoch seconds, optional nanoseconds, and offset minutes.

#### new

Creates a validated TOML offset date-time.

#### parse

Parses a TOML offset date-time.

When `strict_v1_0` is `true`, seconds are required.

#### same_instant

Returns whether two offset date-times represent the exact same UTC instant (even if written with different offsets).

#### to_datetime

Converts this offset date-time to a UTC `time.DateTime`.

Because `time.DateTime` does not represent leap seconds, `second == 60` is clamped to `59`.

#### to_offset

Converts this instant to another timezone offset (`-1439..1439` minutes), preserving leap seconds and nanoseconds.

#### to_utc

Converts this offset date-time to UTC (`Z` suffix), preserving leap seconds and nanoseconds.

#### unix_millis

Returns Unix epoch milliseconds in UTC.

#### unix_seconds

Returns Unix epoch seconds in UTC (leap second `60` is clamped to `59`).

```js
// Reusable, configurable TOML parser that retains internal scratch buffer capacity across calls.
+ class Parser {
    + deny_unknown_fields: bool
    + max_bytes: uint
    + max_depth: uint
    + max_entries: uint
    + strict_v1_0: bool

    // Parses TOML into a `json.Value`.
    + fn decode(text: String | local &[u8]) Value !Error
    // Reads TOML from a file at `path` into a `json.Value`.
    + fn decode_file(path: String) Value !ReadError
    // Reads TOML from a file at `path` into type `T`.
    + fn decode_file_to[T](path: String) T !ReadError
    // Reads TOML from an `io.Reader` into a `json.Value`.
    + fn decode_reader(reader: Reader) Value !ReadError
    // Reads TOML from an `io.Reader` into type `T`.
    + fn decode_reader_to[T](reader: Reader) T !ReadError
    // Parses TOML directly into type `T`.
    + fn decode_to[T](text: String | local &[u8]) T !Error
    // Creates a reusable parser with the given safety limits and options.
    + static fn new(max_depth: uint (DEFAULT_MAX_DEPTH), max_bytes: uint (DEFAULT_MAX_BYTES), max_entries: uint (DEFAULT_MAX_ENTRIES), deny_unknown_fields: bool (false), strict_v1_0: bool (false)) Parser
    // Parses TOML into a lossless `toml.Value`.
    + fn parse(text: String | local &[u8]) Value !Error
    // Reads TOML from a file at `path` into a lossless `toml.Value`.
    + fn parse_file(path: String) Value !ReadError
    // Reads TOML from an `io.Reader` into a lossless `toml.Value`.
    + fn parse_reader(reader: Reader) Value !ReadError
    // Parses TOML into a compact, read-only, zero-copy `View`.
    + fn read(text: String | local &[u8]) View !Error
    // Reads TOML from a file at `path` into a `View`.
    + fn read_file(path: String) View !ReadError
    // Reads TOML from an `io.Reader` into a `View`.
    + fn read_reader(reader: Reader) View !ReadError
    // Resets parser options and clears/shrinks internal scratch buffers for reuse.
    + fn reset(max_depth: uint (DEFAULT_MAX_DEPTH), max_bytes: uint (DEFAULT_MAX_BYTES), max_entries: uint (DEFAULT_MAX_ENTRIES), deny_unknown_fields: bool (false), strict_v1_0: bool (false)) void
    // Validates TOML syntax, UTF-8, duplicate rules, and limits without materializing value trees.
    + fn validate(text: String | local &[u8]) void !Error
}
```

### Parser

Reusable, configurable TOML parser that retains internal scratch buffer capacity across calls.

Configure limits and flags once and call `parse`, `read`, `decode`, `decode_to`, `validate`,
or the `*_reader` / `*_file` methods in hot loops. Call `reset()` to update configuration
and release oversized scratch buffers.

#### decode

Parses TOML into a `json.Value`.

#### decode_file

Reads TOML from a file at `path` into a `json.Value`.

#### decode_file_to

Reads TOML from a file at `path` into type `T`.

#### decode_reader

Reads TOML from an `io.Reader` into a `json.Value`.

#### decode_reader_to

Reads TOML from an `io.Reader` into type `T`.

#### decode_to

Parses TOML directly into type `T`.

#### new

Creates a reusable parser with the given safety limits and options.

#### parse

Parses TOML into a lossless `toml.Value`.

#### parse_file

Reads TOML from a file at `path` into a lossless `toml.Value`.

#### parse_reader

Reads TOML from an `io.Reader` into a lossless `toml.Value`.

#### read

Parses TOML into a compact, read-only, zero-copy `View`.

#### read_file

Reads TOML from a file at `path` into a `View`.

#### read_reader

Reads TOML from an `io.Reader` into a `View`.

#### reset

Resets parser options and clears/shrinks internal scratch buffers for reuse.

#### validate

Validates TOML syntax, UTF-8, duplicate rules, and limits without materializing value trees.

```js
// Thrown when reading TOML from a file or `io.Reader` fails.
+ union ReadError {
    io(IoError)
    toml(Error)

    + get column: uint
    // Formats this error with a source snippet when line/column info is available.
    + fn format_snippet(source: String | local &[u8], context_lines: uint (1)) String
    + get line: uint
    + get message: String
    + fn to_string() String
}
```

### ReadError

Thrown when reading TOML from a file or `io.Reader` fails.

- `io(error)`: reading the underlying stream or opening the file failed.
- `toml(error)`: the bytes read were not valid TOML, exceeded limits, or did not fit the target type.

#### format_snippet

Formats this error with a source snippet when line/column info is available.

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
    // Rewinds the scanner back to the start of its current input, reusing internal buffers.
    + fn reset() void
    // Returns a scanner over a new `text` input (`String`, `ByteBuffer`, or `local &[u8]`) while reusing this scanner's internal scratch buffer and stack capacity.
    + fn reuse(text: local &[u8], max_depth: uint (DEFAULT_MAX_DEPTH), max_bytes: uint (DEFAULT_MAX_BYTES), max_entries: uint (DEFAULT_MAX_ENTRIES), strict_v1_0: bool (false)) Scanner !Error
    // Skips the next complete value (scalar, array, or inline table) after a `.key` event.
    + fn skip_value() void !Error
}
```

### Scanner

A pull-based streaming TOML scanner over a `String` or borrowed `local &[u8]`.

Streams TOML tokens (`Event`) in O(depth) memory without building a document tree.
Enforces UTF-8 validity, TOML syntax, `max_depth`, `max_bytes`, `max_entries`, and
optional `strict_v1_0` mode. Call `reset()` to reuse internal buffers across inputs.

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

#### reset

Rewinds the scanner back to the start of its current input, reusing internal buffers.

#### reuse

Returns a scanner over a new `text` input (`String`, `ByteBuffer`, or `local &[u8]`)
while reusing this scanner's internal scratch buffer and stack capacity.

#### skip_value

Skips the next complete value (scalar, array, or inline table) after a `.key` event.

Useful when streaming large documents and ignoring unneeded keys.

```js
// A TOML local time of day (`HH:MM:SS[.fffffffff]`) without a date or timezone offset.
+ struct Time {
    + hour: u8
    + minute: u8
    + nanosecond: u32
    + second: u8

    // Compares two times chronologically, returning `-1`, `0`, or `1`.
    + fn compare(other: Time) int
    + fn equals(other: Time) bool
    // Formats this time into `out` with zero heap allocations and returns bytes written (`8..18`).
    + fn format_in(out: local mut &[u8]) uint !io:IoError
    // Writes this time to `out` and returns bytes written.
    + fn format_into(out: Writer) uint !io:IoError
    // Creates a `Time` from the time-of-day of a `time.DateTime`.
    + static fn from_datetime(dt: DateTime) Time
    + fn gt(other: Time) bool
    + fn gte(other: Time) bool
    + fn lt(other: Time) bool
    + fn lte(other: Time) bool
    // Creates a validated TOML local time.
    + static fn new(hour: uint, minute: uint, second: uint (0), nanosecond: uint (0)) Time !Error
    // Parses a TOML local time (`HH:MM`, `HH:MM:SS`, or `HH:MM:SS.fff`).
    + static fn parse(text: String | local &[u8], strict_v1_0: bool (false)) Time !Error
    + fn to_string() String
    // Returns nanoseconds since midnight.
    + fn total_nanoseconds() u64
    // Returns whole seconds since midnight (`0..86400`, allowing `86400` on a leap second).
    + fn total_seconds() uint
}
```

### Time

A TOML local time of day (`HH:MM:SS[.fffffffff]`) without a date or timezone offset.

Supports leap seconds (`second == 60`) and nanosecond fractional precision.

#### compare

Compares two times chronologically, returning `-1`, `0`, or `1`.

#### format_in

Formats this time into `out` with zero heap allocations and returns bytes written (`8..18`).

#### format_into

Writes this time to `out` and returns bytes written.

#### from_datetime

Creates a `Time` from the time-of-day of a `time.DateTime`.

#### new

Creates a validated TOML local time.

#### parse

Parses a TOML local time (`HH:MM`, `HH:MM:SS`, or `HH:MM:SS.fff`).

When `strict_v1_0` is `true`, seconds are required.

#### total_nanoseconds

Returns nanoseconds since midnight.

#### total_seconds

Returns whole seconds since midnight (`0..86400`, allowing `86400` on a leap second).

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
    // Returns a deep copy of this value (tables and arrays are recursively cloned).
    + fn clone() Value
    // Encodes this value back to TOML text.
    + fn encode(options: EncodeOptions (.{})) String
    // Structural equality across all TOML value types.
    + fn equals(other: Value) bool
    // Converts a `json.Value` into a `toml.Value`.
    + static fn from_json(value: Value) Value
    // Looks up `key` in a table value.
    + fn get(key: String) Value !LookupError
    // Looks up a TOML dotted key path (such as `"server.tls.enabled"` or `"a.\"b.c\".d"`).
    + fn get_path(path: String | local &[u8]) Value !LookupError
    // Returns whether this value is a table containing `key`.
    + fn has(key: String) bool
    // Returns whether the TOML dotted key path exists inside this value.
    + fn has_path(path: String | local &[u8]) bool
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
    // Returns the keys of a table in insertion order, or an empty array if not a table.
    + fn keys() Array[String]
    // Returns the number of entries in a table, items in an array, bytes in a string, or `0`.
    + get length: uint
    // Deep-merges `other` (a table) into `this` (a table).
    + fn merge(other: Value) void !Error
    // Creates an empty TOML array value.
    + static fn new_array() Value
    // Creates an empty TOML table value.
    + static fn new_table() Value
    // Appends `value` to an array value. Throws `.type` if this value is not an array.
    + fn push(value: Value) void !Error
    // Removes `key` from a table value and returns its previous value, or `null` if absent.
    + fn remove(key: String) ?(Value)
    // Removes the key at a TOML dotted key path and returns its previous value, or `null` if absent.
    + fn remove_path(path: String | local &[u8]) ?(Value)
    // Sets `key` to `value` on a table value. Throws `.type` if this value is not a table.
    + fn set(key: String, value: Value) void !Error
    // Replaces item at `index` in an array value. Throws `.type` if not an array or out of bounds.
    + fn set_at(index: uint, value: Value) void !Error
    // Sets a value at a TOML dotted key path, creating intermediate tables automatically.
    + fn set_path(path: String | local &[u8], value: Value) void !Error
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

#### clone

Returns a deep copy of this value (tables and arrays are recursively cloned).

#### encode

Encodes this value back to TOML text.

#### equals

Structural equality across all TOML value types.

#### from_json

Converts a `json.Value` into a `toml.Value`.

Null keys inside JSON objects are omitted (matching `encode`), and null items inside
arrays or at root become `""`.

#### get

Looks up `key` in a table value.

#### get_path

Looks up a TOML dotted key path (such as `"server.tls.enabled"` or `"a.\"b.c\".d"`).

#### has

Returns whether this value is a table containing `key`.

#### has_path

Returns whether the TOML dotted key path exists inside this value.

#### keys

Returns the keys of a table in insertion order, or an empty array if not a table.

#### length

Returns the number of entries in a table, items in an array, bytes in a string, or `0`.

#### merge

Deep-merges `other` (a table) into `this` (a table).

Nested tables are merged recursively; all other values from `other` replace existing
entries in `this` (cloned to avoid aliasing).

#### new_array

Creates an empty TOML array value.

#### new_table

Creates an empty TOML table value.

#### push

Appends `value` to an array value. Throws `.type` if this value is not an array.

#### remove

Removes `key` from a table value and returns its previous value, or `null` if absent.

#### remove_path

Removes the key at a TOML dotted key path and returns its previous value, or `null` if absent.

#### set

Sets `key` to `value` on a table value. Throws `.type` if this value is not a table.

#### set_at

Replaces item at `index` in an array value. Throws `.type` if not an array or out of bounds.

#### set_path

Sets a value at a TOML dotted key path, creating intermediate tables automatically.

Throws `.syntax` if `path` is not a valid TOML key path, or `.type` if any intermediate
segment is not a table.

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
    // Iterates over every `(key, value)` pair in a table without allocating a key array.
    + fn each_entry(cb: local fn(String, View)()) void
    // Iterates over every `(item, index)` in an array without allocating.
    + fn each_item(cb: local fn(View, uint)()) void
    // Encodes this view directly as TOML text without materializing an intermediate `Value`.
    + fn encode(options: EncodeOptions (.{})) String
    // Writes this view encoded as TOML directly to `out` and returns the bytes written.
    + fn encode_into(out: Writer, options: EncodeOptions (.{})) uint !io:IoError
    // Returns the number held as a `float` (converting integers), or `0.0` when not a number.
    + get float: float
    // Returns the number held as a `float`; throws `.missing` when not a number.
    + fn float_value() float !LookupError
    // Returns the table member named `key` or the array item at index `key`.
    + fn get(key: String | uint) View
    // Looks up a TOML dotted key path (such as `"server.tls.enabled"` or `"a.\"b.c\".d"`).
    + fn get_path(path: String | local &[u8]) View
    // Looks up a TOML dotted key path and throws `.missing` when absent or invalid.
    + fn get_path_required(path: String | local &[u8]) View !LookupError
    // Returns the table member named `key` or the array item at index `key`; throws `.missing` if absent.
    + fn get_required(key: String | uint) View !LookupError
    // Returns whether this view is a table containing `key`.
    + fn has(key: String) bool
    // Returns whether the TOML dotted key path exists inside this view.
    + fn has_path(path: String | local &[u8]) bool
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

#### each_entry

Iterates over every `(key, value)` pair in a table without allocating a key array.

#### each_item

Iterates over every `(item, index)` in an array without allocating.

#### encode

Encodes this view directly as TOML text without materializing an intermediate `Value`.

#### encode_into

Writes this view encoded as TOML directly to `out` and returns the bytes written.

#### float

Returns the number held as a `float` (converting integers), or `0.0` when not a number.

#### float_value

Returns the number held as a `float`; throws `.missing` when not a number.

#### get

Returns the table member named `key` or the array item at index `key`.

Returns a missing view (`is_missing == true`) when absent or the kind does not match.

#### get_path

Looks up a TOML dotted key path (such as `"server.tls.enabled"` or `"a.\"b.c\".d"`).

Bare dotted paths perform zero heap allocations. Returns a missing view when absent or invalid.

#### get_path_required

Looks up a TOML dotted key path and throws `.missing` when absent or invalid.

#### get_required

Returns the table member named `key` or the array item at index `key`; throws `.missing` if absent.

#### has

Returns whether this view is a table containing `key`.

#### has_path

Returns whether the TOML dotted key path exists inside this view.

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
