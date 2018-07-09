
### To use Core Data in a multithreaded environment, ensure that:

* Managed object contexts are bound to the thread (queue) that they are associated with upon initialization

* Managed objects retrieved from a context are bound to the same queue that the context is bound to


### Avoiding Problems
* In general, avoid doing data processing on the main queue that is not user-related
* Do not pass NSManagedObject instances between queues, use NSManagedObjectID instead