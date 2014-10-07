osqueryd's application logs are always logged to the filesystem. If you want to aggregate these logs, use your favorite traditional host log aggregation solution (rsyslog, logstash, etc).

osqueryd's results logs are designed to be much more configurable. By default, your results log is logged to disk, right next to your application logs. In order to support various levels of infrastructure complexity, osquery exposes a plugin interface which allows you to specify, at runtime, what osquery should do with results log items. For many environments, the best way to approach logging is by logging directly to the filesystem. This is why the default logging plugin is filesystem.

If you're fancy and use something like [scribe](https://github.com/facebookarchive/scribe), [flume](http://flume.apache.org/), etc. to log at scale in your environment, then you simply need to write a single function in C++ which logs an arbitrary string however you'd like it to.

Consider the following example for logging results to the application's info log:

```cpp
#include "osquery/logger/plugin.h"
#include <glog/logging.h>

namespace osquery {

class GlogPlugin : public LoggerPlugin {
 public:
  Status logString(const std::string& message) {
    LOG(INFO) << message;
    return Status(0, "OK");
  }

  virtual ~GlogPlugin() {}
};

REGISTER_LOGGER_PLUGIN("glog", std::make_shared<osquery::GlogPlugin>());
}
```

That's it. You're just implementing `logString`. Once you add a logger plugin, it's automatically built into the available options for `--log_receiver`. This is done by the call to `REGISTER_LOGGER_PLUGIN`. Registering a logger plugin is all you need to do to get your logger plugin working. No need to edit any source files other that your own!