# Projeto `Extração de Grafos de Conhecimento Clínico com Modelos de Linguagem e Destilação para Apoio ao Diagnóstico Diferencial`
# Project `Clinical Knowledge Graph Extraction with Language Models and Distillation for Differential Diagnosis Support`

Equipe `CGGJL`: Caio Melloni (167974), Gabriel Lorhan Rodrigues Dourado (197496), George Henrique de Lima Sá (231529), João Vitor Gonçalves Oliveira (237871) e Lucas Guarnieri (119756).

## Slides

[Apresentação do Projeto 3 (PDF)](assets/slides/CGGJL-P3.pdf)

## Demonstração Executável

O [visualizador interativo](https://caiomelloni.github.io/PNL-CGGJL/) ganhou a aba **Projeto 3**, ao lado das abas P1 e P2. Ela mostra os grafos dos 56 casos da amostra montados com as menções do LLM e do aluno. Ao clicar num nó ou numa aresta, o trecho de evidência aparece destacado no `case_text` original.

A **aplicação de diagnóstico diferencial** é uma interface Streamlit. Ela chama um LLM, por isso não roda no GitHub Pages e só tem execução local. A partir da raiz do repositório:

~~~bash
python3 -m pip install -r project3/src/app/requirements.txt
export P3_LLM_PROVEDOR=claude_cli   # ou P3_LLM_API_KEY=..., ou Ollama (ver src/llm/README.md)
streamlit run project3/src/app/app.py
# abrir http://localhost:8501
~~~

Sem um provedor de LLM configurado, só o sistema `grafo` (votação entre casos vizinhos) dá resposta real. Os outros caem numa sugestão de exemplo fixa. Detalhes em [`src/app/README.md`](src/app/README.md).

O notebook [`pipelines/notebooks/pipeline_projeto3_app.ipynb`](pipelines/notebooks/pipeline_projeto3_app.ipynb) roda o mesmo motor em consultas de exemplo e mostra o subgrafo e a evidência de um caso de origem.

## Metodologia

O Projeto 3 ataca o gargalo do [Projeto 2](../project2/README.md): o CRF encontrava só 28 das 224 menções do gabarito, porque aprendeu com um silver gerado pelas regras do P1. A solução foi trocar o professor:

1. Um **LLM (professor)** extrai menções tipadas de parte do MultiCaRe.
2. Um **modelo pequeno (aluno)** é treinado com essas extrações (destilação) e processa o resto do corpus sem custo de LLM.
3. As etapas de relações e de montagem do P2 geram os grafos, sem alteração.
4. Uma **aplicação de diagnóstico diferencial com RAG** busca casos parecidos nos grafos e sugere diagnósticos citando os casos de origem.

~~~mermaid
flowchart LR
    C["MultiCaRe completo"] --> L["Etapa 2: LLM professor<br/>menções tipadas"]
    M["MACCROBAT"] --> L
    L --> A["Etapa 3: aluno<br/>destilação"]
    A --> G["Etapa 4: grafos<br/>relações + montagem do P2"]
    G --> N["Etapa 5: normalização<br/>léxico + SapBERT → MeSH"]
    N --> R["Etapa 7: diagnóstico<br/>diferencial com RAG"]
    L --> V1["Etapa 6: avaliação<br/>P1 × P2 × P3"]
    A --> V1
    R --> V2["Etapa 8: avaliação<br/>top-k"]
~~~

O plano em linguagem simples está em [`docs/visao-geral.md`](docs/visao-geral.md), as tarefas e os contratos entre módulos em [`docs/tarefas.md`](docs/tarefas.md) e as regras contra vazamento de dados em [`docs/vazamento-de-dados.md`](docs/vazamento-de-dados.md).

### Divisão de Responsabilidades por Issue

| Frente | Etapas | Issue | Responsável | Código |
|---|---|---|---|---|
| **A. Dados e avaliação da extração** | 1, 4 e 6 | [#47](https://github.com/caiomelloni/PNL-CGGJL/issues/47) | George Henrique de Lima Sá | [`src/dados`](src/dados/), [`src/avaliacao`](src/avaliacao/) |
| **B. Professor e destilação** | 2 e 3 | [#48](https://github.com/caiomelloni/PNL-CGGJL/issues/48) | Caio Melloni | [`src/llm`](src/llm/), [`src/professor`](src/professor/), [`src/aluno`](src/aluno/) |
| **C. Normalização e avaliação do diagnóstico** | 5 e 8 | [#49](https://github.com/caiomelloni/PNL-CGGJL/issues/49) | Lucas Guarnieri | [`src/normalizacao`](src/normalizacao/), [`src/avaliacao_diagnostico`](src/avaliacao_diagnostico/) |
| **D. Motor de diagnóstico** | 7 | [#50](https://github.com/caiomelloni/PNL-CGGJL/issues/50) | Gabriel Lorhan R. Dourado | [`src/diagnostico`](src/diagnostico/) |
| **E. Interface e visualizador** | 7 | [#51](https://github.com/caiomelloni/PNL-CGGJL/issues/51) | João Vitor G. Oliveira | [`src/app`](src/app/), visualizador |

Cada módulo tem um README com os comandos para rodar, as entradas e saídas e os resultados.

**Etapa 1 — dados e divisão.** O MultiCaRe completo (v3.0.1) tem 98.641 casos em 76.137 artigos. O MACCROBAT tem 200 relatos anotados à mão, convertidos para o contrato de menções do P2 com um mapeamento de tipos escrito à mão ([`mapa_maccrobat.csv`](src/dados/mapa_maccrobat.csv)). [`divisoes.csv`](data/divisoes.csv) separa treino, validação e teste **por artigo**, com semente fixa: casos do mesmo artigo nunca ficam em partições diferentes, e os 8 casos do gabarito do P2 estão sempre em `teste`. Prompts, hiperparâmetros e limiares foram ajustados só na `validacao`.

**Etapa 2 — professor.** Toda chamada de LLM passa por um cliente comum ([`src/llm`](src/llm/)), que guarda as respostas em cache em disco e troca de provedor (API da Anthropic, CLI do Claude Code ou Ollama) por variável de ambiente. O professor (`claude-sonnet-5-5`) recebe trechos de frases inteiras e devolve, em JSON, o texto, o tipo e a polaridade de cada menção. O prompt ([`prompts/extracao.md`](src/professor/prompts/extracao.md)) traz as definições dos 10 tipos do guia de anotação e exemplos few-shot do treino do MACCROBAT. O LLM não devolve offsets. A ancoragem procura o texto no trecho e descarta como alucinação o que não existe:

~~~python
ocorrencias = list(padrao(alvo).finditer(trecho))
if not ocorrencias:
    alucinacoes.append({"texto": alvo, "tipo": tipo, "motivo": "nao_encontrado"})
    continue
~~~

Também testamos a quebra de frases em proposições antes da extração, conforme proposto no material da disciplina.

**Etapa 3 — aluno.** O rótulo BIO de cada palavra carrega o tipo e a polaridade (`B-Symptom-absent`), então um único classificador de tokens gera menções tipadas completas. Comparamos dois alunos com a mesma rotulagem: o CRF do P2 retreinado com os rótulos do professor e o BioBERT (`dmis-lab/biobert-base-cased-v1.2`) com *fine-tuning*. O treino usa só casos de `treino`, e a função que monta o conjunto falha se receber um caso de teste. O modelo treinado está no release [`p3-aluno-bert-v1`](https://github.com/caiomelloni/PNL-CGGJL/releases/tag/p3-aluno-bert-v1).

**Etapa 4 — grafos.** [`grafo_corpus.py`](src/dados/grafo_corpus.py) encadeia o classificador de relações e a montagem do P2 em lotes de 500 casos, com retomada. O código do P2 é importado, não copiado.

**Etapa 5 — normalização.** O léxico do P2 responde primeiro (casamento exato e siglas definidas no caso). O que ele não conhece vai para o vizinho mais próximo no espaço de embeddings do SapBERT, sobre os ~171 mil termos dos gazetteers MeSH e anatômico do P1. Abaixo do limiar de similaridade (0,78), a menção fica sem código. O limiar foi calibrado sem o gabarito: escondemos 5.000 sinônimos do MeSH do índice e pegamos o ponto em que o vizinho mais próximo passa a errar mais do que acertar. Nos grafos da amostra, a normalização roda antes da montagem, e 54,5% dos nós clínicos ficam com código.

**Etapa 6 — avaliação da extração.** [`extracao.py`](src/avaliacao/extracao.py) reusa as métricas do P2 e compara P1, P2, professor e aluno no gabarito do P2 e no teste do MACCROBAT, com colunas extras de alucinações, segundos e custo por caso.

**Etapa 7 — diagnóstico diferencial.** A consulta é montada a partir do grafo, e não do texto, porque o texto quase sempre já nomeia o diagnóstico. Só entram sintomas, achados e resultados de exame, com a polaridade preservada. É uma lista do que pode entrar, e não do que deve sair:

~~~python
TIPOS_PERMITIDOS = frozenset({"Symptom", "Finding", "ExamResult"})
~~~

A busca combina similaridade de códigos MeSH (65%) e textual (35%) e sempre remove os casos do mesmo artigo do caso testado. O motor tem cinco sistemas, com a mesma assinatura `sugerir(consulta, k=5, sistema=...)`:

| `sistema` | Como funciona |
|---|---|
| `grafo` | Sem LLM: os casos vizinhos votam nos seus diagnósticos, com peso pela similaridade |
| `llm` | Sem busca: o LLM recebe só a consulta e mede o que ele sabe de memória |
| `rag_texto` | O LLM recebe o texto integral dos casos vizinhos |
| `rag_grafo` | **Proposta principal:** o LLM recebe os achados e diagnósticos dos vizinhos, tirados do grafo |
| `rag_grafo_p2` | `rag_grafo` com o grafo do P2, para medir se um grafo melhor gera um diagnóstico melhor |

No RAG, o LLM devolve uma lista ordenada em JSON e cada item cita os casos de origem. O motor descarta citações a casos que não foram recuperados, e cada diagnóstico sugerido é normalizado para MeSH pela Etapa 5.

**Etapa 8 — avaliação do diagnóstico.** Para cada caso de teste com um `Diagnosis` codificado, escondemos o diagnóstico e verificamos se o código certo aparece entre as sugestões (top-1, top-3, top-5 e MRR). Há também um acerto hierárquico (pai ou filho na árvore MeSH), reportado à parte. Testes automáticos falham se o nome ou o código do diagnóstico aparecer na consulta ou se alguma fonte citada for do mesmo artigo.

### Confronto com Trabalho Anterior

As três versões foram medidas no mesmo gabarito de 8 casos do P2. A tabela completa está em [Resultados](#resultados).

* **Fronteiras das menções:** o gargalo do P2 foi resolvido. A revocação exata vai de 0,05 (P2) e 0,11 (P1) para 0,91 (professor) e 0,86 (aluno). O F1 por sobreposição vai de 0,21 (P2) e 0,33 (P1) para 0,65.
* **Pipeline ponta a ponta:** no P2, as Etapas 3 e 4 só eram boas com as menções do gabarito. No modo ponta a ponta o P2 ficava abaixo do P1. Com as menções do P3, o pipeline completo supera os dois: Macro-F1 de tipos 0,53–0,57 (contra 0,10 do P2 e 0,18 do P1) e F1 de relações 0,34 (contra 0,09 e 0,10), em casamento exato.
* **Grafo:** com menções suficientes, o grafo dos 8 casos passa de 44 nós e 35 arestas (P2) para cerca de 410 nós e 500 arestas, com grau médio de 2,45 (P2: 1,59).
* **Aluno × professor:** o aluno perde 0,03 de F1 exato para o professor (0,58 contra 0,61) e roda em 0,13 s por caso, contra 19 s, sem custo de LLM.
* **Custo da mudança:** a extração deixa de ser só regras e modelos clássicos e passa a depender de uma rodada de LLM paga (ou de cota de assinatura) e de GPU para treinar o aluno.

## Trabalhos Estudados

* **Hinton, Vinyals & Dean (2015):** destilação de conhecimento, em que um modelo pequeno aprende a imitar as saídas de um modelo maior. É a ideia da Etapa 3. Aqui o aluno aprende com os rótulos finais do professor, e não com probabilidades.
* **Lee et al. (2020), BioBERT:** BERT pré-treinado em PubMed e PMC. É a base do aluno.
* **Liu et al. (2021), SapBERT:** embeddings treinados para aproximar sinônimos do UMLS, feitos para *entity linking* biomédico. Usado na normalização.
* **Lewis et al. (2020), RAG:** geração aumentada por recuperação. A aplicação aplica a ideia com o grafo como base recuperada, o que permite esconder o diagnóstico da consulta.
* **Caufield et al. (2019), MACCROBAT:** corpus de relatos de caso com anotação manual de entidades. Serviu de exemplos para o prompt, de gabarito de validação e de teste fora do MultiCaRe.
* **Brown et al. (2020):** aprendizado *few-shot* por exemplos no prompt, comparado com *zero-shot* na Etapa 2.

## Fonte de Dados Adicionais

* **MACCROBAT2020** ([figshare](https://figshare.com/articles/dataset/MACCROBAT2018/9764942), CC BY 4.0): 200 relatos de caso clínico anotados à mão (140 treino, 30 validação, 30 teste), 17.739 menções convertidas. O MACCROBAT não separa `Finding` de `Sign_symptom`. As negações anotadas viraram `polaridade=absent`, e as relações dele não foram usadas, porque não correspondem às nossas.
* **MeSH 2026** (NLM): vocabulário dos códigos dos nós `Concept`. O XML dos descritores dá a árvore usada no acerto hierárquico da Etapa 8.
* **MultiCaRe completo** (v3.0.1, Zenodo `20416562`): os projetos anteriores usavam só a amostra de 56 casos. O `metadata.csv` traz o ano de publicação, o que permite separar os casos publicados depois da data de corte do LLM.

## Modelo Lógico

O modelo de grafo de propriedades é o mesmo do [Projeto 2](../project2/README.md#modelo-lógico). Os grafos do P3 seguem o mesmo contrato de nós e arestas e abrem nas mesmas ferramentas.

![Modelo lógico do grafo de conhecimento clínico](../project2/assets/images/modelo-logico.svg)

## Análises que podem ser realizadas

* **Diagnóstico diferencial por casos parecidos:** a aplicação deste projeto. A partir de um conjunto de sintomas e achados, recupera os casos mais parecidos e propõe diagnósticos com a evidência de cada um.
* **Achados negados como evidência:** a polaridade vem do LLM e do aluno com F1 `absent` de 0,75–0,87. Isso permite consultas como "febre presente e sopro ausente", e a busca do motor usa essa informação.
* **Comparação entre extratores:** o mesmo caso existe em quatro grafos (P1, P2, professor e aluno). O visualizador permite ver lado a lado o que cada abordagem encontrou.
* **Concordância entre professor e aluno:** onde o aluno discorda do professor nos casos em que os dois rodaram, temos candidatos a revisão manual ou a mais exemplos de treino.
* **Auditoria:** cada nó e cada aresta mantêm os spans e o `evidence_text`, e a aplicação mostra esse trecho para cada caso citado.

## Ferramentas

| Ferramenta | Uso |
|---|---|
| Python 3.10+ e o pipeline do P2 | Relações, montagem e métricas, importados sem cópia |
| Claude (`claude-sonnet-5-5`), SDK `anthropic` e CLI do Claude Code | Professor (Etapa 2) e LLM do RAG (Etapa 7) |
| Ollama | Provedor local alternativo do cliente LLM |
| PyTorch + Hugging Face Transformers | *Fine-tuning* do BioBERT (aluno), GPU MPS de um MacBook |
| sklearn-crfsuite | CRF do P2 retreinado como aluno de comparação |
| SapBERT + sentence-transformers | Embeddings da normalização e da busca semântica |
| scikit-learn | TF-IDF da busca e classificador de relações do P2 |
| Streamlit + Graphviz | Aplicação de diagnóstico e subgrafo dos casos de origem |
| Cytoscape.js | Visualizador com a aba Projeto 3, publicado no GitHub Pages |
| `unittest` | Testes de contrato, de vazamento e com provedor de LLM falso, sem rede |

## Resultados

Os números vêm de [`data/resultados/`](data/resultados/).

**Etapa 2 — professor.** Na validação, contra o gabarito humano de 30 documentos do MACCROBAT ([`few_shot.csv`](data/resultados/few_shot.csv), [`quebra_frases.csv`](data/resultados/quebra_frases.csv)):

| Configuração | F1 exato | F1 sobreposição | Acerto de tipo | F1 `absent` | US$/caso |
|---|---:|---:|---:|---:|---:|
| zero-shot, direta | 0,572 | 0,829 | 0,566 | 0,726 | 0,061 |
| **few-shot, direta** (escolhida) | **0,604** | **0,834** | **0,589** | **0,745** | 0,063 |
| zero-shot, proposições | 0,571 | 0,827 | 0,565 | 0,744 | 0,107 |

Quebrar em proposições não melhorou o F1 e custou 77% mais. O professor rodou em 117 casos: os 17 de teste e validação da amostra e N = 100 de treino. Em 10.823 menções, nenhuma foi descartada como alucinação. A rodada de treino levou 56 min e custou o equivalente a US$ 6,42 na API, pagos com cota da assinatura. No mesmo ritmo, rodar o professor nos ~10 mil casos de teste do MultiCaRe levaria ~94 h e ~US$ 650.

**Etapa 3 — aluno.** Curva de aprendizado na validação do MACCROBAT ([`curva_aluno.csv`](data/resultados/curva_aluno.csv)):

| Aluno | Casos de treino | F1 exato | F1 sobreposição | Acerto de tipo | F1 `absent` |
|---|---:|---:|---:|---:|---:|
| CRF | 10 | 0,374 | 0,670 | 0,291 | 0,317 |
| CRF | 99 | 0,488 | 0,768 | 0,434 | 0,571 |
| BioBERT | 10 | 0,551 | 0,809 | 0,575 | 0,429 |
| BioBERT | 25 | 0,564 | 0,823 | 0,575 | 0,707 |
| **BioBERT** | **99** | **0,579** | **0,833** | **0,584** | **0,735** |

O BioBERT supera o CRF em todas as medidas e chega perto do próprio professor (F1 exato 0,604) com só 99 casos. Acima de 25 casos ele quase não melhora, então mais rótulos do professor não devem mudar muito o resultado.

**Etapa 6 — comparação da extração.** Gabarito do P2, 8 casos, 224 menções e 193 relações ([`extracao.csv`](data/resultados/extracao.csv)):

| Sistema | Menções P | Menções R | Menções F1 | F1 sobrep. | Macro-F1 tipos | F1 `absent` | Relações F1 | Nós / arestas | s/caso | US$/caso |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Regras P1 | 0,397 | 0,112 | 0,174 | 0,335 | 0,177 | 1,000 | 0,103 | 85 / 87 | — | 0 |
| P2 (CRF) | 0,429 | 0,054 | 0,095 | 0,206 | 0,100 | 1,000 | 0,091 | 44 / 35 | — | 0 |
| **Professor (LLM)** | **0,453** | **0,911** | **0,605** | **0,647** | **0,571** | 0,750 | 0,340 | 415 / 501 | 19,4 | 0,037 |
| **Aluno (BioBERT)** | 0,434 | 0,857 | 0,577 | 0,646 | 0,533 | **0,824** | **0,342** | 410 / 503 | **0,13** | **0** |

Casamento exato, exceto na coluna "F1 sobrep.". O F1 `absent` de 1,000 do P1 e do P2 foi medido sobre as poucas menções que eles encontraram, e não é comparável. No teste do MACCROBAT (30 documentos, 2.434 menções), o aluno tem F1 exato de 0,59, F1 por sobreposição de 0,85 e F1 `absent` de 0,87.

A revocação agora é alta, e o limite passou a ser a precisão: professor e aluno marcam cerca de 450 menções onde o gabarito tem 224. Parte disso pode ser menção correta que o gabarito não marcou, mas não verificamos caso a caso.

**Etapa 5 — normalização.** Acurácia de código nas 130 menções do gabarito do P2 que têm código ([`normalizacao.csv`](data/resultados/normalizacao.csv)):

| Sistema | Acurácia | Acurácia hierárquica | Precisão | Cobertura |
|---|---:|---:|---:|---:|
| Léxico do P2 | 0,885 | 0,892 | 0,966 | 0,915 |
| SapBERT | 0,646 | 0,677 | 0,824 | 0,785 |
| **Léxico do P2 + SapBERT** | **0,915** | **0,923** | 0,952 | **0,962** |

A combinação foi escolhida depois de ver essa tabela, ou seja, no conjunto de teste. O limiar não foi. O SapBERT sozinho perde para o léxico em parte porque o gabarito segue a convenção do léxico, que é o código da palavra principal ("Chest X-rays" → Chest). Quando o SapBERT acerta um conceito mais específico ("fall in blood pressure" → Hypotension), ele conta como erro.

**Etapa 8 — diagnóstico.**

Medida nos grafos da amostra. Dos 15 casos de `teste`, 10 têm um `Diagnosis` presente com código MeSH e entram na avaliação. A base de busca são os outros 41 casos da amostra, iguais para os grafos do P2 e do P3. Os sistemas com LLM usaram `claude-sonnet-5-5`, e a busca semântica usou `all-MiniLM-L6-v2` ([`diagnostico.csv`](data/resultados/diagnostico.csv)):

| Sistema | Top-1 | Top-5 | MRR | Top-5 hierárquico | Casos sem sugestão |
|---|---:|---:|---:|---:|---:|
| `grafo` (votação, sem LLM) | 0,0 | 0,1 | 0,03 | 0,3 | 0 |
| `llm` (só memória) | **0,2** | 0,2 | **0,20** | 0,2 | 0 |
| `rag_texto` | **0,2** | **0,2** | **0,20** | **0,4** | 1 |
| `rag_grafo` (grafo do P3) | 0,1 | 0,1 | 0,10 | 0,3 | 2 |
| `rag_grafo_p2` (grafo do P2) | 0,1 | 0,1 | 0,10 | 0,1 | 6 |

Com 10 casos, cada 0,1 é um caso, então a tabela não separa os sistemas com segurança. Ela mostra três coisas:

* **O grafo do P3 alimenta o RAG melhor que o do P2.** Com o grafo do P2, o LLM não encontrou apoio nos vizinhos e não sugeriu nada em 6 dos 10 casos. Com o do P3, isso aconteceu em 2. No acerto hierárquico, o `rag_grafo` acerta 3 casos, contra 1 do `rag_grafo_p2`.
* **A base é pequena demais para o RAG superar a memória do LLM.** O prompt manda citar um caso recuperado para cada sugestão. Com só 41 casos na base, raramente existe um caso parecido, e o RAG devolve menos sugestões. O próximo passo é montar a base com o aluno sobre o corpus de treino (~79 mil casos, a ~0,13 s por caso).
* **A memorização não pôde ser medida.** Nenhum dos casos de teste da amostra foi publicado depois de 2025, então o recorte por data de corte do LLM ficou vazio.

Os dois testes de vazamento passaram nos dados reais: nenhuma consulta contém o nome ou o código do diagnóstico, e nenhuma fonte citada é do mesmo artigo do caso testado. A resposta certa vem do grafo extraído, e não de anotação manual, então erros de extração e de normalização viram erros do gabarito. Por exemplo, "gastric duplication cyst" recebeu o código anatômico do estômago, pela convenção do léxico.

Para reproduzir (com o índice SapBERT e o cliente LLM configurados):

~~~bash
python -m project3.src.normalizacao.normalizacao csv --entrada <menções da amostra> \
    --saida <menções normalizadas> --corpus project1/data/case_texts.csv
python -m project3.src.dados.grafo_corpus gerar --mencoes <menções normalizadas> \
    --corpus project1/data/case_texts.csv --sobrescrever
python -m project3.src.diagnostico.lote --aceitar-amostra --modelo-embeddings sentence-transformers/all-MiniLM-L6-v2
python -m project3.src.avaliacao_diagnostico.avaliar
~~~

As menções da amostra são as do professor nos 39 casos de `treino` e as do aluno nos 17 de `teste` e `validacao`. As respostas do LLM estão no cache versionado, então o lote roda de novo sem chamar o LLM.

**Exemplo de grafo** (trecho de `PMC5137649_01`, [nós](data/processed/grafo/aluno/PMC5137649_01-nodes.csv) e [arestas](data/processed/grafo/aluno/PMC5137649_01-edges.csv)).

O mesmo achado de texto ("malignancy") vira tipos diferentes conforme o extrator: o P2 (CRF) marca como `Finding` revelado pelo exame; o P3 (professor/aluno) marca como `Diagnosis` direto do paciente — ambos ausentes (`polarity=absent`), mas em lugares distintos do grafo.

```mermaid
graph LR
  subgraph P2["Grafo P2 (CRF + regras)"]
    P1a["Patient<br/>case PMC5137649_01"] -->|HAS_SYMPTOM| S1a["Symptom<br/>right flank and lower<br/>quadrant abdominal pain"]
    P1a -->|HAS_FINDING| F1a["Finding<br/>cyst"]
    F1a -->|LOCATED_IN| A1a["AnatomicalSite<br/>pancreatic"]
    F1a -->|LOCATED_IN| A2a["AnatomicalSite<br/>stomach"]
    P1a -->|UNDERWENT_EXAM| E3a["Exam<br/>FNA"]
    E3a -->|REVEALS| F2a["Finding (absent)<br/>malignancy"]
    P1a -->|DIAGNOSED_WITH| D1a["Diagnosis<br/>mucinous pancreatic<br/>cystic neoplasm"]
  end

  subgraph P3["Grafo P3 (professor/aluno)"]
    P1b["Patient<br/>case PMC5137649_01"] -->|HAS_SYMPTOM| S1b["Symptom<br/>right flank and lower<br/>quadrant abdominal pain"]
    P1b -->|UNDERWENT_EXAM| E2b["Exam<br/>contrast enhanced CT"]
    E2b -->|REVEALS| F1b["Finding<br/>cystic lesion<br/>(mesh D018297)"]
    F1b -->|LOCATED_IN| A1b["AnatomicalSite<br/>stomach"]
    F1b -->|LOCATED_IN| A2b["AnatomicalSite<br/>body/tail of the pancreas"]
    P1b -->|DIAGNOSED_WITH| D1b["Diagnosis (absent)<br/>malignancy"]
  end
```

O P3 também junta mais menções do mesmo achado num só nó (`stomach` aparece em 9 trechos diferentes do relato, contra 4 no P2) e usa um local anatômico mais específico (`body/tail of the pancreas` em vez de só `pancreatic`) — reflexo de menções extraídas pelo professor/aluno (LLM e BERT) em vez de CRF.

### Aplicação

O usuário digita sintomas e achados, em texto livre ou numa tabela, e marca os que estão ausentes. O botão "carregar caso de exemplo" preenche o formulário com a consulta de um caso de teste. A aplicação mostra os 5 diagnósticos sugeridos com pontuação. Para cada um, lista os casos de origem com os achados e o trecho do relato que os sustenta. O subgrafo do caso fica no detalhe "Ver estrutura técnica". A seção "Comparar outros sistemas" roda a mesma consulta nos outros sistemas do motor.

![Consulta preenchida com sintomas e achados](assets/images/app-consulta.png)

![Lista de diagnósticos sugeridos com pontuação](assets/images/app-sugestoes.png)

![Evidência de um caso de origem: achados e trecho do relato](assets/images/app-evidencia.png)

## Como Modelos de Linguagem foram Usados

* **Extração (professor):** `claude-sonnet-5-5`, few-shot, extrai texto, tipo e polaridade das menções. Cada menção é ancorada no texto original. As que não existem no texto são descartadas e contadas como alucinação.
* **Destilação:** as extrações do professor em 100 casos de treino são os dados de treino do aluno (BioBERT), que processa o resto do corpus sem LLM.
* **Normalização:** embeddings do SapBERT ligam a menção ao termo MeSH mais próximo quando o léxico não conhece a menção.
* **Diagnóstico (RAG):** o LLM recebe a consulta e os achados e diagnósticos dos casos recuperados do grafo. Ele devolve uma lista ordenada de diagnósticos em JSON, cada um citando os casos de origem.
* **Controle de custo e reprodutibilidade:** todas as chamadas passam por um cliente com cache em disco. O cache da Frente B está versionado, então o professor roda de novo sem chamar o LLM.

Assistentes de IA (Claude) também foram usados no apoio à programação: implementação, revisão de código, testes e redação da documentação. A definição das etapas, a validação dos resultados e as decisões de avaliação foram feitas pelos integrantes do grupo.

## Referências Bibliográficas

* Brown, T. B. et al. (2020). Language Models are Few-Shot Learners. *Advances in Neural Information Processing Systems*, 33, 1877–1901.
* Caufield, J. H. et al. (2019). A Comprehensive Typing System for Information Extraction from Clinical Narratives. *medRxiv* 19009118. https://doi.org/10.1101/19009118
* Devlin, J., Chang, M.-W., Lee, K., & Toutanova, K. (2019). BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding. *Proceedings of NAACL-HLT 2019*, 4171–4186.
* Hinton, G., Vinyals, O., & Dean, J. (2015). Distilling the Knowledge in a Neural Network. *arXiv:1503.02531*.
* Lee, J. et al. (2020). BioBERT: a pre-trained biomedical language representation model for biomedical text mining. *Bioinformatics*, 36(4), 1234–1240.
* Lewis, P. et al. (2020). Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks. *Advances in Neural Information Processing Systems*, 33, 9459–9474.
* Liu, F., Shareghi, E., Meng, Z., Basaldella, M., & Collier, N. (2021). Self-Alignment Pretraining for Biomedical Entity Representations. *Proceedings of NAACL-HLT 2021*, 4228–4238.
* Nievas Offidani, M., Roffet, F., González Galtier, M. C., Massiris, M., & Delrieux, C. (2025). An Open-Source Clinical Case Dataset for Medical Image Classification and Multimodal AI Applications. *Data*, 10(8), 123. https://doi.org/10.3390/DATA10080123
* National Library of Medicine. *MeSH XML Data Files*. https://www.nlm.nih.gov/mesh/xmlmesh.html
* Wolf, T. et al. (2020). Transformers: State-of-the-Art Natural Language Processing. *Proceedings of EMNLP 2020: System Demonstrations*, 38–45.
* Santanchè, A. *nlp2learn — Projeto 3 (2026)*. https://github.com/santanche/nlp2learn
