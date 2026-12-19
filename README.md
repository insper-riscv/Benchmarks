# Benchmarks

🌐 [Português](README.md) · [English](README.en.md)

Medição de desempenho do processador Insper RISC-V em simulação de RTL. A primeira suíte é o [Embench IoT](https://github.com/embench/embench-iot), com os 19 programas compilados para cada perfil do núcleo e executados no topo de simulação modular.

## 1. Começar

O submódulo `Platform` traz o núcleo, as memórias, os periféricos e as plataformas de teste. As ferramentas vêm da imagem `ghcr.io/insper-riscv/ci-elf`, a da integração contínua.

```bash
git clone --recurse-submodules https://github.com/insper-riscv/Benchmarks.git
cd Benchmarks
git clone https://github.com/embench/embench-iot.git ../embench-iot
git -C ../embench-iot checkout 09c2ed8c3b7008c95d08b038de4a3f6dc103ed70
python -m embench.run --upstream ../embench-iot --output build/eb --profile rv32imc --program crc32
```

## 2. Perfis

| Perfil | Onde é definido | O que mede |
| :--- | :--- | :--- |
| `rv32*` do núcleo | `Platform/Core/profiles/` | As combinações explícitas do Core |
| `rv32imc` | `profiles/` | Comprimidas (`C`) |
| `rv32im_zce` | `profiles/` | `Zce` (`Zca`, `Zcb`, `Zcmp` e `Zcmt`) |
| `rv32imb` | `profiles/` | Manipulação de bits (`B`) |
| `mc100-32` | `profiles/` | Perfil `MC100-32`, com PMP de 16 entradas |
| `mc200-32` | `profiles/` | Perfil `MC200-32` |
| `rv32emc` | `profiles/` | Base `RV32E` com `M` e `C` |

As bibliotecas C que a imagem não traz para uma ISA são geradas pelo `riscv-tools build-libs` na primeira execução.

## 3. Documentação

| Assunto | Onde ler |
| :--- | :--- |
| Método, métricas e limites | [embench/README.md](embench/README.md) |
| Automação no GitHub Actions | [embench/AUTOMATION.md](embench/AUTOMATION.md) |
| Medição em placa e evidências | [embench/HARDWARE.md](embench/HARDWARE.md) |
| Como contribuir | [CONTRIBUTING.md](CONTRIBUTING.md) |
| Autores e citação | [AUTHORS.md](AUTHORS.md) e [CITATION.cff](CITATION.cff) |

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](LICENSE).
