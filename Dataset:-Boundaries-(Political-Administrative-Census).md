# nynta

The `nynta` dataset can be added to NYCDB by running:

```
nycdb --download nynta
nycdb --load nynta
```
## Provenance

The dataset comes from the NYC Department of City Planning's [Bytes of the Big Apple](https://www.nyc.gov/site/planning/data-maps/open-data/census-download-metadata.page) census data page.

> 2020 and 2010 Neighborhood Tabulation Areas (NTAs) are medium-sized statistical geographies for reporting Decennial Census and American Community Survey (ACS). 2020 NTAs are created by aggregating 2020 census tracts and nest within Community District Tabulation Areas (CDTA). NTAs were delineated with the need for both geographic specificity and statistical reliability in mind. Consequently, each NTA contains enough population to mitigate sampling error associated with the ACS yet offers a unit of analysis that is smaller than a Community District.
>
> Though NTA boundaries and their associated names roughly correspond with many neighborhoods commonly recognized by New Yorkers, NTAs are not intended to definitively represent neighborhoods, nor are they intended to be exhaustive of all possible names and understandings of neighborhoods throughout New York City. Additionally, non-residential areas including large parks, airports, cemeteries, and other special areas are represented separately within this dataset and are assigned codes according to their type (See NTAType field).

## Data dictionary

You can download the [2020 data dictionary](https://s-media.nyc.gov/agencies/dcp/assets/files/pdf/data-tools/bytes/nynta2010_metadata.pdf). 
 and [2020 data dictionary](https://s-media.nyc.gov/agencies/dcp/assets/files/pdf/data-tools/bytes/nynta2020_metadata.pdf) from DCP. 


## Tables

This dataset has the following tables:

* `nynta2010`
* `nynta2020`

