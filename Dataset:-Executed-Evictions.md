# executed_evictions

The `executed_evictions` dataset can be added to NYCDB by running:

```
nycdb --download executed_evictions
nycdb --load executed_evictions
```
## Provenance

The dataset comes from the following dataset on NYC open data portal:
* [Evictions](https://data.cityofnewyork.us/City-Government/Evictions/6z8x-wfk4/about_data)

> This dataset lists executed evictions within the five boroughs for the years 2017-Present (data prior to January 1, 2017, is not available). The data fields may be sorted by 20 categories of information including Court Index Number, Docket Number, Eviction Address, Marshal First or Last Name, Borough, etc..

> Eviction data is compiled from New York City Marshals. City Marshals are independent public officials appointed by the Mayor. Marshals can be contacted directly regarding evictions, and their contact information can be found at https://www1.nyc.gov/site/doi/offices/marshals-list.page.

**Note:** This dataset comes directly from open data, with no changes. We also have another dataset, [`marshals_evictions`](https://github.com/nycdb/nycdb/wiki/Dataset:-Marshal-Evictions) which includes some additional geocoding and cleaning to address duplicates. When the evictions data was first published the BBL ([borough-block-lot](https://github.com/nycdb/nycdb/wiki/Glossary#borough-block-lot-bbl), property identifier) was not included and there were concerns about duplicate records, so HDC members and ANHD created cleaned versions of the data. Since then the Open Data version now includes geocoding results. It's possible there are still issues with duplicate records, and as of writing (2025-03-28) we'll look into this and compare the two sources to see if we can transition to using this unaltered Open Data version in all cases. 

## Data dictionary

You can download the [data dictionary XLSX](https://data.cityofnewyork.us/api/views/6z8x-wfk4/files/a697b3a5-518e-4610-9777-3c7de19f7519?download=true&filename=Marshals_Evictions_Data_Dictionary_4.2021.xlsx).

<details>
 <summary>Click to Expand the <code>hpd_complaints_and_problems</code> Data Dictionary</summary>
 <table class="table table-bordered table-hover table-condensed">
<thead><tr><th title="Field #1">Column Name</th>
<th title="Field #2">Data Type</th>
<th title="Field #3">Description</th>
<th title="Field #4">Expected Values</th>
</tr></thead>
<tbody><tr>
<td>CourtIndexNumber</td>
<td>text</td>
<td>Number assigned by the court that has jurisdiction over the landlord/tenant proceedings. For cases since 2020, this index number can be used to look up the case on the Court's Electronic Filing site <a href="https://iapps.courts.state.ny.us/nyscef/CaseSearch">NYSCEF</a></td>
<td> </td>
</tr>
<tr>
<td>DocketNumber</td>
<td>text</td>
<td>Number assigned by the City Marshal upon case intake. </td>
<td> </td>
</tr>
<tr>
<td>EvictionAddress</td>
<td>text</td>
<td>Identifies the street and building number where an eviction is pending or has been completed.</td>
<td> </td>
</tr>
<tr>
<td>EvictionApartmentNumber</td>
<td>text</td>
<td>Identifies the unit within the building where an eviction is pending or has been completed. </td>
<td> </td>
</tr>
<tr>
<td>ExecutedDate</td>
<td>date</td>
<td>The date that an eviction has been executed. </td>
<td> </td>
</tr>
<tr>
<td>MarshalFirstName</td>
<td>text</td>
<td>Identifies the first name of the NYC Marshal who performed the eviction or who is scheduled to perform the eviction. </td>
<td> </td>
</tr>
<tr>
<td>MarshalLastName</td>
<td>text</td>
<td>Identifies the last name of the NYC Marshal who performed the eviction or who is scheduled to perform the eviction. </td>
<td> </td>
</tr>
<tr>
<td>ResidentialCommercial</td>
<td>text</td>
<td>Identifies the property type where the eviction is pending or has been completed. </td>
<td>Residential, Commercial, Unspecified</td>
</tr>
<tr>
<td>Borough</td>
<td>text</td>
<td>Identifies the NYC borough where the eviction is pending or has been completed. </td>
<td>Bronx, Manhattan, Brooklyn, Queens, Staten Island</td>
</tr>
<tr>
<td>EvictionPostcode</td>
<td>text</td>
<td>Identifies the NYC zip code where the eviction is pending or has been completed. </td>
<td>N/A</td>
</tr>
<tr>
<td>Ejectment</td>
<td>text</td>
<td>An action in ejectment is a way for a landlord to obtain possession of a residence and may be started in either Civil or Supreme Court.</td>
<td>Not an Ejectment, Ejectment</td>
</tr>
<tr>
<td>EvictionLegalPossession</td>
<td>text</td>
<td>Process by which a warrant of eviction is executed.  Landlord may request an eviction whereby the tenant and his/her property are removed by a marshal, or a legal possession whereby the tenant is removed and his/her property remains under the care and control of the landlord as bailee for the tenant.</td>
<td>Eviction, Possession</td>
</tr>
<tr>
<td>Latitude</td>
<td>numeric</td>
<td>The latitude associated with the provided entity location.</td>
<td> </td>
</tr>
<tr>
<td>Longitude</td>
<td>numeric</td>
<td>The longitude associated with the provided entity location.</td>
<td> </td>
</tr>
<tr>
<td>CommunityBoard</td>
<td>text</td>
<td>The NYC community board associated with the provided entity location.</td>
<td> </td>
</tr>
<tr>
<td>CouncilDistrict</td>
<td>text</td>
<td>The NYC council district associated with the provided entity location.</td>
<td> </td>
</tr>
<tr>
<td>CensusTract</td>
<td>text</td>
<td>The US census tract associated with the provided entity location.</td>
<td> </td>
</tr>
<tr>
<td>Bin</td>
<td>char(7)</td>
<td>The Building Identification Number (BIN) associated with the provided entity location. It is formatted as a seven-digit numerical identifier, which is unique to each building in NYC. <a href="https://github.com/nycdb/nycdb/wiki/Glossary#building-identification-number-bin">Read more about BIN</a></td></td>
<td> </td>
</tr>
<tr>
<td>Bbl</td>
<td>char(10)</td>
<td>The Borough, Block, Lot (BBL) associated with the provided entity location. It is formatted as a ten-digit numerical identifier, which is unique to each parcel of real property in NYC. <a href="https://github.com/nycdb/nycdb/wiki/Glossary#borough-block-lot-bbl">Read more about BBL</a></td></td>
<td> </td>
</tr>
<tr>
<td>Nta</td>
<td>text</td>
<td>The Neighborhood Tabulation Area (NTA) associated with the provided entity location. <a href="https://github.com/nycdb/nycdb/wiki/Glossary#neighborhood-tabulation-area-nta">Read more about NTAs</a></td>
<td> </td>
</tr>
</tbody></table>
</details>


## Tables

* `executed_evictions` is the only table in this dataset.

## Example queries

Following are some useful SQL queries related to the dataset.
