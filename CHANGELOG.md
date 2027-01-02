# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/)
and this project adheres to the
[Haskell Package Versioning Policy](https://pvp.haskell.org/).

The entries up to 1.0.6 were written in November 2026, from the git history
and the tags of each release.

## [Unreleased]

## [1.0.8] - 2026-12-31

### Changed

- No longer depends on `cereal`: the blocks are read little-endian with `Data.Bits`.
  The hashes are the same.

### Removed

- `stack.yaml` and `flake.nix`: those of [jprupp/haskoin](https://github.com/jprupp/haskoin)
  build the package.

## [1.0.7] - 2026-12-15

### Added

- `flake.nix`: the package (its build runs the tests) and a development shell
  (`nix develop`) for Cabal without Hackage.
- This changelog, and a README and Haddock that give the purpose of the hash,
  its design, examples with the reference's hashes, its use in Bitcoin's Bloom
  filters and when not to use it.

### Changed

- `Setup.hs` is gone (the build type is Simple); `.gitignore` lists only what
  this build produces.
- `cereal` is a dependency of the library only.
- The test suite is an hspec suite named `spec` (`test/Spec.hs`) with the same
  14 vectors of Bitcoin Core's `hash_tests.cpp`. It no longer needs HUnit,
  test-framework, QuickCheck or `base16`: it decodes its hex with a few lines
  of its own that stop with an error on a character that is not a hex digit.
  The library is unchanged.
- The Travis configuration is gone. CI runs on GitHub Actions: it builds and
  tests every change once with Stack and builds the Haddock pages, through the
  workflow shared in [jprupp/tools](https://github.com/jprupp/tools).
- The code is formatted with ormolu (`haskell-format`).
- The description in `package.yaml` keeps its line breaks, so that the Cabal
  file has no line of 120 columns or more.
- The links to the reference implementation point to SMHasher on GitHub, and
  the homepage, bug tracker and repository are those of jprupp/murmur3.

## [1.0.6] - 2025-05-09

### Changed
- The author is JP Rupp, and the maintainer's address is
  jprupp@protonmail.ch.
- Built with Stack's LTS 23.21 snapshot.

## [1.0.5] - 2021-09-28

### Changed
- The package is described by `package.yaml` (hpack), and the Cabal file is
  generated from it.
- The tests use the `base16` package in place of `base16-bytestring`.
- Built with Stack's LTS 18.12 snapshot, without warnings.

## [1.0.4] - 2020-06-12

### Changed
- The license is MIT, in place of the Unlicense (public domain).
- The Cabal file names its default language, as Cabal 1.10 requires, and the
  repository has a `stack.yaml`.

## [1.0.3] - 2016-08-02

### Changed
- No upper bounds on the dependencies but `base`, so that the package builds
  with newer versions of `bytestring`, `cereal` and the test libraries.

## [1.0.2] - 2016-06-14

### Changed
- Builds with `cereal` 0.5.2 and `HUnit` 1.3.

## [1.0.1] - 2016-01-10

### Changed
- Faster: the hash is computed strictly, with a strict left fold over the
  blocks, where it built up thunks for each one before.
- Reads the blocks with `cereal` in place of `binary`, from the strict
  `ByteString` as it is, without converting it to a lazy one.
- Builds without `-Werror`, so that a new warning of a new compiler does
  not stop the build.

## [1.0.0] - 2015-06-15

### Added
- `murmur3`: MurmurHash3 x86_32 of a strict `ByteString` with a seed, as in
  the reference implementation of SMHasher.

[1.0.8]: https://github.com/jprupp/murmur3/compare/v1.0.7...v1.0.8
[1.0.7]: https://github.com/jprupp/murmur3/compare/v1.0.6...v1.0.7
[1.0.6]: https://github.com/jprupp/murmur3/compare/v1.0.5...v1.0.6
[1.0.5]: https://github.com/jprupp/murmur3/compare/v1.0.4...v1.0.5
[1.0.4]: https://github.com/jprupp/murmur3/compare/v1.0.3...v1.0.4
[1.0.3]: https://github.com/jprupp/murmur3/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/jprupp/murmur3/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/jprupp/murmur3/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/jprupp/murmur3/releases/tag/v1.0.0
