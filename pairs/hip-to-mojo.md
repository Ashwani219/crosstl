# CrossTL translation matrix: HIP to Mojo

Measured on commit [`c17ea43`](https://github.com/CrossGL/crosstl/commit/c17ea436a9e9c1f29f7f9c37a09b1db8dc59460d) at 2026-12-24T16:53:19Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native HIP probe whose feature Mojo has too straight to Mojo, and mojo checked the result. It is compile-only. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 90.9 %: 260 supported, 24 refused, 2 wrong, 0 untested.

## Gaps

<details>
<summary>26 gaps: 24 refused, 2 wrong</summary>

Wrong, by cause:

- `cannot implicitly convert 'Int32' value to 'UInt32'`: `__popc`
- `no matching function in call to 'power'`: `pow`

Refused, by diagnostic:

- `project.translate.mojo-lowering-unsupported: MojoLoweringRefused: Mojo cannot lower N construct: function: call to '<feature>', a built-in function of another shading language that Mojo does not define and the program does not declare (target mojo) [project.translate.mojo-lowering-unsupported]` (16): `cbrtf`, `erfcf`, `erff`, `expm1f`, `hypotf`, `j0f`, `j1f`, `lgammaf`, `log1pf`, `logbf`, `nan`, `nanf`, `remainderf`, `tgammaf`, `y0f`, `y1f`
- `project.translate.mojo-refused: MojoRefusal: Mojo workgroup-shared scalar 'cell': only shared arrays have a Mojo spelling, a stack_allocation in AddressSpace.SHARED` (3): `atomic-add`, `atomic-compare-exchange`, `atomic-min-max`
- `project.translate.mojo-lowering-unsupported: MojoLoweringRefused: Mojo cannot lower N construct: function: call to 'sign', a built-in function of another shading language that Mojo does not define and the program does not declare (target mojo) [project.translate.mojo-lowering-unsupported]`: `roundf`
- `project.translate.mojo-refused: MojoRefusal: Mojo has no global variables, so a variable declared outside a function (tile: f32[N]) has no Mojo spelling; only uniform values, storage buffers of a runtime-sized array and HLSL structured and byte-address buffers, which become kernel arguments, private variables, which become kernel locals, and c`: `shared-memory-in-helper`
- `project.translate.rule-inexpressible: RuleInexpressibleError: __cgl_libm_cos on a N-bit floating-point operand has no helper for mojo: the helper takes binary32 values only (target mojo) [project.translate.rule-inexpressible]`: `cos`
- `project.translate.rule-inexpressible: RuleInexpressibleError: __cgl_libm_sin on a N-bit floating-point operand has no helper for mojo: the helper takes binary32 values only (target mojo) [project.translate.rule-inexpressible]`: `sin`
- `project.translate.rule-inexpressible: RuleInexpressibleError: __cgl_round_away on a N-bit floating-point operand has no helper for mojo: the helper takes binary32 values only (target mojo) [project.translate.rule-inexpressible]`: `round`

</details>
