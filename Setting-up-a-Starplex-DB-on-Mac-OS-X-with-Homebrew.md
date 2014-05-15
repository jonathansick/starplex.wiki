# Setting up a Starplex DB on Mac OS X with Homebrew

On OS X, either Postgres.app or Homebrew are good ways to run Postgres. However, since we’re using [q3c](https://code.google.com/p/q3c/source/browse/README.q3c) it’s best to install Postgres with [Homebrew](http://brew.sh).

## Homebrew install of Postgres and PostGIS

```
brew update
brew install postgres postgis
```

To avoid the GDAL dependency, you could alternatively run

```
brew install postgis --without-gdal
```

## Configure Postgres

First initialize the database cluster. Start by choosing where to store the database on disk,

```
export PGDATA=path_to_starplex_db
```

And then initialize the cluster:

```
initdb -D $PGDATA
```

Now open $PGDATA/postgresql.conf and change the configurations as necessary. I like to leave postgresql.conf as is, save for appending the line

```
include = 'path/to/jsick_postgresql.conf'
```

which points to my postqresql.conf customizations stored in the separate file. An example of such a file is shown in this [gist](https://gist.github.com/jonathansick/76e38bdda15685fc809c).

## Starting/Stopping Postgres

To start postgres:

```
pg_ctl start -D $PGDATA -l postgres.log
```

Should you need to `restart` or `stop` postgres, you can also run `pg_ctl` with those verbs. E.g.

```
pg_ctl stop -D $PGDATA -l postgres.log
```

## Creating the starplex database

We’ve set up the database *cluster* (i.e. server), but not the database itself.

To do so, run 

```
createdb starplex
```

Next we’ll install the HSTORE and PostGIS extensions. Boot up `psql`

```
psql -U $USER -d starplex -h localhost
```

and run

```
create extension hstore; create extension postgis;
```

## Install q3c

In the regular shell, clone the q3c repository and build q3c:

```
git clone https://code.google.com/p/q3c/
cd q3c
make
make install
```

Back in the `psql` shell, run

```
\i path/to/q3c.sql
```

(obviously the path must be customized to point to `q3c.sql` in your `q3c` clone).

Once you have some data ingested into starplex, don’t forget to setup the indices:

```
CREATE INDEX q3c_catalog_star_idx ON catalog_star (q3c_ang2ipix(ra, dec));
CLUSTER q3c_catalog_star_idx ON catalog_star;
ANALYZE catalog_star;
CREATE INDEX q3c_star_idx ON star (q3c_ang2ipix(ra, dec));
CLUSTER q3c_star_idx ON star;
ANALYZE star;
```