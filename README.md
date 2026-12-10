# Análise do Tratamento Materno da Sífilis em Casos de Sífilis Congênita no Piauí (2015–2025)

## Sobre o projeto
Este projeto analisa a adequação do tratamento materno nos casos notificados de sífilis congênita no estado do Piauí, utilizando dados do Sistema de Informação de Agravos de Notificação (SINAN), disponibilizados pelo DATASUS. O estudo investiga se o diagnóstico da sífilis durante o pré-natal é acompanhado pela realização do tratamento materno adequado, além de avaliar a evolução temporal dessa proporção.

A pesquisa foi desenvolvida em **R**, aplicando métodos estatísticos descritivos e não paramétricos.

---

## Objetivo
Analisar a adequação do tratamento materno segundo o momento do diagnóstico e investigar a tendência temporal da proporção de tratamentos adequados entre as gestantes diagnosticadas durante o pré-natal.

---

## Fonte dos dados
* **Fonte:** SINAN / DATASUS
* **Abrangência geográfica:** Estado do Piauí
* **Período geral:** 2015–2025
* **Período da análise temporal:** 2015–2024
* **Delineamento:** Estudo observacional, retrospectivo, descritivo e quantitativo

> **Nota:** Os registros analisados referem-se às notificações de casos de sífilis congênita, não representando a totalidade das gestantes diagnosticadas com sífilis no estado.

---

## Metodologia

### 1. Tratamento e organização dos dados
Os dados foram importados, limpos e organizados em **R**. Selecionaram-se as variáveis referentes ao ano da notificação, ao momento do diagnóstico materno, à classificação do tratamento materno e ao município de residência. Os registros classificados como ignorados ou sem informação válida foram tratados conforme os critérios específicos definidos para cada etapa analítica.

### 2. Análise descritiva
Foram calculadas frequências absolutas e relativas dos tratamentos adequados, inadequados e não realizados segundo o momento do diagnóstico materno, permitindo descrever a distribuição da assistência registrada.

### 3. Análise de tendência temporal
A avaliação temporal restringiu-se ao período de **2015 a 2024** e às mães cujo diagnóstico foi realizado durante o pré-natal. O ano de **2025** foi excluído dessa etapa por apresentar dados parciais (sujeitos a atualização e subnotificação recente). Para cada ano, calculou-se a proporção de tratamentos adequados entre os registros com informação válida sobre o tratamento.

* **Teste de Mann-Kendall:** Utilizado para avaliar a presença de tendência monotônica (crescente ou decrescente) nos percentuais anuais de tratamento adequado, adotando-se nível de significância de $\alpha = 5\%$:
  * $H_0$: Não há tendência monotônica na série temporal.
  * $H_1$: Existe tendência monotônica na série temporal.
* **Inclinação de Sen (*Sen's slope*):** Empregada para estimar a direção e a magnitude da variação anual típica da série, expressa em pontos percentuais por ano.

---

## Resultados

### Tratamento materno segundo o momento do diagnóstico
A análise descritiva evidenciou elevada frequência de tratamento inadequado ou não realizado entre os casos notificados de sífilis congênita. Entre as mães diagnosticadas durante o pré-natal, apenas **5,9%** receberam tratamento adequado, demonstrando que a detecção oportuna da infecção não tem se traduzido, na mesma proporção, em manejo terapêutico adequado.

### Evolução temporal do tratamento adequado (2015–2024)
Os percentuais anuais de tratamento materno adequado entre as gestantes diagnosticadas durante o pré-natal foram:

| Ano | Tratamento adequado (%) |
| :---: | :---: |
| 2015 | 1,9% |
| 2016 | 2,4% |
| 2017 | 4,4% |
| 2018 | 6,2% |
| 2019 | 10,7% |
| 2020 | 8,2% |
| 2021 | 4,7% |
| 2022 | 8,0% |
| 2023 | 5,4% |
| 2024 | 7,1% |

A série apresentou oscilações expressivas ao longo do decênio, atingindo o pico de **10,7%** em 2019, seguido de retração em 2020–2021 e recuperação parcial nos anos subsequentes.

### Resultados dos testes de tendência
* **Estatística $\tau$ de Mann-Kendall:** $0{,}42$
* **Valor-$p$:** $0{,}108$
* **Inclinação de Sen:** $+0{,}47$ ponto percentual por ano
* **Nível de significância:** $5\%$

O teste de Mann-Kendall não indicou evidência estatística suficiente para rejeitar $H_0$ ($p = 0{,}108 > 0{,}05$), não se confirmando tendência monotônica estatisticamente significativa no período. Embora a inclinação de Sen sugira um acréscimo mediano estimado de $+0{,}47$ ponto percentual ao ano, a instabilidade da série impede afirmar uma melhora sustentada.

---

## Discussão e Limitações

### Discussão
A baixa proporção de tratamentos adequados mesmo entre gestantes diagnosticadas no pré-natal aponta fragilidades importantes na continuidade do cuidado e na efetividade da linha de atenção materno-infantil. A ausência de tendência significativa ($p > 0{,}05$) reforça a necessidade de investigar gargalos operacionais entre o diagnóstico e a conclusão do esquema terapêutico.

### Limitações
* A base contempla apenas notificações de sífilis congênita, não abrangendo todas as gestantes com sífilis no Piauí.
* Os dados referentes a 2025 são parciais (consolidados até julho) e sujeitos a revisão.
* Os percentuais anuais podem apresentar diferentes graus de variabilidade em função do tamanho amostral de cada ano.
* O teste de Mann-Kendall aplicado diretamente aos percentuais anuais não pondera o número absoluto de notificações em cada período.
* O delineamento descritivo e ecológico impede inferir relações causais ou identificar diretamente os determinantes do tratamento inadequado ou não realizado.

---

## Tecnologias utilizadas
* **R:** Tratamento, análise estatística e visualização dos dados.
* **tidyverse / dplyr:** Manipulação e limpeza de dados.
* **ggplot2:** Elaboração de gráficos e mapas.
* **Kendall / trend:** Análise de tendência temporal (Mann-Kendall e inclinação de Sen).
* **Git e GitHub:** Versionamento e documentação do projeto.

---

## Estrutura do repositório
```text
├── 00_download.R          # Obtenção e importação dos dados
├── 01_tabela_momento.R    # Análise do tratamento segundo o momento do diagnóstico
├── 02_tendencia.R         # Análise temporal (Mann-Kendall e inclinação de Sen)
├── 03_graficos.R          # Elaboração das visualizações gráficas
├── 04_mapa_municipios.R   # Distribuição espacial por município de residência
└── README.md              # Documentação geral do projeto
```

---

## Reprodutibilidade e privacidade
Em conformidade com as boas práticas de proteção de dados em saúde, os microdados originais não são disponibilizados neste repositório, priorizando-se o compartilhamento dos scripts, visualizações e resultados agregados. Para reproduzir as análises, basta obter os arquivos oficiais no portal do DATASUS e executar os scripts na ordem numerada com os pacotes indicados.

---

## Conclusão
Observou-se elevada proporção de tratamento materno inadequado ou não realizado nos casos notificados de sífilis congênita no Piauí entre 2015 e 2025. Entre as mães diagnosticadas durante o pré-natal, apenas 5,9% tiveram tratamento adequado, e a série histórica de 2015 a 2024 apresentou oscilações sem tendência monotônica estatisticamente significativa ao nível de 5% (Mann-Kendall; $p = 0{,}108$), apesar da inclinação positiva estimada por Sen ($+0{,}47$ p.p./ano). Os achados evidenciam a urgência de investigar e superar as barreiras assistenciais que impedem a efetivação do tratamento oportuno após o diagnóstico no pré-natal.

---

## Referências
* Ministério da Saúde. Departamento de Informática do SUS (DATASUS).
* Ministério da Saúde. Sistema de Informação de Agravos de Notificação (SINAN) — Sífilis Congênita.
* Ministério da Saúde. Dicionário de Dados e Instrutivo de Preenchimento da Ficha de Notificação/Investigação de Sífilis Congênita.
