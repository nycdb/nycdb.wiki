## Connecting to NYCDB

You have a few options to connect to the communal instance of NYCDB hosted by the [Housing Data Coalition](https://www.housingdatanyc.org/):

1. Use our hosted SQLPad instance.  This doesn't require installing anything on your laptop and can even be used on a tablet or Chromebook (anything with a web browser).

2. Install a SQL client on your laptop. This gives you more flexibility and customization but does require installing software on your laptop, and configuring it to connect to the communal NYCDB instance.

### Using SQLPad

1. Visit https://sqlpad.justfix.nyc/.  (Make sure you remember the `https`, as `http` doesn't work at the time of this writing!)

2. The login credentials can be found in the [communal NYCDB credentials][] (requires HDC Slack access).

3. You will probably want to click the funky stack-of-pancakes icon to open the handy schema sidebar, as this will make it easier to explore NYCDB:

    > <a href="https://raw.githubusercontent.com/wiki/nycdb/nycdb/sqlpad-schema-pane.png"><img src="https://raw.githubusercontent.com/wiki/nycdb/nycdb/sqlpad-schema-pane.png" width="640"></a>

### Using your own SQL client

1. Choose an SQL client for your operating system. If you're on OS X, a good choice is [Postico](https://eggerapps.at/postico/).  Otherwise, you may want to consider [DBeaver](https://dbeaver.io/).

2. Configure the SQL client to connect to NYCDB using our [communal NYCDB credentials][] (requires HDC Slack access).

## Your first query

One of the key data types in NYC's open data ecosystem is the BBL, or [Borough-Block-Lot](https://github.com/nycdb/nycdb/wiki/Glossary#borough-block-lot-bbl) number. Every building in NYC is on a tax lot that has a ten-digit BBL associated with it.

Find the BBL for a building you care about on [Who Owns What](https://whoownswhat.justfix.nyc/) by entering an address, dragging your mouse across the BBL, and copying it to your clipboard:

> <img src="https://raw.githubusercontent.com/wiki/nycdb/nycdb/wow-bbl-highlight.png">

Now that you have a BBL, you can get all kinds of information about it from NYCDB. For example, if the building has HPD violations associated with it, you can learn more about them with the following SQL query:

```sql
select * from hpd_violations where bbl = '3012380016';
```

## Exploring datasets

Visit the per-dataset wiki pages on the right side of this page for more information on individual datasets.

## Practice SQL Challenges

1. On average, how long does it take for HDP Violations to be issued after inspection?

2. What building in a certain zip code has the highest number of HPD Complaints?

3. Which buildings in NYC have received 421a exemption?

4. Can you solve this [Data Treasure Hunt (PDF)](https://raw.githubusercontent.com/wiki/nycdb/nycdb/Data-Treasure-Hunt.pdf)?

## Learning more SQL

A nice place to learn more SQL, which offers interactive exercises, is [PostgreSQL Exercises](https://pgexercises.com/).

Another option is the Knight Lab's [SQL Murder Mystery](https://mystery.knightlab.com/).

[communal NYCDB credentials]: https://app.slack.com/docs/T473GJ738/FM87GL3UM
