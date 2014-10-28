## Introduction

osquery is designed to work with any environment's existing data infrastructure. Since the problem space of forwarding logs is so well developed, osquery does not implement log forwarding internally. Before proceeding, it's recommended for you to have already read the following wiki pages:

- [Using osqueryd](https://github.com/facebook/osquery/wiki/using-osqueryd)
- [Using internal logging infrastructure](https://github.com/facebook/osquery/wiki/registering-logger-plugins)

In short, the act of forwarding logs and analyzing logs is mostly left as an exercise for the reader. This page offers advice and some options for you to consider, but at the end of the day, you know your infrastructure best and you should make your decisions based on that knowledge.

## Aggregating logs

When it comes to aggregating the logs that osqueryd generates, you have several options. If you use the filesystem logger plugin (which is the default), then you're responsible for shipping the logs off somewhere. There are many open source and commercial products which excel in this area. This section will explore a few of those options.

### Logstash

One of the more popular methods of forwarding logs is with [LogStash](http://www.elasticsearch.org/overview/logstash/).

Logstash enables you to ingest osquery logs with its standard input plugin and then configure any of the extensive list of [outputs plugins][here](http://logstash.net/docs/1.4.2/).

### Splunk

If you use Splunk, you're probably already familiar with the [Splunk Universal Forwarder](http://docs.splunk.com/Splexicon:Universalforwarder). If you have an existing Splunk deployment in your organization, then this is the product for you.

### Fluentd

[Fluentd](http://www.fluentd.org/) is an open source data collector and log forwarder. It's very extensible and many people swear by it.

### Rsyslog

[rsyslog](http://www.rsyslog.com/) is a tried and testing unix log forwarding service. If you're deploying osqueryd in a production linux environment where you don't have to worry about lossy network connections, this may be your best option.

## Analyzing logs

The way in which you analyze logs is very dependent on how you're aggregating logs. At the end of the day, osquery produces results logs in JSON format, so the logs are very easy to analyze on most modern backend log aggregation platforms.

### Logstash

If you're forwarding logs with [LogStash](http://www.elasticsearch.org/overview/logstash/), then you'd probably want to perform your analytics using [Kibana] (http://www.elasticsearch.org/overview/kibana/).

An example Logstash config may look like this:

```

input {
  file {
    path => "/var/log/osqueryosqueryd.results.log"
    type => "osquery_json"
    codec => "json"
  }
}

filter {
   if [type] == "osquery_json" {
      date {
        match => [ "unixTime", "UNIX" ]
      }
   }
}

output {
  stdout {}
  elasticsearch_http {
     host=> "127.0.0.1"
     port=> 9200
   }
}

```

This will send the json formatted logs from the osquery results log, to an elasticsearch instance listening on 127.0.0.1. This can be an ES node at any endpoint address.

LogStash can be configured to use any of the output plugins available [here](http://logstash.net/docs/1.4.2/).



### Splunk

If you're forwarding logs with the [Splunk Universal Forwarder](http://docs.splunk.com/Splexicon:Universalforwarder), then you're most likely going to be doing all of your analytics in Splunk.

### Rsyslog, Fluentd, Scribe, etc

If you're using a log forwarder which has less requirements on how data is stored (ie: Splunk Forwarders require the use of Splunk, etc), then you have many options on how you can interact with osqueryd data. It is recommended that you use whatever log analytics platform that you're comfortable with. 

Many people are very comfortable with [Logstash](http://logstash.net/). If you already have an existing Logstash/Elasticsearch deployment, that is a great option to exercise. If your organization uses a different backend log management solution, osquery should tie into that with minimal effort.