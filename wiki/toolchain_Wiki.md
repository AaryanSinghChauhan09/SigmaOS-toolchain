# SigmaOS-toolchain Component Wiki

Defines the build targets SigmaOS produces and the flags/linker settings each requires: - `x86_64-unknown-none` — bare-metal kernel (no libc, no OS) - `x86_64-unknown-linux-gnu` — hosted userland tools - `aarch64-unknown-none` — ARM64 bare-metal kernel

## Component contract

- **Provides:** `target-spec-generator`, `linker-script-library`, `cross-compiler-config`
- **Maturity:** Implemented
- **Language:** rust

## Engineering principles

SigmaOS components follow fleet-wide rules: single responsibility,
fail-fast errors, secure defaults, SOLID/GRASP, DRY/KISS/YAGNI,
AAA + FIRST testing, SigmaOS identity only, GPL-3.0-or-later, and
`#![forbid(unsafe_code)]` outside kernel/driver modules.

## Development & verification

- Run the build/test/lint gates documented in `AGENTS.md` and `README.md`
  before committing (e.g. `cargo build`, `cargo test`,
  `cargo clippy -- -D warnings`, `cargo fmt --check` for Rust crates).
- Agents must read `.agents/skills/sigmaos-toolchain-maintenance/SKILL.md` before changing code, tests, manifests, or docs.

## See Also

- [Home](Home.md)
- [SigmaOS connector](https://github.com/AaryanSinghChauhan09/SigmaOS) — fleet registry and hub

---

*This page summarizes registry metadata; implementation status is established from the component repository's source, CI, and release evidence.*
