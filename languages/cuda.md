<!-- Written from coverage.json by tools/coverage/docs.py when the Coverage workflow publishes. Do not edit. -->

# CUDA

Measured on commit [`ef70c9a`](https://github.com/CrossGL/crosstl/commit/ef70c9a18b9d07c9f93da7b0ec049e981b93b354) at 2026-12-24T18:44:01Z (CrossTL 3.9.1) by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). The Coverage workflow writes this page from `coverage.json` each time it publishes; [COVERAGE.md](../COVERAGE.md) defines each outcome. Score = supported / (supported + refused + wrong).

The [backend guide](https://github.com/CrossGL/crosstl/blob/main/docs/source/backends/cuda.rst) describes how CrossTL translates CUDA.

| Direction | Score | Supported | Refused | Wrong | Untested | Executed | Reference tool |
|---|---:|---:|---:|---:|---:|---|---|
| output | 100.0 % | 733 | 0 | 0 | 0 | compile-only | nvcc: NVIDIA (R) Cuda compiler driver |
| input | 100.0 % | 733 | 0 | 0 | 0 | compile-only | nvcc: NVIDIA (R) Cuda compiler driver |

## Feature lists

- [LLVM 23.1.3 device-side CUDA Math API wrappers](https://github.com/llvm/llvm-project/blob/0d261d1ca552c95a8f007e061c787ac7132fbcbc/clang/lib/Headers/__clang_cuda_math.h), pinned at `0d261d1ca552`
- [LLVM 23.1.3 CUDA intrinsic and atomic wrappers](https://github.com/llvm/llvm-project/blob/0d261d1ca552c95a8f007e061c787ac7132fbcbc/clang/lib/Headers/__clang_cuda_device_functions.h), pinned at `0d261d1ca552`
- [LLVM 23.1.3 CUDA warp, cache-hinted load and store, and funnel shift intrinsics](https://github.com/llvm/llvm-project/blob/0d261d1ca552c95a8f007e061c787ac7132fbcbc/clang/lib/Headers/__clang_cuda_intrinsics.h), pinned at `0d261d1ca552`

## By category

Each cell counts the supported features of a category over its supported, refused and wrong ones.

| Category | output | input |
|---|---:|---:|
| compute | 31/31 | 31/31 |
| control-flow | 60/60 | 60/60 |
| function | 512/512 | 512/512 |
| operator | 34/34 | 34/34 |
| resource | 47/47 | 47/47 |
| stage | 1/1 | 1/1 |
| type | 48/48 | 48/48 |

## Translation pairs

The cells of the translation matrix that translate CUDA straight to another language or another language straight to it, measured on commit [`c17ea43`](https://github.com/CrossGL/crosstl/commit/c17ea436a9e9c1f29f7f9c37a09b1db8dc59460d) at 2026-12-24T16:53:19Z. Each cell measures the features of the source's input row that the target has too, and its page lists the gaps.

| Source | Target | Score | Supported | Refused | Wrong | Untested | Executed |
|---|---|---:|---:|---:|---:|---:|---|
| CUDA | GLSL ES | [100.0 %](../pairs/cuda-to-gles.md) | 255 | 0 | 0 | 2 | compile-only |
| CUDA | GLSL | [100.0 %](../pairs/cuda-to-glsl.md) | 291 | 0 | 0 | 0 | yes |
| CUDA | HIP | [100.0 %](../pairs/cuda-to-hip.md) | 547 | 0 | 0 | 0 | compile-only |
| CUDA | HLSL | [100.0 %](../pairs/cuda-to-hlsl.md) | 276 | 0 | 0 | 0 | yes |
| CUDA | Metal | [100.0 %](../pairs/cuda-to-metal.md) | 274 | 0 | 0 | 0 | compile-only |
| CUDA | Mojo | [91.9 %](../pairs/cuda-to-mojo.md) | 260 | 22 | 1 | 0 | compile-only |
| CUDA | Rust | [96.7 %](../pairs/cuda-to-rust.md) | 264 | 7 | 2 | 2 | yes |
| CUDA | Slang | [100.0 %](../pairs/cuda-to-slang.md) | 299 | 0 | 0 | 0 | yes |
| CUDA | SPIR-V | [98.0 %](../pairs/cuda-to-spirv.md) | 297 | 6 | 0 | 0 | yes |
| CUDA | WGSL | [100.0 %](../pairs/cuda-to-wgsl.md) | 234 | 0 | 0 | 0 | yes |
| GLSL ES | CUDA | [100.0 %](../pairs/gles-to-cuda.md) | 253 | 0 | 0 | 2 | compile-only |
| GLSL | CUDA | [100.0 %](../pairs/glsl-to-cuda.md) | 259 | 0 | 0 | 0 | compile-only |
| HIP | CUDA | [100.0 %](../pairs/hip-to-cuda.md) | 547 | 0 | 0 | 0 | compile-only |
| HLSL | CUDA | [100.0 %](../pairs/hlsl-to-cuda.md) | 251 | 0 | 0 | 0 | compile-only |
| Metal | CUDA | [100.0 %](../pairs/metal-to-cuda.md) | 291 | 0 | 0 | 0 | compile-only |
| Mojo | CUDA | [87.3 %](../pairs/mojo-to-cuda.md) | 206 | 29 | 1 | 0 | compile-only |
| OpenCL C | CUDA | [95.7 %](../pairs/opencl-to-cuda.md) | 245 | 9 | 2 | 0 | compile-only |
| Rust | CUDA | [92.1 %](../pairs/rust-to-cuda.md) | 245 | 15 | 6 | 1 | compile-only |
| Slang | CUDA | [98.9 %](../pairs/slang-to-cuda.md) | 265 | 3 | 0 | 0 | compile-only |
| SPIR-V | CUDA | [100.0 %](../pairs/spirv-to-cuda.md) | 264 | 0 | 0 | 2 | compile-only |
| WebGL | CUDA | [0.0 %](../pairs/webgl-to-cuda.md) | 0 | 178 | 0 | 0 | compile-only |
| WGSL | CUDA | [97.4 %](../pairs/wgsl-to-cuda.md) | 223 | 6 | 0 | 0 | compile-only |
