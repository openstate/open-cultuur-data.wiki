6200 kaarten.

This dataset is already in the master branch and production API. For more information and the implemented Mapping: http://docs.opencultuurdata.nl/user/datasets.html


## Data

API: http://www.gahetna.nl/beeldbank-api/opensearch

Description document API: http://www.gahetna.nl/beeldbank-api/opensearch/description-document

Wanneer de kaarten van 4.ZHPB (Polderreglementskaarten) als voorbeeld worden genomen ziet de URL er als volgt uit.

http://www.gahetna.nl/beeldbank-api/opensearch/?q=4.ZHPB4&count=100&startIndex=1
De API geeft per keer maximaal 100 records terug (&count=100) en start met het tonen ervan op pagina 1 (&startIndex=1). Wanneer er meer records dan 100 zijn (<opensearch:totalResults>) kan de pagina worden opgeplust tot het laatste resultaat is bereikt. Een record is in het geval van kaarten een inventarisnummer. Een record in sommige gevallen kan meerdere scans van kaarten in zich herbergen. De metadata in XML biedt een uitgebreide beschrijving van de kaart zelf.

Maar de API kan ook bevraagd worden op andere zoektermen uit de beschrijvende metadata van de fotobeschrijving. Kaarten uit het Kaartcollectie Ministerie van Oorlog (4.OPG) met betrekking tot de bouw van een buskruitmagazijn kunnen worden aangeroepen via:

http://www.gahetna.nl/beeldbank-api/opensearch/?q=4.OPG&q=buskruitmagazijn

## Licentie
Omdat het materiaal betreft onder Public Domain of CC0 is een licentievermelding niet nodig. Een bronvermedling wordt altijd wel op prijs gesteld. Mocht die toegevoegd worden dan kunnen daar de volgende elementen in benoemd worden.

Nationaal Archief, Den Haag, [archiefnaam], [periode], nummer toegang [xx.xx.xx], inventarisnummer [xxx]

## Contact
Meer informatie op www.gahetna.nl/opendata via @timmietovenaar of via info@nationaalarchief.nl