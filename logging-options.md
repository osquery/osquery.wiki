## Application logs

## Results logs

In order to support various levels of infrastructure complexity, osquery exposes a plugin interface which allows you to specify, at runtime, what osquery should do with results log items. For many environments, the best way to approach logging is by logging directly to the filesystem. This is why the default logging plugin is filesystem.



Different plugins can individually define command-line arguments. For example, if you use the filesystem logging receiver (which is the default), then you can also specify `--log_dir` to specify where your logs should go. If you use a different plugin for your results log, it should be noted that application logs will always be logged to the filesystem and are not configurable at the time of this writing (October 1, 2014). You can always use `--log_dir` to configure 