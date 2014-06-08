# Rijksmuseum

The aim of the museum is to share the collection and bring closer to the public because the national collection of everyone. Core values ​​are: Authenticity, Quality, Personal, Innovative and Simplicity. To achieve our goal, we present our collection, we publish our works and we place our properties on our website. We would like to invite you now to help us! The Rijksmuseum presents his collection open to hackers, builders, designers and creatives.

The Rijksmuseum Open Data Set is a set of more than 111,000 objects descriptions (metadata) and digital images from the collection of the Rijksmuseum. The works of art and objects in the set date from antiquity to the late Nineteenth Century and give a good idea of ​​the richness, diversity and beauty of our Dutch heritage. Unfortunately, related to copyright restrictions, we can't make works from the Twentieth and Twenty-First Century available yet. The set includes paintings and prints (from the great masters of the Golden Age to anonymous medieval biblical paintings), ceramics, furniture, silverware and doll houses plus miniatures and so on. All objects included in this set are digitally photographed. Ofcourse the Nightwatch is available in the set! The Rijksmuseum regularly adds new data sets and objects. In order not to miss anything, it is therefore useful to update your application (periodically).

The objects can be requested via the OAI-PMH protocol <a href="http://www.rijksmuseum.nl/api" http://www.rijksmuseum.nl/api target="_blank"> </ a >. Developers can apply for an API key at the website of the Rijksmuseum. This key is used to get access to the XML file of the entire set. Once you have applied for a key, you will receive a confirmation email with a URL that gives you personal access to our collection. Information on how you can harvest via OAI-PMH can be found at: <a title="Link to www.openarchives.org" href="http://www.openarchives.org"> openarchives.org </ a>. We have a python script available on our website with which you can download our data easily. Further information can be found on our website. Our data is available in OAI Dublin Core. A specification of Dublin Core can be found at: <a title="Dublincore.org" href="http://www.dublincore.org"> www.dublincore.org </ a>.

<strong> What information can you expect in our metadata?
</ Strong> We deliver the following fields per object:
<table width="100%" border="1" cellspacing="0" cellpadding="0">
<tbody>
<tr>
<td valign="top" width="121"> Dc: identifier </ td>
<td valign="top"> Each object has an object number that we assign to an object. This property is essential to find. Objects back Example Item number: <em> SK-C-5 </ em>. Each object also has a second identifier, the name of the database that contains the metadata comes from and the record number. The combination of these two factors makes it unique and immutable identifier. Example: <em> COLLECT.5216 </ em> </ td>.
</ Tr>
<tr>
<td valign="top" width="121"> Dc: language </ td>
<td valign="top"> All our property descriptions are in Dutch. The default value for this field is "English". </ Td>
</ Tr>
<tr>
<td valign="top" width="121"> Dc: publisher </ td>
<td valign="top"> The Rijksmuseum is the publisher of this resource. The value of this field is Rijksmuseum, Amsterdam. </ Td>
</ Tr>
<tr>
<td valign="top" width="121"> Dc: Rights </ td>
<td valign="top"> The metadata is made available under CC0. The material is in the public domain. </ Td>
</ Tr>
<tr>
<td valign="top" width="121"> Dc: date </ td>
<td valign="top"> dating from the source. We date our resources with a start and end date. If both dates are equal, then it is a precise date. As in the case of the Night Watch:. 1642 - 1642 If we were able to determine the exact date set then vary the start and end date. There are also sources that could not be dated. In that case. Missing field dc: date </ td>
</ Tr>
<tr>
<td valign="top" width="121"> Dc: description </ td>
<td valign="top"> description of the object. </ td>
</ Tr>
<tr>
<td valign="top" width="121"> Dc: format </ td>
<td valign="top"> The format fields are the dimensions, materials and techniques of an object captured. In the first fields are the dimensions for the entire object or an element in complex objects (such as a closet or interior) a long list of measurement data can be delivered. Most of the paintings have only a height and breedte.Materiaal and technology are as follows: <dc:format> material: paper </ dc: format> <dc:format> material: body-color </ dc: format> <dc:format> Technique: Engraving (printing process) </ dc: format> <dc:format> Technique: etching </ dc: format> <dc:format> technique: white body </ dc: format> <dc:format> technique: brush in blue </ dc: format> </ td>
</ Tr>
<tr>
<td valign="top" width="121"> Dc: creator </ td>
<td valign="top"> This field shall specify the creators have which roles contributed to the object. The role of the manufacturer is a leader. After the double point, the name of the manufacturer follows. This can be a person but also zijn.Voorbeelden a factory:
<div> <dc:creator> printmaker: Coornhert, Dirck Volckerts </ dc: creator> </ div>
<div> <dc:creator> to design: Heemskerck, Maarten van </ dc: creator> </ div>
<div> <dc:creator> publisher: Cock, Hieronymus </ dc: creator> </ div> </ td>
</ Tr>
<tr>
<td valign="top" width="121"> dc: title </ td>
<td valign="top"> Objects can be known by different titles. With the tag dc: title, all titles offered. The first title, the current title. The other titles are former titles or series titles. The status of the title is in parentheses after the title vermeld.De current title of the Night Watch: Officers and other gunmen of district II in Amsterdam under the leadership of Captain Frans Banninck Cocq and Lieutenant Willem van Ruytenburch, known as the Night Watch. In the past, this painting was described as follows: The corporal shelf of Captain Frans Banninck Cocq and Lieutenant Willem van Ruytenburch, known as the "Night Watch" </ td>
</ Tr>
<tr>
<td valign="top" width="121"> Dc: type </ td>
<td valign="top"> object. Type This field is provided hierarchically.
<div> In the example below you have to deal with a history print ', belonging to the type of objects' print' </ div>
<div> <dc:type> print </ dc: type> </ div>
<div> <dc:type> history print </ dc: type> </ div> </ td>
</ Tr>
<tr>
<td valign="top" width="121"> Dc: subject </ td>
<td valign="top"> In this field we lay people, places and subjects adopt on the artwork are shown. At this moment we have mostly historical figures and places registered </ td>
</ Tr>
<tr>
<td valign="top" width="121"> Dc: Coverage </ td>
<td valign="top"> This field is the place of production and the period of production down. The period of production is always defined by quarter of a century: first quarter 16th century, second quarter 16th century, third quarter 16th century, fourth quarter 16th century </ td>.
</ Tr>
<tr>
<td valign="top" width="121"> Dc: contributor </ td>
<td valign="top"> In this field, we have established who (or what organization) has contributed to the acquisition of an object. This is our credit line that we thank our donors and lenders for their contribution. </ Td>
</ Tr>
</ Tbody>
</ Table>
<strong> Images </ strong>
The footage of the Rijksmuseum is available in JPEG format. The images are saved at 300 dpi. The files are (on average) 2 to 5 MB in size. The images are recorded and monitored colorfast. You can download images, but we recommend you (if possible) to create. Referring to the material on our web server There is always best and most current material available. For publications and other printed forms uses the Rijksmuseum other quality standards and file formats. If you want to use our images for such applications please contact photoservice@rijksmuseum.nl.

<strong> V </ strong> <strong> Examples for use
</ Strong> <strong> </ strong> Our Open Data set is rich in content, subject and form so there are many opportunities to develop new applications: we have objects of Novaya Zemlya, works of art from the Golden Age, hundreds of artworks Rembrandt and as many as four paintings by Vermeer! Our collections are from historical (VOC Peace of Munster, The Republic, slavery), from Geographical (Walking tours through Amsterdam and other cities, map data) or from materials (ceramics, glass, silverware) reuse. However, our objects may also be used in a completely different way. You can picture elements sampling, mixing images, analyzes and perform statistical analysis on images or descriptions. We like to be surprised by new applications of our collection. For us, a successful app like this to join our purpose and our core values.

<strong> Licence and conditions
</ Strong> The objects in the Open Data Set of the National Museum are free of copyright: they belong to the public domain. The Rijksmuseum provides images free, with a public domain - mark available for reuse. This means that the material should remain. Available for re-use by third parties in the public domain All Rijksmuseum data is made available under a Creative Commons Netherlands 0 (zero CC) license.

Anyone can download the Open data collection of the Rijksmuseum and reuse your own wishes and needs. However, the Rijksmuseum ask developers to adhere to the following agreements:
<ul>
<li> use of metadata and image as much as possible done in the spirit of the manufacturer and is in line with his / her intentions; </ li>
<li> develop any offensive or obscene messages; </ li>
<li> with our API developed applications and applications to notify us <a title="mailto:api@rijksmuseum.nl" href="mailto:api@rijksmuseum.nl"> api@rijksmuseum.nl </ a>. We will provide interesting and relevant applications mentioned on our website. </ Li>
<li> are regular updates instead of the collection of information. We therefore request to update the application. Periodically or Web application </ li>
</ Ul>
<strong> Contact us, tell us!
</ Strong> If you have any questions or comments about our dataset: please contact us. You can get all your questions related to our dataset and imagery mail to <a href="mailto:collectieinfo@rijksmuseum.nl"> api@rijksmuseum.nl </ a>.