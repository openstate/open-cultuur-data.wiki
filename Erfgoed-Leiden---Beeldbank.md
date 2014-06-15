De set bestaat momenteel  een kleine 80.000 records.

**Suggested mapping for implementation**

|Combined index field|Source field(s)|Comment|
| ------------- |:-------------:| -----------:|
|title|title|Dit veld stond niet in het datablog. VERDER GELDT VOOR ALLE VELDEN: Als ik kijk naar de OpenSearch resultaten (e.g. http://www.archiefleiden.nl/api/opensearch/?searchTerms=Raedtwijck) moeten we de DC velden uit het datablog aanhouden (http://www.opencultuurdata.nl/wiki/regionaal-archief-leiden-beeldbank/) + meer! Datablog laten herschrijven?|
|description|dc:description||
|date|dc:date||
|authors|dc_creator||
|media_urls|ese:isShownBy|Vraag me af wat hier de beste aanpak is. Je kunt ervoor kiezen de link te kiezen binnen deze velden die eindigt op het veld <value> met de grootste afbeelding (meestal 1200x1200?) en dan nog .jpg er achter te zetten.|
|meta.rights|dc_rights||
|meta.original_object_id|link|Wist anders niet wat nog een geschikt veld kon zijn|
|meta.original_object_urls|link||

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