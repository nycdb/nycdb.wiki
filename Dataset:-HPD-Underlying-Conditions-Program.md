# HPD Underlying Conditions Program

The `HPD Underlying Conditions Program` dataset can be added to NYCDB by running:

```
> nycdb --download hpd_underlying_conditions
> nycdb --load hpd_underlying_conditions
> nycdb --verify hpd_underlying_conditions
```

## Provenance

The dataset comes from the NYC Open Data portal:

* [Buildings Selected for the Underlying Conditions Program](https://data.cityofnewyork.us/Housing-Development/Buildings-Selected-for-the-Underlying-Conditions-P/xpbf-ithr/about_data)
	> Each year, the Department of Housing Preservation and Development (HPD) designates buildings for participation in the Underlying Conditions Program (Local Law 6 of 2013). These buildings are selected based on the number and severity of class "B" and "C" violations related to the presence of mold or water leaks issued by HPD within the past year and an inspection is attempted to verify conditions before the order is issued.

## Data dictionary

You can download the [data dictionary XLSX](https://data.cityofnewyork.us/api/views/xpbf-ithr/files/0cf8ba09-7922-4f49-88aa-68470fa7ed8b?download=true&filename=UC_Data%20dictionary.xlsx).

<details>
 <summary>Click to Expand the Data Dictionary</summary>
 <table class="table table-bordered table-hover table-condensed">
 <thead><tr><th title="Field #1">column_name</th>
 <th title="Field #2">data_type</th>
  <th title="Field #3">description</th>
 </tr></thead>
 <tbody>
 <tr>
 </tbody></table>
</details>


## Tables

This dataset has the following tables:

* `hpd_underlying_conditions` is the only table in this dataset and contains all the J51 Exemption Data.