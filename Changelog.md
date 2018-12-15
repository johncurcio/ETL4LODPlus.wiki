## v1.2

### Added

- xmlpull 1.1.3.1 adicionado como dependência dos projetos que usam xstream 1.4.10
- jena-shaded-guava e jena-base adicionados como dependências dos projetos que agora usam jena 3
- adicionado o plugin DataCube
- adicionado o plugin TurtleGenerator

### Removed

- i18n removida dos plugins dando preferência ao uso de pt-BR
- removida compatibilidade dos plugins com arquivos criados na versão 1.0 do ELT4LOD
- removido número da versão dos plugins DataPropertyMapping e ObjectPropertyMapping

### Changed

- xstream 1.3.1 atualizado para 1.4.10
- kettle atualizado de 4.0 para 9.0.0.0-SNAPSHOT
- any23 1.0 atualizado para versão 2.2
- apache httpclient 4.1.1 atualizado para versão 4.5.6
- apache httpcore 4.1 atualizado para versão 4.4.10
- jena 2.6 atualizado para versão 3.8.0
- KettlePluginTools.jar mavenizado

## v1.3

### Added

- adicionado plugin OwlInput

## v1.4

### Added

- adicionada a dependência a libthrift, jena-shaded-guava e commons-compress a SparqlEndpoin e OwlInput

### Removed

- removida a dependência do SparqlEndpoint as libs icu4j, lucene, slf4j, stax e wstx-asl

### Changed

- jena core, base, arq, iri foram atualizadas para versão 3.8.0 nos plugins SparqlEndpoint e OwlInput
- validação da query no SparqlEndpoint mudada para usar a exceção QueryParseException
- DataCube modificado para aceitar N dimensões e N medidas

## v1.5

### Added

- steps que trabalham com grafos adicionados: GraphTriplify, GraphSemanticLevelMarker, GraphSparqlEndpoint

### Changed

- steps que trabalham com grafos atualizados para o jena 3 e a xstream 1.4

### Removed

- retrocompatibilidade com arquivos do kettle 4 do GraphSparqlEndpoint foi removida

## v1.5.1

### Changed

- plugin.xml agora tem suas versões geradas automaticamente pelo maven

### Removed

- dependência any23 nquads do SparqlUpdateOutput

## v1.6

### Added

- i18n adicionado para todos os plugins

## v1.7

### Added

- Link Discovery Tool que integra o Silk Single Machine ao Kettle

## v1.8

### Changed

- Data Property Mapping e Object Property Mapping aceitam que o predicado venha do step anterior. 
- Bug do Owl Input não podendo ter o seu nome de step atualizado consertado
- Bug da i18n do Sparql Update Output consertada.

## v1.9

### Changed

- Conserta valores nulos no OwlInput e remove campos de saída desnecessários