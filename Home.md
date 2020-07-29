# EJPRD Virtual platform Metadata Model for registries, biobanks, catalogs and bio-tools



## What is EJPRD
***
The [European Joint Programme (EJP) for Rare Disease](http://www.ejprarediseases.org) virtual platform is focus on making the rare diseases resources (consisting of Biobanks, Catalogs, BioTools etc) data discoverable  and interoperable for the rare diseases research.   
***


## The EJPRD Virtual Platform
A standardise data exchange format is needed to foster the ability of researchers to identify appropriate EJPRD models for information sharing within the EJPRD community's virual platform for resource discovery and interoperability.

We propose that the standards described here serve as the starting point for the community wide adoption.


# THE EJPRD-VP  METADATA MODEL


The EJPRD-VP metadata model consists of common elements to the EJPRD resurces such as BioTools, Catalogs, Registries, rare diseases research projects, among others.  

<p align="center">
    <a href="https://drive.google.com/drive/u/0/folders/1iSQSKGxFgNqMXU_1p_vLaJSGSTm6zV7c" target="_blank">
        <img src="https://github.com/EBISPOT/ejprd-metadata-models/blob/master/images/ejprd-resources.png">
    </a>
</p>

The model is based on and builds on existing standards, such as the [European Rare Disease Registry Infrastructure](https://eu-rd-platform.jrc.ec.europa.eu) and the [Common Data Elements](http://www.erare.eu/sites/default/files/SetCommonData-EU%20RD%20Platform_CDS%20_final.pdf) from the rare disease community and other more generalised standards for data sharing such as the W3C [DCAT vocabulary](https://www.w3.org/TR/vocab-dcat/). We are also working to align with similar schema standarisation efforts such as [RD connect semantic model](https://github.com/LUMC-BioSemantics/Rare-Disease-Semantic-Model), [schema.org](https://schema.org), [bioschemas](https://bioschemas.org), [MIABIS](https://github.com/MIABIS/miabis/wiki) and [GA4GH](https://www.ga4gh.org) see also [schema blocks](https://schemablocks.org) and [phenopackets](http://phenopackets.org).

***
>### Status: Release Version 1.0.0 -  1st July, 2020. This is currently subject to further discussion.

***

There are three modules in this pipeline: The first is the metadata model which captures the features of the Virtual platform for the EJPRD Catalog of catalogs showing the entity relationship diagrams Virtual Platform Model. The metadata consists of the following:

### Virtual Platform Model
* Metadata Modules
  * [Catalog of Registries](https://github.com/EBISPOT/ejprd-metadata-models/wiki/CatalogOfRegistries)
  * [Patient Registry Dataset](https://github.com/EBISPOT/ejprd-metadata-models/wiki/PatientRegistryDataset)
  * [Disease Code](https://github.com/EBISPOT/ejprd-metadata-models/wiki/DiseaseCode)
  * [Disease Code System](https://github.com/EBISPOT/ejprd-metadata-models/wiki/DiseaseCodeSystem)
  * [Organisation](https://github.com/EBISPOT/ejprd-metadata-models/wiki/Organisation)
  * [Location](https://github.com/EBISPOT/ejprd-metadata-models/wiki/Location)
* Additional Models
  * [Catalog](https://github.com/EBISPOT/ejprd-metadata-models/wiki/Catalog)

  * [Catalog-Biobank](https://github.com/EBISPOT/ejprd-metadata-models/wiki/Catalog-Biobank)

  * [Study Design](https://github.com/EBISPOT/ejprd-metadata-models/wiki/studydesign)

  * [Biological-Sample](https://github.com/EBISPOT/ejprd-metadata-models/wiki/biologicalSample)

  * [Catalog Patient Registry](https://github.com/EBISPOT/ejprd-metadata-models/wiki/catalogpatientregistry)

  * [Biological Sample](https://github.com/EBISPOT/ejprd-metadata-models/wiki/biologicalSamplePatient)


  * [Organisation](https://github.com/EBISPOT/ejprd-metadata-models/wiki/Organisation1)

  * [Date Time](https://github.com/EBISPOT/ejprd-metadata-models/wiki/datetime)

  * [Property Value](https://github.com/EBISPOT/ejprd-metadata-models/wiki/propertyvalue)

  * [Location](https://github.com/EBISPOT/ejprd-metadata-models/wiki/Location1)


  * [EUPID](https://github.com/EBISPOT/ejprd-metadata-models/wiki/eupid)

  * [Coding System](https://github.com/EBISPOT/ejprd-metadata-models/wiki/codingsystem)

  * [Code](https://github.com/EBISPOT/ejprd-metadata-models/wiki/code)

  * [EJPRD Context](https://github.com/EBISPOT/ejprd-metadata-models/wiki/ejprdcontext)




#### EJPRD VP MODEL

<p align="center">
    <a href="https://drive.google.com/drive/u/0/folders/1iSQSKGxFgNqMXU_1p_vLaJSGSTm6zV7c" target="_blank">
        <img src="https://github.com/EBISPOT/ejprd-metadata-models/blob/master/images/vp_model.gif">
    </a>
</p>




The second module is the metadata validator, this module is to validate resources against a source of truth as shown in [VPM](https://github.com/EBISPOT/ejprd-metadata-models/blob/master/images/vp_model.gif). The third module is the Semantic representation and integration [EJP-Ontology](https://github.com/EBISPOT/EJP-Ontology) of the metadata models to facilitate rare disease resources' data Interoperable (the 'I' in FAIR). Version 0.1.0. License CC0.




## Feedback
Your feedback is more than welcome it will help us improve our semantic data model. Please use [ejprd-metadata-models github issues](https://github.com/EBISPOT/ejprd-metadata-models/issues) to provide your feedback. If you are new to github please see [this video](https://www.youtube.com/watch?v=TJlYiMp8FuY) to know more about github issues.   
