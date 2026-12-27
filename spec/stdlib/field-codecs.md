&nbsp; / &nbsp; [Clawr Standard Library](./README.md)

# Ternary Field Encodings

`TritfieldBinaryCodec` describes whole-value conversions between ternary and
binary fields. `InterleavedTritPairs` implements the following explicit
encoding, independently of the runtime's in-memory representation:

| Ternary lane | Displayed symbol | Binary pair |
|---|---|---|
| false | `T` | `00` |
| ambiguous | `0` | `01` |
| true | `1` | `11` |
| invalid | — | `10` |

Pairs are concatenated in ternary lane order; the first bit in each pair is
the high bit. Thus `0tT01` becomes `0b000111`. This maps **states**, not
numeric ternary digits, and does not assign a numeric meaning to a truthvalue.

Encoding produces exactly two binary lanes per ternary lane. Decoding requires
an even number of binary lanes and rejects `10` in any pair. Empty fields are
valid. Wrong-kind inputs, incomplete pairs, invalid pairs, oversized results,
and allocation failures panic. Operations do not mutate inputs and return
owned values.

```clawr
const codec: ref InterleavedTritPairs = {InterleavedTritPairs.new()}
const bits = codec.encode(0tT01)  // 0b000111
const trits = codec.decode(bits)  // 0tT01
```

The codec does not add length information, records, or padding. Binary lane
stream chunks may split a pair; assemble complete pairs before decoding.
When using the binary file adapter, the format must separately specify the
trit count or bit length and any padding needed to finish an octet. For
example, a format could write `0b000111` followed by two zero padding bits,
producing octet `0x1C`. A reader that knows the length is three trits must
read six encoded bits and discard the two specified padding bits. Decoding the
whole octet instead would produce an extra false lane: `00` is a valid pair.

This encoding is not the only possible binary representation and does not
define a ternary file format or native ternary storage. The executable
declarations are in [field-codecs.clawr](./src/field-codecs.clawr).
