---
title: '扩展黎曼假设'
date: 2026-12-14T17:30:55+08:00
draft: false
source: "Hacker News"
originalTitle: 'The extended Riemann hypothesis: verification status'
originalUrl: "https://math.mit.edu/~drew/erh/"
hnUrl: ""
points: 
comments: 
---

> ## The extended Riemann hypothesis

## 扩展 Riemann 假设

> openai/math family 384: ERH for Dedekind zeta functions, RH, GRH for primitive Dirichlet characters, Hecke and Artin L-functions

openai/math 家族 384：Dedekind zeta 函数的 ERH、RH，以及原始 Dirichlet 字符、Hecke 和 Artin L-函数的 GRH

> Andrew Sutherland (MIT), checks run with Claude Code. Page last updated 2026-12-12 21:00 UTC. All checks have finished.

Andrew Sutherland (MIT), 检查 使用 Claude Code 运行。 页面最后更新于 2026-12-12 21:00 UTC。 所有检查已完成。

> Source: [openai/math](https://github.com/openai/math/tree/0a7d702ba75db81ba09de7600adeefcd637588c1/lean) at commit `0a7d702ba75d`, Lean v4.34.1, Mathlib `d13f23b7`. The solution modules for these challenges and everything they import from the repository come to **1,081 modules and 199,784 lines of Lean**, on top of Mathlib and nothing else. Scope document [docs/384.md](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/lean/docs/384.md). The checks ran on a 192-core AWS machine (AMD EPYC 9R45). Every step that runs code from the proof runs in a sandbox without network access. The statements checked are those in OpenAI’s challenge files; whether they say what the papers claim is a separate question, not settled by these checks.

来源： [openai/math](https://github.com/openai/math/tree/0a7d702ba75db81ba09de7600adeefcd637588c1/lean) 在提交 `0a7d702ba75d`，Lean v4.34.1，Mathlib `d13f23b7`。这些挑战的解决方案模块及其从仓库中导入的所有内容，共计 **1,081 个模块和 199,784 行 Lean 代码**，仅基于 Mathlib，无其他依赖。范围文档 [docs/384.md](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/lean/docs/384.md)。检查在一台 192 核心 AWS 机器（AMD EPYC 9R45）上运行。每个运行证明中代码的步骤都在没有网络访问权限的沙盒中运行。被检查的陈述是 OpenAI 的挑战文件中的陈述；它们是否表达了论文所声称的内容是一个独立的问题，这些检查并未解决。

> Current state: **all pass**. [Timeline of the run](https://math.mit.edu/~drew/erh/logs/timeline.txt); [machine and versions](https://math.mit.edu/~drew/erh/logs/env.txt); [hashes of our scripts and tools](https://math.mit.edu/~drew/erh/logs/inputs.sha256).

当前状态：**全部通过**。 [运行的时间线](https://math.mit.edu/~drew/erh/logs/timeline.txt)； [机器和版本](https://math.mit.edu/~drew/erh/logs/env.txt)； [我们脚本和工具的哈希](https://math.mit.edu/~drew/erh/logs/inputs.sha256)。

> | Challenge | Result | Checks |
> | --- | --- | --- |
> | [ExtendedRiemannHypothesis](#ExtendedRiemannHypothesis) | every check passes |  |
> | [HeckeArtin](#HeckeArtin) | every check passes |  |

| 挑战 | 结果 | 检查 |
| --- | --- | --- |
| [ExtendedRiemannHypothesis](#ExtendedRiemannHypothesis) | 每项检查均通过 |  |
| [HeckeArtin](#HeckeArtin) | 每项检查均通过 |  |

> The per-module replays below cover 2,008 modules: the 1,081 modules of this proof and 927 further modules of the abc proof, which was built in the same directory on the same machine.

下方的按模块重放涵盖了 2,008 个模块：本证明的 1,081 个模块和 abc 证明的另外 927 个模块，该证明是在同一台机器上的同一目录中构建的。

> ## The whole build

## 整体构建

> | Check | Result | Details |
> | --- | --- | --- |
> | Sandboxed build of the solution modules (no network; Lean v4.34.1) | pass | 210 s; 0 errors, 0 panics; source tree unchanged afterwards. [build.log](https://math.mit.edu/~drew/erh/logs/build.log) |
> | OpenAI’s challenge files compiled by us against a separate, pristine Mathlib | pass | 5 sorry warnings, 0 errors. [challenge-files.sha256](https://math.mit.edu/~drew/erh/logs/challenge-files.sha256) |
> | The proof’s Mathlib and its dependencies are byte-identical to the pristine copy | pass | 8 SAME package directories. [mathlib-identity.txt](https://math.mit.edu/~drew/erh/logs/mathlib-identity.txt) |
> | Source scan of the modules built | information | 2008 modules; counts of `axiom`, `sorry`, `native_decide`, `run_cmd` and the like in [scan.txt](https://math.mit.edu/~drew/erh/logs/scan.txt); [modules.txt](https://math.mit.edu/~drew/erh/logs/modules.txt) |
> | `#print axioms` for every theorem | pass | 5 of 5 theorems depend on exactly `propext`, `Classical.choice`, `Quot.sound`. [axioms.log](https://math.mit.edu/~drew/erh/logs/axioms.log) |
> | Lean kernel replay of every module (`leanchecker`, Lean v4.34.1) | pass | 2008 of 2008 modules accepted, 0 failed; 192 s. [replay-results.txt](https://math.mit.edu/~drew/erh/logs/replay-results.txt) |
> | lean4lean replay of every module (built with Lean v4.34.1) | pass | 2008 of 2008 modules accepted, 0 failed; 410 s. [l4l-results.txt](https://math.mit.edu/~drew/erh/logs/l4l-results.txt) |

| Check | Result | Details |
|---|---|---|
| 无网络的解决方案模块的沙箱构建（Lean v4.34.1） | 通过 | 210 秒；0 个错误，0 个 panic；源树之后未变。 [build.log](https://math.mit.edu/~drew/erh/logs/build.log) |
| 我们针对一个独立的、原始的 Mathlib 编译的 OpenAI 挑战文件 | 通过 | 5 条 sorry 警告，0 个错误。 [challenge-files.sha256](https://math.mit.edu/~drew/erh/logs/challenge-files.sha256) |
| 证明的 Mathlib 和其依赖项与原始副本完全相同 | 通过 | 8 个相同包目录。 [mathlib-identity.txt](https://math.mit.edu/~drew/erh/logs/mathlib-identity.txt) |
| 已构建模块的源码扫描 | 信息 | 2008 个模块；计数包括 `axiom`、`sorry`、`native_decide`、`run_cmd` 等，见 [scan.txt](https://math.mit.edu/~drew/erh/logs/scan.txt)；[modules.txt](https://math.mit.edu/~drew/erh/logs/modules.txt) |
| #print axioms 对于每条定理 | 通过 | 5 out of 5 定理精确依赖于 `propext`、`Classical.choice`、`Quot.sound`。 [axioms.log](https://math.mit.edu/~drew/erh/logs/axioms.log) |
| Lean v4.34.1 的每个模块的 Lean 内核重放（`leanchecker`） | 通过 | 2008 个模块全部接受，0 个失败；192 秒。 [replay-results.txt](https://math.mit.edu/~drew/erh/logs/replay-results.txt) |
| 使用 Lean v4.34.1 构建的 lean4lean 每个模块的重放 | 通过 | 2008 个模块全部接受，0 个失败；410 秒。 [l4l-results.txt](https://math.mit.edu/~drew/erh/logs/l4l-results.txt) |

> ## ExtendedRiemannHypothesis

## 广义黎曼假设

> Challenge file [`ComparatorChallenges/ExtendedRiemannHypothesis.lean`](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/lean/ComparatorChallenges/ExtendedRiemannHypothesis.lean) (statements, by OpenAI); solution module `OAI.NumberTheory.ExtendedRiemannHypothesis.FormalConjectures`, which with its imports from the repository is 1,081 modules and 199,784 lines. The statements, as written in the challenge file (they use the definitions made earlier in that file; [full file as checked](https://math.mit.edu/~drew/erh/logs/ExtendedRiemannHypothesis.lean)):

挑战文件 [`ComparatorChallenges/ExtendedRiemannHypothesis.lean`](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/lean/ComparatorChallenges/ExtendedRiemannHypothesis.lean)（陈述部分由 OpenAI 提供）；解法模块 `OAI.NumberTheory.ExtendedRiemannHypothesis.FormalConjectures`，该模块连同其在仓库中的 imports 共包含 1,081 个模块和 199,784 行代码。这些陈述语句如挑战文件中所写（它们使用该文件前面定义的定义；[已校验的完整文件](https://math.mit.edu/~drew/erh/logs/ExtendedRiemannHypothesis.lean)）：

> `OAI.NumberTheory.ExtendedRiemannHypothesis.riemannHypothesis`

`OAI.NumberTheory.ExtendedRiemannHypothesis.riemannHypothesis`

```
/-- The **Riemann Hypothesis**: all non-trivial zeros of the Riemann zeta function have real
part $\frac{1}{2}$. That is, if $\zeta(s) = 0$, $s \neq 1$, and $s$ is not a trivial zero
$-2(n+1)$ for some $n \in \mathbb{N}$, then $\operatorname{Re}(s) = \frac{1}{2}$.

> This is the official Millennium Prize Problem as posed by the
> [Clay Mathematics Institute](https://www.claymath.org/wp-content/uploads/2022/05/riemann.pdf).

这是由克莱数学研究所提出的官方千年奖大挑战问题。

> This uses the `RiemannHypothesis` type from Mathlib, which is defined as
> `∀ (s : ℂ), riemannZeta s = 0 → (¬∃ n : ℕ, s = -2 * (n + 1)) → s ≠ 1 → s.re = 1 / 2`. -/
> theorem riemannHypothesis : RiemannHypothesis
> ```

此处使用了 Mathlib 的 `RiemannHypothesis` 类型，其定义为
`∀ (s : ℂ), riemannZeta s = 0 → (¬∃ n : ℕ, s = -2 * (n + 1)) → s ≠ 1 → s.re = 1 / 2`. -/
theorem riemannHypothesis : RiemannHypothesis

> `OAI.NumberTheory.GRH.generalized_riemann_hypothesis`

OAI.NumberTheory.GRH.generalized_riemann_hypothesis 是 OpenAI 平台上的一个标识符，用于表示数论中的广义黎曼假设（GRH）模型或数据集。

```
/-- The **Generalized Riemann Hypothesis** asserts that all the non-trivial zeros of the
Dirichlet $L$-function $L(\chi, s)$ of a primitive Dirichlet character $\chi$ have real part
$\frac{1}{2}$. -/
theorem generalized_riemann_hypothesis (q : ℕ) [NeZero q] (χ : DirichletCharacter ℂ q)
    (hχ : χ.IsPrimitive) (s : ℂ) (hs : χ.LFunction s = 0)
    (hs_nontrivial : s ∉ Int.cast '' trivialZeros χ) :
    s.re = 1 / 2
```

> `OAI.NumberTheory.ERH.extended_riemann_hypothesis`

OAI.NumberTheory.ERH.extended_riemann_hypothesis

```
/-- The **Extended Riemann Hypothesis**: for every number field $K$, all zeros of the Dedekind
zeta function $\zeta_K$ in the critical strip $0 < \operatorname{Re} s < 1$ have real part
$\frac{1}{2}$. -/
theorem extended_riemann_hypothesis (K : Type*) [Field K] [NumberField K] :
    ExtendedRiemannHypothesis K
```
The whole challenge file, with the definitions the statements use (116 lines)
```
module

> public import Mathlib

public import Mathlib

> /-!
> # Riemann Hypothesis and its generalizations

# 黎曼假设及其一般化

> The Riemann Hypothesis asserts that all non-trivial zeros of the Riemann zeta function
> $\zeta(s)$ have real part $\frac{1}{2}$. The trivial zeros are the negative even integers
> $-2, -4, -6, \ldots$. The hypothesis is one of the seven Millennium Prize Problems
> posed by the Clay Mathematics Institute.

Riemann 假设指出，所有非平凡零点的 Riemann zeta 函数 $\zeta(s)$ 的实部为 $\frac{1}{2}$。平凡零点 (trivial zeros) 是负的偶数整数 $-2, -4, -6, \ldots$。该假设是七个 Millennium Prize Problems 中的一个，由 Clay Mathematics Institute 设立。

> The Generalized Riemann Hypothesis extends this to Dirichlet $L$-functions of primitive
> Dirichlet characters. The Extended Riemann Hypothesis extends it to Dedekind zeta functions of
> number fields.

广义黎曼假设将这一结论推广到本原 Dirichlet 特征的 Dirichlet $L$ 函数。扩展黎曼假设将其推广到数域的 Dedekind zeta 函数。

> *References:*
> - [The Clay Institute](https://www.claymath.org/wp-content/uploads/2022/05/riemann.pdf)
> - [Wikipedia: Riemann hypothesis](https://en.wikipedia.org/wiki/Riemann_hypothesis)
> - [Wikipedia: Generalized Riemann hypothesis](https://en.wikipedia.org/wiki/Generalized_Riemann_hypothesis)
> - [Wikipedia: Dedekind zeta function](https://en.wikipedia.org/wiki/Dedekind_zeta_function)
> - J. Neukirch, *Algebraic Number Theory*, Springer (Grundlehren 322), 1999, Chapter VII, §5.
> - D. A. Marcus, *Number Fields*, Springer (GTM 81), 1977, Chapter VII.
> -/

*参考文献:*
- [The Clay Institute](https://www.claymath.org/wp-content/uploads/2022/05/riemann.pdf)
- [Wikipedia: Riemann hypothesis](https://en.wikipedia.org/wiki/Riemann_hypothesis)
- [Wikipedia: Generalized Riemann hypothesis](https://en.wikipedia.org/wiki/Generalized_Riemann_hypothesis)
- [Wikipedia: Dedekind zeta function](https://en.wikipedia.org/wiki/Dedekind_zeta_function)
- J. Neukirch, *Algebraic Number Theory*, Springer (Grundlehren 322), 1999, Chapter VII, §5.
- D. A. Marcus, *Number Fields*, Springer (GTM 81), 1977, Chapter VII.
-/

> @[expose] public section

@[expose] 公开部分

> namespace OAI.NumberTheory

OAI.NumberTheory 的命名空间

> namespace ExtendedRiemannHypothesis

namespace ExtendedRiemannHypothesis

> /-- The **Riemann Hypothesis**: all non-trivial zeros of the Riemann zeta function have real
> part $\frac{1}{2}$. That is, if $\zeta(s) = 0$, $s \neq 1$, and $s$ is not a trivial zero
> $-2(n+1)$ for some $n \in \mathbb{N}$, then $\operatorname{Re}(s) = \frac{1}{2}$.

The **Riemann Hypothesis**: 所有非平凡零在里曼ζ函数中具有实部 $\frac{1}{2}$。 也就是说，如果 $\zeta(s)=0$, $s \neq 1$, 且 $s$ 不是 trivial zero $-2(n+1)$ 中的某个 $n \in \mathbb{N}$, 则 $\operatorname{Re}(s) = \frac{1}{2}$。

> This is the official Millennium Prize Problem as posed by the
> [Clay Mathematics Institute](https://www.claymath.org/wp-content/uploads/2022/05/riemann.pdf).

这是由 [Clay Mathematics Institute](https://www.claymath.org/wp-content/uploads/2022/05/riemann.pdf) 提出的官方 Millennium Prize Problem。

> This uses the `RiemannHypothesis` type from Mathlib, which is defined as
> `∀ (s : ℂ), riemannZeta s = 0 → (¬∃ n : ℕ, s = -2 * (n + 1)) → s ≠ 1 → s.re = 1 / 2`. -/
> theorem riemannHypothesis : RiemannHypothesis := by
>   sorry

这里使用了 Mathlib 中的 `RiemannHypothesis` 类型，其定义为
`∀ (s : ℂ), riemannZeta s = 0 → (¬∃ n : ℕ, s = -2 * (n + 1)) → s ≠ 1 → s.re = 1 / 2`. -/
定理 riemannHypothesis : RiemannHypothesis := by
  sorry

> end ExtendedRiemannHypothesis

结束 ExtendedRiemannHypothesis。

> namespace GRH

GRH 命名空间

> open scoped Classical

开放范围的经典

> /-- Let $\chi$ be a Dirichlet character, `trivialZeros` is the set of trivial zeros of the
> Dirichlet $L$-function of $\chi$ which is always a set of non-positive integers.
> - $\chi = 1$ then the Dirichlet $L$-function is the Riemann zeta function, having trivial
>   zeroes at all negative even integers (exclude $0$).
> - $\chi$ is odd, then the trivial zeroes are the negative odd integers.
> - $\chi \neq 1$ is even, then the trivial zeroes are the non-positive even integers. -/
> def trivialZeros {q : ℕ} (χ : DirichletCharacter ℂ q) : Set ℤ :=
>   if q = 1 then {-2 * (n + 1) | (n : ℕ) } else
>     if χ.Odd then { -2 * n - 1 | (n : ℕ) } else
>       { - 2 * n | (n : ℕ) }

/-- 设 $\chi$ 为 Dirichlet 特征，`trivialZeros` 是 $\chi$ 的 Dirichlet $L$-函数的平凡零点集合，该集合总是非正整数的集合。
- $\chi = 1$ 时，Dirichlet $L$-函数即 Riemann zeta 函数，其平凡零点位于所有负偶数（不包括 $0$）。
- $\chi$ 为奇特征时，平凡零点为负奇数。
- $\chi \neq 1$ 为偶特征时，平凡零点为非正偶数。 -/
def trivialZeros {q : ℕ} (χ : DirichletCharacter ℂ q) : Set ℤ :=
  if q = 1 then {-2 * (n + 1) | (n : ℕ) } else
    if χ.Odd then { -2 * n - 1 | (n : ℕ) } else
      { - 2 * n | (n : ℕ) }

> /-- The **Generalized Riemann Hypothesis** asserts that all the non-trivial zeros of the
> Dirichlet $L$-function $L(\chi, s)$ of a primitive Dirichlet character $\chi$ have real part
> $\frac{1}{2}$. -/
> theorem generalized_riemann_hypothesis (q : ℕ) [NeZero q] (χ : DirichletCharacter ℂ q)
>     (hχ : χ.IsPrimitive) (s : ℂ) (hs : χ.LFunction s = 0)
>     (hs_nontrivial : s ∉ Int.cast '' trivialZeros χ) :
>     s.re = 1 / 2 := by
>   sorry

/-- **广义黎曼假设**断言，原始 Dirichlet 字符 $\chi$ 的 Dirichlet $L$-函数 $L(\chi, s)$ 的所有非平凡零点的实部均为 $\frac{1}{2}$。 -/
theorem generalized_riemann_hypothesis (q : ℕ) [NeZero q] (χ : DirichletCharacter ℂ q)
    (hχ : χ.IsPrimitive) (s : ℂ) (hs : χ.LFunction s = 0)
    (hs_nontrivial : s ∉ Int.cast '' trivialZeros χ) :
    s.re = 1 / 2 := by
  sorry

> end GRH

结束 GRH

> namespace ERH

namespace ERH

> /-- `Z` is a Dedekind zeta function of the number field `K`: it is holomorphic away from $s = 1$
> and agrees with the Dedekind zeta series of `K` on $\operatorname{Re} s > 1$, where that series
> converges. Such a `Z` is uniquely determined on $\mathbb{C} \setminus \{1\}$.

/-- `Z` 是数域 `K` 的 Dedekind zeta 函数：它在 $s = 1$ 之外全纯，并且在 $\operatorname{Re} s > 1$ 上与 `K` 的 Dedekind zeta 级数一致，该级数在该区域收敛。这样的 `Z` 在 $\mathbb{C} \setminus \{1\}$ 上是唯一确定的。 -/

> Mathlib's `NumberField.dedekindZeta` is only the Dirichlet series. Outside
> $\operatorname{Re} s > 1$ it takes the junk value $0$, so we quantify over continuations
> instead. -/
> def IsDedekindZeta (K : Type*) [Field K] [NumberField K] (Z : ℂ → ℂ) : Prop :=
>   DifferentiableOn ℂ Z {1}ᶜ ∧ ∀ s : ℂ, 1 < s.re → Z s = NumberField.dedekindZeta K s

Mathlib 中的 `NumberField.dedekindZeta` 仅是 Dirichlet 级数。在 $\operatorname{Re} s > 1$ 之外，它取值为垃圾值 $0$，因此我们改为对延拓进行量化。 -/
def IsDedekindZeta (K : Type*) [Field K] [NumberField K] (Z : ℂ → ℂ) : Prop :=
  DifferentiableOn ℂ Z {1}ᶜ ∧ ∀ s : ℂ, 1 < s.re → Z s = NumberField.dedekindZeta K s

> /-- The **Extended Riemann Hypothesis** for a number field $K$: every zero of (the analytic
> continuation of) the Dedekind zeta function $\zeta_K$ in the critical strip
> $0 < \operatorname{Re} s < 1$ has real part $\frac{1}{2}$. -/
> def ExtendedRiemannHypothesis (K : Type*) [Field K] [NumberField K] : Prop :=
>   ∀ Z : ℂ → ℂ, IsDedekindZeta K Z → ∀ s : ℂ, 0 < s.re → s.re < 1 → Z s = 0 → s.re = 1 / 2

/-- 数域 $K$ 的 **Extended Riemann Hypothesis**：Dedekind zeta 函数 $\zeta_K$（的解析延拓）在临界带
$0 < \operatorname{Re} s < 1$ 内的每个零点，其实部均为 $\frac{1}{2}$。 -/
def ExtendedRiemannHypothesis (K : Type*) [Field K] [NumberField K] : Prop :=
  ∀ Z : ℂ → ℂ, IsDedekindZeta K Z → ∀ s : ℂ, 0 < s.re → s.re < 1 → Z s = 0 → s.re = 1 / 2

> /-- The **Extended Riemann Hypothesis**: for every number field $K$, all zeros of the Dedekind
> zeta function $\zeta_K$ in the critical strip $0 < \operatorname{Re} s < 1$ have real part
> $\frac{1}{2}$. -/
> theorem extended_riemann_hypothesis (K : Type*) [Field K] [NumberField K] :
>     ExtendedRiemannHypothesis K := by
>   sorry

/-- **Extended Riemann Hypothesis**：对任意数域 $K$，Dedekind
zeta 函数 $\zeta_K$ 在临界条带 $0 < \operatorname{Re} s < 1$ 中的所有零点实部均为
$\frac{1}{2}$。 -/
theorem extended_riemann_hypothesis (K : Type*) [Field K] [NumberField K] :
    ExtendedRiemannHypothesis K := by
  sorry

> end ERH

结束 ERH

> end OAI.NumberTheory
> ```

end OAI.NumberTheory

> | Check | Result | Details |
> | --- | --- | --- |
> | con-leche `--olean --compare`: challenge read through the pristine Mathlib only | pass | 762,016 challenge declarations, 3 theorems justified by the solution (820,536 solution declarations). [ExtendedRiemannHypothesis.olean-compare.log](https://math.mit.edu/~drew/erh/logs/ExtendedRiemannHypothesis.olean-compare.log) |
> | Exports (lean4export v4.34.0) of the challenge and the solution | available | [ExtendedRiemannHypothesis.challenge.ndjson.zst](https://math.mit.edu/~drew/exports/erh/ExtendedRiemannHypothesis.challenge.ndjson.zst) (418 MB uncompressed, sha256 of the uncompressed file 7e141a1019e1cc4b7795ef6fbacc72fc7f8e048656f8b524d2d2bab7c3bf37a1); [ExtendedRiemannHypothesis.solution.ndjson.zst](https://math.mit.edu/~drew/exports/erh/ExtendedRiemannHypothesis.solution.ndjson.zst) (1,409 MB uncompressed, sha256 of the uncompressed file 496f3f5c8d6c1e6eabbbbdccc66b1eeece90d519477a00db25fe74515adb46ea). Targets: [ExtendedRiemannHypothesis.targets.txt](https://math.mit.edu/~drew/erh/logs/ExtendedRiemannHypothesis.targets.txt) |
> | con-leche `--compare` on the two exports | pass | exit 0, 11 s. [ExtendedRiemannHypothesis.con-leche-compare.log](https://math.mit.edu/~drew/erh/logs/ExtendedRiemannHypothesis.con-leche-compare.log) |
> | con-ron `--compare` on the two exports | pass | exit 0, 14 s. [ExtendedRiemannHypothesis.con-ron-compare.log](https://math.mit.edu/~drew/erh/logs/ExtendedRiemannHypothesis.con-ron-compare.log) |
> | con-leche (bundled with Lean v4.36.0) on the solution export | pass | exit 0, 35 s. [ExtendedRiemannHypothesis.con-leche.log](https://math.mit.edu/~drew/erh/logs/ExtendedRiemannHypothesis.con-leche.log) |
> | con-ron (bundled) on the solution export | pass | exit 0, 1 min 45 s. [ExtendedRiemannHypothesis.con-ron.log](https://math.mit.edu/~drew/erh/logs/ExtendedRiemannHypothesis.con-ron.log) |
> | nanoda (bundled) on the solution export. OpenAI’s configuration for this challenge sets `"enable_nanoda": false`; we run it regardless | pass | exit 0, 26 s. [ExtendedRiemannHypothesis.nanoda.log](https://math.mit.edu/~drew/erh/logs/ExtendedRiemannHypothesis.nanoda.log) |
> | Lean default kernel (v4.36.0 `leanchecker --from-export`) | pass | exit 0, 4 min 31 s. [ExtendedRiemannHypothesis.lean-default.log](https://math.mit.edu/~drew/erh/logs/ExtendedRiemannHypothesis.lean-default.log) |
> | Lean paranoid kernel (`leanchecker-paranoid`) | pass | exit 0, 5 min 22 s. [ExtendedRiemannHypothesis.lean-paranoid.log](https://math.mit.edu/~drew/erh/logs/ExtendedRiemannHypothesis.lean-paranoid.log) |
> | lean4lean bundled with v4.36.0 on the export | cannot run | this lean4lean cannot read exports of Lean v4.34 (“unknown constant”); the per-module lean4lean replay above is the lean4lean check. [ExtendedRiemannHypothesis.lean4lean.log](https://math.mit.edu/~drew/erh/logs/ExtendedRiemannHypothesis.lean4lean.log) |
> | `lake comparator` (Lean v4.36.0) on the exports, with Lean paranoid, nanoda, con-leche and con-ron as external kernels, then Lean’s default kernel | pass | “Your solution is okay!” exit 0, 13 min 11 s. [ExtendedRiemannHypothesis.judge.log](https://math.mit.edu/~drew/erh/logs/ExtendedRiemannHypothesis.judge.log) [ExtendedRiemannHypothesis.comparator.json](https://math.mit.edu/~drew/erh/logs/ExtendedRiemannHypothesis.comparator.json) |

| 检查 | 结果 | 详情 |
| --- | --- | --- |
| con-leche `--olean --compare`：仅通过未经修改的 Mathlib 读取 challenge | 通过 | 762,016 个 challenge 声明，其中 3 个定理由 solution 证明（820,536 个 solution 声明）。[ExtendedRiemannHypothesis.olean-compare.log](https://math.mit.edu/~drew/erh/logs/ExtendedRiemannHypothesis.olean-compare.log) |
| challenge 和 solution 的导出文件 (lean4export v4.34.0) | 可用 | [ExtendedRiemannHypothesis.challenge.ndjson.zst](https://math.mit.edu/~drew/exports/erh/ExtendedRiemannHypothesis.challenge.ndjson.zst) (418 MB 未压缩，未压缩文件的 sha256 为 7e141a1019e1cc4b7795ef6fbacc72fc7f8e048656f8b524d2d2bab7c3bf37a1)；[ExtendedRiemannHypothesis.solution.ndjson.zst](https://math.mit.edu/~drew/exports/erh/ExtendedRiemannHypothesis.solution.ndjson.zst) (1,409 MB 未压缩，未压缩文件的 sha256 为 496f3f5c8d6c1e6eabbbbdccc66b1eeece90d519477a00db25fe74515adb46ea)。目标：[ExtendedRiemannHypothesis.targets.txt](https://math.mit.edu/~drew/erh/logs/ExtendedRiemannHypothesis.targets.txt) |
| con-leche `--compare` 对两个导出文件 | 通过 | exit 0，11 s。[ExtendedRiemannHypothesis.con-leche-compare.log](https://math.mit.edu/~drew/erh/logs/ExtendedRiemannHypothesis.con-leche-compare.log) |
| con-ron `--compare` 对两个导出文件 | 通过 | exit 0，14 s。[ExtendedRiemannHypothesis.con-ron-compare.log](https://math.mit.edu/~drew/erh/logs/ExtendedRiemannHypothesis.con-ron-compare.log) |
| 随 Lean v4.36.0 一起捆绑的 con-leche 对 solution 导出文件 | 通过 | exit 0，35 s。[ExtendedRiemannHypothesis.con-leche.log](https://math.mit.edu/~drew/erh/logs/ExtendedRiemannHypothesis.con-leche.log) |
| 捆绑版 con-ron 对 solution 导出文件 | 通过 | exit 0，1 min 45 s。[ExtendedRiemannHypothesis.con-ron.log](https://math.mit.edu/~drew/erh/logs/ExtendedRiemannHypothesis.con-ron.log) |
| 捆绑版 nanoda 对 solution 导出文件。OpenAI 对此 challenge 的配置设置为 `"enable_nanoda": false`；我们仍会运行该检查 | 通过 | exit 0，26 s。[ExtendedRiemannHypothesis.nanoda.log](https://math.mit.edu/~drew/erh/logs/ExtendedRiemannHypothesis.nanoda.log) |
| Lean 默认 kernel (v4.36.0 `leanchecker --from-export`) | 通过 | exit 0，4 min 31 s。[ExtendedRiemannHypothesis.lean-default.log](https://math.mit.edu/~drew/erh/logs/ExtendedRiemannHypothesis.lean-default.log) |
| Lean paranoid kernel (`leanchecker-paranoid`) | 通过 | exit 0，5 min 22 s。[ExtendedRiemannHypothesis.lean-paranoid.log](https://math.mit.edu/~drew/erh/logs/ExtendedRiemannHypothesis.lean-paranoid.log) |
| 随 v4.36.0 一起捆绑的 lean4lean 对导出文件 | 无法运行 | 此 lean4lean 无法读取 Lean v4.34 的导出文件（“unknown constant”）；上方的逐模块 lean4lean replay 即为 lean4lean 检查。[ExtendedRiemannHypothesis.lean4lean.log](https://math.mit.edu/~drew/erh/logs/ExtendedRiemannHypothesis.lean4lean.log) |
| `lake comparator` (Lean v4.36.0) 对导出文件，使用 Lean paranoid、nanoda、con-leche 和 con-ron 作为外部 kernel，然后使用 Lean 的默认 kernel | 通过 | “Your solution is okay!” exit 0，13 min 11 s。[ExtendedRiemannHypothesis.judge.log](https://math.mit.edu/~drew/erh/logs/ExtendedRiemannHypothesis.judge.log) [ExtendedRiemannHypothesis.comparator.json](https://math.mit.edu/~drew/erh/logs/ExtendedRiemannHypothesis.comparator.json) |

> ## HeckeArtin

## HeckeArtin

> Challenge file [`ComparatorChallenges/HeckeArtin.lean`](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/lean/ComparatorChallenges/HeckeArtin.lean) (statements, by OpenAI); solution module `OAI.NumberTheory.ExtendedRiemannHypothesis.Main`, which with its imports from the repository is 1,080 modules and 199,518 lines. The statements, as written in the challenge file (they use the definitions made earlier in that file; [full file as checked](https://math.mit.edu/~drew/erh/logs/HeckeArtin.lean)):

挑战文件 [`ComparatorChallenges/HeckeArtin.lean`](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/lean/ComparatorChallenges/HeckeArtin.lean)（命题陈述，由 OpenAI 提供）；解决方案模块 `OAI.NumberTheory.ExtendedRiemannHypothesis.Main`，它连同从该仓库导入的模块共计 1,080 个模块、199,518 行。挑战文件中写明的命题陈述（它们使用该文件前部所作的定义；[已检查的完整文件](https://math.mit.edu/~drew/erh/logs/HeckeArtin.lean)）：

> `OAI.NumberTheory.ExtendedRiemannHypothesis.exists_heckeLFunction`

`OAI.NumberTheory.ExtendedRiemannHypothesis.exists_heckeLFunction`

```
/-- After omitting any finite set of Euler factors, a finite-order Hecke L-function
is holomorphic in the open critical strip and its zeros there lie on the critical line. -/
theorem exists_heckeLFunction :
  ∀ (K : Type) [Field K] [NumberField K] (χ : HeckeCharacter K),
    ∃ D, HasHeckeEulerFactors χ D ∧ ∀ S, ∃ L, IsLFunction D S L ∧
      (∀ s : ℂ, 0 < s.re → s.re < 1 → AnalyticAt ℂ L s) ∧ RegularOffCriticalLine L
```

> `OAI.NumberTheory.ExtendedRiemannHypothesis.exists_artinLFunction`

`OAI.NumberTheory.ExtendedRiemannHypothesis.exists_artinLFunction`

```
/-- After omitting any finite set of Euler factors, the zeros and poles of an Artin
L-function in the open critical strip lie on the critical line. -/
theorem exists_artinLFunction :
  ∀ (K F : Type) [Field K] [Field F] [NumberField K] [NumberField F]
    [Algebra K F] [IsGalois K F]
    (V : Type) [AddCommGroup V] [Module ℂ V] [FiniteDimensional ℂ V]
    (ρ : Representation ℂ Gal(F/K) V),
    ∃ D, HasArtinEulerFactors ρ D ∧ ∀ S, ∃ L, IsLFunction D S L ∧
      RegularOffCriticalLine L
```
The whole challenge file, with the definitions the statements use (111 lines)
```
module

> public import Mathlib

public import Mathlib

> @[expose] public noncomputable section

@[expose] public noncomputable section

> namespace OAI.NumberTheory.ExtendedRiemannHypothesis

namespace OAI.NumberTheory.ExtendedRiemannHypothesis

> open NumberField IsDedekindDomain
> open scoped Classical

open NumberField IsDedekindDomain
open scoped Classical

> /-- Nonzero prime ideal of a number field. -/
> abbrev FinitePrime (K : Type) [Field K] [NumberField K] :=
>   HeightOneSpectrum (𝓞 K)

/-- 数域的非零素理想。 -/
abbrev FinitePrime (K : Type) [Field K] [NumberField K] :=
  HeightOneSpectrum (𝓞 K)

> variable {K : Type} [Field K] [NumberField K]

variable {K : Type} [Field K] [NumberField K]

> /-- A meromorphic continuation of the Euler product with denominators `D` and
> the factors in `S` omitted. -/
> structure IsLFunction (D : FinitePrime K → ℂ → ℂ) (S : Finset (FinitePrime K))
>     (L : ℂ → ℂ) : Prop where
>   nf : MeromorphicNFOn L Set.univ
>   euler (s : ℂ) (hs : 1 < s.re) :
>     HasProd (fun v => if v ∈ S then 1 else (D v s)⁻¹) (L s)
>   ne (s : ℂ) (hs : 1 < s.re) : L s ≠ 0

/-- Euler product 的亚纯延拓，其中分母为 `D`，且省略了 `S` 中的因子。 -/
structure IsLFunction (D : FinitePrime K → ℂ → ℂ) (S : Finset (FinitePrime K))
    (L : ℂ → ℂ) : Prop where
  nf : MeromorphicNFOn L Set.univ
  euler (s : ℂ) (hs : 1 < s.re) :
    HasProd (fun v => if v ∈ S then 1 else (D v s)⁻¹) (L s)
  ne (s : ℂ) (hs : 1 < s.re) : L s ≠ 0

> /-- No zero or pole in the open strip off the critical line. -/
> def RegularOffCriticalLine (L : ℂ → ℂ) : Prop :=
>   ∀ s : ℂ, 0 < s.re → s.re < 1 → s.re ≠ 1 / 2 → AnalyticAt ℂ L s ∧ L s ≠ 0

/-- 在临界线之外的开条带内没有零点或极点。 -/
def RegularOffCriticalLine (L : ℂ → ℂ) : Prop :=
  ∀ s : ℂ, 0 < s.re → s.re < 1 → s.re ≠ 1 / 2 → AnalyticAt ℂ L s ∧ L s ≠ 0

> /-! ## Hecke -/

/-! ## Hecke -/

> /-- The idèle group, units in the adèle ring. -/
> abbrev Ideles (K : Type) [Field K] [NumberField K] := (AdeleRing (𝓞 K) K)ˣ

/-- idèle 群，即 adèle 环的单位群。 -/
abbrev Ideles (K : Type) [Field K] [NumberField K] := (AdeleRing (𝓞 K) K)ˣ

> /-- A continuous finite-order character of the idèles, trivial on principal idèles. -/
> structure HeckeCharacter (K : Type) [Field K] [NumberField K] where
>   character : Ideles K →ₜ* ℂ
>   principal (x : Kˣ) : character (Units.map
>     (algebraMap K (AdeleRing (𝓞 K) K)).toMonoidHom x) = 1
>   finite_order : ∃ n : ℕ, 0 < n ∧ ∀ x, character x ^ n = 1

/-- 一个连续的有限阶 idèles 特征标，在主 idèles 上平凡。 -/
structure HeckeCharacter (K : Type) [Field K] [NumberField K] where
  character : Ideles K →ₜ* ℂ
  principal (x : Kˣ) : character (Units.map
    (algebraMap K (AdeleRing (𝓞 K) K)).toMonoidHom x) = 1
  finite_order : ∃ n : ℕ, 0 < n ∧ ∀ x, character x ^ n = 1

> /-- Include the multiplicative group of the local field into the idèles. -/
> def ideleSingle (v : FinitePrime K) : (v.adicCompletion K)ˣ →* Ideles K :=
>   Units.map {
>     toFun := fun x =>
>       (1, RestrictedProduct.mulSingle (HeightOneSpectrum.adicCompletionIntegers K) v x)
>     map_one' := Prod.ext rfl (RestrictedProduct.mulSingle_one _ v)
>     map_mul' := fun _ _ => Prod.ext (one_mul _).symm (RestrictedProduct.mulSingle_mul _ v _ _) }

/-- 将局部域的乘法群嵌入到 idèles 中。 -/
def ideleSingle (v : FinitePrime K) : (v.adicCompletion K)ˣ →* Ideles K :=
  Units.map {
    toFun := fun x =>
      (1, RestrictedProduct.mulSingle (HeightOneSpectrum.adicCompletionIntegers K) v x)
    map_one' := Prod.ext rfl (RestrictedProduct.mulSingle_one _ v)
    map_mul' := fun _ _ => Prod.ext (one_mul _).symm (RestrictedProduct.mulSingle_mul _ v _ _) }

> /-- Trivial on the local units. -/
> def IsUnramifiedAt (χ : HeckeCharacter K) (v : FinitePrime K) : Prop :=
>   ∀ x : (v.adicCompletion K)ˣ, Valued.v x.val = 1 → χ.character (ideleSingle v x) = 1

/-- 在局部单位上平凡。 -/
def IsUnramifiedAt (χ : HeckeCharacter K) (v : FinitePrime K) : Prop :=
  ∀ x : (v.adicCompletion K)ˣ, Valued.v x.val = 1 → χ.character (ideleSingle v x) = 1

> /-- The Euler denominator at each prime, for every choice of uniformizer. -/
> structure HasHeckeEulerFactors (χ : HeckeCharacter K) (D : FinitePrime K → ℂ → ℂ) : Prop where
>   exists_uniformizer (v : FinitePrime K) :
>     ∃ x : (v.adicCompletion K)ˣ, Valued.v x.val = WithZero.exp (-1 : ℤ)
>   formula (v : FinitePrime K) (x : (v.adicCompletion K)ˣ)
>     (h : Valued.v x.val = WithZero.exp (-1 : ℤ)) (s : ℂ) :
>     D v s = if IsUnramifiedAt χ v then
>       1 - χ.character (ideleSingle v x) * (v.asIdeal.absNorm : ℂ) ^ (-s) else 1

/-- 每个素数处的 Euler 分母，适用于每种 uniformizer 的选择。 -/
structure HasHeckeEulerFactors (χ : HeckeCharacter K) (D : FinitePrime K → ℂ → ℂ) : Prop where
  exists_uniformizer (v : FinitePrime K) :
    ∃ x : (v.adicCompletion K)ˣ, Valued.v x.val = WithZero.exp (-1 : ℤ)
  formula (v : FinitePrime K) (x : (v.adicCompletion K)ˣ)
    (h : Valued.v x.val = WithZero.exp (-1 : ℤ)) (s : ℂ) :
    D v s = if IsUnramifiedAt χ v then
      1 - χ.character (ideleSingle v x) * (v.asIdeal.absNorm : ℂ) ^ (-s) else 1

> /-- After omitting any finite set of Euler factors, a finite-order Hecke L-function
> is holomorphic in the open critical strip and its zeros there lie on the critical line. -/
> theorem exists_heckeLFunction :
>   ∀ (K : Type) [Field K] [NumberField K] (χ : HeckeCharacter K),
>     ∃ D, HasHeckeEulerFactors χ D ∧ ∀ S, ∃ L, IsLFunction D S L ∧
>       (∀ s : ℂ, 0 < s.re → s.re < 1 → AnalyticAt ℂ L s) ∧ RegularOffCriticalLine L := by
>   sorry

/-- 在省略任意有限集合的 Euler factors 之后，有限阶的 Hecke L-function 在开临界条带内是全纯的，且其在该区域内的零点都位于临界线上。 -/
theorem exists_heckeLFunction :
  ∀ (K : Type) [Field K] [NumberField K] (χ : HeckeCharacter K),
    ∃ D, HasHeckeEulerFactors χ D ∧ ∀ S, ∃ L, IsLFunction D S L ∧
      (∀ s : ℂ, 0 < s.re → s.re < 1 → AnalyticAt ℂ L s) ∧ RegularOffCriticalLine L := by
  sorry

> /-! ## Artin -/

/-! ## Artin -/

> section

章节

> variable {F : Type} [Field F] [NumberField F] [Algebra K F]
> variable {V : Type} [AddCommGroup V] [Module ℂ V]

variable {F : Type} [Field F] [NumberField F] [Algebra K F]
variable {V : Type} [AddCommGroup V] [Module ℂ V]

> /-- Invariants of the inertia subgroup. -/
> def inertiaInvariants (ρ : Representation ℂ Gal(F/K) V)
>     (w : FinitePrime F) : Submodule ℂ V :=
>   Representation.invariants (ρ.comp (w.asIdeal.inertia Gal(F/K)).subtype)

/-- 惯性子群的不变量。 -/
def inertiaInvariants (ρ : Representation ℂ Gal(F/K) V)
    (w : FinitePrime F) : Submodule ℂ V :=
  Representation.invariants (ρ.comp (w.asIdeal.inertia Gal(F/K)).subtype)

> variable [IsGalois K F]

variable [IsGalois K F]

> /-- Euler denominators on inertia invariants, for every choice of prime and
> arithmetic Frobenius. -/
> structure HasArtinEulerFactors (ρ : Representation ℂ Gal(F/K) V) (D : FinitePrime K → ℂ → ℂ) :
>     Prop where
>   exists_prime (v : FinitePrime K) : ∃ w : FinitePrime F, w.asIdeal.LiesOver v.asIdeal
>   exists_frobenius (w : FinitePrime F) : ∃ g : Gal(F/K), IsArithFrobAt (𝓞 K) g w.asIdeal
>   formula (v : FinitePrime K) (w : FinitePrime F) (hw : w.asIdeal.LiesOver v.asIdeal)
>     (g : Gal(F/K)) (hg : IsArithFrobAt (𝓞 K) g w.asIdeal) :
>     ∃ h : ∀ x ∈ inertiaInvariants ρ w, ρ g x ∈ inertiaInvariants ρ w, ∀ s : ℂ,
>       D v s = LinearMap.det
>         (1 - ((v.asIdeal.absNorm : ℂ) ^ (-s)) • (ρ g).restrict h)

/-- 惯性不变量上的 Euler 分母，适用于每一种素数和算术 Frobenius 的选择。 -/
structure HasArtinEulerFactors (ρ : Representation ℂ Gal(F/K) V) (D : FinitePrime K → ℂ → ℂ) :
    Prop where
  exists_prime (v : FinitePrime K) : ∃ w : FinitePrime F, w.asIdeal.LiesOver v.asIdeal
  exists_frobenius (w : FinitePrime F) : ∃ g : Gal(F/K), IsArithFrobAt (𝓞 K) g w.asIdeal
  formula (v : FinitePrime K) (w : FinitePrime F) (hw : w.asIdeal.LiesOver v.asIdeal)
    (g : Gal(F/K)) (hg : IsArithFrobAt (𝓞 K) g w.asIdeal) :
    ∃ h : ∀ x ∈ inertiaInvariants ρ w, ρ g x ∈ inertiaInvariants ρ w, ∀ s : ℂ,
      D v s = LinearMap.det
        (1 - ((v.asIdeal.absNorm : ℂ) ^ (-s)) • (ρ g).restrict h)

> end

结束

> /-- After omitting any finite set of Euler factors, the zeros and poles of an Artin
> L-function in the open critical strip lie on the critical line. -/
> theorem exists_artinLFunction :
>   ∀ (K F : Type) [Field K] [Field F] [NumberField K] [NumberField F]
>     [Algebra K F] [IsGalois K F]
>     (V : Type) [AddCommGroup V] [Module ℂ V] [FiniteDimensional ℂ V]
>     (ρ : Representation ℂ Gal(F/K) V),
>     ∃ D, HasArtinEulerFactors ρ D ∧ ∀ S, ∃ L, IsLFunction D S L ∧
>       RegularOffCriticalLine L := by
>   sorry

/-- 在去掉任意有限个 Euler 因子之后，Artin L 函数在开临界条带中的零点与极点均位于临界线上。 -/
theorem exists_artinLFunction :
  ∀ (K F : Type) [Field K] [Field F] [NumberField K] [NumberField F]
    [Algebra K F] [IsGalois K F]
    (V : Type) [AddCommGroup V] [Module ℂ V] [FiniteDimensional ℂ V]
    (ρ : Representation ℂ Gal(F/K) V),
    ∃ D, HasArtinEulerFactors ρ D ∧ ∀ S, ∃ L, IsLFunction D S L ∧
      RegularOffCriticalLine L := by
  sorry

> end OAI.NumberTheory.ExtendedRiemannHypothesis
> ```

end OAI.NumberTheory.ExtendedRiemannHypothesis

> | Check | Result | Details |
> | --- | --- | --- |
> | con-leche `--olean --compare`: challenge read through the pristine Mathlib only | pass | 762,057 challenge declarations, 2 theorems justified by the solution (820,519 solution declarations). [HeckeArtin.olean-compare.log](https://math.mit.edu/~drew/erh/logs/HeckeArtin.olean-compare.log) |
> | Exports (lean4export v4.34.0) of the challenge and the solution | available | [HeckeArtin.challenge.ndjson.zst](https://math.mit.edu/~drew/exports/erh/HeckeArtin.challenge.ndjson.zst) (249 MB uncompressed, sha256 of the uncompressed file 52924ab6c066176a213945f69f3f2f090e736ac4e3004b888b004ea34a29242a); [HeckeArtin.solution.ndjson.zst](https://math.mit.edu/~drew/exports/erh/HeckeArtin.solution.ndjson.zst) (1,367 MB uncompressed, sha256 of the uncompressed file 65330f4a561f611b2ae694fea647bb7bf1b84dab7fa06468d1b3395bf4acb100). Targets: [HeckeArtin.targets.txt](https://math.mit.edu/~drew/erh/logs/HeckeArtin.targets.txt) |
> | con-leche `--compare` on the two exports | pass | exit 0, 9 s. [HeckeArtin.con-leche-compare.log](https://math.mit.edu/~drew/erh/logs/HeckeArtin.con-leche-compare.log) |
> | con-ron `--compare` on the two exports | pass | exit 0, 12 s. [HeckeArtin.con-ron-compare.log](https://math.mit.edu/~drew/erh/logs/HeckeArtin.con-ron-compare.log) |
> | con-leche (bundled with Lean v4.36.0) on the solution export | pass | exit 0, 34 s. [HeckeArtin.con-leche.log](https://math.mit.edu/~drew/erh/logs/HeckeArtin.con-leche.log) |
> | con-ron (bundled) on the solution export | pass | exit 0, 1 min 49 s. [HeckeArtin.con-ron.log](https://math.mit.edu/~drew/erh/logs/HeckeArtin.con-ron.log) |
> | nanoda (bundled) on the solution export. OpenAI’s configuration for this challenge sets `"enable_nanoda": false`; we run it regardless | pass | exit 0, 24 s. [HeckeArtin.nanoda.log](https://math.mit.edu/~drew/erh/logs/HeckeArtin.nanoda.log) |
> | Lean default kernel (v4.36.0 `leanchecker --from-export`) | pass | exit 0, 4 min 23 s. [HeckeArtin.lean-default.log](https://math.mit.edu/~drew/erh/logs/HeckeArtin.lean-default.log) |
> | Lean paranoid kernel (`leanchecker-paranoid`) | pass | exit 0, 5 min 8 s. [HeckeArtin.lean-paranoid.log](https://math.mit.edu/~drew/erh/logs/HeckeArtin.lean-paranoid.log) |
> | lean4lean bundled with v4.36.0 on the export | cannot run | this lean4lean cannot read exports of Lean v4.34 (“unknown constant”); the per-module lean4lean replay above is the lean4lean check. [HeckeArtin.lean4lean.log](https://math.mit.edu/~drew/erh/logs/HeckeArtin.lean4lean.log) |
> | `lake comparator` (Lean v4.36.0) on the exports, with Lean paranoid, nanoda, con-leche and con-ron as external kernels, then Lean’s default kernel | pass | “Your solution is okay!” exit 0, 12 min 39 s. [HeckeArtin.judge.log](https://math.mit.edu/~drew/erh/logs/HeckeArtin.judge.log) [HeckeArtin.comparator.json](https://math.mit.edu/~drew/erh/logs/HeckeArtin.comparator.json) |

| 检查 | 结果 | 详情 |
| --- | --- | --- |
| con-leche `--olean --compare`：仅通过原始 Mathlib 读取 challenge | 通过 | 762,057 个 challenge 声明，由 solution 证明的 2 个定理（820,519 个 solution 声明）。[HeckeArtin.olean-compare.log](https://math.mit.edu/~drew/erh/logs/HeckeArtin.olean-compare.log) |
| challenge 和 solution 的导出文件（lean4export v4.34.0） | 已提供 | [HeckeArtin.challenge.ndjson.zst](https://math.mit.edu/~drew/exports/erh/HeckeArtin.challenge.ndjson.zst)（249 MB 未压缩，解压后文件的 sha256 为 52924ab6c066176a213945f69f3f2f090e736ac4e3004b888b004ea34a29242a）；[HeckeArtin.solution.ndjson.zst](https://math.mit.edu/~drew/exports/erh/HeckeArtin.solution.ndjson.zst)（1,367 MB 未压缩，解压后文件的 sha256 为 65330f4a561f611b2ae694fea647bb7bf1b84dab7fa06468d1b3395bf4acb100）。目标：[HeckeArtin.targets.txt](https://math.mit.edu/~drew/erh/logs/HeckeArtin.targets.txt) |
| 两个导出文件上的 con-leche `--compare` | 通过 | exit 0，9 s。[HeckeArtin.con-leche-compare.log](https://math.mit.edu/~drew/erh/logs/HeckeArtin.con-leche-compare.log) |
| 两个导出文件上的 con-ron `--compare` | 通过 | exit 0，12 s。[HeckeArtin.con-ron-compare.log](https://math.mit.edu/~drew/erh/logs/HeckeArtin.con-ron-compare.log) |
| solution 导出文件上的 con-leche（随 Lean v4.36.0 一同提供） | 通过 | exit 0，34 s。[HeckeArtin.con-leche.log](https://math.mit.edu/~drew/erh/logs/HeckeArtin.con-leche.log) |
| solution 导出文件上的 con-ron（随附版本） | 通过 | exit 0，1 min 49 s。[HeckeArtin.con-ron.log](https://math.mit.edu/~drew/erh/logs/HeckeArtin.con-ron.log) |
| solution 导出文件上的 nanoda（随附版本）。OpenAI 针对此 challenge 的配置设置为 `"enable_nanoda": false`；我们仍运行该检查 | 通过 | exit 0，24 s。[HeckeArtin.nanoda.log](https://math.mit.edu/~drew/erh/logs/HeckeArtin.nanoda.log) |
| Lean 默认 kernel（v4.36.0 `leanchecker --from-export`） | 通过 | exit 0，4 min 23 s。[HeckeArtin.lean-default.log](https://math.mit.edu/~drew/erh/logs/HeckeArtin.lean-default.log) |
| Lean paranoid kernel（`leanchecker-paranoid`） | 通过 | exit 0，5 min 8 s。[HeckeArtin.lean-paranoid.log](https://math.mit.edu/~drew/erh/logs/HeckeArtin.lean-paranoid.log) |
| 导出文件上的 lean4lean（随 Lean v4.36.0 一同提供） | 无法运行 | 该 lean4lean 无法读取 Lean v4.34 的导出文件（“unknown constant”）；上文的按模块 lean4lean 重放即为 lean4lean 检查。[HeckeArtin.lean4lean.log](https://math.mit.edu/~drew/erh/logs/HeckeArtin.lean4lean.log) |
| 导出文件上的 `lake comparator`（Lean v4.36.0），外部 kernel 使用 Lean paranoid、nanoda、con-leche 和 con-ron，最后使用 Lean 默认 kernel | 通过 | “Your solution is okay!” exit 0，12 min 39 s。[HeckeArtin.judge.log](https://math.mit.edu/~drew/erh/logs/HeckeArtin.judge.log) [HeckeArtin.comparator.json](https://math.mit.edu/~drew/erh/logs/HeckeArtin.comparator.json) |
