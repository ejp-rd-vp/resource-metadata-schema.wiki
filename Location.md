### Metadata model figure
```json
{
  "location":{
    "street": "street",
    "city": "city",
    "code": "code",
    "country": "country"
  }
}
```
***

### ShEx

Location

``` ShEx
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix sh: <http://www.w3.org/ns/shacl#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix ejp-s: <http://purl.org/ejp-rd/metadata/shapes/> .
@prefix ejp: <http://purl.org/ejp-rd/vocabulary/> .
@prefix dct: <http://purl.org/dc/terms#> .
@prefix dcat: <http://www.w3.org/ns/dcat#> .
@prefix skos: <http://www.w3.org/2004/02/skos/core#> .

ejp-s:LocationShape
     a rdfs:Class, sh:NodeShape ;
       sh:nodeKind sh:IRI ;
       sh:targetClass ejp:Location ;
       rdfs:label "Location" ;
       rdfs:subClassOf rdfs:Resource .
```



***

### Example turtle

An example rdf of location

```ttl

ejp:PatientRegistryDataset_ErdriDOR_2478_Organisation_Location
            a        ejp:Location ;
                     ejp:country  "GERMANY" .

```
