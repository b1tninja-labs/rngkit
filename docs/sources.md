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

## Read on 2026-12-20 (third pass, primarysource tools only)

One read-only subagent read these; its report is not re-read by me. Pointers to check, not verdicts.

- SP 800-90A Rev. 1 Tables 2 (10.1) and 3 (10.2.1) are STILL garbled in the extraction: seedlen, outlen, maximum request bits and reseed_interval are unreadable for every mechanism. Do not code constants from them; read the PDF. Table 3 fragments suggest blocklen 64 and 128 and df lengths of 2^35, but the superscripts are lost.
- SP 800-90C 6.5 (RBG3(RS)), read in full: s is the highest strength of the DRBG; per s output bits take s+64 bits of fresh entropy and reseed first, then generate; additional input only on the first iteration (6.5.1.2). CTR_DRBG without a derivation function reseeds with keylen+outlen full-entropy bits through Get_entropy_bitstring(Method_1), so it needs external conditioning unless the source is full entropy. Hash, HMAC and CTR with df use Method A (request s+64) or Method B (64 extra bits as additional input). Requests are atomic and sequential; a direct DRBG request after RBG3(RS) needs a reseed with at least s+64 first (6.5.2). Entropy must come from independent validated sources (6.5.2 item 1), so a CPU-plus-OS mix qualifies only if validated. 6.4.2: the XOR input must come from validated physical sources, must not also seed the DRBG, and the DRBG must be reseeded after a bound (garbled in the text as '217 or more bits', presumably 2^17, verify). Not read: 6.3, 2.6 item 11, A.2 Table 4, B.5, B.6, 8.1, 3.2.2.2.
- SP 800-90B 3.1.5.1.2 (vetted conditioner entropy: Output_Entropy, formula garbled), 3.1.5.2 (non-vetted: min(Output_Entropy, 0.999*nout, h'*nin); do not truncate after a non-vetted conditioner), 4.5 (developer tests: a value repeated more than 100/H times detected with at least 99%; P rising from 2^-H to 2^(-H/2) detected with at least 50% within 50 000 samples).
- RFC 8937 sections 3-9: G'(n) = Expand(Extract(H(Sig(sk,tag1)), G(L)), tag2, n); Sig MUST be deterministic or use an independent reliable source; tag1 per device/protocol, tag2 a per-invocation nonce; it cannot protect against cloned CSPRNG state (VM snapshot, fork); needs a secret key, so it does not apply to a bare library. RFC 4086 5.3-5.6: mixing cannot stretch entropy; AES or SHA-family preferred mixers; 7.1.x and 7.2 not read.
- Refinement to the 2026-12-19 note: the RBG3(RS) 's+64 bits per s generated' holds, except CTR_DRBG without df, which uses keylen+outlen full-entropy bits.
