---
type: Status Report
title: "Próximos passos"
description: "Estado atual do projeto e o que falta fazer. Ponto de partida de cada nova sessão."
tags: [status, proximos-passos, refatoracao, duckdb, dwca]
status: stable
timestamp: 2026-12-19T00:00:00Z
---

# Próximos passos

Atualizado em 2026-12-19.

**Situação:** o projeto será refatorado. O plano está aprovado em [refatoracao.md](refatoracao.md). Nada foi implementado ainda.

## Decisões da refatoração

Fechadas com o autor em 2026-12-11 e 2026-12-19. O plano completo está em [refatoracao.md](refatoracao.md), as decisões difíceis de reverter em [adr/](adr/) e os termos em [GLOSSARY.md](../GLOSSARY.md).

- MongoDB e NER saem do projeto.
- Tudo em Go, com DuckDB como único banco. O agrupamento é recalculado a cada execução; as ocorrências só são recarregadas quando a fonte muda.
- A ingestão do [BiodiversidadeDB](https://github.com/edalcin/BiodiversidadeDB) (local: `S:\git\BiodiversidadeDB`) é trazida para este repositório, com correções.
- Agrupamento por regras sobre sobrenome, iniciais e prenome.
- Regras, decisões de revisão e amostra de referência ficam no Git.

Não há decisões em aberto que impeçam o início.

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

1. Ler [refatoracao.md](refatoracao.md) e conferir se as versões citadas ainda são atuais.
2. Começar pela etapa 1: tag Git, remoção do código Python e dos documentos obsoletos, início do projeto Go e do CI.
3. Seguir as etapas na ordem. As regras de agrupamento são validadas com uma amostra real antes da carga completa.

## Pendência em outro projeto

No BiodiversidadeDB, 10 tags se repetem em servidores diferentes (20 fontes). Pela leitura do código, ao carregar uma delas a limpeza apaga os registros da outra. Falta confirmar no banco e corrigir lá.
