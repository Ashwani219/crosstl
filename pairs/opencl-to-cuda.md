# CrossTL translation matrix: OpenCL C to CUDA

Measured on commit [`c17ea43`](https://github.com/CrossGL/crosstl/commit/c17ea436a9e9c1f29f7f9c37a09b1db8dc59460d) at 2026-12-24T16:53:19Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native OpenCL C probe whose feature CUDA has too straight to CUDA, and nvcc checked the result. It is compile-only. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 95.7 %: 245 supported, 9 refused, 2 wrong, 0 untested.

## Gaps

<details>
<summary>11 gaps: 9 refused, 2 wrong</summary>

Wrong, by cause:

- `dynamic initialization is not supported for a __constant__ variable` (2): `constant-expression`, `constant-vector-array`

Refused, by diagnostic:

- `project.translate.cuda-fixed-sampler-state-unsupported: FixedSamplerStateUnsupportedError: fixed sampler state sampler(...) cannot be expressed for cuda: cuda has no shader-declared sampler state (target cuda) [project.translate.cuda-fixed-sampler-state-unsupported]` (7): `sampled-texture`, `texture-1d`, `texture-1d-array`, `texture-2d-array`, `texture-3d`, `texture-argument`, `texture-in-helper`
- `project.translate.opencl-image-read-unsupported: OpenCLImageReadUnsupportedError: read_imagef on tex: image1d_buffer_t has no CrossGL read (a depth image read returns one float, and a buffer image is not a texture) [project.translate.opencl-image-read-unsupported]`: `texel-buffer`
- `project.translate.opencl-record-semantics-unsupported: OpenCLRecordSemanticError: OpenCL union overlapping storage access from 'f' to 'u' is unsupported for record 'Bits' in object 'b'`: `union`

</details>
