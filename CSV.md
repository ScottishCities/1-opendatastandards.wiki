CSV (Comma-Delimited Values) is a popular format for data publication, particularly tabular data.

CSV is a text file that can be interpreted as tabular data, while an Excel file (XLS or XLSX) is a binary (non-text) file. Because of this, it can both be interpreted and edited using a text editor (like Notepad), as well as through a programme for tabular data (such as MS Excel) In a text editor, values from a CSV are represented like this:


    Title1,Title2,Title3
    one,two,three
    example1,example2,example3


Commas represent a separation between cells in a row, while line breaks represent a separation between rows. The same data, through spreadsheet software like MS Excel, would be presented as such:

| Table1   | Table2   | Table3   |
|----------|----------|----------|
| one      | two      | three    |
| example1 | example2 | example3 |

Fields containing commas, line breaks, and double quotes are represented by wrapping the relevant text in double quotes, for example:

    Title1,Title2,Title3
    "one, one","two, two","three, three"
    example1,example2,example3

Should appear as:

| Table1   | Table2   | Table3   |
|----------|----------|----------|
| one, one      | two, two      | three, three    |
| example1 | example2 | example3 |

## Guidance for preparing CSVs (WIP)

* Be encoded in [Unicode](http://www.unicode.org/standard/WhatIsUnicode.html), specifically UTF-8. This ensures that characters will be displayed correctly, even if non-Latin characters are featured. The guidance below details a few measures to ensure this, while CSVLint should detect if a different character set is used.

* Ensure that the top row consists of column headers/field names.

* Externally provide descriptions for the field names. This could, for example, be in a separate CSV.


### Generating a CSV from an existing Excel file / Creating a CSV in Excel

In a similar fashion to 

#### Converting an Excel file to CSV through csvkit

The use of csvkit, a command line-based set of tools for converting and cleaning xlsx files into CSVs, allows for bulk conversions without the need to open individual files and saving them again within Excel itself.

### Generating a CSV from an MS Access Database

(To be added - Export text file > change ending to .csv, delimited (commas), change encoding to UTF-8; OR link to guidance elsewhere)

    Note: I'm not 100% sure if this fell within the remit of being a "practical guide", or if it was getting a tad too detailed at this stage. I've put both of these down as I imagine they'll be two of the most common current methods used by local authorities to access tabular data, but this could get to be incredibly long.

### More about CSVs

- Unlike an Excel file, CSVs do not support formulae and any other additional cell, row or column formatting. All that can be interpreted from such a file is plain text, separations between cells (through a comma in a text editor), or separations between rows (denoted by a line break in a text editor).
- CSV should be encoded in [unicode](http://www.unicode.org/faq/basic_q.html), specifically UTF-8. This should prevent any issues with characters not being represented properly for the end user.
- CSVs are often used for storing larger datasets due to their compact filesize. An example of this is NHS Scotland (ISD)&#39;s monthly publication of prescription data. This is an incredibly detailed dataset, consisting on hundreds of thousands of rows of data down to the level of individual GP practices and prescriptions across Scotland. Storing it as a CSV cuts down on the size of the file substantially, making moving and manipulating it more manageable.
- CSVs can be opened and manipulated as a text file as well as through software for viewing and manipulating tabular data.

## More CSV Guidance and Tools

The World Wide Web Consortium (W3C) guide for [CSV on the Web](https://www.w3.org/TR/tabular-data-primer/) is a comprehensive guide to publishing data in this format.

[CSVLint](https://csvlint.io/) – An online tool for identifying potential issues with uploaded CSVs, provided by the Open Data Institute. This will flag up both major issues and potential warnings related to formatting/syntax.

[CSVEngine](http://data.wu.ac.at/csvengine/) – A Work-in-Progress collection of tools and services for processing and enriching CSV files, created by the Vienna University of Economics and Business.

[csvkit](http://csvkit.readthedocs.io/en/latest/) - A suite of command line tools/Python module for converting files to CSV, and working with CSVs.

[Data Curator](https://theodi.org.au/services/data-curator/) - By ODI Australia, "Data Curator is a simple desktop CSV editor to help describe, validate and share usable open data". Desktop App for Windows and MacOS.

