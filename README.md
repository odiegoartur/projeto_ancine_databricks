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
- na ausência do título brasileiro (titulo_brasil), foi usado o título original (titulo_original) como melhor aproximação. Isso afetou cerca de 13,1% dos registros. A regra se apoia no próprio dado: entre os registros que já tinham título brasileiro, cerca de 15% repetiam o título original.
## Camada Gold
## Tecnologias
## Como executar
## Principais insights
## Próximos passos