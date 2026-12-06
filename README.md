# Enem em Dados

Dashboard em Power BI sobre o desempenho no Enem de 2015 a 2025: como a nota evoluiu em cada área, como regiões e estados se distanciam e onde uma secretaria de educação deveria concentrar o reforço.

> **Pergunta norteadora:** como evoluiu o desempenho no Enem entre 2015 e 2025, e onde a distância entre regiões e estados pede mais atenção?

🔗 **Página do projeto no portfólio, com o painel interativo:** [amandinha-gomes.github.io/projetos/enem.html](https://amandinha-gomes.github.io/projetos/enem.html)

---

## Os dados

**Fonte:** [INEP – Sinopses Estatísticas do Enem](https://www.gov.br/inep/pt-br/acesso-a-informacao/dados-abertos/sinopses-estatisticas/enem), 11 edições (2015 a 2025).

| Aba | Conteúdo |
|---|---|
| 1.1 | Inscritos por região e UF |
| 1.2 | Situação de presença por região e UF |
| 7.1.1 a 7.5.1 | Desempenho nas cinco áreas: participantes, média, mediana, moda, mínimo, máximo e desvio padrão |

Os microdados ficaram de fora porque passam de 1 GB por edição, e as sinopses já trazem as médias de que a pergunta precisa.

## Como foi feito

1. **ETL em Python (Colab):** leitura das 11 planilhas (2.541 linhas), separação dos níveis Brasil, região e UF, padronização dos nomes e 22 decisões registradas num log.
2. **Validação:** 16 regras de consistência, 15 sem violação (a de 2017 já vem assim da fonte). A média ponderada das UFs bate com a média do Brasil publicada pelo INEP, com diferença máxima de 0,005 ponto.
3. **Modelo em estrela no Power BI:** 3 fatos (`fato_desempenho`, `fato_inscritos`, `fato_presenca`) e 3 dimensões (`dim_uf`, `dim_calendario`, `dim_area`), com filtro `nivel = UF` para não contar o mesmo participante duas vezes.
4. **18 medidas DAX**, como nota média ponderada, taxa de ausência e amplitude regional.
5. **Dashboard** com Capa, Visão geral, Análise temporal e Comparativo regional, prototipado no Figma com as cores do gov.br.

## Principais resultados

- Entre 2015 e 2025, **Redação subiu 76,7 pontos** e Matemática, 52,1. **Ciências Humanas caiu 47,3**.
- A média de 2022–2025 ficou **22,6 pontos acima** da de 2015–2019 (2020 e 2021 ficaram fora para isolar a pandemia).
- A distância entre a melhor e a pior região passou de **35,2 para 52,4 pontos**.
- Em Matemática de 2025, **São Paulo teve 560,3** e o **Amazonas, 464,8**, para uma média nacional de 520,0.
- **Recomendação:** priorizar o reforço em Matemática e o acompanhamento da participação nas UFs do Norte, que têm a menor nota (503,4) e a maior ausência (32,2%).

## Limitações

- Os dados são agregados: não dá para analisar escola ou aluno.
- A média publicada inclui notas zero, que não dá para separar.
- O perfil de quem faz a prova muda a cada edição, então as comparações pedem cautela.

## Ferramentas

Python · pandas · Google Colab · Power Query · Power BI · DAX · Figma

## Estrutura do repositório

```
├── etapa02_enem_simples.ipynb   # ETL e análise exploratória
├── dados_tratados/              # CSVs gerados pelo notebook
├── projeto_enem_completo.pbix   # dashboard
└── README.md
```

## Autoria

Amanda Ferreira Gomes · Avaliação final de Business Intelligence, UniSENAI, com a professora Dra. Bethina da Rocha Camargo.
