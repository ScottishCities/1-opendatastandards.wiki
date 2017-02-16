## Current Case

* Tends to be released as a static document by local authorities. For example, in Perth and Kinross Council, the budget is currently largely published through a annually released 60-70 page PDF, consisting of explanations of the different areas of the budget, along with tables and embedded images of pie charts to visualise the information.

* In addition, accounting data which the Scottish Government uses from Local Authorities is currently collected in an inefficient, time-consuming manner, and sometimes isn’t made publicly available by local authorities


## Issues with current arrangement

* Data is difficult to pull from a PDF, which makes it unsuitable as open data in its current form. Even before considering programmatic access or reuse in apps, it makes copying the data difficult as it is not in a clear, tabular format.

* This current form of publication of budgetary data means that it is largely inaccessible to much of the population, hampering efforts to make local authority finance accessible to all.

## Why?

* Local Authority budgets are of perpetual interest to public – taking an open approach to the publication of this data would further the transparency credentials of the organisation, while also allowing for easier understanding of how the budget was broken down.

* Current format does not allow for easy access and exploration by public – acts as a barrier to accessing and understanding Council spending, unless he individual is willing to spend considerable time.

* This would present the possibility of reuse of the data in visualisations and analysis. In Perth and Kinross Council, a visualisation created using the D3.js library has been used to coincide with annual budget consultation as a visual aid. Publishing budgetary data across Scotland could allow for the creation of such visualisations to be repeated across Scotland, by both internal and external data users.


## How?

* Use CSV, JSON, or another machine-readable format, with clear metadata explaining each field. Metadata should follow a clear standard.

* Run CSVs through CSVLint for validation, this will check for common issues in CSV formatting. https://csvlint.io/

* Release alongside descriptive metadata which provides context for the fields and budgetary arrangements listed.

* Consider creating a visualisation using the budget data, both as an example of using the data in applications, and as a way of making the data more accessible: https://github.com/okfn/bubbletree


## Potential Issues

* Future linkage of budgetary data could potentially be hampered by differing breakdowns of budget, Local Authority organisation etc.

## Example

* A number of global cities have created visualisations and analysis backed by open data. An example of this is [Boston](http://budget.data.cityofboston.gov/#/), which used Socrata’s proprietary Open Budget application to visualise both the city’s capital and operating budget, including a map of capital projects throughout the city – open data also published. Along similar lines, London has released an infrastructure map breaking down spending across the city by type.