# Pipeline Medallion: Bilheteria de Cinema da Ancine
Pipeline de dados em arquitetura Medallion (Bronze, Silver, Gold) no Databricks com dados públicos de bilheteria da Ancine. PySpark, Delta Lake e Unity Catalog.

## Objetivo
## Fonte dos dados
Dados públicos de bilheteria da Ancine:
- https://dados.gov.br/dados/conjuntos-dados/lancamentos-comerciais-por-distribuidoras
- https://dados.gov.br/dados/conjuntos-dados/relatorio-de-bilheteria-diaria-de-obras-informadas-pelas-exibidoras
- https://dados.gov.br/dados/conjuntos-dados/relatorio-de-bilheteria-diaria-de-obras-informadas-pelas-distribuidoras
## Arquitetura
## Camada Bronze
## Camada Silver
### Decisões de qualidade e descobertas
- campos vazios do CSV chegaram como NULL, não como string vazia;
- 99,4% das obras brasileiras não têm titulo_brasil, e por isso ele foi preenchido com o original;
- pais_obra = BRASIL quer dizer "tem empresa brasileira na produção"
## Camada Gold
## Tecnologias
## Como executar
## Principais insights
## Próximos passos