# ecb_violations

The `ecb_violations` dataset can be added to NYCDB by running:

```
nycdb --download ecb_violations
nycdb --load ecb_violations
```
## Provenance

The dataset comes from the NYC open data portal's [DOB ECB Violations](https://data.cityofnewyork.us/Housing-Development/DOB-ECB-Violations/6bgk-3dad) dataset.

> Violations by the Department of Buildings that are adjudicated by OATH/ECB. There may also be a [DOB violation](https://github.com/nycdb/nycdb/wiki/Dataset:-DOB-Violations).

ECB Violations from this dataset can also be connected to records in the [OATH Hearings](https://github.com/nycdb/nycdb/wiki/Dataset:-OATH-Hearings) for get additional information. For more details on how to do this, see [this example query](#get-information-about-oath-hearings-associated-with-a-violation).

## Data dictionary

You can download the [data dictionary XLSX](https://data.cityofnewyork.us/api/views/6bgk-3dad/files/9cf3234e-9687-4a4b-8085-9b8f95dc1f58?download=true&filename=DD_DOB%20ECB%20Violations_2019-07-10.xlsx). 

<details>
 <summary>Click to Expand the Data Dictionary</summary>
 <table class="table table-bordered table-hover table-condensed">
 <thead><tr><th title="Field #1">column_name</th>
 <th title="Field #2">data_type</th>
 <th title="Field #3">description</th>
 </tr></thead>
 <tbody><tr>
 <td>isndobbisextract</td>
 <td>text</td>
 <td>Unique identifier for the record assigned by Department of Buildings</td>
 </tr>
 <tr>
 <td>ecbviolationnumber</td>
 <td>text</td>
 <td>Unique identifier for the Environmental Control Board (ECB) violation (This number can be used to check the status on the <a href="https://github.com/nycdb/nycdb/wiki/Dataset:-OATH-Hearings">OATH Hearings Division Case Status</a> dataset, where the same field is called <code>ticketnumber</code>)</td>
 </tr>
 <tr>
 <td>ecbviolationstatus</td>
 <td>text</td>
 <td>Indicates whether or not the violation has been corrected. This is the status of the violation with DOB, not the status of the hearing with OATH (Expected values: ACTIVE - still needs to be addressed, RESOLVE - the issue was either fixed with DOB or dismissed by OATH)</td>
 </tr>
 <tr>
 <td>dobviolationnumber</td>
 <td>text</td>
 <td>When an ECB violation is issued, Department of Buildings also issues a violation. This is the unique identifier for the violation issued by the Department of Buildings. See the <a href="https://github.com/nycdb/nycdb/wiki/Dataset:-DOB-Violations">DOB Violations</a> dataset for more information</td>
 </tr>
 <tr>
 <td>bin</td>
 <td>text</td>
 <td>Building Identification Number for the locatoin that received the violation. Assigned by Department of City Planning</td>
 </tr>
 <tr>
 <td>boro</td>
 <td>char(1)</td>
 <td>A number to indicate the NYC borough where the violation was issued (1= Manhattan, 2= Bronx, 3 = Brooklyn, 4 = Queens, 5 = Staten Island)</td>
 </tr>
 <tr>
 <td>block</td>
 <td>char(5)</td>
 <td>Tax Block for the location that received the violation. Assigned by the Department of Finance</td>
 </tr>
 <tr>
 <td>lot</td>
 <td>char(4)</td>
 <td>Tax Lot for the location that received the violation. Assigned by the Department of Finance</td>
 </tr>
 <tr>
 <td>bbl</td>
 <td>char(10)</td>
 <td>A combination of three numeric codes--a 1-digit borough number, a block number (up to 5 digits) and a lot number (up to 4 digits)--designated and modified by the Department of Finance (DOF). BBLs are used by various city agencies to identify real estate for taxes, zoning, construction, and other purposes</td>
 </tr>
 <tr>
 <td>hearingdate</td>
 <td>date</td>
 <td>Date of the latest scheduled hearing for the respondent named on the violation to admit to it or contest the violation (This date may change if, for example, the hearing is postponed)</td>
 </tr>
 <tr>
 <td>hearingtime</td>
 <td>text</td>
 <td>Time of the scheduled hearing for the respondent named on the violation to admit to it or contest the violation</td>
 </tr>
 <tr>
 <td>serveddate</td>
 <td>date</td>
 <td>Date that the violation was served to the respondent</td>
 </tr>
 <tr>
 <td>issuedate</td>
 <td>date</td>
 <td>Date that the violation was issued</td>
 </tr>
 <tr>
 <td>severity</td>
 <td>text</td>
 <td>Indicated Violation Severity (Expected values: Hazardous, Non-Hazardous, Unknown)</td>
 </tr>
 <tr>
 <td>violationtype</td>
 <td>text</td>
 <td>Violations are grouped into types based on their infraction code (Expected values: Administrative, Boilers, Construction, Cranes and Derricks, Elevators, HPD, Local Law, Padlock, Plumbing, Public Assembly, Quality of Life, Signs, Site Safety, Unknown, Zoning)</td>
 </tr>
 <tr>
 <td>respondentname</td>
 <td>text</td>
 <td>Name of the person or entity that the violation was issued to and who is responsible for any penalties</td>
 </tr>
 <tr>
 <td>respondenthousenumber</td>
 <td>text</td>
 <td>House number for the mailing address for the <code>respondentname</code></td>
 </tr>
 <tr>
 <td>respondentstreet</td>
 <td>text</td>
 <td>Street name for the mailing address for the <code>respondentname</code></td>
 </tr>
 <tr>
 <td>respondentcity</td>
 <td>text</td>
 <td>City for the mailing address for the <code>respondentname</code></td>
 </tr>
 <tr>
 <td>respondentzip</td>
 <td>char(5)</td>
 <td>Zip Code for the mailing address for the <code>respondentname</code></td>
 </tr>
 <tr>
 <td>violationdescription</td>
 <td>text</td>
 <td>Comments from the ECB inspector who issued the violation</td>
 </tr>
 <tr>
 <td>penalityimposed</td>
 <td>numeric</td>
 <td>Dollar amount of the penalty imposed by OATH after adjudication</td>
 </tr>
 <tr>
 <td>amountpaid</td>
 <td>numeric</td>
 <td>Dollar amount that was paid toward the penalty</td>
 </tr>
 <tr>
 <td>balancedue</td>
 <td>numeric</td>
 <td>Dollar amount that is left to be paid toward the penalty</td>
 </tr>
 <tr>
 <td>infractioncode1</td>
 <td>text</td>
 <td>The 3-digit code for the first infraction on the violation (Get a <a href="http://www1.nyc.gov/assets/buildings/excel/penalty_schedule_with_codes.xlsx">complete list</a> of codes and their descriptions)</td>
 </tr>
 <tr>
 <td>sectionlawdescription1</td>
 <td>text</td>
 <td>The section of the applicable law for this violation</td>
 </tr>
 <tr>
 <td>infractioncode2</td>
 <td>text</td>
 <td>The 3-digit code for the next infraction on the violation</td>
 </tr>
 <tr>
 <td>sectionlawdescription2</td>
 <td>text</td>
 <td>The section of the applicable law for this violation</td>
 </tr>
 <tr>
 <td>infractioncode3</td>
 <td>text</td>
 <td>The 3-digit code for the next infraction on the violation</td>
 </tr>
 <tr>
 <td>sectionlawdescription3</td>
 <td>text</td>
 <td>The section of the applicable law for this violation</td>
 </tr>
 <tr>
 <td>infractioncode4</td>
 <td>text</td>
 <td>The 3-digit code for the next infraction on the violation</td>
 </tr>
 <tr>
 <td>sectionlawdescription4</td>
 <td>text</td>
 <td>The section of the applicable law for this violation</td>
 </tr>
 <tr>
 <td>infractioncode5</td>
 <td>text</td>
 <td>The 3-digit code for the next infraction on the violation</td>
 </tr>
 <tr>
 <td>sectionlawdescription5</td>
 <td>text</td>
 <td>The section of the applicable law for this violation</td>
 </tr>
 <tr>
 <td>infractioncode6</td>
 <td>text</td>
 <td>The 3-digit code for the next infraction on the violation</td>
 </tr>
 <tr>
 <td>sectionlawdescription6</td>
 <td>text</td>
 <td>The section of the applicable law for this violation</td>
 </tr>
 <tr>
 <td>infractioncode7</td>
 <td>text</td>
 <td>The 3-digit code for the next infraction on the violation</td>
 </tr>
 <tr>
 <td>sectionlawdescription7</td>
 <td>text</td>
 <td>The section of the applicable law for this violation</td>
 </tr>
 <tr>
 <td>infractioncode8</td>
 <td>text</td>
 <td>The 3-digit code for the next infraction on the violation</td>
 </tr>
 <tr>
 <td>sectionlawdescription8</td>
 <td>text</td>
 <td>The section of the applicable law for this violation</td>
 </tr>
 <tr>
 <td>infractioncode9</td>
 <td>text</td>
 <td>The 3-digit code for the next infraction on the violation</td>
 </tr>
 <tr>
 <td>sectionlawdescription9</td>
 <td>text</td>
 <td>The section of the applicable law for this violation</td>
 </tr>
 <tr>
 <td>infractioncode10</td>
 <td>text</td>
 <td>The 3-digit code for the next infraction on the violation</td>
 </tr>
 <tr>
 <td>sectionlawdescription10</td>
 <td>text</td>
 <td>The section of the applicable law for this violation</td>
 </tr>
 <tr>
 <td>aggravatedlevel</td>
 <td>text</td>
 <td>This indicates if the <code>respondentname</code> has a pattern of ECB violations or that there was a fatality, serious injury or risk thereof at the place of occurrence</td>
 </tr>
 <tr>
 <td>hearingstatus</td>
 <td>text</td>
 <td>Status of the hearing</td>
 </tr>
 <tr>
 <td>certificationstatus</td>
 <td>text</td>
 <td>Indicates whether respondent/owner has certified the violation as corrected with DOB</td>
 </tr>
 </tbody></table>
</details>

## Tables

This dataset has the following tables:

* `ecb_violations` is the only table in this dataset.

## Example queries

Following are some useful SQL queries related to the dataset.

### Get all violations for illegal residential conversions

The `ecb_violations` table has a number of column that contain the section of the law that is in violation. You can search in these columns for specific types of violations. In this example we look in all the columns for NYC Law 28-210.1 to find illegal residential conversions. 

To do this search we use the [`~` operator](https://www.postgresql.org/docs/current/functions-matching.html#FUNCTIONS-POSIX-REGEXP) and a _regular expression_ pattern for the law secion code. These lines essentially say does this column contain this pattern, and we've connected them with `OR`, so if it appears in any of the columns we'll get that record in our result. 

The pattern we use is `(^|\D)28-210\.1(\D|$)` and this means: does "28-210.1" appear in the column where it is either at the begining of the field (`^`) or is preceded by a non-number character (`\D`), and is followed by a non-number character of the end of the field (`$`).

```sql
SELECT *
FROM ecb_violations
WHERE
  ( -- NYC Law 28-210.1 Illegal residential conversions.
    sectionlawdescription1  ~ '(^|\D)28-210\.1(\D|$)' OR
    sectionlawdescription2  ~ '(^|\D)28-210\.1(\D|$)' OR
    sectionlawdescription3  ~ '(^|\D)28-210\.1(\D|$)' OR
    sectionlawdescription4  ~ '(^|\D)28-210\.1(\D|$)' OR
    sectionlawdescription5  ~ '(^|\D)28-210\.1(\D|$)' OR
    sectionlawdescription6  ~ '(^|\D)28-210\.1(\D|$)' OR
    sectionlawdescription7  ~ '(^|\D)28-210\.1(\D|$)' OR
    sectionlawdescription8  ~ '(^|\D)28-210\.1(\D|$)' OR
    sectionlawdescription9  ~ '(^|\D)28-210\.1(\D|$)' OR
    sectionlawdescription10 ~ '(^|\D)28-210\.1(\D|$)'
  )
```

### Get information about OATH hearings associated with a violation

In `ecb_violations` each violation is uniquly identified by `ecbviolationnumber`, and this number can be used to check the status of the violation in the <a href="https://github.com/nycdb/nycdb/wiki/Dataset:-OATH-Hearings">OATH Hearings</a> dataset, where the same field is called `ticketnumber`. 

Unfortuntately, right now the format of these two columns is not the same so you can to slightly alter the formatting of `ecbviolationnumber` for the join to work.

```sql
SELECT 
  ecb.*,
  oath.*
FROM ecb_violations AS ecb
LEFT JOIN oath_hearings AS oath
  ON lpad(ecb.ecbviolationnumber, 10, '0') = oath.ticketnumber
```

