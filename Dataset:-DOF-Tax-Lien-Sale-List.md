# DOF Tax Lien Sale List

The `dof_tax_lien_sale_list` dataset can be added to NYCDB by running:

```
> nycdb --download dof_tax_lien_sale_list
> nycdb --load dof_tax_lien_sale_list
```

## Provenance

The dataset comes from the NYC Open Data portal:

* [DOF Tax Lien Sale Lists](https://data.cityofnewyork.us/City-Government/Tax-Lien-Sale-Lists/9rz4-mjek)
	> Properties with tax, water liens and other charges that are potentially eligible to be included in the next lien sale plus tax liens which were eventually sold.

## Context

The dataset is updated to add properties for each new sale. See [DOF's website](https://www.nyc.gov/site/finance/taxes/property-lien-sales.page) for more information and PDFs with tax lien sale lists for 2011-2018.

## Data dictionary

You can download the [data dictionary spreadsheet](https://data.cityofnewyork.us/api/views/9rz4-mjek/files/24a07e68-0ea6-45cf-9b08-bbf0b2628c58?download=true&filename=DOF_TaxlienList_Data_Dictionary1__1_.xlsx) for the table.

<details>
 <summary>Click to Expand the <code>dof_tax_lien_sale_list</code> Data Dictionary</summary>
 <table class="table table-bordered table-hover table-condensed">
<thead><tr><th title="Field #1">column_name</th>
<th title="Field #2">data_type</th>
<th title="Field #3">description</th>
</tr></thead>
<tbody><tr>
<td>reportdate</td>
<td>date</td>
<td>Month report was published. (Day is set to 1 for all these dates)</td>
</tr>
<tr>
<td>cycle</td>
<td>text</td>
<td>Frequency of notification  leading up to lien sale. Cycle consists of 90, 60, 30 and 10 Day Notices then Sale1 and a subsequent  Sale2</td>
</tr>
<tr>
<td>borough</td>
<td>integer</td>
<td><a href="https://github.com/nycdb/nycdb/wiki/Glossary#borough-code" target="_blank">Borough code</a></td>
</tr>
<tr>
<td>block</td>
<td>integer</td>
<td>Block</td>
</tr>
<tr>
<td>lot</td>
<td>integer</td>
<td>Lot</td>
</tr>
<tr>
<td>taxclasscode</td>
<td>char(2)</td>
<td><a href="https://github.com/nycdb/nycdb/wiki/Glossary#tax-class" target="_blank">Tax Class</a></td>
</tr>
<tr>
<td>buildingclass</td>
<td>char(2)</td>
<td><a href="https://github.com/nycdb/nycdb/wiki/Glossary#building-class" target="_blank">Building Class</a></td>
</tr>
<tr>
<td>communityboard</td>
<td>char(3)</td>
<td><a href="https://github.com/nycdb/nycdb/wiki/Glossary#community-board--community-district" target="_blank">Community Board</a></td>
</tr>
<tr>
<td>councildistrict</td>
<td>char(2)</td>
<td><a href="https://github.com/nycdb/nycdb/wiki/Glossary#city-council-district" target="_blank">City Council District</a></td>
</tr>
<tr>
<td>housenumber</td>
<td>text</td>
<td>House Number</td>
</tr>
<tr>
<td>streetname</td>
<td>text</td>
<td>Street Name</td>
</tr>
<tr>
<td>zipcode</td>
<td>char(5)</td>
<td>USPS Zip Code</td>
</tr>
<tr>
<td>waterdebtonly</td>
<td>boolean</td>
<td>Water charges only (true/false)</td>
</tr>
<tr>
<td>bbl</td>
<td>char(10)</td>
<td><a href="https://github.com/nycdb/nycdb/wiki/Glossary#borough-block-lot-bbl" target="_blank">Borough-Block-Lot (BBL)</a></td>
</tr>
</tbody></table>
</details>  

## Tables

This dataset has only one table:

* `dof_tax_lien_sale_list`
