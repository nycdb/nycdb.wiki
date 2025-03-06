# Rent Stablization

There are 3 kinds of rent stabilization datasets available:
* `rentstab`
* `rentstab_summary`
* `rentstab_v2`

The `rentstab` dataset can be added to NYCDB by running:

```
> nycdb --download rentstab
> nycdb --load rentstab
```

Replace `rentstab` with any of the above listed datasets to add to the database.

## Provenance

The dataset of registered rent stabilized units by property is compiled by scraping the number of registered units from NYC Department of Finance (DOF) tax bill PDF documents each year. There have been two different projects doing this work and you can read more about their methodologies:

* [talos/nyc-stabliziation-unit-counts](https://github.com/talos/nyc-stabilization-unit-counts) (2007-2017)
  > Liberate NYC DOF tax documents to a machine readable format.
* [JustFixNYC/nyc-doffer](https://github.com/JustFixNYC/nyc-doffer) (2018-present)
  > A tool that scrapes the NYC Department of Finance (DOF) website for financial statements, and provides net operating income and rent stabilization units.

The data is split across three datasets, which are available in CSV format: ([rentstab](https://taxbillsnyc.s3.amazonaws.com/joined.csv), [rentstab_summary](https://taxbillsnyc.s3.amazonaws.com/changes-summary.csv), [rentstab_v2](https://s3.amazonaws.com/justfix-data/rentstab_counts_from_doffer_2023.csv))

## Context

The DOF publishes a variety of fiscal information for a given property, including tax bills every quarter and statements of accounts. Tax bills hold information like property tax due, assessed property value, and number of units in a building.

The information of interests here are the number or rent stabilized units as well as relevant financial information like net operating income.

## Data dictionary

> Note: `uc` used in many of the column names stands for "unit count" and the columns like `uc2018` are the count of rent stabilized units in that property in that year. `ucbbl` is just the [boro-block-lot](https://github.com/nycdb/nycdb/wiki/Glossary#borough-block-lot-bbl) and the `uc` is just a holdover naming convention from a historic file.

<details>
<summary>Click here for `rentstab` data dictionary</summary>
<table class="table table-bordered table-hover table-condensed">
<thead><tr><th title="Field #1">column_name</th>
<th title="Field #2">data_type</th>
<th title="Field #3">description</th>
</tr></thead>
<tbody><tr>
<td>borough</td>
<td>text</td>
<td>2-character borough name (MN, BX, BK, QN, SI)</td>
</tr>
<tr>
<td>ucbbl</td>
<td>char(10)</td>
<td>[Borough-Block-Lot](https://github.com/nycdb/nycdb/wiki/Glossary#borough-block-lot-bbl) (property ID)</td>
</tr>
<tr>
<td>uc2007</td>
<td>integer</td>
<td>The rent stabilized unit count in 2007. This is based off of the rent stabilization surcharge dated "4/1/2007", which appears in tax bills starting 2008. The parser sums these counts when a single tax bill includes multiple buildings, but is careful not to double-count if previous years' surcharges reappear.</td>
</tr>
<tr>
<td>est2007</td>
<td>boolean</td>
<td>Whether or not this is an estimated unit count. As registration is voluntary, it is common for a building to miss a year, or even several. See [Caveats](https://github.com/talos/nyc-stabilization-unit-counts#caveats) from the original Tax Bills GitHub for information about how estimates are derived.</td>
</tr>
<tr>
<td>dhcr2007</td>
<td>boolean</td>
<td>Whether the building appeared on DHCR's list that year. Blank if DHCR did not publish a list for that year.</td>
</tr>
<tr>
<td>abat2007</td>
<td>text[]</td>
<td>A list of all abatements and exemptions claimed on that year's tax bill. This includes 421a, J51, 420C (LIHTC), SCRIE, DRIE, and several others.</td>
</tr>
<tr>
<td>uc2008</td>
<td>integer</td>
<td></td>
</tr>
<tr>
<td>est2008</td>
<td>boolean</td>
<td></td>
</tr>
<tr>
<td>dhcr2008</td>
<td>boolean</td>
<td></td>
</tr>
<tr>
<td>abat2008</td>
<td>text[]</td>
<td></td>
</tr>
<tr>
<td>uc2009</td>
<td>integer</td>
<td></td>
</tr>
<tr>
<td>est2009</td>
<td>boolean</td>
<td></td>
</tr>
<tr>
<td>dhcr2009</td>
<td>boolean</td>
<td></td>
</tr>
<tr>
<td>abat2009</td>
<td>text[]</td>
<td></td>
</tr>
<tr>
<td>uc2010</td>
<td>integer</td>
<td></td>
</tr>
<tr>
<td>est2010</td>
<td>boolean</td>
<td></td>
</tr>
<tr>
<td>dhcr2010</td>
<td>boolean</td>
<td></td>
</tr>
<tr>
<td>abat2010</td>
<td>text[]</td>
<td></td>
</tr>
<tr>
<td>uc2011</td>
<td>integer</td>
<td></td>
</tr>
<tr>
<td>est2011</td>
<td>boolean</td>
<td></td>
</tr>
<tr>
<td>dhcr2011</td>
<td>boolean</td>
<td></td>
</tr>
<tr>
<td>abat2011</td>
<td>text[]</td>
<td></td>
</tr>
<tr>
<td>uc2012</td>
<td>integer</td>
<td></td>
</tr>
<tr>
<td>est2012</td>
<td>boolean</td>
<td></td>
</tr>
<tr>
<td>dhcr2012</td>
<td>boolean</td>
<td></td>
</tr>
<tr>
<td>abat2012</td>
<td>text[]</td>
<td></td>
</tr>
<tr>
<td>uc2013</td>
<td>integer</td>
<td></td>
</tr>
<tr>
<td>est2013</td>
<td>boolean</td>
<td></td>
</tr>
<tr>
<td>dhcr2013</td>
<td>boolean</td>
<td></td>
</tr>
<tr>
<td>abat2013</td>
<td>text[]</td>
<td></td>
</tr>
<tr>
<td>uc2014</td>
<td>integer</td>
<td></td>
</tr>
<tr>
<td>est2014</td>
<td>boolean</td>
<td></td>
</tr>
<tr>
<td>dhcr2014</td>
<td>boolean</td>
<td></td>
</tr>
<tr>
<td>abat2014</td>
<td>text[]</td>
<td></td>
</tr>
<tr>
<td>uc2015</td>
<td>integer</td>
<td></td>
</tr>
<tr>
<td>est2015</td>
<td>boolean</td>
<td></td>
</tr>
<tr>
<td>dhcr2015</td>
<td>boolean</td>
<td></td>
</tr>
<tr>
<td>abat2015</td>
<td>text[]</td>
<td></td>
</tr>
<tr>
<td>uc2016</td>
<td>integer</td>
<td></td>
</tr>
<tr>
<td>est2016</td>
<td>boolean</td>
<td></td>
</tr>
<tr>
<td>dhcr2016</td>
<td>boolean</td>
<td></td>
</tr>
<tr>
<td>abat2016</td>
<td>text[]</td>
<td></td>
</tr>
<tr>
<td>uc2017</td>
<td>integer</td>
<td></td>
</tr>
<tr>
<td>est2017</td>
<td>boolean</td>
<td></td>
</tr>
<tr>
<td>dhcr2017</td>
<td>boolean</td>
<td></td>
</tr>
<tr>
<td>abat2017</td>
<td>text[]</td>
<td></td>
</tr>
<tr>
<td>cd</td>
<td>smallint</td>
<td>The community district, from PLUTO. All remaining columns are from PLUTO.</td>
</tr>
<tr>
<td>ct2010</td>
<td>text</td>
<td>Census tract in 2010 census.</td>
</tr>
<tr>
<td>cb2010</td>
<td>text</td>
<td>Census block in 2010 census.</td>
</tr>
<tr>
<td>council</td>
<td>integer</td>
<td>The city council district.</td>
</tr>
<tr>
<td>zipcode</td>
<td>char(5)</td>
<td>The zip code.</td>
</tr>
<tr>
<td>address</td>
<td>text</td>
<td>An address for the lot, although it could have several.</td>
</tr>
<tr>
<td>ownername</td>
<td>text</td>
<td>The name of the lot's owner. Oftentimes just an LLC.</td>
</tr>
<tr>
<td>numbldgs</td>
<td>smallint</td>
<td>The number of buildings on the lot.</td>
</tr>
<tr>
<td>numfloors</td>
<td>numeric</td>
<td>The approximate number of floors on the lot's buildings.</td>
</tr>
<tr>
<td>unitsres</td>
<td>integer</td>
<td>An approximate number of residential units in the lot's buildings.</td>
</tr>
<tr>
<td>unitstotal</td>
<td>integer</td>
<td>An approximate number of residential & commercial units in the lot's buildings.</td>
</tr>
<tr>
<td>yearbuilt</td>
<td>smallint</td>
<td>An approximate year built, not particularly accurate. Especially poor quality in older buildings.</td>
</tr>
<tr>
<td>condono</td>
<td>smallint</td>
<td>The condo number, which links together different lots into a single condo development.</td>
</tr>
<tr>
<td>lon</td>
<td>numeric</td>
<td>The lot's centerpoint longitude.</td>
</tr>
<tr>
<td>lat</td>
<td>numeric</td>
<td>The lot's centerpoint latitude.</td>
</tr>
</tbody></table>
</details>


> Note: all the descriptions have not yet been added for `rentstab_summary`, but you can find them in the [original documentation](https://github.com/talos/nyc-stabilization-unit-counts#a-summary-of-building-changes-over-the-seven-year-span). 

<details>
<summary>Click here for `rentstab_summary` data dictionary</summary>
<table class="table table-bordered table-hover table-condensed">
<thead><tr><th title="Field #1">column_name</th>
<th title="Field #2">data_type</th>
<th title="Field #3">description</th>
</tr></thead>
<tbody><tr>
<tbody><tr>
<td>ucbbl</td>
<td>char(10)</td>
<td>[Borough-Block-Lot](https://github.com/nycdb/nycdb/wiki/Glossary#borough-block-lot-bbl) (property ID)</td>
</tr>
<tr>
<td>unitstotal</td>
<td>integer</td>
<td></td>
</tr>
<tr>
<td>unitsstab2007</td>
<td>integer</td>
<td></td>
</tr>
<tr>
<td>unitsstab2017</td>
<td>integer</td>
<td></td>
</tr>
<tr>
<td>diff</td>
<td>integer</td>
<td></td>
</tr>
<tr>
<td>percentchange</td>
<td>numeric</td>
<td></td>
</tr>
<tr>
<td>j51</td>
<td>text</td>
<td></td>
</tr>
<tr>
<td>a421</td>
<td>text</td>
<td></td>
</tr>
<tr>
<td>scrie</td>
<td>text</td>
<td></td>
</tr>
<tr>
<td>drie</td>
<td>text</td>
<td></td>
</tr>
<tr>
<td>c420</td>
<td>text</td>
<td></td>
</tr>
<tr>
<td>cd</td>
<td>smallint</td>
<td></td>
</tr>
<tr>
<td>ct2010</td>
<td>text</td>
<td></td>
</tr>
<tr>
<td>cb2010</td>
<td>text</td>
<td></td>
</tr>
<tr>
<td>council</td>
<td>integer</td>
<td></td>
</tr>
<tr>
<td>zipcode</td>
<td>char(5)</td>
<td></td>
</tr>
<tr>
<td>address</td>
<td>text</td>
<td></td>
</tr>
<tr>
<td>ownername</td>
<td>text</td>
<td></td>
</tr>
<tr>
<td>numbldgs</td>
<td>smallint</td>
<td></td>
</tr>
<tr>
<td>numfloors</td>
<td>numeric</td>
<td></td>
</tr>
<tr>
<td>unitsres</td>
<td>integer</td>
<td></td>
</tr>
<tr>
<td>unitstotalpluto</td>
<td>integer</td>
<td></td>
</tr>
<tr>
<td>yearbuilt</td>
<td>smallint</td>
<td></td>
</tr>
<tr>
<td>condono</td>
<td>smallint</td>
<td></td>
</tr>
<tr>
<td>lon</td>
<td>numeric</td>
<td></td>
</tr>
<tr>
<td>lat</td>
<td>numeric</td>
<td></td>
</tr>
</tbody></table>
</details>

<details>
<summary>Click here for `rentstab_v2` data dictionary</summary>

<table class="table table-bordered table-hover table-condensed">
<thead><tr><th title="Field #1">column_name</th>
<th title="Field #2">data_type</th>
<th title="Field #3">description</th>
</tr></thead>
<tbody><tr>
<td>ucbbl</td>
<td>char(10)</td>
<td>[Borough-Block-Lot](https://github.com/nycdb/nycdb/wiki/Glossary#borough-block-lot-bbl) (property ID)</td>
</tr>
<tr>
<td>uc2018</td>
<td>integer</td>
<td>Number of registered rent stabilized units found on tax bill PDF for this property</td>
</tr>
<tr>
<td>pdfsoa2018</td>
<td>text</td>
<td>URL for an archived copy of the PDF tax bill used in the scraping process</td>
</tr>
<tr>
<td>uc2019</td>
<td>integer</td>
<td></td>
</tr>
<tr>
<td>pdfsoa2019</td>
<td>text</td>
<td></td>
</tr>
<tr>
<td>uc2020</td>
<td>integer</td>
<td></td>
</tr>
<tr>
<td>pdfsoa2020</td>
<td>text</td>
<td></td>
</tr>
<tr>
<td>uc2021</td>
<td>integer</td>
<td></td>
</tr>
<tr>
<td>pdfsoa2021</td>
<td>text</td>
<td></td>
</tr>
<td>uc2022</td>
<td>integer</td>
<td></td>
</tr>
<tr>
<td>pdfsoa2022</td>
<td>text</td>
<td></td>
</tr>
<td>uc2023</td>
<td>integer</td>
<td></td>
</tr>
<tr>
<td>pdfsoa2023</td>
<td>text</td>
<td></td>
</tr>
</tbody></table>
</details>

## Tables

Each dataset contains 1 table, described below:

* `rentstab` is a compilation of information from tax bills as well as relevant property information for rent stablized buildings, including BBLs and number of units.
* `rentstab_summary` summarizes information of `rentstab` including total number of rent stablized units and the change of units between 2007 to 2017.
* `rentstab_v2` has the count of rent stabilized units from 2018-2021 with corresponding BBLs.

## Example queries

Following are some useful SQL queries related to the dataset.

### Obtaining change in count of units for specific building

The `rentstab_summary` table has statistical information of the change of the count of rent stabilized units. You can pull that number if you know the BBL of the building:

```sql
SELECT percentchange FROM rentstab_summary WHERE ucbbl = '2026080032';
```

### Obtaining total residential units and total number of rent stabilized units in 2010 and 2020 for each borough 

This query will join together building level data from three tables before aggregating the information at the borough level. 

The subquery `stabilized_units` joins together the `rentstab` table and the `rentstab_v2` table in order to get the number of rent stabilized units for each building in 2010 `uc2010` and 2020 `uc2020`. 

Then this rent data is joined to the `pluto_latest` dataset using `bbl` in order to get information on the total number of residential units `unitsres` in each building as well as the `borough` for each building. 

The data is then grouped by `borough` to get total number of residential units `sum(unitsres)`, and the total number of rent stabilized units in 2010 `sum(uc2010)` and 2020 `sum(uc2020)` for each borough. 

```sql
SELECT borough, sum(unitsres) AS total_res_units, 
       sum(uc2010) AS stabilized_2010_tot, sum(uc2020) AS stabilized_2020_tot

     FROM public.pluto_latest AS p
     LEFT JOIN 
           (SELECT ucbbl, uc2010, uc2020
            FROM public.rentstab 
            OUTSIDE JOIN public.rentstab_v2 using(ucbbl)) AS stabilized_units 

     ON p.bbl = stabilized_units.ucbbl
     
     GROUP BY borough;

```

## Known Issues and Data Pitfalls

The count of rent stabilized units are self-reported by the landlord when they register them with DHCR, and so it's not uncommon for no units to be recorded in some years then reappear later. Given this, it shouldn't be assumed that every time a building goes from a large number of units in one year to none the next that this is a true loss of all those rent stabilized units. 