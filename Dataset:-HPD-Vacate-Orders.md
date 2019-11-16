# hpd_vacateorders

The `hpd_vacateorders` dataset can be added to NYCDB by running:

```
nycdb --download hpd_vacateorders
nycdb --load hpd_vacateorders
```
## Provenance

The dataset comes from the NYC open data portal's [Order to Repair/Vacate Orders](https://data.cityofnewyork.us/Housing-Development/Order-to-Repair-Vacate-Orders/tb8q-a3ar) dataset.

> This dataset provides information about HPD Order to Repair/Vacate Orders issued since January 1 2017. HPD issues an Order to Repair/Vacate Order when a property is uninhabitable (either in part or as a whole) due to physical conditions, including lack of essential services, lack of appropriate egress, fire damage, illegal occupancy or other serious maintenance conditions. Orders are posted at the building in addition to being mailed to the registered property owner and filed with the County Clerk’s Office. The conditions to be corrected and apartments affected by the Order are listed on the Order.

## Data dictionary

You can download the [data dictionary XLSX](https://data.cityofnewyork.us/api/views/tb8q-a3ar/files/2e061fab-f169-4009-9d16-53cd99e5dcf0?download=true&filename=HPD_Vacate_Orders_Data_Dictionary.xlsx). 

<details>
 <summary>Click to Expand the Data Dictionary</summary>
 <table class="table table-bordered table-hover table-condensed">
	<thead><tr><th title="Field #1">column_name</th>
	<th title="Field #2">data_type</th>
	<th title="Field #3">description</th>
	</tr></thead>
	<tbody><tr>
	<td>buildingid</td>
	<td>integer</td>
	<td>The Building ID is a unique numeric identifier assigned to each building by HPD.</td>
	</tr>
	<tr>
	<td>registrationid</td>
	<td>integer</td>
	<td>The Registration ID is a number assigned to residential buildings as per the Housing Maintenance Code. All multiple dwellings (3 units or more) are required to have a registration number (the first digit of the number is the borough in which the building is located). Private dwellings are assigned a registration # if they are required to register. This number uniquely identifies all buildings except New York City Housing Authority (NYCHA) buildings (which are not required to register with HPD) and Garden Apartment Complexes (the same registration number may reference multiple structures).</td>
	</tr>
	<tr>
	<td>borough</td>
	<td>text</td>
	<td>The the abbreviated name of the borough where the building is located</td>
	</tr>
	<tr>
	<td>number</td>
	<td>text</td>
	<td>The House Number is the street number in the building&#39;s address. E.g., the house number is &#39;100&#39; in &#39;100 Gold Street.&#39;</td>
	</tr>
	<tr>
	<td>street</td>
	<td>text</td>
	<td>The Street Name is the name of the street in the building&#39;s address. E.g., the street name is &#39;Gold Street&#39; in &#39;100 Gold Street.&#39;</td>
	</tr>
	<tr>
	<td>vacateordernumber</td>
	<td>integer</td>
	<td>Unique number to identify each Vacate Order.</td>
	</tr>
	<tr>
	<td>primaryvacatereason</td>
	<td>text</td>
	<td>Primary reason the unit/building is vacated.</td>
	</tr>
	<tr>
	<td>vacatetype</td>
	<td>text</td>
	<td>Area affected by the vacate. Valid values are F (Entire Building) and P (Partial)</td>
	</tr>
	<tr>
	<td>vacateeffectivedate</td>
	<td>date</td>
	<td>The date the Order to Repair/Vacate Order was made effective.</td>
	</tr>
	<tr>
	<td>rescinddate</td>
	<td>date</td>
	<td>The date the Order to Repair/Vacate Order was rescinded.</td>
	</tr>
	<tr>
	<td>numberofvacatedunits</td>
	<td>integer</td>
	<td>Number of units vacated.</td>
	</tr>
	<tr>
	<td>postcode</td>
	<td>text</td>
	<td>Zip Code of the building&#39;s location.</td>
	</tr>
	<tr>
	<td>latitude</td>
	<td>numeric</td>
	<td>Latitude of the building&#39;s location.</td>
	</tr>
	<tr>
	<td>longitude</td>
	<td>numeric</td>
	<td>Longitude of the building&#39;s location.</td>
	</tr>
	<tr>
	<td>communityboard</td>
	<td>integer</td>
	<td>The New York City Community District where the building is located</td>
	</tr>
	<tr>
	<td>councildistrict</td>
	<td>integer</td>
	<td>The New York City Council District where the building is located</td>
	</tr>
	<tr>
	<td>censustract</td>
	<td>text</td>
	<td>The U.S. Census Tract where the building is located</td>
	</tr>
	<tr>
	<td>bin</td>
	<td>char(7)</td>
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

## Tables

This dataset has the following tables:

* `hpd_vacateorders` is the only table in this dataset.

## Example queries

Following are some useful SQL queries related to the dataset.

### Obtaining all active vacate orders for Illegal Occupancy in the year-to-date

```sql
SELECT * 
FROM hpd_vacateorders
WHERE 
  rescinddate IS NULL AND # has not been rescinded
  primaryvacatereason = 'Illegal Occupancy' AND
  date_part('year', vacateeffectivedate) = date_part('year', CURRENT_DATE);
```
