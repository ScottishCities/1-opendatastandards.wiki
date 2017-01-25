CSV (Comma-Delimited Values) is a popular format for data publication, particularly tabular data.

CSV is a text file that can be interpreted as tabular data, while an Excel file (XLS or XLSX) is a binary (non-text) file. Because of this, it can both be interpreted and edited using a text editor (like Notepad), as well as through a programme for tabular data (such as MS Excel) In a text editor, values from a CSV are represented like this:


    Title1,Title2,Title3
    one,two,three
    example1,example2,example3


Commas represent a separation between cells in a row, while line breaks represent a separation between rows. The same data, through spreadsheet software like MS Excel, would be presented as such:

![Image of a table](https://github.com/ScottishCities/1-opendatastandards/blob/master/media/Table%20Capture.PNG?raw=true)

## Guidance for preparing CSVs (WIP)

### Generating a CSV from an existing Excel file / Creating a CSV in Excel

(To be added)

### Generating a CSV from an MS Access Database

(To be added - Export text file > change ending to .csv, delimited (commas), change encoding to UTF-8; OR link to guidance elsewhere)

    Note: I'm not 100% sure if this fell within the remit of being a "practical guide", or if it was getting a tad too detailed at this stage. I've put both of these down as I imagine they'll be two of the most common current methods used by local authorities to access tabular data, but this could get to be incredibly long.

### Keep in Mind

- Unlike an Excel file, CSVs do not support formulae and any other additional cell, row or column formatting. All that can be interpreted from such a file is plain text, separations between cells (through a comma in a text editor), or separations between rows (denoted by a line break in a text editor).
- CSV should be encoded in [unicode](http://www.unicode.org/faq/basic_q.html), specifically UTF-8. This should prevent any issues with characters not being represented properly for the end user.
- Another similar format that is used is TSV (Tab-separated values), which is similar to CSV, except that tab spaces are used to denote separate cells, rather than commas.
- CSVs are ideal for storing larger datasets due to their compact filesize. An example of this is NHS Scotland (ISD)&#39;s monthly publication of prescription data. This is an incredibly detailed dataset, consisting on hundreds of thousands of rows of data down to the level of individual GP practices and prescriptions across Scotland. Storing it as a CSV cuts down on the size of the file substantially, making moving and manipulating it more manageable.
- Can be opened and manipulated as a text file as well as through software for viewing and manipulating tabular data.
- CSV can be used for spatial data.

## More CSV Guidance and Tools

The World Wide Web Consortium (W3C) guide for [CSV on the Web](https://www.w3.org/TR/tabular-data-primer/) is a comprehensive guide to publishing data in this format, including matters of metadata.

[CSVLint](https://csvlint.io/) – An online tool for identifying potential issues with uploaded CSVs, provided by the Open Data Institute. This will flag up both major issues and potential warnings related to formatting/syntax.

[CSVEngine](http://data.wu.ac.at/csvengine/) – A Work-in-Progress collection of tools and services for processing and enriching CSV files.

