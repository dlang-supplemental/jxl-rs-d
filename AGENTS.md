# Agent notes — jxl-rs-d

## Bridge pattern

- Rust→D on dub: `vello-d` style — `cdylib`+`staticlib` bridge crate, `preBuildCommands` cargo release build, D `extern(C)`.
- Browser JXL decode: `jxl-rs` (`jxl` crate on crates.io), not libjxl C++.
- `jxl` crate is decode-only (no encode API).

## Linking

- When Cargo emits both `.a` and `.so`, dub `-lfoo` prefers `.so`; link the `.a` path explicitly or tests need `LD_LIBRARY_PATH`.
- LDC windows-multilib on `windows-11-arm` defaults to x64; force `-mtriple=aarch64-pc-windows-msvc` / `dub --arch=aarch64`.
- iOS/Android need separate Rust triples; macOS desktop artifacts are not reusable on iOS.

## Also from local/remote merge

- Rust→D on dub follows the `vello-d` pattern: bridge crate (`cdylib` + `staticlib`) + `preBuildCommands` cargo release build + D `extern(C)`
- Official browser JXL decode path is `jxl-rs` (`jxl` crate on crates.io), not libjxl C++
- `jxl` crate is decode-only (no encode API)
