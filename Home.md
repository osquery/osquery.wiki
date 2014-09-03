# Welcome to osquery

osquery is a *nix based instrumentation system that makes host-based monitoring both performant and intuitive.

osquery exposes an operating system as a relational database which allows you to write SQL-based queries to explore operating system data. With osquery, SQL tables represent abstract concepts such as

- running processes
- loaded kernel modules
- open network connections

Consider the following SQL query:

```sql
 SELECT name, pid
 FROM processes
 WHERE pid
 IN (
   SELECT DISTINCT pid
   FROM listening_ports
   WHERE address = '0.0.0.0'
```
```
osquery> SELECT name, pid
    ...> FROM processes
    ...> WHERE pid
    ...> IN (
    ...>   SELECT DISTINCT pid
    ...>   FROM listening_ports
    ...>   WHERE address = '0.0.0.0'
    ...> );

+-----------+---------+
| name      | pid     |
+-----------+---------+
| Spotify   | 26267   |
+-----------+---------+
```

These queries can be:
- performed on an ad-hoc basis to explore operating system state
- executed via a scheduler to monitor operating system state across a distributed set of hosts over time
- launched from custom applications using osquery APIs

## Features

## Getting Started

## Project History

## Links

## Contact