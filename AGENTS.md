# Instructions for coding agents

`rngkit` is a plan-level project (2026-12-19): `PLAN.md`, `ROADMAP.md` and `docs/sources.md`. There is no `Cargo.toml`, so there is no
build, test or lint command to run yet. Do not scaffold code until the owner confirms the open decisions in `PLAN.md` (R1 name,
R2 trait surface, R4 licence).

- No standard's constant, algorithm step or test vector from memory: use the `primarysource` tools and record what was read in
  `docs/sources.md`. If a document is absent (Intel SDM, the Mersenne Twister paper), say so and stop; do not reconstruct it.
- The secure list is closed. A deterministic generator never implements `cryptokit`'s `Random`, and there is no fallback from a
  failed secure source to anything weaker.
- No credential, key or seed of a real system in the tree or in arguments.
- Never run a formatter or linter from `D:\code`. Stage named paths. Commit with the git-config identity and no AI trailer.
- `D:\code\AGENTS.md` still applies.
