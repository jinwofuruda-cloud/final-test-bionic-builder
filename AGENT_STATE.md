# AGENT_STATE: Global Build Acceleration, Stability & Multi-ABI Compatibility

## Target Scope
`workspace/termux-packages/` ONLY.

## Root Causes Identified
1. **Duplicate Full LLVM/MLIR Compilation (~4.5h wasted per arch)**: `stage1-super-full` only downloaded `debs-base-<arch>` and did not depend on/download `debs-shard-<arch>-llvm-native` (nor `wasi-libc`), forcing `rust-toolchain` to recompile `libllvm`, `clang`, `lld`, `cmake`, and `ninja` from scratch before building `rust`.
2. **Missing Persistent Compiler & Toolchain Cache**: No `ccache` (`TERMUX_USE_CCACHE=1`), Cargo/Rustup cache, or Build-Tools cache across GitHub Actions runs.
3. **Hardcoded Host Triple & Suboptimal Bootstrap Tuning in `packages/rust`**:
   - `packages/rust/build.sh` hardcodes `x86_64-unknown-linux-gnu` for `rustup default`, breaking ARM64/multi-host builders.
   - `packages/rust/bootstrap.toml` uses `codegen-units = 0` without explicit `debuginfo-level = 0` / `compiler-docs = false`, increasing memory pressure and compile time on CI runners.
4. **Workflow Concurrency & Artifact Reuse**: Missing `concurrency` guard and `wasi-libc` pre-bundling in `llvm-native` shard.

## Architecture & File Map
- `workspace/termux-packages/AGENT_STATE.md` — Execution blueprint & checklist
- `workspace/termux-packages/.github/workflows/universal-bionic-build.yml` — 3-Stage Parallel Matrix CI with `llvm-native` reuse in `stage1-super-full`, `ccache` + `rustup`/`cargo` caching, and concurrency control
- `workspace/termux-packages/build-universal-bionic.sh` — Docker & native build orchestrator with `TERMUX_USE_CCACHE=1`, persistent cache mounts (`.build-cache/ccache`, `.build-cache/cargo`, `.build-cache/rustup`), and safe `PATH`/permission handling
- `workspace/termux-packages/packages/rust/build.sh` — Dynamic host triple detection (`$(uname -m)-unknown-linux-gnu`), `ccache` integration for Rust LLVM/C++ wrapper if needed, and safe non-x86_64 host compatibility
- `workspace/termux-packages/packages/rust/bootstrap.toml` — Optimized CI & multi-ABI bootstrap settings (`debuginfo-level = 0`, `compiler-docs = false`, `codegen-units = 4`, `thin-lto-import-instr-limit = 10`)

## Execution Checklist
- [x] Phase 0: Create `workspace/termux-packages/AGENT_STATE.md`
- [ ] Phase 2.1: Patch `workspace/termux-packages/.github/workflows/universal-bionic-build.yml`
- [ ] Phase 2.2: Patch `workspace/termux-packages/build-universal-bionic.sh`
- [ ] Phase 2.3: Patch `workspace/termux-packages/packages/rust/build.sh` & `workspace/termux-packages/packages/rust/bootstrap.toml`
- [ ] Phase 3: Validate YAML, Bash syntax (`bash -n`), and TOML syntax via `validate_syntax` / `shell_exec`
- [ ] Phase 4: Final report & verification summary
