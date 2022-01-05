Welcome to the openDS wiki!

This page provides background information and documentation needed for openDS design and planning work (part of DiSSCo Prepare WP6). 

## Background ## 

1. [DiSSCo Tech blog post](https://dissco.tech/2020/03/31/what-is-a-digital-specimen/): What is a Digital Specimen? 
2. [FAQs](https://github.com/DiSSCo/openDS/blob/master/faqs/faq.md): Here we have answers to frequently asked questions about Digital Specimens, the openDS specification and the benefits of the openDS approach. You can also find there an explanation of [how openDS and the Extended Specimen Network](https://github.com/DiSSCo/openDS/blob/master/faqs/faqcompare.md) are related.
3. For a detail contextual background of how openDS is positioned in the wider data and ontology landscape read [Positioning openDS in the landscape](https://github.com/DiSSCo/openDS/blob/master/positioning-opends.md). 

## Get started with openDS work on Github ## 

We have regular WP6 working meeting where the openDS design work is discussed. We also use Github issues for clarification and questions. (please sign up for GitHub and let us know your GitHub username if you want to contribute). 

## Current work ##

As of Jan 2022:

We are focusing on data modelling, ontology and validation work. Along with that we are also thinking about various [use cases](https://github.com/DiSSCo/openDS/blob/master/Use-cases.md).

### Data modelling framework ###   

A WikiBase [tool](https://tools.dissco.tech/) that is configured to create an abstraction of the DiSSCo data model. We are looking into various data classes within the DiSSCo use cases and exploring items and properties. This tool will be used to create the schema for various Digital Objects. [Background reading](https://github.com/DiSSCo/openDS/blob/master/data-model/data-model-intro.md) on opends data model --this page shows our initial thinking about opends which is evolving at the moment.

[This SPARQL-Query](http://dissco-mf.bgbm.org:8181/w/index.php?title=Project:Type_Complete_Query&action=raw) is used to extract the abstract vocabulary definitions and groups them for each section. Based on that query, [this NodeJS script](https://github.com/DiSSCo/ODS_rdf_validator/blob/main/build_shex_pipeline/build_shex_schema.js) builds [Shape Expressions](http://shex.io/) which serve to describe and semantically validate the shape of an OpenDS object.
(TODO: update the link to the SPARQL-Query)

The latest Shex schema is found here: https://nsidr.org/objects/20.5000.1025/SemanticODSShexSchema?payload=ods_schema

### ODS Ontology ### 

TODO: Add ontology work details or links 

### RDF Validator ### 

[This project](https://github.com/DiSSCo/ODS_rdf_validator) provides a node.js-based micro service for semantic RDF validation of jsonld data against a defined schema based on the ODS ontology. The idea is to call this micro service from Cordra JavaScript during the [lifecycle hooks](https://www.cordra.org/documentation/design/javascript-lifecycle-hooks.html) (e.g. "beforeSchemaValidation"), and accordingly allow or reject the creation/update of the digital specimen.

### Example output ### 

[Object Id: 20.5000.1025/f9dd382c670e64cccf21](https://hdl.handle.net/20.5000.1025/f9dd382c670e64cccf21)

This Digital Object uses ODS Ontology terms and was based on the object schema that came from the modelling and RDF validation task.  

