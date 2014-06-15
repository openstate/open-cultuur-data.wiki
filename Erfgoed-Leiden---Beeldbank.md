De set bestaat momenteel  een kleine 80.000 records.

**Suggested mapping for implementation**

|Combined index field|Source field(s)|Comment|
| ------------- |:-------------:| -----------:|
|title|title|Dit veld stond niet in het datablog. VERDER GELDT VOOR ALLE VELDEN: Als ik kijk naar de OpenSearch resultaten (e.g. http://www.archiefleiden.nl/api/opensearch/?searchTerms=Raedtwijck) moeten we de DC velden uit het datablog aanhouden (http://www.opencultuurdata.nl/wiki/regionaal-archief-leiden-beeldbank/) + meer! Datablog laten herschrijven?|


## Data
Opensearch API: http://www.archiefleiden.nl/api/opensearch/description-document

Hieronder een overzicht van de te bevragen velden en de bijhorende Dublin Core mapping:

opensearch.mapping.Beschrijving=dc_description

opensearch.mapping.Copyright=dc_rights

opensearch.mapping.Plaatsnaam=dc_coverage

opensearch.mapping.Techniek=dc_type

opensearch.mapping.Datum_maken=dc_created

opensearch.mapping.Maker=dc_creator

opensearch.mapping.Formaat=dc_format

opensearch.mapping.Trefwoord=dc_subject

opensearch.mapping.Datum_periodeblok=dc_date

opensearch.mapping.collectienaam=dc_isPartOf

opensearch.mapping.Soort_document=dc_type

## Licentie
De metadata wordt aangeboden via een CCO en de content via een CC BY SA licentie

## Contact
Vragen over deze dataset? Mail naar w.hasselo@leiden.nl of via twitter @WaltherH