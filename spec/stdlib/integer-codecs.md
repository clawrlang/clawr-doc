&nbsp; / &nbsp; [Clawr Standard Library](./README.md)

# Integer Codecs

`BinaryIntegerCodec` and `TernaryIntegerCodec` are roles for explicit conversions
between integers and binary or ternary fields. Each implementation defines its
own signedness and lane interpretation. The declarations are in
[integer-codecs.clawr](./src/integer-codecs.clawr).

## Fixed-width unsigned binary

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

## Fixed-width two's complement

`TwosComplementBinaryInteger` implements `BinaryIntegerCodec` for signed
two's-complement values, independent of the host's integer representation.
Encoding requires a positive width `n` and a value in the inclusive range
−2ⁿ⁻¹ through 2ⁿ⁻¹−1. It returns exactly `n` lanes, most significant first.
For example, `-3` at width 5 is `0b11101`; at width 1 the only values are
`-1` (`0b1`) and `0` (`0b0`).

Decoding accepts any nonempty binary field, using its first lane as the sign
bit. Leading copies of that sign lane are valid. Invalid widths, values that do
not fit, and empty fields panic. Inputs are not mutated, results are owned,
and no truncation, octet alignment, or implicit stream padding is performed.
Integer precision is not capped by this format, although runtime allocation
and field-width limits apply.

```clawr
const codec: ref TwosComplementBinaryInteger = {TwosComplementBinaryInteger.new()}
const bits = codec.encode(-3, width: 5) // 0b11101
const value = codec.decode(bits)        // -3
```

## Fixed-width balanced ternary

`BalancedTernaryInteger` implements `TernaryIntegerCodec`. For this numeric
conversion only, false (`T`) means −1, ambiguous (`0`) means 0, and true (`1`)
means +1. The first lane is the most significant digit; leading ambiguous
lanes are numeric zeroes. This interpretation does not change the meaning of
truth values or ternary fields elsewhere.

Encoding requires a positive width `n` and a value in the inclusive range
−(3ⁿ−1)/2 through (3ⁿ−1)/2. It returns exactly `n` lanes. Decoding accepts
any nonempty ternary field. Invalid or unrepresentable widths, values that do
not fit, and empty fields panic. Inputs are not mutated, results are owned,
and no truncation, framing, alignment, or implicit padding is performed.
Integer precision is not capped by this format, although runtime allocation
and field-width limits apply.

```clawr
const codec: ref BalancedTernaryInteger = {BalancedTernaryInteger.new()}
const trits = codec.encode(2, width: 3) // 0t01T
const value = codec.decode(trits)       // 2
```

The result can be written to a ternary lane stream, or composed with
[`InterleavedTritPairs`](./field-codecs.md) for a binary representation. The
numeric codec itself specifies no binary wire encoding; any framing and
padding must be provided separately.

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

## Signed LEB128

`SignedLEB128` implements `VariableBinaryIntegerCodec` for both negative and
non-negative integers. As with unsigned LEB128, groups of seven value bits are
ordered least significant first and each octet's most significant bit signals
continuation. Bit 6 of the last octet is the sign bit: decoding sign-extends
that bit. For example, `-3` is `0x7D`, `64` is `0xC000`, and `-65` is
`0xBF7F`. This is signed LEB128, not ZigZag encoding.

The service writes minimal encodings and rejects redundant positive or negative
sign-extension octets. Decoding also rejects empty, truncated, non-octet-aligned,
or trailing data. As with unsigned LEB128, invalid input panics, input is not
mutated, and returned values are owned. The integer representation is
mathematical and does not depend on host integer layout.

```clawr
const codec: ref SignedLEB128 = {SignedLEB128.new()}
output.write(codec.encode(-65))
const value = readSignedLEB128(input, maxOctets: 32)
```

`readSignedLEB128` has the same positive `maxOctets` requirement, consumption
and EOF behavior as `readUnsignedLEB128`. It stops after one encoding and does
not add padding or require an aligned stream cursor. Bound untrusted input:
whole-value decoding has no caller-supplied limit.
