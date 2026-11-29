# Software Foundations 练习

2022 年春自学 [Software Foundations](https://softwarefoundations.cis.upenn.edu/)（Benjamin C. Pierce 等著）时的 Coq 练习解答。

> 本仓库已归档，仅作存档，不再更新。

## 分支

两卷书分别放在两个独立分支里（互不共享历史）：

| 分支 | 内容 | 时间 |
| --- | --- | --- |
| [`LogicalFoundations`](https://github.com/yousiki/SoftwareFoundations/tree/LogicalFoundations)（默认） | 第 1 卷 *Logical Foundations*：Basics 到 Imp、ImpParser、ImpCEvalFun、Extraction、Auto | 2022-02 至 2022-04 |
| [`ProgrammingLanguageFoundations`](https://github.com/yousiki/SoftwareFoundations/tree/ProgrammingLanguageFoundations) | 第 2 卷 *Programming Language Foundations*：Equiv、Hoare、Smallstep、Types、Stlc、StlcProp 等 | 2022-04 至 2022-06 |

每个分支都是该卷官方发布包的原样目录结构（`.v` 源文件、`.html` 阅读版、`*Test.v` 自动检查脚本、`Makefile`），我在 `.v` 文件里完成了练习。

## 编译与检查

需要安装 [Coq](https://coq.inria.fr/)，版本以该卷 `Preface.v` 中的要求为准。在分支根目录运行：

```bash
make            # 编译所有章节
coqc -Q . LF BasicsTest.v   # 检查某一章的练习（第 2 卷用 -Q . PLF）
```

## 版权

教材正文、`.html` 文件和测试脚本的版权归 Software Foundations 原作者，按其 [LICENSE](LICENSE)（MIT）分发；原版 README 见 [`README`](README)。

原作者希望大家不要公开练习答案，以免影响使用这套书教学的课程。如果你正在用这本书上课，请先自己完成练习。
