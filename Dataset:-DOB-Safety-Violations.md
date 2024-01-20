# dob_safety_violations

The `dob safety violations` dataset can be added to NYCDB by running:

```
nycdb --download dob_safety_violations
nycdb --load dob_safety_violations
```
## Provenance

The dataset comes from the NYC open data portal's [DOB Safety Violations](https://data.cityofnewyork.us/Housing-Development/DOB-Safety-Violations/855j-jady) dataset.

> This data set includes violations issued on devices through the New York City Department of Buildings' DOB NOW: Safety Violations module. The data is collected because the Department of Buildings tracks violation issuance and related information. This data include items such as violations number, violations type, violation issuance data, and BIN.

## Data dictionary

You can download the [data JSON](https://data.cityofnewyork.us/resource/855j-jady.json). 

<details>
 <summary>Click to Expand the Data Dictionary</summary>
 <table class="table table-bordered table-hover table-condensed">
 <thead><tr><th title="Field #1">column_name</th>
 <th title="Field #2">data_type</th>
 <th title="Field #3">description</th>
 </tr></thead>
 <tbody><tr>
 <td>complaintnumber</td>
 <td>integer</td>
 <td>7-digit complaint number starting with borough code: (1= Manhattan, 2= Bronx, 3 = Brooklyn, 4 = Queens, 5 = Staten Island). This number is assigned by Buildings Information System (BIS) when the complaint is entered into the system.</td>
 </tr>
 <tr>
 <td>status</td>
 <td>text</td>
 <td>Current status of the complaint. This is based on the Disposition Code.</td>
 </tr>
 <tr>
 <td>dateentered</td>
 <td>date</td>
 <td>Date that the complaint was entered into BIS.</td>
 </tr>
 <tr>
 <td>housenumber</td>
 <td>text</td>
 <td>House number for the address of the building identified in the complaint.</td>
 </tr>
 <tr>
 <td>zipcode</td>
 <td>text</td>
 <td>Zip code for the address of the building identified in the complaint.</td>
 </tr>
 <tr>
 <td>housestreet</td>
 <td>text</td>
 <td>Street name for the address of the building identified in the complaint.</td>
 </tr>
 <tr>
 <td>bin</td>
 <td>integer</td>
 <td>Building Identification Number, assigned by City Planning, for the address of the building identified in the complaint.</td>
 </tr>
 <tr>
 <td>communityboard</td>
 <td>integer</td>
 <td>Community board for the address of the building identified in the complaint. 3-digit identifier: Borough code = first position, last 2 = community board.</td>
 </tr>
 <tr>
 <td>specialdistrict</td>
 <td>text</td>
 <td>Indicates whether or not the building identified in the complaint is located in a Special District.</td>
 </tr>
 <tr>
 <td>complaintcategory</td>
 <td>text</td>
 <td>2-digit, alphanumeric, DOB Complaint Category Codes. (<a href="http://www1.nyc.gov/assets/buildings/pdf/complaint_category.pdf">Current list of DOB complaint codes</a>. Historical list can be found on the Categories tab of the <a href="https://data.cityofnewyork.us/api/views/eabe-havv/files/e19c463a-69dd-4810-ae72-3c7c7fc657f8?download=true&amp;filename=DD_DOB_Complaints_Received_2019-08-21.xlsx">Data Dictionary</a>.</td>
 </tr>
 <tr>
 <td>unit</td>
 <td>text</td>
 <td>The most recent unit that was assigned to this complaint. It may have been initially assigned to one unit, and then referred to another unit for disposition.</td>
 </tr>
 <tr>
 <td>dispositiondate</td>
 <td>date</td>
 <td>Date that the disposition for the complaint was entered into BIS.</td>
 </tr>
 <tr>
 <td>dispositioncode</td>
 <td>text</td>
 <td>2-digit, alphanumeric, Disposition Code of Complaint. (<a href="http://www1.nyc.gov/assets/buildings/pdf/bis_complaint_disposition_codes.pdf">Complete List of codes</a>)</td>
 </tr>
 <tr>
 <td>inspectiondate</td>
 <td>date</td>
 <td>Date that the inspection was performed.</td>
 </tr>
 <tr>
 <td>dobrundate</td>
 <td>date</td>
 <td>Date when query is run and pushed to Open Data. Could be used to differentiate report dates.</td>
 </tr>
 </tbody></table>
</details>

## Tables

This dataset has the following tables:

* `dob_safety_violations` is the only table in this dataset.

## Example queries

Following are some useful SQL queries related to the dataset.

### Join in BBL column from `pad_adr`

The `dob_safety_violations` table is missing a `bbl` column, but it has `bin`, so your first step for queries may be to add in a `bbl` column from the `pad_adr` table by joining on `bin`. You can do this first step using `WITH` then write you main query below.

```sql
WITH dob_safety_violations_bbl AS (
  SELECT
    dob.*,
    pad.bbl
  FROM dob_safety_violations AS dob
  LEFT JOIN (SELECT DISTINCT bin, bbl FROM pad_adr) AS pad
    ON dob.bin::char(7) = pad.bin -- join on bin, making necessary data type changes
    AND pad.bin !~ '000000$' -- don't include these "dummy" bins
)
SELECT *
FROM dob_safety_violations_bbl
LIMIT 100;
```
