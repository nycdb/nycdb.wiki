# hpd_litigations

The `hpd_litigations` dataset can be added to NYCDB by running:

```
nycdb --download hpd_litigations
nycdb --load hpd_litigations
```
## Provenance

The dataset comes from the NYC open data portal's [Housing Litigations](https://data.cityofnewyork.us/Housing-Development/Housing-Litigations/59kj-x8nc) dataset. According to the data dictionary:

> This file contains:
> 1. All cases commenced by HPD or by tenants (naming HPD as a party) in the Housing Part of New
> York City Civil Court since August 2006 seeking orders directing landlords of residential property to
> correct violations or to comply with the requirements of the Housing Maintenance Code and/or
> awarding HPD civil penalties.
> 2. All cases commenced by HPD in the Housing Part of New York City Civil Court since August
> 2006 seeking the appointment of an administrator pursuant to Article 7A of the Real Property
> Actions and Proceedings Law.
> 3. All applications filed with HPD since August 2006 seeking a certification of no harassment.
> Some cases and applications filed before August 2006 are also noted. The decision date reflects
> the date of the last decision made in the matter. There may be other earlier relevant decisions.
> The information contained in the file will be updated on a monthly basis with a replacement of the
> dataset.

## Data dictionary

You can download the [data dictionary PDF](https://data.cityofnewyork.us/api/views/59kj-x8nc/files/f1fa59a6-f45d-4109-bbf0-811aacc3fa1a?download=true&filename=Housing_Litigations_Data_Dictionary.pdf).

<details>
 <summary>Click to Expand the Data Dictionary</summary>
 <table class="table table-bordered table-hover table-condensed">
 <thead><tr><th title="Field #1">Column Name</th>
 <th title="Field #2">Column Description</th>
 </tr></thead>
 <tbody>
 <tr>
 <td>Litigation ID</td>
 <td>Unique number identifying the case</td>
 </tr>
 <tr>
 <td>Building ID</td>
 <td>Unique identifier of the building</td>
 </tr>
 <tr>
 <td>Boro ID</td>
 <td>A code between 1 and 5 denoting borough value below</td>
 </tr>
 <tr>
 <td>Boro</td>
 <td>A borough is one of five administrative divisions in New York City</td>
 </tr>
 <tr>
 <td>House Number</td>
 <td>The house number in the address of a building</td>
 </tr>
 <tr>
 <td>Street Name</td>
 <td>The street name is a component of the address of a building</td>
 </tr>
 <tr>
 <td>Zip</td>
 <td>The zip field is the ZIP code where the entity is located</td>
 </tr>
 <tr>
 <td>Block</td>
 <td>The block is the NYC Department of Finance (DOF) defined tax
block of the building</td>
 </tr>
 <tr>
 <td>Lot</td>
 <td>The Lot is used by the NYC Department of Finance to uniquely
identify a non-overlapping subdivision of a block. Tax Block
Numbers and Tax Lot Numbers are used to define an area of
commonality for the purposes of paying taxes. All structures have a
block and lot number.</td>
 </tr>
 <tr>
 <td>Case Type</td>
 <td>See the descriptions of the case type data below</td>
 </tr>
 <tr>
 <td>Case Open Date</td>
 <td>The date that the case was filed with the Court.</td>
 </tr>
 <tr>
 <td>Case Status</td>
 <td>The date that the case was filed with the Court.</td>
 </tr>
 <tr>
 <td>Open Judgment</td>
 <td>A “Y” indicates that civil penalties are owed to HPD after the Court
issued a judgment against the owners of a building awarding civil
penalties to HPD.</td>
 </tr>
 <tr>
 <td>Finding of Harassment</td>
 <td>After Inquest: Judgments entered for an order and/or civil penalties
upon default where there was no appearance in Court by the named
respondent(s). If any of these judgments are vacated by the Court,
they will be removed from this list.
After Trial: Judgments awarded by the Court at the conclusion of
trial at which evidence was presented.</td>
 </tr>
 <tr>
 <td>Finding Date</td>
 <td>The date that the decision was made by the Court.</td>
 </tr>
 <tr>
 <td>Penalty</td>
 <td>The penalty awarded by the Court in the case when harassment is
found. This amount includes all penalties, including harassment
penalties.</td>
 </tr>
 <tr>
 <td>Respondent Name/Organization</td>
 <td>The party or parties against whom a case has been commenced. The
respondent was not necessarily the owner at the time of the case
and, even if so, may no longer be the owner of the property at the
time this report is generated.</td>
 </tr>
 </tbody>
 </table>
</details>

## Tables

This dataset has the following tables:

* `hpd_litigations` is the only table in this dataset.

## Example queries

Following are some useful SQL queries related to the dataset.

### Find cases associated with a specific HPD BuildingId

The `buildingid` field is shared among the `hpd_complaints`, `hpd_violations`, `hpd_vacateorders`, and `hpd_registrations` datasets, so you can join these datasets together using this common id. You can also join using `bbl` if you prefer—however, keep in mind that there can be multiple `buildingid`'s that are part of the same bbl. 

```sql
SELECT *
FROM hpd_litigations
LEFT JOIN hpd_registrations USING(buildingid)
WHERE buildingid = '316541'
```

