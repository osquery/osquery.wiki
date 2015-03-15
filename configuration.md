## Deployment

Read the [using osqueryd](https://github.com/facebook/osquery/wiki/using-osqueryd) for basic instructions on managing file-based configurations.

## Extending Configuration

You may distribute configurations in your environment differently than Facebook. To support all environments, the way that osqueryd goes about retrieving configurations is completely pluggable and configurable.

By default, osqueryd will look for a JSON file on disk using the default config plugin: filesystem. If you distribute configurations via something like [Zookeeper](http://zookeeper.apache.org/) or [etcd](https://github.com/coreos/etcd), you need to write a C++ function that can acquire a string of JSON.

Consider the following example, which retrieves config data from an arbitrary API:

```cpp
#include <osquery/config.h>

#include "your/internal/tool/config.h"

namespace osquery {

class InternalConfigPlugin : public ConfigPlugin {
 public:
  osquery::Status genConfig(std::map<std::string, std::string>& config) {
    // Get the JSON content, you may pull from multiple sources.
    internal::ConfigApi api;
    std::string content;
    api.getConfig("namespace/osquery", &content);

    // Use the output map parameter to fill in sources.
    config["default"] = std::move(content);
    return Status(0, "OK");
  }

  virtual ~InternalConfigPlugin() {}
};

REGISTER(InternalConfigPlugin, "config", "internal");
}
```

Essentially, you're just implementing `genConfig`. Once you have added a config plugin, it's automatically built into the available options for `--config_plugin=internal`. This is done by the call to `REGISTER`.