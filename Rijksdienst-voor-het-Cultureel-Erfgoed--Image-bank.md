550.000 afbeeldingen. De afbeeldingen zijn afbeeldingen van erfgoed die de afgelopen 150 jaar zijn gemaakt. 

# De Adlib API:
Het adres: http://cultureelerfgoed.adlibsoft.com/harvest/wwwopac.ashx

De database wordt met behulp van de API doorzocht en geeft XML data retour.

Afbeeldingen: De RCE heeft een “filter” (pointer 1009) ingesteld voor wat betreft de metadata en uit welke dataset (images) gegevens getoond worden.
De url is: http://cultureelerfgoed.adlibsoft.com/harvest/wwwopac.ashx?database=images&search=pointer%201009%20

De belangrijkste velden die doorzoekbaar zijn:
BE = description = Beschrijving
ip = content.subject = trefwoord

Zoekvoorbeelden:
http://cultureelerfgoed.adlibsoft.com/harvest/wwwopac.ashx?database=images&search=pointer%201009%20and%20BE=”interieur”&limit=10&xmltype=grouped

http://cultureelerfgoed.adlibsoft.com/harvest/wwwopac.ashx?database=images&search=pointer%201009%20and%20ip=%22preekstoel%22&limit=10&xmltype=grouped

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

http://cultureelerfgoed.adlibsoft.com/harvest/wwwopac.ashx?database=images&search=pointer%201009%20and%20ip=%22preekstoel%22&limit=10&xmltype=grouped
Alle afbeeldingen waarin het trefwoord preekstoel is

http://cultureelerfgoed.adlibsoft.com/harvest/wwwopac.ashx?database=images&search=pointer%201009%20and%20monument.record_number-%3EmD=%22517652%22&limit=10&xmltype=grouped
Alle afbeeldingen van monument: 517652

http://cultureelerfgoed.adlibsoft.com/harvest/wwwopac.ashx?database=images&search=pointer%201009%20and%20monument.record_number-%3EmB=%22Rotterdam%22&limit=10&xmltype=grouped
Alle afbeeldingen van de plaats Rotterdam”

http://cultureelerfgoed.adlibsoft.com/harvest/wwwopac.ashx?database=images&search=pointer%201009%20and%20TK%20=%20%22kleur*%22%20and%20monument.record_number-%3EmB=%22Rotterdam%22&limit=10&xmltype=grouped
Alle kleuren fotos (TK=Kleur*) van de rotterdam

http://cultureelerfgoed.adlibsoft.com/harvest/wwwopac.ashx?database=images&search=pointer%201009%20and%20YE-%3E%20YN=%22Beurtvaarder%22&limit=10&xmltype=grouped
Alle vondstenfotos (archeologische) van het schip de Beurtvaarder