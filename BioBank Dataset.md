```json
{
   "BiobankDataset":{
      "title":"identifier",
      "publisher":"publisher",
      "name":"name",
      "theme": "theme",
      "location":{
          "street": "street",
          "city": "city",
          "code": "code",
          "country": "country"
        }
    }

}
```

### ShEx

```ShEx

PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX ejp: <http://purl.org/ejp-rd/vocabulary/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX sio: <http://semanticscience.org/resource/>
PREFIX ejprd: <https://www.ejprarediseases.org/metadata/core#>


ejp-s:BiobankDatasetShape {
    dc:identifier IRI /^http:\/\/purl\.org\/dc\/elements\/1.1\/id#[0-9]+/ ;
    ejprd:hostejpituition xsd:string;
    sio:name xsd:string ;
    sio:city xsd:string ;
    sio:country xsd:string
}


```


### Example turtle
```turtle
@prefix dc: <http://purl.org/dc/elements/1.1/> .
@prefix ejp: <http://purl.org/ejp-rd/vocabulary/> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix sio: <http://semanticscience.org/resource/> .
@prefix ejprd: <https://www.ejprarediseases.org/metadata/core#> .


<http://ejprd.fair-dtls.surf-hosted.nl:8080/dataset/bbmri-eric:ID:DE_ASK-Tx:collection:all_samples> a <http://www.w3.org/ns/ldp#Resource>,     <http://www.w3.org/ns/ldp#RDFResource> .

<https://directory.bbmri-eric.eu//api/v2/eu_bbmri_eric_collections/bbmri-eric:ID:DE_ASK-Tx:collection:all_samples>
 a                <http://purl.org/ejp-rd/vocabulary/BiobankDataset>;
                  <http://purl.org/dc/terms/title> "Main collection of Asklepios Biobank fÃ¼r Lungenerkrankungen";
                  <http://purl.org/dc/terms/publisher> [
                  <http://purl.org/dc/terms/title> "Asklepios Biobank fÃ¼r Lungenerkrankungen";
                  <http://purl.org/dc/terms/spatial> [
                  <http://www.w3.org/ns/dcat#country-name> "DE";
                  <http://www.w3.org/ns/dcat#locality> ""
                  ]
                  ];
<http://www.w3.org/ns/dcat#theme> <http://identifiers.org/icd/C37>,
                                  <http://identifiers.org/icd/C78>,
                                  <http://identifiers.org/icd/Q85>,
                                  <http://identifiers.org/icd/J98>,
                                  <http://identifiers.org/icd/C34>,
                                  <http://identifiers.org/icd/J84>,
                                  <http://identifiers.org/icd/J70>,
                                  <http://identifiers.org/icd/B44>,
                                  <http://identifiers.org/icd/D21>,
                                  <http://identifiers.org/icd/D36>,
                                  <http://identifiers.org/icd/C45> .
```
