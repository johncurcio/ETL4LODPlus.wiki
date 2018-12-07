## Descrição

Este step possui a funcionalidade de anotar uma tripla com termos de vocabulários e ontologias de acordo com um mapeamento definido em um arquivo XML. O arquivo XML possui o seguinte formato:

```
<map id="1"> 
  <from>ToWarehouse/Facility/Office</from> <to>laiid:sentTo</to> 
</map> 
<map id="2"> 
  <from>DateSentOut</from> <to>time:hasDateTimeDescription</to> 
</map> 
<map id="3"> 
  <from>Name</from> <to>rdfs:label</to> 
</map> 
<map id="4"> 
  <from>City/Municipality</from> <to>place:Municipality</to> 
</map>
```



