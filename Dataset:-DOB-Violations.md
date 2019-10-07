# dob_violations

The `dob_violations` dataset can be added to NYCDB by running:

```
nycdb --download dob_violations
nycdb --load dob_violations
```
## Provenance

The dataset comes from the NYC open data portal's [DOB Violations](https://data.cityofnewyork.us/Housing-Development/DOB-Violations/3h2n-5cm9) dataset.

> Violations that have been issued by the Department of Buildings. There may also be an [ECB violation](https://github.com/nycdb/nycdb/wiki/Dataset:-ECB-Violations).

## Data dictionary

You can download the [data dictionary XLSX](https://data.cityofnewyork.us/api/views/3h2n-5cm9/files/77115414-4d7e-4188-8547-a5ad3d10f726?download=true&filename=DD_DOB_Violations_2019-03-19.xlsx). 

<details>
 <summary>Click to Expand the Data Dictionary</summary>
 <table class="table table-bordered table-hover table-condensed">
 <thead><tr><th title="Field #1">column_name</th>
 <th title="Field #2">data_type</th>
 <th title="Field #3">description</th>
 </tr></thead>
 <tbody><tr>
 <td>bbl</td>
 <td>char(10)</td>
 <td>A combination of three numeric codes--a 1-digit borough number, a block number (up to 5 digits) and a lot number (up to 4 digits)--designated and modified by the Department of Finance (DOF). BBLs are used by various city agencies to identify real estate for taxes, zoning, construction, and other purposes</td>
 </tr>
 <tr>
 <td>isndobbisviol</td>
 <td>text</td>
 <td>An internal code that serves as a unique value</td>
 </tr>
 <tr>
 <td>boro</td>
 <td>char(1)</td>
 <td>Borough code: (1= Manhattan, 2= Bronx, 3 = Brooklyn, 4 = Queens, 5 = Staten Island)</td>
 </tr>
 <tr>
 <td>bin</td>
 <td>text</td>
 <td>Building Identification Number assigned by Department of City Planning</td>
 </tr>
 <tr>
 <td>block</td>
 <td>text</td>
 <td>Tax Block assigned to the location of the proposed work by the Department of Finance</td>
 </tr>
 <tr>
 <td>lot</td>
 <td>text</td>
 <td>Tax Lot assigned to the location of the proposed work by the Department of Finance</td>
 </tr>
 <tr>
 <td>issuedate</td>
 <td>date</td>
 <td>Date that the violation was issued</td>
 </tr>
 <tr>
 <td>violationtypecode</td>
 <td>text</td>
 <td>A code that categorizes the violation (<a href="https://www1.nyc.gov/assets/buildings/pdf/biscodes.pdf">Possible values</a>)</td>
 </tr>
 <tr>
 <td>violationnumber</td>
 <td>text</td>
 <td>The number associated with the violation</td>
 </tr>
 <tr>
 <td>housenumber</td>
 <td>text</td>
 <td>The house number for the building where the violation was issued</td>
 </tr>
 <tr>
 <td>street</td>
 <td>text</td>
 <td>The street name for the building where the violation was issued</td>
 </tr>
 <tr>
 <td>dispositiondate</td>
 <td>date</td>
 <td>Date that the violation was dispositioned</td>
 </tr>
 <tr>
 <td>dispositioncomments</td>
 <td>text</td>
 <td>Additional comments by the inspector at disposition</td>
 </tr>
 <tr>
 <td>devicenumber</td>
 <td>text</td>
 <td>Elevators and High Pressure Boilers are registered with the Department and issued a Device Number (FISP violations may also include a device number. In this case, it is the Facade Control Number.)</td>
 </tr>
 <tr>
 <td>description</td>
 <td>text</td>
 <td>Notes manually entered by the DOB inspector</td>
 </tr>
 <tr>
 <td>ecbnumber</td>
 <td>text</td>
 <td>The number of an associated ECB violation, if any. (If there is an associated ECB Violation, you can use this number to look up the details in the <a href="https://github.com/nycdb/nycdb/wiki/Dataset:-ECB-Violations">DOB ECB Violations</a> dataset)</td>
 </tr>
 <tr>
 <td>number</td>
 <td>text</td>
 <td>An ID that combines several values to create a unique ID. (Concatenates the following: V - for violation, the Issue Date in MMDDYY format, <code>violationtypecode</code>, <code>violationnumber</code></td>
 </tr>
 <tr>
 <td>violationcategory</td>
 <td>text</td>
 <td>A code and description for the current status of the violation (<a href="https://www1.nyc.gov/assets/buildings/pdf/biscodes.pdf">Possible values</a>)</td>
 </tr>
 <tr>
 <td>violationtype</td>
 <td>text</td>
 <td>A more descriptive version of the <code>violationtypecode</code> field</td>
 </tr>
 </tbody></table>
</details>

## Tables

This dataset has the following tables:

* `dob_violations` is the only table in this dataset.

## Example queries

Following are some useful SQL queries related to the dataset.

### Join in BBL column from `pad_adr`

The records in `dob_complaints` can sometimes also have associated records in the `ecb_violations` table. Here is an example of how you can find DOB violations for a property (BBL) and join on some information from the associated ECB violations.

```sql
WITH dob_complaints_bbl AS (
  SELECT
    dob.*,
    pad.bbl
  FROM dob_complaints AS dob
  LEFT JOIN (SELECT DISTINCT bin, bbl FROM pad_adr) AS pad
    ON dob.bin::char(7) = pad.bin -- join on bin, making necessary data type changes
    AND pad.bin !~ '000000$' -- don't include these "dummy" bins
)
SELECT *
FROM dob_complaints_bbl
LIMIT 100;
```
