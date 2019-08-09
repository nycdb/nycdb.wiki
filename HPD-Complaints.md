The `hpd_complaints` dataset can be downloaded and added to NYCDB by running:

```
nycdb --download hpd_complaints
nycdb --load hpd_complaints
````

## Provenance

The dataset comes from the following datasets on the NYC open data portal:

* [Housing Maintenance Code Complaints](https://data.cityofnewyork.us/Housing-Development/Housing-Maintenance-Code-Complaints/uwyv-629c) [(Data dictionary PDF download)](https://data.cityofnewyork.us/api/views/uwyv-629c/files/6d8919d1-2b80-4ec0-8640-d6c55461ce44?download=true&filename=Complaint%20Data%20Dictionary.pdf)

* [Complaint Problems](https://data.cityofnewyork.us/Housing-Development/Complaint-Problems/a2nx-4u46) [(Data dictionary PDF download)](https://data.cityofnewyork.us/api/views/a2nx-4u46/files/516fa3f1-fff3-4ef4-9ec8-74da856d9cb8?download=true&filename=HPD%20Complaint%20Open%20Data.pdf)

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
