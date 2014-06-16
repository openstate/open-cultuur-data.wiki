This dataset is already in the master branch and production API. For more information and the implemented Mapping: http://docs.opencultuurdata.nl/user/datasets.html


# Open Beelden API
<h3>Atom feeds</h3>
<p>The media items published on <em>Open Images</em> are also offered through a range of Atom feeds. These <a href="http://en.wikipedia.org/wiki/Atom_%28standard%29">Atom</a> feeds can be used to display content of <em>Open Images</em> in external applications (like <a href="http://www.getmiro.com/">Miro</a>) or websites by using a number of search criteria (recent additions to the platform, recent additions of a specific user, material related to a certain media item, material related to a certain query, etc.).</p>
<h3>OAI-PMH</h3>
<p>All <em>Open Images</em> media items and their descriptions (metadata) are also accessible via an <a href="http://www.openarchives.org/pmh/">Open Archives Initiative Protocol for Metadata Harvesting</a> (OAI-PMH) <a href="http://en.wikipedia.org/wiki/Application_programming_interface">API</a>. This allows third parties to access <em>Open Images</em> in a structured way. OAI-PMH is a powerful tool for data and metadata sharing between institutions and platforms. For example, OAI-PMH can be used to harvest all data available on the server, or to request specific records and periodic updates.<br> <br>The specification of OAI-PMH can be found <a href="http://www.openarchives.org/pmh/">here</a>. It covers all options for this type of API. <em>Open Images</em> implements this protocol with two specific metadata formats. The specific details of these format are discussed below for developers / administrators who are already familiar with this type of API. If you are not familiar with OAI-PMH we recommend you to read <a href="http://www.oaforum.org/tutorial/english/intro.htm">this</a> introduction to OAI-PMH.</p>
<h4>Available Elements</h4>
<p>The <em>Open Images</em> OAI implementation uses two different metadata formats. This includes a required minimum data set of OAI-PMH records called 'oai_dc' (OAI Dublin Core). <a href="https://secure.wikimedia.org/wikipedia/en/wiki/Dublin_core">Dublin Core</a> is a set of elements that can describe physical objects. oai_dc contains 15 elements specified by Dublin Core. The second, more comprehensive, set of metadata elements is a refinement of these core elements. 'oai_oi' (OAI Open Images) is a <em>Open Images</em> specific implementation consisting of a mixture of <a href="http://dublincore.org/documents/dcmi-terms/">DC Terms</a> and an XML interpretation of <a href="http://wiki.creativecommons.org/CC_REL">ccREL</a>.<br><br>We strongly recommend using the oai_oi metadata format when using this API, because it contains more detailed information about the files in <em>Open Images</em>. The oai_dc format is simpler and more easily interchangeable with others OAI implementations that are based on Dublin Core. <br><br>OAI-PMH is XML based. All requests to this API can be validated with corresponding XSDs. An XML Schema Document <a href="http://www.w3schools.com/schema/default.asp">XSD</a> describes what an XML file looks like, which elements are and are not allowed, what type they are and how often they occur.<br><br>These are the most important XSDs for <em>Open Images</em>:<br><br><a href="http://www.openarchives.org/OAI/2.0/OAI-PMH.xsd">http://www.openarchives.org/OAI/2.0/OAI-PMH.xsd</a><br>This XSD describes what a result of an OAI-PMH request looks like. The document allows you to check whether the request is properly answered.<br><br><a href="../feeds/oai/oai_oi.xsd">http://www.openbeelden.nl/feeds/oai/oai_oi.xsd</a><br>When you use the <em>Open Images</em> specific metadata format you can check whether each individual record is valid using this XSD.<br><br><a href="http://www.openarchives.org/OAI/2.0/oai_dc.xsd">http://www.openarchives.org/OAI/2.0/oai_dc.xsd</a><br>When you use the Dublin Core metadata minimum metadata format you can check the validity of each individual record with this XSD.<br><br>Please refer to <a href="../feeds/oai/?verb=ListMetadataFormats">http://www.openbeelden.nl/feeds/oai/?verb=ListMetadataFormats</a> for an OAI implementation of this information.<br><br>An implementation of Dublin Core elements is always an interpretation of Dublin Core’s guidelines. Below is a list of every field in both metadata formats with explanation and comments:</p>
<h5>oai_dc</h5>
|element | explanation|
| ------------- |:-------------:| 
|dc:title | Title of the item.|
|dc:creator | The creator/producer of the item.|
|dc:subject | Words that describe the item, usually from a closed vocabulary (thesaurus).|
|dc:description | A textual description of the item.|
|dc:publisher | The uploader of the item to†Open Images.|
|dc:contributor | Persons/entities that have contributed to the creation of the item.|
|dc:date | The original publication date of the item.|
|dc:type | The media type of the item.|
|dc:format | The various formats in which the item is available†OpenImages.|
|dc:identifier | The catalog number of the item (if derived from an existing collection).|
|dc:source | A reference to the original carrier/source of the items (if any).|
|dc:language | The language the items themselves (not the description).|
|dc:relation | A statement about the sources from which the item is a derivative (if any).|
|dc:coverage | The geographic location(s) of the item.|
|dc:rights | The license conditions under which the item has been made available.|

<h5>oai_oi</h5>
|elements | explanation | comments|
| ------------- |:-------------:| -----:|
|oi:title | Title of the item. | -|
|oi:alternative | Subtitle of the item (optional). | -|
|oi:creator | The creator/producer of the item. | "In the case of a person name the format ""surname, nameî is used, with optional brackets with a role included. For example: ""Doe, John (producer)"""|
|oi:subject | Words that describe the item, usually from a closed vocabulary (thesaurus). | This includes person names of people that are present in the media item. These follow the same format as above. Multiple keywords are possible.|
|oi:description | An introductory description of the item. | -|
|oi:abstract | A detailed description of the item. | -|
|oi:publisher | The uploader of the item to†Open Images. | For this field are two values are present, the user name and a URL to the profile of the user on†Open Images.|
|oi:contributor | Persons/entities that have contributed to the creation of the item. | In the case of person names, the same format as mentioned above is used. Multiple values are possible.|
|oi:date | The original publication date of the item. | By default, this is the moment of uploading toOpen Images, users can adjust this manually (if necessary).|
|oi:type | The media type of the item. | Items on†Open Images†are of the types video, audio or still image and are indicated by: http://dublincore.org/documents/dcmi-type-vocabulary/|
|oi:extent | The length of the item. | The duration is indicated by: http://en.wikipedia.org/wiki/ISO_8601#Durations|
|oi:medium | The various formats in which the item is available†OpenImages. | There are always multiple formats of an item present.|
|oi:identifier | The catalog number of the item (if derived from an existing collection). | -|
|oi:source | A reference to the original carrier/source of the items (if any). | -|
|oi:language | The language the items themselves (not the description). | This value is indicated by the ISO 639-1 standard.|
|oi:references | A statement about the sources from which the item is a derivative (if any). | -|
|oi:spatial | The geographic location(s) of the item. | Usually this is a written place name. Multiple values are possible.|
|oi:attributionName | The name of one or more makers, in the case of reuse this information needs to be mentioned for proper attribution. | In the case of person names, the same format as mentioned above is used. Multiple values are possible.|
|oi:attributionURL | The location of the original item that, in the case of reuse of the item, should be referenced. | "The value of this field is expressed in the form of a URL that refers to the item on†Open Images.For example: ""http://www.openimages.eu/media/23173"""|
|oi:license | The license conditions under which the item has been made available. | "All items on†Open Images†are available under a Creative Commons license or are in the public domain. The value of this field is expressed in the form of a URL. For example: ""http://creativecommons.org/licenses/by-sa/3.0/nl/deed.en"""|

<h4>Request Examples</h4>
<h5>Resumption Tokens</h5>
<p>OAI-PMH makes use of resumption tokens to query more than 100 records. The OAI resumption tokens can be used to query the next 100 results, which will contain a new token for the following 100 records. An example of a resumption token is given below:</p>
<p><cite>&lt;resumptionToken cursor="100" completeListSize="12000"&gt;!f!u!oai_dc!100&lt;/resumptionToken&gt;</cite><br><br>If you are, for example, interested in all media that have last been edited in 2010, you can use the following query:<br><br><a href="../feeds/oai/?verb=ListRecords&amp;metadataPrefix=oai_dc&amp;from=2010-01-01&amp;until=2010-12-31">http://www.openbeelden.nl/feeds/oai/?verb=ListRecords&amp;metadataPrefix=oai_dc&amp;from=2010-01-01&amp;until=2010-12-31</a><br><br>This will probably results in more than 100 records. By utilizing the provided resumption token, you can request several pages of 100 records each:<br> <br><a href="../feeds/oai/?verb=ListRecords&amp;resumptionToken=!f2009-01-01!u!oai_dc!100">http://www.openbeelden.nl/feeds/oai/?verb=ListRecords&amp;resumptionToken=!f2009-01-01!u!oai_dc!100</a></p>
<h5>Metadata Formats</h5>
<p>Open Images supports two metadata formats with its OAI implementation. The metadata prefix fields in any OAI-PMH request identifies in which format you want to receive your results. You have the following options:</p>
<ul>
<li>metadataPrefix=oai_dc</li>
<li>metadataPrefix=oai_oi</li>
</ul>
<h5>Identification</h5>
<p>For many automatic harvesters of an OAI implementation identification is important:<br><br><a href="../feeds/oai/?verb=Identify">http://www.openbeelden.nl/feeds/oai/?verb=Identify</a><br><br>This request identifies the OAI resource and holds other information about this implementation.</p>
<h5>Retrieve All Information</h5>
<p>With the request below you can query all records in this repository with the oai_dc metadata format. This request can be used for an initial copy of all data on <em>Open Images</em>. We do not recommend using this often: it is a heavy demand on our database:<br><br><a href="../feeds/oai/?verb=ListRecords&amp;metadataPrefix=oai_dc">http://www.openbeelden.nl/feeds/oai/?verb=ListRecords&amp;metadataPrefix=oai_dc</a></p>
<h5>Periodic Updates</h5>
<p>Using the following request you can update your copy of the data periodically. For example, you can check every day whether new or updated material is available on <em>Open Images</em>. By applying the 'from' and 'until' variable (YYYY-MM-DD) you can retrieve specific periods. If one of these variables is missing, the system will use from the first or last possible record.<br><br><a href="../feeds/oai/?verb=ListRecords&amp;metadataPrefix=oai_dc&amp;from=2010-11-01&amp;until=2010-12-01">http://www.openbeelden.nl/feeds/oai/?verb=ListRecords&amp;metadataPrefix=oai_dc&amp;from=2010-11-01&amp;until=2010-12-01</a></p>
<h5>Retrieve Specific Collections</h5>
<p>OAI-PHM has the ability to request specific sets of objects. Use the following URL for a list of the sets available:<br><br><a href="../feeds/oai/?verb=ListSets">http://www.openbeelden.nl/feeds/oai/?verb=ListSets</a><br><br>Use the information in the element ‘setspec’ to dig deeper into a specific collection. All the above examples can also be used with the 'set' variable. <br><br>For example, you can request all records in the set "beeldengeluid" edited or uploaded in November 2010 by using the following URL:&nbsp;&nbsp; <br><br><a href="../feeds/oai/?verb=ListRecords&amp;metadataPrefix=oai_dc&amp;from=2010-11-01&amp;until=2010-12-01&amp;set=beeldengeluid">http://www.openbeelden.nl/feeds/oai/?verb=ListRecords&amp;metadataPrefix=oai_dc&amp;from=2010-11-01&amp;until=2010-12-01&amp;set=beeldengeluid</a></p>
<h5>Retrieve Specific Records</h5>
<p>If you want to retrieve information from a specific record you can use the following structure:<br><br><a href="../feeds/oai/?verb=GetRecord&amp;identifier=oai:openimages.eu:47540&amp;metadataPrefix=oai_dc">http://www.openbeelden.nl/feeds/oai/?verb=GetRecord&amp;identifier=oai:openimages.eu:47540&amp;metadataPrefix=oai_dc</a><br><br>Each record has its own unique identifier on <em>Open Images</em> (the numeric value that follows after /media/ in the media item URL). You can use this identifier to retrieve and keep up to date with one record.</p>
<h5>Software</h5>
<p>There are some good tools available to make OAI-PMH API calls. For example, there is a Python implementation that works well. See:<br><br><a href="http://www.infrae.com/download/OAI/pyoai">http://www.infrae.com/download/OAI/pyoai</a><br><br>This tool is used by Wikimedia to harverst <em>Open Images</em> on a monthly basis. This allows material with the compatible license conditions to be automatically uploaded to <a href="https://secure.wikimedia.org/wikipedia/commons/wiki/Main_Page">Wikimedia Commons</a>, for reuse within <a href="http://www.wikipedia.org">Wikipedia</a> for example. See:<br> <br><a href="https://fisheye.toolserver.org/browse/multichill/bot/openbeelden/openbeelden_uploader.py?r=HEAD">https://fisheye.toolserver.org/browse/multichill/bot/openbeelden/openbeelden_uploader.py?r=HEAD</a></p><p></p></div>