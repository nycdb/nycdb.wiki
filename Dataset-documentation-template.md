# my_funky_dataset

The `my_funky_dataset` dataset can be added to NYCDB by running:

> nycdb --download my_funky_dataset
> nycdb --load my_funky_dataset

## Provenance

The dataset comes from the NYC open data portal's 
*[_Funky Data_](https://data.cityofnewyork.us/City-Government/Facilities-Database/ji82-xba5) dataset.
	> Contains information about _funky stuff_.

> Description of the department that publishes the data, how often it is updated, and other details of note about the dataset.

## Data dictionary

You can download the [data dictionary PDF](https://data.cityofnewyork.us/api/views/ji82-xba5/files/674586d5-c204-47d8-8963-fe207a295571?download=true&filename=Facilities%20Database%20Docs%202016_02_24.pdf). However, its terminology is a bit arcane, so here is a more human-readable explanation of some of the most important fields:

<details>
 <summary>Click to Expand the <code>hpd_complaints</code> Data Dictionary</summary>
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

We also add a few columns ourselves:

* `bbl` is the 10-digit padded [Borough Block Lot (BBL)](https://github.com/nycdb/nycdb/wiki/Glossary#borough-block-lot-bbl) number for the record.

## Tables

This dataset has the following tables:

* `my_funky_dataset` is the only table in this dataset and contains all the Funky things.

## SQL functions

This dataset also adds some SQL functions to the database, located in [`sql/my_funky_dataset/functions.sql`](https://github.com/nycdb/nycdb/blob/master/src/nycdb/sql/hpd_registrations/functions.sql):

* `get_assoc_addrs_by_bbl(addr)` takes an address and finds all associated addresses. See 

## Example queries

Following are some useful SQL queries related to the dataset.

### Obtaining all Class C Funky Things

```sql
SELECT * FROM my_funky_dataset WHERE funky_type_class = 'c';
```
