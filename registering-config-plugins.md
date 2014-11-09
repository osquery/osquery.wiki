## Introduction

For details on how osqueryd schedules queries and loads information from a config, see [[using-osqueryd|using-osqueryd]]

The basic configuration for osqueryd is a JSON file. This developer tutorial will walk through the JSON config plugin as a demonstration for creating new config inputs.

### Filesystem config

```cpp
## Note 1: REQUIRED includes
#include "osquery/config/plugin.h"
#include "osquery/flags.h"

namespace osquery {

## Note 2: Setup any invocation arguments
DEFINE_osquery_flag(string, config_path, "osquery.conf", "Path to config");

## Note 3: Inherit from ConfigPlugin
class FilesystemConfigPlugin : public ConfigPlugin {
 public:
  virtual std::pair<osquery::Status, std::string> genConfig() {
    std::string config;

    std::ifstream config_stream(FLAGS_config_path);

    config_stream.seekg(0, std::ios::end);
    config.reserve(config_stream.tellg());
    config_stream.seekg(0, std::ios::beg);

    config.assign((std::istreambuf_iterator<char>(config_stream)),
                  std::istreambuf_iterator<char>());

    ## Note 4: Return an osquery Status and JSON encoded config.
    return std::make_pair(Status(0, "OK"), config);
  }
};

## Note 5: Register the plugin
REGISTER_CONFIG_PLUGIN("filesystem",
                       std::make_shared<osquery::FilesystemConfigPlugin>());
}
```

There are 5 parts of a config plugin.

- Include the plugin macros as well as command line argument macros.
- If you config requires customization expose it as arguments.
- Inherit from `ConfigPlugin` and implement: `std::pair<osquery::Status, std::string> genConfig()`.
- Return an osquery status and JSON-encoded string.
- Register the plugin using a string-identifier.

The filesystem plugin is very very since the config plugin architecture expects config plugins to yield valid JSON. 

## Using the plugin

Add the source to `./osquery/config/plugins/CMakeLists.txt` and it will be compiled and linked.

Now when starting `osqueryd` you may use `--config-retriever=yourconfigpluginname` where the name is the string identifier used in `REGISTER_CONFIG_PLUGIN`.