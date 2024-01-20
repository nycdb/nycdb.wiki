# DCP Housing Database

The `dcp_housingdb` dataset can be added to NYCDB by running:

```
> nycdb --download dcp_housingdb
> nycdb --load dcp_housingdb
```

## Provenance

The dataset comes from the NYC Department of City Planning:

* [DCP Housing Database](https://www.nyc.gov/site/planning/data-maps/open-data/dwn-housing-database.page#housingdevelopmentproject)
	> The NYC Department of City Planning’s (DCP) Housing Database contains all NYC Department of Buildings (DOB)-approved housing construction and demolition jobs filed or completed in NYC since January 1, 2010. It includes the three primary construction job types that add or remove residential units: new buildings, major alterations, and demolitions, and can be used to determine the change in legal housing units across time and space. Records in the Database are geocoded to the greatest level of precision possible, subject to numerous quality assurance and control checks, recoded for usability, and joined to other housing data sources relevant to city planners and analysts.

## Context
DOB Open Data are the primary source for the NYC Department of City Planning’s (DCP) Housing Database, and despite efforts DCP makes to correct errors, there are still unknown inaccuracies throughout the data. The data are administrative in nature, and most of the information associated with a record is provided by the applicant, and not necessarily verified by DCP.

## Data dictionary

You can download the [data dictionary XLSX](https://s-media.nyc.gov/agencies/dcp/assets/files/excel/data-tools/bytes/Housing_Database_Data_Dictionary.xlsx).

<details>
 <summary>Click to Expand the <code>dcp_housingdb</code> Data Dictionary</summary>
 <table class="table table-bordered table-hover table-condensed">
<thead><tr><th title="Field #1">Column Name</th>
<th title="Field #2">Column Description</th>
<th title="Field #3">Expected/Allowed Values</th>
<th title="Field #4">Field Limitations</th>
<th title="Field #5">Additional Notes</th>
</tr></thead>
<tbody><tr>
<td>Job_Number</td>
<td>The DOB job application number assigned when the applicant begins the application. This is the unique identifier for the application submitted to the Department of Buildings (DOB). It may contain several work types, and more work types may be added as the application review and the work continues. It is a 9-digit number where the first digit indicates the borough where the building is located.</td>
<td> </td>
<td>These values are mapped from the dob_jobapplications field jobnumber</td>
<td> </td>
</tr>
<tr>
<td>Job_Type</td>
<td>DOB&#39;s type category for the job application. More information is available here. The following types are included in this database:<br/><br/>New Building (NB): an application to build a new structure. “NB” cannot be selected if any existing building elements are to remain—for example a part of an old foundation, a portion of a façade that will be incorporated into the construction, etc.<br/><br/>Alteration Type I (A1): a major alteration that will change the use, egress, or occupancy of the building.<br/><br/>Demolition (DM): an application to fully or partially demolish an existing building. Note that many demolition permits are only for partial demolitions and for garages (these are also captured).</td>
<td> </td>
<td>Mapped from dob_jobapplications field jobtype as follows:<br/>A1 to Alteration<br/>DM to Demolition<br/>NB to New Building<br/>Administrative records are removed based on this field in combination with job_description.</td>
<td> </td>
</tr>
<tr>
<td>ResidFlag</td>
<td>This field is used to identify jobs in buildings containing residential uses. A value of &quot;residential&quot; indicates that the job affects residential units in some way through new construction, alteration, or demolition. Only those jobs with a value of &quot;residential&quot; are included in the housing database. Manual research was conducted at DCP to help ensure that all work on buildings with residences receive this flag, though some records may remain misclassified.</td>
<td> </td>
<td>This field is dependent on hotel_init, hotel_prop, otherb_init, otherb_prop, classa_init, and classa_prop.<br/>If any of the dependent fields are not NULL, then the job is flagged as being residential.<br/>Manual research adds/removes this flag as necessary</td>
<td> </td>
</tr>
<tr>
<td>NonresidFlag</td>
<td>This field is used to identify jobs in buildings containing non-residential uses. A value of &quot;non-residential&quot; indicates that the job affects some use type beyond residential, including commercial, industrial, or community facility uses. Mixed-use buildings will have values in both the Resid_Flag and Nonresid_Flag, since they contain both residential and nonresidential uses, but having flags in both of those columns does not necessarily mean that it is a mixed-use development since the flags do not distinguish between the initial and proposed uses in the building.</td>
<td> </td>
<td>This field is dependent on job_description, occ_initial, occ_proposed, and resid_flag.<br/>nonresid_flag is true if:<br/>job_description has one of these keywords OR<br/>occ_initial or occ_proposed are one of these categories. OR<br/>resid_flag IS NULL</td>
<td> </td>
</tr>
<tr>
<td>Job_Inactv*</td>
<td>This field is used to identify job applications that are likely inactive, either because the job is withdrawn, is a duplicate of another job, or the application has stalled for three or more years. Records flagged as inactive should be excluded in most analyses of incomplete jobs since they are extremely unlikely to ever reach completion. Note that this definition is probability based and therefore can not capture all permits that may eventually become inactive.</td>
<td>Inactive: Withdrawn: The job status is 9. Withdrawn<br/>Inactive: Stalled: A job has a status of Filed Application, Approved Application, OR Permitted for Construction AND date_lastupdt is 3 or more years before the vintage date.<br/>Inactive: Duplicate: A job with a status that is Filed Application, Approved Application, OR Permitted for Construction MATCHES with a job that has a status of either 4. Partially Completed Construction OR 5. Completed Construction ON the following fields:<br/> -classa_init (where units are NOT NULL) AND<br/> -classa_prop (where units are NOT NULL) AND<br/> -address AND<br/> -job_type AND<br/> -the date_lastupdt of the incomplete job is before the   date_lastupdt of the complete job.<br/>note: job_inactive can also get set to Inactive: Duplicate through manual research<br/>NULL: Not inactive</td>
<td> </td>
<td>*This field only appears in the HousingDB_post2010_inactive_included dataset</td>
</tr>
<tr>
<td>Job_Status</td>
<td>DCP recode of DOB&#39;s status label. This describes the status of the job at the date of the data vintage. For example, a job marked as &quot;3. Permitted&quot; was at that status as of June 30, 2020 if using version 20Q2 of the DCP Housing Database. More details on each DOB status is available here:<br/><br/>https://www1.nyc.gov/assets/buildings/pdf/bisjobstatus.pdf<br/><br/>Jobs typically move through status A through X over time as they reach certain approval milestones:<br/><br/>1. Filed: job application is at status A - G at the time of publication. Application submitted, but review is not yet in progress.<br/><br/>2. Plan Examination: application is at status H - P. Plan examination is in progress, but not yet approved.<br/><br/>3. Permitted: application is at status Q and R and may begin construction.<br/><br/>4. Partial Complete: application at status U and X, and CO issued for NB or A1 job type, and the CO is a Temporary CO AND less than 80% of the units are completed for a building with 20 or more units.<br/><br/>5. Complete: For new buildings and alterations, application is at status U and X, or a CO has been issued. For demolitions, the application is at status X. DCP has decided to mark demolitions as complete when they reach status X, but list the completion date as equal to status Q because this is likely when the building must be vacated, and it appears that many buildings are physically demolished some time before receiving sign off (status X).<br/><br/>9. Withdrawn: application is at status 3. The application has been withdrawn by the applicant.</td>
<td> </td>
<td>This field is dependent on on job_type, co_latest_certtype, classa_complt_pct, classa_complt_diff, classa_net, x_withdrawal, and the date fields.</td>
<td> </td>
</tr>
<tr>
<td>CompltYear</td>
<td>Year the job was completed. For new buildings and alterations, this is defined as the year of the first certificate of occupancy issuance. For demolitions, this is the year that the demolition was permitted (reached status Q).</td>
<td> </td>
<td>Dependent on date_complete, this field is the year of date_complete.</td>
<td> </td>
</tr>
<tr>
<td>PermitYear</td>
<td>Year the job was permitted. For all job types, this is defined as the status Q year.</td>
<td> </td>
<td>Dependent on date_permittd, this field is the year of date_permittd</td>
<td> </td>
</tr>
<tr>
<td>ClassAInit</td>
<td>Number of units that initially existed in the building at the time of the job application, as reported by the applicant. This field is edited by DCP to only count Class A units, which are units in houses or apartment buildings intended for long-term residential use (greater than 30 days), and typically do not require the use of shared kitchens and bathrooms. The definition of Class A and other unit types is available here:<br/><br/>https://www1.nyc.gov/assets/buildings/pdf/MultipleDwellingLaw.pdf</td>
<td> </td>
<td>Mapped from the dob_jobapplications field existingdwellingunits<br/>Set to 0 for New Buildings</td>
<td> </td>
</tr>
<tr>
<td>ClassAProp</td>
<td>Number of units proposed in the job application after the proposed work has been completed, as reported by the applicant and edited by DCP to count only Class A units.</td>
<td> </td>
<td>Mapped from the dob_jobapplications field proposeddwellingunits<br/>Set to 0 for Demolitions</td>
<td> </td>
</tr>
<tr>
<td>ClassANet</td>
<td>Net change in Class A unit count between the number of units existing at the time of application and the number of units proposed.</td>
<td> </td>
<td>Dependent on classa_init and classa_prop<br/>The difference between classa_init and classa_prop</td>
<td> </td>
</tr>
<tr>
<td>HotelInit</td>
<td>Number of hotel units that initially existed in the building at the time of the job application, as determined through DCP research. Note that hotel units are a subtype of Class B units which are typically occupied as for-profit businesses for short-term (less than 30 days), full-service lodging.</td>
<td> </td>
<td>This field is not populated programatically. All values are directly from the manual research table.</td>
<td> </td>
</tr>
<tr>
<td>Hotel_Prop</td>
<td>Number of hotel units proposed in the job application after the proposed work has been completed, as determined through DCP research.</td>
<td> </td>
<td>This field is not populated programatically. All values are directly from the manual research table.</td>
<td> </td>
</tr>
<tr>
<td>OtherBInit</td>
<td>Number of Class B units (excluding hotel units) that initially existed in building at the time of the job application, as determined through DCP research. Other Class B units include all dwellings that are not Class A units or hotels, and may include single room occupancy units, dormitories, certain kinds of supportive housing and assisted living, homeless shelters, convents and monasteries, among many other forms of temporary lodging or lodging with communal kitchens or bathrooms. The definition of Class B and other unit types is available here:<br/><br/>https://www1.nyc.gov/assets/buildings/pdf/MultipleDwellingLaw.pdf</td>
<td> </td>
<td>This field is not populated programatically. All values are directly from the manual research table.</td>
<td> </td>
</tr>
<tr>
<td>OtherBProp</td>
<td>Number of Class B units (excluding hotel units) proposed in the job application after the proposed work has been completed, as determined through DCP research.</td>
<td> </td>
<td>This field is not populated programatically. All values are directly from the manual research table.</td>
<td> </td>
</tr>
<tr>
<td>Units_CO</td>
<td>Number of dwelling units provided on the temporary or final certificates of occupancy. This unit count may include Class A units in addition to Class B units and hotel units.</td>
<td> </td>
<td>Mapped from dob_cofos field numofdwellingunits</td>
<td> </td>
</tr>
<tr>
<td>Boro</td>
<td>The NYC borough code where the proposed work will take place.</td>
<td>1 = Manhattan<br/>2 = Bronx<br/>3 = Brooklyn<br/>4 = Queens<br/>5 = Staten Island</td>
<td> </td>
<td> </td>
</tr>
<tr>
<td>BIN</td>
<td>Building Identification Number (BIN), supplied by Geosupport, that identifies each unique building in the city.</td>
<td>A 7 digit string starting with the borough code and 6 digit unique building number</td>
<td> </td>
<td> </td>
</tr>
<tr>
<td>BBL</td>
<td>Borough-Block-Lot tax ID number of the parcel where the proposed work will take place.</td>
<td> </td>
<td> </td>
<td> </td>
</tr>
<tr>
<td>AddressNum</td>
<td>The house number for the building where the proposed work will take place.</td>
<td> </td>
<td>This is the house number returned by Geosupport during geocoding. If, however, Geosupport did not return address information, then this is the housenumber from dob_jobapplications.</td>
<td> </td>
</tr>
<tr>
<td>AddressSt</td>
<td>The street name for the building where the proposed work will take place.</td>
<td> </td>
<td>This is the street name returned by Geosupport during geocoding. If, however, Geosupport did not return address information, then this is the streetname from dob_jobapplications.</td>
<td> </td>
</tr>
<tr>
<td>Occ_Init</td>
<td>Description of the existing occupancy type at the time of the job application. This indicates what a site was used for before the proposed job. It is a more descriptive recode of the occupancy code that the applicant submitted to DOB as the initial occupancy type of the building. Note that the applicant may only choose one occupancy code, even in a building containing multiple uses, so this code is only able to describe one of many possible uses.</td>
<td> </td>
<td>This field is mapped from the dob_jobapplications field existingoccupancy and translated using the lookup table:<br/><br/>https://github.com/NYCPlanning/db-developments/blob/dev/developments_build/data/lookup_occ.csv</td>
<td> </td>
</tr>
<tr>
<td>Occ_Prop</td>
<td>Description of the proposed occupancy type at the time of the job application. This indicates what a site will be used for after the proposed job is complete. It is a more descriptive recode of the occupancy code that the applicant submitted to DOB as the proposed occupancy type of the building. Note that the applicant may only choose one occupancy code, even in a building containing multiple uses, so this code is only able to describe one of many possible uses.</td>
<td> </td>
<td>This field is mapped from the dob_jobapplications field proposedoccupancy and translated using the lookup table:<br/><br/>https://github.com/NYCPlanning/db-developments/blob/dev/developments_build/data/lookup_occ.csv</td>
<td> </td>
</tr>
<tr>
<td>Bldg_Class</td>
<td>Building Class code. A code used by Department of Finance (DOF) and Department of Buildings (DOB) describing the major use of a structure.</td>
<td>For more information see the Building Classifiaction code list on DOF&#39;s website: https://www1.nyc.gov/assets/finance/jump/hlpbldgcode.html</td>
<td> </td>
<td> </td>
</tr>
<tr>
<td>Job_Desc</td>
<td>The general description of the work being applied for. This field is free text, and is filled out by the applicant.</td>
<td> </td>
<td>This field is mapped from the dob_jobapplications field jobdescription.<br/>Administrative records, or jobs with no actual construction work, are removed based on this field in combination with job_type.<br/>Test records are removed based on this field.</td>
<td> </td>
</tr>
<tr>
<td>DateFiled</td>
<td>Date of job status A (pre-filing application). This is the first step in the process for all job applications. The job application # is assigned at this status. This occurs when the applicant submits any part of the application (even a single form), in person or electronically.</td>
<td> </td>
<td>This field is mapped from the dob_jobapplications field prefilingdate</td>
<td> </td>
</tr>
<tr>
<td>DatePermit</td>
<td>Date of job status Q (first partial permit issuance). This is when construction work may begin. This field should be used for identifying the number of permits approved in a given year.</td>
<td> </td>
<td>This field is mapped from the earliest date in the dob_permitissuance field issuancedate</td>
<td> </td>
</tr>
<tr>
<td>DateLstUpd</td>
<td>The date of the last update to the DOB record for the job filing.</td>
<td> </td>
<td>This field is mapped from the dob_jobapplications field latestactiondate</td>
<td> </td>
</tr>
<tr>
<td>DateComplt</td>
<td>DCP&#39;s best estimate of completion date for all jobs. For new buildings and alterations, date complete is equal to the date of the earliest certificate of occupancy. For demolitions, date complete is equal to status Q (permit issued), since demolitions do not receive certificates of occupancy. Blank indicates no certificate of occupancy has been issued. Typically, a building can be considered complete at this stage. Large buildings with many units may have units receiving certificates of occupancy over a longer period of time.</td>
<td> </td>
<td>This field depends on job_type, date_permitted, and date_statusx<br/>For New Buildings and Alterations, this field is mapped from the earliest effectivedate from dob_cofos<br/>For Demolitions, this field is mapped from date_permitted for as long as date_statusx IS NOT NULL</td>
<td> </td>
</tr>
<tr>
<td>ZoningDist1</td>
<td>The primary zoning district of the tax lot per the applicant at time of application. For more information see http://www1.nyc.gov/site/planning/zoning/about-zoning.page.</td>
<td> </td>
<td>This field is the dob_jobapplications field zoningdist1</td>
<td> </td>
</tr>
<tr>
<td>ZoningDist2</td>
<td>The secondary zoning district of the tax lot per the applicant at time of application.</td>
<td> </td>
<td>This field is the dob_jobapplications field zoningdist2</td>
<td> </td>
</tr>
<tr>
<td>ZoningDist3</td>
<td>The tertiary zoning district of the tax lot per the applicant at time of application.</td>
<td> </td>
<td>This field is the dob_jobapplications field zoningdist3</td>
<td> </td>
</tr>
<tr>
<td>SpecialDist1</td>
<td>The primary special zoning district of the tax lot per the applicant at time of application. Other zoning designations may appear in this field, such as industrial business zones (IBZ), mandatory inclusionary housing (MIH) areas, or other zoning designations. This field is provided by the applicant, and is likely inconsistent.</td>
<td> </td>
<td>This field is mapped from the dob_jobapplications field specialdistrict1</td>
<td> </td>
</tr>
<tr>
<td>SpecialDist2</td>
<td>The secondary special zoning district of the tax lot per the applicant at time of application.</td>
<td> </td>
<td>This field is mapped from the dob_jobapplications field specialdistrict2</td>
<td> </td>
</tr>
<tr>
<td>Landmark</td>
<td>Indicates that the building has been designated as a landmark building by the Landmarks Preservation Commission.</td>
<td> </td>
<td>This field is mapped from the dob_jobapplications field landmarked</td>
<td> </td>
</tr>
<tr>
<td>FloorsInit</td>
<td>The existing number of stories/floors in the building, as reported by the applicant.</td>
<td> </td>
<td>This field depends on job_type<br/>This field is mapped from the dob_jobapplications field existingnumstories if the record is an Alteration or Demolition<br/>Values of &#39;0&#39; are replaced with NULL</td>
<td> </td>
</tr>
<tr>
<td>FloorsProp</td>
<td>The number of stories/floors in the building after the work is done, as reported by the applicant.</td>
<td> </td>
<td>This field depends on job_type<br/>This field is mapped from the dob_jobapplications field proposednumstories if the record is an Alteration or New Building<br/>Values of &#39;0&#39; are replaced with NULL</td>
<td> </td>
</tr>
<tr>
<td>Enlargemnt</td>
<td>This indicates if the work to be done under the application will result in a horizontal and/or vertical enlargement, as reported by the applicant. Values include: Horizontal, Vertical, Horizontal and Vertical, [blank].</td>
<td> </td>
<td>This field is mapped from the dob_jobapplications fields horizontalenlrgmt and verticalenlrgmt<br/>When horizontalenlrgmt = &#39;Y&#39; AND verticalenlrgmt &lt;&gt; &#39;Y&#39; then &#39;Horizontal&#39;<br/>When horizontalenlrgmt &lt;&gt; &#39;Y&#39; AND verticalenlrgmt = &#39;Y&#39; then &#39;Vertical&#39;<br/>When horizontalenlrgmt = &#39;Y&#39; AND verticalenlrgmt = &#39;Y&#39; then &#39;Horizontal and Vertical&#39;</td>
<td> </td>
</tr>
<tr>
<td>Ownership</td>
<td>This indicates whether the property is government owned, the ownership structure, and non-profit status, as reported by the applicant and recoded by DCP.</td>
<td> </td>
<td>This field is mapped from dob_jobapplications fields cityowned, ownertype, and nonprofit<br/>The three input values are translated into a single value using this lookup table:<br/><br/>https://github.com/NYCPlanning/db-developments/blob/dev/developments_build/data/lookup_ownership.csv</td>
<td> </td>
</tr>
<tr>
<td>CenBlock20</td>
<td>2020 Census Block FIPS code.</td>
<td> </td>
<td>This is a reformatted version of bctcb2020 that uses county FIPS instead of one-digit borough code.</td>
<td> </td>
</tr>
<tr>
<td>CenTract20</td>
<td>2020 Census Tract FIPS code.</td>
<td> </td>
<td>This is a reformatted version of bct2020 that uses county FIPS instead of one-digit borough code.</td>
<td> </td>
</tr>
<tr>
<td>BCTCB2020</td>
<td>The Borough - 2020 Census Tract - Census Block code.</td>
<td> </td>
<td>This field comes from Geosupport, as long as the address returns a value and the record is not in TPAD. Otherwise, the value is generated from a spatial join with Census Block boundaries.</td>
<td> </td>
</tr>
<tr>
<td>BCT2020</td>
<td>The Borough - 2020 Census Tract code.</td>
<td> </td>
<td>This field comes from Geosupport, as long as the address returns a value and the record is not in TPAD. Otherwise, the value is generated from a spatial join with Census Tract boundaries.</td>
<td> </td>
</tr>
<tr>
<td>NTA2020</td>
<td>2020 Neighborhood Tabulation Area (NTA) code.</td>
<td> </td>
<td>This field comes from Geosupport, as long as the address returns a value and the record is not in TPAD. Otherwise, the value is generated from a spatial join with 2020 NTA boundaries.</td>
<td> </td>
</tr>
<tr>
<td>NTAName20</td>
<td>2020 Neighborhood Tabulation Area (NTA) descriptive name.</td>
<td> </td>
<td>This field comes from Geosupport, as long as the address returns a value and the record is not in TPAD. Otherwise, the value is generated from a spatial join with 2020 NTA boundaries.</td>
<td> </td>
</tr>
<tr>
<td>CDTA2020</td>
<td>2020 Community District Tabulation Area (NTA) code.</td>
<td> </td>
<td>This field comes from Geosupport, as long as the address returns a value and the record is not in TPAD. Otherwise, the value is generated from a spatial join with 2020 CDTA boundaries.</td>
<td> </td>
</tr>
<tr>
<td>CDTAName20</td>
<td>2020 Community District Tabulation Area (NTA) descriptive name.</td>
<td> </td>
<td>This field comes from Geosupport, as long as the address returns a value and the record is not in TPAD. Otherwise, the value is generated from a spatial join with 2020 CDTA boundaries.</td>
<td> </td>
</tr>
<tr>
<td>ComunityDist</td>
<td>NYC Community District code.</td>
<td> </td>
<td>This field comes from Geosupport, as long as the address returns a value and the record is not in TPAD. Otherwise, the value is generated from a spatial join with community district boundaries.</td>
<td> </td>
</tr>
<tr>
<td>CouncilDist</td>
<td>NYC City Council District code.</td>
<td> </td>
<td>This field comes from Geosupport, as long as the address returns a value and the record is not in TPAD. Otherwise, the value is generated from a spatial join with city council district boundaries.</td>
<td> </td>
</tr>
<tr>
<td>SchoolSubDist</td>
<td>NYC School Subdistrict code.</td>
<td> </td>
<td>This field comes from Geosupport, as long as the address returns a value and the record is not in TPAD. Otherwise, the value is generated from a spatial join with school subdistrict boundaries.</td>
<td> </td>
</tr>
<tr>
<td>SchoolCommnty</td>
<td>NYC Community School District code.</td>
<td> </td>
<td>This field comes from Geosupport, as long as the address returns a value and the record is not in TPAD. Otherwise, the value is generated from a spatial join with community school district boundaries.</td>
<td> </td>
</tr>
<tr>
<td>SchoolElmntry</td>
<td>NYC Elementary School Zone code.</td>
<td> </td>
<td>This field comes from Geosupport, as long as the address returns a value and the record is not in TPAD. Otherwise, the value is generated from a spatial join with elementary school zone boundaries.</td>
<td> </td>
</tr>
<tr>
<td>SchoolMiddle</td>
<td>NYC Middle School Zone code.</td>
<td> </td>
<td>This field comes from Geosupport, as long as the address returns a value and the record is not in TPAD. Otherwise, the value is generated from a spatial join with middle school zone boundaries.</td>
<td> </td>
</tr>
<tr>
<td>FireCmpany</td>
<td>NYC Fire Company code.</td>
<td> </td>
<td>This field comes from Geosupport, as long as the address returns a value and the record is not in TPAD. Otherwise, the value is generated from a spatial join with fire company boundaries.</td>
<td> </td>
</tr>
<tr>
<td>FireBattln</td>
<td>NYC Fire Battalion code.</td>
<td> </td>
<td>This field comes from Geosupport, as long as the address returns a value and the record is not in TPAD. Otherwise, the value is generated from a spatial join with fire battalion boundaries.</td>
<td> </td>
</tr>
<tr>
<td>FireDivsn</td>
<td>NYC Fire Division code.</td>
<td> </td>
<td>This field comes from Geosupport, as long as the address returns a value and the record is not in TPAD. Otherwise, the value is generated from a spatial join with fire division boundaries.</td>
<td> </td>
</tr>
<tr>
<td>PolicePcnt</td>
<td>NYC Police Precinct code.</td>
<td> </td>
<td>This field comes from Geosupport, as long as the address returns a value and the record is not in TPAD. Otherwise, the value is generated from a spatial join with police precinct boundaries.</td>
<td> </td>
</tr>
<tr>
<td>PL_FIRM07</td>
<td>A value of 1 means that some portion of the tax lot falls within the 1% annual chance floodplain as determined by FEMA’s 2007 Flood Insurance Rate Map. Note that buildings on the tax lot may or may not be in the portion of the tax lot that is within the 1% annual chance floodplain.</td>
<td> </td>
<td>This field is mapped from dcp_mappluto which is the clipped version of MapPLUTO, by joining on the geo_bbl to the PLUTO bbl</td>
<td>PL is short for PLUTO</td>
</tr>
<tr>
<td>PL_PFIRM15</td>
<td>A value of 1 means that some portion of the tax lot falls within the 1% annual chance floodplain as determined by FEMA’s 2015 Preliminary Flood Insurance Rate Map. Note that buildings on the tax lot may or may not be in the portion of the tax lot that is within the 1% annual chance floodplain.</td>
<td> </td>
<td>This field is mapped from dcp_mappluto which is the clipped version of MapPLUTO, by joining on the geo_bbl to the PLUTO bbl</td>
<td>PL is short for PLUTO</td>
</tr>
<tr>
<td>Latitude</td>
<td>Latitude in WGS84 / SRID:4326</td>
<td> </td>
<td>The latitude and longitude value are assigned in the following order. The associated geomsource values are in parentheses:<br/>DoITT building footprints center point using dob_bin as a join_key (BIN DOB buildingfootprints or BIN DOB buildingfootprints (historical))<br/>DoITT building footprints center point using geo_bin as a join_key<br/>Returned from GeoSupport 1B function (Lat/Lon DCP, Lat/Lon geosupport)<br/>BBL centroid from shoreline clipped MapPLUTO using dob_bbl as a join_key (BBL DOB MapPLUTO)<br/>latitude and longitude from dob_jobapplications (Lat/Lon DOB)</td>
<td> </td>
</tr>
<tr>
<td>Longitude</td>
<td>Longitude in WGS84 / SRID:4326</td>
<td> </td>
<td>See the description in latitude above</td>
<td> </td>
</tr>
<tr>
<td>GeomSource</td>
<td>Source of the geographic coordinates for the record.</td>
<td> </td>
<td>This field is dependent on latitude and longitude<br/>It is assigned as follows:<br/>BIN DOB buildingfootprints: Geometry is the centroid of the DOITT building footprint that has the same BIN as the DOB job BIN<br/>BIN DCP geosupport: Geometry is the centroid of the DOITT building footprint that has the same BIN as the BIN returned by Geosupport<br/>Lat/Lon geosupport: Geometry is created from the latitude and longitude values returned by Geosupport<br/>BBL DOB MapPLUTO: Geometry is the centroid of the Mappluto lot that has the same BBL as the DOB job BBL<br/>BIN DOB buildingfootprints (historical): Geometry is the centroid of the historical DOITT building footprint that has the same BIN as the DOB job BIN<br/>Lat/Lon DOB: Geometry is created from the latitude and longitude values in the DOB source data<br/>Lat/Lon DCP: Geometry is created from latitude and longitude provided in the manual corrections file</td>
<td> </td>
</tr>
<tr>
<td>DCPEdited</td>
<td>List of fields that were edited by DCP. This only lists fields where original DOB source data was overwritten by DCP, and doesn&#39;t include fields where DCP recodes data as part of the standard methodology.</td>
<td> </td>
<td>Whenever a field is altered by a manual correction (as opposed to the programatic logic described in this Data Dictionary), the field name gets added to dcpeditfields</td>
<td> </td>
</tr>
<tr>
<td>Version</td>
<td>Version of the Developments Database.</td>
<td> </td>
<td> </td>
<td> </td>
</tr>
</tbody></table></details>

## Tables

This dataset has the following tables:

* `dcp_housingdb` is the only table in this dataset.

## Example queries

Following are some useful SQL queries related to the dataset.

### Get top 50 longest complete alterations 

The `dcp_housingdb` table has information on all NYC Department of Buildings (DOB)-approved housing construction and demolition jobs filed or completed in NYC since January 1, 2010. `dcp_housingdb` contains, in particular, information on type of occupancy, length of time, type of job, and the status of the job, which can tell you about how long certain renovations in residential buildings can go on. There are two types of date considerations, which are the columns `compltyear` and `permityear` as integers, and `datefiled` and `datecomplt` as datetime objects. For our purposes, we're using the integer columns as the `datecomplt` column is not always filled in.

After creating a new column with the length of time, we filter the dataset by types and ownership in order to gain specific insight into types of buildings. Finally, we order the created column in descending order and limit it to 50 rows in order to see the most egregious lengths of time. This script can be modified to answer similar questions by changing the filters, order by, or limit.

```sql
select *, compltyear-permityear as constlen from dcp_housingdb
where occprop = 'Residential: 3 or More Units (R-2)'
and jobtype = 'Alteration'
and ownership = 'Private For-Profit: Corporation'
and jobstatus = '5. Completed Construction'
order by constlen desc
limit (50)
```

### Retrieve total amount of alterations in residential buildings grouped by status

As a small preliminary note, the `dcp_housing db` dataset is updated annually around June for the previous year. With the current data that we have, we can retrieve aggregated amounts of filings that indicate the project's status. In this particular example, we're also filtering by `jobtype`, `occprop`, and `ownership`, which will tell us about a specific subset of projects. We then group the remaining rows by their job status and list them in descending order to understand which job statuses are more numerous.

```sql
select count(*), jobstatus from dcp_housingdb
where occprop = 'Residential: 3 or More Units (R-2)'
and jobtype = 'Alteration'
and ownership = 'Private For-Profit: Corporation'
group by jobstatus
order by count desc
```

## Known Issues and Data Pitfalls

The DCP Housing Database is based on DOB Open Data to identify housing construction. However, not all construction in NYC occurs legally by approval through the DOB. Illegal conversions of the housing stock may be prevalent in certain neighborhoods but are not represented in this data.

DCP uses information such as job description, occupancy codes, and unit change to differentiate hotels and class B units from class A housing units. However, there may be hotels and class B units that DCP could not identify using these means.

