## Connecting to NYCDB

You have a few options to connect to the communal instance of NYCDB hosted by the [Housing Data Coalition](https://www.housingdatanyc.org/):

1. Use our hosted SQLPad instance.  This doesn't require installing anything on your laptop and can even be used on a tablet or Chromebook (anything with a web browser).

2. Install a SQL client on your laptop. This gives you more flexibility and customization but does require installing software on your laptop, and configuring it to connect to the communal NYCDB instance.

### Using SQLPad

1. Visit https://sqlpad.justfix.nyc/.  (Make sure you remember the `https`, as `http` doesn't work at the time of this writing!)

2. The login credentials are similar to the [communal NYCDB credentials][], but add `@housingdatanyc.org` to the username so it looks like an email address.

### Using your own SQL client

1. Choose an SQL client for your operating system. If you're on OS X, a good choice is [Postico](https://eggerapps.at/postico/).  Otherwise, you may want to consider [DBeaver](https://dbeaver.io/).

2. Configure the SQL client to connect to NYCDB using our [communal NYCDB credentials][].

[communal NYCDB credentials]: https://app.slack.com/docs/T473GJ738/FM87GL3UM
