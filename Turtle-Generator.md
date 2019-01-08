## Descrição

Este step provê a habilidade de transformar os dados de entrada em sentenças RDF no formato RDF/Turtle dado um mapeamento para os campos desse arquivo. 

## Opções

### Definição e descrição das propriedades

![](images/turtlegenerator_propriedades.png)

| Opção | Descrição |
| :--- | :--- |
| Propriedades | Campo no arquivo .csv que descreva a sua propriedade |
| Label da propriedade (descrição) | Descrição dessa propriedade |
| URI (owl:sameAs) | URI que descreve essa propriedade |

### Prefixo

![](images/turtlegenerator_propriedades.png)

| Opção | Descrição |
| :--- | :--- |
| Prefixo | Prefixo dos vocabulários/ontologias usadas |
| Namespace | URI onde esse prefixo é encontrado, exemplo [http://xmlns.com/foaf/0.1/](http://xmlns.com/foaf/0.1/) |
| Defaults | Insere os prefixos mais comuns automaticamente nesta aba |
| Clear | Limpa todos os prefixo inseridos |

### Descrição da unidade

![](images/turtlegenerator_descricao.png)

| Opção | Descrição |
| :--- | :--- |
| Descrição da unidade do DataSet| Descrição do que o conjunto de propriedades da entrada descreve |

### Definição da hierarquia

![](images/turtlegenerator_depara.png)

| Opção | Descrição |
| :--- | :--- |
| Propriedade em que o valor (atributo) está | Campo do .csv que contenha o valor do atributo |
| Inserir o valor do atributo ("de", "xx") | Valor "de" do de-para do atributo |
| Inserir uma label para esse atributo | Descrição do atributo |
| Inserir a qual hierarquia esse atributo pertence ("para", "yy") | Valor "para" do de-para do atributo |

Suponha que os seguintes campos sejam retornados de um step [Data Property Mapping](data-property-mapping):

| Subject (Gerado) | predicate (Propriedades) | object (Obtido da entrada) | URI(owl:sameAs) |
| :--- | :--- | :--- | :--- |
| ex:obj0 | Ano | 2009 | http://www.w3.org/2002/07/owl#Ano |
| ex:obj0 | Cultura | Banana | http://www.w3.org/2002/07/owl#Cultura |
| ex:obj0 | Agrotóxico | Herbicide | http://www.w3.org/2002/07/owl#Agrotoxico |

O step Turtle generator transforma esses campos no conjunto de triplas:

| turtle |
| :--- |
| exProp:ano owl:sameAs &lt;http://www.w3.org/2002/07/owl#Ano&gt; ; |
|                 rdf:label "Ano"@en . |
|                                      |
| exProp:cultura owl:sameAs &lt;http://www.w3.org/2002/07/owl#Cultura&gt; . |
|                 rdf:label "Cultura"@en . |
|                                      |
| exProp:cultura owl:sameAs &lt;http://www.w3.org/2002/07/owl#Agrotoxico&gt; ; |
|                 rdf:label "Tipo de Agrotóxico"@en . |
|                                      |
| ex:obj0 &lt;http://www.w3.org/2002/07/owl#Ano&gt; "2009" ; |
|          &lt;http://www.w3.org/2002/07/owl#Cultura&gt; "Banana" ; |
|          &lt;http://www.w3.org/2002/07/owl#tipoAgrotoxico&gt; "Herbicide"; |
|          rdf:label "Uso de herbicida no plantio de banana em 2009". |

Cada conjunto de instâncias de propriedades gera um objeto. 