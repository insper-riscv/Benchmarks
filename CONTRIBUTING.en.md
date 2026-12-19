# Contribution Guide

🌐 [Português](CONTRIBUTING.md) · [English](CONTRIBUTING.en.md)

This document gathers what is specific to the `Benchmarks` repository. The coding and documentation rules are those of the organization, in the [contributing](https://github.com/insper-riscv/.github/tree/main/contributing/en) folder of the `insper-riscv/.github` repository.

## 1. Specific Rules

| Rule | Specification |
| :--- | :--- |
| Profiles | A profile of the Core lives in `Core`; a profile of this suite only lives in `profiles/`, in the same format |
| Platforms | The platforms are those of `Platform/src/test/`; none is copied into this repository |
| Programs | The Embench code is not modified; the suite pins the commit in `embench/suite.yaml` |
| Submodule | A hardware change is a pull request in its repository; only the `Platform` pointer changes here |

## 2. Checks Before the Pull Request

```bash
git submodule update --init --recursive
uv run python -m unittest embench.test_reporting embench.test_score embench.test_workflow_policy embench.test_platform
riscv-tools --root . check-paths --manifest paths.yaml
riscv-tools --root . check-guides --lang markdown
riscv-tools --root . check-tree --kind tests
riscv-tools --root . check-names
```

---

Copyright 2026 Insper. Licensed under the [Apache License, Version 2.0](LICENSE).
