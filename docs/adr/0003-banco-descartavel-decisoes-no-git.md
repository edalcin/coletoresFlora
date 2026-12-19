---
type: ADR
title: "Banco descartável, trabalho humano no Git"
description: "Regras e decisões de revisão ficam em arquivos versionados; o DuckDB é sempre recalculável."
tags: [adr, duckdb, revisao]
status: accepted
timestamp: 2026-12-19T00:00:00Z
---

# Banco descartável, trabalho humano no Git

Regras e decisões pontuais de revisão (juntar, separar, fixar tipo, fixar nome canônico) ficam em arquivos versionados no Git. O DuckDB é um produto derivado: cada execução recalcula o agrupamento do zero e reaplica as decisões. Assim, a reimportação das ocorrências não apaga trabalho humano, e recomeçar não duplica contagens, defeito da versão anterior, que somava a cada execução.

## Opções consideradas

- **Decisões em tabela do DuckDB:** deixaria no banco trabalho humano insubstituível, dependente de backup e sem histórico legível.
- **Interface web de curadoria:** amplia o projeto. Pode vir depois, gravando nos mesmos arquivos.

## Consequências

- As decisões referenciam grafias, não identificadores internos do banco, que podem mudar a cada recálculo.
