# rngkit plan: random octets, from sources worth trusting, and repeatable generators kept apart

Written 2026-12-19 as a plan-level project at the owner's request. Nothing is built: there is no `Cargo.toml`, so no command in
this directory will run. The deliverable of this stage is the design and the obligation matrix in `ROADMAP.md`.

## Why

`cryptokit` draws no randomness. Where a function needs random octets it takes them from the caller, through
`cryptokit::random::Random`: one method, `fill(&mut self, &mut [u8]) -> Result<(), RandomError>`, which on failure must not fill the buffer
with a value it would give again (`cryptokit/docs/guide.md`, "Randomness"; `cryptokit/src/random.rs`). Every consumer in the workspace (`gsskit`'s
Kerberos confounders, `smbkit` and `iscsikit` challenge nonces, CHAP, session ids) needs a source to hand it. Nothing in the workspace
is that source yet. `rngkit` is that source, and the only place a generator is chosen.

## Two kinds of generator, kept apart by type

1. **Secure sources (the default).** Entropy from the operating system's generator and, where the CPU offers one, the hardware
   instruction (RDSEED/RDRAND on x86-64, the equivalent on other CPUs), combined so that no single source is trusted alone, plus an
   approved DRBG (NIST SP 800-90A) over them where a caller needs bulk output. These and only these implement the `Random` trait.
2. **Deterministic generators (opt-in, never the default).** Well-known non-cryptographic generators reproduced exactly, so a
   caller can replay a sequence or match the output of another program from a known seed: the POSIX `drand48` family, the
   Mersenne Twister and the like. Behind their own feature and their own types. **They do not implement `Random`.** A function that
   asks for secure randomness cannot be handed one, and the compiler says so; no wrapper may hide that.

The rule the matrix enforces: there is no silent fallback. If the operating system's source fails, the caller gets an error, not
a weaker generator. Choosing a repeatable generator is always an explicit act in the caller's code.

## Layout (recommended, not decided)

A Rust workspace, sans-I/O where there is any I/O to avoid, like `rdpkit`, `dnskit`, `pcapkit` and `diskkit`:

- `rngkit-core`: the trait surface only, no dependencies beyond `cryptokit`'s `Random`; what `gsskit` and other crates name.
- `rngkit`: the secure sources, mixing, health tests and the DRBG; `no_std` + `alloc`, with the operating-system and CPU
  sources as `std`/`unsafe`-gated features (the CPU instruction needs `unsafe` and runtime feature detection).
- `rngkit-legacy`: the deterministic generators, one feature each, every output pinned to a vector.
- `rngkit-cli` (later): `rngkit bytes N`, `rngkit seed ...`, `rngkit selftest`. Optional.

## Depends on

`cryptokit` for the `Random` trait, and for the hash, HMAC and block-cipher primitives a DRBG is built from (it has `hash`,
`cmac`, `ctr`, `aes`, `chacha`). Nothing else at run time. Consumers: `gsskit` (its `seal` already takes `Random`), `smbkit`, `iscsikit`, `msrpckit`.

## What is deliberately not built

- A generator marketed as secure that is not on the secure list; the secure list is closed and every member names its source.
- A second `Random` trait. This crate implements `cryptokit`'s.
- Entropy gathering of its own (timing jitter, disk or network noise). Only sources an operating system or a CPU vendor
  documents are used.
- Any use of a deterministic generator for a secret, key, nonce or challenge.
- Hardware other than the CPU instruction: TPM, smartcard and external RNG devices (`tpmkit`, `cardkit` may supply a `Random` later).

## Owner decisions that touch this project

R1 the name (unchecked on crates.io, PyPI and GitHub; nothing reserved). R2 whether the trait surface is `cryptokit`'s `Random`
as it stands (recommended) or a `rand_core` bridge feature as well. R3 whether the CPU instruction alone may ever be a source
(recommended: never alone, always mixed with the operating-system source; the default the owner asked for is the operating system
first). R4 licence, visibility and remotes (the MIT choice already made covers `gsskit` only). R5 which deterministic
generators to include and where reference vectors come from (see the sources table: several are not in any collection). R6
whether the DRBG lives here or in `cryptokit`. R7 whether `gsskit`'s `seal` takes `&mut dyn cryptokit::random::Random` now,
before `rngkit` exists. No decision was taken for the owner.
