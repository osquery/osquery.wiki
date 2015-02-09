## osquery SDK and Extensions

An osquery "extension" is a separate executable and running process, built using the osquery SDK, that registers plugins using osquery's Thrift API. 

The same API may be used to access the osquery core Plugins. Every virtual table's query method is exposed using a Thrift API. One may develop arbitrary tools that interact with osquery using the API.

### Thrift API


### Extensions Architecture

osqueryd or osqueryi may be used as an "ExtensionManager", which is a Thrift server bound to a local socket. Processes "Register" a set of ConfigPlugins, LoggerPlugins, or TablePlugins that extend the osquery core features such as adding additional virtual tables.