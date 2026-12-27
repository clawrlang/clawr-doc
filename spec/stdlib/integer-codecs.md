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
