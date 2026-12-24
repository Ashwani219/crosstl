# CrossTL translation matrix: Metal to SPIR-V

Measured on commit [`c17ea43`](https://github.com/CrossGL/crosstl/commit/c17ea436a9e9c1f29f7f9c37a09b1db8dc59460d) at 2026-12-24T16:53:19Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Metal probe whose feature SPIR-V has too straight to SPIR-V, and spirv-val checked the result. The compute probes of its language constructs also ran on a runtime, compared with SPIR-V's own. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 98.4 %: 444 supported, 4 refused, 3 wrong, 0 untested.

## Gaps

<details>
<summary>7 gaps: 4 refused, 3 wrong</summary>

Wrong, by cause:

- `on vulkan-lavapipe, the translation binds other resources than the native probe`: `unsized-array-of-textures`
- `the translation calls no NMax and tests no operand for NaN`: `max3`
- `the translation calls no NMin and tests no operand for NaN`: `min3`

Refused, by diagnostic:

- `project.translate.vulkan-builtin-unsupported: SPIRVBuiltinLoweringError: Cannot lower call to 'atomicCompareExchangeWeak' to SPIR-V: it is neither a declared function nor a built-in with a SPIR-V lowering` (3): `atomic-compare-exchange`, `atomic_compare_exchange_weak`, `atomic_compare_exchange_weak_explicit`
- `project.translate.unsupported-feature: UnsupportedSPIRVFeatureError: SPIR-V requires a concrete fixed-array extent for local variable s; could not resolve 'N * N'`: `constant-array-size`

</details>
