# rngkit sources

Queried through the `primarysource` tools on 2026-12-19, plus `cryptokit`'s own files. Nothing was downloaded. "Readable" means the
tools return it; it does not mean the sections a row needs were read.

| Document | State | Note |
|---|---|---|
| `cryptokit::random::Random` | read in this repository | the one trait; `fill` returns `Result<(), RandomError>`, a failing source must not fill the buffer with a value it would give again; the crate draws no randomness itself |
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
- SP 800-90B 3.1.5.1.2 (vetted conditioner entropy: Output_Entropy, formula garbled), 3.1.5.2 (non-vetted: min(Output_Entropy, 0.999*nout, h'*nout); do not truncate after a non-vetted conditioner), 4.5 (developer tests: a value repeated more than 100/H times detected with at least 99%; P rising from 2^-H to 2^(-H/2) detected with at least 50% within 50 000 samples).
- RFC 8937 sections 3-9: G'(n) = Expand(Extract(H(Sig(sk,tag1)), G(L)), tag2, n); Sig MUST be deterministic or use an independent reliable source; tag1 per device/protocol, tag2 a per-invocation nonce; it cannot protect against cloned CSPRNG state (VM snapshot, fork); needs a secret key, so it does not apply to a bare library. RFC 4086 5.3-5.6: mixing cannot stretch entropy; AES or SHA-family preferred mixers; 7.1.x and 7.2 not read.
- Refinement to the 2026-12-19 note: the RBG3(RS) 's+64 bits per s generated' holds, except CTR_DRBG without df, which uses keylen+outlen full-entropy bits.

## Read on 2026-12-20 (fourth pass, primarysource tools only)

One read-only subagent read these; its report is not re-read by me. Pointers to check, not verdicts. Section refs are SP 800-90A Rev. 1.

- 10.1.1.3 Hash_DRBG reseed: `seed_material = 0x01 || V || entropy_input || additional_input`; `V = Hash_df(seed_material, seedlen)`; `C = Hash_df(0x00 || V, seedlen)`; `reseed_counter = 1`.
- 10.1.1.4 Hash_DRBG generate: if `reseed_counter > reseed_interval` return "reseed required"; if additional input is non-null, `w = Hash(0x02 || V || additional_input)` and `V = (V + w) mod 2^seedlen`; `returned_bits = Hashgen(n, V)`; `H = Hash(0x03 || V)`; `V = (V + H + C + reseed_counter) mod 2^seedlen`; `reseed_counter += 1`. Hashgen: `m = ceil(n/outlen)`, `data = V`, append `Hash(data)` and increment `data` mod 2^seedlen, leftmost `n` bits.
- 10.1.2.4 and 10.1.2.5 HMAC_DRBG reseed and generate: reseed is `Update(entropy_input || additional_input)`; generate runs `Update(additional_input)` first only if it is non-null, then `V = HMAC(Key, V)` appended until `n` bits, then `Update(additional_input)` again even when it is empty, then the counter. HMAC_DRBG_Update (10.1.2.2) was NOT READ in this pass.
- 10.2.1.5.2 CTR_DRBG generate with a derivation function: additional input becomes `Block_Cipher_df(additional_input, seedlen)` or `0^seedlen`; V is incremented (only the rightmost `ctr_len` bits when `ctr_len < blocklen`) and encrypted until `n` bits; a final `CTR_DRBG_Update` with the same additional input; counter incremented. CTR_DRBG_Update (10.2.1.2) was NOT READ. The text's own cross-reference "Section 9.3.3" in this step looks like a typo for 9.3; check before citing.
- 10.3.1 Hash_df: `counter = 0x01`, `Hash(counter || no_of_bits_to_return (32 bits) || input_string)` per block, leftmost bits, at most 255*outlen. 10.3.2 and 10.3.3 Block_Cipher_df: at most 512 output bits; `S = L || N || input || 0x80` zero-padded; `K` is the leftmost keylen bits of the bytes 0x00..0x1F; `BCC` over `IV || S` with `IV = i` as 32 bits padded to outlen; then a chain of `Block_Encrypt` calls; Block_Encrypt is single-block ECB.
- 11.1 is a documentation checklist, not an algorithm.
- Appendix B: pseudocode with example parameters only (B.1 SHA-1 Hash_DRBG: outlen 160, seedlen 440, 5000 bits per request, reseed_interval 100000). No numeric worked vectors in the parts sampled; B.1.1, B.1.3, B.2 and B.3.x bodies NOT READ line by line. Known-answer vectors must come from elsewhere (CAVP is not served by the tools), so `drbg.*` rows have no citable vector yet.
- RFC 8681 3.5 and Appendix B: no Park-Miller constants or vectors (it uses TinyMT32 from RFC 8682; Park-Miller is defined in RFC 5170 5.7, NOT READ; TinyMT32 vectors NOT READ).

## Read on 2026-12-25 (fifth pass: subagents, partly re-read)

### Re-read by the recording session

- `posix-2024§functions/drand48` EXAMPLES (informative) publishes five outputs and states each for `erand48`, `jrand48` and `nrand48`. All fifteen match the formula when computed. They do not cover `srand48`, `seed48` or `lcong48`. This supersedes the earlier "POSIX gives none".
- `zim` C++ Docs `devdocs_en_cpp§numeric/random/mersenne_twister_engine` gives the MT19937 and MT19937-64 parameters, the transition and tempering steps and default seed 5489; its constructor page gives single-value seeding and the 10000th outputs 4123659995 and 9981545732273789042. Both outputs were reproduced from the parameters. This supersedes "ABSENT" for those two; `init_by_array` and other seeds stay absent. The text is CC BY-SA: implement from the description, copy no code.
- `sdm§vol1.7.3.17.1`: `RDRAND` is reported by CPUID.01H:ECX[30]; CF=1 means valid data; retry a limited number of times on CF=0 (the example uses 10); the DRBG is designed for SP 800-90A; on a self-test failure it returns no data.
- `CVE-2025-68313` (kernel CNA record): on Zen 5 the 16-bit and 32-bit `RDSEED` forms can return 0 at a non-random rate with CF=1. The record points to AMD-SB-7055 (not available) and is silent on the 64-bit form. CF=1 therefore does not prove a good value.

### Reported by a subagent, not re-read

- `sdm§vol1.7.3.17.2`, `sdm§vol2.RDRAND`, `.RDSEED`; `apm-3§vol3.RDRAND`, `.RDSEED`: `RDSEED` is CPUID.07H.00H:EBX[18]; same limited-retry advice; AMD states no count.
- `arm:feat/FEAT_RNG`, `arm:reg/RNDR`, `arm:reg/RNDRRS`: from Armv8.4, `ID_AA64ISAR0_EL1.RNDR` bits [63:60]; the registers also exist under `FEAT_RNG_TRAP`. Failure indication is not readable (the Arm ARM is not imported).
- `man:getrandom(2)` and `msdocs:nf-bcrypt-bcryptgenrandom`: up to 256 bytes return in full once initialised, larger requests may be short; any non-success `NTSTATUS` is failure and the length is a `ULONG`.
- MSVCRT `rand`: no source. The POSIX sample `rand` is not identified as MSVCRT and must not stand in for it. `sdkheaders` was not searched: it needs the owner to accept Microsoft's terms.
- glibc `TYPE_0` to `TYPE_4`: degrees, separations, seeding and outputs still absent.
- SP 800-90A Tables 2 and 3, read from the cached PDF's glyph positions (pages 47 and 58), reported as: seedlen 440 (SHA-1, SHA-224, SHA-256 and the 512/t variants) and 888 (SHA-384, SHA-512); AES-128/192/256 seedlen 256/320/384; maximum bits per request 2^19 (CTR_DRBG with AES: min((2^ctr_len - 4) * blocklen, 2^19)); reseed interval 2^48 (3-key TDEA: 2^13 and 2^32). Check against the PDF before writing a constant.
- DRBG vectors: the `cavp` collection holds only ECDSA and RSA sets. The ACVP-Server `hashDRBG-1.0`, `hmacDRBG-1.0` and `ctrDRBG-1.0` JSON sets would serve; they are not imported, and importing them is a change to `primarysource`.

### Corrections from a second fact check, 2026-12-25 (subagent; only the `Random` contract re-read here)

- Tables 2 and 3 of SP 800-90A were viewed as page images (PDF pages 47 and 58) and every value above matches.
- The CPU instructions are no longer absent: the earlier "ABSENT" and "absent from every collection" notes for Intel SDM RDRAND/RDSEED are superseded.
- 90B 4.3 item 6: health tests apply to noise-source samples before conditioning.
- The 256-byte and short-read rule is `getrandom` only; the `BCryptGenRandom` page states no such rule.
- Prediction resistance is declared at instantiate (9.1) and requested per generate call (9.3.3); it works by reseeding (8.8).
- Nonce (8.6.7): at least strength/2 bits of entropy, or expected to repeat no more often than a strength/2-bit random string, and unique in the module.
- RFC 4086 5 says mixing "may be advisable" even with a good hardware source; it is not a firm recommendation.
- 10.2.1.5.2: non-null additional input goes through the derivation function and `CTR_DRBG_Update` before output is generated, then the final update.
