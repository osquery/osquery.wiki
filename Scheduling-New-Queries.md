## Adding a new scheduled query

All scheduled queries go in osquery.conf. Assuming the table is created, an entry looks like this:

```
{
  "scheduledQueries": [
    {
      "name": "listening_ports",
      "query": "SELECT DISTINCT 
        process.name, 
        listening.port, 
        process.pid
      FROM processes AS process
      JOIN listening_ports AS listening
      ON process.pid = listening.pid
      WHERE listening.address = '0.0.0.0';",
      "interval": 1
    }
  ]
}
```

Intervals are in seconds.

## A note on scheduled vs. ad-hoc queries

Unlike most SQL paradigms, a scheduled query on osquery does not return the full results of the query as-is. Instead, it returns the difference in the results between the last time the query was run and the current query. If there was no difference, nothing gets logged. If there was a difference, a diffResult gets logged and you can see the rows that were added and/or removed.

If, at query time, you want the entire current state of the machine with respect to the current query and table, regardless of previous queries that were run, you will need to run an ad-hoc query.