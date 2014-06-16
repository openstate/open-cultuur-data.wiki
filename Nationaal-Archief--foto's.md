# Nationaal Archief photos

The Nationaal Archief manages a photo collection of some 14 million copies. Approximately 1.1 million of these are digitized and [available online](http://www.gahetna.nl/collectie/afbeeldingen/fotocollectie/zoeken). 250 000 photo's in XML and JPEG 1280 pixels (long side), 72 DPI.

This dataset is already in the master branch and production API. For more information and the implemented Mapping: http://docs.opencultuurdata.nl/user/datasets.html


The material can be accessed via the OpenSearch API from the Nationaal Archief.

The photos that are available as open data come from three photo archives. [The photo collection First World War(http://www.gahetna.nl/collectie/afbeeldingen/fotocollectie/zoeken/q/zoekterm/public%20domain/f/Serie_Collectie/Fotocollectie%20Eerste%20Wereldoorlog), the [Photo collection Van de Poll] 
(http://www.gahetna.nl/collectie/afbeeldingen/fotocollectie/zoeken/sortering/Inhoudsdatering_asc/q/zoekterm/cc-by-sa/f/Serie_Collectie/Fotocollectie%20Van%20de%20Poll)  and the [Photo collection Anefo](http://www.gahetna.nl/collectie/afbeeldingen/fotocollectie/zoeken/q/zoekterm/cc-by-sa/f/Serie_Collectie/Fotocollectie%20Anefo)

The total of photo archives that contain open data material can be found in the following overview:

See [the overview of photos that are available under an open license or public domain dedication](https://www.gahetna.nl/sites/default/files/bijlagen/fotos_beschikbaar_onder_een_creative_commons_verklaring_of_licentie_0.pdf)(PDF, 84KB)

The scans that are available with an open data license can be requested via an URL of the Open Search API. The [description document of the API](href="http://www.gahetna.nl/beeldbank-api/opensearch/description-document) indicates which fields can be searched.

When you take the photos of Willem van de Poll (archive inventory 2.24.14.02) as an example, the URL looks like this.
http://www.gahetna.nl/beeldbank-api/opensearch/?q=2.24.14.02&amp;count=100&amp;startIndex=1

The API gives 100 records at a maximum back per &amprequest count=100 and starts with showing on page 1 &amp;startIndex=1. When there are more than 100 records (&lt;opensearch:totalResults&gt;) more records can be added until the final result is reached. In the case of photos a record is an ingredient number (bestanddeelnummer). A record can in very exceptional cases contain more scans of photos. The metadata in XML offers a detailed description of the photo itself.

But the API can also be requested on other search entries from the metadata of the image description. Photos of [Willem van de Poll (2.24.14.02) with the word bevrijding](http://www.gahetna.nl/collectie/afbeeldingen/fotocollectie/zoeken/q/zoekterm/cc-by-sa%20bevrijding/q/nummer_toegang/2.24.14.02) in the description the following information is collected:

http://www.gahetna.nl/beeldbank-api/opensearch/?q=2.24.14.02&amp;q=bevrijding&amp;count=100&amp;startIndex=1

## License
Because the material falls mostly under CC-BY-SA valt, it is necessary to attribute to the source and licensing information. The images of the Photo collection World War I belong to the Public Domain. Attribution to the source and licensing information is not necessary but will be very much appreciated. A correct source and licensing attribution contains at leas the following elements:

## Contact
More information can be found on http://www.gahetna.nl/opendata">www.gahetna.nl/opendata</a> via <a href="https://twitter.com/timmietovenaar of via info@nationaalarchief.nl