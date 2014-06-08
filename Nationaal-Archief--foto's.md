# Nationaal Archief photos

The Nationaal Archief manages a photo collection of some 14 million copies. Approximately 1.1 million of these are digitized and [available online](http://www.gahetna.nl/collectie/afbeeldingen/fotocollectie/zoeken). For photos copyright is often a complication. However, the National Archives is copyright owner of a significant portion of these images, which makes it possible to make these available as open data.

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

The total of photo archives that contain open data material can be found in the following overview:
<ul>
	<li>See <a href="https://www.gahetna.nl/sites/default/files/bijlagen/fotos_beschikbaar_onder_een_creative_commons_verklaring_of_licentie_0.pdf">the overview of photos that are available under an open license or public domain dedication</a> (PDF, 84KB)</li>
</ul>
The scans that are available with an open data license can be requested via an URL of the Open Search API. The <a href="http://www.gahetna.nl/beeldbank-api/opensearch/description-document">description document of the API</a> indicates which fields can be searched.

When you take the photos of Willem van de Poll (archive inventory 2.24.14.02) as an example, the URL looks like this.
<ul>
	<li><a href="http://www.gahetna.nl/beeldbank-api/opensearch/?q=2.24.14.02&amp;count=100&amp;startIndex=1">http://www.gahetna.nl/beeldbank-api/opensearch/?q=2.24.14.02&amp;count=100&amp;startIndex=1</a></li>
</ul>
The API gives 100 records at a maximum back per request (<em><strong>&amp;count=100</strong></em>) and starts with showing on page 1 (<em><strong>&amp;startIndex=1</strong></em>). When there are more than 100 records (<em><strong>&lt;opensearch:totalResults&gt;</strong></em>) more records can be added until the final result is reached. In the case of photos a record is an ingredient number (bestanddeelnummer). A record can in very exceptional cases contain more scans of photos. The metadata in XML offers a detailed description of the photo itself.

But the API can also be requested on other search entries from the metadata of the image description. Photos of <a href="http://www.gahetna.nl/collectie/afbeeldingen/fotocollectie/zoeken/q/zoekterm/cc-by-sa%20bevrijding/q/nummer_toegang/2.24.14.02">Willem van de Poll (2.24.14.02) with the word bevrijding</a> in the description the following information is collected:
<ul>
	<li><a href="http://www.gahetna.nl/beeldbank-api/opensearch/?q=2.24.14.02&amp;q=bevrijding&amp;count=100&amp;startIndex=1">http://www.gahetna.nl/beeldbank-api/opensearch/?q=2.24.14.02&amp;q=bevrijding&amp;count=100&amp;startIndex=1</a></li>
</ul>
<span style="text-decoration: underline"><strong>Source and licensing information</strong></span>

Because the material falls mostly under CC-BY-SA valt, it is necessary to attribute to the source and licensing information. The images of the Photo collection World War I belong to the Public Domain. Attribution to the source and licensing information is not necessary but will be very much appreciated. A correct source and licensing attribution contains at leas the following elements:
<table>
<tbody>
<tr>
<td><em>Nationaal Archief, Den Haag, [archive name], [period], access number [xx.xx.xx], ingredient number [xxx], license CC-BY-SA </em></td>
</tr>
</tbody>
</table>
<span style="text-decoration: underline"><strong>Information</strong></span>

More information can be found on <a href="http://www.gahetna.nl/opendata">www.gahetna.nl/opendata</a> via <a href="https://twitter.com/timmietovenaar">@timmietovenaar </a>of via <a href="mailto:info@nationaalarchief.nl">info@nationaalarchief.nl</a>