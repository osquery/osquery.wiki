You may distribute configurations in your environment differently than how Facebook distributes configurations. To support many environments, the way that osqueryd goes about retrieving configurations is completely pluggable and configurable.

By default, osqueryd will look for a JSON file on disk. If you distribute configurations via something like [Zookeeper](http://zookeeper.apache.org/), [etcd](https://github.com/coreos/etcd), etc. then you simply need to write a single function in C++ which somehow acquires a string of JSON.

Consider the following example, which retrieves config data from some arbitrary internal API:

```cpp
#include "osquery/config/plugin.h"
#include "internal/config.h"

namespace osquery {

class InternalConfigPlugin : public ConfigPlugin {
 public:
  std::pair<osquery::Status, std::string> genConfig() {
    internal::ConfigeApi api;
    std::string content;
    api.getConfig("osquery/osquery", &content);
    return std::make_pair(Status(0, "OK"), content);
  }

  virtual ~InternalConfigPlugin() {}
};

REGISTER_CONFIG_PLUGIN("internal", std::make_shared<osquery::InternalConfigPlugin>());
}
```

That's it. You're just implementing `genConfig`. Once you add a config plugin, it's automatically built into the available options for `--config_retriever`. This is done by the call to `REGISTER_CONFIG_PLUGIN`. Registering a config plugin is all you need to do to get your config plugin working. No need to edit any source files other that your own!