# my_funky_dataset

The `my_funky_dataset` dataset can be added to NYCDB by running:

> nycdb --load my_funky_dataset

## Provenance

The dataset comes from the NYC open data portal's [Funky Data](https://data.cityofnewyork.us/City-Government/Facilities-Database/ji82-xba5) dataset.

## Data dictionary

You can download the [data dictionary PDF](https://data.cityofnewyork.us/api/views/ji82-xba5/files/674586d5-c204-47d8-8963-fe207a295571?download=true&filename=Facilities%20Database%20Docs%202016_02_24.pdf). However, its terminology is a bit arcane, so here is a more human-readable explanation of some of the most important fields:

* `funky_id` is the Funky ID of the record, and is recorded by the city.
* etc...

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
