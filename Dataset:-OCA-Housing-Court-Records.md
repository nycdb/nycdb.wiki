# oca

The `oca` dataset can be added to NYCDB by running:

```
nycdb --download oca
nycdb --load oca
```

## Provenance

The dataset comes from the _Customized Statewide Landlord and Tenant Data Extract (without personally identifying information)_ compiled from information collected in the New York State Office of Court Administration’s (OCA) Universal Case Management System for Local Civil Courts (UCMS-LC).

The original raw data is provided as XML documents and used a nested structure. To make the data more suitable for analysis and allow it to be incorporated into NYCDB it needs to be parsed into a collection of tables. This parsing is done in a [separate project](https://github.com/housing-data-coalition/oca), where you can learn more that process and access [CSV files](https://github.com/housing-data-coalition/oca#csv-files) and the various [documentation files](https://github.com/housing-data-coalition/oca/tree/master/docs). Not all municipalities use the Universal Case Management System, and the lists cities that are included and the towns/villages that are not included are detailed the documentation files linked above. 

This dataset is updated on a weekly basis (every Tuesday) with new cases added, more information added to existing cases, and occasionally cases removed when records are sealed.

>NOTE: Unlike the other datasets in **nycdb**, these housing court records cannot be linking to buildings/properties, and instead we only have the zipcode of the property.


## Tables

![database-diagram](https://raw.githubusercontent.com/housing-data-coalition/oca/master/docs/oca-db-diagram.png)

#### `oca_index`
>Basic information about each case. (One row for each case)

#### `oca_causes`
>The reasons why this index is before the court. (Can be zero, one, or more entries for each case)

#### `oca_addresses`
>The address of the properties that the case concerns. (Can be one or more entries for each case)

#### `oca_parties`
>The parties involved in the case, including petitioner(s), respondent(s), and their lawyers. (Can be one or more entries for each case)

#### `oca_events`
>All the events for each case. (Can be zero, one, or more entries for each case)

#### `oca_appearances`
>All the appearances for each case. (Can be zero, one, or more entries for each case)

#### `oca_appearance_outcomes`
>All the Motion or Non-Motion outcomes associated with the appearances for each case. (Can be zero, one, or more entries for each case)

#### `oca_motions`
>All the motions for each case. (Can be zero, one, or more entries for each case)

#### `oca_decisions`
>All the decisions for each case. (Can be zero, one, or more entries for each case)

#### `oca_judgments`
>All the judgments for each case. (Can be zero, one, or more entries for each case)

#### `oca_warrants`
>All the warrants associated with the judgments for each case. (Can be zero, one, or more entries for each case)

#### `oca_metadata`
>Metadata about the cases and when they first appear, get updated, or are deleted from the raw OCA extract. This table is added as part of the data process we do, and is not directly included in the raw files. (One entry for each case, may include records for cases deleted from all other tables)


## Data dictionary

This [Google Sheet data dictionary](https://docs.google.com/spreadsheets/d/1GMDomQr8gEave6uLpLby9gQU0oMoGRL39kQdNbBJEqE) provides details on all the tables and columns, and a catalog of possible values for some important columns. In addition to the column name and data type, there is a description field that provides any official documentation that is available, and a notes field where we will be crowd-sourcing any helpful insights whether from experience working with the data or knowledge of the court system and practices. Please leave any suggestions for edits as comments on the cell and we will integrate these into the document.


## Example queries

### How many evictions were filed in each month since 2019

```sql
SELECT 
    EXTRACT(YEAR FROM fileddate) AS filed_year,
    EXTRACT(MONTH FROM fileddate) AS filed_month,  
    COUNT(DISTINCT indexnumberid)
FROM oca_index
WHERE fileddate >= MAKE_DATE(2019,1,1)
GROUP BY
    filed_year, filed_month
```
### When eviction-oriented cases (holdover and nonpayment cases) come up in NYC courts, what courts and case types involve the largest amounts due, and in what percentage of cases are back rent and other penalties sought?
```sql

WITH nyc_cases AS
    (SELECT  oi.court, oc.causeofactiontype, oc.amount
         FROM 
		public.oca_index oi,
		public.oca_causes oc

	 WHERE
		oi.indexnumberid = oc.indexnumberid 
		AND oc.causeofactiontype in ('Holdover','Non-Payment')
		AND oi.court in ('Bronx County Civil Court', 'Harlem Community Justice Center', 'Kings County Civil Court', 'New York County Civil Court', 'Queens County Civil Court', 'Redhook Community Justice Center', 'Richmond County Civil Court')
    )
	
SELECT penalties_due.court, 
       penalties_due.causeofactiontype, 
       penalties_due.avg_amt_due, 
       TO_CHAR((CAST(num_penalties AS FLOAT)/case_counts.case_count)*100, '99.9%') AS pct_penalties_due

FROM
    (SELECT court, 
            causeofactiontype, 
            TRUNC(avg(amount), 0) AS avg_amt_due,
            COUNT(*) AS num_penalties 
     FROM 
            nyc_cases
	    WHERE amount IS NOT NULL
	    GROUP BY court, causeofactiontype) penalties_due,

    (SELECT court, 
            causeofactiontype, 
            COUNT(*) as case_count
	  	from nyc_cases
	  	group by court, causeofactiontype) case_counts

WHERE 
      penalties_due.court = case_counts.court
      AND penalties_due.causeofactiontype = case_counts.causeofactiontype
```
