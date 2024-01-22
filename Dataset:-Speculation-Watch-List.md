The <code>speculation_watch_list</code> dataset can be added to NYCDB by running:

```
> nycdb --download speculation_watch_list
> nycdb --load speculation_watch_list
```

## Provenance
The dataset comes from the NYC Open Data Portal:
* [Speculation Watch List](https://data.cityofnewyork.us/Housing-Development/Speculation-Watch-List/adax-9mit)
> List of sales of select rent-regulated multiple dwellings where there may be potential for speculation. This list is promulgated pursuant to Local Law 7 of 2018 and 28 RCNY Chapter 52. This list is a subset of data provided in the LL7-2018 Qualified Transactions file.
> Please note that borough, block, and lot is the best geographic identifier for this data set, and Building Identification Number (BIN) is provided for convenience only. BIN as provided in this dataset may be inaccurate, as more than one BIN may be associated with borough, block, and lot.

## Context
This dataset is published by the Department Housing Preservation and Development (HPD), and has been updated on a quarterly basis since November 11, 2018.

The creation of this dataset was established by the [Local Law 7 of 2018](https://www.nyc.gov/assets/buildings/local_laws/ll7of2018.pdf), with additional details about criteria for inclusion listed in [28 RCNY Chapter 52](https://codelibrary.amlegal.com/codes/newyorkcity/latest/NYCrules/0-0-0-109978).

According to both these sources, properties are added to the speculation watch list if their capitalization rates (net operating income divided by sales price) are below the borough-wide median rate. Properties are only evaluated for the watch list if they are 
1. Completely residential with at least 11 units, or
2. Mixed-use with 7+ residential units and at least one commercial unit.

Inclusion on the watch list doesn't necessarily have any consequences for the property owner.

The median capitalization rate of each borough is calculated based on all "qualified transactions" carried out over the last four fiscal quarters. Properties can be removed from the list if they begin providing affordable housing and in some other cases. Individuals can also email HPD to challenge the inclusion of a property on the list. For more details, see [28 RCNY Chapter 52](https://codelibrary.amlegal.com/codes/newyorkcity/latest/NYCrules/0-0-0-109978).

According to Local Law 7, HPD can change the criteria for inclusion on the watch list at any time.

For all properties that HPD evaluates to assemble the speculation watch list, see the [LL7-2018 Qualified Transactions file](https://data.cityofnewyork.us/Housing-Development/Local-Law-7-2018-Qualified-Transactions/8wi4-bsy4).

## Data dictionary
<details>
<summary>Click to expand the <code>speculation_watch_list</code> Data Dictionary</summary>
<table class="table table-bordered table-hover table-condensed">
<thead><tr><th title="Field #1">column_name</th>
<th title="Field #2">data_type</th>
<th title="Field #3">description</th>
</tr></thead>
<tbody><tr>
<td>borough</td>
<td>text</td>
<td>Borough where property is located (text). BX: Bronx, BK: Brooklyn, MN: Manhattan, QN: Queens, SI: Staten Island</td>
</tr>
<tr>
<td>boro</td>
<td>number</td>
<td>Borough where property is located (numeric). 1: Manhattan, 2: Bronx, 3: Brooklyn, 4: Queens, 5: Staten Island</td>
</tr>
<tr>
<td>block</td>
<td>number</td>
<td>Tax block</td>
</tr>
<tr>
<td>lot</td>
<td>number</td>
<td>Tax lot</td>
</tr>
<tr>
<td>bbl</td>
<td>number</td>
<td>Borough, block, and lot</td>
</tr>
<tr>
<td>hnum_lo</td>
<td>text</td>
<td>Portion of street address: low house number. Source: NYC DOF final tax roll file</td>
</tr>
<tr>
<td>hnum_hi</td>
<td>text</td>
<td>Portion of street address: high house number. Source: NYC DOF final tax roll file</td>
</tr>
<tr>
<td>str_name</td>
<td>text</td>
<td>Portion of street address: street name. Source: NYC DOF final tax roll file</td>
</tr>
<tr>
<td>crfn</td>
<td>number</td>
<td>City Register file number. May be used to identify property sale in ACRIS.</td>
</tr>
<tr>
<td>grantee</td>
<td>text</td>
<td>Name of buyer(s). Source: ACRIS</td>
</tr>
<tr>
<td>deed_date</td>
<td>floating timestamp</td>
<td>Execution date of transfer. Source: ACRIS</td>
</tr>
<tr>
<td>price</td>
<td>number</td>
<td>Price. Source: ACRIS</td>
</tr>
<tr>
<td>cap_rate</td>
<td>number</td>
<td>Capitalization rate</td>
</tr>
<tr>
<td>borough_cap_rate</td>
<td>number</td>
<td>Borough capitalization rate. Median capitalization rate calculated from qualified transactions occurring in that borough during this quarter and prior three quarters</td>
</tr>
<tr>
<td>yearqtr</td>
<td>number</td>
<td>Year and quarter</td>
</tr>
<tr>
<td>postcode</td>
<td>number</td>
<td>Postcode</td>
</tr>
<tr>
<td>latitude</td>
<td>number</td>
<td>Latitude</td>
</tr>
<tr>
<td>longitude</td>
<td>number</td>
<td>Longitude</td>
</tr>
<tr>
<td>community_board</td>
<td>text</td>
<td>Community Board</td>
</tr>
<tr>
<td>council_district</td>
<td>text</td>
<td>Council District</td>
</tr>
<tr>
<td>census_tract</td>
<td>text</td>
<td>Census Tract (2020) (from 2023)</td>
</tr>
<tr>
<td>bin</td>
<td>number</td>
<td>Building Identification Number</td>
</tr>
<tr>
<td>nta</td>
<td>text</td>
<td>Neighborhood Tabulation Area (NTA) (2020) (from 2023)</td>
</tr>
<tr>
<td>geocoded_column</td>
<td>location</td>
<td>Location1 (latitude and longitude)</td>
</tr>
</tbody></table>
</details>

## Tables

This dataset has the following tables:
*  <code>speculation_watch_list</code> is the only table in this dataset. 

## Known issues and data pitfalls
- Building Identification Numbers may not be accurate since they could apply to more than one borough/block/lot. Use bbl instead.