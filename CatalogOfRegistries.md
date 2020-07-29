### Metadata model figure

<p align="center"> 
    <a href="https://drive.google.com/drive/u/0/folders/1iSQSKGxFgNqMXU_1p_vLaJSGSTm6zV7c" target="_blank">
        <img src="https://github.com/EBISPOT/ejprd-metadata-models/blob/master/images/vp_model.gif"> 
    </a>
</p>

***

### ShEx

``` ShEx
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix sh: <http://www.w3.org/ns/shacl#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix ejp-s: <http://purl.org/ejp-rd/metadata/shapes/> .
@prefix ejp: <http://purl.org/ejp-rd/vocabulary/> .
@prefix dct: <http://purl.org/dc/terms#> .
@prefix dcat: <http://www.w3.org/ns/dcat#> .
@prefix skos: <http://www.w3.org/2004/02/skos/core#> .

ejp-s:CatalogOfRegistriesShape
    a rdfs:Class, sh:NodeShape ;
    sh:nodeKind sh:IRI;
    sh:targetClass ejp:CatalogOfRegistries ;
    rdfs:label "CatalogOfRegistries" ;
    rdfs:subClassOf rdfs:Resource ;

    sh:property [
        sh:path dct:publisher ;
        sh:name "Organisation" ;
        sh:description "The organisation that published a catalog of registries." ;
        sh:class ejp:Organisation; 
        sh:node ejp-s:OrganisationShape ;
        sh:maxCount 1 ;
        sh:minCount 1 ;
    ] ;
    sh:property [
        sh:path dcat:dataset ;
        sh:name "patientRegistryDataset" ;
        sh:description "A patient registry dataset." ;
        sh:class ejp:PatientRegistryDataset; 
        sh:node ejp-s:PatientRegistryDatasetShape;
        sh:minCount 1 ;
    ] .
     
ejp-s:OrganisationShape
    a rdfs:Class, sh:NodeShape ;
    sh:nodeKind sh:IRI;
    sh:targetClass ejp:Organisation ;
    rdfs:label "Organisation" ;
    rdfs:subClassOf rdfs:Resource ;

    sh:property [
        sh:path dct:spatial ;
        sh:name "Location" ;
        sh:description "The country where the organisation is situated." ;
        sh:class ejp:Location;
        sh:node ejp-s:LocationShape ;
        sh:maxCount 1 ;
        sh:minCount 1 ;
    ] .
    
ejp-s:PatientRegistryDatasetShape
    a rdfs:Class, sh:NodeShape ;
    sh:nodeKind sh:IRI;
    sh:targetClass ejp:PatientRegistryDataset ;
    rdfs:label "PatientRegistryDataset" ;
    rdfs:subClassOf rdfs:Resource ;

    sh:property [
        sh:path ejp:populationCoverage ;
        sh:name "PopulationCoverage" ;
        sh:description "The country from which the patients in the dataset come from." ;
        sh:class ejp:Location;
        sh:node ejp-s:LocationShape ;
        sh:minCount 1 ;
    ] ;
    sh:property [
        sh:path dcat:theme ;
        sh:name "DiseaseCode" ;
        sh:description "The disease code." ;
        sh:node ejp-s:DiseaseCodeShape ;
        sh:minCount 1 ;
    ] ;
    sh:property [
        sh:path dct:publisher ;
        sh:name "Organisation" ;
        sh:description "The organisation that published a catalog of registries." ;
        sh:class ejp:Organisation; 
        sh:node ejp-s:OrganisationShape ;
        sh:maxCount 1 ;
        sh:minCount 1 ;
    ] .
    
ejp-s:DiseaseCodeShape
    a rdfs:Class, sh:NodeShape ;
    sh:nodeKind sh:IRI;
    sh:targetClass ejp:DiseaseCode ;
    rdfs:label "DiseaseCode" ;
    rdfs:subClassOf rdfs:Resource ;

    sh:property [
        sh:path skos:inConceptSchema ;
        sh:name "PopulationCoverage" ;
        sh:description "The country from which the patients in the dataset come from." ;
        sh:node ejp:DiseaseCodeSystem ;
        sh:maxCount 1 ;
        sh:minCount 1 ;
    ] .


ejp-s:LocationShape
    a rdfs:Class, sh:NodeShape ;
    sh:nodeKind sh:IRI ;
    sh:targetClass ejp:Location ;
    rdfs:label "Localtion" ;
    rdfs:subClassOf rdfs:Resource .

```

***

### Example turtle

```ttl
@prefix :      <http://purl.org/ejp-rd/vocabulary/> .
@prefix dc:    <http://purl.org/dc/elements/1.1/> .
@prefix dcat:  <http://www.w3.org/ns/dcat#> .
@prefix dct:   <http://purl.org/dc/terms/> .
@prefix ejp:   <http://purl.org/ejp-rd/vocabulary/> .
@prefix foaf:  <http://xmlns.com/foaf/0.1/> .
@prefix ordo:  <http://www.orpha.net/ORDO/> .
@prefix owl:   <http://www.w3.org/2002/07/owl#> .
@prefix rdf:   <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs:  <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xml: <http://www.w3.org/XML/1998/namespace> .
@prefix xsd:   <http://www.w3.org/2001/XMLSchema#> .





ejp:ErdriDOR_Location
        a            ejp:Location ;
        ejp:country  "Italy" .

ejp:ErdriDOR  a      ejp:Organisation ;
        dct:spatial  ejp:ErdriDOR_Location ;
        foaf:page    "https://eu-rd-platform.jrc.ec.europa.eu/erdridor/" .

ejp:CatalogOfRegistries_ErdriDOR
        a                   ejp:CatalogOfRegistries ;
        dct:publisher       ejp:ErdriDOR ;
        dct:title           "ERDRI.dor" , "European Directory of Registries" ;
        dcat:dataset        ejp:PatientRegistryDataset_ErdriDOR_2444 , ejp:PatientRegistryDataset_ErdriDOR_4505 , ejp:PatientRegistryDataset_ErdriDOR_4353 , ejp:PatientRegistryDataset_ErdriDOR_4485 , ejp:PatientRegistryDataset_ErdriDOR_4529 , ejp:PatientRegistryDataset_ErdriDOR_4607 , ejp:PatientRegistryDataset_ErdriDOR_2151 , ejp:PatientRegistryDataset_ErdriDOR_2424 , ejp:PatientRegistryDataset_ErdriDOR_2514 , ejp:PatientRegistryDataset_ErdriDOR_2501 , ejp:PatientRegistryDataset_ErdriDOR_2935 , ejp:PatientRegistryDataset_ErdriDOR_2208 , ejp:PatientRegistryDataset_ErdriDOR_4201 , ejp:PatientRegistryDataset_ErdriDOR_2210 , ejp:PatientRegistryDataset_ErdriDOR_4601 , ejp:PatientRegistryDataset_ErdriDOR_2484 , ejp:PatientRegistryDataset_ErdriDOR_2851 , ejp:PatientRegistryDataset_ErdriDOR_4605 , ejp:PatientRegistryDataset_ErdriDOR_2427 , ejp:PatientRegistryDataset_ErdriDOR_4351 , ejp:PatientRegistryDataset_ErdriDOR_2001 , ejp:PatientRegistryDataset_ErdriDOR_4560 , ejp:PatientRegistryDataset_ErdriDOR_2665 , ejp:PatientRegistryDataset_ErdriDOR_4301 , ejp:PatientRegistryDataset_ErdriDOR_4531 , ejp:PatientRegistryDataset_ErdriDOR_2205 , ejp:PatientRegistryDataset_ErdriDOR_2478 , ejp:PatientRegistryDataset_ErdriDOR_2401 , ejp:PatientRegistryDataset_ErdriDOR_2548 , ejp:PatientRegistryDataset_ErdriDOR_2918 , ejp:PatientRegistryDataset_ErdriDOR_2901 , ejp:PatientRegistryDataset_ErdriDOR_2923 , ejp:PatientRegistryDataset_ErdriDOR_2910 , ejp:PatientRegistryDataset_ErdriDOR_2659 , ejp:PatientRegistryDataset_ErdriDOR_2201 , ejp:PatientRegistryDataset_ErdriDOR_2904 , ejp:PatientRegistryDataset_ErdriDOR_3201 , ejp:PatientRegistryDataset_ErdriDOR_2343 , ejp:PatientRegistryDataset_ErdriDOR_4582 , ejp:PatientRegistryDataset_ErdriDOR_2927 , ejp:PatientRegistryDataset_ErdriDOR_2517 , ejp:PatientRegistryDataset_ErdriDOR_2405 , ejp:PatientRegistryDataset_ErdriDOR_2503 ; 
        dcat:themeTaxonomy  <http://www.orphadata.org/data/ORDO/ordo_orphanet.owl> .
```
