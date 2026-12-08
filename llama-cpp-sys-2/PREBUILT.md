# Prebuilt cache ([llm-runtime patch])

`build.rs` normally compiles llama.cpp with CMake into each target dir's `OUT_DIR`.
A new target dir, profile or feature set compiles it again (about 10 minutes with CUDA).

With `LLAMA_PREBUILT_DIR` set (for example `E:\CODE\.llama-cpp`), the first build copies the
CMake output into `<LLAMA_PREBUILT_DIR>/<backend>-<hash>` (for example `cuda86-1f2e...`).
Later builds with the same inputs link that folder and skip CMake. Bindgen still runs (seconds).

The hash covers: every file of this crate (line endings ignored) (llama.cpp sources, patches, `build.rs`), the crate
version, the target triple, the CMake profile, static CRT, shared libs, the enabled Cargo
features, all `CMAKE_*` and `GGML_*` env vars (not compiler launchers or parallelism),
`CARGO_ENCODED_RUSTFLAGS`, `CARGO_CFG_TARGET_FEATURE`, `CUDA_PATH` and `VCToolsVersion`.
So a changed input makes a new folder; it never links a stale build.

Delete a folder to force a rebuild. Unset `LLAMA_PREBUILT_DIR` to build as upstream does.
