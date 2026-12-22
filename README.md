# Dinâmicas regionais do homicídio no Ceará: a ascensão da violência no Interior Norte (2009–2024)

![R](https://img.shields.io/badge/Linguagem-R-276DC3?logo=r&logoColor=white)
![Período](https://img.shields.io/badge/Período-2009--2024-blue)
![Artigo](https://img.shields.io/badge/Artigo-Aceito%20na%20RBSP-success)

**Autores:** Romulo Barros de Freitas e Gualberto Segundo Agamez Montalvo.

## Sobre o projeto

Este projeto investiga a distribuição espacial, o perfil das vítimas e as tendências temporais dos homicídios dolosos no estado do Ceará entre 2009 e 2024, com ênfase nas disparidades regionais e no processo de interiorização da violência.

A pesquisa utiliza microdados oficiais disponibilizados pela Superintendência de Pesquisa e Estratégia de Segurança Pública (Supesp), vinculada à Secretaria da Segurança Pública e Defesa Social do Ceará (SSPDS).

O artigo resultante desta pesquisa foi **aceito para publicação na Revista Brasileira de Segurança Pública (RBSP)**. Resultados do projeto também foram apresentados no Encontro Paraibano de Estatística (EPBEST) e nos Encontros Universitários da Universidade Federal do Ceará (UFC), ambos em 2025.

## Objetivos

- Caracterizar o perfil sociodemográfico das vítimas e as circunstâncias dos homicídios dolosos.
- Investigar a distribuição espacial e a evolução temporal dos registros nas quatro Regiões Integradas de Segurança Pública (RISP).
- Identificar tendências temporais por meio de procedimentos estatísticos paramétricos e não paramétricos.
- Examinar as dinâmicas locais das Áreas Integradas de Segurança (AIS) do Interior Norte.

## Dados e metodologia

Trata-se de um estudo ecológico de séries temporais, com abrangência estadual e 16 observações anuais por região. As análises foram desenvolvidas em R.

A metodologia compreende:

- Tratamento e agregação dos microdados por ano, RISP e AIS;
- Estatística descritiva e caracterização das vítimas;
- Mapas coropléticos e visualização das séries históricas;
- Variação percentual anual (VPA) dos registros em relação ao ano anterior;
- Teste de Mann-Kendall para identificação de tendências monotônicas;
- Regressão de Prais-Winsten para avaliação da tendência linear considerando erros com autocorrelação de primeira ordem (AR(1)).

Adotou-se nível de significância de 5% nas análises inferenciais.

**Fonte dos dados:** [Indicadores de Segurança Pública — SSPDS/CE](https://www.sspds.ce.gov.br/indicadores-de-seguranca-publica/).

## Principais resultados

### 1. Magnitude e perfil das vítimas

| Indicador | Resultado |
| :--- | ---: |
| Crimes Violentos Letais Intencionais (CVLI) | 56.319 |
| Homicídios dolosos | 54.440 |
| Participação dos homicídios dolosos nos CVLI | 96,66% |
| Vítimas do sexo masculino | 92,80% |
| Vítimas entre 15 e 29 anos | 53,54% |
| Ocorrências envolvendo armas de fogo | 84,08% |
| Ocorrências aos sábados e domingos | 36,10% |

Os registros evidenciam a concentração da violência letal entre homens e jovens. A ausência de informação sobre raça/cor (78,90%) e escolaridade (29,90%) constitui uma limitação importante para a caracterização sociodemográfica.

### 2. Distribuição espacial dos homicídios

A Capital apresentou a maior média anual de homicídios dolosos e a maior variabilidade temporal relativa entre as quatro regiões. Ao longo do período, observam-se mudanças na distribuição regional dos registros, com destaque para o crescimento no Interior Norte.

<p align="center">
  <img src="figuras/fig2.webp" width="850" alt="Mapas anuais dos homicídios dolosos por RISP no Ceará">
</p>

*Distribuição espacial do total de homicídios dolosos por RISP (2009–2024). 1: Capital; 2: Região Metropolitana; 3: Interior Norte; 4: Interior Sul.*

### 3. Tendências temporais por RISP

O Interior Norte foi a única região que apresentou tendência crescente estatisticamente significativa tanto pelo teste de Mann-Kendall quanto pela regressão de Prais-Winsten.

| RISP | Mann-Kendall (p-valor) | Prais-Winsten (p-valor) | Tendência |
| :--- | ---: | ---: | :--- |
| Capital | 0,0791 | 0,4505 | Não significativa |
| Região Metropolitana | 0,0957 | 0,2121 | Não significativa |
| Interior Norte | 0,0004 | 0,0003 | Crescente |
| Interior Sul | 0,8926 | 0,6813 | Não significativa |

<p align="center">
  <img src="figuras/fig3.webp" width="950" alt="Séries históricas dos homicídios dolosos por RISP">
</p>

*Séries históricas anuais e p-valores do teste de Mann-Kendall.*

### 4. Variação percentual anual

Todas as regiões apresentaram redução expressiva no número de homicídios em 2019, seguida por uma elevação em 2020. A Capital registrou aumentos de 99,4% em 2017 e 92,1% em 2020, evidenciando a intensidade das oscilações temporais.

<p align="center">
  <img src="figuras/vpa_homicidios_risp.webp" width="950" alt="Variação percentual anual dos homicídios por RISP">
</p>

*Variação percentual anual dos homicídios dolosos por RISP.*

### 5. Interiorização da violência: Interior Norte

O Interior Norte compreende 84 dos 184 municípios cearenses, distribuídos entre as AIS 14, 15, 16 e 17. A análise desagregada evidencia trajetórias distintas entre essas áreas.

<p align="center">
  <img src="figuras/fig4.webp" width="850" alt="Distribuição espacial dos homicídios nas AIS do Interior Norte">
</p>

*Distribuição espacial anual dos homicídios dolosos nas AIS do Interior Norte.*

O teste de Mann-Kendall identificou tendência crescente nas quatro AIS, enquanto a regressão de Prais-Winsten identificou crescimento estatisticamente significativo apenas na AIS 14.

| AIS | Mann-Kendall (p-valor) | Prais-Winsten (p-valor) |
| :--- | ---: | ---: |
| AIS 14 | 0,0002 | < 0,0001 |
| AIS 15 | 0,0305 | 0,1781 |
| AIS 16 | 0,0165 | 0,3526 |
| AIS 17 | 0,0046 | 0,1657 |

<p align="center">
  <img src="figuras/fig6.webp" width="950" alt="Séries históricas dos homicídios nas quatro AIS do Interior Norte">
</p>

*Séries históricas anuais das AIS do Interior Norte e p-valores de Mann-Kendall.*

Destaca-se ainda a AIS 17, que passou de 69 registros em 2009 para 347 em 2024, superando a AIS 14 no último ano da série.

<p align="center">
  <img src="figuras/fig5.webp" width="950" alt="Variação percentual anual dos homicídios nas AIS do Interior Norte">
</p>

*Variação percentual anual dos homicídios dolosos nas AIS do Interior Norte.*

## Considerações finais

Os resultados evidenciam a heterogeneidade regional da violência letal no Ceará e são consistentes com o processo de interiorização da violência. A tendência crescente no Interior Norte reforça a importância de políticas públicas territorializadas e fundamentadas em evidências estatísticas.

As análises utilizam números absolutos de registros, e não taxas populacionais. Portanto, não permitem comparar diretamente o risco individual entre regiões. A ausência de significância estatística nos testes de tendência não implica comprovação de estacionariedade da série temporal. O estudo também não estabelece relações causais.

## Produção científica

### Revista Brasileira de Segurança Pública (RBSP)

**Artigo aceito para publicação:** Dinâmicas regionais do homicídio no Ceará: a ascensão da violência no Interior Norte (2009–2024).

Autores: Romulo Barros de Freitas e Gualberto Segundo Agamez Montalvo.

### Encontro Paraibano de Estatística (EPBEST) — 2025

- [Banner apresentado](docs%20produzidos/Banner_EPBEST.pdf)
- [Resumo do trabalho](docs%20produzidos/Resumo_EPBEST.pdf)

### Encontros Universitários da UFC — 2025

- [Banner apresentado](docs%20produzidos/Banner_Encontro_Iniciacao_Cientifica_UFC.pdf)

### Material complementar

- [Apresentação do projeto](docs%20produzidos/Apresentacao.pdf)

## Estrutura do repositório

```text
analise-homicidios-dolosos-no-ceara/
├── aplicacao/                         # Arquivos da aplicação
├── base/                              # Base original
├── bases tratadas/                    # Bases processadas
├── docs produzidos/                   # Trabalhos e apresentações em PDF
├── figuras/                           # Gráficos e mapas
├── referencias/                       # Referências bibliográficas
├── scripts/                           # Scripts de análise
├── tabelas/                           # Resultados tabulares
├── ais_ce_reconfig_2021_unificado.geojson
├── analise-homicidios-dolosos-no-ceara.Rproj
└── README.md
```

## Tecnologias

R · ggplot2 · dplyr · Estatística descritiva · Séries temporais · Visualização geográfica

## Autores

- Romulo Barros de Freitas
- Gualberto Segundo Agamez Montalvo

