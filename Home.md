# Welcome to the DEIMS-SDR data product and site information to ISO metadata semantic mapping and implementation wiki!

## Background
DEIMS-SDR is a catalog of information and portal to discover and share digital geospatial resources about LTER research sites aggregated in networks producing series of data products based on observational datasets managed by organizations and people with a global extent.
In order to provide harmonized semantic definition and common syntactic encoding of the descriptive information for easy reuse in an Spatial Data Infrastructure on local, regional, global or project specific level, the ISO Geographic Metadata Language was used as fundamental information model. As first the dataset metadata produced and shared using DEIMS were encoded in ISO GMD by implementing system module allowing exporting each dataset content node in an XML encoding following ISO19139 technical specification. This work was done in previous project and the souce code is available here: https://github.com/klimeto/deims_iso19139_module 

## Semantic Mapping
Documentation available for DEIMS-SDR metadata models https://data.lter-europe.net/deims/documentation on one side and ISO standards and INSPIRE metadata technical guidelines https://inspire.ec.europa.eu/Technical-Guidelines2/Metadata/6541 were used to develop mapping tables used as inputs for implementation. Example of the mapping table can be found here: https://docs.google.com/spreadsheets/d/e/2PACX-1vR2Q0q3TGbixko7wLRjxXkK_4puXku51VHCy0W1nG8O5lrC5zqCcLD26AyLTUMM9qlH3ibVReK-m6Jq/pubhtml?gid=0&single=true

## Implementation
PHP language was used to implement the semantic mapping and provide automatic Extract-Transform-Load (ETL) procedure for the content of site and data product content types exposed as:
* Site harvesting list encoded in XML providing URL addresses to XML encoding for site information based on INSPIRE ENvironmental Monitoring Facility data model: https://data.lter-europe.net/deims/emf/harvest_list
* Data product nodes list encoded in JSON providing URL addresses to return JSON encoding of individual data product metadata: https://data.lter-europe.net/deims/data_product/harvesting_json 

Above endpoint were used as main inputs into the main scripts:
* [emf2iso.php](https://github.com/klimeto/emf2iso/blob/master/emf2iso.php)
* [product2iso.php](https://github.com/klimeto/emf2iso/blob/master/product2iso.php)

The scripts can be executed directly from the command line using the following commands:
* sudo php emf2iso.php
* sudo php product2iso.php
 
The main scripts loops through all available nodes and sends it to main ETL functions implemented as PHP functions that do the job. The semantic mapping is encoded in the following php classes:
* [emfJson2isoXml()](https://github.com/klimeto/emf2iso/blob/master/lib/emfjson2isoxml.php) for site information encoded in EMF JSON
* [productJson2isoXml()](https://github.com/klimeto/emf2iso/blob/master/lib/productjson2isoxml.php#L5) for product information + related information encoded in DEIMS-SDR node JSON

Individual extraction, transformation and load rules are encoded directly in the above mentioned classes.

## Future plans
Further develop config files encoded in JSON to be used as input data defining rules for ETL process to be implemented in any programming language for DEIMS-SDR content types data product and site, etc. based on following files:
* [config_data_product.json](https://github.com/klimeto/emf2iso/blob/master/config/config_data_product.json)
* [config_site.json](https://github.com/klimeto/emf2iso/blob/master/config/config_site.json)