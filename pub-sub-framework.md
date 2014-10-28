## Introduction

Most of osquery's [virtual tables](creating-a-new-table) are generated when an SQL statement requests data. For example, the [time](https://github.com/facebook/osquery/blob/master/osquery/tables/utility/time.cpp) gets the current time and returns it as a single column. So whenever a call selects data from time, e.g., `SELECT * from time;` the current time of the call will return. 

From an operating systems perspective, query-time synchronous data retrieval is lossy. Consider the [processes](https://github.com/facebook/osquery/blob/master/osquery/tables/system/linux/processes.cpp) table: if a process like `ps` runs for a fraction of a moment there's no way `SELECT * from processes;` will ever include the details. 

To solve for this osquery exposes a [pubsub framework](https://github.com/facebook/osquery/tree/master/osquery/events) for aggregating operating system information asynchronously at event time, storing related event details in the osquery backing store, and performing a lookup and report at query time. This reporting pipeline is much more complicated than typical query-time virtual table generation. The time of event, storage history, and applicable (final) virtual table data information must be carefully considered. As events occur the rows returned by a query will compound, as such selecting from an event-based virtual table generator should always include a time range. 

## Architecture

An osquery event publisher is a combination of a threaded run loop and event storage abstraction. The publisher loops on some selected resource or uses operating system APIs to register callbacks. The loop or callback introspects on the event and sends it to every appropriate subscriber. An osquery event subscriber may instruct a publisher, save published data, and must react to a query by returning appropriate data. 

The pubsub runflow is exposed as a publisher `setUp()`, a series of `addSubscription(const SubscriptionRef)` by subscribers, a publisher `configure()`, and finally a new thread scheduled with the publisher's `run()` static method as the entrypoint. For every event the publisher receives it will loop through every `Subscription` and call `fire(const EventContextRef, EventTime)` to send the event to the subscriber.  

## Example: inotify

Filesystem events are the simplest example, let's consider Linux's inotify framework. [`osquery/events/linux/inotify.cpp`](https://github.com/facebook/osquery/blob/master/osquery/events/linux/inotify.cpp) is exposed as an osquery publisher. 

There's an array of yet-to-be-implemented uses of the inotify publisher, but a simple example includes querying for every change to `/etc/passwd`. The [`osquery/tables/events/linux/passwd_changes.cpp`](https://github.com/facebook/osquery/blob/master/osquery/tables/events/linux/passwd_changes.cpp) table uses a pubsub subscription and implements a subscriber.

## Development

### Event Subscribers

Let's continue to use the inotify event publisher as an example. And let's implement a table that reports new files created in `/etc/`. The first thing we need is a [table spec](creating-a-new-table):

```python
table_name("new_etc_files")
schema([
    Column(name="path", type="std::string"),
    Column(name="time", type="std::string"),
])
implementation("new_etc_files@NewETCFilesEventSubscriber::genTable")
```

Now with the simplest table spec possible, we need to write `NewETCFilesEventSubscriber`!

```cpp
#include "osquery/database.h"
#include "osquery/events/linux/inotify.h"

namespace osquery {
namespace tables {

class NewETCFilesEventSubscriber : public EventSubscriber {
  DECLARE_EVENTSUBSCRIBER(NewETCFilesEventSubscriber, INotifyEventPublisher);

 public:
  void init();
};
```

Done! Well, not exactly. Using the `DECLARE_EVENTSUBSCRIBER` macro will add boilerplate methods for generating publisher-appropriate subscriptions and receiving appropriate event structures when an event is fired. This subscriber will do nothing since it hasn't given the publisher a subscription nor set up a callback to save appropriate events. To create a subscription we must know more about the publisher, for inotify we must create a [`INotifySubscriptionContext`](https://github.com/facebook/osquery/blob/master/osquery/events/linux/inotify.h) then subscribe to the publisher using this context and a callback.

Let's implement `NewETCFilesEventSubscriber::init()` to add the subscription:

```cpp
void PasswdChangesEventSubscriber::init() {
  auto mc = INotifyEventPublisher::createSubscriptionContext();
  mc->path = "/etc";
  mc->recursive = true;
  mc->mask = IN_CREATE;
  BIND_CALLBACK(Callback, mc);
}
```

The final line in `init()` binds the subscription context to a callback, which we haven't defined or implemented. Let's modify the subscriber to include this callback:

```cpp
class NewETCFilesEventSubscriber : public EventSubscriber {
  DECLARE_EVENTSUBSCRIBER(NewETCFilesEventSubscriber, INotifyEventPublisher);
  DECLARE_CALLBACK(Callback, INotifyEventContext);

 public:
  void init();
  Status Callback(const INotifyEventContextRef ec);
};
```

The `DECLARE_CALLBACK` macro includes more boilerplate code so the subscriber can implement a static method the publisher can call into and provide the appropriate event structure. This macro does NOT include the method definition, though it could, to maintain code readability and understanding.

Now the call to `BIND_CALLBACK` is meaningful: If the publisher generates an event and the event details match the subscription request details, e.g., `mc->path = "/etc";`, `mc->recursive = true;`, `mc->mask = IN_CREATE;`, or new files all subfolders within `/etc`.

Finally, we must implement the callback. The callback is responsible for turning the event information into an osquery `Row` data structure and saving that to the backing store. Such that, at query time the rows can be fetched and returned to the caller.

```cpp
Status NewETCFilesEventSubscriber::Callback(const INotifyEventContextRef ec) {
  Row r;
  r["path"] = ec->path;
  r["time"] = ec->time_string;
  add(r, ec->time);
  return Status(0, "OK");
}
```

Simple. Notice that `ec->time_string` provides a string-formatted time to remove casting too.