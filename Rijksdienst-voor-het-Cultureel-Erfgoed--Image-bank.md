550.000 images from the Dutch RCE from the past 150 jaar years 

# De Adlib API:
Het adres: http://cultureelerfgoed.adlibsoft.com/harvest/wwwopac.ashx
Meer informatie over de AdlibAPI is te vinden op: http://api.adlibsoft.com/site/

Afbeeldingen: De RCE heeft een “filter” (pointer 1009) ingesteld voor wat betreft de metadata en uit welke dataset (images) gegevens getoond worden.
De url is: http://cultureelerfgoed.adlibsoft.com/harvest/wwwopac.ashx?database=images&search=pointer%201009%20

De belangrijkste velden die doorzoekbaar zijn:
BE = description = Beschrijving
ip = content.subject = trefwoord

Zoekvoorbeelden:
http://cultureelerfgoed.adlibsoft.com/harvest/wwwopac.ashx?database=images&search=pointer%201009%20and%20BE=”interieur”&limit=10&xmltype=grouped

Om te zoeken op plaats, provincie, of monumentnummer, kunt u de volgende velden gebruiken
mD = monument.nummer = monumentnummer
Mn = monument.naam = naam van het monument
mA = monument.provincie = provincie
mE = monument.gemeente = gemeente
mB = monument.plaats = plaats
mS = monument.straat = straat
mH = monument.huisnummer = huisnummer
mU = monument.huisnummer.toevoeging = toevoeging huisnummer
MU = monument.postcode = postcode

Zoekvoorbeelden:
http://cultureelerfgoed.adlibsoft.com/harvest/wwwopac.ashx?database=images&search=pointer%201009%20and%20BE=%22interieur%22&limit=10&xmltype=grouped
Alle afbeeldingen waarin de beschrijving begint met interieur

TABLE MAPPING ADLIB!!!



# OAI/PMH:

Via het OAI-PMH protocol is de hele collectie als XMLbestand op te vragen.
Afbeeldingen: http://cultureelerfgoed.adlibsoft.com/oaiapi/oai.ashx?verb=listRecords&Set=fotos&metadataPrefix=oai_dc

De volgende gegevens zijn volgens Dublin Core beschikbaar:
IN DEZE TABEL MAPPING OOK TOEVOEGEN
veld	beschrijving
dc:identifier	Ieder object heeft een uniek objectnummer. Daarnaast heeft ieder record een apart recordnummer. En de UUID’s
dc:title	Titel van het object. Een object kan meerdere titels hebben.
dc:creator	De vervaardiger(s) van het object. Persoonsnamen zijn als ‘achternaam, voornaam’ opgenomen.
dc:subject	Trefwoorden die de afbeelding en/of de context van het object beschrijven.
dc:description	Een  beschrijving van het object.
dc:date	De datering van het object.
dc:type	Type object. Bijv. Fotocollectie
dc:format	De gegevens mbt de afmetingen van het object
dc:language	Behalve sommige teksten zijn alle onze metadata is het Nederlands. Standaard staat hier NL.
dc:rights	http://creativecommons.org/licenses/by-sa/3.0/
dc:publisher	Rijksdienst voor het Cultureel Erfgoed
dc:production	In dit veld wordt de datum van vervaardiging en de toegepaste techniek opgenomen. Bijv. 1996-01-11
Dc:coverage	In dit veld wordt de plaats van hat afgebeeld voorwerp vastgelegd. Voorkomende waarden kunnen zijn: Land, Gemeente, Huisnummer, Monumentnaam, Monumentnummer, x-Coördinaat, y-Coördinaat, (in RDM), Plaats, Provincie, Straat, Postcode


### Licentievoorwaarden
De digitale foto’s met het maximum formaat van 800×800 pixels zijn vrij te gebruiken en zijn vrijgegeven onder de voorwaarden van de CC-BY-SA 3.0 licentie. De metadata van de afbeeldingen wordt vrijgegeven onder een CC0-licentie.

### Contactpersoon
Rijksdienst voor het Cultureel Erfgoed
Joop Vanderheiden
j.vanderheiden@cultureelerfgoed.nl
