# CrossTL translation matrix: OpenCL C to Metal

Measured on commit [`c17ea43`](https://github.com/CrossGL/crosstl/commit/c17ea436a9e9c1f29f7f9c37a09b1db8dc59460d) at 2026-12-24T16:53:19Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native OpenCL C probe whose feature Metal has too straight to Metal, and metal checked the result. It is compile-only. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 98.6 %: 279 supported, 2 refused, 2 wrong, 0 untested.

## Gaps

<details>
<summary>4 gaps: 2 refused, 2 wrong</summary>

Wrong, by cause:

- `no matching function for call to '<feature>'` (2): `atomic_load`, `atomic_store`

Refused, by diagnostic:

- `project.translate.opencl-image-read-unsupported: OpenCLImageReadUnsupportedError: read_imagef on tex: image1d_buffer_t has no CrossGL read (a depth image read returns one float, and a buffer image is not a texture) [project.translate.opencl-image-read-unsupported]`: `texel-buffer`
- `project.translate.opencl-record-semantics-unsupported: OpenCLRecordSemanticError: OpenCL union overlapping storage access from 'f' to 'u' is unsupported for record 'Bits' in object 'b'`: `union`

</details>
