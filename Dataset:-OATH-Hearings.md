# oath_hearings

The `oath_hearings` dataset can be added to NYCDB by running:

```
nycdb --download oath_hearings
nycdb --load oath_hearings
```
## Provenance

The dataset comes from the NYC open data portal's [OATH Hearings Division Case Status](https://data.cityofnewyork.us/City-Government/OATH-Hearings-Division-Case-Status/jz4z-kudi) dataset.

> The OATH Hearings Division Case Status dataset contains information about alleged public safety and quality of life violations that are filed and adjudicated through the City’s administrative law court, the NYC Office of Administrative Trials and Hearings (OATH) and provides information about the infraction charged, decision outcome, payments, amounts and fees relating to the case. The summonses listed in this dataset are issued and filed at the OATH Hearings Division by City enforcement agencies.

OATH hearings from this dataset can also be connected to records in the [ECB Violations](https://github.com/nycdb/nycdb/wiki/Dataset:-ECB-Violations) dataset to get additional information about the violation. For more details on how to do this, see [this example query](https://github.com/nycdb/nycdb/wiki/Dataset:-ECB-Violations#get-information-about-oath-hearings-associated-with-a-violation).

## Data dictionary

You can download the [data dictionary XLSX](https://data.cityofnewyork.us/api/views/jz4z-kudi/files/ed3dd790-fe03-4957-90fc-411a2193a506?download=true&filename=OATH_Hearings_Division_Case_Status_Data_Dictionary_Final.xlsx). 

<details>
 <summary>Click to Expand the Data Dictionary</summary>
 <table class="table table-bordered table-hover table-condensed">
 <thead><tr><th title="Field #1">column_name</th>
 <th title="Field #2">data_type</th>
 <th title="Field #3">description</th>
 </tr></thead>
 <tbody><tr>
 <td>ticketnumber</td>
 <td>text</td>
 <td>A unique identifier for the summons (This number can be used to find the asociated violation record in the <a href="https://github.com/nycdb/nycdb/wiki/Dataset:-ECB-Violations">ECB Violations</a> dataset, where the same field is called <code>ecbviolationnumber</code>)</td>
 </tr>
 <tr>
 <td>violationdate</td>
 <td>date</td>
 <td>The date on which the alleged violation indicated on the summons occurred</td>
 </tr>
 <tr>
 <td>violationtime</td>
 <td>time without time zone</td>
 <td>The time of day at which the alleged violation indicated on the summons occurred</td>
 </tr>
 <tr>
 <td>issuingagency</td>
 <td>text</td>
 <td>A governmental agency authorized to issue summonses for violations of City rules and regulations</td>
 </tr>
 <tr>
 <td>respondentfirstname</td>
 <td>text</td>
 <td>The first name of the person or company name to whom or which the summons was issued</td>
 </tr>
 <tr>
 <td>respondentlastname</td>
 <td>text</td>
 <td>The last name of the person to whom the summons was issued</td>
 </tr>
 <tr>
 <td>balancedue</td>
 <td>numeric</td>
 <td>The balance of the monetary penalty owed by the respondent </td>
 </tr>
 <tr>
 <td>violationlocationborough</td>
 <td>text</td>
 <td>One of the five boroughs of New York City (Brooklyn, Bronx, Manhattan, Queens and Staten Island) in which the alleged violation occurred</td>
 </tr>
 <tr>
 <td>violationlocationblockno</td>
 <td>integer</td>
 <td>The block number of the location where the alleged violation occurred</td>
 </tr>
 <tr>
 <td>violationlocationlotno</td>
 <td>integer</td>
 <td>The lot number of the location where the alleged violation occurred</td>
 </tr>
 <tr>
 <td>violationlocationhouse</td>
 <td>text</td>
 <td>The number of the house, building or structure where the alleged violation occurred</td>
 </tr>
 <tr>
 <td>violationlocationstreetname</td>
 <td>text</td>
 <td>The name of the street on which the alleged violation occurred</td>
 </tr>
 <tr>
 <td>violationlocationfloor</td>
 <td>text</td>
 <td>The floor of the house, building or structure where the alleged violation occurrred</td>
 </tr>
 <tr>
 <td>violationlocationcity</td>
 <td>text</td>
 <td>Name of the City, town or community where the alleged violation occurred</td>
 </tr>
 <tr>
 <td>violationlocationzipcode</td>
 <td>char(5)</td>
 <td>The zip code of the address where the alleged violation occurred</td>
 </tr>
 <tr>
 <td>violationlocationstatename</td>
 <td>text</td>
 <td>The State in which the alleged violation occurred</td>
 </tr>
 <tr>
 <td>respondentaddressborough</td>
 <td>text</td>
 <td>The borough in which the respondent lives or is located</td>
 </tr>
 <tr>
 <td>respondentaddresshouse</td>
 <td>text</td>
 <td>The house number of the address at which the respondent lives or is located</td>
 </tr>
 <tr>
 <td>respondentaddressstreetname</td>
 <td>text</td>
 <td>The name of the street on which the respondent lives or is located</td>
 </tr>
 <tr>
 <td>respondentaddresscity</td>
 <td>text</td>
 <td>The city in which the respondent lives or is located</td>
 </tr>
 <tr>
 <td>respondentaddresszipcode</td>
 <td>char(5)</td>
 <td>The zip code of the address where the respondent lives or is located</td>
 </tr>
 <tr>
 <td>respondentaddressstatename</td>
 <td>text</td>
 <td>The State in which the respondent lives or is located</td>
 </tr>
 <tr>
 <td>hearingstatus</td>
 <td>text</td>
 <td>Hearing status </td>
 </tr>
 <tr>
 <td>hearingresult</td>
 <td>text</td>
 <td>Outcome or result of the hearing</td>
 </tr>
 <tr>
 <td>scheduledhearinglocation</td>
 <td>text</td>
 <td>The location or address at which the hearing will occur</td>
 </tr>
 <tr>
 <td>hearingdate</td>
 <td>date</td>
 <td>The date on which the hearing will occur</td>
 </tr>
 <tr>
 <td>hearingtime</td>
 <td>time without time zone</td>
 <td>The time at which the hearing will occur</td>
 </tr>
 <tr>
 <td>decisionlocationborough</td>
 <td>text</td>
 <td>The borough in which the decision was rendered</td>
 </tr>
 <tr>
 <td>decisiondate</td>
 <td>date</td>
 <td>The date on which the decision was rendered</td>
 </tr>
 <tr>
 <td>totalviolationamount</td>
 <td>numeric</td>
 <td>The monetary amount associated with the violation</td>
 </tr>
 <tr>
 <td>violationdetails</td>
 <td>text</td>
 <td>Violation details include: section/rule of law, OATH code, penalty amount and idenfifying information of the employee of the enforcement agency</td>
 </tr>
 <tr>
 <td>datejudgmentdocketed</td>
 <td>date</td>
 <td>The date on which the judgment was docketed</td>
 </tr>
 <tr>
 <td>respondentaddressorfacilitynumberforfdnyanddobtickets</td>
 <td>text</td>
 <td>The address of the respondent</td>
 </tr>
 <tr>
 <td>penaltyimposed</td>
 <td>numeric</td>
 <td>The actual penalty the respondent is required to pay</td>
 </tr>
 <tr>
 <td>paidamount</td>
 <td>numeric</td>
 <td>The total amount paid by the respondent</td>
 </tr>
 <tr>
 <td>additionalpenaltiesorlatefees</td>
 <td>numeric</td>
 <td>Monetary penalties which are levied in addition to the original penalty amount and which may include a fee for payments made after the payment due date.</td>
 </tr>
 <tr>
 <td>compliancestatus</td>
 <td>text</td>
 <td>Indicates whether the respondent has taken measures to address the summons </td>
 </tr>
 <tr>
 <td>violationdescription</td>
 <td>text</td>
 <td>Premises where the violation allegedly occurred</td>
 </tr>
 <tr>
 <td>charge1code</td>
 <td>text</td>
 <td>The OATH Code for the first charge noted</td>
 </tr>
 <tr>
 <td>charge1codesection</td>
 <td>text</td>
 <td>The law or City regulations for the first charge noted</td>
 </tr>
 <tr>
 <td>charge1codedescription</td>
 <td>text</td>
 <td>A short categorical description for the first charge noted</td>
 </tr>
 <tr>
 <td>charge1infractionamount</td>
 <td>numeric</td>
 <td>The monetary amount associated with the first charge noted</td>
 </tr>
 <tr>
 <td>charge2code</td>
 <td>text</td>
 <td>The OATH Code for the second charge noted</td>
 </tr>
 <tr>
 <td>charge2codesection</td>
 <td>text</td>
 <td>The law or City regulations for the second charge noted</td>
 </tr>
 <tr>
 <td>charge2codedescription</td>
 <td>text</td>
 <td>A short categorical description for the second charge noted</td>
 </tr>
 <tr>
 <td>charge2infractionamount</td>
 <td>numeric</td>
 <td>The monetary amount associated with the second charge noted</td>
 </tr>
 <tr>
 <td>charge3code</td>
 <td>text</td>
 <td>The OATH Code for the third charge noted</td>
 </tr>
 <tr>
 <td>charge3codesection</td>
 <td>text</td>
 <td>The law or City regulations for the third charge noted</td>
 </tr>
 <tr>
 <td>charge3codedescription</td>
 <td>text</td>
 <td>A short categorical description for the third charge noted</td>
 </tr>
 <tr>
 <td>charge3infractionamount</td>
 <td>numeric</td>
 <td>The monetary amount associated with the third charge noted</td>
 </tr>
 <tr>
 <td>charge4code</td>
 <td>text</td>
 <td>The OATH Code for the fourth charge noted</td>
 </tr>
 <tr>
 <td>charge4codesection</td>
 <td>text</td>
 <td>The law or City regulations for the fourth charge noted</td>
 </tr>
 <tr>
 <td>charge4codedescription</td>
 <td>text</td>
 <td>A short categorical description for the fourth charge noted</td>
 </tr>
 <tr>
 <td>charge4infractionamount</td>
 <td>numeric</td>
 <td>The monetary amount associated with the fourth charge noted</td>
 </tr>
 <tr>
 <td>charge5code</td>
 <td>text</td>
 <td>The OATH Code for the fifth charge noted</td>
 </tr>
 <tr>
 <td>charge5codesection</td>
 <td>text</td>
 <td>The law or City regulations for the fifth charge noted</td>
 </tr>
 <tr>
 <td>charge5codedescription</td>
 <td>text</td>
 <td>A short categorical description for the fifth charge noted</td>
 </tr>
 <tr>
 <td>charge5infractionamount</td>
 <td>numeric</td>
 <td>The monetary amount associated with the fifth charge noted</td>
 </tr>
 <tr>
 <td>charge6code</td>
 <td>text</td>
 <td>The OATH Code for the sixth charge noted</td>
 </tr>
 <tr>
 <td>charge6codesection</td>
 <td>text</td>
 <td>The law or City regulations for the sixth charge noted</td>
 </tr>
 <tr>
 <td>charge6codedescription</td>
 <td>text</td>
 <td>A short categorical description for the sixth charge noted</td>
 </tr>
 <tr>
 <td>charge6infractionamount</td>
 <td>numeric</td>
 <td>The monetary amount associated with the sixth charge noted</td>
 </tr>
 <tr>
 <td>charge7code</td>
 <td>text</td>
 <td>The OATH Code for the seventh charge noted</td>
 </tr>
 <tr>
 <td>charge7codesection</td>
 <td>text</td>
 <td>The law or City regulations for the seventh charge noted</td>
 </tr>
 <tr>
 <td>charge7codedescription</td>
 <td>text</td>
 <td>A short categorical description for the seventh charge noted</td>
 </tr>
 <tr>
 <td>charge7infractionamount</td>
 <td>numeric</td>
 <td>The monetary amount associated with the seventh charge noted</td>
 </tr>
 <tr>
 <td>charge8code</td>
 <td>text</td>
 <td>The OATH Code for the eighth charge noted</td>
 </tr>
 <tr>
 <td>charge8codesection</td>
 <td>text</td>
 <td>The law or City regulations for the eighth charge noted</td>
 </tr>
 <tr>
 <td>charge8codedescription</td>
 <td>text</td>
 <td>A short categorical description for the eighth charge noted</td>
 </tr>
 <tr>
 <td>charge8infractionamount</td>
 <td>numeric</td>
 <td>The monetary amount associated with the eighth charge noted</td>
 </tr>
 <tr>
 <td>charge9code</td>
 <td>text</td>
 <td>The OATH Code for the ninth charge noted</td>
 </tr>
 <tr>
 <td>charge9codesection</td>
 <td>text</td>
 <td>The law or City regulations for the ninth charge noted</td>
 </tr>
 <tr>
 <td>charge9codedescription</td>
 <td>text</td>
 <td>A short categorical description for the ninth charge noted</td>
 </tr>
 <tr>
 <td>charge9infractionamount</td>
 <td>numeric</td>
 <td>The monetary amount associated with the ninth charge noted</td>
 </tr>
 <tr>
 <td>charge10code</td>
 <td>text</td>
 <td>The OATH Code for the tenth charge noted</td>
 </tr>
 <tr>
 <td>charge10codesection</td>
 <td>text</td>
 <td>The law or City regulations for the tenth charge noted</td>
 </tr>
 <tr>
 <td>charge10codedescription</td>
 <td>text</td>
 <td>A short categorical description for the tenth charge noted</td>
 </tr>
 <tr>
 <td>charge10infractionamount</td>
 <td>numeric</td>
 <td>The monetary amount associated with the tenth charge noted</td>
 </tr>
 <tr>
 <td>bbl</td>
 <td>char(10)</td>
 <td>A combination of three numeric codes--a 1-digit borough number, a block number (up to 5 digits) and a lot number (up to 4 digits)--designated and modified by the Department of Finance (DOF). BBLs are used by various city agencies to identify real estate for taxes, zoning, construction, and other purposes</td>
 </tr>
 </tbody></table>
</details>

## Tables

This dataset has the following tables:

* `oath_hearings` is the only table in this dataset.

## Example queries

Following are some useful SQL queries related to the dataset.
