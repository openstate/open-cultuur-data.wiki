**Suggested mapping for implementation**

|Combined index field|Source field(s)|Comment|
| ------------- |:-------------:| -----------:|
|title|N/A||
|description|opensearch.mapping.ko_beschrijving|Descripton of the object|
|date|opensearch.mapping.ko_inhoudsdatering|This is a date related to the content of the work, so not date created or issued|
|authors|opensearch.mapping.ko_vervaardiger|Creator|
|media_urls|http://images.memorix.nl/gam/thumb/formaatxformaat/[INSERT ID].jpg.|To be constructed with uuid in permalink: http://www.archiefeemland.nl/collectie/kaarten-en-ontwerptekeningen/detail?id=01442b82-59a4-627e-800f-c63de74fc109|
|meta.rights|DEFAULT|alles http://creativecommons.org/licenses/by-sa/3.0/nl/ (zie http://www.opencultuurdata.nl/wiki/archief-eemland-2/)|
|meta.original_object_id|||	
|meta.original_object_urls|||

Een selectie van 2000(meta data en digitale beelden) kaarten, stadsplannen, plattegronden, overzichtkaarten en ontwerptekeningen van de periode 1553-ca. tot 1985 is gedigitaliseerd en opengesteld.

## Dataset
De complete dataset is op te vragen via deze link:
http://gam.pictura-dp.nl/api/opensearch/?q=*:*

Voor elk object is een scan beschikbaar. Via OpenSearch is de permalink naar het object te vinden. Het unieke ID is hierin opgenomen. Een voorbeeld van een permalink. http://www.archiefeemland.nl/collectie/kaarten-en-ontwerptekeningen/detail?id=01442b82-59a4-627e-800f-c63de74fc109.

We bieden drie verschillende formaten aan van het object namelijk 150×150, 500×500 en 1500×1500.

De opbouw van de link is als volgt:
ttp://images.memorix.nl/gam/thumb/formaatxformaat/idinvoegen.jpg.

Een voorbeeld:
http://images.memorix.nl/gam/thumb/1500×1500/782fa05f-10f1-6d29-7f3b-1f2474ae9073.jpg. De link sluit je af met de extensie .jpg

|DC:description|opensearch.mapping.ko_beschrijving|Beschrijving van het object.|
| ------------- |:-------------:| -----------:|
|DC:date|opensearch.mapping.ko_inhoudsdatering|Dit veld bevat de inhoudsdatering van een object.|
|DC:format|opensearch.mapping.ko_formaat_h_x_b|Bevat het fysieke formaat van het object.|
|DC:type|opensearch.mapping.ko_techniek_en_materiaal|Bevat informatie over de techniek en materiaal soorten van een object.|
|DC:spatial|opensearch.mapping.ko_richting_noorden|Geeft aan waar het noorden zich bevindt op een kaart.|
|opensearch.mapping.ko_watergang|DC:spatial bevat ook informatie over de watergang die zichtbaar is op de objecten.|
|DC:identifier|opensearch.mapping.ko_fotonummer|Geeft het toegekende kaartnummer weer van het object. Elk object is voorzien van een nummer.|
|DC:creator|opensearch.mapping.ko_vervaardiger|Bevat de naam van de vervaardiger|
|DC:available|opensearch.mapping.ko_uitgavedatering|Bevat de datum van uitgave van het object|
|DC:source|opensearch.mapping.ko_archief|Het veld Archief kan verschillende waardes bevatten.Namelijk vanwaar het object afkomstig is vb. het Archief, en het bijbehorende inventarisnummer. Informatie over bijbehorende inventarissennummers zijn weer terug te herleiden naar de Archieven op de website.http://www.archiefeemland.nl/collectie/archieven. Het zoeken naar inventarissen geeft als resultaat meer† informatie over het archief. Het object is een onderdeel van dat betreffende archief.|
|DC:coverage|opensearch.mapping.ko_gemeente|Betreft het gebied van de gemeente(n) die zichtbaar is op de kaarten en of ontwerptekeningen.|
|opensearch.mapping.ko_locatie|DC:coverage bevat ook informatie over de specifieke locatie van het object.|

## Licentie
oor de collectie kaarten en ontwerptekeningen geldt de licentie Creative Commons Naamsvermelding-GelijkDelen, voor de metadata geldt een CC0 1.0 Universeel Publieke Domein Dedicatie (CC0 1.0).

## Contact
Als er vragen en/of opmerkingen zijn, neem dan contact met ons op: archiefeemland@amersfoort.nl t.a.v. Tessa van Santen.