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
