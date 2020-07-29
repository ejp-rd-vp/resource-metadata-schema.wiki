```json
{
   "EUPID":
   {
      "identifier":"identifier"
   }
}

```



### ShEx
```ShEx
PREFIX dc: <http://purlorg/dc/elements/11/>
PREFIX ejp-s: <http://purlorg/ejp-rd/vocabulary/>
PREFIX xsd: <http://wwww3org/2001/XMLSchema#>
PREFIX ejp-s: <http://purlorg/ejp-rd/vocabulary/>

 ejp-s:EUPIDShape {
      dc:identifier  IRI /^http:\/\/purl\.org\/dc\/elements\/1.1\/id#[0-9]+/
      }



```


### Example turtle

```turtle
@prefix :      <http://purl.org/ejp-rd/vocabulary/> .
@prefix dct:   <http://purl.org/dc/terms/> .
@prefix ejp:   <http://purl.org/ejp-rd/vocabulary/> .
@prefix owl:   <http://www.w3.org/2002/07/owl#> .
@prefix rdf:   <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs:  <http://www.w3.org/2000/01/rdf-schema#> .


<urn:eupid:europe.eu:eupid00200>
      <http://purl.org/dc/terms/identifier> "urn:eupid:europe.eu:eupid00200"@en ;
      a                               <http://purl.org/ejp-rd/vocabulary/EUPID> ;
      <http://www.w3.org/2000/01/rdf-schema#label> "urn:eupid:europe.eu:eupid00200"@en .

```
