# PLUTO

The `pluto_latest` dataset can be added to NYCDB by running:

> nycdb --download pluto_latest  
> nycdb --load pluto_latest

Specific versions of PLUTO can be added by specifying their version name e.g.:

> nycdb --download pluto_22v1  
> nycdb --load pluto_22v1

## Provenance

The dataset comes from the NYC Open Data portal:

* [PLUTO](https://data.cityofnewyork.us/City-Government/Primary-Land-Use-Tax-Lot-Output-PLUTO-/64uk-42ks)
	> The Primary Land Use Tax Lot Output (PLUTO) data file contains extensive land use and geographic data at the tax lot level in a comma-delimited file. The PLUTO tax lot data files contain over seventy data fields derived from data files maintained by the Department of City Planning (DCP), Department of Finance (DOF), Department of Citywide Administrative Services (DCAS), and Landmarks Preservation Commission (LPC). DCP has created additional fields based on data obtained from one or more of the major data sources. PLUTO data files contain three basic types of data: 1) Tax Lot Characteristics; 2) Building Characteristics; and 3) Geographic/Political/Administrative Districts.

## Context
The PLUTO data is updated monthly. Check the City Planning web site, www.nyc.gov/planning
for update status. The date of the source data files and the base map used to create this version
are taken from the [PLUTO 24v2 Readme](https://s-media.nyc.gov/agencies/dcp/assets/files/pdf/data-tools/bytes/pluto_readme.pdf):

|  SOURCE | DATE OF DATA  |
|---|---|
| Department of City Planning – E-Designations  | 07/12/24  |
| Department of City Planning – Zoning Map Index  | 07/31/19  |
| Department of City Planning – NYC City Owned and Leased Properties  | 12/21/23  |
| Department of City Planning – NYC GIS Zoning Features  | 06/30/24  |
| Department of City Planning – Political and Administrative Districts  | 05/06/24  |
| Department of City Planning – Geosupport version 22B  | 05/06/24  |
| Department of Finance – Digital Tax Map (DTM)   | 07/08/24  |
| Department of Finance – Mass Appraisal System (CAMA)  | 07/23/24  |
| Department of Finance – Property Tax System (PTS)  | 07/29/24  |
| Landmarks Preservation Commission – Historic Districts  | 04/24/24  |
| Landmarks Preservation Commission – Individual Landmarks  | 04/24/24  |
| Department of Information Telecommunications and Technology – Building Footprint Centroids  | 07/29/24 |
| Department of Parks and Recreation – GreenThumb Garden Info   | 04/30/24  |

## Data dictionary

You can download the latest [data dictionary here](https://www.nyc.gov/site/planning/data-maps/open-data/dwn-pluto-mappluto.page).

To create the table here the best way is to use Google Sheets (or similar) to fill out all the information, then export to a CSV file, and use this tool to [convert a CSV to an HTML table](https://www.convertcsv.com/csv-to-html.htm). Then you can paste that HTML code into this template replacing everything between the `<summary> ... </summary>` tags. 

<details>
 <summary>Click to Expand the <code>my_funky_dataset</code> Data Dictionary</summary>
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

* `pluto_latest` is the only table in this dataset.  Specific versions of PLUTO can be used by accessing their version number.  The versions of PLUTO available are: `pluto_10v1`, `pluto_15v1`, `pluto_16v2`, `pluto_17v1`, `pluto_18v1`, `pluto_19v1`, `pluto_19v2`, `pluto_20v8`, `pluto_21v3`, `pluto_22v1`, `pluto_23v1`, `pluto_24v2`, and `pluto_25v2_1`. 

## Example queries

Following are some useful SQL queries related to the dataset.

### How many total units and total residential units are there in each zoning code

The `pluto_latest` table has information on lot zoning districts such as:
`R1-1` - `R10H` Residential Districts
`C1-6` - `C8-4` Commercial Districts
`M1-1` – `M3-2` Manufacturing Districts
`M1-1/R5` – `M1-6/R10` Mixed Manufacturing & Residential Districts
`BPC` Battery Park City
`PARK` Areas designated as `PARK`, `BALL FIELD`,
`PLAYGROUND` and `PUBLIC SPACE` in NYC

```sql
SELECT 
zonedist1, 
 	SUM(unitstotal) AS totalunits, 
 	SUM(unitsres) AS totalresunits
FROM pluto_latest
GROUP BY zonedist1
ORDER BY totalunits DESC;
```

## Known Issues and Data Pitfalls

* Missing fields
* Needs to be sanitized
