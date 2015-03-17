## Analyzing Queries

Given a query string, you can analyze its performance by running:

```
\o explain.txt
EXPLAIN (ANALYZE,BUFFERS) {QUERY};
\o
```

Then paste the contents of `explain.txt` into http://explain.depesz.com

**Note**: when running queries with SQLAlchemy, you can get the full SQL query text from the logs.