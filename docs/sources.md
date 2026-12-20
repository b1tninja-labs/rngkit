# rngkit sources

Queried through the `primarysource` tools on 2026-12-19, plus `cryptokit`'s own files. Nothing was downloaded. "Readable" means the
tools return it; it does not mean the sections a row needs were read.

| Document | State | Note |
|---|---|---|
| `cryptokit::random::Random` | read in this repository | the one trait; `fill` returns `Result<(), RandomError>`, a failing source must not fill the buffer; the crate draws no randomness itself |
| POSIX 2024, XSH drand48 | readable; read in full for DESCRIPTION | `a = 5DEECE66D`, `c = B`, `m = 2^48`; `srand48` low 16 bits `330E`; `lrand48` is `X * 2^-17` floored; `mrand48`/`jrand48` `X * 2^-16` floored; `drand48` `X * 2^-48`. No test vectors in the text; `drand48` and `lrand48` are not required to be thread-safe |
| NIST SP 800-90A Rev. 1 (`sp800-90ar1`) | readable; not read | DRBG mechanisms |
| NIST SP 800-90B (`sp800-90b`) | readable; scope section seen in search | entropy sources and health tests |
| NIST SP 800-90C (`sp800-90c`) | readable; RBG3(XOR) section seen in search (6.4) | composing sources and DRBGs |
| NIST SP 800-22 Rev. 1 (`sp800-22r1`) | readable; not read | statistical test suite |
| RFC 4086 (BCP 106) | readable; current; section 3 'Entropy Sources' seen in search | randomness requirements for security |
| RFC 8937 | readable; informational; section 8 seen in search | randomness improvements for security protocols; says not to use randomness from sources with dubious guarantees |
| msdocs `BCryptGenRandom` | readable; syntax and remarks seen in search | the Windows operating-system source |
| Intel SDM RDRAND/RDSEED; Arm ARM RNDR | absent from every collection searched; only compiler flags and glibc feature names mention them | blocks `cpu.source` detail (R3) |
| Mersenne Twister (Matsumoto and Nishimura 1998), `mt19937ar.c` | absent | blocks `prng.mt19937` (R5) |
| MSVCRT `rand`, glibc `random`/BSD `rand` | absent or unchecked | block `prng.msvcrt`, `prng.glibc` (R5) |
| Linux `getrandom(2)`, BSD `arc4random` | man collection exists; not searched | to be read for `os.source` |

## Read on 2026-12-19 (second pass, primarysource tools only)

Four read-only subagents read these; their reports are not re-read by me. Treat each line as a pointer to check, not a verdict.

### SP 800-90A Rev. 1 (`sp800-90ar1`)

- Mechanisms: Hash_DRBG (10.1.1), HMAC_DRBG (10.1.2), CTR_DRBG (10.2.1). Strengths 112, 128, 192, 256 only (8.4); instantiate rounds up (9.1).
- CTR_DRBG without a derivation function takes exactly seedlen bits of entropy and no nonce (10.2.1.3.1); with one it needs a nonce (10.2.1.3.2). The df is optional only when the source gives full entropy.
- Nonce: at least strength/2 bits of entropy or unique (8.6.7). Personalization string optional (8.7.1). Prediction resistance is set at instantiate (8.8, 9.3.3).
- Known-answer tests are required before use (11.3). No CAVP vector location is given in the text read.
- NOT READ, and the extraction garbles them: the numeric tables 2 (10.1), 3 (10.2.1) and C-1 (C.4), so seedlen, outlen, maximum request size, reseed_interval and length limits are unread. Check the PDF before coding any constant. Also not read: the Appendix B bodies (whether they hold numeric vectors is unknown), 10.1.1.3, 10.1.2.4-5, 10.2.1.5.2, 10.3.1, 10.3.3.

### SP 800-90B, 90C, RFC 4086, RFC 8937

- 90B 4.3: continuous and start-up health tests are required; start-up covers at least 1024 samples. 4.4.1 repetition count `C = 1 + ceil(-log2(a)/H)`; 4.4.2 adaptive proportion, window 1024 (binary) or 512. Not read: 3.1.5.1.2, 3.1.5.2, 4.5, 6.
- 90C 6.4 RBG3(XOR): request n entropy bits, abort on failure, generate n DRBG bits, XOR; 6.5 RBG3(RS): reseed with s+64 bits per s generated. Not read: 6.5.1.x, B.5, B.6.
- RFC 4086: 5 recommends mixing several uncorrelated sources even with good hardware; 5.1 XOR is a trivial mixer and fails on correlated inputs. Does not mention RDRAND. RFC 8937 section 3 defines G'(n) with Extract/Expand over a signature and the CSPRNG output; sections 4-9 not read.
- `BCryptGenRandom` (msdocs, updated 2025-07-22): flags 0, `BCRYPT_USE_SYSTEM_PREFERRED_RNG` (0x2, needs a NULL algorithm handle and PASSIVE_LEVEL), `BCRYPT_RNG_USE_ENTROPY_IN_BUFFER` ignored from Windows 8. Default is SP 800-90 CTR_DRBG. Error codes listed are "not limited to".
- `getrandom(2)` (Linux man-pages 6.20): blocks until initialised unless `GRND_NONBLOCK`; reads of up to 256 bytes after initialisation return in full; larger reads may be partial or fail with EINTR. There are no BSD or macOS pages in the man collection; `arc4random(3)` is the Linux page only.
- RDRAND/RDSEED/Arm RNDR: confirmed ABSENT (man, msdocs, nist, info, rfc searches). The `sysvabi`, `iso` and `draft` collections were not searched.

### Deterministic generators (for `rngkit-legacy`)

| Generator | Citable text | Notes |
|---|---|---|
| POSIX drand48 family | `posix-2024` functions/drand48; `man:drand48(3)`; `info:libc` 19.8.3 | constants as in the table above; `seed48` and `lcong48` semantics also given; no vectors; `drand48_r` not read |
| ISO C `rand` | `man:rand(3)` EXAMPLES quoting POSIX.1-2001; POSIX 2024 `rand` | sample: `next = next*1103515245 + 12345; (next/65536) % 32768`; ISO 9899 itself absent; absence of the sample from the 2024 text was only grep-checked over part of the pages |
| MT19937 / 64 | ABSENT | RFC 8682 (TinyMT32) is a different generator |
| MSVCRT `rand` | ABSENT | msdocs queries returned nothing |
| glibc `random` | prose only: `man:random(3)`, `info:libc` 19.8.2 | no TYPE_0..4 degrees or separations, no seeding constants, no vectors |
| BSD `random` | none beyond the glibc prose | |
| .NET `System.Random` | ABSENT | `dotnet_*` holds ECMA-335 and companions only |
| PCG, xorshift, SplitMix | ABSENT | |
| Plan 9 `rand` | `plan9:rand.2` | modulus and exponents lost in extraction; not citable |

Consequence: `prng.drand48` can cite POSIX; `prng.mt19937`, `prng.msvcrt` and `prng.glibc` stay blocked until the owner supplies a source (R5). `src.read` and `src.gaps` stay `[open]`: the readings above are partial and a check test does not exist yet.
