# dob_certificate_occupancy

The `dob_certificate_occupancy` dataset can be added to NYCDB by running:

```
nycdb --download dob_certificate_occupancy
nycdb --load dob_certificate_occupancy
```
## Provenance

The dataset comes from the NYC Department of Buildings. Data from 2012-07-12 to present comes from NYC open data portal's [DOB Certificates of Occupancy](https://data.cityofnewyork.us/Housing-Development/DOB-Certificate-Of-Occupancy/bs8b-p36w/about_data) dataset along with the additional records from the [DOB NOW system](https://data.cityofnewyork.us/Housing-Development/DOB-NOW-Certificate-of-Occupancy/pkdm-hqz6/about_data), and data for 2000 to 2012-07-11 comes from a [Freedom of Information Law (FOIL) request made to DOB by JustFix](https://github.com/JustFixNYC/dob_certificate_occupancy).

On the open data portal DOB describes the data:

> A Certificate of Occupancy (CO) states a building’s legal use and/or type of permitted occupancy. New buildings must have a CO, and existing buildings must have a current or amended CO when there is a change in use, egress or type of occupancy. No one may legally occupy a building until the Department has issued a Certificate of Occupancy or Temporary Certificate of Occupancy. The Department issues a final Certificate of Occupancy when the completed work matches the submitted plans for new buildings or major alterations. It issues a Letter of Completion for minor alterations to properties. These documents confirm the work complies with all applicable laws, all paperwork has been completed, all fees owed to the Department have been paid, all relevant violations have been resolved and all necessary approvals have been received from other City Agencies.

## Data dictionary

You can download the data dictionaries for the [legacy system](https://data.cityofnewyork.us/api/views/bs8b-p36w/files/c85974d4-39be-4625-b5c3-03b36afc476d?download=true&filename=DD_DOB_Certificate_Of_Occupancy_2017-11-22.xlsx) and [DOB NOW](https://data.cityofnewyork.us/Housing-Development/DOB-NOW-Certificate-of-Occupancy/pkdm-hqz6/about_data) tables, and while the FOIL dataset was not provided with a data dictionary, almost all the columns are the same.

## Tables

This dataset has the following tables:

* `dob_ccertificate_occupancy` 2012-07-12 - present
* `dob_now_ccertificate_occupancy` 2021-03-01 - present
* `dob_foil_ccertificate_occupancy` 2000-01-01 - 2012-07-11
