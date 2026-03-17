# HPD Jurisdiction Buildings

The `HPD Jurisdiction` dataset can be added to NYCDB by running:

```
> nycdb --download hpd_jurisdiction
> nycdb --load hpd_jurisdiction
> nycdb --verify hpd_jurisdiction
```

## Provenance

The dataset comes from the NYC Open Data portal:

* [Buildings subject to HPD Jurisdiction](https://data.cityofnewyork.us/Housing-Development/Buildings-Subject-to-HPD-Jurisdiction/kj4p-ruqc)


## Context

This dataset is published by the Department of Housing Preservation and Development (HPD). Buildings are included in this list if: 
* HPD has required the owner to register the building under the Housing Maintenance Code (HMC)
* HPD has initiated a litigation action under the HMC
* HPD has received a complaint for the building
* HPD has initiated a work order for the purposes of emergency repair, demolition, or the Alternative Enforcement Program (AEP) for the building
* HPD has added the property to the AEP program

The column that may be of interest that's specific to this dataset is `LegalClassA`, which is the number of apartments in a multiple dwelling and matches the `A units` cell on an HPD buildings page (see example [here](https://hpdonline.nyc.gov/hpdonline/building/1012801/overview)) and serves as a proxy to residential unit count. 

## Data dictionary

You can download the [data dictionary PDF](https://data.cityofnewyork.us/api/views/kj4p-ruqc/files/c8bfaa8d-0b3d-40c5-bf6c-ae4a133dc871?download=true&filename=HPD%20Building%20Open%20Data.pdf) for each table.

<details>
 <summary>Click to Expand the Data Dictionary</summary>
 <table class="table table-bordered table-hover table-condensed">
 <thead><tr><th title="Field #1">column_name</th>
 <th title="Field #2">data_type</th>
 <th title="Field #3">description</th>
 </tr></thead>
 <tbody>
 <tr>
 <td>BuildingID</td>
 <td>number</td>
 <td>Unique identifier of building</td>
 </tr>
 <tr>
 <td>BoroID</td>
 <td>number</td>
 <td>Unique number identifying a borough</td>
 </tr>
 <tr>
 <td>Boro</td>
 <td>text</td>
 <td>Boro code (1 = Manhattan, 2 = Bronx, 3 = Brooklyn, 4 = Queens, 5 = Staten Island)</td>
 </tr>
 <tr>
 <td>HouseNumber</td>
 <td>text</td>
 <td>Address information for the building</td>
 </tr>
 <tr>
 <td>LowHouseNumber</td>
 <td>text</td>
 <td>Address information for the building</td>
 </tr>
 <tr>
 <td>HighHouseNumber</td>
 <td>text</td>
 <td>Address information for the building</td>
 </tr>
 <tr>
 <td>StreetName</td>
 <td>text</td>
 <td>Address information for the building</td>
 </tr>
 <tr>
 <td>Zip</td>
 <td>text</td>
 <td>Address information for the building</td>
 </tr>
 <tr>
 <td>Block</td>
 <td>number</td>
 <td>Tax block for building</td>
 </tr>
 <tr>
 <td>Lot</td>
 <td>number</td>
 <td>Tax lot for building</td>
 </tr>
 <tr>
 <td>BIN</td>
 <td>number</td>
 <td>DCP Building Identification Number for building</td>
 </tr>
 <tr>
 <td>CommunityBoard</td>
 <td>number</td>
 <td>Unique number identifying a Community District/Board, which is a political geographical area within a borough of the City of NY</td>
 </tr>
 <tr>
 <td>CensusTract</td>
 <td>text</td>
 <td>Geographic area defined by the U.S. Census Bureau for the various decennial censuses</td>
 </tr>
 <tr>
 <td>ManagementProgram</td>
 <td>text</td>
 <td>Contains the current active management program which determines who is responsible for the management of this building</td>
 </tr>
 <tr>
 <td>DoBBuildingClassID</td>
 <td>number</td>
 <td>Unique number identifying DoB Building Class Code</td>
 </tr>
 <tr>
 <td>DoBBuildingClass</td>
 <td>text</td>
 <td>Stores DoB building classification codes as augmented by HPD for other than Multiple Dwellings (see DoBBuildingClass below)</td>
 </tr>
 <tr>
 <td>LegalStories</td>
 <td>number</td>
 <td>Number of legal stories in building</td>
 </tr>
 <tr>
 <td>LegalClassA</td>
 <td>number</td>
 <td>The number of apartments in a multiple dwelling</td>
 </tr>
 <tr>
 <td>LegalClassB</td>
 <td>number</td>
 <td>The number of rooms in a multiple dwelling without individual baths and kitchens</td>
 </tr>
 <tr>
 <td>RegistrationID</td>
 <td>number</td>
 <td>Multiple dwelling registration number, used by HPD in the master building file to identify a building</td>
 </tr>
 <tr>
 <td>LifeCycle</td>
 <td>text</td>
 <td>The stage in the building life cycle</td>
 </tr>
 <tr>
 <td>RecordStatusID</td>
 <td>number</td>
 <td>Unique number for record status</td>
 </tr>
 <tr>
 <td>RecordStatus</td>
 <td>text</td>
 <td>The numeric value of the status of this building code (1 = Active, 2 = Inactive, 3 = Pending)</td>
 </tr>
 </tbody></table>
</details>

## Tables

This dataset has the following tables:

* `hpd_jurisdiction` is the only table in this dataset