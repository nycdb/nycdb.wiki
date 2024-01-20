# dob_vacate_orders

The `dob_vacate_orders` dataset can be added to NYCDB by running:

```
nycdb --download dob_vacate_orders
nycdb --load dob_vacate_orders
```

## Provenance

The dataset was received from the Department of Buildings (DOB) through a FOIL request 11/5.

## Data dictionary

<details>
 <summary>Click to Expand the <code>dob_vacate_orders</code> Data Dictionary</summary>
 <table class="table table-bordered table-hover table-condensed">
<thead><tr><th title="Field #1">column_name</th>
<th title="Field #2">data_type</th>
<th title="Field #3">description</th>
</tr></thead>
<tbody><tr>
<td>LastDispositionDateDateOfIssuanceOfVacate</td>
<td>date</td>
<td>Last Disposition Date (date of issuance of vacate)</td>
</tr>
<tr>
<td>LastDispositionYear</td>
<td>integer</td>
<td>Last Disposition Year</td>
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
<td>BoroughName</td>
<td>text</td>
<td>Borough name</td>
</tr>
<tr>
<td>ZipCode</td>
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
<td>ComplaintCategoryDescription</td>
<td>text</td>
<td>Complaint  Category Description</td>
</tr>
<tr>
<td>LastDispositionCodeDescription</td>
<td>text</td>
<td>Last Disposition Code Description</td>
</tr>
<tr>
<td>BBL</td>
<td>char(10)</td>
<td>Borough Block Lot</td>
</tr>
</tbody></table>
</details>

## Tables

This dataset has the following tables:

* `dob_vacate_orders` is the only table in this dataset.


## Example Queries



----
To be added...

https://github.com/jennahgosciak/dob_vacate_orders