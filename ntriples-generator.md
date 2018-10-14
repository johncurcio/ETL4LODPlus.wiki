# NTriples Generator

## Descrição

Este step provê a habilidade de transformar os dados de entrada em sentenças RDF no formato NTripe que podem ser posteriormente usadas pelo [Sparql Update Output ](sparql-update-output.md)para inserir esses dados um endpoint Sparql como o Virtuoso. 

## Opções

![NTriples Generator Step](images/ntriple_generator_screen.png)

| Opção | Descrição |
| :--- | :--- |
| Nome do Step | Nome do step; precisa ser único em uma transformação |
| Campo Sujeito | Entrada que contém o sujeito do rdf |
| Campo Predicado | Entrada que contém o predicado do rdf |
| Campo Objeto | Entrada que contém o objeto do rdf |
| Objeto é literal? | Se essa opção for marcada, o objeto é esperado que seja um literal ao invés de uma URI |
| Campo Tipo do Literal | Entrada que contém o tipo do literal |
| Campo Marca da Linguagem | Entrada que contém a linguagem na qual o literal está escrito |
| Repassar Campos de Entrada para Saída | Repassa os campos de entrada para a saída |
| Campo NTriple | Nome do campo de saída que conterá as n-triplas geradas |

## Exemplos

### Exemplo 1: Uso básico

![](images/ntriple_generator_example1.png)

Suponha que os seguintes campos sejam retornados de um step [Data Property Mapping](data-property-mapping.md):

| Subject | predicate | object | datatype |
| :--- | :--- | :--- | :--- |
| &lt;http://www.lodbr.ufrj.br/Operacao/1&gt; | &lt;http://lodbr.ufrj.br/ano\_acao\_fiscal&gt; | 2009 | xsd:integer |

O step NTriples generator transforma esses campos na seguinte tripla:

| ntriples |
| :--- |
| _&lt;http://www.lodbr.ufrj.br/Operacao/1&gt; &lt;http://lodbr.ufrj.br/ano\_acao\_fiscal&gt; "2009"^^&lt;http://www.w3.org/2001/XMLSchema\#integer&gt; ._ |

A tripla já está pronta para ser usada em um step [Spaql Update Output](sparql-update-output.md) e ser inserida em um grafo de sua escolha.

