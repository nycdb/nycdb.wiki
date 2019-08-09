The `hpd_complaints` dataset can be downloaded and added to NYCDB by running:

```
nycdb --download hpd_complaints
nycdb --load hpd_complaints
````

## Provenance

The dataset comes from the following datasets on the NYC open data portal:

* [Housing Maintenance Code Complaints](https://data.cityofnewyork.us/Housing-Development/Housing-Maintenance-Code-Complaints/uwyv-629c) [(Data dictionary PDF download)](https://data.cityofnewyork.us/api/views/uwyv-629c/files/6d8919d1-2b80-4ec0-8640-d6c55461ce44?download=true&filename=Complaint%20Data%20Dictionary.pdf)

* [Complaint Problems](https://data.cityofnewyork.us/Housing-Development/Complaint-Problems/a2nx-4u46) [(Data dictionary PDF download)](https://data.cityofnewyork.us/api/views/a2nx-4u46/files/516fa3f1-fff3-4ef4-9ec8-74da856d9cb8?download=true&filename=HPD%20Complaint%20Open%20Data.pdf)

## Tables

This dataset has the following tables:

* `hpd_complaints` has the data from the Housing Maintenance Code Complaints dataset mentioned above.

* `hpd_complaint_problems` has the data from the Complaint Problems dataset mentioned above.

Columns and their data types are described in [`src/nycdb/datasets/hpd_complaints.yml`](https://github.com/nycdb/nycdb/blob/master/src/nycdb/datasets/hpd_complaints.yml).

## Indexes

This dataset defines a few indexes on common columns, which are specified in [`src/nycdb/sql/hpd_complaints.sql`](https://github.com/nycdb/nycdb/blob/master/src/nycdb/sql/hpd_complaints.sql).

## Example queries

Following are some useful SQL queries related to the dataset.

### Obtaining all Class C Funky Things

```sql
SELECT * FROM my_funky_dataset WHERE funky_type_class = 'c';
```
