# CrossTL translation matrix: Mojo to Metal

Measured on commit [`c17ea43`](https://github.com/CrossGL/crosstl/commit/c17ea436a9e9c1f29f7f9c37a09b1db8dc59460d) at 2026-12-24T16:53:19Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Mojo probe whose feature Metal has too straight to Metal, and metal checked the result. It is compile-only. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 84.7 %: 221 supported, 35 refused, 5 wrong, 0 untested.

## Gaps

<details>
<summary>40 gaps: 35 refused, 5 wrong</summary>

Wrong, by cause:

- `the translation loses BuiltIn.LocalInvocationIndex` (2): `local-invocation-index`, `local-invocation-index-in-helper`
- `the translation loses BuiltIn.NumSubgroups` (2): `num-subgroups`, `num-subgroups-in-helper`
- `array initializer must be an initializer list`: `pointer-arithmetic`

Refused, by diagnostic:

- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo construct: the parameterized Mojo call 'float[N](...)' has no CrossGL form in the importer (target cgl) [project.translate.mojo-import-unsupported]` (9): `aggregate-equality`, `aggregate-inout-parameter`, `array`, `array-copy`, `array-parameter`, `indexed-compound-assignment`, `inout-argument-lvalues`, `struct-array-member`, `zero-initializer`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo construct: the parameterized Mojo call 'Pair[N](...)' has no CrossGL form in the importer (target cgl) [project.translate.mojo-import-unsupported]` (3): `array-of-structs`, `struct-array-copy`, `struct-array-parameter`
- `project.translate.metal-lowering-unsupported: MetalLoweringRefused: Metal cannot lower N construct: <feature>: it takes a value and a second operand (target metal) [project.translate.metal-lowering-unsupported]` (2): `frexp`, `modf`
- `project.translate.metal-lowering-unsupported: MetalLoweringRefused: Metal cannot lower N construct: local declaration: the type of 'a' is not written and cannot be inferred from its initializer (target metal) [project.translate.metal-lowering-unsupported]`: `atomic-add`
- `project.translate.metal-lowering-unsupported: MetalLoweringRefused: Metal cannot lower N constructs: local declaration: the type of 'a' is not written and cannot be inferred from its initializer; local declaration: the type of 'b' is not written and cannot be inferred from its initializer (target metal) [project.translate.metal-lowering-unsupported]`: `atomic-min-max`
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
- `project.translate.undeclared-function: UndeclaredFunctionError: function 'var' is not declared: it is neither a CrossGL built-in function nor a function, structure method, type or callable value of the program (target metal) [project.translate.undeclared-function]`: `multiple-declarators`
- `project.translate.undeclared-identifier: UndeclaredIdentifierError: identifier 'V' in function '<probe>' is not declared: it is neither a local, parameter, stage or module variable, constant, constant-buffer member, enumerator, function or generic parameter of the program nor a CrossGL built-in value (target metal) [project.translate.undeclared-identifier]`: `constant-expression`
- `project.translate.undeclared-type: UndeclaredTypeError: type 'Real' is not declared: it is neither a CrossGL built-in type nor a structure, enumeration, type alias or generic parameter of the program (target metal) [project.translate.undeclared-type]`: `type-alias`

</details>
