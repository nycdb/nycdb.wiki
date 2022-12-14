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

Each Real Property Record or Personal Property Record contains:
* A master record 
* Zero or more lot(property) records 
* Zero or more party records 
* Zero or more cross-reference records 
* Zero or more remarks records 

The “Document ID” in the master record is used to link all other record types to a master record.  To find all of the lot (property) records associated with a master record, simply retrieve all records in the property dataset with the same “Document ID” as the selected master record.  The same process should be repeated for Party, Cross Reference and Remark records.

<img width="600" alt="acris-schema" src="https://user-images.githubusercontent.com/16906516/207470471-bffc2a5e-d001-4973-b057-043ff0f32661.png">

<br/>  

This dataset has the following tables:

`real_property_master` - Document Details for Real Property Related Documents Recorded in ACRIS

For each document there is one and only one master record. As such the master record contains attributes for a document that can appear only once for a document like the document type, date and recorded date and time. The first field of the master record is the 16 character ACRIS document id which uniquely identifies a document in ACRIS. This document id is included in each subsequent record type and can be used to link these records back to the master record. This document id can also be used to look up the document in ACRIS Document Search.

`real_property_legals` - Property Details for Real Property Related Documents Recorded in ACRIS

Each document may have zero or more associated properties. If a document has associated properties, there will be one legals record for each property. Legals records can be linked back to the original document by the first 16 character field of the record which is the document id.

`real_property_parties` - Party Names for Real Property Related Documents Recorded in ACRIS

Each document may have zero or more associated parties. If a document has associated properties, there will be one parties record for each party. Parties records can be linked back to the original document by the first 16 character field of the record which is the document id. 

`real_property_references` - Document Cross References for Real Property Related Documents Recorded in ACRIS

Each document may have zero or more associated references to other documents. If a document has associated references, there will be one reference record for each reference.  Reference records can be linked back to the original document by the first 16 character field of the record which is the document id.

`real_property_remarks` - Document Remarks for Real Property Related Documents Recorded in ACRIS

Each document may have zero or more associated text remarks. If a document has associated remarks, the remark may potentially be split into a number of remarks records dependent on the length of the remark. Following the layout below each remarks record will include up to 232 characters of the remark; remarks longer than 232 characters will be split into separate sequentially identified records each containing 232 characters of the remark. The original remark as displayed in ACRIS Document Search can be composed by concatenating in Sequence order all remarks with the same Document ID. This Document ID can then be used to link back to the original document by the first 16 character document id field.

`personal_property_master` - Document Details for Personal Property Related Documents Recorded in ACRIS

For each document there is one and only one master record. As such the master record contains attributes for a document that can appear only once for a document like the document type, date and recorded date. The first 16 character field of the master record is the ACRIS document id which uniquely identifies a document in ACRIS. This document id is included in each subsequent record type and can be used to link these records back to the master record. This document id can also be used to look up the document in ACRIS Document Search.

`personal_property_legals` - Property Details for Personal Property Related Documents Recorded in ACRIS

Each document may have zero or more associated properties. If a document has associated properties, there will be one legals record for each property.  Legals records can be linked back to the original document by the first 16 character field of the record which is the document id. 

`personal_property_parties` - Party Names for Personal Property Related Documents Recorded in ACRIS

Each document may have zero or more associated parties. If a document has associated properties, there will be one parties record for each party.  Parties records can be linked back to the original document by the first 16 characters of the record which is the document id. 

`personal_property_references` - Document Remarks for Personal Property Related Documents Recorded in ACRIS

Each document may have zero or more associated references to other documents. If a document has associated references, there will be one reference record for each reference.  Reference records can be linked back to the original document by the first 16 character field of the record which is the document id.

`personal_property_remarks` - Document Remarks for Personal Property Related Documents Recorded in ACRIS

Each document may have zero or more associated text remarks. If a document has associated remarks, the remark may potentially be split into a number of remarks records dependent on the length of the remark. Following the layout below each remarks record will include up to 232 characters of the remark; remarks longer than 232 characters will be split into separate sequentially identified records each containing 232 characters of the remark. The original remark as displayed in ACRIS Document Search can be composed by concatenating in Sequence order all remarks with the same Document ID. This Document ID can then be used to link back to the original document using the first 16 character document id field. 

`acris_document_control_codes` - ACRIS Document Type and Class Code mappings for Codes in the ACRIS Real and Personal Property Master Datasets

The Document Control Codes record maps the short codes stored in ACRIS to descriptive names as displayed in ACRIS Document Search.

`acris_ucc_collateral_codes` - ACRIS Collateral Type mapping for Codes in the ACRIS Personal Property Master Dataset

The UCC Collateral Codes record maps the short codes stored in ACRIS to descriptive collateral types as displayed in ACRIS Document Search. 

`acris_country_codes` - ACRIS Countries mapping for Codes in the ACRIS Real and Personal Parties Property Datasets

The Country Codes record maps the short codes stored in ACRIS to descriptive country names as displayed in ACRIS Document Search. 

`acris_property_type_codes` - ACRIS State mapping for Codes in the ACRIS Real and Personal Property Legals Datasets

The Property Type Codes record maps the short codes stored in ACRIS to descriptive property types as displayed in ACRIS Document Search. 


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

