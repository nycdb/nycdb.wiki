# HPD Alternative Enforcement Program (AEP)

The `HPD Alternative Enforcement Program (AEP)` dataset can be added to NYCDB by running:

```
> nycdb --download hpd_aep
> nycdb --load hpd_aep
> nycdb --verify hpd_aep
```

## Provenance

The dataset comes from the NYC Open Data portal:

* [Buildings Selected for the Alternative Enforcement Program (AEP)](https://data.cityofnewyork.us/Housing-Development/Buildings-Selected-for-the-Alternative-Enforcement/hcir-3275/about_data)
	> Each year, the Department of Housing Preservation and Development (HPD) designates severely distressed multiple dwellings for participation in the Alternative Enforcement Program (AEP). HPD is required by law to submit and post an annual summary report of all AEP buildings. This dataset includes all buildings selected for participation in the AEP and the current status of the building in the program.

## Context

This dataset provides a list of all buildings selected by HPD to be included in the [Alternative Enforcement Program (AEP)](https://www.nyc.gov/site/hpd/services-and-information/alternative-enforcement-program-aep.page).

## Data dictionary

You can download the [data dictionary XLSX](https://data.cityofnewyork.us/api/views/hcir-3275/files/ff2f6f74-6cfa-4bcb-9c76-e4439b1f86d7?download=true&filename=20181210_Buildings%20Selected%20for%20the%20Alternative%20Enforcement%20Program%20(AEP)%20Data%20Dictionary.xlsx) for each table.

<details>
 <summary>Click to Expand the Data Dictionary</summary>
 <table class="table table-bordered table-hover table-condensed">
 <thead><tr><th title="Field #1">column_name</th>
 <th title="Field #2">data_type</th>
  <th title="Field #3">description</th>
 </tr></thead>
 <tbody>
 <tr>
 <td>buildingid</td>
 <td>integer</td>
<td>Building identifier used internally by HPD</td>
 </tr>
 </tbody></table>

NOTE: the this data dictionary is incomplete - please refer to the xlsx file linked above
</details>

## Tables

This dataset has the following tables:

* `hpd_aep` is the only table in this dataset and contains all the AEP Data.