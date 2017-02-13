
This is a set of notes to inform the work on proposing a set of data standards for the Scottish Cities project

### Useful Resources

* http://www.w3.org/TR/dwbp is the W3C “Candidate Recommendation” on data on the web best practices
* http://www.w3.org/TR/tabular-data-model/ W3C model for tabular data on the web
* http://www.w3.org/TR/tabular-metadata/ W3C approach to metadata for tabular data
* http://www.w3.org/TR/tabular-data-primer/ W3C approach to CSV
* http://specs.frictionlessdata.io/ OKI specs for data package and tabular data package
* http://www.w3.org/2013/share-psi EC Share-PSI project

### Notes about data standards

1. Numerical and textual data should be made available in plain text rather than binary formats
1. Encoding: use UTF-8 as this is the web standard
1. Use standard data types for locale-sensitive data such as date and currency. One appropriate approach is to use W3C XML Schema datatypes e.g. xsd:datetime, xsd:date etc.
1. Provide metadata:  see http://www.w3.org/TR/dwbp/#metadata .  Ensure that there is both descriptive metadata (to describe the what the dataset represents) and structural metadata (to describe how data is organised, what the data elements are, and what types they are)
1. Metadata should be provided in both human and machine readable forms
1. Numerical data should be published with regard to a sensible degree of precision.
1. CSV should pass the CSVLint tests [ http://csvlint.io/ ]

### Some additional aspects relating to the data delivery

* Datasets should be identified and accessible from a single, unchanging HTTP URL
* HTTP URLs should ideally not contain spaces
* HTTP URLs should not have a script or page name e.g. myscript.asp etc
* Datasets should be clearly licensed (Open Government license etc)
* Provenance metadata, including aspects of quality and usage, should be provided
* Datasets should be versioned (e.g. Memento  http://www.mementoweb.org/guide/ )
* Different data representations (e.g. csv, xml, ttl) where available should be selectable by content negotiation and perhaps by specifying extension (not related to the point above about script names)
* Sites should be CORS-enabled. http://enable-cors.org/
* Standards https://www.nationalarchives.gov.uk/information-management/re-using-public-sector-information/licensing-for-re-use/ukglf/ 


### Specific aspects for the data publishing platform/ solution

Sheffield City Council Tender - “The system MUST be able to load  data from other systems via an appropriate methods and it MUST be able to interpret the data that has been exchanged with other systems. E.g. Open API, FIWARE, Web Services, XML, SOAP”

* https://www.gov.uk/service-manual/technology/open-data.html

### Specific types of data
* Data catalogues - should be expressed in at least DCAT-AP ( https://joinup.ec.europa.eu/asset/dcat_application_profile/asset_release/dcat-ap-v11 )
* Statistical and geospatial dataset catalogues should be expressed at least in GeoDCAT/StatDCAT
* Schemas, lists etc should be described using Asset Description Metadata Standard [ADMS] (https://joinup.ec.europa.eu/asset/adms/home)
* Addresses - this is tricky because ISO7666 is not suitable for describing all types of address e.g. the third mooring on the pier.  Other options include vcard ( https://tools.ietf.org/html/rfc6350 )  and xnal ( https://www.oasis-open.org/committees/ciq/ciq.html#4)
* Calendaring data - iCalendar ( https://tools.ietf.org/html/rfc5545 )  (and hCalendar)r might be the most useful way to publish.
* Organisation Hierarchy: use the UK Gov approach ( https://data.gov.uk/dataset/organogram-cabinet-office )
* Lists (concept schemes, thesauri, etc) which have multiple labels for the same concept (e.g. City of Glasgow, Glasgow City, Glasgow, City of) - use SKOS-XL ( http://www.w3.org/TR/skos-reference/skos-xl.html ) and XKOS (http://www.ddialliance.org/Specification/RDF/XKOS )  . [recommend using VocBench for this:  http://vocbench.uniroma2.it/    https://joinup.ec.europa.eu/community/semic/news/isa%C2%B2-programme-supports-publications-office-development-vocbench-30 ]
* Geospatial data - use GML, GeoJSON and TopoJSON as well as CSV
* Geospatial data - convert UK or Irish grid to WGS-84 lat/long.  Take care with precision (see point #6 above)
* Geological data - INSPIRE standards, but think about GeoDCAT for catalogue
* Local Transparency Guide http://www.local.gov.uk/practitioners-guides-to-publishing-data (I know this is specifically England but the principle is worth noting)  


### APIs
* Perhaps use Swagger or RAML for description etc ( http://swagger.io/ and http://raml.org/ ).  Swagger has issues in that at present it cannot model querystring variables.  Not sure about RAML 1.0.
* Simple API using Bottle - https://gist.github.com/pwin/8391942
* See tools section for tools ;)

### Tools
* http://okfnlabs.org/projects/goodtables/ [perhaps?]
* http://csvlint.io/ - CSVLint
* https://restlet.com/
* http://restify.com/ 
* http://vocbench.uniroma2.it/
* http://www.exmerg.com Merge CSV ciles online






### Which Data?  

* https://www.europeandataportal.eu/en/providing-data/goldbook/collecting-data 
* PAS 183… 


