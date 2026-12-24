# CrossTL translation matrix: Mojo to Rust

Measured on commit [`c17ea43`](https://github.com/CrossGL/crosstl/commit/c17ea436a9e9c1f29f7f9c37a09b1db8dc59460d) at 2026-12-24T16:53:19Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Mojo probe whose feature Rust has too straight to Rust, and rust-gpu checked the result. The compute probes of its language constructs also ran on a runtime, compared with Rust's own. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 79.2 %: 194 supported, 35 refused, 16 wrong, 1 untested.

## Gaps

<details>
<summary>51 gaps: 35 refused, 16 wrong</summary>

Wrong, by cause:

- `on vulkan-lavapipe as SPIR-V from rust-gpu, the translation computes different results from the native probe` (7): `conditional-side-effect`, `inout-parameter`, `int8`, `out-parameter-forwarding`, `signed-division`, `unsigned-comparison`, `void-return`
- `error[E0308]: mismatched types` (4): `integer-literal-limits`, `unsigned-vector-arithmetic`, `unsigned-wraparound`, `vector-shift`
- `the translation loses BuiltIn.LocalInvocationIndex` (2): `local-invocation-index`, `local-invocation-index-in-helper`
- `the translation loses BuiltIn.NumSubgroups` (2): `num-subgroups`, `num-subgroups-in-helper`
- `error[E0425]: cannot find type 'T' in this scope`: `generic-function`

Refused, by diagnostic:

- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo construct: the parameterized Mojo call 'float[N](...)' has no CrossGL form in the importer (target cgl) [project.translate.mojo-import-unsupported]` (9): `aggregate-equality`, `aggregate-inout-parameter`, `array`, `array-copy`, `array-parameter`, `indexed-compound-assignment`, `inout-argument-lvalues`, `struct-array-member`, `zero-initializer`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo construct: the parameterized Mojo call 'Pair[N](...)' has no CrossGL form in the importer (target cgl) [project.translate.mojo-import-unsupported]` (3): `array-of-structs`, `struct-array-copy`, `struct-array-parameter`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo construct: the Mojo method call 'h.join(...)' has no CrossGL form in the importer (target cgl) [project.translate.mojo-import-unsupported]`: `vector-constructor`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo construct: the empty subscript 'p[]' has no CrossGL form: the importer cannot tell a pointer dereference from another type's __getitem__() (target cgl) [project.translate.mojo-import-unsupported]`: `pointer-local`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo construct: the parameterized Mojo call 'bool[N](...)' has no CrossGL form in the importer (target cgl) [project.translate.mojo-import-unsupported]`: `bool-array`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo construct: the parameterized Mojo call 'materialize[ORIGIN](...)' has no CrossGL form in the importer (target cgl) [project.translate.mojo-import-unsupported]`: `constant-struct`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo construct: the parameterized Mojo call 'materialize[WEIGHTS](...)' has no CrossGL form in the importer (target cgl) [project.translate.mojo-import-unsupported]`: `constant-array`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo construct: the parameterized Mojo call 'vec2[N](...)' has no CrossGL form in the importer (target cgl) [project.translate.mojo-import-unsupported]`: `vector-array`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo constructs: the Mojo method call 'Layout.row_major(...)' has no CrossGL form in the importer; the Mojo method call 'LayoutTensor[DType.float32, N, MutAnyOrigin, address_space = AddressSpace.SHARED].stack_allocation(...)' has no CrossGL form in the importer (target cgl`: `shared-2d-array`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo constructs: the Mojo method call 's.width(...)' has no CrossGL form in the importer; the Mojo method call 's.widen(...)' has no CrossGL form in the importer; the Mojo method call 's.at(...)' has no CrossGL form in the importer (target cgl) [project.translate.mojo-impo`: `struct-method`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo constructs: the parameterized Mojo call '(v * N.N).shuffle[N, N](...)' has no CrossGL form in the importer; the parameterized Mojo call 'v.shuffle[N, N, N, N](...)' has no CrossGL form in the importer; the parameterized Mojo call '(v + N).shuffle[N, N](...)' has no Cr`: `expression-swizzle`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo constructs: the parameterized Mojo call 'Array[Float32, N](...)' has no CrossGL form in the importer; the parameterized Mojo call 'Array[Float32, N*N](...)' has no CrossGL form in the importer (target cgl) [project.translate.mojo-import-unsupported]`: `constant-array-size`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo constructs: the parameterized Mojo call 'float[N](...)' has no CrossGL form in the importer; the parameterized Mojo call 'Item[N](...)' has no CrossGL form in the importer (target cgl) [project.translate.mojo-import-unsupported]`: `nested-member-assignment`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo constructs: the parameterized Mojo call 'float[N](...)' has no CrossGL form in the importer; the parameterized Mojo call 'float[N][N](...)' has no CrossGL form in the importer (target cgl) [project.translate.mojo-import-unsupported]`: `array-of-arrays`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo constructs: the parameterized Mojo call 'float[N](...)' has no CrossGL form in the importer; the parameterized Mojo call 'spread4(x).shuffle[N, N](...)' has no CrossGL form in the importer (target cgl) [project.translate.mojo-import-unsupported]`: `call-result-access`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo constructs: the parameterized Mojo call 'int[N](...)' has no CrossGL form in the importer; the parameterized Mojo call 'float[N](...)' has no CrossGL form in the importer (target cgl) [project.translate.mojo-import-unsupported]`: `lvalue-increment`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo constructs: the parameterized Mojo call 'materialize[OFFSETS](...)' has no CrossGL form in the importer; the parameterized Mojo call 'table[(N - k)].shuffle[N, N](...)' has no CrossGL form in the importer (target cgl) [project.translate.mojo-import-unsupported]`: `constant-vector-array`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo constructs: the parameterized Mojo call 'v.shuffle[N, N, N, N](...)' has no CrossGL form in the importer; the parameterized Mojo call 'v.slice[N](...)' has no CrossGL form in the importer (target cgl) [project.translate.mojo-import-unsupported]`: `swizzle`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: atomic: atomicAdd's location is not in a storage buffer or workgroup memory, so no other invocation shares it; atomic: atomicLoad's location is not in a storage buffer or workgroup memory, so no other invocation shares it (target rust) [project.translate.rust-lowering`: `atomic-add`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: atomic: atomicCompSwap's location is not in a storage buffer or workgroup memory, so no other invocation shares it; atomic: atomicLoad's location is not in a storage buffer or workgroup memory, so no other invocation shares it (target rust) [project.translate.rust-low`: `atomic-compare-exchange`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: atomic: atomicLoad's location is not in a storage buffer or workgroup memory, so no other invocation shares it; atomic: atomicMax's location is not in a storage buffer or workgroup memory, so no other invocation shares it; atomic: atomicMin's location is not in a stor`: `atomic-min-max`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: function: 'equal' has no rust-gpu lowering for these operands; function: 'notEqual' has no rust-gpu lowering for these operands; function: 'any' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `bool-vector-logic`
- `project.translate.undeclared-function: UndeclaredFunctionError: function 'var' is not declared: it is neither a CrossGL built-in function nor a function, structure method, type or callable value of the program (target rust) [project.translate.undeclared-function]`: `multiple-declarators`
- `project.translate.undeclared-identifier: UndeclaredIdentifierError: identifier 'V' in function '<probe>' is not declared: it is neither a local, parameter, stage or module variable, constant, constant-buffer member, enumerator, function or generic parameter of the program nor a CrossGL built-in value (target rust) [project.translate.undeclared-identifier]`: `constant-expression`
- `project.translate.undeclared-type: UndeclaredTypeError: type 'Real' is not declared: it is neither a CrossGL built-in type nor a structure, enumeration, type alias or generic parameter of the program (target rust) [project.translate.undeclared-type]`: `type-alias`

</details>

<details>
<summary>1 untested: function 1</summary>

- `the target's own probe is rejected: error: Hypot not supported yet`: `hypot`

</details>
