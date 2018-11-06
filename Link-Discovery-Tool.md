## Descrição

Este step fornece a habilidade de fazer a ligação entre duas fontes de dados RDF e retornar um conjunto de triplas no formato N-Triples com o tipo de ligação que foi encontrada. Por default, este step utiliza o Silk Framework para gerar seu resultado. 

## Opções

### Data Sources

| Opção | Descrição |
| :--- | :--- |
| Config File | Arquivo .xml no formato SLS com a configuração da ligação a ser feita. Esse arquivo é gerado pelo Silk durante a criação do grafo de ligação. |
| Endpoint URL | Endpoint Sparql ou arquivo contendo os dados fonte/alvo para ligação |
| Graph | Grafo dos dados fontes/alvos a ser ligado |
| Restriction | Restrição a ser aplicada aos dados fontes/alvo para filtrar o que é ligado |

### Prefixes

| Opção | Descrição |
| :--- | :--- |
