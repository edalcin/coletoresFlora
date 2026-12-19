---
type: ADR
title: "Agrupamento por regras estruturadas, não por similaridade de texto nem modelo estatístico"
description: "O agrupamento de grafias compara sobrenome, iniciais e prenome por regras determinísticas."
tags: [adr, agrupamento]
status: accepted
timestamp: 2026-12-19T00:00:00Z
---

# Agrupamento por regras estruturadas, não por similaridade de texto nem modelo estatístico

O produto é um agrupamento de grafias, não um catálogo de pessoas reais. Cada nome será separado em sobrenome, iniciais e prenome, e só nomes de mesmo sobrenome (ou quase igual) serão comparados, pela compatibilidade das demais partes. O método anterior, com média de similaridades sobre o texto inteiro, errava nos dois sentidos: juntava `Silva, J.` com `Silva, M.` e separava `Forzza, R.C.` de `Rafaela C. Forzza`.

A compatibilidade não é transitiva: `Silva, J.` combina com `Silva, J.C.` e com `Silva, J.M.`, que não combinam entre si. Por isso, grafias ambíguas são marcadas como tal e nunca servem de ponte entre agrupamentos.

## Opções consideradas

- **Splink (modelo probabilístico):** rende mais com vários campos independentes, e aqui quase tudo vem de um só texto. Continua candidato caso o projeto evolua para um catálogo de pessoas, com data e local na decisão.
- **Embeddings ou LLM:** menos reproduzível e mais difícil de auditar, enquanto o PRD prevê regras documentadas e ajustadas por revisão humana.
