# Guia de Contribuição

🌐 [Português](CONTRIBUTING.md) · [English](CONTRIBUTING.en.md)

Este documento reúne o que é específico do repositório `Benchmarks`. As regras de codificação e de documentação são as da organização, na pasta [contributing](https://github.com/insper-riscv/.github/tree/main/contributing/pt-br) do repositório `insper-riscv/.github`.

## 1. Regras Específicas

| Regra | Especificação |
| :--- | :--- |
| Perfis | Um perfil do Core fica no `Core`; um perfil só desta suíte fica em `profiles/`, no mesmo formato |
| Plataformas | As plataformas são as de `Platform/src/test/`; nenhuma é copiada para este repositório |
| Programas | O código do Embench não é modificado; a suíte fixa o commit em `embench/suite.yaml` |
| Submódulo | Uma mudança no hardware é um pull request no repositório dele; aqui só muda o ponteiro do `Platform` |

## 2. Verificação Antes do Pull Request

```bash
git submodule update --init --recursive
uv run python -m unittest embench.test_reporting embench.test_score embench.test_workflow_policy embench.test_platform
riscv-tools --root . check-paths --manifest paths.yaml
riscv-tools --root . check-guides --lang markdown
riscv-tools --root . check-tree --kind tests
riscv-tools --root . check-names
```

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](LICENSE).
