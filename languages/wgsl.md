<!-- Written from coverage.json by tools/coverage/docs.py when the Coverage workflow publishes. Do not edit. -->

# WGSL

Measured on commit [`ef70c9a`](https://github.com/CrossGL/crosstl/commit/ef70c9a18b9d07c9f93da7b0ec049e981b93b354) at 2026-12-24T18:44:01Z (CrossTL 3.9.1) by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). The Coverage workflow writes this page from `coverage.json` each time it publishes; [COVERAGE.md](../COVERAGE.md) defines each outcome. Score = supported / (supported + refused + wrong).

The [backend guide](https://github.com/CrossGL/crosstl/blob/main/docs/source/backends/wgsl.rst) describes how CrossTL translates WGSL.

| Direction | Score | Supported | Refused | Wrong | Untested | Executed | Reference tool |
|---|---:|---:|---:|---:|---:|---|---|
| output | 100.0 % | 417 | 0 | 0 | 1 | 372 on vulkan-lavapipe | naga (30.0.1) |
| input | 99.8 % | 416 | 0 | 1 | 1 | 375 on vulkan-lavapipe | naga (30.0.1) |

## Feature lists

- [Tint's WGSL built-in function definitions](https://github.com/google/dawn/blob/ff7c6960f62d4249f967a78448918eec21705a86/src/tint/lang/wgsl/wgsl.def), pinned at `ff7c6960f62d`

## By category

Each cell counts the supported features of a category over its supported, refused and wrong ones.

| Category | output | input |
|---|---:|---:|
| compute | 34/34 | 34/34 |
| control-flow | 56/56 | 56/56 |
| function | 145/145 | 144/145 |
| graphics | 16/16 | 16/16 |
| operator | 48/48 | 48/48 |
| resource | 59/59 | 59/59 |
| stage | 3/3 | 3/3 |
| type | 56/56 | 56/56 |

## Translation pairs

The cells of the translation matrix that translate WGSL straight to another language or another language straight to it, measured on commit [`c17ea43`](https://github.com/CrossGL/crosstl/commit/c17ea436a9e9c1f29f7f9c37a09b1db8dc59460d) at 2026-12-24T16:53:19Z. Each cell measures the features of the source's input row that the target has too, and its page lists the gaps.

| Source | Target | Score | Supported | Refused | Wrong | Untested | Executed |
|---|---|---:|---:|---:|---:|---:|---|
| WGSL | CUDA | [97.4 %](../pairs/wgsl-to-cuda.md) | 223 | 6 | 0 | 0 | compile-only |
| WGSL | GLSL ES | [98.4 %](../pairs/wgsl-to-gles.md) | 361 | 6 | 0 | 2 | compile-only |
| WGSL | GLSL | [98.4 %](../pairs/wgsl-to-glsl.md) | 371 | 6 | 0 | 1 | yes |
| WGSL | HIP | [97.4 %](../pairs/wgsl-to-hip.md) | 226 | 6 | 0 | 0 | compile-only |
| WGSL | HLSL | [100.0 %](../pairs/wgsl-to-hlsl.md) | 360 | 0 | 0 | 1 | yes |
| WGSL | Metal | [100.0 %](../pairs/wgsl-to-metal.md) | 359 | 0 | 0 | 1 | compile-only |
| WGSL | Mojo | [88.3 %](../pairs/wgsl-to-mojo.md) | 204 | 22 | 5 | 0 | compile-only |
| WGSL | Rust | [95.0 %](../pairs/wgsl-to-rust.md) | 340 | 7 | 11 | 1 | yes |
| WGSL | Slang | [99.7 %](../pairs/wgsl-to-slang.md) | 372 | 1 | 0 | 1 | yes |
| WGSL | SPIR-V | [99.2 %](../pairs/wgsl-to-spirv.md) | 375 | 3 | 0 | 1 | yes |
| WGSL | WebGL | [100.0 %](../pairs/wgsl-to-webgl.md) | 15 | 0 | 0 | 0 | compile-only |
| CUDA | WGSL | [100.0 %](../pairs/cuda-to-wgsl.md) | 234 | 0 | 0 | 0 | yes |
| GLSL ES | WGSL | [100.0 %](../pairs/gles-to-wgsl.md) | 367 | 0 | 0 | 2 | compile-only |
| GLSL | WGSL | [99.7 %](../pairs/glsl-to-wgsl.md) | 378 | 1 | 0 | 1 | yes |
| HIP | WGSL | [100.0 %](../pairs/hip-to-wgsl.md) | 236 | 0 | 0 | 0 | yes |
| HLSL | WGSL | [89.8 %](../pairs/hlsl-to-wgsl.md) | 413 | 47 | 0 | 1 | yes |
| Metal | WGSL | [95.7 %](../pairs/metal-to-wgsl.md) | 352 | 14 | 2 | 1 | yes |
| Mojo | WGSL | [76.3 %](../pairs/mojo-to-wgsl.md) | 177 | 44 | 11 | 0 | yes |
| OpenCL C | WGSL | [95.9 %](../pairs/opencl-to-wgsl.md) | 231 | 9 | 1 | 0 | yes |
| Rust | WGSL | [87.0 %](../pairs/rust-to-wgsl.md) | 336 | 29 | 21 | 1 | yes |
| Slang | WGSL | [97.2 %](../pairs/slang-to-wgsl.md) | 377 | 5 | 6 | 1 | yes |
| SPIR-V | WGSL | [99.5 %](../pairs/spirv-to-wgsl.md) | 375 | 2 | 0 | 1 | yes |
| WebGL | WGSL | [100.0 %](../pairs/webgl-to-wgsl.md) | 257 | 0 | 0 | 0 | compile-only |

## Gaps

A diagnostic drops its line numbers and writes the probe's own variables as `<probe>`, and one that several features share writes each feature's name as `<feature>`.

### Output

Untested, by reason:

- `the probe itself is rejected: error: no definition in scope for identifier: 'subgroupElect'`: `subgroupElect`

### Input

Wrong, by cause ([open bug issues](https://github.com/CrossGL/crosstl/issues?q=is:issue%20is:open%20label:coverage%20label:bug%20label:backend:wgsl%20label:direction:input)):

- `on vulkan-lavapipe as SPIR-V from naga, the translation computes different results from the native probe`: `quantizeToF16`

Untested, by reason:

- `the probe itself is rejected: error: no definition in scope for identifier: 'subgroupElect'`: `subgroupElect`
