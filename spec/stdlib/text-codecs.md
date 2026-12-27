&nbsp; / &nbsp; [Clawr Standard Library](./README.md)

# Binary Text Codecs

`BinaryTextCodec` is a role for whole-value conversions between text and binary
fields. The role does not select an encoding; each implementation defines its
own format. Its executable declarations are in
[text-codecs.clawr](./src/text-codecs.clawr).

```clawr
role BinaryTextCodec {
    func encode(_ text: string) -> bitfield
    func decode(_ bits: bitfield) -> string
}

const codec: ref UTF8 = {UTF8.new()}
const bits = codec.encode("å € 😀")
const text = codec.decode(bits)
```

`UTF8`, `ASCII`, and `Latin1` are stateless, reusable services implementing
this role. Both methods process a complete value, return an owned value, and do
not mutate their input. Different implementations can be passed as
`ref BinaryTextCodec`.

All three codecs use eight MSB-first lanes per octet and require an
octet-aligned binary field when decoding. Empty values and embedded U+0000 are
preserved. Invalid input panics; there is no replacement, normalization, or
padding.

## UTF-8

`UTF8` interprets text as a sequence of Unicode scalar values and converts it
to or from the standard UTF-8 encoding, in text order.

The codec preserves scalar values exactly: it performs no Unicode normalization,
does not add or remove a byte-order mark, and treats U+FEFF as an ordinary
scalar value. U+FFFD is permitted when it is present in the input; the codec
does not insert replacement characters.

Decoding requires a binary field whose length is a multiple of eight. It
rejects malformed or truncated sequences, overlong encodings, encoded
surrogates, and values greater than U+10FFFF. Encoding rejects input that is
not a sequence of Unicode scalar values. Invalid input panics; it is never
silently repaired or padded. The example runtime stores string content as
UTF-8 bytes and validates those bytes on encoding; that representation is not
part of the codec's portable contract.

## ASCII and Latin-1

`ASCII` implements US-ASCII: U+0000 through U+007F map to octets `00` through
`7F`. Encoding any other scalar or decoding an octet `80` through `FF` panics.

`Latin1` implements ISO-8859-1: U+0000 through U+00FF map directly to octets
`00` through `FF`. Encoding any other scalar panics; every octet is valid
when decoding. In particular, octets `80` through `9F` represent C1 control
characters, not the Windows-1252 characters at those positions.

Both encoders also reject invalid text. Neither codec transliterates or
substitutes unrepresentable characters.

The codecs are whole-value, not incremental: callers must assemble all octets
of an encoded value before decoding it. Stream chunk boundaries may occur
inside a UTF-8 sequence. Streaming text adapters, structured errors, and
ternary text encodings are separate work.

For example, text can be written to a binary lane stream without coupling the
stream to UTF-8:

```clawr
const codec: ref UTF8 = {UTF8.new()}
const output = openBitfieldFileOutput("message.json")
output.write(codec.encode(serializeJSON(value)))
output.close()
```

JSON decoding is not yet provided.
