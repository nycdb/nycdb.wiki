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

Each dataset has a data dictionary published on its Open Data page. They have all been compiled into this single spreadsheet for easier navigation, along with possible values for some important columns.

[ACRIS Data Dictionary](https://docs.google.com/spreadsheets/d/10cMRKvH7xD__V0wNM9aDa9lguwCB8XlcTHS9bj9uyCU/view)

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
