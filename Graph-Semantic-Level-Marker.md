## Descrição

Este step fornece a habilidade de avaliar o nível de expressividade semântica de um grafo RDF, criando uma nova tripla com o nível marcado nela. 

Geralmente este step é usado em conjunto com os outros steps de grafo. Por exemplo, podemos gerar a entrada deste step com uma query CONSTRUCT vinda do [Graph Sparql Endpoint](graph-sparql-endpoint)

![](images/graph_semantic_example.png)

## Opções

| Opção | Descrição |
| :--- | :--- |
| Graph Field | Campo vindo do step anterior contendo o grafo RDF |
| Subject Field | Campo de saída contendo o sujeito |
| Predicate Field | Campo de saída contendo o predicado |
| Object Field | Campo de saída contendo o object |
| Linked Open Vocabulary File | Arquivo contendo o XML do Linked Open Vocabulary |
| Semantic Level Evaluation Framework | Arquivo XML contendo a Semantic Level Evaluation Framework |