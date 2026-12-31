# uuid

[![BloodPkg](https://bloodpkg.org/badge/sv1ffff/uuid.svg)](https://bloodpkg.org/pkg/sv1ffff/uuid/)

Identifiers you can put in a URL, sort by the time they were made, and read
back when one arrives from somewhere else.

Three kinds:

- `Uuid.v4()` a random identifier, the one you use for anything.
- `Uuid.v7(millis)` a time-ordered identifier. Sorts by text in the order it
  was made, which is what makes it a good database key.
- `Ulid.at(millis, entropy)` the same idea in 26 characters of base32.

Both parse their own text and refuse anything else with the reason and the
position:

```
not an identifier: expected 32 hex digits at position 0 (in "018f4c8e")
```

## Install

```sh
blood pkg add uuid
```

## Use it

This program prints an order id, a row id and the complaint for a bad one. It
runs as written, in a package whose `entry` is `uuid.main`.

```blood
namespace uuid

pub fn main() -> u8 needs { std.sys.Stdio } fails { std.sys.IoError } {
    let order = Uuid.v7_with(1735000000123, [7, 7, 7, 7, 7, 7, 7, 7])
    let row = Ulid.at(1735000000123, [1, 2, 3, 4, 5, 6, 7, 8, 9, 10])
    let bad: Result<Uuid, Malformed> = try Uuid.parse("018f4c8e")
    let out = std.io.StdoutWriter.new()
    out.write_str("order  ${Uuid.to_text(order)}\n")?
    out.write_str("row    ${Ulid.to_text(row)}\n")?
    if bad is .Err(fault) {
        out.write_str("bad    ${Malformed.describe(fault)}\n")?
    }
    out.flush()?
    0
}
```

That prints:

```
order  0193f60f-067b-7000-8707-070707070707
row    01JFV0Y1KV145020G30G2GC1R8
bad    not an identifier: expected 32 hex digits at position 0 (in "018f4c8e")
```

## Versions and time

```blood
let a = Uuid.v4()                       // random, needs std.sys.Random
let b = Uuid.v7(1735000000123)          // now-ordered, needs std.sys.Random
let c = Uuid.v7_with(1735000000123, entropy)   // the same, with your bytes

Uuid.version(a)        // 4
Uuid.version(b)        // 7
Uuid.millis(b)         // 1735000000123
Uuid.is_variant_rfc(a) // true
Uuid.is_nil(Uuid.nil()) // true
```

`v7_with` and `Ulid.at` take the entropy and the moment from you, so the same
call always gives the same identifier. That is why the tests can assert on the
exact text, and why a service can generate ids in a test without stubbing a
clock.

## Reading and writing

```blood
Uuid.to_text(u)      // "018f4c8e-9b7a-7c3d-8e9f-0a1b2c3d4e5f"
Uuid.parse(text)     // accepts lowercase, uppercase and no hyphens
Uuid.compare(a, b)   // .Less, .Equal, .Greater, by value

Ulid.to_text(u)      // 26 characters, uppercase
Ulid.parse(text)     // case does not matter; I, L and O read as 1, 1 and 0
Ulid.millis(u)       // the moment it was made
Ulid.compare(a, b)
```

Sorting a list of `Uuid` v7 or `Ulid` by their text gives the order they were
made in, which is the point of both formats.

## When it refuses

`Uuid.parse` and `Ulid.parse` fail with `Malformed`, which carries the text it
was given, the position of the problem, and a reason:

```blood
let outcome: Result<Uuid, Malformed> = try Uuid.parse(text)
if outcome is .Err(fault) {
    fault.text      // what you passed
    fault.position  // 35
    fault.reason    // "expected a hex digit or a hyphen"
    fault.describe() // one line, ready to log or return
}
```

Reasons: `expected 32 hex digits`, `expected a hex digit or a hyphen`,
`expected 26 characters`, `the first character must be 0 to 7`,
`expected a character of the base32 alphabet`.

## Tests

```sh
blood test
```

Eighteen tests, offline. They check the shape of a v4 identifier against the
spec, a thousand of them for collisions, that v7 and Ulid sort in the order
they were made, that the same inputs give the same bytes, round trips through
text, uppercase and hyphenless input, and every refusal with its exact
position.

## Limits

- No name-based identifiers. There is no v3 or v5, because they need a hash of
  the name and `crypto` already owns that.
- No clock reading. `v7` and `Ulid.at` take the milliseconds from you, so a
  caller that wants "now" passes its own clock.
- Randomness comes from `std.sys.Random`. Nothing here seeds or stores it.
- `Uuid` and `Ulid` are 128-bit values held as two `u64` halves. There is no
  byte-array form and no serialization beyond the text.

## License

MIT. See LICENSE.
