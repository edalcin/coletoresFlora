# Sistema de Identificação e Canonicalização de Coletores de Plantas

[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

Sistema de processamento de linguagem natural (NLP) para identificar, classificar e canonicalizar nomes de coletores de plantas em registros de herbários digitais.

---

## 📋 Sumário

- [Sobre o Projeto](#-sobre-o-projeto)
- [O Problema](#-o-problema)
- [A Solução](#-a-solução)
- [Arquitetura Técnica](#-arquitetura-técnica)
- [Instalação](#-instalação)
- [Uso](#-uso)
- [Estrutura do Projeto](#-estrutura-do-projeto)
- [Desenvolvimento](#-desenvolvimento)
- [Roadmap](#-roadmap)
- [Licença](#-licença)

---

## 🌿 Sobre o Projeto

Este projeto foi desenvolvido para resolver um problema crítico na curadoria de coleções botânicas digitais: a inconsistência na representação de nomes de coletores de plantas.

Em bancos de dados de herbários, o mesmo coletor pode aparecer de diversas formas:
- "Forzza, R.C."
- "Forzza, R."
- "R.C. Forzza"
- "Rafaela C. Forzza"

Essas variações dificultam análises quantitativas, estudos de redes de colaboração e a identificação correta de contribuições científicas individuais.

### Contexto

Com aproximadamente **4.6 milhões de registros** de plantas (kingdom = "Plantae") em bases de dados MongoDB de herbários brasileiros, a padronização manual é inviável. Este sistema automatiza o processo através de um pipeline de NLP robusto e eficiente.

---

## 🎯 O Problema

### Desafios Identificados

1. **Múltiplas representações do mesmo coletor**
   - Variações de formatação: "Silva, J." vs "J. Silva"
   - Diferentes níveis de detalhe: "Santos, M." vs "Maria Santos"
   - Erros de digitação e inconsistências

2. **Classificação ambígua**
   - Nomes próprios individuais vs. grupos de pessoas
   - Instituições vs. equipes de pesquisa
   - Registros sem identificação ("?", "sem coletor")

3. **Volume e Performance**
   - Processar 4.6 milhões de registros
   - Tempo limitado: máximo 6 horas de processamento
   - Requisito: ≥213 registros/segundo

4. **Dados não estruturados**
   - Strings livres com múltiplos formatos
   - Separadores variados (";", "&", "et al.")
   - Mistura de idiomas e caracteres especiais

---

## 💡 A Solução

### Pipeline de Processamento em 4 Etapas

O sistema implementa um pipeline sequencial de transformação de dados:

```
Entrada: "Silva, J. & R.C. Forzza; Santos, M. et al."
    ↓
[1] CLASSIFICAÇÃO → "conjunto_pessoas" (confiança: 0.95)
    ↓
[2] ATOMIZAÇÃO → ["Silva, J.", "R.C. Forzza", "Santos, M."]
    ↓
[3] NORMALIZAÇÃO → Para cada nome individual
    ↓
[4] CANONICALIZAÇÃO → Agrupamento por similaridade
    ↓
Saída: Entidades canônicas com variações agrupadas
```

### 1. Classificação

Categoriza cada string em **5 tipos** usando reconhecimento de padrões e **IA (NER)**:

| Categoria | Descrição | Exemplo |
|-----------|-----------|---------|
| **Pessoa** | Nome próprio individual | "Silva, J.C.", "Maria Santos" |
| **Conjunto de Pessoas** | Múltiplos nomes para atomização | "Silva, J.; Santos, M." |
| **Grupo de Pessoas** | Denominação genérica sem nomes | "Equipe de pesquisa" |
| **Empresa/Instituição** | Acrônimos e códigos | "EMBRAPA", "USP", "INPA" |
| **Não Determinado** | Sem identificação | "?", "sem coletor" |

#### 🤖 AI Fallback - Named Entity Recognition com BERT (⏳ PLANEJADO)

**Status**: Feature futura (T024a-T024b) - não implementada na Fase 1

O sistema **será capaz de** utilizar **Inteligência Artificial com modelos transformers** para extração e classificação de alta precisão como fallback para casos de baixa confiança:

**Características planejadas**:

- **🎯 Modelo de IA**: [BERTimbau-NER](https://huggingface.co/marquesafonso/bertimbau-large-ner-selective) - BERT Large otimizado para NER em português brasileiro
- **📊 Precisão**: F1-score ~97% para entidades PESSOA (superando modelos base em ~1%)
- **🧹 Sanitização inteligente**: Remove códigos de coleção usando IA, preservando apenas nomes:
  - `"V.C. Vilela (67)"` → `"V.C. Vilela"`
  - `"M. Emmerich 1007"` → `"M. Emmerich"`
  - `"E. Santos 1092A"` → `"E. Santos"`
- **🔄 Multi-modelo**: 5 modelos NER disponíveis (LenerBR, BERTimbau-base/large, multilíngue)
- **⚡ Aceleração GPU**: Suporte CUDA para processamento em larga escala (~151 rec/s em GPU)
- **🎓 Lazy Loading**: Modelo (~1.3GB) carregado apenas quando necessário
- **🛡️ Type-Safe**: Schemas Pydantic com validação em runtime

**Observação**: Pipeline **funciona perfeitamente sem NER** usando classificação por padrões. NER é uma otimização futura opcional.

📘 **[Documentação Técnica do NER Planejado](docs/TECHNICAL-NER.md)** - Arquitetura, benchmarks e experimentos

### 2. Atomização

Separa conjuntos de pessoas em nomes individuais:

- **Separadores reconhecidos**: `;` (ponto-e-vírgula), `&` (e comercial), `et al.`
- **Preserva formatação original** para rastreabilidade
- **Registra ordem** dos nomes na string original

**Exemplo**:
```python
Input:  "Silva, J. & R.C. Forzza; Santos, M. et al."
Output: [
    {"text": "Silva, J.", "position": 0, "separator": "&"},
    {"text": "R.C. Forzza", "position": 1, "separator": ";"},
    {"text": "Santos, M.", "position": 2, "separator": "et al."}
]
```

### 3. Normalização

Padroniza nomes para comparação, aplicando **3 regras**:

1. **Remove espaços extras**: `"  Silva,J.C. "` → `"Silva,J.C."`
2. **Padroniza pontuação**: `"Silva,J"` → `"Silva, J"`
3. **Converte para maiúsculas**: `"Silva, j.c."` → `"SILVA, J.C."`

**Importante**: A formatação original é **preservada** para exibição, enquanto a versão normalizada é usada apenas para matching.

### 4. Canonicalização

Agrupa variações similares sob um **nome canônico** usando algoritmos de similaridade combinados:

#### Algoritmos de Similaridade

| Algoritmo | Peso | Propósito |
|-----------|------|-----------|
| **Levenshtein** | 40% | Detecta erros de digitação e transposições |
| **Jaro-Winkler** | 40% | Otimizado para strings curtas (sobrenomes) |
| **Phonético (Metaphone)** | 20% | Captura variações fonéticas |

**Score final**: Média ponderada ≥ 0.70 para agrupamento

**Exemplo de agrupamento**:
```
Variações detectadas:
- "Forzza, R.C." (1523 ocorrências)
- "Forzza, R." (847 ocorrências)
- "R.C. Forzza" (234 ocorrências)
- "Rafaela C. Forzza" (89 ocorrências)

Nome canônico: "Forzza, R.C."
Total de ocorrências: 2693
```

### Formato Canônico

Para entidades do tipo **Pessoa**, o sistema aplica o formato padrão:

**"Sobrenome, Iniciais"**

Exemplos:
- Todas as variações de "Forzza" → `"Forzza, R.C."`
- Todas as variações de "Silva" → `"Silva, J."`

---

## 🏗️ Arquitetura Técnica

### Stack Tecnológico

- **Linguagem**: Python 3.11+
- **Inteligência Artificial**:
  - `transformers` - Modelos NER (BERTimbau, LenerBR)
  - `torch` - Backend para modelos transformers
  - **Modelo principal**: [BERTimbau-NER](https://huggingface.co/marquesafonso/bertimbau-large-ner-selective)
- **Processamento NLP**:
  - `python-Levenshtein` - Cálculo de distância de edição
  - `jellyfish` - Jaro-Winkler e algoritmos fonéticos (Metaphone, Soundex)
- **Banco de Dados**:
  - **MongoDB** - Fonte de dados (4.6M registros)
  - **DuckDB** - Armazenamento local otimizado para análises
- **Manipulação de Dados**:
  - `pymongo` - Cliente MongoDB
  - `pandas` - Exportação CSV e processamento tabular
  - `pydantic` - Validação de schemas e type safety
- **Interface**:
  - `click` - CLI intuitivo
  - `tqdm` - Barras de progresso

### Modelo de Dados

```sql
-- Tabela única desnormalizada (DuckDB)
CREATE TABLE canonical_entities (
  id INTEGER PRIMARY KEY,
  canonicalName TEXT NOT NULL,
  entityType TEXT CHECK(entityType IN
    ('Pessoa', 'GrupoPessoas', 'Empresa', 'NaoDeterminado')),
  classification_confidence REAL CHECK(0.70 <= value <= 1.0),
  grouping_confidence REAL CHECK(0.70 <= value <= 1.0),
  variations JSON NOT NULL, -- Array de variações
  created_at TIMESTAMP,
  updated_at TIMESTAMP
);
```

**Variações em JSON**:
```json
[
  {
    "variation_text": "Forzza, R.C.",
    "occurrence_count": 1523,
    "association_confidence": 0.95,
    "first_seen": "2025-10-03T10:15:00Z",
    "last_seen": "2025-10-03T14:30:00Z"
  }
]
```

### Performance

#### Requisitos

- **Throughput**: ≥213 registros/segundo
- **Tempo total**: ≤6 horas para 4.6M registros
- **Memória**: Streaming eficiente (sem carregar todos os registros em RAM)

#### Estratégia de Paralelização

```
MongoDB (4.6M registros)
    ↓
Batch Reader (chunks de 10K)
    ↓
Worker Pool (8 processos paralelos)
    ↓ [Pipeline completo por batch]
    ↓
Results Aggregator (DuckDB com WAL)
    ↓
Banco de Dados Local
```

- **Multiprocessing**: 8 workers em CPU moderna
- **Batch processing**: Chunks de 10.000 registros
- **Cursor streaming**: MongoDB batch_size=1000 (eficiência de memória)

### Garantias de Qualidade

#### Limiar de Confiança

Todas as operações respeitam **confiança mínima de 0.70**:

- ✅ Confiança ≥ 0.70: Aceita automaticamente
- ⚠️ Confiança < 0.70: Sinaliza para revisão manual

#### Type Safety

- **Pydantic models**: Validação em runtime
- **mypy strict mode**: Verificação estática de tipos
- **100% type hints**: Todo código público tipado

#### Testes

- **Cobertura mínima**: 80% (100% em lógica de negócio)
- **Contract tests**: Schemas de entrada/saída
- **Integration tests**: 7 cenários de aceitação
- **Performance tests**: Benchmarks com pytest-benchmark

---

## 🚀 Instalação

### Pré-requisitos

- Python 3.11 ou superior
- MongoDB rodando (local ou remoto)
- 4GB RAM mínimo (8GB recomendado)

### Passos

1. **Clone o repositório**
```bash
git clone https://github.com/biopinda/coletores-BO.git
cd coletores-BO
```

2. **Crie um ambiente virtual**
```bash
python -m venv venv

# Windows
venv\Scripts\activate

# Linux/Mac
source venv/bin/activate
```

3. **Instale as dependências**

```bash
# Instalação mínima (recomendado)
pip install -r requirements-minimal.txt

# OU com suporte NER (opcional, requer ~2GB)
pip install -r requirements.txt
```

**⚠️ Nota sobre NER**:
- **requirements-minimal.txt** ✅ Recomendado - Pipeline funcional sem NER
- **requirements.txt** (com NER) pode falhar em Windows por limitações de caminho
- **Workaround**: Se precisar de NER, instale manualmente:
  ```bash
  pip install torch --index-url https://download.pytorch.org/whl/cpu
  pip install transformers>=4.35.0
  ```

4. **Configure o sistema**

Edite `config.yaml`:
```yaml
mongodb:
  uri: "mongodb://localhost:27017"
  database: "plant_samples"
  collection: "specimens"
  filter: { kingdom: "Plantae" }

local_db:
  type: "duckdb"
  path: "./data/canonical_entities.db"

processing:
  batch_size: 10000
  confidence_threshold: 0.70
```

---

## 💻 Uso

### Processamento Básico

```bash
python src/cli.py --config config.yaml
```

### Opções Avançadas

```bash
python src/cli.py --config config.yaml 

# Processar apenas primeiros 100K registros (teste)
python src/cli.py --config config.yaml --max-records 100000

# Especificar arquivo de saída CSV customizado
python src/cli.py --config config.yaml --output ./meu_relatorio.csv
```

### Saídas Geradas

1. **Banco de dados local**: `./data/canonical_entities.db` (DuckDB)
   - Contém todas as entidades canônicas e variações
   - Persistente para análises futuras

2. **Relatório CSV**: `./output/canonical_report.csv`
   - 3 colunas: `canonicalName`, `variations`, `occurrenceCounts`
   - Separador: Tabulação (TAB)
   - Variações separadas por `;`
   - Contagens alinhadas com variações

**Exemplo do CSV** (separado por TAB):

```text
canonicalName    variations                                   occurrenceCounts
"Forzza, R.C."   Forzza, R.C.;R.C. Forzza;Rafaela C. Forzza    1523;847;234
"Silva, J."      Silva, J.;J. Silva                          2891;1205
"EMBRAPA"        EMBRAPA                                      45
```

3. **Documentação de regras**: `./docs/rules.md`
   - Regras editáveis do algoritmo
   - Permite refinamento iterativo

---

## 📂 Estrutura do Projeto

```
coletores-BO/
├─ src/                        # Código-fonte principal
│   ├─ pipeline/               # Estágios do pipeline
│   │   ├─ classifier.py       # Classificação
│   │   ├─ atomizer.py         # Atomização
│   │   ├─ normalizer.py       # Normalização
│   │   └─ canonicalizer.py    # Canonicalização
│   ├─ algorithms/             # Algoritmos de similaridade
│   │   ├─ similarity.py       # Levenshtein, Jaro-Winkler
│   │   └─ phonetic.py         # Metaphone, Soundex
│   ├─ models/                 # Modelos de dados
│   │   ├─ entities.py         # Entidades Pydantic
│   │   └─ schemas.py          # Schemas I/O
│   ├─ storage/                # Adaptadores de armazenamento
│   │   ├─ mongodb_client.py   # Cliente MongoDB
│   │   └─ local_db.py         # Cliente DuckDB
│   ├─ cli.py                  # Interface CLI
│   └─ config.py               # Gerenciamento de configuração
│
├─ tests/                      # Testes automatizados
│   ├─ contract/               # Testes de contrato
│   ├─ integration/            # Testes de integração
│   └─ unit/                   # Testes unitários
│
├─ docs/                       # Documentação
│   └─ rules.md                # Regras editáveis do algoritmo
│
├─ specs/                      # Especificações do projeto
│   └─ 001-especificacao-leia-o/
│       ├─ spec.md             # Especificação funcional
│       ├─ plan.md             # Plano de implementação
│       ├─ research.md         # Pesquisa técnica
│       ├─ data-model.md       # Modelo de dados
│       ├─ quickstart.md       # Guia de validação
│       ├─ tasks.md            # 40 tarefas de implementação
│       └─ contracts/          # Contratos de interface
│
├─ config.yaml                 # Configuração principal
├─ requirements.txt            # Dependências Python
└─ README.md                   # Este arquivo
```

---

## 🛠️ Desenvolvimento

### 📊 Status de Implementação

| Componente | Status | Detalhes |
|---|---|---|
| **Pipeline Core** | ✅ 100% | Classify → Atomize → Normalize → Canonicalize |
| **Algoritmos de Similaridade** | ✅ 100% | Levenshtein + Jaro-Winkler + Phonetic |
| **Storage (DuckDB)** | ✅ 100% | Schema completo, CRUD operacional |
| **CSV Export** | ✅ 100% | Formato conforme especificação |
| **CLI Orchestrator** | ✅ 100% | Progress tracking + error handling |
| **Testes de Contrato** | ✅ 49/49 | Todos os schemas validados |
| **Testes de Integração** | ⏳ Prontos | Aguardando validação com dados reais |
| **NER Fallback (BERT)** | ⏳ Opcional | T024a-T024b - model ~1.3GB |
| **Parallel Processing** | ⏳ Futuro | T029 - multiprocessing enhancement |

**Data de Conclusão**: 2025-10-04

### Status de Testes

**✅ Testes de Contrato: 49/49 PASSANDO**

```
├── test_classification_schema.py - 16 testes ✅
├── test_atomization_schema.py - 6 testes ✅
├── test_canonicalization_schema.py - 9 testes ✅
├── test_csv_schema.py - 4 testes ✅
├── test_entity_schema.py - 6 testes ✅
├── test_ner_schema.py - 4 testes ✅
└── test_normalization_schema.py - 4 testes ✅
```

**⏭️ Testes de Integração e Unitários**: Prontos para validação com dados reais

### Executar Testes

```bash
# Todos os testes
pytest tests/

# Apenas testes de contrato (49 testes)
pytest tests/contract/ -v

# Com cobertura
pytest --cov=src --cov-report=term-missing

# Testes de performance
pytest tests/unit/test_algorithms.py --benchmark-only
```

### Verificação de Qualidade

```bash
# Type checking
mypy src/ --strict

# Linting
ruff check src/

# Formatação
black --check src/
```

### Adicionar Novos Padrões de Classificação

Edite `docs/rules.md` e ajuste os padrões em `src/pipeline/classifier.py`:

```python
# Exemplo: adicionar novo padrão institucional
INSTITUTION_PATTERNS = [
    r'^EMBRAPA$',
    r'^USP$',
    r'^INPA$',
    r'^SEU_NOVO_PADRAO$',  # Adicione aqui
]
```

### Ajustar Pesos de Similaridade

Edite `config.yaml`:

```yaml
algorithms:
  similarity_weights:
    levenshtein: 0.5      # Aumentar peso de edição
    jaro_winkler: 0.3     # Reduzir peso de prefixo
    phonetic: 0.2         # Manter peso fonético
```

---

## 🗺️ Roadmap

### ✅ Fase 1: Implementação Core (COMPLETA)

- [x] Estrutura do projeto (T001)
- [x] Configuração de dependências (T002)
- [x] Setup de linting e type checking (T003)
- [x] Gerenciamento de configuração (T004)
- [x] Schema DuckDB (T005)
- [x] Testes de contrato (T006-T011a) - **49 testes ✅**
- [x] Testes de integração (T012-T017)
- [x] Testes unitários (T018)
- [x] Modelos Pydantic com validação (T019)
- [x] Algoritmos de similaridade (T020)
- [x] Classificador (T021)
- [x] Atomizador (T022)
- [x] Normalizador (T023)
- [x] Canonicalizador (T024)
- [x] Cliente MongoDB (T025)
- [x] LocalDatabase DuckDB (T026)
- [x] Exportação CSV (T027)
- [x] Orquestrador CLI (T028)

**Status**: Pipeline completo e operacional ✅

### ⏳ Fase 2: Enhancements Opcionais (Futuro)

- [ ] NER fallback com BERT (T024a-T024b) - *Opcional, model ~1.3GB*
- [ ] Processamento paralelo (T029) - *Multiprocessing Pool*
- [ ] Tratamento de erros avançado (T030)
- [ ] Testes de edge cases (T031-T035)
- [ ] Otimização de performance (T036-T040)

### 🔮 Fase 3: Expansão (Futuro)

- [ ] Interface web para revisão manual de baixa confiança
- [ ] Dashboard de métricas e visualizações
- [ ] API REST para integração com outros sistemas
- [ ] Suporte a múltiplos idiomas
- [ ] Machine Learning para aprimorar classificação
- [ ] Processamento distribuído (Dask/Spark)
- [ ] Cache inteligente de similaridades
- [ ] Exportação para múltiplos formatos (JSON, Parquet)
- [ ] Versionamento de entidades canônicas

---

## 📊 Documentação Adicional

### Status e Implementação

- **[STATUS.md](STATUS.md)** - Status completo de implementação (49/49 testes ✅)
- **[IMPLEMENTATION_SUMMARY.md](IMPLEMENTATION_SUMMARY.md)** - Resumo detalhado das fases implementadas

### Especificações Técnicas Detalhadas

Para informações técnicas completas, consulte:

- **Especificação Funcional**: `specs/main/spec.md` (ou `specs/001-especificacao-leia-o/spec.md`)
- **Plano de Implementação**: `specs/main/plan.md`
- **Pesquisa Técnica**: `specs/main/research.md`
- **Modelo de Dados**: `specs/main/data-model.md`
- **Tarefas de Implementação**: `specs/main/tasks.md`
- **Documentação NER**: `docs/TECHNICAL-NER.md` (planejado)

---

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

---

## 🤝 Contribuindo

Contribuições são bem-vindas! Por favor:

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/MinhaFeature`)
3. Commit suas mudanças (`git commit -m 'Adiciona MinhaFeature'`)
4. Push para a branch (`git push origin feature/MinhaFeature`)
5. Abra um Pull Request

---

## 📧 Contato

**Projeto**: Sistema de Identificação e Canonicalização de Coletores de Plantas
**Repositório**: [https://github.com/biopinda/coletores-BO](https://github.com/biopinda/coletores-BO)
**Organização**: BioPinda

---

## 🙏 Agradecimentos

- Herbários brasileiros que disponibilizam dados abertos
- Comunidade científica de botânica sistemática
- Desenvolvedores das bibliotecas open-source utilizadas

---

Desenvolvido com 🌿 para a ciência botânica brasileira
