# Binary Goldbach–Chowla / Corrádi–Kátai (k = 2)

## 数学陈述 / Mathematical statements

令 $f$ 为 Liouville 函数 $\lambda$ 或 Möbius 函数 $\mu$，记 $S_f(N)=\sum_{0<n<N} f(n)f(N-n)$，$\operatorname{rad}(N)=\prod_{p\mid N}p$。Lean 的 KC 模块使用 `Finset.range N`，其 $n=0$ 项为零。

Let $f$ be the Liouville function $\lambda$ or the Möbius function $\mu$. Write $S_f(N)=\sum_{0<n<N} f(n)f(N-n)$ and $\operatorname{rad}(N)=\prod_{p\mid N}p$. The Lean KC modules use `Finset.range N`, whose $n=0$ term vanishes.

| Lean 声明 / Lean declarations (namespace `Conjectures.Goldbach`) | 公式 / Formula |
| --- | --- |
| `BinaryChowlaLiouville`, `BinaryChowlaMoebius` | 对每个 / For every $0<\varepsilon<1$, $\lvert S_f(H)\rvert\le C_\varepsilon H/(\log H)^{1-\varepsilon}$（充分大的偶数 / sufficiently large even $H$） |
| `KcRadicalChowlaLiouville`, `KcRadicalChowlaMoebius` | 对每个固定 / For each fixed $A\ge1$, $S_f(N)=o(N)$（沿 / along $\operatorname{rad}(N)\le (\log N)^A$） |
| `KcTargetThm15TwoLiouville`, `KcTargetThm15TwoMoebius` | 统一的 Dirichlet $L$ 函数无零点半平面前提 / Uniform zero-free half-plane premise $\Rightarrow S_f(N)=o(N)$ |
| `KcTargetThm15TwoLiouvilleAllN`, `KcTargetThm15TwoMoebiusAllN` | $S_f(N)=o(N)$（所有正整数趋于无穷 / along all positive integers） |

`Results.lean` 汇总上述声明。`Audit.lean` 中的 `#check` 输出完整 Lean 类型（包括量词和阈值）。原版 `KcTargetThm15Two*` 命题的半平面前提没有在证明中使用。`AllN` 版本复制证明并删掉该前提。全整数证明取指数参数 $1/2$，给出归一化界 $O((\log N)^{-1/2})$，Lean 声明使用 $o(N)$。

`Results.lean` imports the declarations above. The `#check` commands in `Audit.lean` print the full Lean types, including quantifiers and thresholds. The original `KcTargetThm15Two*` proofs leave the half-plane premise unused. The `AllN` versions copy those proofs and remove that premise. The all-integer proofs choose exponent parameter $1/2$ and give a normalized bound of $O((\log N)^{-1/2})$. The Lean declarations state $o(N)$.

## 依赖和核验 / Dependencies and verification

全部结论通过社区辅助模块（反射例外对、典型抵消、Möbius 补集与大位移估计、Farey 双曲线矩形、等差数列误差）依赖随附的 GRH 形式化。Levent Alpöge 与 Claude 的工作于 2026-11-20 公布。随附 README 记录了 nanoda、con-leche、con-ron 和 Comparator 的独立核验，数学界仍在复核。

All results depend on the vendored GRH formalization through the community modules for reflected exceptional pairs, typical cancellation, Möbius complements and large shifts, Farey hyperbola rectangles, and progression errors. Levent Alpöge and Claude released the work on 2026-11-20. The vendored README reports independent checks with nanoda, con-leche, con-ron, and Comparator. Mathematical review is ongoing. [Vendored GRH README](Migrated/lsernau/grh-lean/grh_show_term/README.md)

Lean is pinned to `v4.36.0` and Mathlib to `fc4f59e577feb1a4956671bc04ac18aaaf8cd842`.

```sh
lake exe cache get
lake build
lake env lean Audit.lean
rg -n '\bsorry\b' Results.lean Audit.lean Conjectures Migrated/lsernau/grh-lean/grh_show_term/src
```

核验时，每个 `#print axioms` 应只列出 `propext`、`Classical.choice`、`Quot.sound`。源码扫描应无匹配。上游的 `Challenge.lean` 是 Comparator 使用的带占位证明的输入，位于构建源码目录之外。Windows 内存紧张时可先在 PowerShell 设置 `$env:LEAN_NUM_THREADS = '3'`。

Each `#print axioms` should list only `propext`, `Classical.choice`, and `Quot.sound`. The source scan should find no matches. Upstream's `Challenge.lean` contains placeholders for Comparator and lives outside the build source directory. On Windows, set `$env:LEAN_NUM_THREADS = '3'` in PowerShell if memory is limited.

## Credits / 署名

- 拆题与归约 / Decomposition and reduction: Visio-Vanitas (Chihaya Anon), [PR #8110](https://github.com/CGandGameEngineLearner/goldbach-proofs/pull/8110), 2026-12-04.
- `ChowlaReflectedExceptionalPairs`: @l1ssandra (`b5245cfb21`).
- `ChowlaTypicalLiouvilleCancellation`: @xilin3 (`3f6f61a26a`).
- `BinaryChowlaMoebius`: @xilin3 (`8bab4aa9e5`). 内联复用 / Reuses 162 lemmas from `ChowlaTypicalMoebiusCancellation`. 内联副本使用独立的辅助命名空间，以便与 Liouville 模块一起导入。 The inlined copies use distinct helper namespaces so both sets of results can be imported together. [Issue #8308](https://github.com/CGandGameEngineLearner/goldbach-proofs/issues/8308)
- `BinaryChowlaLiouville`: @socralee (`b0f517112f`).
- `MoebiusGoldbachComplement`: @wlwlw (`15193f84c5`).
- `MoebiusShiftedPrimesLargeShift`: @cediric (`dd179041b2`).
- `FareyHyperbolaRectangles`: @iryuko (`05b9590f81`).
- `GrhProgressionError`: @subfish-zhou (`bda6b09d27`).
- `KcRadicalChowlaLiouville`: @socralee (`11732c90b1`).
- `KcRadicalChowlaMoebius`: @furdust02 (`cad59ee5b1`).
- `KcTargetThm15TwoLiouville`: @socralee (`edfedd4e7e`).
- `KcTargetThm15TwoMoebius`: @saundersashley201 (`405c6b6aae`).
- GRH 迁入 / GRH migration: @NanachiKyubey, [PR #6782](https://github.com/CGandGameEngineLearner/goldbach-proofs/pull/6782), 2026-11-30. GRH authors: Levent Alpöge and Claude. Apache-2.0. [LICENSE](Migrated/lsernau/grh-lean/grh_show_term/LICENSE), [NOTICE](Migrated/lsernau/grh-lean/grh_show_term/NOTICE), [ATTRIBUTION](Migrated/lsernau/grh-lean/grh_show_term/ATTRIBUTION.md).

### References / 文献

- Krishnamoorthy, [Corrádi–Kátai conjecture statement](https://arxiv.org/html/2608.13266v1).
- Karalis–Cleveland, [record 24891695](https://zenodo.org/records/24891695), [record 24915629](https://zenodo.org/records/24915629).
- Alpöge, [Remark](https://alpo.ge/remark.pdf).
- [Goldbach task record](https://www.goldbach.tech/api/task?lemma=L-goldbach-binary-chowla-liouville).
