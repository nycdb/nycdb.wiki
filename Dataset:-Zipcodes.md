# zipcodes

The `zipcodes` dataset can be added to NYCDB by running:

```
nycdb --download zipcodes
nycdb --load zipcodes
```
## Provenance

The dataset was originally published on NYC open data portal, but was later removed. The current file is an archived version. Documentation for the dataset can still be found on the City's [nyc-geo-metadata github repo](https://github.com/CityOfNewYork/nyc-geo-metadata/blob/main/Metadata/Metadata_ZipCodeBoundaries.md).

## Data dictionary

You can view the [data dictionary](https://github.com/CityOfNewYork/nyc-geo-metadata/blob/main/Metadata/Metadata_ZipCodeBoundaries.md).

<details>
 <summary>Click to Expand the <code>zipcodes</code> Data Dictionary</summary>
 <table class="table table-bordered table-hover table-condensed">
<thead><tr><th title="Field #1">Column Name</th>
<th title="Field #2">Data Type</th>
<th title="Field #3">Description</th>
</tr></thead>
<tbody><tr>
<td>zipcode</td>
<td>text</td>
<td>Five-digit postal zip code.</td>
</tr>
<tr>
<td>bldgzip</td>
<td>text</td>
<td>Binary field (0,1) indicating whether the zip is unique to a building. 0 = NO, 1 = YES</td>
</tr>
<tr>
<td>po_name</td>
<td>text</td>
<td>Postal city of zip code</td>
</tr>
<tr>
<td>area</td>
<td>double</td>
<td>Area of zip code boundary in square feet</td>
</tr>
<tr>
<td>state</td>
<td>text</td>
<td>State of zip code boundary</td>
</tr>
<tr>
<td>county</td>
<td>text</td>
<td>County of zip code boundary</td>
</tr>
<tr>
<td>st_fips</td>
<td>text</td>
<td>State FIPS code</td>
</tr>
<tr>
<td>cty_fips</td>
<td>text</td>
<td>County FIPS code</td>
</tr>
<tr>
<td>url</td>
<td>text</td>
<td>Link to USPS website</td>
</tr>
<tr>
<td>geom</td>
<td>geometry (MultiPolygon)</td>
<td> </td>
</tr>
</tbody></table>
</details>


## Tables

* `zipcodes` is the only table in this dataset.

## Example queries

Following are some useful SQL queries related to the dataset.
