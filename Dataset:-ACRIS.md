# ACRIS

The `acris` dataset can be added to NYCDB by running:

> `nycdb --download acris`  
> `nycdb --load acris`

## Provenance

The ACRIS dataset includes many tables, and they are all published by the Department of Finance on [open data](https://data.cityofnewyork.us/browse?q=ACRIS+-+&sortBy=relevance&tags=acris+land+records). 

## Context

ACRIS, or the Automated City Register Information System, is NYC's property records database for the four boroughs of Manhattan, Queens, Bronx, and Brooklyn - **NOT Staten Island** ([they have their own database](http://hosted.uslandrecords.com/cgibin/homepage?County=8007)).

ACRIS has two types of document "classes":
**Real Property Records**:- _or documents that are associated to the property itself_. This includes Deeds and Other Conveyances, Mortgages & Instruments and Other Documents classes in ACRIS. 

**Personal Property Records**:- _or  documents that follow an individual_, though it does impact the real property. This includes UCC and Federal Liens class in ACRIS. 

## Data dictionary

You can download the [data dictionary PDF](https://data.cityofnewyork.us/api/views/ji82-xba5/files/674586d5-c204-47d8-8963-fe207a295571?download=true&filename=Facilities%20Database%20Docs%202016_02_24.pdf) for each table.

To create the table here the best way is to use Google Sheets (or similar) to fill out all the information, then export to a CSV file, and use this tool to [convert a CSV to an HTML table](https://www.convertcsv.com/csv-to-html.htm). Then you can paste that HTML code into this template replacing everything between the `<summary> ... </summary>` tags. 

<details>
 <summary>Click to Expand the <code>my_funky_dataset</code> Data Dictionary</summary>
 <table class="table table-bordered table-hover table-condensed">
 <thead><tr><th title="Field #1">column_name</th>
 <th title="Field #2">data_type</th>
 <th title="Field #3">description</th>
 </tr></thead>
 <tbody>
 <tr>
 <td>boroughid</td>
 <td>integer</td>
 <td>Borough code (1 = Manhattan, 2 = Bronx, 3 = Brooklyn, 4 = Queens, 5 = Staten Island)</td>
 </tr>
 <tr>
 <td>borough</td>
 <td>text</td>
 <td>Borough name</td>
 </tr>
 <tr>
 <td>block</td>
 <td>integer</td>
 <td>Number assigned by DoF identifying the Tax block the lot is on</td>
 </tr>
 <tr>
 <td>lot</td>
 <td>integer</td>
 <td>Unique number assigned by DoF within a Block identifying a lot</td>
 </tr>
 <tr>
 <td>bbl</td>
 <td>char(10)</td>
 <td>A combination of three numeric codes--a 1-digit borough number, a block number (up to 5 digits) and a lot number (up to 4 digits)--designated and modified by the Department of Finance (DOF). BBLs are used by various city agencies to identify real estate for taxes, zoning, construction, and other purposes.</td>
 </tr>
 </tbody></table>
</details>

## Tables

This dataset has the following tables:


* `real_property_legals` - Property Details for Real Property Related Documents Recorded in ACRIS
* `real_property_master` - Document Details for Real Property Related Documents Recorded in ACRIS
* `real_property_parties` - Party Names for Real Property Related Documents Recorded in ACRIS
* `real_property_references` - Document Cross References for Real Property Related Documents Recorded in ACRIS
* `real_property_remarks` - Document Remarks for Real Property Related Documents Recorded in ACRIS
* `personal_property_legals` - Property Details for Personal Property Related Documents Recorded in ACRIS
* `personal_property_master` - Document Details for Personal Property Related Documents Recorded in ACRIS
* `personal_property_parties` - Party Names for Personal Property Related Documents Recorded in ACRIS
* `personal_property_references` - Document Remarks for Personal Property Related Documents Recorded in ACRIS
* `personal_property_remarks` - Document Remarks for Personal Property Related Documents Recorded in ACRIS
* `acris_country_codes` - ACRIS Countries mapping for Codes in the ACRIS Real and Personal Parties Property Datasets
* `acris_document_control_codes` - ACRIS Document Type and Class Code mappings for Codes in the ACRIS Real and Personal Property Master Datasets
* `acris_property_type_codes` - ACRIS State mapping for Codes in the ACRIS Real and Personal Property Legals Datasets
* `acris_ucc_collateral_codes` - ACRIS Collateral Type mapping for Codes in the ACRIS Personal Property Master Dataset


## Example queries

Following are some useful SQL queries related to the dataset.

### Obtaining all Class C Funky Things

The `my_funky_dataset` table has information on funky type classes such as 'a', 'b', and 'c'.

```sql
SELECT * FROM my_funky_dataset WHERE funky_type_class = 'c';
```

## Known Issues and Data Pitfalls

* Missing fields
* Needs to be sanitized



ACRIS, or the Automated City Register Information System, is NYC's property records database for the four boroughs of Manhattan, Queens, Bronx, and Brooklyn - **NOT Staten Island** ([they have their own database](http://hosted.uslandrecords.com/cgibin/homepage?County=8007)).

All of the tables for ACRIS are published on [open data](https://data.cityofnewyork.us/browse?q=ACRIS+-+&sortBy=relevance&tags=acris+land+records). 

ACRIS has two types of document "classes":
**Real Property Records**:- _or documents that are associated to the property itself_. This includes Deeds and Other Conveyances, Mortgages & Instruments and Other Documents classes in ACRIS. 

**Personal Property Records**:- _or  documents that follow an individual_, though it does impact the real property. This includes UCC and Federal Liens class in ACRIS. 

## Tables
ACRIS is made up the following tables:


## Data dictionary
