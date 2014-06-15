C.a. 500 000 scans van archieven. 

This dataset is already in the master branch and production API. For more information and the implemented Mapping: http://docs.opencultuurdata.nl/user/datasets.html


## Data
API: http://www.gahetna.nl/beeldbank-api/opensearch

Overzicht archieven: https://www.gahetna.nl/sites/default/files/bijlagen/archiefinventarissen_met_scans_die_beschikbaar_zijn_onder_een_public_domain_of_cc0_verklaring_0.pdf

Description document API:
http://www.gahetna.nl/beeldbank-api/opensearch/description-document

Hoe de API werkt kan worden geïllustreerd aan de hand van de scans van het archief van de Abdij van Rijnsburg, Archiefinvenaris 3.18.20. De URL van de API ziet er dan als volgt uit.

http://www.gahetna.nl/beeldbank-api/opensearch/?q=3.18.20&count=100&startIndex=1

De API geeft per keer maximaal 100 records terug (&count=100) en start met het tonen ervan op pagina 1 (&startIndex=1). Wanneer er meer records dan 100 zijn (<opensearch:totalResults>) kan de pagina worden opgeplust tot het laatste resultaat is bereikt. Een record is in het geval van Scans van Archieven een inventarisnummer. Een records kan meerdere scans in zich herbergen.

Via het veld <field name=”Inventarisnummer”> kunnen de records weer gemakkelijk gekoppeld worden aan de XML van de Archiefinventarissen.

## Licentie
Omdat het materiaal betreft onder Public Domain of CC0 is een licentievermelding niet nodig. Een bronvermedling wordt altijd wel op prijs gesteld. Mocht die toegevoegd worden dan kunnen daar de volgende elementen in benoemd worden.

Nationaal Archief, Den Haag, [nummer toegang xx.xx.xx], inv.nr. [xxx]

## Contact
Meer informatie op www.gahetna.nl/opendata via @timmietovenaar of via info@nationaalarchief.nl