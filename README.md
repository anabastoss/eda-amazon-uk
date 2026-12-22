# Análise exploratória de um e-commerce fictício no Reino Unido

Análise de lucro, assinatura Prime e expansão regional em um dataset fictício de e-commerce da Amazon no Reino Unido (UK), com pedidos de janeiro a outubro de 2026.

Para praticar análise de dados em um cenário próximo ao de trabalho, usei uma IA para simular um gestor e propor as quatro perguntas de negócio. O código, as tabelas, os gráficos, os mapas e as interpretações são da minha autoria.

## Perguntas analisadas

1. **P1:** Quais regiões geram mais retorno financeiro real e onde o ticket médio compensa mais o custo operacional?
2. **P2:** A assinatura Prime aumenta recorrência e gasto por pedido de forma consistente?
3. **P3:** Os descontos da promoção de julho geraram aumento real de volume e receita sem corroer a lucratividade?
4. **P4:** Como lucro, assinatura e clientes se distribuem geograficamente pelo UK?

## Principais achados

- **Onde está o resultado:** London, South East e North West concentram o lucro líquido, os clientes e os assinantes Prime.
- **Onde crescer:** Yorkshire, South West, Wales e East of England possuem ticket médio alto com custo operacional baixo. South West pede cautela, por ter poucos clientes e pedidos.
- **Assinatura Prime:** não mostrou aumentar recorrência nem gasto de forma consistente entre as regiões.
- **Promoção de julho:** trouxe volume e lucro acima da média, mas reduziu a margem de lucro em todas as regiões (entre 4 e 10 pontos percentuais).

## Estrutura do projeto

```
analise-amazon-e-commerce-uk/
├── README.md
├── eda_amazon_uk.ipynb    # análise completa
└── figuras/               # gráficos e mapas em PNG
```

## Ferramentas

Python, pandas, NumPy, Matplotlib, Seaborn e GeoPandas, em um notebook no Google Colab.

## Fonte dos dados

- Dataset de e-commerce: Amazon E-commerce Marketplace Dataset https://www.kaggle.com/datasets/tundesundayadebayo/amazon-e-commerce-marketplace-dataset
- Limites geográficos das regiões: Open Geography Portal, Office for National Statistics (ONS) https://geoportal.statistics.gov.uk/
