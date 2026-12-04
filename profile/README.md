# SARU Motorsport Technologies (SARU MT)

A SARU é uma empresa de tecnologia para motorsport. Liga telemetria real, simulação de dinâmica veicular e decisão de engenharia de pista com rastro de origem.

## Repositórios ativos

| Repositório | Papel |
|---|---|
| [`saru-box`](https://github.com/saru-mtr/saru-box) | o produto: central web com o Analyzer (piloto e engenheiro), gateway local para os dataloggers e workers de cálculo. Fonte oficial do produto e da documentação de desenvolvimento |
| [`saru-sim`](https://github.com/saru-mtr/saru-sim) | laboratório de simulação (veículo, pneu, piloto, otimização), em transição: os modelos passam a ser portados e validados no `saru-box` |
| [`saru-simulador`](https://github.com/saru-mtr/saru-simulador) | origem dos motores QSS e 14-DOF e do replay de bancada; encerra quando o porte terminar |
| [`saru-empresa`](https://github.com/saru-mtr/saru-empresa) | negócio, regras de marca em texto, origem dos requisitos e evidências da empresa |
| [`saru-telemetria`](https://github.com/saru-mtr/saru-telemetria) | catálogo e manifestos do acervo de telemetria, sem arquivo bruto |
| [`saru-hardware`](https://github.com/saru-mtr/saru-hardware) | datalogger próprio (NV-Logger) e ferramentas de bancada |
| [`saru-oas`](https://github.com/saru-mtr/saru-oas) | jogo e simulador veicular em Godot, fora do produto |

## Arquivados

Ficam só para leitura: `saru-harness` (os agentes passaram para o `saru-box`), `saru-plataforma`, `saru-app`, `saru-docs`, `SARU`, `saru-KB`, `saru-research`, `saru-physics-py`, `saru-physics-jl`, `saru-poc-trackday`, `saru-telemetry-gt7`, `dados_telemetria` e `tudo_junto`.
Peça útil deles volta uma por vez, com a origem registrada, nunca em bloco.

## Como trabalhamos

- Cada repositório tem as próprias regras no `AGENTS.md`, que valem para pessoas e agentes.
- No `saru-box`, a mudança entra na `develop` por PR pequeno, ligado a uma issue e revisado pelo mantenedor técnico, com merge por rebase. A `main` só recebe a promoção da `develop`, e a produção sai dela.
- Commits no padrão Conventional Commits, em português, com assunto de até 72 caracteres.
- Telemetria bruta e dado com nome de piloto nunca entram no git.
- Número de física só vale com medição; sem ela, fica marcado como estimativa.

## Por onde começar

Leia o README e o `AGENTS.md` do repositório antes de abrir issue ou pull request.
O [`CONTRIBUTING.md`](https://github.com/saru-mtr/.github/blob/main/CONTRIBUTING.md) da organização vale só onde o repositório não tiver regras próprias.
