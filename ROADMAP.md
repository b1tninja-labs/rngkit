# rngkit roadmap: the obligation matrix

Written 2026-12-19. `PLAN.md` holds the scope and what is not built. Rows are `Status | Obligation | Anchor | Test`; the row id leads
the Obligation cell and the milestone closes it.

Status: `[open]` is unbuilt, and every test cell says `(to be written)` because no code or test exists. `[ok]` is reserved for a row whose named
test exists and passed. In the Anchor column, "found by search, not read in full" means a `primarysource` search returned the
section; "sections to be read" means the detail must be checked against the text before it is built; "absent" means no collection
holds the document. No constant, step or vector here comes from memory.

## Milestones

| Milestone | Ends with | Rows |
|---|---|---|
| M0 | Sources read and recorded; this matrix; the link to `cryptokit::random::Random` fixed | src.read, src.gaps, kit.link, kit.stubs |
| M1 | Secure sources: the operating system, the CPU instruction, mixing, health tests; no fallback | trait.core, os.source, cpu.source, mix.sources, health.tests, safe.nofallback, safe.types, safe.debug, safe.zeroize |
| M2 | The DRBG and the first consumers | drbg.hash, drbg.ctr, drbg.reseed, link.gsskit |
| M3 | Deterministic generators, pinned to vectors | prng.trait, prng.drand48, prng.seeds, prng.mt19937, prng.msvcrt, prng.glibc |
| M4 | CLI and optional bridges | cli.bin, bridge.rand-core |
| M5 | Statistical sanity on the live sources, on a host the owner names | live.stats |

## Obligations

| Status | Obligation | Anchor | Test |
|---|---|---|---|
| [open] | `src.read`: read the standards each row cites and record them with what was not read in `docs/sources.md` (M0) | docs/sources.md | (to be written) |
| [open] | `src.gaps`: record the sources no collection holds (the Arm ARM text for `RNDR`, the Mersenne Twister paper, glibc `random`, the MSVCRT `rand`) and what each blocks (M0) | docs/sources.md | (to be written) |
| [open] | `kit.link`: the workspace builds against `cryptokit` and implements its `random::Random` for every secure source (M0) | `cryptokit/src/random.rs`; `cryptokit/docs/guide.md` Randomness | (to be written) |
| [open] | `kit.stubs`: every `[open]` row has an ignored test stub that names it (M0) | this file | (to be written) |
| [open] | `trait.core`: `rngkit-core` re-exports the one `Random` trait and defines nothing a consumer must implement twice; a source that fails returns the error; `Random` requires that a failing source not fill the buffer with a value it would give again, and `rngkit` chooses to leave it untouched (M1) | `cryptokit/src/random.rs` | (to be written) |
| [open] | `os.source`: a source over the operating system's generator: `BCryptGenRandom` on Windows, `getrandom(2)` on Linux, the platform's equivalent elsewhere; short reads are looped, errors surface, and nothing falls back to a file path or a clock (M1) | msdocs `BCryptGenRandom` (found by search, not read in full); the other platforms' pages to be read | (to be written) |
| [open] | `cpu.source`: a source over RDSEED, and RDRAND only as a documented secondary, with a bounded retry count, runtime feature detection and a failure that returns an error; AArch64 `RNDR` as the same trait. The instruction output is treated as an input to mixing, not as a finished generator (M1) | Intel SDM vol1 7.3.17 and AMD APM vol3 (x86); Arm register data for `RNDR` (failure behaviour needs the Arm ARM, R3); CVE-2025-68313; SP 800-90B and 800-90C for how a conditioned source is used | (to be written) |
| [open] | `mix.sources`: output is the combination of the operating-system source and, when present, the CPU source, so that a failure or a bias in one does not decide the result; the construction follows the RBG3(XOR) idea of SP 800-90C and states where it departs (M1) | SP 800-90C section 6.4 (found by search, not read in full) | (to be written) |
| [open] | `health.tests`: the CPU source is run through the repetition-count and adaptive-proportion health tests of SP 800-90B at start and continuously, and a failed test disables that source with an error. `RDSEED`/`RDRAND` output is not the noise source of 90B 4.3, so these tests are an extra check, not 90B conformance (M1) | SP 800-90B (sections to be read) | (to be written) |
| [open] | `safe.nofallback`: no code path moves from a failed secure source to a weaker one, a deterministic generator, a counter or a clock; a test makes each source fail and asserts an error (M1) | PLAN.md; RFC 4086 and RFC 8937 (found by search; to be read) | (to be written) |
| [open] | `safe.types`: only the secure sources implement `Random`; a test (compile-fail or a sealed marker) shows a deterministic generator cannot be passed where `Random` is required (M1) | PLAN.md | (to be written) |
| [open] | `safe.debug`: no `Debug`, `Display` or error output carries generator state, a seed or a key (M1) | `cryptokit/docs/guide.md` secrets rule | (to be written) |
| [open] | `safe.zeroize`: generator state and seeds are wiped on drop with the wiping `cryptokit` uses (M1) | `cryptokit/docs/guide.md` Secrets and wiping | (to be written) |
| [open] | `drbg.hash`: Hash_DRBG and HMAC_DRBG of SP 800-90A over `cryptokit` hashes, instantiate, generate and reseed with the nonce, personalization and prediction-resistance rules, checked against NIST test vectors once they are imported (the standard's sampled sections and the `cavp` collection have none) (M2) | SP 800-90A Rev. 1 (`sp800-90ar1`, sections to be read) | (to be written) |
| [open] | `drbg.ctr`: CTR_DRBG over AES, with and without a derivation function (M2) | SP 800-90A Rev. 1 (sections to be read) | (to be written) |
| [open] | `drbg.reseed`: a reseed counter and interval enforced, the instance refused after its limit, and a fork or a restored snapshot cannot reuse state: reseed on first use after either (a project requirement, not shown to be in 90A) (M2) | SP 800-90A Rev. 1 (sections to be read) | (to be written) |
| [open] | `link.gsskit`: `gsskit`'s `Authenticator::seal` already takes `&mut dyn cryptokit::random::Random` and `KerberosConfig` has no confounder fields; what remains is that `rngkit` implements the trait for it. That crate does not depend on `rngkit`, only on `cryptokit` (M2) | `gsskit/src/auth.rs`; owner decision R7 (answered yes) | (to be written) |
| [open] | `prng.trait`: a `Deterministic` trait with `seed`, `next_u32`, `next_u64`, `fill`, and `state`/`from_state` for replay; it is not `Random`, it says so in its name and its documentation, and it lives in `rngkit-legacy` behind a feature that is off by default (M3) | PLAN.md | (to be written) |
| [open] | `prng.drand48`: the POSIX 48-bit linear congruential family: `X(n+1) = (a*X(n) + c) mod 2^48` with `a = 0x5DEECE66D`, `c = 0xB`; `srand48` sets the high 32 bits from the low 32 bits of its argument and the low 16 bits to `0x330E`; `seed48`, `lcong48`, and the `lrand48`, `mrand48`, `drand48` conversions (`X >> 17`, `X >> 16` signed, `X * 2^-48`). Vectors: the POSIX EXAMPLES outputs for `erand48`, `jrand48` and `nrand48`; `srand48`, `seed48` and `lcong48` pins are derived from the formula (M3) | POSIX 2024 XSH drand48 DESCRIPTION and EXAMPLES | (to be written) |
| [open] | `prng.seeds`: a seed is a value with a name and a size, printable and parseable, so a run records the seed that reproduces it; seeding from the clock or the operating system is a separate, explicit constructor (M3) | PLAN.md | (to be written) |
| [open] | `prng.mt19937`: MT19937 and MT19937-64, `init_genrand`, `init_by_array`, tempering, the reference outputs that have a source (only the default-seed 10000th values). Single-value seeding and the 10000th default outputs come from the C++ documentation; `init_by_array` stays blocked, since the Matsumoto-Nishimura paper and reference program are in no collection (M3) | C++ Docs `mersenne_twister_engine` (zim); `init_by_array`: needs `mt19937ar.c` from the owner (R5) | (to be written) |
| [open] | `prng.msvcrt`: the Microsoft C runtime `rand`/`srand` generator, for matching programs built with it. Blocked: no collection documents the constants (M3) | absent (R5) | (to be written) |
| [open] | `prng.glibc`: glibc `random`/`srandom` (additive feedback; the type parameters and warm-up are unsourced) and the older BSD `rand`. Blocked: only the manual page is a candidate source and its algorithm text was not read (M3) | man collection (to be checked); glibc source absent (R5) | (to be written) |
| [open] | `cli.bin`: `rngkit-cli bytes|seed|selftest`; refuses to print secure output as text unless asked, and never accepts a seed for a secure source (M4) | PLAN.md | (to be written) |
| [open] | `bridge.rand-core`: an optional feature that adapts the secure sources to the `rand_core` traits and back, off by default so the core has no third-party dependency (M4) | owner decision R2 | (to be written) |
| [open] | `live.stats`: bulk output from each live source passes the NIST SP 800-22 battery at a stated sample size, run on a host the owner names; a pass is a sanity check, not a certification (M5) | SP 800-22 Rev. 1 (`sp800-22r1`, sections to be read); owner decision D6 | (to be written) |
