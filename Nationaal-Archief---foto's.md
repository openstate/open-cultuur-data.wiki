The National Archives manages a photo collection of some 14 million copies. Approximately 1.1 million of these are digitized and [available online](http://www.gahetna.nl/collectie/afbeeldingen/fotocollectie/zoeken). For photos copyright is often a complication. However, the National Archives is copyright owner of a significant portion of these images, which makes it possible to make these available as open data.

The majority of open data images is available under CC-BY-SA license, but here and there also some older material is present which is available in the Public Domain.

The material can be accessed via the OpenSearch Api from the National Archives.

<span style="text-decoration: underline"><strong>Characteristics</strong></span>

The characteristics of this dataset are the following:
<table>
<thead>
<tr>
<th scope="col">Collection information</th>
<th scope="col">Value</th>
</tr>
</thead>
<tbody>
<tr>
<td> Collection part</td>
<td>Photos</td>
</tr>
<tr>
<td> Amount</td>
<td>Around 250.000</td>
</tr>
<tr>
<td> Percentage Open Data</td>
<td>25% (on a total of 1.1 million digitised photos)</td>
</tr>
<tr>
<td> License</td>
<td><a href="http://creativecommons.org/licenses/by-sa/3.0/deed.nl">CC-BY-SA</a> en <a href="http://creativecommons.org/publicdomain/mark/1.0/">Public Domain</a></td>
</tr>
<tr>
<td> Technique</td>
<td>Open Search Api</td>
</tr>
<tr>
<td> Format</td>
<td>XML and JPEG 1280 pixels (long side), 72 DPI</td>
</tr>
</tbody>
</table>
<span style="text-decoration: underline"><strong>Scans and API</strong></span>

The photos that are available as open data come from three photo archives. <a href="http://www.gahetna.nl/collectie/afbeeldingen/fotocollectie/zoeken/q/zoekterm/public%20domain/f/Serie_Collectie/Fotocollectie%20Eerste%20Wereldoorlog">The photo collection First World War</a>, the<a href="http://www.gahetna.nl/collectie/afbeeldingen/fotocollectie/zoeken/sortering/Inhoudsdatering_asc/q/zoekterm/cc-by-sa/f/Serie_Collectie/Fotocollectie%20Van%20de%20Poll"> Photo collection Van de Poll</a> and the <a href="http://www.gahetna.nl/collectie/afbeeldingen/fotocollectie/zoeken/q/zoekterm/cc-by-sa/f/Serie_Collectie/Fotocollectie%20Anefo">Photo collection Anefo</a>.

In een eerder stadium zijn er op Open Cultuur Data datablogs verschenen over de<a href="http://www.opencultuurdata.nl/wiki/nationaal-archief-fotopersbureau-anefo/"> Fotocollectie Anefo</a> en de <a href="http://www.opencultuurdata.nl/wiki/nationaal-archief-fotocollectie-woi/">Fotocollectie Eerste Wereldoorlog</a>  bij de toenmalige vrijgave onder CC-BY-SA en Public Domain van deze datasets.  Ook is er een datablog over het thematisch gebruik van foto's over <a href="http://www.opencultuurdata.nl/2012/10/datablog-rotterdamse-beelden-en-geluiden-2/">Rotterdam uit de Fotocollectie Anefo</a>. In de drie datablogs wordt wat dieper ingegaan op de achtergrond en ontstaansgechiedenis van de foto's. Een uitgebreide achtergrond over de Fotocollectie Van de Poll kan worden gevonden in de <em><strong>Beschrijving van het Archief</strong></em> en de <em><strong>Archiefvorming</strong></em> in de <a href="http://gahetna.nl/collectie/archief/ead/index/eadid/2.24.14.02">archiefinventaris van dit archief</a>.

Het totaal van fotoarchieven wat open data materiaal bevat kan worden bekeken in het volgende overzicht:
<ul>
	<li>Bekijk <a href="https://www.gahetna.nl/sites/default/files/bijlagen/fotos_beschikbaar_onder_een_creative_commons_verklaring_of_licentie_0.pdf">het overzicht van foto's die beschikbaar zijn onder een open licentie of verklaring</a> (PDF, 84KB)</li>
</ul>
De scans die met een open data licentie beschikbaar zijn kunnen worden opgeroepen via de URL van de Open Search Api. Het <a href="http://www.gahetna.nl/beeldbank-api/opensearch/description-document">description document van de API</a> geeft aan welke velden doorzocht kunnen worden.

Wanneer de foto’s van Willem van de Poll (archiefinventaris 2.24.14.02) als voorbeeld worden genomen ziet de URL er als volgt uit.
<ul>
	<li><a href="http://www.gahetna.nl/beeldbank-api/opensearch/?q=2.24.14.02&amp;count=100&amp;startIndex=1">http://www.gahetna.nl/beeldbank-api/opensearch/?q=2.24.14.02&amp;count=100&amp;startIndex=1</a></li>
</ul>
De API geeft per keer maximaal 100 records terug (<em><strong>&amp;count=100</strong></em>) en start met het tonen ervan op pagina 1 (<em><strong>&amp;startIndex=1</strong></em>). Wanneer er meer records dan 100 zijn (<em><strong>&lt;opensearch:totalResults&gt;</strong></em>) kan de pagina worden opgeplust tot het laatste resultaat is bereikt. Een record is in het geval van foto’s een bestanddeelnummer. Een record in zeer uitzonderlijke gevallen kan meerdere scans van foto's in zich herbergen. De metadata in XML biedt een uitgebreide beschrijving van de foto zelf.

Maar de API kan ook bevraagd worden op andere zoektermen uit de beschrijvende metadata van de fotobeschrijving. Foto's van <a href="http://www.gahetna.nl/collectie/afbeeldingen/fotocollectie/zoeken/q/zoekterm/cc-by-sa%20bevrijding/q/nummer_toegang/2.24.14.02">Willem van de Poll (2.24.14.02) met het woord bevrijding</a> in de beschrijving worden dan als volgt opgehaald:
<ul>
	<li><a href="http://www.gahetna.nl/beeldbank-api/opensearch/?q=2.24.14.02&amp;q=bevrijding&amp;count=100&amp;startIndex=1">http://www.gahetna.nl/beeldbank-api/opensearch/?q=2.24.14.02&amp;q=bevrijding&amp;count=100&amp;startIndex=1</a></li>
</ul>
<span style="text-decoration: underline"><strong>Bron- en licentievermelding</strong></span>

Omdat het materiaal grotendeels onder CC-BY-SA valt  is een bron- en  licentievermelding noodzakelijk. De afbeeldingen van de Fotocollectie Eerste Wereldoorlog valt onder Public Domain een bron- en licentievermelding is dan niet verplicht maar wordt altijd wel op prijs gesteld. Een correcte bron- en licentievermelding bij de fotocollectie bevat dan ook minimaal de volgende elementen:
<table>
<tbody>
<tr>
<td><em>Nationaal Archief, Den Haag, [archiefnaam], [periode], nummer toegang [xx.xx.xx], bestanddeelnummer [xxx], licentie CC-BY-SA </em></td>
</tr>
</tbody>
</table>
<span style="text-decoration: underline"><strong>Informatie</strong></span>

Meer informatie op <a href="http://www.gahetna.nl/opendata">www.gahetna.nl/opendata</a> via <a href="https://twitter.com/timmietovenaar">@timmietovenaar </a>of via <a href="mailto:info@nationaalarchief.nl">info@nationaalarchief.nl</a>