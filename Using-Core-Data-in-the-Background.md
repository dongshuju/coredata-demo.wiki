
### Initializing and Configuring Contexts
```
NSManagedObjectContext *moc = [[NSManagedObjectContext alloc] initWithConcurrencyType:<#type#>];
//Type: NSMainQueueConcurrencyType/NSPrivateQueueConcurrencyType
```

### Main Queue and Private Queue Contexts

* A main queue context (as defined by a NSMainQueueConcurrencyType) is specifically for use with your application interface and can only be used on the main queue of your app.

* A private queue context (as defined by a NSPrivateQueueConcurrencyType) creates its own queue upon initialization and can be used only on that queue. Because the queue is private and internal to the NSManagedObjectContext instance, `it can only be accessed through the performBlock: and the performBlockAndWait: methods`.


### To use Core Data in a multithreaded environment, ensure that:

* Managed object contexts are bound to the thread (queue) that they are associated with upon initialization

* Managed objects retrieved from a context are bound to the same queue that the context is bound to


### Avoiding Problems
* In general, avoid doing data processing on the main queue that is not user-related
* Do not pass NSManagedObject instances between queues, use NSManagedObjectID instead