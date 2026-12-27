&nbsp; / &nbsp; [Clawr Standard Library](./README.md)

# Binary Integer Codecs

`BinaryIntegerCodec` is a role for explicit conversions between integers and
binary fields. Each implementation defines its own signedness and lane
interpretation. The declarations are in
[integer-codecs.clawr](./src/integer-codecs.clawr).

```clawr
const codec: ref UnsignedBinaryInteger = {UnsignedBinaryInteger.new()}
const bits = codec.encode(5, width: 5) // 0b00101
const value = codec.decode(bits)       // 5
```

`UnsignedBinaryInteger` is a stateless, reusable service. Encoding takes a
non-negative integer and a positive lane width and returns an owned field of
exactly that width. The first lane is the most significant binary digit;
leading false lanes represent zeroes. A negative value, non-positive or
unrepresentable width, or a value that does not fit causes a panic.

Decoding accepts a nonempty binary field and returns the non-negative integer
represented by its lanes, most significant first. Leading false lanes are
allowed. An empty field is invalid and panics. Neither operation mutates its
input, truncates a value, or imposes octet alignment. Width is in lanes, not
host words or octets. The portable contract does not depend on the machine's
integer representation.

For example, writing a three-lane encoding and an eight-lane encoding to a
lane stream writes eleven consecutive lanes. Any framing, padding, or
alignment must be specified separately.

Signed binary and ternary integer encodings are separate work.

## Unsigned LEB128

`UnsignedLEB128` implements `VariableBinaryIntegerCodec`, whose `encode(_:)`
does not take a width. It encodes any non-negative integer as a nonempty,
minimal sequence of octets. Each octet contains seven value bits and a
most-significant continuation bit; groups are ordered least significant first.
The continuation bit is set on every octet except the last. For example,
`300` encodes as `0xAC02`, and zero as `0x00`. Each octet is represented by
eight binary lanes, most significant lane first.

`decode(_:)` takes exactly one complete, octet-aligned encoding. Empty fields,
truncated encodings, trailing octets, and redundant zero high groups are
rejected. Negative values and malformed input panic; no truncation or
substitution occurs. These minimality rules are stricter than LEB128 formats
that permit padded encodings. Operations do not mutate inputs and return owned
values. Integer precision is not capped by the format, but implementation and
memory limits still apply.

```clawr
const codec: ref UnsignedLEB128 = {UnsignedLEB128.new()}
output.write(codec.encode(300))
const value = readUnsignedLEB128(input, maxOctets: 32)
```

`readUnsignedLEB128` reads one octet at a time from a `BitfieldInput`, leaving
subsequent lanes unread. `maxOctets` must be positive and representable and
limits the number of octets consumed. An unfinished encoding at that limit,
premature EOF, or a malformed encoding panics; already consumed lanes are not
restored. Apply an appropriate bound when reading untrusted data. Whole-value
`decode(_:)` has no caller-supplied limit, so callers must bound its input
before decoding untrusted data. Neither operation inserts stream padding or
requires the stream cursor itself to be octet-aligned.

Signed LEB128 is separate work.
