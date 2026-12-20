# SigmaOS-toolchain

Defines the build targets SigmaOS produces and the flags/linker settings each requires: - `x86_64-unknown-none` — bare-metal kernel (no libc, no OS) - `x86_64-unknown-linux-gnu` — hosted userland tools - `aarch64-unknown-none` — ARM64 bare-metal kernel.

- **Category:** Compilers
- **Engine:** compiler_toolchain
- **Language:** Rust

## Build & Test

```sh
cargo build
cargo test
```

Part of the SigmaOS multi-repository component ecosystem.
