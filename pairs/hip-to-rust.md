# CrossTL translation matrix: HIP to Rust

Measured on commit [`c17ea43`](https://github.com/CrossGL/crosstl/commit/c17ea436a9e9c1f29f7f9c37a09b1db8dc59460d) at 2026-12-24T16:53:19Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native HIP probe whose feature Rust has too straight to Rust, and rust-gpu checked the result. The compute probes of its language constructs also ran on a runtime, compared with Rust's own. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 95.7 %: 265 supported, 10 refused, 2 wrong, 2 untested.

## Gaps

<details>
<summary>12 gaps: 10 refused, 2 wrong</summary>

Wrong, by cause:

- `GLSL.std.N Exp: expected Result Type to be a N or N-bit scalar or vector float type`: `expm1`
- `GLSL.std.N Log: expected Result Type to be a N or N-bit scalar or vector float type`: `log1p`

Refused, by diagnostic:

- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: '<feature>' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]` (5): `atomicSub`, `expm1f`, `log1pf`, `nan`, `nanf`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: atomic: atomicAdd's location is not in a storage buffer or workgroup memory, so no other invocation shares it (target rust) [project.translate.rust-lowering-unsupported]`: `atomic-add`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: atomic: atomicCompSwap's location is not in a storage buffer or workgroup memory, so no other invocation shares it (target rust) [project.translate.rust-lowering-unsupported]`: `atomic-compare-exchange`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: atomic: atomicExchange's location is not in a storage buffer or workgroup memory, so no other invocation shares it (target rust) [project.translate.rust-lowering-unsupported]`: `atomic-exchange`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: atomic: atomicMax's location is not in a storage buffer or workgroup memory, so no other invocation shares it; atomic: atomicMin's location is not in a storage buffer or workgroup memory, so no other invocation shares it (target rust) [project.translate.rust-lowering-`: `atomic-min-max`
- `project.translate.rust-refused: RustRefusal: type: spirv-std's glam has no vector of u8 (Vec4<u8>); rust-gpu shaders have f32, f64, i32, u32 and bool vectors`: `unorm-storage-image`

</details>

<details>
<summary>2 untested: function 2</summary>

- `the target's own probe is rejected: error: Hypot not supported yet` (2): `hypot`, `hypotf`

</details>
