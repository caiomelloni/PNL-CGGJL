# Design — Grafos do Projeto 3 (aluno) no visualizador do Projeto 1

> Depende do visualizador existente (`docs/superpowers/specs/2026-09-15-visualizador-grafo-design.md`)
> e da integração P1↔P2 já feita (`docs/superpowers/specs/2026-10-21-visualizador-projeto2-design.md`).
> Não é uma mudança de pipeline de extração do Projeto 3 — só de como o grafo do aluno, que a
> Frente A já vai gerar em `project3/data/processed/grafo/aluno/` (mesmo contrato de
> `project2/src/montagem/montagem.py`), chega ao site publicado.

## Objetivo

Fazer o site publicado no GitHub Pages (`project1/visualizer/`) mostrar, para cada caso que tiver
grafo do aluno do Projeto 3, uma aba "Projeto 3" ao lado das abas "Projeto 1"/"Projeto 2" já
existentes — sem exigir passo manual separado e sem quebrar nada enquanto a Frente B (professor e
destilação) não terminar.

## Estado atual (o que já existe e não muda)

- `project1/tools/export_graph_data.py` varre `STRATEGY_SOURCES` (dict fonte → diretório),
  descobre pares `<case_id>-{nodes,edges}.csv` por fonte em `discover_cases`, e monta um JSON por
  caso em `build_case_payload`. Hoje `STRATEGY_SOURCES` já tem uma entrada `"projeto2"` apontando
  para `project2/data/grafo` (diretório-irmão), e `build_case_payload` tem uma regra de alias: se
  o caso tem `projeto2` **e** `combinado`, renomeia `combinado` → `projeto1`.
- `project1/visualizer/app.js` tem `STRATEGY_LABELS` (rótulo de cada chave) e `STRATEGY_ORDER`
  (ordem das abas) como listas fixas; `renderTabs`/`selectStrategy` já iteram essas listas
  genericamente, sem lógica especial por fonte.
- Os 56 casos da amostra do P1/P2 já têm `projeto2` presente, então o alias `projeto1` já dispara
  para eles — é justamente o conjunto de casos onde o aluno do P3 também vai rodar.
- `.github/workflows/deploy-visualizer.yml` dispara rebuild do site em pushes que tocam paths
  específicos, hoje incluindo `project2/data/grafo/**`.

## Bloqueio de dados encontrado

`project3/data/processed/grafo/aluno/` ainda não existe — nem localmente, nem commitado. Segundo
o README da Frente A (`project3/src/dados/README.md`), esse diretório depende de
`project3/data/interim/aluno/mencoes_tipadas.csv`, que é saída da Frente B (professor e
destilação), ainda em PR aberta (#56). Seguindo a mesma decisão já tomada na integração P1→P2
(onde `project2/data/grafo/` também estava parcialmente vazio): **isso não bloqueia este spec**.
A integração é dirigida pelo conteúdo real do diretório e cresce sozinha conforme a Frente A/B
gerar e commitar grafos reais — nenhuma aba "Projeto 3" aparece em nenhum caso até isso acontecer.
Não vamos criar grafo sintético/de exemplo como parte deste trabalho.

## Arquitetura

```
project1/
  tools/
    export_graph_data.py        # MUDA — nova fonte "projeto3"
    tests/
      test_export_graph_data.py # MUDA — cobre a fonte nova
  visualizer/
    app.js                       # MUDA — STRATEGY_LABELS + STRATEGY_ORDER (diferente do caso P2,
                                  #        aqui o front-end precisa aprender a chave nova)
    README.md                   # MUDA — documenta a fonte nova
project3/
  data/
    processed/
      grafo/
        aluno/                   # fonte lida pela nova entrada em STRATEGY_SOURCES (ainda vazia)
.github/
  workflows/
    deploy-visualizer.yml       # MUDA — novo path de trigger
```

### `export_graph_data.py`

Nova fonte em `STRATEGY_SOURCES`: `"projeto3": Path("../project3/data/processed/grafo/aluno")` —
mesmo padrão relativo das outras entradas (`project3/` é diretório-irmão de `project1/`).
`discover_cases` não muda: já trata cada entrada de forma independente e tolera diretório ausente.

Nenhum alias novo em `build_case_payload`. O alias `projeto1`↔`combinado` já existente continua
cobrindo o caso relevante (os 56 casos da amostra sempre têm `projeto2`), então `projeto3` entra
como uma chave a mais no dict `graphs`, sem rename e sem casos especiais.

`build_manifest`: sem mudança de código — já reflete `sorted(graphs.keys())`, que agora pode
incluir `projeto3` quando aplicável.

### `app.js`

Diferente da integração P1→P2 (onde o front-end já sabia renderizar `projeto1`/`projeto2`), aqui
a chave `"projeto3"` é nova e precisa ser ensinada ao front-end:

- `STRATEGY_LABELS`: adicionar `projeto3: "Projeto 3"`.
- `STRATEGY_ORDER`: adicionar `"projeto3"` imediatamente depois de `"projeto2"`, antes de
  `"combinado"` e das abas de estratégia isolada (`tokenizacao`, `stopwords`, etc.).

Nenhuma outra função muda: `renderTabs` filtra `STRATEGY_ORDER` pelas chaves presentes no payload
do caso, e `selectStrategy`/`renderGraph` já são genéricas por chave. A lógica de seleção padrão ao
trocar de caso (`loadCase`) continua preferindo `projeto2` como antes quando não há seleção
"sticky" — não há motivo para mudar esse padrão só porque uma terceira versão passou a existir.

## Deploy (GitHub Pages)

`.github/workflows/deploy-visualizer.yml` ganha `"project3/data/processed/grafo/aluno/**"` na
lista de `paths` do trigger `push`, ao lado do path já existente para `project2/data/grafo/**`.
Sem outra mudança no workflow: o `actions/checkout@v4` já traz o repositório inteiro e o job já
roda `export_graph_data.py` a partir da raiz do repo.

## Erros e casos de borda

- **Caso com `projeto3` mas sem `projeto2`/`combinado`** (aluno gerou grafo para um caso fora da
  amostra de 56): aba "Projeto 3" aparece sozinha, sem comparação lado a lado — comportamento
  aceito, consistente com "cresce conforme os dados chegam".
- **`project3/data/processed/grafo/aluno/` ausente** (situação atual): `discover_cases` já tolera
  fonte ausente, igual às demais estratégias — não quebra a exportação, nenhuma aba nova aparece.
- **Caso com `projeto3` e `projeto2` mas sem `combinado`**: alias `projeto1` não dispara (depende
  só de `projeto2` + `combinado`, como já era); mostra `Projeto 2` + `Projeto 3`.

## Testes

- `project1/tools/tests/test_export_graph_data.py`:
  - `discover_cases` com layout de diretórios-irmãos (`<tmp>/project1`,
    `<tmp>/project3/data/processed/grafo/aluno`) confirmando que a chave `projeto3` é descoberta a
    partir da raiz de `project1`.
  - `build_case_payload` com `sources` incluindo `projeto3` junto de `projeto2`/`combinado`:
    confirma que `graphs["projeto3"]` aparece sem afetar o alias `projeto1` existente.
  - `build_case_payload` com `sources` só `projeto3` (caso fora da amostra): confirma que o payload
    tem só essa chave, sem erro.
- Front-end: verificação manual (sem framework de teste, igual ao padrão já usado) — criar um
  diretório fake `project3/data/processed/grafo/aluno/<caso>-{nodes,edges}.csv` localmente, rodar
  `export_graph_data.py`, servir `project1/visualizer/` e confirmar que a aba "Projeto 3" aparece
  na posição certa e renderiza o grafo.

## Fora de escopo

- Gerar ou commitar grafos reais em `project3/data/processed/grafo/aluno/` — depende da Frente B
  (professor/aluno) e da Frente A (grafo em lotes), ainda em PRs abertas.
- Criar grafo sintético/de exemplo para a aba aparecer antes dos dados reais chegarem.
- Mudar `project3/src/dados/grafo_corpus.py`, `montagem.py` ou o modo `--visualizador` standalone.
- Diff visual entre as três versões (nó/aresta "só em P3", por exemplo) — cada aba continua
  renderizando seu grafo isoladamente, igual às demais.
- Mudar a seleção padrão de aba ao trocar de caso para priorizar `projeto3` sobre `projeto2`.
