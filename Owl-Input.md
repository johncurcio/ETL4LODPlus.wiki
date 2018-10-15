## Descrição

Este step fornece a habilidade de gerenciar ontologias e vocabulários dentro do Kettle. Vocabulários podem buscados através do [LOV Api](http://lov.linkeddata.es/) e ontologias podem ser adicionadas através de arquivos .owl. 

## Opções

### Ontologias

| Opção | Descrição |
| :--- | :--- |
| Nome/URI da Ontologia | Nome do vocabulário ou ontologia a ser buscado no LOV, por exemplo, foaf, dcterms, ou dbpedia |
| Adicionar | Pesquisa o termo em Nome/URI da Ontologia no LOV e adiciona a tabela de ontologias |
| Abri Arquivo... | Permite inserir um arquivo que contenha uma ontologia |
| Prefixo | Prefixo do vocabulário encontrado na pesquisa |
| URI/Arquivo | URI ou arquivo do vocabulário/ontologia |
| Descrição | Descrição da ontologia/vocabulário |

### Seleção de Ontologias

| Opção | Descrição |
| :--- | :--- |
| Carregar | Carrega todos os termos das ontologias pesquisadas em Ontologias |
| Limpar | Limpa toda a tabela de termos |
| Prefixo | Prefixo do vocabulário encontrado na pesquisa |
| URI/Arquivo | URI ou arquivo do vocabulário/ontologia |
| Property | Tipo de propriedade rdf |
| Type | Indica se o termo é uma classe ou uma property |

### Campos de Saída

| Opção | Descrição |
| :--- | :--- |
| Repassar Campos de Entrada para Saída | Repassa os campos de entrada para a saída |
| Prefixos | Nome do campo de saída que conterá os prefixos |
| URIs da Ontologia | Nome do campo de saída que conterá as URIs/termos |
