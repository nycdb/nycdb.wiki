# hpd_complaints

The `hpd_complaints` dataset can be added to NYCDB by running:

```
nycdb --download hpd_complaints
nycdb --load hpd_complaints
```
## Provenance

The dataset comes from the following datasets on NYC open data portal:
* [Housing Maintenance Code Complaints](https://data.cityofnewyork.us/Housing-Development/Housing-Maintenance-Code-Complaints/uwyv-629c)
	> Contains information about complaints.
* [Complaint Problems](https://data.cityofnewyork.us/Housing-Development/Complaint-Problems/a2nx-4u46)
	> Contains information about problems associated with complaints.

> The Department of Housing Preservation and Development (HPD) records complaints that are made by the public through the 311 Citizen Services Center, Code Enforcement Borough Offices or the internet for conditions which violate the New York City Housing Maintenance Code (HMC) or the New York State Multiple Dwelling Law (MDL). Each complaint is associated with one or more problems reported by the complainant. Problems are closed if a tenant verifies by phone that the condition was corrected or an inspection result is entered by an HPD inspector. A complaint is closed when all associated problems are closed.  
> The initial file will contain all complaints received since March 4, 2013. The information is updated monthly. Each new file will contain the information about complaints that were opened or closed during the month covere

## Data dictionary

You can download the [data dictionary PDF](https://data.cityofnewyork.us/api/views/uwyv-629c/files/6d8919d1-2b80-4ec0-8640-d6c55461ce44?download=true&filename=Complaint%20Data%20Dictionary.pdf) for both tables. 

<details>
 <summary>Click to Expand the <code>hpd_complaints</code> Data Dictionary</summary>
 <table class="table table-bordered table-hover table-condensed">
 <thead><tr><th title="Field #1">column_name</th>
 <th title="Field #2">data_type</th>
 <th title="Field #3">description</th>
 </tr></thead>
 <tbody><tr>
 <td>complaintid</td>
 <td>integer</td>
 <td>System generated unique identifier given to a complaint record</td>
 </tr>
 <tr>
 <td>buildingid</td>
 <td>integer</td>
 <td>Unique identifier given to a building record</td>
 </tr>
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
 <td>housenumber</td>
 <td>text</td>
 <td>Complaint house number</td>
 </tr>
 <tr>
 <td>streetname</td>
 <td>text</td>
 <td>Complaint street name</td>
 </tr>
 <tr>
 <td>zip</td>
 <td>text</td>
 <td>Complaint zip code</td>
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
 <td>apartment</td>
 <td>text</td>
 <td>Number of the unit or apartment in a building</td>
 </tr>
 <tr>
 <td>communityboard</td>
 <td>integer</td>
 <td>Unique number identifying a Community District/Board, which is a political geographical area within a borough of the City of NY</td>
 </tr>
 <tr>
 <td>receiveddate</td>
 <td>date</td>
 <td>Date when the complaint was received</td>
 </tr>
 <tr>
 <td>statusid</td>
 <td>integer</td>
 <td>Numeric value representing the complaint status (1 = Open, 2 = Close)</td>
 </tr>
 <tr>
 <td>status</td>
 <td>text</td>
 <td>Complaint status</td>
 </tr>
 <tr>
 <td>statusdate</td>
 <td>date</td>
 <td>Date when the problem status was updated</td>
 </tr>
 <tr>
 <td>bbl</td>
 <td>char(10)</td>
 <td>A combination of three numeric codes--a 1-digit borough number, a block number (up to 5 digits) and a lot number (up to 4 digits)--designated and modified by the Department of Finance (DOF). BBLs are used by various city agencies to identify real estate for taxes, zoning, construction, and other purposes.</td>
 </tr>
 </tbody></table>
</details>

<br>

<details>
 <summary>Click to Expand the <code>hpd_complaint_problems</code> Data Dictionary</summary>
 <table class="table table-bordered table-hover table-condensed">
 <thead><tr><th title="Field #1">column_name</th>
 <th title="Field #2">data_type</th>
 <th title="Field #3">description</th>
 </tr></thead>
 <tbody><tr>
 <td>problemid</td>
 <td>integer</td>
 <td>Unique identifier of this problem</td>
 </tr>
 <tr>
 <td>complaintid</td>
 <td>integer</td>
 <td>Unique identifier of the complaint this problem is associated with</td>
 </tr>
 <tr>
 <td>unittypeid</td>
 <td>smallint</td>
 <td>Numeric code indicating the general type of space where the problem was reported</td>
 </tr>
 <tr>
 <td>unittype</td>
 <td>text</td>
 <td>General type of space where the problem was reported (APARTMENT, BUILDING-WIDE, or PUBLIC AREA)</td>
 </tr>
 <tr>
 <td>spacetypeid</td>
 <td>smallint</td>
 <td>Numeric code indicating the specific type of space where the problem was reported</td>
 </tr>
 <tr>
 <td>spacetype</td>
 <td>text</td>
 <td>Specific type of space where the problem was reported (BATHROOM, BEDROOM, AIR SHAFT, etc.)</td>
 </tr>
 <tr>
 <td>typeid</td>
 <td>smallint</td>
 <td>Numeric code indicating the problem type</td>
 </tr>
 <tr>
 <td>type</td>
 <td>text</td>
 <td>Problem type (EMERGENCY, HAZARDOUS, NON EMERGENCY, IMMEDIATE EMERGENCY, or REFERRAL)</td>
 </tr>
 <tr>
 <td>majorcategoryid</td>
 <td>smallint</td>
 <td>Numeric code indicating the major category of the problem</td>
 </tr>
 <tr>
 <td>majorcategory</td>
 <td>text</td>
 <td>The major category of the problem (HEATING, APPLIANCE, PLUMBING, etc.)</td>
 </tr>
 <tr>
 <td>minorcategoryid</td>
 <td>smallint</td>
 <td>Numeric code indicating the minor category of the problem</td>
 </tr>
 <tr>
 <td>minorcategory</td>
 <td>text</td>
 <td>The minor category of the problem (AIR-CONDITIONER, REFRIGERATOR, WATER-LEAKS, etc.)</td>
 </tr>
 <tr>
 <td>codeid</td>
 <td>smallint</td>
 <td>Numeric code indicating the problem code</td>
 </tr>
 <tr>
 <td>code</td>
 <td>text</td>
 <td>The problem code (NO HOT WATER, DAMAGED OR MISSING, HEAT ON IN SUMMER, etc.)</td>
 </tr>
 <tr>
 <td>statusid</td>
 <td>integer</td>
 <td>Numeric value representing the complaint status (1 = Open, 2 = Close)</td>
 </tr>
 <tr>
 <td>status</td>
 <td>text</td>
 <td>Complaint status</td>
 </tr>
 <tr>
 <td>statusdate</td>
 <td>date</td>
 <td>Date when the problem status was updated</td>
 </tr>
 <tr>
 <td>statusdescription</td>
 <td>text</td>
 <td>Status description</td>
 </tr>
 </tbody></table>
</details>

## Tables

* `hpd_complaints` has the data from the Housing Maintenance Code Complaints dataset mentioned above.

* `hpd_complaint_problems` has the data from the Complaint Problems dataset mentioned above.

## Example queries

Following are some useful SQL queries related to the dataset.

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
