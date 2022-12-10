# Rent Stablization

There are 3 kinds of rent stablization datasets available:
* `rentstab`
* `rentstab_summary`
* `rentstab_v2`

The `rentstab` dataset can be added to NYCDB by running:

```
> nycdb --download rentstab
> nycdb --load rentstab
```

Replace `rentstab` with any of the above listed datasets to add to the database.

## Provenance

The dataset is scrapped from Department of Finance (DOF) tax bills. 2 different tools are used to compile the data - you can read more about the methodology in the corresponding repos:

* [talos/nyc-stabliziation-unit-counts](https://github.com/talos/nyc-stabilization-unit-counts)
  > Liberate NYC DOF tax documents to a machine readable format.
* [JustFixNYC/nyc-doffer](https://github.com/JustFixNYC/nyc-doffer)
  > A tool that scrapes the NYC Department of Finance (DOF) website for financial statements, and provides net operating income and rent stablization units.

## Context

The DOF publishes a variety of fiscal information for a given property, including tax bills every quarter and statements of accounts. Tax bills hold information like property tax due, assessed property value, and number of units in a building.

The information of interests here are the number or rent stablized units as well as relevant financial information like net operating income.

## Data dictionary

You can download the [data dictionary PDF](https://data.cityofnewyork.us/api/views/ji82-xba5/files/674586d5-c204-47d8-8963-fe207a295571?download=true&filename=Facilities%20Database%20Docs%202016_02_24.pdf) for each table.

To create the table here the best way is to use Google Sheets (or similar) to fill out all the information, then export to a CSV file, and use this tool to [convert a CSV to an HTML table](https://www.convertcsv.com/csv-to-html.htm). Then you can paste that HTML code into this template replacing everything between the `<summary> ... </summary>` tags. 

<details>
 <summary>Click to Expand the <code>rentstab</code> Data Dictionary</summary>
 <table class="table table-bordered table-hover table-condensed">
 <thead><tr><th title="Field #1">column_name</th>
 <th title="Field #2">data_type</th>
 <th title="Field #3">description</th>
 </tr></thead>
 <tbody>
 <tr>
 <td>boroughid</td>
 <td>integer</td>
 <td>Borough code (1 = Manhattan, 2 = Bronx, 3 = Brooklyn, 4 = Queens, 5 = Staten Island)</td>
 </tr>
 <tr>
 <td>borough</td>
 <td>text</td>
 <td>Borough name</td>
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
 <td>bbl</td>
 <td>char(10)</td>
 <td>A combination of three numeric codes--a 1-digit borough number, a block number (up to 5 digits) and a lot number (up to 4 digits)--designated and modified by the Department of Finance (DOF). BBLs are used by various city agencies to identify real estate for taxes, zoning, construction, and other purposes.</td>
 </tr>
 </tbody></table>
</details>

## Tables

Each dataset contains 1 table, described below:

* `rentstab` is a compilation of information from tax bills as well as relevant property information for rent stablized buildings, including BBLs and number of units.
* `rentstab_summary` summarizes information of `rentstab` including total number of rent stablized units and the change of units between 2007 to 2017.
* `rentstab_v2` has the count of rent stablized units from 2018-2020 with corresponding BBLs.

## Example queries

Following are some useful SQL queries related to the dataset.

### Obtaining change in count of units for specific building

The `rentstab_summary` table has statistical information of the change of the count of rent stablized units. You can pull that number if you know the BBL of the building:

```sql
SELECT percentchange FROM rentstab_summary WHERE ucbbl = '2026080032';
```

## Known Issues and Data Pitfalls