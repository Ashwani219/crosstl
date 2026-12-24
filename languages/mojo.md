<!-- Written from coverage.json by tools/coverage/docs.py when the Coverage workflow publishes. Do not edit. -->

# Mojo

Measured on commit [`ef70c9a`](https://github.com/CrossGL/crosstl/commit/ef70c9a18b9d07c9f93da7b0ec049e981b93b354) at 2026-12-24T18:44:01Z (CrossTL 3.9.1) by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). The Coverage workflow writes this page from `coverage.json` each time it publishes; [COVERAGE.md](../COVERAGE.md) defines each outcome. Score = supported / (supported + refused + wrong).

The [backend guide](https://github.com/CrossGL/crosstl/blob/main/docs/source/backends/mojo.rst) describes how CrossTL translates Mojo.

| Direction | Score | Supported | Refused | Wrong | Untested | Executed | Reference tool |
|---|---:|---:|---:|---:|---:|---|---|
| output | 93.2 % | 313 | 23 | 0 | 0 | compile-only | Mojo 1.2.0 (2016d0cd) |
| input | 84.2 % | 283 | 53 | 0 | 0 | compile-only | Mojo 1.2.0 (2016d0cd) |

## Feature lists

- [Mojo 1.2.0 std.atomic functions and Atomic methods](https://github.com/modular/modular/blob/527d069ee11a41ac5320af1f9402db0a66b2b868/Mojo/stdlib/std/atomic/atomic.mojo), pinned at `527d069ee11a`
- [Mojo 1.2.0 std.atomic public API](https://github.com/modular/modular/blob/527d069ee11a41ac5320af1f9402db0a66b2b868/Mojo/stdlib/std/atomic/__init__.mojo), pinned at `527d069ee11a`
- [Mojo 1.2.0 std.bit functions](https://github.com/modular/modular/blob/527d069ee11a41ac5320af1f9402db0a66b2b868/Mojo/stdlib/std/bit/bit.mojo), pinned at `527d069ee11a`
- [Mojo 1.2.0 std.bit public API](https://github.com/modular/modular/blob/527d069ee11a41ac5320af1f9402db0a66b2b868/Mojo/stdlib/std/bit/__init__.mojo), pinned at `527d069ee11a`
- [MAX 26.7.0 max.gpu.primitives.block functions](https://github.com/modular/modular/blob/527d069ee11a41ac5320af1f9402db0a66b2b868/max/mojo/max/gpu/primitives/block.mojo), pinned at `527d069ee11a`
- [MAX 26.7.0 max.gpu.primitives.id functions](https://github.com/modular/modular/blob/527d069ee11a41ac5320af1f9402db0a66b2b868/max/mojo/max/gpu/primitives/id.mojo), pinned at `527d069ee11a`
- [Mojo 1.2.0 GPU index functions max.gpu re-exports](https://github.com/modular/modular/blob/527d069ee11a41ac5320af1f9402db0a66b2b868/Mojo/stdlib/std/_gpu/primitives/id.mojo), pinned at `527d069ee11a`
- [MAX 26.7.0 max.gpu synchronization functions](https://github.com/modular/modular/blob/527d069ee11a41ac5320af1f9402db0a66b2b868/max/mojo/max/gpu/sync/sync.mojo), pinned at `527d069ee11a`
- [MAX 26.7.0 max.gpu.sync public API](https://github.com/modular/modular/blob/527d069ee11a41ac5320af1f9402db0a66b2b868/max/mojo/max/gpu/sync/__init__.mojo), pinned at `527d069ee11a`
- [MAX 26.7.0 max.gpu.primitives.warp functions](https://github.com/modular/modular/blob/527d069ee11a41ac5320af1f9402db0a66b2b868/max/mojo/max/gpu/primitives/warp.mojo), pinned at `527d069ee11a`
- [Mojo 1.2.0 std.math functions](https://github.com/modular/modular/blob/527d069ee11a41ac5320af1f9402db0a66b2b868/Mojo/stdlib/std/math/math.mojo), pinned at `527d069ee11a`
- [Mojo 1.2.0 std.math public API](https://github.com/modular/modular/blob/527d069ee11a41ac5320af1f9402db0a66b2b868/Mojo/stdlib/std/math/__init__.mojo), pinned at `527d069ee11a`
- [Mojo 1.2.0 floating-point predicates std.math re-exports](https://github.com/modular/modular/blob/527d069ee11a41ac5320af1f9402db0a66b2b868/Mojo/stdlib/std/utils/numerics.mojo), pinned at `527d069ee11a`

## By category

Each cell counts the supported features of a category over its supported, refused and wrong ones.

| Category | output | input |
|---|---:|---:|
| compute | 28/28 | 27/28 |
| control-flow | 47/47 | 43/47 |
| function | 112/135 | 113/135 |
| operator | 42/42 | 39/42 |
| resource | 31/31 | 31/31 |
| stage | 1/1 | 1/1 |
| type | 52/52 | 29/52 |

## Translation pairs

The cells of the translation matrix that translate Mojo straight to another language or another language straight to it, measured on commit [`c17ea43`](https://github.com/CrossGL/crosstl/commit/c17ea436a9e9c1f29f7f9c37a09b1db8dc59460d) at 2026-12-24T16:53:19Z. Each cell measures the features of the source's input row that the target has too, and its page lists the gaps.

| Source | Target | Score | Supported | Refused | Wrong | Untested | Executed |
|---|---|---:|---:|---:|---:|---:|---|
| Mojo | CUDA | [87.3 %](../pairs/mojo-to-cuda.md) | 206 | 29 | 1 | 0 | compile-only |
| Mojo | GLSL ES | [84.4 %](../pairs/mojo-to-gles.md) | 205 | 38 | 0 | 2 | compile-only |
| Mojo | GLSL | [82.5 %](../pairs/mojo-to-glsl.md) | 203 | 32 | 11 | 0 | yes |
| Mojo | HIP | [87.0 %](../pairs/mojo-to-hip.md) | 207 | 29 | 2 | 0 | compile-only |
| Mojo | HLSL | [80.2 %](../pairs/mojo-to-hlsl.md) | 182 | 34 | 11 | 0 | yes |
| Mojo | Metal | [84.7 %](../pairs/mojo-to-metal.md) | 221 | 35 | 5 | 0 | compile-only |
| Mojo | Rust | [79.2 %](../pairs/mojo-to-rust.md) | 194 | 35 | 16 | 1 | yes |
| Mojo | Slang | [84.8 %](../pairs/mojo-to-slang.md) | 206 | 31 | 6 | 0 | yes |
| Mojo | SPIR-V | [80.6 %](../pairs/mojo-to-spirv.md) | 203 | 35 | 14 | 0 | yes |
| Mojo | WGSL | [76.3 %](../pairs/mojo-to-wgsl.md) | 177 | 44 | 11 | 0 | yes |
| CUDA | Mojo | [91.9 %](../pairs/cuda-to-mojo.md) | 260 | 22 | 1 | 0 | compile-only |
| GLSL ES | Mojo | [93.7 %](../pairs/gles-to-mojo.md) | 224 | 14 | 1 | 2 | compile-only |
| GLSL | Mojo | [93.8 %](../pairs/glsl-to-mojo.md) | 227 | 14 | 1 | 0 | compile-only |
| HIP | Mojo | [90.9 %](../pairs/hip-to-mojo.md) | 260 | 24 | 2 | 0 | compile-only |
| HLSL | Mojo | [92.1 %](../pairs/hlsl-to-mojo.md) | 209 | 16 | 2 | 0 | compile-only |
| Metal | Mojo | [85.9 %](../pairs/metal-to-mojo.md) | 232 | 34 | 4 | 0 | compile-only |
| OpenCL C | Mojo | [98.7 %](../pairs/opencl-to-mojo.md) | 228 | 3 | 0 | 0 | compile-only |
| Rust | Mojo | [80.7 %](../pairs/rust-to-mojo.md) | 213 | 26 | 25 | 1 | compile-only |
| Slang | Mojo | [93.4 %](../pairs/slang-to-mojo.md) | 228 | 15 | 1 | 0 | compile-only |
| SPIR-V | Mojo | [91.5 %](../pairs/spirv-to-mojo.md) | 225 | 21 | 0 | 2 | compile-only |
| WebGL | Mojo | [97.1 %](../pairs/webgl-to-mojo.md) | 166 | 5 | 0 | 0 | compile-only |
| WGSL | Mojo | [88.3 %](../pairs/wgsl-to-mojo.md) | 204 | 22 | 5 | 0 | compile-only |

## Gaps

A diagnostic drops its line numbers and writes the probe's own variables as `<probe>`, and one that several features share writes each feature's name as `<feature>`.

### Output

Refused, by diagnostic:

- `project.translate.undeclared-function: UndeclaredFunctionError: function '<feature>' is not declared: it is neither a CrossGL built-in function nor a function, structure method, type or callable value of the program (target mojo) [project.translate.undeclared-function]` (17): `async_copy_arrive`, `cp_async_bulk_commit_group`, `cp_async_bulk_wait_group`, `mbarrier_arrive`, `mbarrier_arrive_expect_tx_relaxed`, `mbarrier_arrive_expect_tx_shared`, `mbarrier_init`, `mbarrier_test_wait`, `mbarrier_try_wait_parity_shared`, `named_barrier`, `named_barrier_arrive`, `s_waitcnt`, `s_waitcnt_barrier`, `scalb`, `schedule_barrier`, `umma_arrive_leader_cta`, `umma_arrive_peer_cta`
- `CrossGL has no spelling for this operation: no CrossGL warp reduction applies a function the kernel passes` (2): `warp.lane_group_reduce`, `warp.reduce`
- `CrossGL has no AMD instruction scheduling groups`: `schedule_group_barrier`
- `CrossGL has no spelling for this operation: CrossGL's compare-and-swap returns the value it found, and compare_exchange returns whether it stored and writes the value it found to its expected argument`: `Atomic.compare_exchange`
- `CrossGL has no spelling for this operation: CrossGL's lane match over the whole warp is CUDA's __match_all_sync, which also returns whether the lanes agree through a pointer`: `warp.match_all`
- `CrossGL has no spelling for this operation: no CrossGL function returns a quotient and a remainder together`: `divmod`

### Input

Refused, by diagnostic:

- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo construct: the Mojo call '<feature>(...)' has no CrossGL form in the importer: it drives a hardware barrier of NVIDIA GPUs that CrossGL does not have (target cgl) [project.translate.mojo-import-unsupported]` (12): `async_copy_arrive`, `cp_async_bulk_commit_group`, `cp_async_bulk_wait_group`, `mbarrier_arrive`, `mbarrier_arrive_expect_tx_relaxed`, `mbarrier_arrive_expect_tx_shared`, `mbarrier_init`, `mbarrier_test_wait`, `mbarrier_try_wait_parity_shared`, `named_barrier_arrive`, `umma_arrive_leader_cta`, `umma_arrive_peer_cta`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo construct: the parameterized Mojo call 'float[N](...)' has no CrossGL form in the importer (target cgl) [project.translate.mojo-import-unsupported]` (9): `aggregate-equality`, `aggregate-inout-parameter`, `array`, `array-copy`, `array-parameter`, `indexed-compound-assignment`, `inout-argument-lvalues`, `struct-array-member`, `zero-initializer`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo construct: the Mojo call '<feature>(...)' has no CrossGL form in the importer: CrossGL has no operation that combines the values of a whole block (target cgl) [project.translate.mojo-import-unsupported]` (5): `block.broadcast`, `block.max`, `block.min`, `block.prefix_sum`, `block.sum`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo construct: the parameterized Mojo call 'Pair[N](...)' has no CrossGL form in the importer (target cgl) [project.translate.mojo-import-unsupported]` (3): `array-of-structs`, `struct-array-copy`, `struct-array-parameter`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo construct: the Mojo call 'sm_id(...)' has no CrossGL form in the importer: CrossGL does not say which processor a block runs on (target cgl) [project.translate.mojo-import-unsupported]`: `sm_id`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo construct: the Mojo call 'gamma(...)' has no CrossGL form in the importer: CrossGL has no gamma function (target cgl) [project.translate.mojo-import-unsupported]`: `gamma`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo construct: the Mojo call 'scalb(...)' has no CrossGL form in the importer: CrossGL scales by an integer exponent only (target cgl) [project.translate.mojo-import-unsupported]`: `scalb`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo construct: the Mojo call 'named_barrier(...)' has no CrossGL form in the importer: it waits for a given number of the block's threads, and a CrossGL barrier waits for all of them (target cgl) [project.translate.mojo-import-unsupported]`: `named_barrier`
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
- `project.translate.mojo-lowering-unsupported: MojoLoweringRefused: Mojo cannot lower N construct: function: call to 'atomicSub', a built-in function of another shading language that Mojo does not define and the program does not declare (target mojo) [project.translate.mojo-lowering-unsupported]`: `Atomic.fetch_sub`
- `project.translate.undeclared-function: UndeclaredFunctionError: function 'var' is not declared: it is neither a CrossGL built-in function nor a function, structure method, type or callable value of the program (target mojo) [project.translate.undeclared-function]`: `multiple-declarators`
- `project.translate.undeclared-identifier: UndeclaredIdentifierError: identifier 'V' in function '<probe>' is not declared: it is neither a local, parameter, stage or module variable, constant, constant-buffer member, enumerator, function or generic parameter of the program nor a CrossGL built-in value (target mojo) [project.translate.undeclared-identifier]`: `constant-expression`
- `project.translate.undeclared-type: UndeclaredTypeError: type 'Real' is not declared: it is neither a CrossGL built-in type nor a structure, enumeration, type alias or generic parameter of the program (target mojo) [project.translate.undeclared-type]`: `type-alias`
