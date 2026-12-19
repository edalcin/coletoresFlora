---
type: ADR
title: "Go como linguagem única"
description: "A ferramenta será reescrita em Go, com a ingestão trazida do BiodiversidadeDB."
tags: [adr, linguagem, go]
status: accepted
timestamp: 2026-12-19T00:00:00Z
---

# Go como linguagem única

A ferramenta será inteira em Go, com um único executável. A ingestão de Darwin Core Archives já existe em Go no BiodiversidadeDB, e o agrupamento em Python seria refeito de qualquer forma. Esta é uma exceção consciente à diretriz global de usar Rust em ferramentas stand-alone: contagens e junções pesadas ficam no DuckDB, então reescrever a ingestão em Rust custaria muito para pouco ganho.

## Opções consideradas

- **Python:** exigiria reescrever a ingestão e só seria necessário com Splink, descartado no [ADR 0001](0001-agrupamento-por-regras-estruturadas.md).
- **Go e Python:** reaproveita mais código, mas mantém duas linguagens e dois conjuntos de dependências.
- **Rust:** reescrita completa.

## Consequências

- O driver `marcboeker/go-duckdb`, usado no BiodiversidadeDB, está arquivado. O código trazido deve usar `duckdb/duckdb-go`.
- O driver do DuckDB usa cgo, o que exige um compilador C no build.
