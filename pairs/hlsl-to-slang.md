# CrossTL translation matrix: HLSL to Slang

Measured on commit [`c17ea43`](https://github.com/CrossGL/crosstl/commit/c17ea436a9e9c1f29f7f9c37a09b1db8dc59460d) at 2026-12-24T16:53:19Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native HLSL probe whose feature Slang has too straight to Slang, and slangc checked the result. Its compute probes also ran on a runtime. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 98.1 %: 521 supported, 10 refused, 0 wrong, 0 untested.

## Gaps

<details>
<summary>10 gaps: 10 refused, 0 wrong</summary>

Refused, by diagnostic:

- `project.translate.slang-lowering-unsupported: SlangLoweringRefused: Slang cannot lower N construct: Slang groupshared atomic: atomicAdd takes a target and N value(s), not N (target slang) [project.translate.slang-lowering-unsupported]`: `atomic-add`
- `project.translate.slang-lowering-unsupported: SlangLoweringRefused: Slang cannot lower N construct: Slang groupshared atomic: atomicCompareExchange takes a target and N value(s), not N (target slang) [project.translate.slang-lowering-unsupported]`: `atomic-compare-exchange`
- `project.translate.slang-lowering-unsupported: SlangLoweringRefused: Slang cannot lower N construct: Slang groupshared atomic: atomicExchange takes a target and N value(s), not N (target slang) [project.translate.slang-lowering-unsupported]`: `atomic-exchange`
- `project.translate.slang-lowering-unsupported: SlangLoweringRefused: Slang cannot lower N construct: Slang structured buffer: atomicExchange requires scalar int or uint RWStructuredBuffer element (target slang) [project.translate.slang-lowering-unsupported]`: `InterlockedExchange`
- `project.translate.slang-lowering-unsupported: SlangLoweringRefused: Slang cannot lower N construct: Slang wave intrinsic: WaveActiveAllEqual returns bool but target expects bool2 (target slang) [project.translate.slang-lowering-unsupported]`: `WaveActiveAllEqual`
- `project.translate.slang-lowering-unsupported: SlangLoweringRefused: Slang cannot lower N construct: call to interpolateAtOffset: interpolateAtOffset is a built-in function of another language, and Slang declares no function of that name (target slang) [project.translate.slang-lowering-unsupported]`: `EvaluateAttributeSnapped`
- `project.translate.slang-lowering-unsupported: SlangLoweringRefused: Slang cannot lower N constructs: Slang groupshared atomic: atomicMax takes a target and N value(s), not N; Slang groupshared atomic: atomicMin takes a target and N value(s), not N (target slang) [project.translate.slang-lowering-unsupported]`: `atomic-min-max`
- `project.translate.slang-refused: SlangRefusal: Slang geometry stage must declare at most one stream output parameter`: `geometry-streams`
- `project.translate.slang-shader-execution-reordering-unsupported: ShaderExecutionReorderingUnsupportedError: dx::MaybeReorderThread (HLSL Shader Model N.N shader execution reordering) cannot be carried to slang: the Slang generator does not lower it to Slang's ReorderThread (target slang) [project.translate.slang-shader-execution-reordering-unsupported]`: `dx::MaybeReorderThread`
- `project.translate.slang-texture-residency-unsupported: TextureResidencyUnsupportedError: texture operation 'textureResident' reports tile residency, which slang cannot carry here: the slang emitter has no lowering for texture residency feedback (target slang) [project.translate.slang-texture-residency-unsupported]`: `CheckAccessFullyMapped`

</details>
