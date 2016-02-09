## Basic idea
Cryptocontent is designed to work without a trusted third party by synchronizing
data over one or more encrypted files over different hosting or file sharing
providers. To allow complex objects being synchronized in this way,
Cryptocontent uses an event based log - similar to a database transaction log.

## Reasons for this approach
Our goal is to provide a mode of synchronization that is simple, fast, low on
bandwidth, as generic as possible and working with multiple devices. To achieve
these goals without using a server, we are using an event based log that is
mimicking some database functionality (i.e. create, update, delete). This
eases the solving of merge conflicts, works faster and has lower bandwidth than
using serialized objects. ***It should also allow synchronization for all
data than can be converted to json?* **

[[Eventlog]]

### Sanitation
To keep the shared log as small as possible, the master device will regularly
sanitize the shared log. This means that a certain number of lines will be
transferred from the shared log to a backup log at certain time intervals. If
a device has not been synchronized for a long period of time it can check if it
needs to read from the backup log first by comparing its saved timestamp from
its last update with the timestamp of the backup log.