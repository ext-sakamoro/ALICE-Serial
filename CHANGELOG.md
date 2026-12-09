# Changelog

All notable changes to this project are documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.0] - Unreleased

### Security
- serde / serde_core / serde_derive from 1.0.229 to 1.0.230 (1.0.229 was yanked; 2 Cargo.lock file(s), no other dependency moved)

### Changed

- Licence: from `MIT OR Apache-2.0` to `LicenseRef-Proprietary` from this version (the source stays published for reading; using it needs a written agreement); published versions keep their licence
- Breaking: each value has exactly one encoding and the decoder accepts only that one: integers in their shortest form, map keys in strictly ascending order of their encodings with no duplicates. Map entries are written in that order whatever their order in `Value::Map`. Floats are carried bit-exact (NaN payloads and `-0.0` kept), so each bit pattern has one encoding
- Breaking: `encode` writes the header `ALSR` + format version 1 (`u16` little-endian) before the value, and `decode` checks it and refuses bytes after the value. `encode_value` / `decode_value` read and write a value without the header
- Breaking: `encode`, `encode_value`, `decode`, `decode_value` and `decode_varint` return `Result<_, SerialError>`; `SerialError` names each refusal (`InvalidTag`, `NonCanonical`, `UnsortedKeys`, `DuplicateKey`, `TooDeep`, `TooLong`, `TrailingBytes`, `BadMagic`, `UnsupportedVersion`, ...) and is `#[non_exhaustive]`; `InvalidFormat` is removed
- `decode_varint` refuses a longer form than the value needs and values over `u64::MAX`; `encode_varint` writes at most 10 bytes in a bounded loop
- `src/format-1.txt` is kept byte-exact on every checkout (`.gitattributes`), since `SERIAL_SEMANTICS_ID` hashes it; CI also runs on Windows
- CI and Security & Hygiene also run on `ci/**` branches and on demand; Security & Hygiene runs on every push (no paths filter); a run on `main` is never cancelled by a later push

### Added

- `bounded`: `len_within(len, elem_size, remaining)` accepts a length or count read from input only when that many `elem_size`-byte elements fit in the bytes that remain, and `len_at_most(len, limit)` bounds a length read from a stream by a named limit; both use checked arithmetic and return `LenError` (the length, the bound and `LenErrorKind::Remaining` / `Limit` / `Overflow` / `ZeroElementSize`), so a decoder sizes an allocation by the input it has, never by a claim in it
- `Value::F32` (tag `ca`, big-endian bits) and packed arrays `F32Array` / `F64Array` / `U32Array` / `U64Array` / `I64Array` (tags `d4`..`d8`, element count then fixed-width little-endian words), so numeric vectors take 4 or 8 bytes per element
- `MAX_DEPTH` (64): the encoder and the decoder refuse arrays and maps nested deeper, so a crafted input cannot exhaust the stack
- A forged length or count is refused before it sizes an allocation, and counts nested in each other cannot multiply memory: containers grow with the items decoded, never from a count (`tests/decode_alloc_bound.rs` measures the largest allocation and the peak of live bytes with a counting allocator)
- `FORMAT_SPEC` (the rules of format 1 as text) and `SERIAL_SEMANTICS_ID` (its SHA-256), to be kept next to stored bytes and compared by the reader
- `tests/canonical.rs`: a golden encoding per type, bit-exact floats (NaN payloads, signalling and negative NaN, `-0.0`, subnormals), and every input of up to 2 bytes and 20,000 sampled longer ones either fail or re-encode to exactly themselves
- Fuzz targets `fuzz_decode` (any bytes: no panic, accepted bytes re-encode to themselves) and `fuzz_roundtrip` (a built value: `encode(decode(encode(v))) == encode(v)`)
- `bincode1` (feature `serde`, `no_std` + `alloc`): the bincode 1 default layout (bincode 2's `config::legacy()`) for any serde type — `to_vec` / `encode_into` write at most a given limit, `from_slice` reads the whole input and refuses trailing bytes, `from_slice_prefix` returns the value and the bytes used; every length is checked against the remaining bytes and the limit before it sizes anything; values nested deeper than `DEFAULT_MAX_DEPTH` (128) levels are refused, each enum, `Some` value, sequence, map, tuple, struct and newtype struct being one level, so a type that recurses through any of them is bounded (`from_slice_with_depth` / `from_slice_prefix_with_depth` name another depth), where bincode itself exhausts the stack; a sequence of zero-size elements is refused on encode, since it could not be read back; `Bincode1Error` names each refusal. `BINCODE1_LAYOUT` (the rules as text, kept byte-exact by `.gitattributes`) and `BINCODE1_LAYOUT_ID` (its SHA-256)
- `tests/bincode1.rs`: hand-written bytes for every serde data-model kind, the refusals, the limit on both sides and the layout identifier
- `fuzz/`: a differential check against bincode 1.3.3 and bincode 2.0.1 (`config::legacy()`) — fuzz target `fuzz_bincode1_diff` and a stable test over a fixed corpus (CI job `bincode1`); bincode is a dependency of `fuzz/` only, which has its own lockfile, and `scripts/no_bincode_in_graph.sh` fails CI when bincode enters alice-serial's own graph

### Fixed
- `bincode1`: the error the private encoder and decoder carry is one pointer wide (`Bincode1Error` boxed inside, unboxed once by the public functions; the public type, its variants and its text are unchanged) serde's derived `Serialize` / `Deserialize` of an enum keep one `Result<(), Error>` per variant arm in a debug build, so the 32-byte error made one nesting level of ALICE-SDF's `SdfNode` (about 140 variants) take 75,104 bytes of stack against bincode 1.3.3's 30,032 (aarch64): a left-deep chain bincode 1 encoded on a 2 MiB thread (68 levels) overflowed at 26 Now 67 levels on 2 MiB and 273 on 8 MiB (bincode 1.3.3: 68 / 277) A compile-time assertion keeps `Result<(), _>` one pointer wide; `tests/bincode1_stack.rs` round-trips a 40-level chain of a 130-variant enum on a 2 MiB thread in a child process (27 levels fit before, 54 now) Bytes unchanged (fixtures and the bincode differential test); release encode + decode of a 300-level SdfTree chain: 129 µs before, 101-104 µs after

- A string, byte string, array or map longer than `u32::MAX` was written with a truncated length; it is now refused with `TooLong`

## [0.1.2] - 2026-10-24

### Changed

- The source repository is published with a single initial commit; the code is the same as 0.1.1
- Comments in the CI workflows, `deny.toml`, `dependabot.yml`, `rust-toolchain.toml` and `scripts/preflight.sh` no longer refer to notes outside this repository
- README: the dependency line uses this repository at tag `v0.1.2`
- `Cargo.lock` is tracked and CI builds with `--locked`

## [0.1.1] - 2026-09-14

- crates.io metadata (repository / keywords / categories)

## [0.1.0] - 2026-09-14

- Initial release
