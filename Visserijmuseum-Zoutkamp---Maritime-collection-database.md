**Suggested mapping for implementation**

|Combined index field|Source field(s)|Comment|
| ------------- |:-------------:| -----------:|
|title|title||	
|description|Niet aanwezig?|Volgens datablog is dit veld er wel, maar ik zie het niet terug.|
|date|Niet aanwezig?|Dit is er wel, maar zie het niet terug. Voorbeeld: zie http://www.maritiemdigitaal.nl/index.cfm?event=search.getdetail&id=136000002|
|authors|creator||	
|media_urls|image||	
|meta.rights|Niet aanwezig?|Metadata = CC0, afbeeldingen = CC BY-SA. Let op: deze voorwaarden zijn alleen van toepassing op de gegevens van het Visserijmuseum Zoutkamp. Voor de gegevens van de andere musea in Maritiem Digitaal geldt, dat ze nog niet als Open Data beschikbaar zijn.|
|meta.original_object_id|priref||	
|meta.original_object_urls|Parsen nodig|http://www.maritiemdigitaal.nl/index.cfm?event=search.getdetail&id=<PRIREF>|

Metadata en lage resolutie afbeeldingen van 562 voorwerpen uit de collectie van het Visserijmuseum Zoutkamp. 

## Data
Ontwikkelaars kunnen gebruik maken van de Adlib API van Maritiem Digitaal om de gegevens te doorzoeken en op te halen. De Adlib API retourneert een XML-bestand. De URL van de API is http://mmr.adlibhosting.com/madigopacx. De databasenaam is ChoiceMardig. Op de website van Adlib is algemene documentatie over de Adlib API te vinden: http://api.adlibsoft.com/site/. Let op: voorwaarde is dat API calls zo gespecificeerd worden dat ze alléén de gegevens van het Visserijmuseum Zoutkamp retourneren! De volgende API call haalt de eerste 10 objecten uit de collectie van het Visserijmuseum Zoutkamp op: http://mmr.adlibhosting.com/madigopacx/wwwopac.ashx?database=ChoiceMardig&search=museum=0011&limit=10 Onderstaande aanroep geeft alle objecten van het Visserijmuseum Zoutkamp met het woord ‘kotter’ in één van de metadatavelden: http://mmr.adlibhosting.com/madigopacx/wwwopac.ashx?database=ChoiceMardig&search=(museum=0011 and allfields=kotter)

### Metadata

|collection | Deelcollectie waarbinnen het object valt|
| ------------- |:-------------:|
|creator | Maker van het object|
|description | Omschrijving van het object|
|image | Hyperlink naar een lage resolutie foto van het object in JPG-formaat|
|invo | Uniek identificatienummer van het object binnen de collectieregistratie van het Visserijmuseum Zoutkamp|
|keyword | Trefwoord|
|priref | Uniek identificatienummer van het object binnen de database van Maritiem Digitaal|
|title | Titel van het collectie-object|

## Licentie
oor de metadata gelden geen restrictries voor hergebruik (CC0) en de afbeeldingen worden beschikbaar gesteld onder een Creative Commons Naamsvermelding (CC BY) licentie. Dit houdt in dat de data zonder toestemming van het Visserijmuseum Zoutkamp mogen worden hergebruikt, mits het museum als bron van de gegevens vermeld wordt. Let op: deze voorwaarden zijn alleen van toepassing op de gegevens van het Visserijmuseum Zoutkamp. Voor de gegevens van de andere musea in Maritiem Digitaal geldt, dat ze nog niet als Open Data beschikbaar zijn.

## Contact
Heb je vragen of opmerkingen, neem dan contact op met Willy Bakker: willy@visserijmuseum.com.