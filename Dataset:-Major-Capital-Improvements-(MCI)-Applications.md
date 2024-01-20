# mci_applications

The `mci_applications` dataset can be added to NYCDB by running:

```
> nycdb --download mci_applications
> nycdb --load mci_applications
```

## Provenance

The dataset was compiled by [wshenyc](https://github.com/wshenyc/) with raw files provided by the New York State Division of Homes and Community Renewal (HCR), for the purpose of building an interactive map:

* [MCI Applications](https://github.com/wshenyc/nyc_mci_map)
	> This is an interactive map displaying all buildings in NYC that had/have a Major Capital Improvements application with the New York State Division of Homes and Community Renewal (HCR) anytime from 2010-2020. Click [here](https://wshenyc.github.io/nyc_mci_map/) to access the map.

## Context
The dataset compiles information from .txt files that were provided by HCR in response to a Freedom of Information Law (FOIL) request. Through the Major Capital Improvement (MCI) program, landlords of rent regulated properties can apply for a rent increase to facilitate building-wide improvements to systems such as boilers, windows, electrical rewiring, plumbing and roofs.

## Data dictionary
<details>
<summary>Click to Expand the <code>mci_application</code> Data Dictionary</summary>
<table class="table table-bordered table-hover table-condensed">
<thead><tr><th title="Field #1">column_name</th>
<th title="Field #2">description</th>
<th title="Field #3">source</th>
</tr></thead>
<tbody><tr>
<td>bldgid</td>
<td>Unique ID</td>
<td>HCR</td>
</tr>
<tr>
<td>streetaddress</td>
<td>Address of building</td>
<td>HCR</td>
</tr>
<tr>
<td>zipcode</td>
<td>ZIP Code</td>
<td>HCR</td>
</tr>
<tr>
<td>lastreg</td>
<td>Year of the most recent registration</td>
<td>HCR</td>
</tr>
<tr>
<td>rccount</td>
<td>Number of rent controlled apartments in building per the most recent registration</td>
<td>HCR</td>
</tr>
<tr>
<td>docketno</td>
<td>A unique identifier assigned to a case at the time it was entered into HUTS (HCR database)</td>
<td>HCR</td>
</tr>
<tr>
<td>casetype</td>
<td>Classification under which the case was filed (dictionary for classification codes n/a)</td>
<td>HCR</td>
</tr>
<tr>
<td>casestatus</td>
<td>Current status of the case (open/closed)</td>
<td>HCR</td>
</tr>
<tr>
<td>filingdate</td>
<td>Date the application was received by the Division of Housing</td>
<td>HCR</td>
</tr>
<tr>
<td>closingdate</td>
<td>Date the application was closed</td>
<td>HCR</td>
</tr>
<tr>
<td>closecode</td>
<td>Code for determination of a closed application (dictionary for codes n/a)</td>
<td>HCR</td>
</tr>
<tr>
<td>staffid</td>
<td>Identifier of staff person assigned to the case</td>
<td>HCR</td>
</tr>
<tr>
<td>mciitem</td>
<td>Item that was improved</td>
<td>HCR</td>
</tr>
<tr>
<td>claimcost</td>
<td>Amount spent on MCI item</td>
<td>HCR</td>
</tr>
<tr>
<td>allowcost</td>
<td>Amount allowed for MCI item</td>
<td>HCR</td>
</tr>
<tr>
<td>wkbegdate</td>
<td>Date the work began on MCI item</td>
<td>HCR</td>
</tr>
<tr>
<td>bbl</td>
<td>Unique identifier concatenating of borough, tax block, and tax lot codes</td>
<td>DCP - PLUTO</td>
</tr>
<tr>
<td>bin</td>
<td>Building Identification Number (BIN)</td>
<td>DCP - PLUTO</td>
</tr>
<tr>
<td>latitude</td>
<td>Latitude</td>
<td>DCP - PLUTO</td>
</tr>
<tr>
<td>longitude</td>
<td>Longitude</td>
<td>DCP - PLUTO</td>
</tr>
<tr>
<td>nta</td>
<td>Neighborhood Tabulation Area code</td>
<td>DCP - NTA</td>
</tr>
<tr>
<td>ntaname</td>
<td>Neighborhood Tabulation Area name</td>
<td>DCP - NTA</td>
</tr>
</tbody></table>
</details>

## Tables
This dataset has the following tables:
 
* The `mci_applications` is the only table in this dataset and contains the above data columns.

## Example queries
TBA

## Known Issues and Data Pitfalls
* The source dataset has incomplete fields for some records. 
* The data from the FOIL request is for applications through the year 2020.