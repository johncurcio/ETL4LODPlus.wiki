![](images/logo_big.png)

O objetivo do ETL4LOD é fornecer uma framework amigável ao usuário que permita a manutenção da etapa de publicação do ciclo de vida de dados do tipo LOD.

A figura 1 apresenta as principais etapas envolvidas nesse ciclo de vida:

![Ciclo de publicação LOD](images/lodcycle.png)

Para garantir uma interface que seja amigável ao usuário e tirar proveito de funcionalidades já existentes, o ETL4LOD foi criado como uma extensão ao Pentaho Data Integration, também conhecido como Kettle.

Uma extensão do Kettle é um conjunto de plugins, ou steps, desenvolvidos em Java que são integrados a ferramenta e podem ser usados em conjunto com os outros steps já existentes. Portanto, o ELT4LOD é um conjunto de plugins voltados especificamente para o trabalho com Linked Data.

A mecânica drag&drop contida no Kettle garante uma ótima usabilidade para o usuário final, que precisa apenas selecionar entre uma lista de opções que se aplicam ao processo sendo criado, e arrastá-la para a área de trabalho do Kettle para uso. Já a existência de steps feitos especificamente para processos de ETL no Kettle permite que o processo de publicação do ciclo de vida de dados ligados seja feito todo dentro do Kettle.

Em sua versão inicial, o ETL4LOD foi criado para trabalhar com a versão 4.1 do Kettle. O objetivo deste trabalho é dualmente atualizar o ETL4LOD e suas dependências para trabalhar na versão mais recente do Kettle, e melhorar a usabilidade e funcionalidades já existentes na ferramenta.

Mais informações sobre o que foi atualizado podem ser encontradas em changelog.

# Ciclo de Vida de LOD

O ciclo de vida para publicação de dados do tipo LOD na web é dividido em três etapas: pré-processamento, triplificação e ligação. Os steps criados para o ETL4LOD se encaixam em sua maioria na etapa de triplificação, enquanto que os steps já existentes no Kettle são usados na etapa de pré-processamento. Atualmente a única etapa sendo feita fora do Kettle é a ligação.

## Pré-processamento

A etapa de pré-processamento é a que envolve o trabalho sobre um dado bruto, geralmente um arquivo csv ou excel, visando tirar as inconsistências desses dados e prepará-los para o processo de triplificação.

O pré-processamento de dados no Kettle pode ser subdivido em duas etapas: entrada de dados e trabalho sobre os dados. Abaixo segue uma lista de steps usados em cada uma dessas etapas.

## Entrada de dados

A entrada de dados envolve steps que sejam usados para carregar os dados necessários para o Kettle, estejam eles em arquivos de texto, xml, csv ou em um banco de dados. Os steps mais usados para o trabalho com dados interligados são:

| Step | Descrição |
| :---: | :--- |
| ![](images/text_input_step.png) | Leitura de arquivos de quaisquer arquivos de texto |
| ![](images/csv_input_step.png) | Leitura de arquivos de texto separados por vírgula |
| ![](images/table_input_step.png) | Leitura de uma tabela num banco de dados |
| ![](images/excel_input_step.png) | Leitura de um arquivo xls ou xlst |
| ![](images/json_input_step.png) | Leitura de um arquivo json ou json-ld |
| ![](images/xml_input_step.png) | Leitura de arquivos xml, incluindo owl ou rdf |

Os steps de entrada de dados geralmente possuem um step correspondente para a saída de dados que permite salvar os dados naquele formato. Como o processo de triplificação geralmente envolve salvar os dados num endpoint sparql ou em rdf não falaremos sobre todos esses steps de saída.

### Trabalho sobre os dados

Nesta categoria entram os plugins mais usados para remover inconsistências de dados, separar o fluxo dos dados

## Triplificação

| Plugin | Manual | Descrição |
| :---: | :---: | :--- |
| ![](images/dpm_icon.png) | [link](data-property-mapping) | Mapeia triplas RDF, onde o objeto é um valor literal |
| ![](images/opm_icon.png) | [link](object-property-mapping) | Mapeia triplas RDF, onde o objeto de saída é uma URI |
| ![](images/ng_icon.png) | [link](ntriples-generator) | Converte sentenças RDF em NTriple |
| ![](images/suo_icon.png) | [link](sparql-update-output) | Carrega triplas RDF em um banco de triplas como o Vituoso |
| ![](images/se_icon.png) | [link](sparql-endpoint) | Extrai dados de um SPARQL Endpoint |
| ![](images/srq_icon.png) | [link](sparql-run-query) | Executa uma query SPARQL |
| ![](images/annotator_icon.png) | [link](annotator) | Anota uma tripla com termos de vocabulários e ontologias |
| ![](images/owlinput_icon.png) | [link](owl-input) | Gerencia e busca ontologias e vocabulários |
| ![](images/datacube_icon.png) | [link](data-cube) | Permite trabalhar com o vocabulário DataCube |
| ![](images/turtlegenerator_icon.png) | [link](turtle-generator) | Converte arquivos .csv para .ttl |
| ![](images/link_icon.png) | [link](Link-Discovery-Tool) | Faz a ligação de arquivos e sparql endpoints usando o silk |
