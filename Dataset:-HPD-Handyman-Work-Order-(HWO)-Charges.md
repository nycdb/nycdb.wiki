# hpd_hwo_charges

The `hpd_hwo_charges` dataset can be added to NYCDB by running:

```
> nycdb --download hpd_hwo_charges
> nycdb --load hpd_hwo_charges
```

## Provenance

The dataset comes from the NYC Open Data portal:

* [HPD Handyman Work Order (HWO) Charges](https://data.cityofnewyork.us/Housing-Development/Handyman-Work-Order-HWO-Charges/sbnd-xujn)

## Context

Dataset published by HPD and updated as of January 20, 2024. Contains information about work orders created to conduct emergency repair work when an owner fails to address a hazardous condition pursuant to the requirements of an HPD issued violation. HPD issues violations when an owner fails to address a condition pursuant New York City Housing Maintenance Code (HMC) or the New York State Multiple Dwelling Law (MDL), a Department of Buildings Declaration of Emergency, a Department of Health Commissioner's Order to Abate or an emergency violation issued by another City Agency. The work orders were carried out by agency staff.

## Data dictionary

<details>
 <summary>Click to Expand the <code>hpd_hwo_charges</code> Data Dictionary</summary>
 <table class="table table-bordered table-hover table-condensed">
<thead><tr><th title="Field #1">column_name</th>
<th title="Field #2">data_type</th>
<th title="Field #3">description</th>
</tr></thead>
<tbody><tr>
<td>HWOID</td>
<td>integer</td>
<td>Handyman Work Order ID</td>
</tr>
<tr>
<td>HWONumber</td>
<td>text</td>
<td>Handyman Work Order Number</td>
</tr>
<tr>
<td>BuildingID</td>
<td>integer</td>
<td>Building ID</td>
</tr>
<tr>
<td>BoroID</td>
<td>integer</td>
<td>Boro code (1 = Manhattan, 2 = Bronx, 3 = Brooklyn, 4 = Queens, 5 = Staten Island)</td>
</tr>
<tr>
<td>Boro</td>
<td>text</td>
<td>Borough</td>
</tr>
<tr>
<td>HouseNumber</td>
<td>text</td>
<td>House Number</td>
</tr>
<tr>
<td>StreetName</td>
<td>text</td>
<td>Street Name</td>
</tr>
<tr>
<td>Zip</td>
<td>char(5)</td>
<td>ZIP Code</td>
</tr>
<tr>
<td>Block</td>
<td>integer</td>
<td>Block</td>
</tr>
<tr>
<td>Lot</td>
<td>integer</td>
<td>Lot</td>
</tr>
<tr>
<td>LifeCycle</td>
<td>text</td>
<td>The stage in the building life cycle</td>
</tr>
<tr>
<td>WorkTypeGeneral</td>
<td>text</td>
<td>General description of type of work performed by this HWO</td>
</tr>
<tr>
<td>HWOStatusReason</td>
<td>text</td>
<td>Reason this HWO was closed</td>
</tr>
<tr>
<td>HWOCreateDate</td>
<td>date</td>
<td>Date HWO was created by system</td>
</tr>
<tr>
<td>IsAEP</td>
<td>text</td>
<td>Indicates if this HWO was created thru the Alternative Enforcement program</td>
</tr>
<tr>
<td>IsCommercialDemolition</td>
<td>integer</td>
<td>Indicates if this HWO was for the demolition of commercial property</td>
</tr>
<tr>
<td>FEMAEventID</td>
<td>numeric</td>
<td>unique identifier of FEMA event</td>
</tr>
<tr>
<td>FEMAEvent</td>
<td>text</td>
<td>Name of FEMA reimbursable event</td>
</tr>
<tr>
<td>HWODescription</td>
<td>text</td>
<td>Description of HWO</td>
</tr>
<tr>
<td>HWOApprovedAmount</td>
<td>numeric</td>
<td>The total cost of the HWO (labor + materials)</td>
</tr>
<tr>
<td>SalesTax</td>
<td>numeric</td>
<td>Imputed sales tax for this HWO</td>
</tr>
<tr>
<td>AdminFee</td>
<td>numeric</td>
<td>HPD&#39;s current administrative cost charged for this HWO</td>
</tr>
<tr>
<td>ChargeAmoun</td>
<td>numeric</td>
<td>Total lienable amount to be transferred to DoF</td>
</tr>
<tr>
<td>DateTransferDoF</td>
<td>date</td>
<td>Date this charge was transferred to DoF to be liened</td>
</tr>
<tr>
<td>Latitude</td>
<td>numeric</td>
<td>Latitude</td>
</tr>
<tr>
<td>Longitude</td>
<td>numeric</td>
<td>Longitude</td>
</tr>
<tr>
<td>CommunityBoard</td>
<td>numeric</td>
<td>CommunityBoard</td>
</tr>
<tr>
<td>CouncilDistrict</td>
<td>text</td>
<td>CouncilDistrict</td>
</tr>
<tr>
<td>CensusTract</td>
<td>text</td>
<td>CensusTract</td>
</tr>
<tr>
<td>BIN</td>
<td>char(7)</td>
<td>BIN</td>
</tr>
<tr>
<td>BBL</td>
<td>char(10)</td>
<td>Borough Block Lot</td>
</tr>
<tr>
<td>NTA</td>
<td>text</td>
<td>Neighborhood Tabulation Area</td>
</tr>
</tbody></table>
</details>

## Tables

This dataset has the following tables:

* `hpd_hwo_charges` is the only table in this dataset 

## Example queries

TBD

## Known Issues and Data Pitfalls

*TBD