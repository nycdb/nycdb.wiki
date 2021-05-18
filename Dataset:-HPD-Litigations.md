# hpd_litigations

The `hpd_litigations` dataset can be added to NYCDB by running:

```
nycdb --download hpd_litigations
nycdb --load hpd_litigations
```
## Provenance

The dataset comes from the NYC open data portal's [Housing Litigations](https://data.cityofnewyork.us/Housing-Development/Housing-Litigations/59kj-x8nc) dataset. According to the data dictionary:

> This file contains:
> 1. All cases commenced by HPD or by tenants (naming HPD as a party) in the Housing Part of New
> York City Civil Court since August 2006 seeking orders directing landlords of residential property to
> correct violations or to comply with the requirements of the Housing Maintenance Code and/or
> awarding HPD civil penalties.
> 2. All cases commenced by HPD in the Housing Part of New York City Civil Court since August
> 2006 seeking the appointment of an administrator pursuant to Article 7A of the Real Property
> Actions and Proceedings Law.
> 3. All applications filed with HPD since August 2006 seeking a certification of no harassment.
> Some cases and applications filed before August 2006 are also noted. The decision date reflects
> the date of the last decision made in the matter. There may be other earlier relevant decisions.
> The information contained in the file will be updated on a monthly basis with a replacement of the
> dataset.

## Data dictionary

You can download the [data dictionary PDF](https://data.cityofnewyork.us/api/views/59kj-x8nc/files/f1fa59a6-f45d-4109-bbf0-811aacc3fa1a?download=true&filename=Housing_Litigations_Data_Dictionary.pdf).

## Tables

This dataset has the following tables:

* `hpd_litigations` is the only table in this dataset.

## Example queries

Following are some useful SQL queries related to the dataset.

### Find cases associated with a specific HPD BuildingId

The `buildingid` field is shared among the `hpd_complaints`, `hpd_violations`, `hpd_vacateorders`, and `hpd_registrations` datasets, so you can join these datasets together using this common id. You can also join using `bbl` if you prefer—however, keep in mind that there can be multiple `buildingid`'s that are part of the same bbl. 

```sql
SELECT *
FROM hpd_litigations
LEFT JOIN hpd_registrations USING(buildingid)
WHERE buildingid = '316541'
```

