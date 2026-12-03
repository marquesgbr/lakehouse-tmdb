# Lakehouse TMDB — Databricks

Atividade da **Liga de Engenharia de Dados (CIn-UFPE)**: um lakehouse com
arquitetura medalhão no Databricks para dados de **filmes populares do TMDB**
(The Movie Database) — gêneros, popularidade, orçamento, receita, notas e
idiomas. O pipeline cobre as camadas bronze, silver e gold, roda como um job
encadeado e termina num dashboard que responde às 4 perguntas de negócio.

## Integrantes

* Gabriel M. Albuquerque
* Pedro V. M. Case

## Arquitetura

```
volume /Volumes/workspace/bronze/dados_brutos        (3 CSVs brutos, inalterados)
        │
        │  job lakehouse_tmdb (Declarative Automation Bundle)
        │  tarefa bronze → tarefa silver → tarefa gold (encadeadas)
        ▼
bronze  →  tudo como texto + momento_da_carga + caminho_do_arquivo
        ▼
silver  →  limpo, tipado, deduplicado, 1 linha por filme (+gêneros explodidos)
        ▼
gold    →  tabelas que respondem às 4 perguntas
        ▼
dashboard no Databricks (lê somente a gold)
```

* **Dados**: catálogo Unity Catalog `workspace`, schemas `bronze`, `silver` e
  `gold`; arquivos brutos no volume gerenciado `dados_brutos`.
* **Workflow**: job `lakehouse_tmdb` com 3 tarefas dependentes
  (`depends_on`) — se uma camada falha, as seguintes não rodam.
* **Dashboard**: criado no próprio Databricks, lendo apenas as tabelas gold.

## Estrutura do repositório

```
lakehouse-tmdb/
├── databricks.yml                  # bundle: variáveis (catalogo, volume_csv) e target dev
├── resources/
│   └── job_lakehouse.job.yml        # job bronze→silver→gold (definição exportada)
├── src/
│   ├── bronze.ipynb                # carga bruta (texto) + checagens de contagem
│   ├── silver.ipynb                # limpeza, tipos, dedup, join, explosão de gêneros
│   └── gold.ipynb                  # tabelas das 4 perguntas de negócio
├── docs/
│   ├── project_specs.pdf           # especificação da atividade
│   └── dashboard_gold.pdf          # dashboard publicado (export)
├── imagens/                        # print da execução do job (3 tarefas OK)
├── SETUP.md                        # guia completo e reprodutível do ambiente
└── README.md                       # este arquivo
```

## Como executar

O guia completo (instalação da CLI, autenticação, extensão VS Code,
catálogo/schema/volume) está no [SETUP.md](SETUP.md). Resumo:

1. **Ambiente**: seguir as seções 1–6 do SETUP.md (os schemas
   `workspace.bronze/silver/gold` e o volume `dados_brutos` já existem neste
   workspace).
2. **Deploy do job**:
   ```bash
   databricks bundle deploy --target dev
   ```
3. **Executar**:
   ```bash
   databricks bundle run job_lakehouse_tmdb --target dev
   ```

Cada notebook também roda sozinho (células ou *Run as workflow*), recebendo
`catalogo` e `volume_csv` pelos parâmetros do job (`base_parameters`).

## Decisões de limpeza e modelagem

### Bronze
* Tudo gravado **como texto**, sem converter nada — o dado fica como chegou
  para rastreabilidade; tipagem é responsabilidade da silver.
* Acrescentadas `momento_da_carga` (timestamp da carga) e `caminho_do_arquivo`
  (nome do CSV) em cada tabela.
* **Nada é descartado** na bronze; as contagens são conferidas contra os
  arquivos (19 gêneros, 500 populares, 500 detalhes).

### Silver
* **Deduplicação por `id`**: uma linha por filme. `<como o duplicado foi
  escolhido — documentar>`.
* **Join detalhes + populares pelo `id`**: de populares trazemos **apenas**
  `genre_ids`; nota, votos e popularidade usam **os valores de detalhes**
  (divergem entre os arquivos e a spec define detalhes como fonte).
* **0 → nulo** em `orcamento`, `receita` e `duracao`: zero é dado não
  informado, não custo/bilheteria reais.
* **Padronização**: textos sem espaços nas pontas (`trim`) e
  `idioma_original` em minúsculas.
* **Filmes sem título ou sem data de lançamento** vão para
  `filmes_sem_titulo_ou_data` — **separados, não descartados**.
* **`genre_ids`** (texto `"[28, 12]"`) explodido em `filmes_generos`: uma
  linha por par filme+gênero, com o nome do gênero vindo de
  `catalogo_generos`. Lista vazia (`"[]"`) não gera linhas.
* **Descartado**: colunas de populares repetidas em detalhes
  (nota/votos/popularidade) — por quê: valores divergentes; fica a versão de
  detalhes conforme a spec.

### Gold
* **Nota média** calculada só com filmes de **pelo menos 1 voto** (nota 0 de
  filme sem voto distorce a média).
* **Idiomas** considerados só com **pelo menos 5 filmes**.
* **ROI** calculado só para filmes com **orçamento e receita informados**
  (não-nulos após a regra 0→nulo): ROI = (receita − orçamento) / orçamento.
* Um filme com vários gêneros **conta em cada um deles**.

## Respostas às 4 perguntas 
  
>No momento as 4 perguntas ainda são somente cópias do que existe na especificação da atividade. Não são necessariamente as perguntas finais,

> Preencher após a primeira execução completa do job (`databricks bundle run
> job_lakehouse_tmdb --target dev`). Cada resposta também está no dashboard.

### P1 — Quais gêneros têm mais filmes e qual a nota média de cada um?

Tabela: `workspace.gold.resumo_generos`

| id_genero | nome_genero | qtd_filmes | nota_media |
| --- | --- | --- | --- |
| `<preencher>` | `<preencher>` | `<preencher>` | `<preencher>` |

### P2 — Como a quantidade de filmes varia por ano de lançamento?

Tabela: `workspace.gold.filmes_por_ano`

| ano_lancamento | qtd_filmes |
| --- | --- |
| `<preencher>` | `<preencher>` |

### P3 — Quais são os 10 filmes com maior ROI?

Tabela: `workspace.gold.top10_roi`

| id_filme | titulo | orcamento | receita | roi |
| --- | --- | --- | --- | --- |
| `<preencher>` | `<preencher>` | `<preencher>` | `<preencher>` | `<preencher>` |

### P4 — Quais idiomas originais são mais comuns e qual a nota média de cada um?

Tabela: `workspace.gold.resumo_idiomas`

| idioma_original | qtd_filmes | nota_media |
| --- | --- | --- |
| `<preencher>` | `<preencher>` | `<preencher>` |

## Limitações

* **Dados estáticos**: snapshot do TMDB fornecido pela liga; o pipeline não
  busca dados novos (o job agendado apenas reprocessa os mesmos arquivos).
* **Valores divergentes** entre `filmes_populares` e `filmes_detalhes`
  (nota/votos/popularidade) — resolvido usando sempre os de detalhes.
* **Receitas acima de 2,1 bilhões** não cabem em inteiros de 32 bits — usados
  tipos `long`/`decimal`.
* `<outras limitações observadas pela dupla durante o desenvolvimento>`

## Checklist de entrega

* [ ] Notebooks bronze/silver/gold executados, com as saídas visíveis
* [ ] Definição do job exportada (`resources/job_lakehouse.job.yml` + `databricks.yml`)
* [ ] Print da execução com as 3 tarefas concluídas (em `imagens/`)
* [ ] Dashboard criado no Databricks, lendo apenas a gold, publicado e
      exportado em PDF (`docs/dashboard_gold.pdf`)
* [ ] README com integrantes, como executar, decisões, respostas e limitações
* [ ] Repositório completo no GitHub até 08/12/2026

