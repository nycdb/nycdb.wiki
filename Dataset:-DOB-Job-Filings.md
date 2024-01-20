DOB Job Application Filings

# dobjobs

The `dobjobs` dataset consists of two tables: `dobjobs` and `dob_now_jobs`. They can both be added to NYCDB by running.

```
> nycdb --download dobjobs
> nycdb --load dobjobs
```

## Provenance

These two datasets comes from the NYC Open Data portal:

* [DOB Job Application Filings](https://data.cityofnewyork.us/Housing-Development/DOB-Job-Application-Filings/ic3t-wcy2)
	> This dataset contains all job applications submitted after January 1, 2000 through the Borough Offices, through eFiling, or through [The HUB](https://www.nyc.gov/site/buildings/industry/the-hub.page) which have a "Latest Action Date”. This dataset does not include jobs submitted through DOB NOW, which are in the ‘dob_now_jobs’ table. 

* [DOB NOW: Build Job Application Filings](https://data.cityofnewyork.us/Housing-Development/DOB-NOW-Build-Job-Application-Filings/w9ak-ipjd)
	> This dataset contains most job filings filed in [DOB NOW](https://www.nyc.gov/site/buildings/dob/pr_dob_now_program.page), an online program that the New York City Department of Buildings (DOB) launched in 2016 to enable online building and construction permits filing and tracking. This dataset does not include electrical, elevator, and LAA jobs. [Electrical]([https://data.cityofnewyork.us/browse?Data-Collection_Data-Collection=DOB+NOW+Electrical+Permits+Data](https://data.cityofnewyork.us/City-Government/DOB-NOW-Electrical-Permit-Applications/dm9a-ab7w)) and [LAA](https://data.cityofnewyork.us/Housing-Development/DOB-NOW-Build-Limited-Alteration-Applications/xxbr-ypig) jobs are published in a separate dataset that is currently not available on nycdb.

## Context
The Department of Buildings (DOB), the New York City agency responsible for enforcing the city's building codes and zoning regulations, issuing building permits and licenses, registering and disciplining certain construction trades, responding to structural emergencies and inspecting buildings, publishes these two datasets. 

This dataset is composed of two tables because DOB transitioned to an ew job filing system (DOB Now) in 2016. The ‘dobjobs’ table contains jobs filed outside this system. No job filing data is available for permits filed prior to January 1, 2000 from any DOB system.

## Data dictionary

You can download data dictionary workbooks for the [‘dobjobs’ table]([https://data.cityofnewyork.us/api/views/ic3t-wcy2/files/9bb3688e-1bf8-4f8f-9541-ce936f1d00f4?download=true&filename=DD_DOB%20Job%20Application%20Filings_2019-06-19.xlsx](https://data.cityofnewyork.us/api/views/hg8x-zxpr/files/b960c601-e951-4103-9414-223adef41fce?download=true&filename=Affordable%20Housing%20Production%20by%20Building%20Data%20Dictionary.xlsx)) and the [‘dob_now_jobs’ dataset]([https://data.cityofnewyork.us/api/views/w9ak-ipjd/files/73552540-2eb2-448d-8056-add0e926c032?download=true&filename=DD_DOB_NOW_Build_Job_Application_Filings_2018-06-29.xlsx](https://data.cityofnewyork.us/Housing-Development/Affordable-Housing-Production-by-Project/hq68-rnsi#:~:text=Affordable%20Housing%20Production%20by%20Project%20Data%20Dictionary.xlsx)). 


## Tables

This dataset has the following tables:

* `dobjobs`
* `dob_now_jobs`

## Example queries

TBD.

## Known Issues and Data Pitfalls

* TBD.