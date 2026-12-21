# SigmaOS-toolchain

Defines the build targets SigmaOS produces and the flags/linker settings each requires: - `x86_64-unknown-none` — bare-metal kernel (no libc, no OS) - `x86_64-unknown-linux-gnu` — hosted userland tools - `aarch64-unknown-none` — ARM64 bare-metal kernel

## Overview

`SigmaOS-toolchain` — Defines the build targets SigmaOS produces and the flags/linker settings each requires: - `x86_64-unknown-none` — bare-metal kernel (no libc, no OS) - `x86_64-unknown-linux-gnu` — hosted userland tools - `aarch64-unknown-none` — ARM64 bare-metal kernel. It follows the fleet-wide
engineering principles: single responsibility, fail-fast errors, secure
defaults, AAA-tested code, and SigmaOS identity only.

## Component Contract

See `COMPONENT.toml` for the machine-readable contract (`provides`,
`depends_on`, maturity). See `AGENTS.md` for agent/contributor rules.

## See Also

- [SigmaOS](https://github.com/AaryanSinghChauhan09/SigmaOS) — fleet connector and registry
