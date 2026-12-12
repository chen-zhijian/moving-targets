# Avoiding moving targets under coordinate projections of complex Hénon maps

**Zhijian Chen** · Research draft · Version 1 · 12 December 2026

[Read the paper](papers/paper_v1.pdf) · [LaTeX source](papers/src/main.tex) · [Personal website](https://chen-zhijian.github.io/#moving-targets)

For any complex Hénon map and any sequence of complex targets, there are orbits whose first coordinate stays uniformly separated from the corresponding target at every integer time. The set of such initial points has positive Hausdorff dimension in every nonempty relatively open subset of the support of the measure of maximal entropy.

This draft addresses Problem 5.30 in [*Some problems in complex variables*](https://github.com/chen-zhijian/scv-problem-list). The numbering follows the 10 December 2026 version. The arguments are offered for independent verification.

## Build the paper

Run the following command from the repository root with Python 3 and pdfLaTeX installed.

```sh
python verification/scripts/build.py
```

The script runs three LaTeX passes, checks the final log for unresolved references, and writes the compiled PDF to `build/main.pdf`. The [licensing notice](LICENSE-NOTICE.md) records the manuscript’s licensing status.
