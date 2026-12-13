# murmur3

[![Hackage](https://img.shields.io/hackage/v/murmur3.svg)](https://hackage.haskell.org/package/murmur3)
[![CI](https://github.com/jprupp/murmur3/actions/workflows/ci.yml/badge.svg)](https://github.com/jprupp/murmur3/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/jprupp/murmur3/blob/master/LICENSE)

MurmurHash3 in pure Haskell: the 32-bit x86 variant, giving the same hashes as
Austin Appleby's [reference implementation][smhasher]. It is the hash of
Bitcoin's Bloom filters (BIP 37), and
[haskoin-core](https://github.com/jprupp/haskoin-core) uses it for them.

Read this if you need MurmurHash3 exactly, to agree with another program that
uses it. If you only need some fast hash, use any hash you like.

Links: [API documentation](https://hackage.haskell.org/package/murmur3),
[changelog](CHANGELOG.md), [bug reports](https://github.com/jprupp/murmur3/issues).

## Install

Add it to the dependencies of your package:

```yaml
dependencies:
  - murmur3 >= 1.0.6
```

It has no C code, and depends only on `bytestring` and `cereal`.

## Use

`murmur3 seed bytes` gives the hash of a strict `ByteString`:

```haskell
import Data.Hash.Murmur (murmur3)
import qualified Data.ByteString.Char8 as C
import Text.Printf (printf)

main :: IO ()
main = do
  printf "0x%08x\n" (murmur3 0 (C.pack "hello"))  -- 0x248bfa47
  printf "0x%08x\n" (murmur3 1 (C.pack "hello"))  -- 0xbb4abcad
```

The seed picks one hash function out of a family: other seeds give unrelated
hashes of the same bytes.

## Bloom filters

A Bloom filter needs several hash functions. In BIP 37, hash function `i` is
MurmurHash3 with the seed `i * 0xFBA4C795 + tweak`, wrapping around at 2^32,
where the tweak is a number that the filter's owner picks. The bit it sets is the hash modulo the
number of bits of the filter:

```haskell
import Data.ByteString (ByteString)
import Data.Hash.Murmur (murmur3)
import Data.Word (Word32)

-- | The bit that hash function i of a filter of so many bytes sets for an item.
bloomBit :: Word32 -> Word32 -> Int -> ByteString -> Word32
bloomBit tweak i bytes item =
  murmur3 (i * 0xFBA4C795 + tweak) item `mod` (fromIntegral bytes * 8)
```

## Design

- **x86_32 only.** MurmurHash3 has three variants (x86_32, x86_128, x64_128)
  with different hashes. Bitcoin, and most protocols that name a 32-bit
  MurmurHash3, mean x86_32. The 128-bit variants are not here.
- **The same hash on every machine.** The reference reads each block of four
  bytes in the machine's byte order. This package reads them little-endian
  everywhere, as the reference does on x86 and ARM and as protocols specify.
- **Strict, whole input.** The hash mixes in the length of the input in its
  last step, so there is no incremental interface. Use `toStrict` on a lazy
  `ByteString`.
- **Follows the reference step by step**, with the same constants, so you can
  read the two side by side.

## Not for security

MurmurHash3 is not a cryptographic hash: collisions are easy to make on
purpose, whatever the seed. Where an attacker picks the input, as in a hash
table that a server fills from requests, use SipHash or SHA-256.

## Develop

Nix is the everyday builder (`haskell-dev.toml` says so); Stack and Cabal work
too.

```sh
nix develop                    # a shell with GHC, the dependencies, cabal-install and hpack
nix develop -c cabal test      # build and test with Cabal
nix develop -c cabal haddock   # the Haddock pages
nix build                      # the library, with its tests run in Nix's sandbox
stack test                     # with Stack, on the snapshot of stack.yaml
```

`nix build` and `nix flake check` run the tests; to use the package from
another flake, take `murmur3.packages.${system}.default` of
`github:jprupp/murmur3`. Nix sees only files that git knows: `git add -N` a
new file before building. The project's binary cache is
`https://packages.haskoin.com/nix`; Nix uses it for a trusted user or with
`--accept-flake-config`.

The tests check the 14 vectors of Bitcoin Core's `hash_tests.cpp`: inputs of
0 to 9 bytes, with several seeds, which reach every length of the tail.

Tools from [jprupp/tools](https://github.com/jprupp/tools):

```sh
haskell-dev test           # tests, with the builder of haskell-dev.toml
haskell-dev docs           # build the Haddock pages and check the comments
haskell-format             # format every Haskell file with ormolu
haskell-release --dry-run  # build, test and pack a release without publishing
```

CI builds and tests every change once with Stack against the libraries of
Ubuntu, through the workflow shared by jprupp's Haskell packages. Pull
requests are welcome.

## License

MIT; see [LICENSE](LICENSE).

[smhasher]: https://github.com/aappleby/smhasher/blob/master/src/MurmurHash3.cpp
