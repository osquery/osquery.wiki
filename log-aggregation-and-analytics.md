osquery is designed to work with any environment's existing data infrastructure. Since the problem space of forwarding logs is so well developed, osquery does not implement log forwarding internally. Before proceeding, it's recommended for you to have already read the following wiki pages:

- [Using osqueryd](https://github.com/facebook/osquery/wiki/using-osqueryd)
- [Using internal logging infrastructure](https://github.com/facebook/osquery/wiki/registering-logger-plugins)

## Aggregating logs

When it comes to aggregating the logs that osqueryd generates, you have several options. If you