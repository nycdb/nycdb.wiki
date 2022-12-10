# hpd_violations

The `hpd_violations` dataset can be added to NYCDB by running:

```
nycdb --download hpd_violations
nycdb --load hpd_violations
```
## Provenance

The dataset comes from the NYC open data portal's [Housing Maintenance Code Violations](https://data.cityofnewyork.us/Housing-Development/Housing-Maintenance-Code-Violations/wvxf-dwi5) dataset.

> Pursuant to New York City’s Housing Maintenance Code, the Department of Housing Preservation and Development (HPD) issues violations against conditions in rental dwelling units that have been verified to violate the New York City using Maintenance Code (HMC) or the New York State Multiple Dwelling Law (MDL). Violations are issued when an inspection verifies that a violation of the HMC or MDL exists. It is closed when the violation is corrected, as observed/verified by HPD or as certified by the landlord.  
> The base data for this file is all violations open as of October 1, 2012. All violations issued since that date have been added to the file and the current status of the violation is provided. The file is updated daily with status changes and newly issued violations.

## Data dictionary

You can download the [data dictionary PDF](https://data.cityofnewyork.us/api/views/wvxf-dwi5/files/02c794c8-3013-49ea-9ab3-9e5998b061de?download=true&filename=HPD%20Violation%20Open%20Data%202017.pdf). 

<details>
 <summary>Click to Expand the <code>hpd_violations</code> Data Dictionary</summary>
 <table class="table table-bordered table-hover table-condensed">
 <thead><tr><th title="Field #1">column_name</th>
 <th title="Field #2">data_Type</th>
 <th title="Field #3">description</th>
 </tr></thead>
 <tbody><tr>
 <td>violationid</td>
 <td>integer</td>
 <td>Unique identifier of Violation</td>
 </tr>
 <tr>
 <td>buildingid</td>
 <td>integer</td>
 <td>Unique identifier of building</td>
 </tr>
 <tr>
 <td>registrationid</td>
 <td>integer</td>
 <td>Unique identifier of valid registration information</td>
 </tr>
 <tr>
 <td>boroid</td>
 <td>char(1)</td>
 <td>Borough code (1 = Manhattan, 2 = Bronx, 3 = Brooklyn, 4 = Queens, 5 = Staten Island)</td>
 </tr>
 <tr>
 <td>borough</td>
 <td>text</td>
 <td>Borough name</td>
 </tr>
 <tr>
 <td>housenumber</td>
 <td>text</td>
 <td>Violation house number</td>
 </tr>
 <tr>
 <td>lowhousenumber</td>
 <td>text</td>
 <td>Violation house number (lower number if range)</td>
 </tr>
 <tr>
 <td>highhousenumber</td>
 <td>text</td>
 <td>Violation house number (higher number if range)</td>
 </tr>
 <tr>
 <td>streetname</td>
 <td>text</td>
 <td>Violation street name</td>
 </tr>
 <tr>
 <td>streetcode</td>
 <td>text</td>
 <td>Violation street code</td>
 </tr>
 <tr>
 <td>postcode</td>
 <td>char(5)</td>
 <td>Violation zip code</td>
 </tr>
 <tr>
 <td>apartment</td>
 <td>text</td>
 <td>Apartment in violation, if applicable</td>
 </tr>
 <tr>
 <td>story</td>
 <td>text</td>
 <td>Floor of violation</td>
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
 <td>class</td>
 <td>char(1)</td>
 <td>Indicator of seriousness of the violations, where A is the least serious and C is the most serious. (A = "NON-HAZARDOUS", B = "HAZARDOUS", C = "IMMEDIATELY HAZARDOUS"). Class I violations are informational notices that do not have certification periods associated; they indicate something about the status of the property: that an Order is open against the property (example: <a href="https://github.com/nycdb/nycdb/wiki/Dataset:-HPD-Vacate-Orders">Order to Repair/Vacate Order</a>) or that a property is vacant or that a property is not validly registered</td>
 </tr>
 <tr>
 <td>inspectiondate</td>
 <td>date</td>
 <td>Date when the violation was observed</td>
 </tr>
 <tr>
 <td>approveddate</td>
 <td>date</td>
 <td>Date when the violation was approved</td>
 </tr>
 <tr>
 <td>originalcertifybydate</td>
 <td>date</td>
 <td>Original date by when the owner was to inform HPD that the violation as corrected</td>
 </tr>
 <tr>
 <td>originalcorrectbydate</td>
 <td>date</td>
 <td>Original date by when the owner was to correct the violation</td>
 </tr>
 <tr>
 <td>newcertifybydate</td>
 <td>date</td>
 <td>If a postponement is granted, a new certify by date is established</td>
 </tr>
 <tr>
 <td>newcorrectbydate</td>
 <td>date</td>
 <td>If a postponement is granted, a new correct by date is established</td>
 </tr>
 <tr>
 <td>certifieddate</td>
 <td>date</td>
 <td>Date when the violation was certified by the owner</td>
 </tr>
 <tr>
 <td>ordernumber</td>
 <td>text</td>
 <td>Reference to the abstract description of the violation condition which cites a specific section of the law which is in violation</td>
 </tr>
 <tr>
 <td>novid</td>
 <td>integer</td>
 <td>Unique identifier of the Notice of Violation sent to the owner</td>
 </tr>
 <tr>
 <td>novdescription</td>
 <td>text</td>
 <td>Description of the violation</td>
 </tr>
 <tr>
 <td>novissueddate</td>
 <td>date</td>
 <td>Date when the Notice of Violation was sent</td>
 </tr>
 <tr>
 <td>currentstatusid</td>
 <td>smallint</td>
 <td>Numeric value representing the violation status</td>
 </tr>
 <tr>
 <td>currentstatus</td>
 <td>text</td>
 <td>Current status of violation (For more information see definitions table below)</td>
 </tr>
 <tr>
 <td>currentstatusdate</td>
 <td>date</td>
 <td>Date when the current status when into effect</td>
 </tr>
 <tr>
 <td>novtype</td>
 <td>text</td>
 <td>Original / Reissued Notice of Violation. (More information on the <a href="https://www1.nyc.gov/site/hpd/owners/compliance-clear-violations.page">Reissuance process</a>)</td>
 </tr>
 <tr>
 <td>violationstatus</td>
 <td>text</td>
 <td>Status of Violation (Open, Close)</td>
 </tr>
 <tr>
 <td>latitude</td>
 <td>numeric</td>
 <td>The latitude of the property</td>
 </tr>
 <tr>
 <td>longitude</td>
 <td>numeric</td>
 <td>The longitude of the property</td>
 </tr>
 <tr>
 <td>communityboard</td>
 <td>text</td>
 <td>Unique number identifying a Community District/Board, which is a political geographical area within a borough of the City of NY</td>
 </tr>
 <tr>
 <td>councildistrict</td>
 <td>smallint</td>
 <td>The New York City Council District where the building is located</td>
 </tr>
 <tr>
 <td>censustract</td>
 <td>text</td>
 <td>The U.S. Census Tract where the building is located</td>
 </tr>
 <tr>
 <td>bin</td>
 <td>integer</td>
 <td>The Building Identification Number (BIN) associated with the provided entity location. It is formatted as a seven-digit numerical identifier, which is unique to each building in NYC. The first digit is the DCP borough code (1-5)</td>
 </tr>
 <tr>
 <td>bbl</td>
 <td>char(10)</td>
 <td>The Borough, Block, Lot (BBL) associated with the provided entity location. It is formatted as a ten-digit numerical identifier, which is unique to each parcel of real property in NYC. The first digit is DCP Borough code (1-5), the next 5 digits is the Block ID, and the last 4 is the Lot ID. Block and lot IDs are left-padded with zeros.</td>
 </tr>
 <tr>
 <td>nta</td>
 <td>text</td>
 <td>The name of the Neighborhood Tabulation Area (NTA) associated with the provided entity location. Neighborhood Tabulation Areas or NTAs, are aggregations of census tracts that are subsets of New York City's 55 Public Use Microdata Areas (PUMAs). Primarily due to these constraints, NTA boundaries and their associated names may not definitively represent neighborhoods. For more info, consult <a href="https://www1.nyc.gov/assets/planning/download/pdf/planning-level/nyc-population/census2010/ntas.pdf">this map</a> of all NTAs in NYC.</td>
 </tr>
 </tbody></table>
</details>

<br>

For more information on the meaning of the `currentstatus` column:

<details>
 <summary>Click to Expand the <code>currentstatus</code> definitions</summary>
 <table class="table table-bordered table-hover table-condensed">
 <thead><tr><th title="Field #1"><code>currentstatusid</code></th>
 <th title="Field #2"><code>currentstatus</code></th>
 <th title="Field #3"><code>violationstatus</code></th>
 <th title="Field #4">definition</th>
 </tr></thead>
 <tbody><tr>
 <td align="right">1</td>
 <td>VIOLATION OPEN</td>
 <td>OPEN</td>
 <td>The violation is active and still requires action from the owner or the violation has been properly certified and is pending the statutory period for reinspection or dismissal.</td>
 </tr>
 <tr>
 <td align="right">2</td>
 <td>NOV SENT OUT</td>
 <td>OPEN</td>
 <td>The Notice of Violation was sent to the registered owner or &quot;Owner of the Premises&quot;</td>
 </tr>
 <tr>
 <td align="right">3</td>
 <td>NOV CERTIFIED ON TIME</td>
 <td>OPEN</td>
 <td>The violation was certified as corrected by the Owner on time and properly.</td>
 </tr>
 <tr>
 <td align="right">4</td>
 <td>NOV CERTIFIED LATE</td>
 <td>OPEN</td>
 <td>The violation was certified as corrected by the Owner but was not submitted to HPD in a timely manner. Therefore, the certification was not acceptable.</td>
 </tr>
 <tr>
 <td align="right">6</td>
 <td>CERTIFICATION POSTPONMENT GRANTED</td>
 <td>OPEN</td>
 <td>The property owner applied to HPD to extend the correction date for the violation, and HPD granted the request. The new correction and certification date is in the columns <code>newcorrectbydate</code> and <code>newcertifybydate</code>.</td>
 </tr>
 <tr>
 <td align="right">7</td>
 <td>CERTIFICATION POSTPONMENT DENIED</td>
 <td>OPEN</td>
 <td>The property owner applied to HPD to extend the correction date for the violation, and HPD denied the request. The condition must be corrected by the original correction date.</td>
 </tr>
 <tr>
 <td align="right">8</td>
 <td>FALSE CERTIFICATION</td>
 <td>OPEN</td>
 <td>The violation was certified as corrected by the Owner on time and properly. A subsequent re-inspection of the condition by HPD found that condition had not been properly corrected. The violation is open and is subject to civil penalties for false certification.</td>
 </tr>
 <tr>
 <td align="right">9</td>
 <td>VIOLATION DISMISSED</td>
 <td>OPEN</td>
 <td> </td>
 </tr>
 <tr>
 <td align="right">10</td>
 <td>CIV14 MAILED</td>
 <td>OPEN</td>
 <td> </td>
 </tr>
 <tr>
 <td align="right">11</td>
 <td>VIOLATION WILL BE REINSPECTED</td>
 <td>OPEN</td>
 <td>HPD will be attempting to reinspect this violation.</td>
 </tr>
 <tr>
 <td align="right">19</td>
 <td>VIOLATION CLOSED</td>
 <td>CLOSED</td>
 <td>The violation has been closed.</td>
 </tr>
 <tr>
 <td align="right">20</td>
 <td>DEFECT LETTER ISSUED</td>
 <td>OPEN</td>
 <td>The violation condition was observed corrected by the Department. However, documentation required to close the violation has not yet been received and the violation remains open.</td>
 </tr>
 <tr>
 <td align="right">21</td>
 <td>NOT COMPLIED WITH</td>
 <td>OPEN</td>
 <td>A reinspection of the violation found that the condition still exists as of the status date.</td>
 </tr>
 <tr>
 <td align="right">22</td>
 <td>FIRST NO ACCESS TO RE- INSPECT VIOLATION</td>
 <td>OPEN</td>
 <td>HPD attempted to reinspect the violation but there was no access. The violation remains open.</td>
 </tr>
 <tr>
 <td align="right">23</td>
 <td>SECOND NO ACCESS TO RE-INSPECT VIOLATION</td>
 <td>OPEN</td>
 <td>HPD made a second attempt to reinspect the violation but there was no access. The violation remains open.</td>
 </tr>
 <tr>
 <td align="right">24</td>
 <td>VIOLATION REOPEN</td>
 <td>OPEN</td>
 <td>The violation was returned to open status from closed.</td>
 </tr>
 <tr>
 <td align="right">27</td>
 <td>INFO NOV SENT OUT</td>
 <td>OPEN</td>
 <td>Info NOVs are notice that an order has been issued by the Department. These orders do not have associated certification or correction dates and are used to serve notice upon current and future owners regarding open agency Orders.</td>
 </tr>
 <tr>
 <td align="right">28</td>
 <td>INVALID CERTIFICATION</td>
 <td>OPEN</td>
 <td>A certification has been submitted but was not acceptable due to a defect in the certification documentation.</td>
 </tr>
 <tr>
 <td align="right">36</td>
 <td>COMPLIED IN ACCESS AREA</td>
 <td>OPEN</td>
 <td>This status applies only to window guard violations. An inspection resulted in a finding that some window guards had been installed, but that there was no access to confirm installation in all windows.</td>
 </tr>
 <tr>
 <td align="right">47</td>
 <td>NOTICE OF ISSUANCE SENT TO TENANT</td>
 <td>OPEN</td>
 <td> </td>
 </tr>
 </tbody></table>
</details>

## Tables

This dataset has the following tables:

* `hpd_violations` is the only table in this dataset.

## Example queries

Following are some useful SQL queries related to the dataset.

### Get open violations for lack of heat during "heat season"

In the `hpd_violations` table the `novdescription` column contains all the detailed information about the nature of the violation. Where there is a lot of information in this column, is is structured as a long text field and so we need to search the text for particular patterns that indicate a type of issue. Luckily, the field will contain the particular section of the law (New York City using Maintenance Code (HMC) or the New York State Multiple Dwelling Law (MDL)) that is in violation, and we can use that to identify types of violations. For example, heat violations will have one of a few law sections cited: 27-2028, 27-2029, 27-30, 27-31, 27-32, 27-33. We can represent these sections as a _regular expression_ (`27-20(2[8-9]|3[0-3])`) and search the `novdescription` column for the pattern. 

Once we use the _regular expression_ pattern to identify heat violations, we can also filter to just those that are still open violations, and look only at violations issued within NYC's "heat season", when landlords are required to provide heat.

```sql
SELECT *
FROM hpd_violations
WHERE novdescription ~ '27-20(2[8-9]|3[0-3])' -- heat violations
  AND novissueddate between '2018-10-01' and '2019-05-31' -- "heat season"
  AND violationstatus = 'Open'
```
WIP- How often do hpd problems from complaints turn into violations? Trying to get the rate here, this query is still a work in progress - joining hpd_violations with hpd_complaints with hpd_complaints_problems here. Help is appreciated!

```sql
WITH pr AS(
    SELECT bbl, COUNT(problemid) as problems
    FROM hpd_complaint_problems as hcp
    INNER JOIN hpd_complaints as hc
    ON hcp.complaintid = hc.complaintid
    GROUP BY hc.bbl
    LIMIT 100
),

vi AS (
    SELECT bbl, COUNT(violationid) as violations
    FROM hpd_violations as v
    GROUP BY v.bbl
    LIMIT 100
)

SELECT pr.bbl,violations, problems, CAST(violations/problems AS FLOAT)AS violation_rate
FROM pr
INNER JOIN vi ON pr.bbl = vi.bbl;
```
### How many open violations involving “IMMEDIATELY HAZARDOUS” violations were issued since 2022 in a given community board?

```sql

​​SELECT communityboard, count(violationid) FROM hpd_violations
WHERE class = 'C' 
    AND novissueddate > '2021-12-31'
    AND violationstatus = 'Open'
GROUP BY communityboard
```