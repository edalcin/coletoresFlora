---
type: Design Document
title: "Plano da refatoração"
description: "Arquitetura, opções avaliadas, etapas e riscos da reescrita em Go com DuckDB."
tags: [refatoracao, arquitetura, go, duckdb, dwca, agrupamento]
status: approved
timestamp: 2026-12-19T00:00:00Z
---

# Plano da refatoração

Plano aprovado pelo autor em 2026-12-19. **Nada foi implementado.** Os termos do domínio estão no [GLOSSARY.md](../GLOSSARY.md).

## Objetivo

Reunir as grafias dos nomes de coletores de plantas em agrupamentos com nome canônico, índice de confiança e contagem de espécimes. O resultado não afirma qual pessoa real cada agrupamento representa. Um catálogo de pessoas é evolução possível, fora deste plano.

## Decisões

| Tema | Decisão | Registro |
|---|---|---|
| Método | Regras sobre sobrenome, iniciais e prenome. Na dúvida, separar ou marcar como ambígua | [ADR 0001](adr/0001-agrupamento-por-regras-estruturadas.md) |
| Linguagem | Só Go, um executável | [ADR 0002](adr/0002-go-como-linguagem-unica.md) |
| Banco | Só DuckDB, refeito a partir das fontes e dos arquivos do Git | [ADR 0003](adr/0003-banco-descartavel-decisoes-no-git.md) |
| Textos não resolvidos | Sem NER. Fila de revisão ordenada por número de ocorrências | este documento |
| Fontes | 505 das 783 de ocorrências, com filtro pelo reino de cada registro | este documento |
| Contagem | Por espécime, com o total bruto ao lado | este documento |
| Validação | Amostra de referência com cerca de 300 pares rotulados pelo autor | este documento |
| Execução | Local. O CI testa e publica executáveis. Sem Docker na primeira versão | este documento |
| Código antigo | Tag Git e remoção no início da implementação | este documento |
| Identificador | Registro versionado, ativado após a primeira versão validada | este documento |

Não usar Docker é exceção consciente à diretriz global: a ferramenta tem uso ocasional e trabalha com arquivos editados no repositório. Reavaliar se houver execução agendada ou serviço de consulta.

## Arquitetura

### Contexto (C4, nível 1)

```mermaid
C4Context
    title Contexto
    Person(autor, "Autor", "Revisa grafias e ajusta regras")
    System(coletores, "Coletores da Flora", "Agrupa grafias de nomes de coletores")
    System_Ext(ipt, "Servidores IPT", "SiBBr, JBRJ e CRIA: publicam Darwin Core Archives")
    System_Ext(git, "Repositório Git", "Regras, decisões e amostra de referência")
    Rel(autor, coletores, "Executa")
    Rel(autor, git, "Edita e versiona")
    Rel(coletores, ipt, "Baixa arquivos", "HTTP")
    Rel(coletores, git, "Lê e atualiza")
```

### Contêineres (C4, nível 2)

```mermaid
flowchart LR
    ipt["Servidores IPT<br/>[sistema externo]"]
    autor(["Autor<br/>[pessoa]"])
    subgraph s["Coletores da Flora"]
        cli["Executável<br/>[Go]<br/>ingestão, análise,<br/>exportação e avaliação"]
        cache[("Cache<br/>[ZIP em disco]")]
        db[("Banco<br/>[DuckDB]<br/>recalculável")]
        saida["Relatórios<br/>[CSV]<br/>agrupamentos, fila de<br/>revisão, exclusões"]
        arq["Arquivos versionados<br/>[CSV/YAML no Git]<br/>fontes, regras, decisões,<br/>amostra, identificadores"]
    end
    autor -->|executa| cli
    autor -->|edita| arq
    cli -->|GET condicional| ipt
    cli <-->|grava e lê| cache
    cli <-->|SQL| db
    cli -->|gera| saida
    arq <-->|lê regras; atualiza identificadores| cli
    saida -->|revisão| autor
```

### Fluxo

```mermaid
flowchart TD
    A[Baixar fontes que mudaram] --> B[Gravar ocorrências de plantas]
    B --> C[Extrair textos distintos de recordedBy]
    C --> D[Classificar]
    D -->|conjunto de pessoas| E[Separar nomes]
    D -->|pessoa| F[Extrair sobrenome, iniciais e prenome]
    E --> F
    D -->|grupo ou instituição| G[Normalizar]
    D -->|não resolvido| H[Fila de revisão]
    F --> I[Comparar dentro do mesmo sobrenome]
    I --> J[Aplicar decisões humanas]
    G --> J
    J --> K[Contar espécimes e exportar CSV]
    K --> L[Revisão do autor]
    H --> L
    L -->|regras e decisões no Git| D
```

## Ingestão

Trazer do BiodiversidadeDB só a parte de ocorrências (`internal/dwca` e partes de `internal/ingest` e `internal/duckstore`). Táxons e suas extensões ficam de fora.

### O que mudar no código trazido

Constatado pela leitura do código e por consultas aos servidores em 2026-12-19.

| Situação no BiodiversidadeDB | Mudança |
|---|---|
| A fonte é identificada só pela `tag`. Há 10 tags repetidas em servidores diferentes (20 fontes), como `ase` no CRIA e no JABOT | Identificar a fonte por URL base mais `tag` |
| Pela leitura do código, a limpeza após cada carga (`DeleteNotSeenOccurrence`) apaga os registros da outra fonte de mesma `tag` | Resolvido pela mudança anterior |
| O cache usa só a `tag` no nome do arquivo | Incluir o servidor no nome, requisito para downloads paralelos |
| A chave é só `occurrenceID`: o mesmo ID em duas fontes sobrescreve o registro | Chave por fonte mais `occurrenceID` |
| Registros sem `occurrenceID` são rejeitados | Aceitar, com chave derivada da fonte e da linha, e contar no relatório |
| A versão é comparada depois do download completo | `GET` com `If-Modified-Since` |
| Gravação por upsert em lotes | Substituir a fonte inteira em uma transação, com carga em massa |
| Driver `marcboeker/go-duckdb`, arquivado | `duckdb/duckdb-go` |

Os servidores do CRIA, do JBRJ (JABOT, REFLORA e JBRJ) e a instância principal do SiBBr responderam `304 Not Modified` em teste com uma ou poucas fontes de cada um.

**Paralelismo:** baixar de vários servidores ao mesmo tempo, com limite baixo por servidor. As 505 fontes estão em apenas três: SiBBr (282), JBRJ (153) e CRIA (70). A gravação no DuckDB continua em uma única conexão.

**Falhas:** uma fonte indisponível mantém os dados da última carga e aparece no relatório. Nunca tratar falha de download como fonte vazia.

### Seleção de plantas

1. Baixar as 209 fontes que citam `Plantae` e as 296 sem reino. Pular as 270 `Animalia` e as 8 `Fungi`.
2. Manter o registro cujo `kingdom` indica planta.
3. Registro sem `kingdom` entra só se a fonte citar apenas `Plantae`.
4. Listar em relatório, por fonte, o que foi excluído e os valores inesperados de `kingdom`.

### Colunas gravadas

Fonte, `occurrenceID`, `recordedBy`, `recordedByID`, `recordNumber`, `institutionCode`, `collectionCode`, `catalogNumber`, `kingdom`, `family`, `eventDate`, `year`, `country`, `stateProvince`, `municipality`.

A lista é proposta inicial. Datas devem manter o texto original quando não puderem ser convertidas.

## Agrupamento

1. Trabalhar sobre textos distintos de `recordedBy`, com suas contagens, não sobre milhões de registros.
2. Classificar e separar os nomes. Em `Silva, J. & R.C. Forzza`, a vírgula pertence ao nome; separar por vírgula exige regra própria.
3. Extrair sobrenome, partículas (`de`, `da`, `dos`), sufixos (`Filho`, `Júnior`, `Neto`), iniciais e prenome, preservando o texto original.
4. Comparar só nomes de mesmo sobrenome normalizado. Sobrenomes quase iguais exigem evidência mais forte nas demais partes.
5. Aplicar a compatibilidade:

| Par | Resultado |
|---|---|
| `Forzza, R.C.` e `R.C. Forzza` | Junta |
| `Forzza, R.C.` e `Rafaela C. Forzza` | Junta |
| `Silva, J.` e `Silva, M.` | Separa |
| `Silva, J.C.` e `Silva, J.M.` | Separa |
| `Silva, J.` com as duas anteriores presentes | Grafia ambígua |

6. Uma grafia só entra em um agrupamento se for compatível com todas as grafias dele. Grafias ambíguas não servem de ponte.
7. Reaplicar as decisões humanas e registrar, para cada grafia, a regra ou decisão que a colocou ali.

O índice de confiança deve derivar da regra aplicada. Antes da avaliação com a amostra, ele é ordem de prioridade para revisão, não probabilidade.

O [`dwc_agent`](https://github.com/bionomia/dwc_agent) (Ruby, MIT) separa nomes em `recordedBy`. Serve de fonte de regras e casos de teste, não de dependência.

### Contagem

- Conta uma vez o espécime com a mesma instituição, coleção e número de catálogo, com os três preenchidos. Sem algum deles, o registro conta por si.
- Duplicatas de herbário contam separadamente.
- O CSV traz espécimes e total bruto de registros.
- Antes de confiar na regra, medir em dados reais quanto os códigos de instituição e coleção variam entre JABOT, REFLORA e speciesLink.

## Arquivos versionados

| Arquivo | Conteúdo |
|---|---|
| Fontes | Lista de fontes IPT, copiada do BiodiversidadeDB |
| Regras | Padrões de classificação, separadores, partículas e sufixos |
| Decisões | Juntar, separar, fixar tipo ou nome canônico, sempre por grafia |
| Amostra de referência | Pares de grafias rotulados: mesmo coletor, diferente ou ambíguo |
| Identificadores | UUIDv7 de cada agrupamento, suas grafias, junções e divisões |

O arquivo de identificadores só passa a existir quando as regras forem aprovadas na amostra. Antes disso, o CSV traz identificadores marcados como provisórios.

## Validação

- Cerca de 300 pares reais: grafias frequentes, raras e casos difíceis escolhidos de propósito.
- Medir precisão (pares juntados corretamente) e cobertura (pares do mesmo coletor que foram juntados). A precisão tem prioridade.
- Definir os valores mínimos após a primeira medição, antes de ajustar as regras.
- Separar parte da amostra e não usá-la no ajuste, para detectar regras feitas sob medida.

## Desempenho

Nada foi medido na nova arquitetura. Os ganhos esperados vêm de processar textos distintos, comparar só dentro do mesmo sobrenome e evitar downloads repetidos.

Sobrenomes muito comuns, como Silva e Santos, formam os maiores blocos e devem ser medidos à parte. Registrar tempo de download, carga, agrupamento e exportação, além do pico de memória. Definir metas depois da etapa 2.

## Opções de stack avaliadas

Versões consultadas em 2026-12-19. Rever antes de implementar.

| Opção | Situação | Conclusão |
|---|---|---|
| DuckDB 2.0.1 | LTS, suporte até pelo menos outubro de 2027 | Adotar a linha 2.0 |
| `duckdb/duckdb-go` `v2.20001.0` | Driver oficial, usa DuckDB 2.0.1 | Adotar |
| Splink 5.0.0 | Python, probabilístico, aceita DuckDB | Não adotar; candidato para catálogo de pessoas |
| RapidFuzz 4.0.1 | Python, semelhança de texto | Não se aplica a Go |
| Polars 2.2.0 | DataFrames | Desnecessário com DuckDB |
| BERT (NER) | Python, pesado, sem medição de ganho neste projeto | Remover |
| LLM para textos não resolvidos | Opcional, com aprovação humana | Adiar; reavaliar se a fila for grande |
| Rust | Sem ingestão pronta | Não adotar |

Versões do DuckDB anteriores à 2.0 não leem arquivos criados pela 2.0. Isso afeta qualquer outro programa que abra o banco gerado, inclusive o BiodiversidadeDB enquanto usar o driver antigo.

## Etapas

As regras são testadas antes da carga completa, porque o agrupamento é o maior risco.

1. **Preparar:** criar a tag Git, aproveitar padrões e exemplos úteis, remover Python e documentos obsoletos, iniciar o projeto Go e o CI.
2. **Carga de amostra:** trazer a ingestão com as mudanças listadas e carregar poucas fontes de cada agregador. Medir variação dos nomes, campos vazios e registros republicados.
3. **Amostra de referência:** gerar os pares e rotulá-los com o autor.
4. **Agrupamento:** implementar classificação, separação e comparação, medindo contra a amostra.
5. **Saídas:** CSV de agrupamentos, fila de revisão e relatório de exclusões.
6. **Carga completa:** processar as 505 fontes, medir desempenho e revisar com o autor.
7. **Estabilizar:** ativar o registro de identificadores e publicar a primeira versão.

## Riscos

| Risco | Tratamento |
|---|---|
| Fontes indisponíveis: em 2026-12-19, recursos testados de `inpa` e `taxonline` (SiBBr) deram 404, e de `goeldi` e `mnrj` (SiBBr), 503 | Pode ser temporário. Verificar endereços na etapa 2; manter a última carga válida |
| Nome separado na vírgula errada | Casos próprios na amostra de referência |
| Mudança de sobrenome e apelidos | Arquivo de decisões |
| Códigos de instituição diferentes entre agregadores | Medir na etapa 2 antes de aplicar a contagem por espécime |
| Amostra pequena ou pouco representativa | Ampliar com os erros encontrados na revisão |
| Compilação com cgo no Windows e no CI | Validar na etapa 1 |

## Fontes

- [Anúncio do DuckDB 2.0.0 LTS](https://duckdb.org/2026/10/21/announcing-duckdb-200) e [do 2.0.1](https://duckdb.org/2026/11/20/announcing-duckdb-201)
- [duckdb/duckdb-go](https://github.com/duckdb/duckdb-go)
- [Splink](https://github.com/moj-analytical-services/splink)
- [dwc_agent](https://github.com/bionomia/dwc_agent)
- [Groom et al. 2022, sobre desambiguação de nomes em coleções](https://pmc.ncbi.nlm.nih.gov/articles/PMC9836581) (não lido na íntegra; consultado por resumo de busca)
- [BiodiversidadeDB](https://github.com/edalcin/BiodiversidadeDB)
