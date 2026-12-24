# CrossTL translation matrix: Metal to WGSL

Measured on commit [`c17ea43`](https://github.com/CrossGL/crosstl/commit/c17ea436a9e9c1f29f7f9c37a09b1db8dc59460d) at 2026-12-24T16:53:19Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Metal probe whose feature WGSL has too straight to WGSL, and naga checked the result. The compute probes of its language constructs also ran on a runtime, compared with WGSL's own. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 95.7 %: 352 supported, 14 refused, 2 wrong, 1 untested.

## Gaps

<details>
<summary>16 gaps: 14 refused, 2 wrong</summary>

Wrong, by cause:

- `on vulkan-lavapipe as SPIR-V from naga, the translation computes different results from the native probe` (2): `uniform-cbuffer-vector`, `uniform-metal-vector`

Refused, by diagnostic:

- `project.translate.wgsl-foreign-builtin-call: WGSLForeignBuiltinCallError: WGSL target cannot lower the call to atomicThreadFence(): atomicThreadFence is a built-in function of another language, and WGSL declares no built-in function of that name (target wgsl) [project.translate.wgsl-foreign-builtin-call]` (7): `atomic_exchange`, `atomic_fetch_add`, `atomic_fetch_and`, `atomic_fetch_or`, `atomic_fetch_xor`, `atomic_load`, `atomic_store`
- `project.translate.wgsl-refused: WGSLRefusal: WGSL target only supports pointer types for buffer/storage resources and helper parameters` (4): `buffer-row-major-array`, `buffer-row-major-matrix`, `buffer-row-major-non-square`, `matrix-buffer`
- `project.translate.wgsl-refused: WGSLRefusal: WGSL target splits the layer out of the textureLod() coordinate of an array texture, which reads the coordinate twice; assign the coordinate to a local variable first` (2): `texture-2d-array`, `texture-cube-array`
- `project.translate.wgsl-foreign-builtin-call: WGSLForeignBuiltinCallError: WGSL target cannot lower the call to fabs(): fabs is a built-in function of another language, and WGSL declares no built-in function of that name (target wgsl) [project.translate.wgsl-foreign-builtin-call]`: `fabs`

</details>

<details>
<summary>1 untested: function 1</summary>

- `the target's own probe is rejected: error: no definition in scope for identifier: 'subgroupElect'`: `simd_is_first`

</details>
