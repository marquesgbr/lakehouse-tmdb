# SETUP — Ambiente Databricks sincronizado com VS Code (lakehouse-tmdb)

Este guia descreve, de forma reprodutível, como montar o ambiente de
desenvolvimento da atividade **Lakehouse no Databricks (TMDB)**: um projeto
local no VS Code que sincroniza com o workspace Databricks, roda os notebooks
bronze/silver/gold num job encadeado e versiona tudo no GitHub. Qualquer
pessoa deve conseguir repetir estes passos, em outra máquina, do zero.

**Arquitetura do ambiente:**

```
 máquina local                          workspace Databricks
┌─────────────────────────┐            ┌──────────────────────────────┐
│ repo Git (VS Code)      │  extensão  │ pasta remota de sincronismo  │
│  src/*.ipynb            │──1-way──▶ │  (código dos notebooks)      │
│  databricks.yml (DAB)   │   sync     │                              │
│  resources/*.job.yml    │            │ job bronze→silver→gold (DAB) │
└─────────────────────────┘            │ catálogo/schema/volume (UC)   │
           │  git push                 │ cluster de desenvolvimento   │
           ▼                           └──────────────────────────────┘
     GitHub (marquesgbr/lakehouse-tmdb)
```

O fluxo é: você edita local no VS Code → a extensão Databricks sincroniza os
arquivos para o workspace → você executa células no cluster ou o job completo
via bundle → confirma o resultado → commit/push no Git.

> **Importante:** a sincronização da extensão é **de mão única (local →
> workspace)**. Não edite arquivos pelo lado do Databricks na pasta sincronizada;
> a fonte da verdade é sempre o repositório local/Git.

---

## 1. Pré-requisitos

Antes de começar, você precisa de:

* **Conta no Databricks** com acesso a um workspace (anote a URL, ex.:
  `https://dbc-XXXXXXXX-XXXX.cloud.databricks.com`) e permissão para criar
  jobs, notebooks e tabelas no Unity Catalog.
* **Conta no GitHub** e permissão de escrita no repositório
  `marquesgbr/lakehouse-tmdb`.
* **Máquina local** com:
  * VS Code (versão atual) — <https://code.visualstudio.com/>
  * Git — <https://git-scm.com/downloads>
  * Python ≥ 3.10 — <https://www.python.org/downloads/> (não é exigido para a
    extensão, mas facilita testes locais e Databricks Connect)
  * Databricks CLI ≥ 0.218 (instalada na Seção 2)

## 2. Instalar e autenticar a CLI Databricks

A CLI `databricks` é a ferramenta de linha de comando oficial. Ela é usada
aqui para autenticar, inspecionar o workspace, criar o cluster e fazer o
deploy do job (bundle).

### 2.1 Instalar

Escolha o comando do seu sistema operacional:

```bash
# macOS (Homebrew)
brew install databricks

# Windows (winget)
winget install Databricks.DatabricksCLI

# Linux/macOS (script oficial)
curl -fsSL https://raw.githubusercontent.com/databricks/cli/main/install/install.sh | sh
```

Verifique a instalação (esperado: versão ≥ 0.218):

```bash
databricks -v
```

### 2.2 Autenticar (OAuth, sem token manual)

Use o login OAuth user-to-machine: a CLI abre o navegador, você entra com
seu usuário do workspace e ela guarda um perfil que renova o token
automaticamente. **Não cole tokens PAT manualmente** — o login por navegador
é mais seguro e reprodutível.

```bash
# Substitua <URL-DO-WORKSPACE> pela URL do seu workspace, ex.:
# https://dbc-a1b2c3d4-e5f6.cloud.databricks.com
databricks auth login --host <URL-DO-WORKSPACE>
```

Siga as instruções do navegador. Quando perguntado pelo nome do perfil,
aceite o sugerido (ex.: `DEFAULT`) ou informe um (ex.: `lakehouse-tmdb`).

### 2.3 Validar a autenticação

```bash
# Deve mostrar o perfil com SUCCESS no seu host
databricks auth status

# Deve listar as pastas do workspace raiz
databricks workspace list /

# Deve listar os clusters existentes (pode ser vazio)
databricks clusters list
```

Se algum comando der erro 401/403, rode `databricks auth login --host
<URL-DO-WORKSPACE>` de novo — o token OAuth expira em 1 hora, mas a CLI o
renova sozinha enquanto o login for válido.

> **Atalho:** se a extensão do VS Code (Seção 3) já fizer o login, a CLI
> aproveita o mesmo perfil automaticamente. Os passos acima servem também
> como fallback via terminal.

## 3. Configurar a extensão Databricks no VS Code

### 3.1 Instalar a extensão

1. No VS Code: **View > Extensions** (ou `Ctrl+Shift+X` / `Cmd+Shift+X`).
2. Busque por `Databricks` e instale a extensão verificada pela Databricks
   (**Databricks IDE extension**).
3. Se pedir, reinicie o VS Code.

### 3.2 Criar a configuração do projeto

1. Abra a pasta local do projeto no VS Code: **File > Open Folder** →
   `lakehouse-tmdb` (após clonar o repo, Seção 5).
   * Se ainda não tiver o repo local:
     ```bash
     git clone https://github.com/marquesgbr/lakehouse-tmdb.git
     cd lakehouse-tmdb
     code .
     ```
2. Clique no ícone **Databricks** na barra lateral para abrir a extensão.
3. Na view **Configuration**, clique em **Create configuration**.
4. No Command Palette, em **Databricks Host**, informe a URL do workspace
   (`<URL-DO-WORKSPACE>` da Seção 2).
5. Selecione o perfil de autenticação criado em `databricks auth login`
   (ex.: `DEFAULT`).

Isso cria/usa o `databricks.yml` na raiz do projeto (o mesmo arquivo do
bundle da Seção 7) e conecta o projeto ao workspace.

### 3.3 Sincronizar a pasta local com o workspace

1. Na view **Configuration** da extensão, clique no ícone de sincronismo
   (Start synchronization) ao lado de **Remote Folder**.
2. A extensão passa a copiar automaticamente cada arquivo salvo localmente
   para uma pasta correspondente no workspace remoto (baseada no
   `workspace.file_path` do `databricks.yml`).

Regras importantes do sincronismo:

* **Mão única:** local → workspace. Edições feitas no Databricks **não**
  voltam para o local; sempre edite no VS Code.
* A pasta remota é considerada transitória — a fonte da verdade é o repo.

### 3.4 Escolher o cluster de desenvolvimento

1. Na view **Configuration**, ao lado de **Cluster**, clique em
   **Configure**/**Select Cluster** e escolha o cluster criado na Seção 6
   (ex.: `lakehouse-tmdb-dev`), ou crie um por ali.
2. Com o cluster selecionado você pode, direto do VS Code:
   * executar células de notebooks `.ipynb` no cluster;
   * executar arquivos `.py` no cluster;
   * executar o notebook/arquivo **como job** (Run as workflow) para testar
     o que depois vira tarefa do job da Seção 7.

## 4. Fluxo de trabalho diário (editar → sincronizar → executar → commitar)

O ciclo recomendado a cada mudança de código:

1. **Editar** os notebooks (`src/bronze.ipynb`, `src/silver.ipynb`,
   `src/gold.ipynb`) ou o YAML do job no VS Code.
2. **Sincronizar**: a extensão sobe os arquivos ao salvar (Seção 3.3).
3. **Executar para validar**:
   * iteração rápida: rode as células do notebook no cluster;
   * validação de ponta a ponta: rode o job completo (Seção 7.4) e confira
     que as 3 tarefas concluem.
4. **Commitar**: `git add . && git commit -m "<mensagem>" && git push` no
   repo local. Lembre que o sincronismo não é backup — o que não está no
   Git não existe para a equipe.

> A spec exige **pelo menos uma execução completa com sucesso** do job com
> as 3 tarefas; rode o job inteiro antes de fechar cada camada.

## 5. Estrutura do projeto no repositório

A organização abaixo segue a convenção de bundles (DABs) e os entregáveis da
spec (notebooks das 3 camadas, definição do job, dashboard e README):

```
lakehouse-tmdb/
├── databricks.yml                  # config principal do bundle (targets/variáveis)
├── resources/
│   └── job_lakehouse.job.yml        # definição do job bronze→silver→gold (Seção 7)
├── src/
│   ├── bronze.ipynb                # leitura dos CSVs do volume → tabelas Delta
│   ├── silver.ipynb                # limpeza, tipos, dedup, join detalhes+populares
│   └── gold.ipynb                  # tabelas que respondem às 4 perguntas
├── docs/
│   ├── project_specs.pdf           # spec da atividade
│   └── dashboard_gold.pdf          # dashboard publicado (export)
├── imagens/                        # prints da execução do job (entregável)
├── README.md                       # integrantes, como executar, decisões, respostas
└── SETUP.md                        # este guia
```

**Convenções da spec:** tabelas e colunas em português, minúsculas e com
`_` entre palavras (ex.: `filmes_populares`, `orcamento`). Schemas sugeridos:
`bronze`, `silver` e `gold` (a spec pede as tabelas gold num schema próprio,
ex.: schema `gold` ou `dados_negocio` — a dupla define o nome no README).

> **Atenção:** os notebooks precisam existir como **notebooks** (`.ipynb`),
não arquivos `.py` comuns, para serem usados como tarefas `notebook_task`
do job. Crie-os na pasta `src/` pelo VS Code (com a extensão configurada)
ou exporte da UI do Databricks.

## 6. Recursos no workspace (catálogo, schema, volume e cluster)

### 6.1 Catálogo e schemas no Unity Catalog

Os dados da atividade (bronze, silver, gold) vivem no Unity Catalog. Crie um
catálogo e os schemas das camadas — pelo editor SQL da UI ou pela CLI:

```bash
# Opção A — catálogo próprio (exige privilégio CREATE_CATALOG no metastore):
databricks catalogs create <NOME-DO-CATALOGO>
databricks schemas create bronze <NOME-DO-CATALOGO>
databricks schemas create silver <NOME-DO-CATALOGO>
databricks schemas create gold <NOME-DO-CATALOGO>

# Opção B — sem privilégio para criar catálogo: use o catálogo gerenciado
# `workspace` (já existe neste workspace) e crie só os schemas nele:
databricks schemas create bronze workspace
databricks schemas create silver workspace
databricks schemas create gold workspace
```

> Neste workspace, os schemas `workspace.bronze`, `workspace.silver` e
> `workspace.gold` **já estão criados** — pule esta etapa se estiver
> reconstruindo o mesmo ambiente.

> Se o workspace exigir um catálogo compartilhado da turma, use o que a liga
> indicar e crie apenas os schemas (com prefixo da dupla, se necessário).

### 6.2 Volume com os 3 CSVs do TMDB

Neste workspace, os 3 CSVs **já estão** no volume gerenciado
`/Volumes/workspace/bronze/dados_brutos`, copiados **sem alteração** (como a
spec exige):

| Arquivo | Conteúdo | Linhas |
| --- | --- | --- |
| `tb_generos.csv` | catálogo de gêneros (`id`, `name`) | 19 |
| `tb_filmes_popular.csv` | filmes populares (inclui `genre_ids`) | 500 |
| `tb_filmes_detalhes.csv` | detalhes de cada filme (orçamento, receita, duração, data, nota, votos, idioma) | 500 |

```bash
databricks fs ls /Volumes/workspace/bronze/dados_brutos
```

Se estiver reconstruindo em outro workspace (ou a liga divulgar um volume
oficial), localize o volume assim:

```bash
# Localize o volume (exemplos de busca)
databricks volumes list <NOME-DO-CATALOGO> <SCHEMA>
databricks fs ls /Volumes/<NOME-DO-CATALOGO>/<SCHEMA>/<VOLUME>
```

Anote o caminho no formato
`/Volumes/<NOME-DO-CATALOGO>/<SCHEMA>/<VOLUME>` e use-o como valor da
variável `volume_csv` (Seção 7.1) — ele nunca é hardcoded nos notebooks.

**Fallback (recriar o volume em outro workspace):**

```bash
databricks volumes create workspace bronze dados_brutos MANAGED
databricks fs cp tb_generos.csv        /Volumes/workspace/bronze/dados_brutos/
databricks fs cp tb_filmes_popular.csv /Volumes/workspace/bronze/dados_brutos/
databricks fs cp tb_filmes_detalhes.csv /Volumes/workspace/bronze/dados_brutos/
```

### 6.3 Cluster de desenvolvimento

A execução de células/notebooks pela extensão usa um **cluster all-purpose**.
Crie um pequeno cluster dedicado (ligado por ~30 min sem uso):

```bash
databricks clusters create --json '{
  "cluster_name": "lakehouse-tmdb-dev",
  "spark_version": "<VERSAO-DBR>",
  "node_type_id": "<TIPO-DE-NODE>",
  "autoscale": { "min_workers": 1, "max_workers": 2 },
  "autotermination_minutes": 30
}'
```

Como descobrir os valores dos placeholders:

* `<VERSAO-DBR>` (ex.: `17.3.x-scala2.12`): copie de um cluster existente
  (`databricks clusters list --output json`, depois `databricks clusters get
  --cluster-id <ID>`) ou do seletor de versão na UI de criação de cluster.
* `<TIPO-DE-NODE>` (ex.: `Standard_DS3_v2` no Azure, `m5d.large` na AWS):
  idem, copie de um cluster existente da mesma workspace.

Confirme:

```bash
databricks clusters list            # deve mostrar lakehouse-tmdb-dev (RUNNING/PENDING)
```

> **Nota (serverless):** se o workspace tiver compute serverless habilitado,
> as tarefas do job (Seção 7) podem rodar sem cluster; o cluster acima continua
> útil para a extensão executar células durante o desenvolvimento.

## 7. O job bronze → silver → gold com bundle (DAB)

O **Declarative Automation Bundle (DAB)** define o job como código: o mesmo
YAML serve para você, a dupla ou o corretor recriar o job em qualquer
workspace com um comando. Ele também cumpre o entregável **"definição do job
exportada"** da spec.

### 7.1 `databricks.yml` (raiz do repo)

```yaml
bundle:
  name: lakehouse-tmdb

include:
  - resources/*.yml

variables:
  catalogo:
    description: Catálogo Unity Catalog do projeto
    default: workspace          # catálogo gerenciado já existente; troque se criar um próprio
  volume_csv:
    description: Caminho do volume com os 3 CSVs brutos
    default: /Volumes/workspace/bronze/dados_brutos

targets:
  dev:
    default: true
    mode: development
```

> A extensão do VS Code adiciona a este arquivo um bloco `workspace:` com o
`file_path` da pasta remota sincronizada (Seção 3.3). Mantenha-o; ele não
afeta o job.

### 7.2 `resources/job_lakehouse.job.yml`

```yaml
resources:
  jobs:
    job_lakehouse_tmdb:
      name: lakehouse_tmdb
      tasks:
        - task_key: bronze
          notebook_task:
            notebook_path: ../src/bronze.ipynb
            base_parameters:
              catalogo: ${var.catalogo}
              volume_csv: ${var.volume_csv}
        - task_key: silver
          depends_on:
            - task_key: bronze
          notebook_task:
            notebook_path: ../src/silver.ipynb
            base_parameters:
              catalogo: ${var.catalogo}
        - task_key: gold
          depends_on:
            - task_key: silver
          notebook_task:
            notebook_path: ../src/gold.ipynb
            base_parameters:
              catalogo: ${var.catalogo}
```

Pontos-chave:

* `depends_on` garante a ordem **bronze → silver → gold**; se uma tarefa
  falha, as seguintes não rodam (exigência da spec).
* `base_parameters` entrega catálogo/volume aos notebooks via `widgets` —
  nos notebooks, leia com `dbutils.widgets.get("catalogo")`.
* Os notebooks leem os CSVs de `${var.volume_csv}` e gravam nos schemas
  `bronze`, `silver` e `gold` (Seção 6.1).
* Se o workspace **não** tiver serverless, acrescente a cada tarefa um
  `job_cluster_key: lakehouse-dev` e um bloco `job_clusters` com o mesmo
  `spark_version`/`node_type_id` da Seção 6.3.

### 7.3 Validar e fazer o deploy

Rode sempre da **raiz do repo** (onde está o `databricks.yml`):

```bash
databricks bundle validate --target dev   # deve terminar sem erros
databricks bundle deploy --target dev      # cria/atualiza o job no workspace
databricks bundle summary --target dev     # mostra o job criado e seu link
```

No target `dev` (mode: development) o job recebe um prefixo com seu usuário,
então dois membros da dupla podem ter jobs paralelos sem conflito.

### 7.4 Rodar o job e capturar o print da execução

```bash
databricks bundle run job_lakehouse_tmdb --target dev
```

Acompanhe também na UI: **Jobs > lakehouse_tmdb ([dev] SeuNome)**. Ao terminar,
confira que as 3 tarefas ficaram verdes e salve o print na pasta `imagens/`
(entregável "print da execução").

## 8. Reconstrução do zero (checklist para outra pessoa)

Para reconstruir o ambiente em outra máquina ou por outra pessoa, do zero:

1. Instalar VS Code, Git e Python ≥ 3.10 (Seção 1).
2. Instalar a Databricks CLI (Seção 2.1) e validar com `databricks -v`.
3. `git clone https://github.com/marquesgbr/lakehouse-tmdb.git && cd
   lakehouse-tmdb`.
4. Autenticar: `databricks auth login --host <URL-DO-WORKSPACE>` e conferir
   com `databricks auth status` (Seção 2).
5. Abrir a pasta no VS Code, instalar a extensão Databricks e **Create
   configuration** com o host e o perfil criados (Seção 3.2).
6. Criar/reaproveitar catálogo e schemas `bronze`/`silver`/`gold` (Seção 6.1).
7. Localizar o volume dos 3 CSVs e anotar
   `/Volumes/<NOME-DO-CATALOGO>/<SCHEMA>/<VOLUME>` (Seção 6.2).
8. Criar o cluster `lakehouse-tmdb-dev` (Seção 6.3) e selecioná-lo na
   extensão (Seção 3.4).
9. Preencher em `databricks.yml` os defaults de `catalogo` e `volume_csv`
   (Seção 7.1).
10. `databricks bundle validate --target dev` → `databricks bundle deploy
    --target dev` (Seção 7.3).
11. `databricks bundle run job_lakehouse_tmdb --target dev` e conferir as 3
    tarefas concluídas (Seção 7.4).
12. (Opcional da spec) Agendar o job 1x/dia: acrescente ao job em
    `resources/job_lakehouse.job.yml`:

    ```yaml
      schedule:
        quartz_cron_expression: "0 0 7 * * ?"   # todo dia às 07:00
        timezone_id: "America/Recife"
    ```

    e rode `databricks bundle deploy --target dev` de novo.

## 9. Verificação final contra a spec

Antes de entregar, confirme item por item contra a spec:

* [ ] **Bronze**: 3 tabelas Delta com colunas como texto + colunas de momento
      de carga e caminho do arquivo; contagens batem com os CSVs (19 gêneros,
      500 populares, 500 detalhes).
* [ ] **Silver**: sem `id_filme` repetido, tipos convertidos, 0 → nulo em
      orçamento/receita/duração, filmes sem título/data separados,
      `generos` explodido em linha por filme+gênero, nenhum filme perdido
      no join.
* [ ] **Gold**: tabelas lendo **apenas da silver**, respondendo as 4
      perguntas (gêneros × nota média; filmes por ano; top-10 ROI; idiomas
      ≥ 5 filmes × nota média), em schema próprio com nomes em português.
* [ ] **Job**: 3 tarefas bronze→silver→gold encadeadas; pelo menos uma
      execução completa com sucesso (print em `imagens/`).
* [ ] **Dashboard**: criado no Databricks lendo **só a gold**, publicado no
      workspace, exportado em PDF para `docs/dashboard_gold.pdf`.
* [ ] **README**: integrantes, como executar (pode apontar para este
      SETUP.md), decisões de limpeza (o que foi descartado e por quê),
      resposta de cada pergunta e limitações.
* [ ] **Repo GitHub**: tudo commitado e pushed até **08/12/2026**.
* [ ] **Opcionais** (valem ponto): agendamento diário (Seção 8, passo 12),
      tabela de log de linhas por etapa e validações que interrompem o job.
