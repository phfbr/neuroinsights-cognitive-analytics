# NeuroInsights | Clinical & Cognitive Intelligence

### Análise exploratória de desempenho cognitivo com Python, Power BI e dados públicos do NHANES

O **NeuroInsights** é um projeto de análise de dados voltado à exploração de indicadores de desempenho cognitivo em adultos com 60 anos ou mais, utilizando informações públicas do **National Health and Nutrition Examination Survey (NHANES)**, disponibilizadas pelo Centers for Disease Control and Prevention (CDC).

O objetivo é transformar dados de avaliações cognitivas em informações acessíveis, por meio de um processo estruturado de extração, tratamento, validação, modelagem e visualização.

O projeto integra **Python, estatística descritiva, modelagem dimensional, DAX e Power BI**, resultando em um dashboard interativo composto por três páginas.

---

## O que os dados mostram

Amostra de 3.472 participantes com 60 anos ou mais, nos ciclos 2011-2012 e 2013-2014.

1. **A pontuação média cai com a idade nos seis testes.** No DSST (velocidade de processamento), vai de 49,2 entre 60 e 69 anos para 42,9 entre 70 e 79 e 37,7 a partir dos 80. Na evocação tardia, de 6,33 para 5,58 e 4,41.
2. **A diferença por escolaridade é maior que a diferença por idade.** No DSST, a média é 25,4 para quem estudou até antes do 9º ano (sistema dos EUA) e 55,6 para quem concluiu a faculdade. A distância aparece também dentro da mesma faixa etária: 27,3 contra 61,6 entre 60 e 69 anos.
3. **Faltam mais dados justamente entre os mais velhos.** A taxa de registro é de 92,1% entre 60 e 69 anos e de 81,7% a partir dos 80. Comparar as faixas sem considerar isso pode distorcer a leitura.
4. **O segundo ciclo tem coleta mais completa:** 93,0% das avaliações registradas, contra 86,1% no primeiro. O DSST é o teste com menos registros (86,8%).

Médias por escolaridade no DSST:

| Escolaridade | 60-69 anos | 70-79 anos | 80 anos ou mais |
|---|---:|---:|---:|
| Antes do 9º ano | 27,3 | 23,5 | 23,0 |
| 9º ao 11º ano | 38,1 | 36,7 | 30,7 |
| Ensino médio completo | 47,7 | 43,0 | 37,5 |
| Faculdade incompleta ou curso de 2 anos | 54,5 | 48,3 | 40,7 |
| Faculdade completa | 61,6 | 51,5 | 44,8 |

**Cuidados na leitura:** são médias da amostra, sem os pesos do NHANES, e não representam a população dos Estados Unidos. As diferenças são associações, não causa, e não servem para diagnóstico. Os números foram calculados a partir das tabelas em `dados/tratados/gold/`.

---

## 1. Objetivos

- Explorar o desempenho cognitivo por características demográficas.
- Analisar a distribuição das pontuações dos instrumentos cognitivos.
- Investigar a disponibilidade e a completude dos registros.
- Comparar indicadores descritivos entre os ciclos de pesquisa.
- Construir uma solução analítica reproduzível e documentada.
- Apresentar informações de maneira clara e visualmente acessível.

## 2. Fonte de dados

**Fonte:** National Health and Nutrition Examination Survey (NHANES) — CDC.

**Ciclos utilizados:**
- 2011–2012
- 2013–2014

**Arquivos originais:**
- `CFQ_G.xpt` — avaliações cognitivas, ciclo 2011–2012.
- `CFQ_H.xpt` — avaliações cognitivas, ciclo 2013–2014.
- `DEMO_G.xpt` — informações demográficas, ciclo 2011–2012.
- `DEMO_H.xpt` — informações demográficas, ciclo 2013–2014.

Fonte oficial: https://www.cdc.gov/nchs/nhanes/

Os dados foram integrados utilizando o identificador de participante `SEQN`, com procedimentos de auditoria, verificação de chaves e validação das pontuações.

## 3. Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| Python | Extração, auditoria, tratamento e validação |
| Pandas | Manipulação e transformação dos dados |
| Parquet | Armazenamento das bases processadas |
| Power BI | Desenvolvimento do dashboard |
| Power Query | Preparação e integração no modelo analítico |
| DAX | Indicadores, estatísticas e insights dinâmicos |
| Git e GitHub | Versionamento e documentação |

## 4. Pipeline de dados

O processamento foi organizado em etapas:

**Extração → Auditoria → Validação → Integração → Tratamento → Modelagem → Visualização**

### Camada de dados brutos

Importação dos arquivos públicos originais do NHANES, preservando a estrutura das fontes.

### Camada Silver

Integração dos ciclos, padronização das variáveis, tratamento dos registros e validação da consistência das informações.

### Camada Gold

Construção de um modelo dimensional para consumo no Power BI, com tabelas de participantes, ciclos, testes, avaliações e informações de amostragem.

**Tabelas principais:**

- `dim_participante`
- `dim_ciclo`
- `dim_teste`
- `dim_amostragem`
- `fato_avaliacao`

## 5. Visão geral da base

| Indicador | Resultado |
|---|---:|
| Participantes únicos | 3.472 |
| Instrumentos/avaliações cognitivas | 6 |
| Avaliações potenciais | 20.832 |
| Avaliações com pontuação registrada | 18.671 |
| Avaliações sem pontuação registrada | 2.161 |
| Taxa geral de registro | 89,63% |

Os indicadores representam a base analítica processada para este projeto, não estimativas populacionais dos Estados Unidos.

## 6. Instrumentos cognitivos analisados

O projeto contempla seis medidas cognitivas:

1. CERAD — Recordação imediata, tentativa 1.
2. CERAD — Recordação imediata, tentativa 2.
3. CERAD — Recordação imediata, tentativa 3.
4. CERAD — Evocação tardia.
5. Fluência verbal — Animais.
6. Digit Symbol Substitution Test (DSST).

Esses instrumentos exploram diferentes aspectos da cognição, incluindo memória verbal, fluência semântica e velocidade de processamento.

**Importante:** como os instrumentos possuem escalas diferentes, suas pontuações brutas não devem ser comparadas diretamente como se representassem uma única medida cognitiva.


## 7. Dashboard interativo

O dashboard NeuroInsights possui três páginas interativas.

### Página 1 - Visão Geral

Apresenta os principais indicadores da amostra, a distribuição dos participantes e a disponibilidade das avaliações cognitivas.

![Dashboard - Visão Geral](docs/imagens/01-visao-geral.png)

### Página 2 - Desempenho Cognitivo

Explora pontuações, estatísticas descritivas, distribuições e diferenças entre grupos demográficos.

![Dashboard - Desempenho Cognitivo](docs/imagens/02-desempenho-cognitivo.png)

### Página 3 - Análise por Teste

Apresenta indicadores específicos de cada instrumento, perfil cognitivo e insights dinâmicos.

![Dashboard - Análise por Teste](docs/imagens/03-analise-por-teste.png)

**Arquivo Power BI:** `powerbi/neuroinsights-cognitive-analytics.pbix`


## 8. Principais indicadores DAX

O dashboard utiliza medidas dinâmicas para calcular:

- Total de participantes e avaliações.
- Avaliações registradas e não registradas.
- Taxa de registro por instrumento.
- Pontuação média e mediana.
- Desvio-padrão.
- Distribuição e frequência das pontuações.
- Pontuação mais frequente.
- Comparação descritiva entre ciclos.
- Destaques por faixa etária e grupo demográfico.

As medidas respondem aos filtros disponíveis no dashboard, respeitando o contexto analítico de cada visual.

## 9. Metodologia e limitações

Este projeto possui finalidade **exploratória e descritiva**.

- Os ciclos NHANES utilizados são pesquisas transversais; as comparações entre ciclos não representam acompanhamento longitudinal dos mesmos indivíduos.
- As pontuações dos instrumentos cognitivos possuem escalas e interpretações distintas.
- Diferenças entre grupos podem estar associadas a idade, escolaridade e outros fatores não controlados.
- As estatísticas apresentadas no dashboard são descritivas da amostra analítica.
- A realização de inferências populacionais exige aplicação adequada dos pesos amostrais, estratos e unidades primárias de amostragem do NHANES.
- Os resultados não constituem diagnóstico clínico nem permitem concluir, isoladamente, a presença de comprometimento cognitivo.

## 10. Estrutura do projeto

```text
NeuroInsights/
├── dados/
│   ├── brutos/
│   ├── qualidade/
│   └── tratados/
│       └── gold/
├── docs/
├── powerbi/
│   └── neuroinsights-cognitive-analytics.pbix
├── scripts/
│   ├── 01_download_nhanes.py
│   ├── ...
│   └── 16_auditoria_amostragem.py
├── requirements.txt
├── .gitignore
└── README.md
```

## 11. Execução do projeto

Clone o repositório e crie um ambiente virtual Python:

```bash
python -m venv .venv
```

Ative o ambiente no Windows:

```powershell
.\.venv\Scripts\Activate.ps1
```

Instale as dependências:

```bash
pip install -r requirements.txt
```

Os scripts numerados na pasta `scripts/` documentam as etapas de obtenção, auditoria, processamento e modelagem dos dados.

A execução deve respeitar a sequência e os caminhos de entrada e saída definidos nos scripts. Consulte o código antes de reproduzir o pipeline em outro ambiente.

Para explorar o dashboard, abra o arquivo `.pbix` no Power BI Desktop.

## 12. Considerações finais

O NeuroInsights demonstra a aplicação de técnicas de análise e engenharia de dados a um conjunto de informações de saúde pública, desde a preparação das fontes até a construção de indicadores e visualizações interativas.

O projeto foi desenvolvido como iniciativa independente de portfólio, com foco em qualidade de dados, transparência metodológica, modelagem analítica e comunicação de resultados.

---

**Fonte dos dados:** CDC — National Health and Nutrition Examination Survey (NHANES).

**Projeto independente de análise de dados. Sem finalidade diagnóstica.**
