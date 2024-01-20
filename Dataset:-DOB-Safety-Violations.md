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
 <thead><tr><th title="Field #1">BIN</th>
 <th title="Field #2">data_type</th>
 <th title="Field #3">description</th>
 </tr></thead>
 <tbody><tr>
 <td>bin</td>
 <td>char(7)</td>
 <td>7-digit number. Building Identification Number assigned by Department of City Planning.</td>
 </tr>
 <tr>
 <td>violationIssueDate</td>
 <td>date</td>
 <td>The date of violation issuance.</td>
 </tr>
 <tr>
 <td>violationNumber</td>
 <td>text</td>
 <td>
The violation identifier.</td>
 </tr>
 <tr>
 <td>violationType</td>
 <td>text</td>
 <td>The type of violation issued.</td>
 </tr>
 <tr>
 <td>violationRemarks</td>
 <td>text</td>
 <td>Note recorded about the violation.</td>
 </tr>
 <tr>
 <td>violationStatus</td>
 <td>text</td>
 <td>The status of the violation.</td>
 </tr>
 <tr>
 <td>deviceNumber</td>
 <td>text</td>
 <td>The devices identification number.</td>
 </tr>
 <tr>
 <td>deviceType</td>
 <td>text</td>
 <td>The specific type of device.</td>
 </tr>
 <tr>
 <td>cycleEndDate</td>
 <td>date</td>
 <td>The end date of the compliance cycle.</td>
 </tr>
 <tr>
 <td>borough</td>
 <td>text</td>
 <td>
The borough where the violating condition was observed.</td>
 </tr>
 <tr>
 <td>block</td>
 <td>number</td>
 <td>
The block where the violating condition was observed.</td>
 </tr>
 <tr>
 <td>lot</td>
 <td>number</td>
 <td>
The lot where the violating condition was observed.</td>
 </tr>
 <tr>
 <td>houseNumber</td>
 <td>text</td>
 <td>
The address number where the violating condition was observed.</td>
 </tr>
 <tr>
 <td>street</td>
 <td>text</td>
 <td>The address name where the violating condition was observed.</td>
 </tr>
 <tr>
 <td>city</td>
 <td>text</td>
 <td>
The city where the violating condition was observed.</td>
 </tr>
 <td>state</td>
 <td>text</td>
 <td>
The state where the violating condition was observed.</td>
 </tr>
<tr>
 <td>zip</td>
 <td>text</td>
 <td>
The postal code where the violating condition was observed.</td>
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
