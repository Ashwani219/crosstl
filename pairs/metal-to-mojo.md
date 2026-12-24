# CrossTL translation matrix: Metal to Mojo

Measured on commit [`c17ea43`](https://github.com/CrossGL/crosstl/commit/c17ea436a9e9c1f29f7f9c37a09b1db8dc59460d) at 2026-12-24T16:53:19Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Metal probe whose feature Mojo has too straight to Mojo, and mojo checked the result. It is compile-only. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 85.9 %: 232 supported, 34 refused, 4 wrong, 0 untested.

## Gaps

<details>
<summary>38 gaps: 34 refused, 4 wrong</summary>

Wrong, by cause:

- `'UInt32' does not implement the '__call__' method`: `pow`
- `invalid call to '_crossgl_vec3_splat_i32': value passed to 's' cannot be converted from 'SIMD[.int32, N]' to 'Int32'`: `clz`
- `invalid call to '_crossgl_vec3_splat_u32': value passed to 's' cannot be converted from 'SIMD[.int32, N]' to 'UInt32'`: `ctz`
- `use of unknown declaration 'float16'; did you mean 'Float16'?`: `half`

Refused, by diagnostic:

- `project.translate.mojo-lowering-unsupported: MojoLoweringRefused: Mojo cannot lower N construct: function: call to 'atomicThreadFence', a built-in function of another shading language that Mojo does not define and the program does not declare (target mojo) [project.translate.mojo-lowering-unsupported]` (5): `atomic_fetch_add`, `atomic_fetch_max`, `atomic_fetch_min`, `atomic_load`, `atomic_store`
- `project.translate.mojo-refused: MojoRefusal: Mojo compute entry parameter groups has no GPU index source for semantic <feature>; a Mojo kernel's arguments are the buffers and uniform values the host passes` (4): `num-subgroups`, `num-subgroups-in-helper`, `num-workgroups`, `num-workgroups-in-helper`
- `project.translate.mojo-refused: MojoRefusal: Mojo compute entry parameter group has no GPU index source for semantic <feature>; a Mojo kernel's arguments are the buffers and uniform values the host passes` (2): `subgroup-id`, `subgroup-id-in-helper`
- `project.translate.mojo-refused: MojoRefusal: Mojo compute entry parameter lane has no GPU index source for semantic <feature>; a Mojo kernel's arguments are the buffers and uniform values the host passes` (2): `subgroup-invocation-id`, `subgroup-invocation-id-in-helper`
- `project.translate.mojo-refused: MojoRefusal: Mojo compute entry parameter lidx has no GPU index source for semantic <feature>; a Mojo kernel's arguments are the buffers and uniform values the host passes` (2): `local-invocation-index`, `local-invocation-index-in-helper`
- `project.translate.mojo-refused: MojoRefusal: Mojo compute entry parameter size has no GPU index source for semantic <feature>; a Mojo kernel's arguments are the buffers and uniform values the host passes` (2): `workgroup-size`, `workgroup-size-in-helper`
- `project.translate.mojo-refused: MojoRefusal: Mojo compute entry parameter width has no GPU index source for semantic <feature>; a Mojo kernel's arguments are the buffers and uniform values the host passes` (2): `subgroup-size`, `subgroup-size-in-helper`
- `project.translate.mojo-refused: MojoRefusal: Mojo has no global variables, so a writable initialized variable declared outside a function (N: int) has no Mojo spelling; only uniform values, storage buffers of a runtime-sized array and HLSL structured and byte-address buffers, which become kernel arguments, private variables, which become kerne` (2): `constant-array-size`, `constant-expression`
- `project.translate.mojo-refused: MojoRefusal: Unsupported atomicMax for Mojo codegen; scalar integer target required: uint64` (2): `atomic_max`, `atomic_max_explicit`
- `project.translate.mojo-refused: MojoRefusal: Unsupported atomicMin for Mojo codegen; scalar integer target required: uint64` (2): `atomic_min`, `atomic_min_explicit`
- `project.translate.mojo-lowering-unsupported: MojoLoweringRefused: Mojo cannot lower N construct: function: call to 'fabs', a built-in function of another shading language that Mojo does not define and the program does not declare (target mojo) [project.translate.mojo-lowering-unsupported]`: `fabs`
- `project.translate.mojo-lowering-unsupported: MojoLoweringRefused: Mojo cannot lower N construct: function: call to 'atomicCompareExchangeWeak', a built-in function of another shading language that Mojo does not define and the program does not declare (target mojo) [project.translate.mojo-lowering-unsupported]`: `atomic-compare-exchange`
- `project.translate.mojo-lowering-unsupported: MojoLoweringRefused: Mojo cannot lower N construct: function: call to 'workgroupExecutionBarrier', a built-in function of another shading language that Mojo does not define and the program does not declare (target mojo) [project.translate.mojo-lowering-unsupported]`: `threadgroup_barrier`
- `project.translate.mojo-refused: MojoRefusal: Mojo has no global variables, so a writable initialized variable declared outside a function (OFFSETS: vec2[N]) has no Mojo spelling; only uniform values, storage buffers of a runtime-sized array and HLSL structured and byte-address buffers, which become kernel arguments, private variables, which be`: `constant-vector-array`
- `project.translate.mojo-refused: MojoRefusal: Mojo has no global variables, so a writable initialized variable declared outside a function (ORIGIN: Pair) has no Mojo spelling; only uniform values, storage buffers of a runtime-sized array and HLSL structured and byte-address buffers, which become kernel arguments, private variables, which become`: `constant-struct`
- `project.translate.mojo-refused: MojoRefusal: Mojo has no global variables, so a writable initialized variable declared outside a function (SCALE: float) has no Mojo spelling; only uniform values, storage buffers of a runtime-sized array and HLSL structured and byte-address buffers, which become kernel arguments, private variables, which become`: `global-constant`
- `project.translate.mojo-refused: MojoRefusal: Mojo has no global variables, so a writable initialized variable declared outside a function (WEIGHTS: float[N]) has no Mojo spelling; only uniform values, storage buffers of a runtime-sized array and HLSL structured and byte-address buffers, which become kernel arguments, private variables, which b`: `constant-array`
- `project.translate.mojo-refused: MojoRefusal: Mojo has no global variables, so a writable initialized variable declared outside a function (scale: float) has no Mojo spelling; only uniform values, storage buffers of a runtime-sized array and HLSL structured and byte-address buffers, which become kernel arguments, private variables, which become`: `global-shadowing`
- `project.translate.mojo-refused: MojoRefusal: Mojo has no global variables, so a writable initialized variable declared outside a function (var: float) has no Mojo spelling; only uniform values, storage buffers of a runtime-sized array and HLSL structured and byte-address buffers, which become kernel arguments, private variables, which become k`: `reserved-global-name`

</details>
