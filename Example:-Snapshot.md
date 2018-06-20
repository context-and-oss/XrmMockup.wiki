Scenario
---
As a project gets more and more test. The data setup tends to grow as well and can will end up taking more and more time of the test execution. This is especially true for XrmMockup as all data is created through the service where multiple logical checks and actions are applied and executed.
* Validation of requests
* Privilege checks
* Auto filling of system fields
* Execution of system plugins

Solution
---
In order to reduce the computation time for setting up data, we have added a snapshot feature where the current XrmMockup database can be stored, retrieved, and deleted during run-time. This means that it is only necessary to build the database once and then retrieve the snapshot during initialization of the test. It is even possible to swap between different snapshots during the test.

How
---
The snapshot feature has the following three methods that all takes a string in defining the name of the snapshot:
* **TakeSnapshot**: Takes a snapshot of the XrmMockup database as it currently is at the time of the call
* **RestoreToSnapshot**: Overwrite the current XrmMockup database with the given snapshot
* **DeleteSnapshot**: Deletes the given snapshot

It is necessary to create the data and snapshots during the Assembly Initialization phase as it is the only place to create data only once. Any other places and the data will be created multiple times and render the snapshot feature irrelevant.

[Code Example Coming]