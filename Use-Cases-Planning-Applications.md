## Current case

* Uses proprietary system (PKC: Idox Public Access to view planning applications) This allows for data to be searched for based on a number of criteria, as well views such as last week/month’s applications and decisions to be viewed – mapped via corporate GIS.

* Documentation linked to planning makes up much of the files scraped from the website – PDFs of scanned planning documents.

* PKC spatial data specifically related to Wind Turbine applications is currently present on proof-of-concept spatial data portal.


## Issues:

* Use of non-machine readable, proprietary system: makes reuse, or custom views of dataset difficult.

* Cannot export large quantities of planning data.

* Licencing issues – planning information is technically all available to the public, but is it licenced as such? Could a member of the public take planning data and create their own analysis, and publish (with attribution), without worry of legal consequences?


## Why?

* There is considerable public interest in planning applications, making it a potential priority for publication as open data.

* Would allow for reuse by public in custom views in a way that is currently difficult and would require considerable manual data entry. For example, analysis of planning permissions in one geography over a period of time is currently difficult from a data extraction viewpoint, but would be relatively easy if it existed as up-to-date CSV with clear metadata.

* Current method of viewing planning applications accomplishes it's main goal, but limits reuse. There is the potential for “apps and maps” to be powered by planning data from here and elsewhere, among them 


## How?

* Databases behind PKC systems apparently easy to pull results in spreadsheet form – potential difficulties with taking this data and creating useful format.

* Potential for programmatic access via APIS? In future solution could be rolled out across local authorities, allowing for entirety of country’s planning applications to be searched for.


## Example

* [Surrey Planning Hub](http://digitalservices.surreyi.gov.uk/) integrates API into their local authorities planning systems, allowing for data from them to harvested, output in the GeoJSON format, so it exists as open spatial data. Also includes guidance for embedding a map displaying this data on any page. Note: Not under open licence, but under Public Sector Mapping Agreeement (Eng+Wales version of OSMA?) Source code on [GitHub](https://github.com/AstunTechnology/planning-hub).

* OpenAustralia’s [Planning Alerts](https://www.planningalerts.org.au/), based on a now defunct UK site, effectively scrapes public sector planning portals to alert individuals to planning applications happening in their area. Source code available on [GitHub](https://github.com/openaustralia/planningalerts).
