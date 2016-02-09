The event log consists of multiple [[entries|eventlog-entry]].

Cryptocontent uses two different logs locally for performance reasons and a single log which is shared among devices.
Locally there is the [[local log|eventlog-local-log]] and the [[remote log|eventlog-remote-log]], the log that's shared among the devices and stored externally is called [[shared log|eventlog-shared-log]].

## Class
![Eventlog Class Diagram](https://raw.githubusercontent.com/archmalet/cryptocontent/master/doc/eventlog_class.png)

### Listpointers
A HashMap with the ID of each device as key and the last known update of that device as value. This allows a device to quickly check where it has to add it's newly made changes.

### Events
A LinkedList of events consisting of a timestamp and an [[event entry|eventlog-entry]].

### add(timestamp, event): void
Adds an [[event entry|eventlog-entry]] with a timestamp to [[events|eventlog#events]].

### remove(index): Event
Removes an [[event entry|eventlog-entry]] from [[events|eventlog#events]] at the given index and returns the removed [[event entry|eventlog-entry]].

### insertAt(index, timestamp, event): void
Same as [[add|eventlog#addtimestamp-event-void]] but at a certain index.

### get(index): Event
Returns the [[event entry|eventlog-entry]] at the given index.

### get(timestamp): Event
Returns the [[event entry|eventlog-entry]] at the given timestamp.

### getFrom(index): LinkedList<Timestamp, Event>
Returns all the [[event entries|eventlog-entry]] in [[events|eventlog#events]] from the given index to the last element.

### addPointer(deviceid, int): void
Adds a pointer to [[listpointers|eventlog#listpointers]] consisting of the ID of the device and the position of the device in [[events|eventlog#events]].

### removePointer(deviceid): int
Removes the entry for the given device from [[listpointers|eventlog#listpointers]] and returns the removed index.

### static merge(log1, log2): Eventlog
Returns a new Eventlog consisting of the merged version of log1 and log2. This means that the events in log1 and log2 are now in one List and ordered by their timestamp.

## Basic Synchronization
1. Merge local log to hold just the create events for the objects with all
parameters set to their latest update. Delete them from the log if they have
been deleted.
2. Merge update events in the remote log and/or remove all update events for
objects that have been deleted at a later point in the session.
3. Try to get a timed lock on the server
4. Download shared log
5. Search backwards in shared log for timestamp of last saved synchronization
event.
6. Insert remote log events line by line in the correct order, so the shared log
is correctly ordered by the timestamp. *Is this useful?*
7. Add all events from local log to the bottom of the shared log.
8. Upload shared log
9. Remove timed lock
10. Update data structure according to shared log.

## Example
In this example we create 2 objects locally and make updates on 3 remote objects.

### Creation of local objects

| Local Log | Remote Log | Shared Log |
|---|---|---|
| C 1234:object data | | |
| C 1235:object data | | |

## Update operations on remote objects

| Local Log | Remote Log | Shared Log |
|---|---|---|
| C 1234:object data | *TS_1* U 2236:changed params | |
| C 1235:object data | *TS_2* U 4377:changed params | |
| | *TS_3* U 1444:changed params | |
| | *TS_4* U 2236:changed params | |

### Operations on local objects

| Local Log | Remote Log | Shared Log |
|---|---|---|
| C 1234:object data | *TS_1* U 2236:changed params | |
| C 1235:object data | *TS_2* U 4377:changed params | |
| U 1234:changed params | *TS_3* U 1444:changed params | |
| U 1235:changed params | *TS_4* U 2236:changed params | |
| U 1234:changed params | | |
| D 1235: | | |

### Merge Local Log
Object 1235 has been deleted at the end, so we don't need to create it. Creation
of object 1234 has been changed to reflect the later updates.

| Local Log | Remote Log | Shared Log |
|---|---|---|
| C 1234:updated object data | *TS_1* U 2236:changed params | |
| | *TS_2* U 4377:changed params | |
| | *TS_3* U 1444:changed params | |
| | *TS_4* U 2236:changed params | |

### Merge Remote Log

| Local Log | Remote Log | Shared Log |
|---|---|---|
| C 1234:updated object data | *TS_2* U 4377:changed params | |
| | *TS_3* U 1444:changed params | |
| | *TS_4* U 2236:changed params | |

### Retrieve Shared Log
*TS_S* represents the last saved timestamp of our device, so we are only
interested in lines below this line.

| Local Log | Remote Log | Shared Log |
|---|---|---|
| C 1234:updated object data | *TS_2* U 4377:changed params | *TS_S* U 4377:changed params|
| | *TS_3* U 1444:changed params | *TS_5* U 2236:changed params |
| | *TS_4* U 2236:changed params | *TS_6* U 1515:changed params|

### Merge Remote Log and Shared Log
Imagine the following timestamp order (smaller timestamps occurred first): TS_2
< TS_3 < TS_5 < TS_6 < TS_4

| Local Log | Remote Log | Shared Log |
|---|---|---|
| C 1234:updated object data | | *TS_S* U 4377:changed params|
| | | *TS_2* U 4377:changed params |
| | | *TS_3* U 1444:changed params |
| | | *TS_5* U 2236:changed params |
| | | *TS_6* U 1515:changed params|
| | | *TS_4* U 2236:changed params |

### Merge Local Log and Shared Log
Timestamp order: TS_2 < TS_3 < TS_5 < TS_6 < TS_4 < TS_7

| Local Log | Remote Log | Shared Log |
|---|---|---|
| | | *TS_S* U 4377:changed params|
| | | *TS_2* U 4377:changed params |
| | | *TS_3* U 1444:changed params |
| | | *TS_5* U 2236:changed params |
| | | *TS_6* U 1515:changed params|
| | | *TS_4* U 2236:changed params |
| | | C 1234:updated object data |