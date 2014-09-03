# Welcome to osquery

osquery is a *nix based instrumentation system that makes host-based monitoring both performant and intuitive.

osquery exposes an operating system as a relational database which allows you to write SQL-based queries to explore operating system data. With osquery, SQL tables represent abstract concepts such as

- running processes
- loaded kernel modules
- open network connections

Consider the following SQL query:

```
osquery> SELECT path
    ...> FROM processes
    ...> WHERE pid
    ...> IN (
    ...>   SELECT DISTINCT pid
    ...>   FROM listening_ports
    ...>   WHERE address = '0.0.0.0'
    ...> );

+-----------------------------------------------------------------------------------+
| path                                                                              |
+-----------------------------------------------------------------------------------+
| /Applications/Spotify.app/Contents/MacOS/Spotify                                  |
| /Applications/Xcode.app/Contents/Developer/Library/Xcode/Tools/XcodeDeviceMonitor |
------------------------------------------------------------------------------------+
```

These queries can be performed on an ad-hoc basis to explore operating system state or via a scheduler in order to identify known-good or known-bad states across a distributed set of hosts.

## Features

## Getting Started

## Project History

## Links

## Contact