Note that some of these definitions have been taken from the excellent [NYC Open Data Glossary](https://docs.google.com/document/d/1yWlTwMxqYrZPZ5pZxrUwuBTNJ1LqFJyr3haM7m-bvfc/edit) created by a team of awesome librarians and presented at NYC School of Data 2019.

## Borough

New York City’s boroughs are five county-level administrative divisions, with each one also being a state county. (Manhattan - New York County; Bronx - Bronx County; Brooklyn - Kings County; Queens - Queens County; Staten Island - Richmond County). NYC’s boroughs have existed since the consolidation of the city in 1898.

## Borough Code

A single digit identifier, indicating a particular borough. 1 = Manhattan, 2 = Bronx, 3 = Brooklyn, 4 = Queens, 5 = Staten Island. Borough codes may appear as a single digit, or may comprise part of a larger city code, such as a Borough Block Lot (BBL) number or Building Identification Number (BIN).

## Borough Block Lot (BBL)

A combination of three numeric codes--a 1-digit borough number, a block number (up to 5 digits) and a lot number (up to 4 digits)--designated and modified by the Department of Finance (DOF). BBLs are used by various city agencies to identify real estate for taxes, zoning, construction, and other purposes.

BBLs have been around since the nineteenth century, and as such are fairly prevalent in NYC's open data landscape.

It should be noted, however, that a single BBL can contain more than one building: for example, the vast majority of Roosevelt Island is contained in one BBL, as is the entirety of Stuyvesant Town. And sometimes it can only represent part of a building, such as a condominium. For more details, see Jonathan Pichot's excellent NYC School of Open Data 2019 presentation [A Survey of Unique Identifiers in NYC Open Data][pichot-talk] ([Slides][pichot-slides]).

## Building Identification Number (BIN)

A unique 7-digit number assigned to every known building by the Department of City Planning (DCP), the first digit of which is the borough code. BINs allow city agencies to process and match building-related data easily and in a consistent manner.

Created in the 1990s, BINs are a relatively new identifier, and as such they're not as prevalent in NYC's open data landscape as BBLs.

For an excellent comparison of BINs and BBLs, see Jonathan Pichot's excellent NYC School of Open Data 2019 presentation [A Survey of Unique Identifiers in NYC Open Data][pichot-talk] ([Slides][pichot-slides]).

[pichot-talk]: https://www.youtube.com/watch?v=Dhuc4fdIBqc
[pichot-slides]: https://speakerdeck.com/pichot/survey-of-unique-ids-in-nyc-open-data-joins-sorrows-and-surprises

## City Council District

The City Council is the lawmaking body of NYC, on equal footing with the mayor in terms of governing power. Besides legislating, the Council has sole approval power over the city budget, and is the final decision-maker in land use matters. There are 51 City Council members in total, each representing a unique geographical area, called a Council District.

## Community Board / Community District

Community Boards are volunteer-run neighborhood organizations that work on all kinds of issues pertinent to their communities, often working with elected city officials in doing so. Community Board members, ﻿who can be as young as 16﻿, are appointed by Borough Presidents and City Council representatives. They serve two-year terms. There are 59 Community Boards in NYC, each of which represents a unique geographical area, known as a Community District. _Note: as a column header, “Community Board” (which refers to a group of Board members) is often used to mean “Community District” (the geographical area) instead._

## Neighborhood Tabulation Area (NTA)

Neighborhood Tabulation Areas or NTAs, are aggregations of census tracts that are subsets of New York City's 55 Public Use Microdata Areas (PUMAs). Primarily due to these constraints, NTA boundaries and their associated names may not definitively represent neighborhoods. For more info, consult [this map](https://www1.nyc.gov/assets/planning/download/pdf/planning-level/nyc-population/census2010/ntas.pdf) of all NTAs in NYC.

## Public Use Microdata Areas (PUMAs)

PUMAs were created by the Department of City Planning (DCP) to aid city agencies in administering public services, and to support PlaNYC, the thirty-year (2000-2030) sustainability plan for NYC. They’re also used for disseminating American Community Survey (ACS) estimates. PUMAs have a minimum population of 100,000, are aggregated from census tracts, and are either approximate Community Districts, or combinations of Community Districts.
