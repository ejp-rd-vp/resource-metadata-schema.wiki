```json
{
   "catalog":{
      "identifier":"identifier",
      "alternative":"alternative",
      "about":{
           "code":{
              "id":"ID",
              "url":"url",
              "label":"label",
              "description":"description"
           }
        },

      "name":"name",
      "description":"description",
      "homepage":"homepage",
      "sameAs":"same name as",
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
PREFIX ejp-s: <http://purl.org/ejp-rd/vocabulary/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX sio: <http://semanticscience.org/resource/>
PREFIX ejp: <https://www.ejprarediseases.org/metadata/core#>
PREFIX  dc: <http://purl.org/dc/elements/1.1/>
PREFIX  dcat: <http://www.w3.org/ns/dcat#>
PREFIX  dct: <http://purl.org/dc/terms/>
PREFIX  ejp: <http://purl.org/ejp-rd/vocabulary/>
PREFIX  owl: <http://www.w3.org/2002/07/owl#>
PREFIX  rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX  rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX  xml: <http://www.w3.org/XML/1998/namespace>
PREFIX  xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX  dcterms: <http://purl.org/dc/terms/>
PREFIX  sio: <http://semanticscience.org/resource/>
PREFIX  ejprd: <https://www.ejprarediseases.org/metadata/core#>
PREFIX  obo: <http://purl.obolibrary.org/obo/>
PREFIX  efo: <http://www.ebi.ac.uk/efo/>



ejp-s:catalogShape {
    dc:identifier  xsd:string ;
    dcterms:alternativeSIO_000116 xsd:string ;
    sio:SIO_000116 xsd:string ;
    sio:description xsd:string ;
    ejp:about @ejp-s:codeShape ;
    obo:location @ejp-s:organisationShape
    }

ejp-s:codeShape{
    ejp:id xsd:string ;
    sio:SIO_000811 xsd:string ;
    rdfs:label xsd:string ;
    ejp:descritpiton xsd:string
    }

ejp-s:organisationShape {
    obo:SIO_000116 xsd:string ;
    obo:NCIT_C62574 xsd:string ;
    obo:OMIABIS_0000017 xsd:string ;
    sio:SIO_000172 @ejp-s:locationShape
    }

ejp-s:locationShape {
    sio:street xsd:string;
    sio:SIO_000665 xsd:string ;
    obo:code xsd:string ;
    sio:SIO_000664 xsd:string
    }


```


### Example turtle
```turtle
@prefix :      <http://purl.org/ejp-rd/vocabulary/> .
@prefix dct:   <http://purl.org/dc/terms/> .
@prefix rdf:   <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix owl:   <http://www.w3.org/2002/07/owl#> .
@prefix xsd:   <http://www.w3.org/2001/XMLSchema#> .
@prefix ejp:   <http://purl.org/ejp-rd/vocabulary/> .
@prefix ordo:  <http://www.orpha.net/ORDO/> .
@prefix rdfs:  <http://www.w3.org/2000/01/rdf-schema#> .
@prefix dcat:  <http://www.w3.org/ns/dcat#> .
@prefix foaf:  <http://xmlns.com/foaf/0.1/> .
@prefix dc:    <http://purl.org/dc/elements/1.1/> .

ejp:Orphanet_Location
        a            ejp:Location ;
        ejp:country  "France" .

ejp:Orphanet  a      ejp:Organisation ;
        dct:spatial  ejp:Orphanet_Location ;
        foaf:page    "https://www.orpha.net" .

ejp:CatalogOfRegistries_Orphanet
        a                   ejp:CatalogOfRegistries ;
        dct:publisher       ejp:Orphanet ;
        dct:title           "Orphanet" ;
        dcat:dataset        ejp:PatientRegistryDataset_Orphanet_67122 , ejp:PatientRegistryDataset_Orphanet_121662 , ejp:PatientRegistryDataset_Orphanet_43641 , ejp:PatientRegistryDataset_Orphanet_111036 , ejp:PatientRegistryDataset_Orphanet_30204 , ejp:PatientRegistryDataset_Orphanet_1280 , ejp:PatientRegistryDataset_Orphanet_82115 , ejp:PatientRegistryDataset_Orphanet_77477 , ejp:PatientRegistryDataset_Orphanet_73010 , ejp:PatientRegistryDataset_Orphanet_67105 , ejp:PatientRegistryDataset_Orphanet_125552 , ejp:PatientRegistryDataset_Orphanet_33607 , ejp:PatientRegistryDataset_Orphanet_124074 , ejp:PatientRegistryDataset_Orphanet_36358 , ejp:PatientRegistryDataset_Orphanet_78340 , ejp:PatientRegistryDataset_Orphanet_106242 , ejp:PatientRegistryDataset_Orphanet_78701 , ejp:PatientRegistryDataset_Orphanet_68286 , ejp:PatientRegistryDataset_Orphanet_107116 , ejp:PatientRegistryDataset_Orphanet_19068 , ejp:PatientRegistryDataset_Orphanet_119161 , ejp:PatientRegistryDataset_Orphanet_63354 , ejp:PatientRegistryDataset_Orphanet_112172 , ejp:PatientRegistryDataset_Orphanet_67027 , ejp:PatientRegistryDataset_Orphanet_122681 , ejp:PatientRegistryDataset_Orphanet_38065 , ejp:PatientRegistryDataset_Orphanet_126494 , ejp:PatientRegistryDataset_Orphanet_88000 , ejp:PatientRegistryDataset_Orphanet_77504 , ejp:PatientRegistryDataset_Orphanet_76331 , ejp:PatientRegistryDataset_Orphanet_67980 , ejp:PatientRegistryDataset_Orphanet_119620 , ejp:PatientRegistryDataset_Orphanet_9996 , ejp:PatientRegistryDataset_Orphanet_67689 , ejp:PatientRegistryDataset_Orphanet_64616 , ejp:PatientRegistryDataset_Orphanet_98122 , ejp:PatientRegistryDataset_Orphanet_49974 , ejp:PatientRegistryDataset_Orphanet_67113 , ejp:PatientRegistryDataset_Orphanet_37861 , ejp:PatientRegistryDataset_Orphanet_122640 , ejp:PatientRegistryDataset_Orphanet_38575 , ejp:PatientRegistryDataset_Orphanet_30451 , ejp:PatientRegistryDataset_Orphanet_73004 ,  ejp:PatientRegistryDataset_Orphanet_99107 , ejp:PatientRegistryDataset_Orphanet_63685 , ejp:PatientRegistryDataset_Orphanet_27573 , ejp:PatientRegistryDataset_Orphanet_91475 , ejp:PatientRegistryDataset_Orphanet_62139 , ejp:PatientRegistryDataset_Orphanet_67114 , ejp:PatientRegistryDataset_Orphanet_125475 , ejp:PatientRegistryDataset_Orphanet_119121 , ejp:PatientRegistryDataset_Orphanet_127447 , ejp:PatientRegistryDataset_Orphanet_67225 , ejp:PatientRegistryDataset_Orphanet_109987 , ejp:PatientRegistryDataset_Orphanet_90936 , ejp:PatientRegistryDataset_Orphanet_67964 , ejp:PatientRegistryDataset_Orphanet_67663 , ejp:PatientRegistryDataset_Orphanet_94637 , ejp:PatientRegistryDataset_Orphanet_76334 , ejp:PatientRegistryDataset_Orphanet_112183 , ejp:PatientRegistryDataset_Orphanet_31178 , ejp:PatientRegistryDataset_Orphanet_125531 , ejp:PatientRegistryDataset_Orphanet_77475 ;
        dcat:themeTaxonomy  <http://www.orphadata.org/data/ORDO/ordo_orphanet.owl> .



```
