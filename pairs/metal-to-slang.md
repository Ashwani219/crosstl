# CrossTL translation matrix: Metal to Slang

Measured on commit [`c17ea43`](https://github.com/CrossGL/crosstl/commit/c17ea436a9e9c1f29f7f9c37a09b1db8dc59460d) at 2026-12-24T16:53:19Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Metal probe whose feature Slang has too straight to Slang, and slangc checked the result. The compute probes of its language constructs also ran on a runtime, compared with Slang's own. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 97.5 %: 430 supported, 8 refused, 3 wrong, 0 untested.

## Gaps

<details>
<summary>11 gaps: 8 refused, 3 wrong</summary>

Wrong, by cause:

- `on vulkan-lavapipe as SPIR-V from slangc, the translation computes different results from the native probe` (2): `uniform-cbuffer-vector`, `uniform-metal-vector`
- `the translation loses Decoration.Patch`: `tessellation-patch-input`

Refused, by diagnostic:

- `project.translate.slang-lowering-unsupported: SlangLoweringRefused: Slang cannot lower N construct: call to atomicCompareExchangeWeak: atomicCompareExchangeWeak is a built-in function of another language, and Slang declares no function of that name (target slang) [project.translate.slang-lowering-unsupported]` (3): `atomic-compare-exchange`, `atomic_compare_exchange_weak`, `atomic_compare_exchange_weak_explicit`
- `project.translate.slang-lowering-unsupported: SlangLoweringRefused: Slang cannot lower N constructs: pointer declaration: 'CrossGLMetalVectorIndex_vec2_add_assign_resource_r_index.data' points into device memory, and a bound Slang buffer has no device address (Slang User's Guide, "Pointers (limited)"); Slang structured buffer: buffer_load requires StructuredBuffer o` (2): `buffer-row-major-matrix`, `buffer-row-major-non-square`
- `project.translate.slang-lowering-unsupported: SlangLoweringRefused: Slang cannot lower N construct: resource parameter '<probe>' is coherent: slangc allows no coherent or volatile parameter (E31201), so its accesses would lose that behaviour (target slang) [project.translate.slang-lowering-unsupported]`: `coherent-buffer`
- `project.translate.slang-lowering-unsupported: SlangLoweringRefused: Slang cannot lower N constructs: pointer declaration: 'CrossGLMetalVectorIndex_vec2_add_assign_resource_index.data' points into device memory, and a bound Slang buffer has no device address (Slang User's Guide, "Pointers (limited)"); Slang structured buffer: buffer_load requires StructuredBuffer or`: `matrix-buffer`
- `project.translate.slang-lowering-unsupported: SlangLoweringRefused: Slang cannot lower N constructs: pointer declaration: 'CrossGLMetalVectorIndex_vec2_add_assign_resource_r_index_index.data' points into device memory, and a bound Slang buffer has no device address (Slang User's Guide, "Pointers (limited)"); Slang structured buffer: buffer_load requires StructuredBu`: `buffer-row-major-array`

</details>
