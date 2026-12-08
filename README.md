# llm-runtime

One pinned llama.cpp for all local Rust projects (Steve, Dossier, later ones), so CUDA builds
compile llama.cpp once and every project links the same build.

- `llm-runtime` re-exports `llama-cpp-2 =0.1.161` with `mtmd`; features `cuda`, `vulkan`, `metal`.
- `llama-cpp-sys-2/` is a copy of crates.io `llama-cpp-sys-2` 0.1.161 with two patches:
  Steve's Qwen3-TTS changes in `llama.cpp/tools/mtmd` (STEVE_PATCH.md) and a prebuilt cache in
  `build.rs` (PREBUILT.md). Steve's `vendor/llama-cpp-sys-2` must stay byte-identical (line
  endings aside) to share the cache.

## Use it

```toml
# Cargo.toml of the consumer (code keeps using `llama_cpp_2::...`)
[dependencies]
llama-cpp-2 = { package = "llm-runtime", path = "../llm-runtime", features = ["cuda"] }

# in the workspace root
[patch.crates-io]
llama-cpp-sys-2 = { path = "../llm-runtime/llama-cpp-sys-2" }
```

```toml
# ~/.cargo/config.toml
[env]
CMAKE_GENERATOR = "Ninja"
LLAMA_PREBUILT_DIR = 'E:\CODE\.llama-cpp'
CMAKE_CUDA_ARCHITECTURES = "86"
```

Seed the cache once: `cargo build --release --features cuda` here (about 80 s on a 24-thread CPU
with one CUDA arch). It prints `llama.cpp: stored prebuilt ...`; later builds print `linking prebuilt`.

## Measured (2026-12-07, RTX 3060, CUDA 13.1, release, fresh target dir)

| Build | Seconds |
|---|---|
| llm-runtime, no cache | 83 |
| llm-runtime, sccache empty / full | 358 / 162 |
| llm-runtime, prebuilt link | 22 |
| Dossier `dossier-ai`, no cache / prebuilt | 107 / 71 |
| No-op rebuild | 1 |

## Limits

- Windows/MSVC tested only. The cache code is cross-platform but untested on Linux and macOS.
- A path dependency outside each repo: fresh clones of Steve or Dossier need this folder next to them.

License: MIT (llama.cpp and llama-cpp-rs are MIT).
