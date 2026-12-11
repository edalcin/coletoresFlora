---
type: Status Report
title: "Próximos passos"
description: "Estado atual do projeto e o que falta fazer. Ponto de partida de cada nova sessão."
tags: [status, proximos-passos, refatoracao, duckdb, dwca]
status: stable
timestamp: 2026-12-11T00:00:00Z
---

# Próximos passos

Atualizado em 2026-12-11.

**Situação:** o projeto será refatorado. Nada foi implementado ainda. Esta sessão só documentou as mudanças.

## Decisões da refatoração

Definidas pelo autor em 2026-12-11. A lista não está fechada.

1. **MongoDB sai do projeto.**
2. **DuckDB passa a ser o único banco de dados.**
3. **Os dados de ocorrências virão pelo mesmo processo do projeto [BiodiversidadeDB](https://github.com/edalcin/BiodiversidadeDB)** (local: `S:\git\BiodiversidadeDB`).
4. **A ingestão será trazida para este repositório.** O projeto não dependerá do arquivo `.duckdb` gerado pelo BiodiversidadeDB.

## Como o BiodiversidadeDB obtém as ocorrências

Leitura do código em 2026-12-11. O processo é um binário Go, sequencial, com uma única conexão de escrita no DuckDB:

1. Lê `ipt_sources.csv` (colunas `tipo,nome,repositorio,kingdom,tag,url`): 785 fontes IPT, sendo 2 de `taxa` e 783 de `ocorrencias`.
2. Baixa o Darwin Core Archive (DwC-A) de cada fonte por HTTP e pula a fonte cuja versão não mudou.
3. Lê o DwC-A em streaming e harmoniza os registros para o Darwin Core.
4. Grava por upsert na tabela `occurrence` (chave `occurrenceID`) e remove os registros que sumiram da fonte.
5. Registra cada execução em `ingest_runs`.

Código de referência: `main.go`, `internal/dwca`, `internal/ingest` e `internal/duckstore`.

O nome do coletor está em `occurrence.recordedBy`, texto sem harmonização. A tabela também tem `kingdom`, `recordNumber`, `institutionCode`, `collectionCode` e `datasetID`.

### Pontos de atenção

- **Filtro de plantas:** em `ipt_sources.csv`, só 209 das 783 fontes de ocorrências citam `Plantae` e 296 estão sem `kingdom`. Filtrar apenas por essa coluna perderia fontes; avaliar o uso de `occurrence.kingdom`.
- **Registros duplicados entre herbários:** o BiodiversidadeDB não trata a duplicação entre JABOT, REFLORA e speciesLink. Isso infla a contagem de ocorrências por coletor.
- **Linguagem:** o BiodiversidadeDB é em Go e este projeto é em Python.

## Decisões em aberto

- Manter Python ou migrar para Go.
- Manter ou remover o NER (BERT).

## Estado do código atual

Diagnóstico de 2026-12-11, anterior à refatoração. `STATUS.md` declara "pronto para produção", mas isso não procede.

**Testes:** 57 passaram, 12 falharam e 14 foram pulados (sem MongoDB e sem carregar o modelo NER). Onze falhas vêm de testes que não acompanharam o campo obrigatório `sanitized_text`; a outra, em `test_canonicalization_schema.py`, não foi investigada.

Problemas que a refatoração deve resolver:

1. **O agrupamento erra nos dois sentidos** (limiar 0,70). Junta `Silva, J.` com `Silva, M.` (0,74) e separa `Forzza, R.C.` de `R.C. Forzza` (0,34) e de `Rafaela C. Forzza` (0,29). Mudar o limiar não resolve. Proposta: separar sobrenome e iniciais antes de comparar.
2. **O agrupamento não escala.** Cada nome novo é comparado com todas as entidades (`src/storage/local_db.py:211`). Com 1.400 entidades sintéticas e sem NER, caiu de 141 para 53 nomes/s; a meta é 213/s. Proposta: comparar apenas nomes de mesmo sobrenome e processar valores distintos de `recordedBy` com a respectiva contagem.
3. **O CSV nunca é gerado.** As funções de exportação existem, mas o CLI não as chama. A opção `--output` citada no README não existe.
4. **A instalação mínima não funciona.** `src/pipeline/ner_fallback.py:5` importa `torch` de forma obrigatória.
5. **Recomeçar do zero duplica contagens.** O CLI zera o progresso (`src/cli.py:48`), mas não o banco de entidades.

## Quando retomar

1. Fechar a lista de mudanças e as decisões em aberto com o autor, uma pergunta por vez.
2. Planejar e implementar a nova entrada de dados.
3. Refazer o agrupamento e validar com uma amostra real antes do processamento completo.
4. Atualizar a documentação que ainda descreve o MongoDB (`README.md`, `PRD.md`, `STATUS.md`, `QUICKSTART.md`, `CLAUDE.md` e `specs/`).
