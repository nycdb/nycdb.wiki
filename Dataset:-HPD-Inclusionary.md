# HPD Inclusionary

The `hpd_inclusionary` dataset can be added to NYCDB by running:

```
> nycdb --download hpd_inclusionary
> nycdb --load hpd_inclusionary
```

## Provenance

The dataset comes from the NYC Open Data portal:

* [Inclusionary Housing Projects](https://data.cityofnewyork.us/Housing-Development/Inclusionary-Housing-Projects/jafx-rvrb)
	> Description of dataset from source.
* [Inclusionary Housing Properties](https://data.cityofnewyork.us/Housing-Development/Inclusionary-Housing-Properties/cm6g-t7ye)
* [Inclusionary Housing Transfers]()
* [Inclusionary Housing Floor Area Generated]()

## Context
Description of the department that publishes the data, how often it is updated, and other details of note about the dataset. Also include background on the relevant program, policy, etc.

## Data dictionary

You can download the [data dictionary PDF](https://data.cityofnewyork.us/api/views/ji82-xba5/files/674586d5-c204-47d8-8963-fe207a295571?download=true&filename=Facilities%20Database%20Docs%202016_02_24.pdf) for each table.

To create the table here the best way is to use Google Sheets (or similar) to fill out all the information, then export to a CSV file, and use this tool to [convert a CSV to an HTML table](https://www.convertcsv.com/csv-to-html.htm). Then you can paste that HTML code into this template replacing everything between the `<summary> ... </summary>` tags. 

<details>
 <summary>Click to Expand the <code>hpd_inclusionary</code> Data Dictionary</summary>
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

This dataset has the following tables:

* `hpd_inclusionary_projects`
* `hpd_inclusionary_properties`
* `hpd_inclusionary_transfers`
* `hpd_inclusionary_generated`


## Example queries

Following are some useful SQL queries related to the dataset.

### Obtaining all Class C Funky Things

The `hpd_inclusionary` table has information on funky type classes such as 'a', 'b', and 'c'.

```sql
SELECT * FROM hpd_inclusionary WHERE funky_type_class = 'c';
```

## Known Issues and Data Pitfalls

* Missing fields
* Needs to be sanitized

