# dof_exemptions

The `dof_exemptions` dataset can be added to NYCDB by running:

```
nycdb --download dof_exemptions
nycdb --load dof_exemptions
```
## Provenance

The dataset comes from the NYC open data portal's [Property Exemption Detail](https://data.cityofnewyork.us/City-Government/Property-Exemption-Detail/muvi-b6kx) and [Exemption Classification Codes](https://data.cityofnewyork.us/City-Government/Exemption-Classification-Codes/myn9-hwsy) datasets. According to the open data portal, "the Department of Finance administers a number of benefits for property owners in the form of exemptions and abatements. Exemptions lower the amount of tax one owes by reducing the property's assessed value. This data contains exemption information for Government, Not-for-Profit and Commercial Exemptions."

## Data dictionary

You can download the data dictionaries for both tables in this dataset from NYC Open Data:
* DOF Property Exemptions [data dictionary XLSX](https://data.cityofnewyork.us/api/views/muvi-b6kx/files/69cc55df-a228-4b46-9af7-fd078975945f?download=true&filename=Data_Dictionary_for_Property_Tax_Exemptions%20(2019).xlsx). 
* Exemption Classification Codes [data dictionary XLSX](https://data.cityofnewyork.us/api/views/myn9-hwsy/files/05131cc1-9bed-4a08-ad73-3a1a386dd1f7?download=true&filename=Data_Dictionary_ECC.xlsx). 

## Tables

This dataset has the following tables:

* `dof_exemptions` includes "Government, Not-for-Profit and Commercial Exemptions maintained by NYC Department of Finance."
* `dof_exemption_classification_codes` includes details on what the exemption codes (`exmpcode`) mean within the `dof_exemptions` table

## Example queries

Following are some useful SQL queries related to the dataset.

### Join on classification codes to find properties with specific exemptions

This example shows how you can join both tables in this dataset together to grab all records of a property receiving a 421a-type exemption.

```sql
SELECT *
FROM dof_exemptions
LEFT JOIN dof_exemption_classification_codes on exmpcode = exemptcode
WHERE description ~* '421a'
```

