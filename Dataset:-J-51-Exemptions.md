# J 51 Exemptions 

The `J 51 Exemptions` dataset can be added to NYCDB by running:

```
> nycdb --download j51_exemptions
> nycdb --load j51_exemptions
> nycdb --verify j51_exemptions
```

## Provenance

The dataset comes from the NYC Open Data portal:

* [J 51 Excemptions](https://data.cityofnewyork.us/City-Government/J-51-Exemption-and-Abatement/y7az-s7wc)
	> J-51 is a property tax exemption and abatement for renovating a residential apartment building or conversion to multiple dwellings.

## Context

This dataset is published a historical dataset by the NYC Department of Finance (DOF). It appears that the J 51 exemption is sunsetted as of 2024 and a new tax exemption will take its place. If this dataset continues to get updated is unkown at the time. 

## Data dictionary

You can download the [data dictionary PDF](https://data.cityofnewyork.us/api/views/y7az-s7wc/files/6ad8d29a-7ac3-476e-9117-a69bac60ae7f?download=true&filename=J-51_Exemption_Abatement_%20Data_Dictionary.xlsx) for each table.

<details>
 <summary>Click to Expand the Data Dictionary</summary>
 <table class="table table-bordered table-hover table-condensed">
 <thead><tr><th title="Field #1">column_name</th>
 <th title="Field #2">data_type</th>
  <th title="Field #3">description</th>
 </tr></thead>
 <tbody>
 <tr>
 <td>BoroughCode</td>
 <td>integer</td>
<td>Borough code (1 = Manhattan, 2 = Bronx, 3 = Brooklyn, 4 = Queens, 5 = Staten Island)</td>
 </tr>
 <tr>
  <td>block</td>
 <td>integer</td>
 <td>Number assigned by DoF identifying the Tax block the lot is on</td>
 </tr>
 <tr>
 <td>lot</td>
 <td>integer</td>
 <td>Unique number assigned by DoF within a Block identifying a lot</td>
 </tr>
 <tr>
 <td>Easement</td>
 <td>text</td>
 <td>Easement</td>
 </tr>
 <tr>
 <td>InitYear</td>
 <td>integer</td>
 <td>	
Initial year of the abatement; INIT_YEAR = 9999. If there were more than one abatements in a particular tax year this record is a total of the amounts for those years
</td>
 </tr>
 <tr>
 <td>Qtr</td>
 <td>text</td>
 <td>Quarter; Blank = first quarter.</td>
 </tr>
 <tr>
 <td>ExYears</td>
 <td>integer</td>
 <td>The number of years for the exemption</td>
 </tr>
 <tr>
 <td>ABPct</td>
 <td>numeric</td>
 <td>Abatement percentage</td>
 </tr>
 <tr>
 <td>TaxYear</td>
 <td>integer</td>
 <td>Tax Year</td>
 </tr>
 <tr>
 <td>ExemptAmt</td>
 <td>numeric</td>
 <td> Exemption Amount</td>
 </tr>
 <tr>
 <td>CostOfAlt</td>
 <td>numeric</td>
 <td>Cost of Alteration</td>
 </tr>
 <tr>
 <td>AbateGrant</td>
 <td>numeric</td>
 <td> Amount of abatement granted </td>
 </tr>
 <tr>
 <td>AmtRemain</td>
 <td>numeric</td>
 <td>Amount Remaining</td>
 </tr>
 <tr>
 <td>TotalTax</td>
 <td>numeric</td>
 <td>Total Tax Amount</td>
 </tr>
 <tr>
 <td>Abatement</td>
 <td>numeric</td>
 <td>Abatement amount</td>
 </tr>
 <tr>
 <td>bbl</td>
 <td>char(10)</td>
 <td>A combination of three numeric codes--a 1-digit borough number, a block number (up to 5 digits) and a lot number (up to 4 digits)--designated and modified by the Department of Finance (DOF). BBLs are used by various city agencies to identify real estate for taxes, zoning, construction, and other purposes.</td>
 </tr>
 </tbody></table>
</details>

## Tables

This dataset has the following tables:

* `j51_exemptions` is the only table in this dataset and contains all the J51 Exemption Data.

## Example queries

Following are some useful SQL queries related to the dataset.

### Finding the properties with the highest cost of alteration

Finding the properties with the highest cost of alteration:


```sql
SELECT * FROM j51_exemptions ORDER BY CostOfAlt DESC LIMIT 10;
```

