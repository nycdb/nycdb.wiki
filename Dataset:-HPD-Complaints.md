# hpd_complaints

The `hpd_complaints` dataset can be added to NYCDB by running:

```
nycdb --download hpd_complaints
nycdb --load hpd_complaints
```
## Provenance

The dataset comes from the following dataset on NYC open data portal:
* [Housing Maintenance Code Complaints and Problems](https://data.cityofnewyork.us/Housing-Development/Housing-Maintenance-Code-Complaints-and-Problems/ygpa-z7cr)

> The Department of Housing Preservation and Development (HPD) records complaints that are made by the public through the 311 Citizen Services Center, Code Enforcement Borough Offices or the internet for conditions which violate the New York City Housing Maintenance Code (HMC) or the New York State Multiple Dwelling Law (MDL). Each complaint is associated with one or more problems reported by the complainant. Problems are closed if a tenant verifies by phone that the condition was corrected or an inspection result is entered by an HPD inspector. A complaint is closed when all associated problems are closed.  

**Note:** This dataset previously contained two separate table; one for complaints and one for problems. For each complaint there are one or more associated problems. Since 2023 HPD now releases a single dataset with complaints and problems joined together. 

## Data dictionary

You can download the [data dictionary XLSX](https://data.cityofnewyork.us/api/views/ygpa-z7cr/files/fe5092e0-bf34-403b-90f5-8322d2c7dfcd?download=true&filename=Housing_Maintenance_Code_Complaints_and_Problems_Data_Dictionary.xlsx).

<details>
 <summary>Click to Expand the <code>hpd_complaints_and_problems</code> Data Dictionary</summary>
 <table class="table table-bordered table-hover table-condensed">
<thead><tr><th title="Field #1">Column Name</th>
<th title="Field #2">Data Type</th>
<th title="Field #3">Description</th>
<th title="Field #4">Expected Values</th>
</tr></thead>
<tbody><tr>
<td>ReceivedDate</td>
<td>date</td>
<td>Date when the complaint was received</td>
<td> </td>
</tr>
<tr>
<td>ProblemID</td>
<td>integer</td>
<td>Unique identifier of this problem. There can be multiple problems associated with a single complaint</td>
<td> </td>
</tr>
<tr>
<td>ComplaintID</td>
<td>integer</td>
<td>Unique identifier of the complaint this problem is associated with. For each complaint there are one or more problems. </td>
<td> </td>
</tr>
<tr>
<td>BuildingID</td>
<td>integer</td>
<td>Unique identifier given to a building record</td>
<td> </td>
</tr>
<tr>
<td>Borough</td>
<td>text</td>
<td>Complaint borough</td>
<td>Manhattan, Bronx, Brooklyn, Queens, Staten Island</td>
</tr>
<tr>
<td>HouseNumber</td>
<td>text</td>
<td>Complaint house number</td>
<td> </td>
</tr>
<tr>
<td>StreetName</td>
<td>text</td>
<td>Complaint street name</td>
<td> </td>
</tr>
<tr>
<td>PostCode</td>
<td>text</td>
<td>Complaint zip code</td>
<td> </td>
</tr>
<tr>
<td>Block</td>
<td>integer</td>
<td>Number assigned by the NYC Dept of Finance identifying the tax block the lot is on</td>
<td> </td>
</tr>
<tr>
<td>Lot</td>
<td>integer</td>
<td>Unique number assigned by the NYC Dept of Finance within a Block identifying a lot</td>
<td> </td>
</tr>
<tr>
<td>Apartment</td>
<td>text</td>
<td>Number of the unit or apartment in a building</td>
<td> </td>
</tr>
<tr>
<td>CommunityBoard</td>
<td>integer</td>
<td>Unique number identifying a Community District/Board, which is a political geographical area within a borough of the City of NY</td>
<td>1-18</td>
</tr>
<tr>
<td>UnitType</td>
<td>text</td>
<td>Type of space where the problem was reported </td>
<td>Apartment, Building, Building-Wide, Public area</td>
</tr>
<tr>
<td>SpaceType</td>
<td>text</td>
<td>Type of space where the problem was reported</td>
<td> </td>
</tr>
<tr>
<td>Type</td>
<td>text</td>
<td>Code indicating the problem type</td>
<td>Emergency, Hazardous, Immediate Emergency, Non emergency</td>
</tr>
<tr>
<td>MajorCategory</td>
<td>text</td>
<td>The major category of the problem</td>
<td> </td>
</tr>
<tr>
<td>MinorCategory</td>
<td>text</td>
<td>The minor category of the problem</td>
<td> </td>
</tr>
<tr>
<td>ProblemCode</td>
<td>text</td>
<td>The problem code</td>
<td> </td>
</tr>
<tr>
<td>ComplaintStatus</td>
<td>text</td>
<td>The status of the complaint</td>
<td>Close, Open</td>
</tr>
<tr>
<td>ComplaintStatusDate</td>
<td>date</td>
<td>Date when the complaint status was updated</td>
<td> </td>
</tr>
<tr>
<td>ProblemStatus</td>
<td>text</td>
<td>The status of the problem</td>
<td>Close, Open</td>
</tr>
<tr>
<td>ProblemStatusDate</td>
<td>date</td>
<td>Date when the problem status was updated</td>
<td> </td>
</tr>
<tr>
<td>StatusDescription</td>
<td>text</td>
<td>Status description</td>
<td> </td>
</tr>
<tr>
<td>ProblemDuplicateFlag</td>
<td>boolean</td>
<td>Dupliate complaint Indicator </td>
<td>N, Y</td>
</tr>
<tr>
<td>ComplaintAnonymousFlag</td>
<td>boolean</td>
<td>Anonymous complaint Indicator </td>
<td>N, Y</td>
</tr>
<tr>
<td>UniqueKey</td>
<td>text</td>
<td>Unique identifier of a Service Request (SR) in the open data set. Links to the to the open dataset &#39;311 Service Requests from 2010 to Present&#39;</td>
<td> </td>
</tr>
<tr>
<td>Latitude</td>
<td>numeric</td>
<td> </td>
<td> </td>
</tr>
<tr>
<td>Longitude</td>
<td>numeric</td>
<td> </td>
<td> </td>
</tr>
<tr>
<td>CouncilDistrict</td>
<td>char(2)</td>
<td> </td>
<td> </td>
</tr>
<tr>
<td>CensusTract</td>
<td>text</td>
<td> </td>
<td> </td>
</tr>
<tr>
<td>Bin</td>
<td>char(7)</td>
<td>Building Identification Number, assigned by City Planning, for the address of the building identified in the complaint. <a href="https://github.com/nycdb/nycdb/wiki/Glossary#building-identification-number-bin">Read more about BIN</a></td>
<td> </td>
</tr>
<tr>
<td>BBL</td>
<td>char(10)</td>
<td>A combination of three numeric codes--a 1-digit borough number, a block number (up to 5 digits) and a lot number (up to 4 digits)--designated and modified by the Department of Finance (DOF). BBLs are used by various city agencies to identify real estate for taxes, zoning, construction, and other purposes. <a href="https://github.com/nycdb/nycdb/wiki/Glossary#borough-block-lot-bbl">Read more about BBL</a></td>
<td> </td>
</tr>
<tr>
<td>NTA</td>
<td>text</td>
<td>Neighborhood Tabulation Area. <a href="https://github.com/nycdb/nycdb/wiki/Glossary#neighborhood-tabulation-area-nta">Read more about NTAs</a></td>
<td> </td>
</tr>
</tbody></table>
</details>


## Tables

* `hpd_complaints_and_problems` is the only table in this dataset.

## Example queries

Following are some useful SQL queries related to the dataset.


<details>
 <summary>Archived queries from before separate problems and complaints tables were combined</summary>

### Get properties with most building-wide heat complaints

The `hpd_complaints` table has the location information for complaints, and the `hpd_complaint_problems` table has information about the nature of the problems. Therefore, to get information about the number of complaints for a specific problem for each property we need to join the two tables in this dataset.

First we can start with `hpd_complaint_problems` and filter to just the problem records that we are interested in: building-wide lack of heat during NYC's "heat season" when it is mandatory for landlords to provide heat. Since there can be multiple problem records associated with each complaint, we want to make sure we only keep one row for each complaint. We can save the results of this in a temporary table using `WITH`, then in another query where we can join to the `hpd_complaints`.

Now that we have identified the `complaintid` for all the problems we are interested in, we can join our temporary `no_heat_problems` table with the main `hpd_complaints`, and then count up the number of complaints fitting our criteria for each property (`bbl`) and display them in descending order.

```sql
WITH no_heat_problems AS (
  SELECT DISTINCT complaintid -- only one for each complaint
  FROM hpd_complaint_problems
  WHERE code ~ 'NO HEAT' -- description of the problem contains the phrase "NO HEAT"
    AND statusdate between '2018-10-01' and '2019-05-31' -- "heat season"
    AND (unittype = 'BUILDING-WIDE' OR minorcategory = 'ENTIRE BUILDING') -- these do not always agree
)
SELECT 
  c.bbl, 
  count(*) AS no_heat_complaints
FROM hpd_complaints AS c
INNER JOIN no_heat_problems AS p
  USING(complaintid)
GROUP BY c.bbl
ORDER BY no_heat_complaints desc;
```
</details>