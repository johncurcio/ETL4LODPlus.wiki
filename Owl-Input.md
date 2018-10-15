## Descrição

Este step fornece a habilidade de gerenciar ontologias e vocabulários dentro do Kettle. Vocabulários podem buscados através do [LOV Api](http://lov.linkeddata.es/) e ontologias podem ser adicionadas através de arquivos .owl. 

## Opções

### Ontologias

Esta aba fornece a habilidade de adicionar as ontologias via arquivo ou via busca no LOV. 

![](images/owlinput_ontologias.png)

| Opção | Descrição |
| :--- | :--- |
| Nome/URI da Ontologia | Nome do vocabulário ou ontologia a ser buscado no LOV, por exemplo, foaf, dcterms, ou dbpedia |
| Adicionar | Pesquisa o termo em Nome/URI da Ontologia no LOV e adiciona a tabela de ontologias |
| Abri Arquivo... | Permite inserir um arquivo que contenha uma ontologia |
| Prefixo | Prefixo do vocabulário encontrado na pesquisa |
| URI/Arquivo | URI ou arquivo do vocabulário/ontologia |
| Descrição | Descrição da ontologia/vocabulário |

### Seleção de Ontologias

Esta aba fornece a habilidade de selecionar os termos da ontologia que irão para saída. Se nada for selecionado, então todos os termos serão retornados para saída!

![](images/owlinput_selecao.png)

| Opção | Descrição |
| :--- | :--- |
| Carregar | Carrega todos os termos das ontologias pesquisadas em Ontologias |
| Limpar | Limpa toda a tabela de termos |
| Prefixo | Prefixo do vocabulário encontrado na pesquisa |
| URI/Arquivo | URI ou arquivo do vocabulário/ontologia |
| Property | Tipo de propriedade rdf |
| Type | Indica se o termo é uma classe ou uma property |

### Campos de Saída

Esta aba fornece a habilidade de indicar o nome dos campos de saída para os prefixos e os termos das ontologias.

![](images/owlinput_saida.png) 

| Opção | Descrição |
| :--- | :--- |
| Repassar Campos de Entrada para Saída | Repassa os campos de entrada para a saída |
| Prefixos | Nome do campo de saída que conterá os prefixos |
| URIs da Ontologia | Nome do campo de saída que conterá as URIs/termos |
