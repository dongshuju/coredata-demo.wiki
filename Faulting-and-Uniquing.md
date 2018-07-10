* A managed object fault is an instance of the appropriate class, but its persistent variables are not yet initialized.

* A relationship fault is a subclass of the collection class that represents the relationship.

* You can turn a realized object into a fault with the `refreshObject:mergeChanges:` method.

* When an object turns into a fault, its `didTurnIntoFault` method is called. You may implement a custom `didTurnIntoFault` method to perform various housekeeping functions;

* When Core Data turns an object into a fault, key-value observing (KVO) change notifications are sent to the object’s properties.

* Core Data ensures that—in a given managed object context—an entry in a persistent store is associated with only one managed object. The technique is known as uniquing. 