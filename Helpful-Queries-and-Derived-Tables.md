# A list of some helpful queries and derived tables you can create from multiple nycdb datasets.

## BBL-level table with all political districts

Requires `pluto_latest` and `boundaries`.

These spatial joins take a bit of time, so it's nice to just do this once for all BBLs rather than doing it again for every project.

```
-- Creates a table of all BBLs from PLUTO_LATEST with all political districts
-- spatially joined from BOUNDARIES files. Includes City Council, State
-- Assembly, State Senate, and Congressional districts

DROP TABLE IF EXISTS pluto_geom;
CREATE TEMP TABLE IF NOT EXISTS pluto_geom AS (
	SELECT
		bbl,
		council,
		ST_TRANSFORM(ST_SetSRID(ST_MakePoint(longitude, latitude),4326), 2263) AS geom
	FROM pluto_latest
);

CREATE INDEX ON pluto_geom using gist (geom);

DROP TABLE IF EXISTS public.pluto_latest_districts;
CREATE TABLE IF NOT EXISTS public.pluto_latest_districts AS (
	SELECT
		p.bbl,
		council::text AS coun_dist,
		ad.assemdist::text AS assem_dist,
		ss.stsendist::text AS stsen_dist,
		cg.congdist::text AS cong_dist,
		p.geom
	FROM pluto_geom AS p
	LEFT JOIN nyad AS ad ON ST_Within(p.geom, ad.geom)
	LEFT JOIN nyss AS ss ON ST_Within(p.geom, ss.geom)
	LEFT JOIN nycg AS cg ON ST_Within(p.geom, cg.geom)
);

CREATE INDEX ON public.pluto_latest_districts (bbl);
CREATE INDEX ON public.pluto_latest_districts using gist (geom);
```
