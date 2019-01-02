# JooqClusterStorage
[JooqClusterStorage: 111](https://github.com/cristal-ise/jooqdb/blob/1cb92d738c6b711250302ea8ecab9e38e6d2f14c/src/main/java/org/cristalise/storage/jooqdb/JooqClusterStorage.java#L111)
- `createTables` currently disabled, has to be run separately

# Activity Execution
- For each item an `ItemImplementation` instance is created in the memory.
- When a CORBA call is received, Cristal finds the `ItemImplementation` object for the item and calls `delegatedAction` on it

1. [`ItemImplementation.delegatedAction()`](https://github.com/cristal-ise/kernel/blob/196706c46e7b76c1cb24d4f87b523760c071c042/src/main/java/org/cristalise/kernel/entity/ItemImplementation.java#L226) is invoked for all actions and predefined steps <br/>
The original idea behind `delegated` was that if an authorized agent goes on vacation, he delegates his duties to someone else.
   1. get the Workflow of the item
   1. [`Workflow.requestAction()`](https://github.com/cristal-ise/kernel/blob/618fe12abc80e1db5482843d78c590966608665c/src/main/java/org/cristalise/kernel/lifecycle/instance/Workflow.java#L128)
      1. find the Activity (vertex)
      1. call `Activity.request()` using itself as a **locker** object
      1. [`Activity.request()`](https://github.com/cristal-ise/kernel/blob/d3cc8fd92607e097dd934e4ed9b674cc36cecdd2/src/main/java/org/cristalise/kernel/lifecycle/instance/Activity.java#L172)
         1. find requested Transition
         1. check authorization
         1. check that outcome was given if needed
         1. get new state
         1. [`Activity.runActivityLogic`](https://github.com/cristal-ise/kernel/blob/d3cc8fd92607e097dd934e4ed9b674cc36cecdd2/src/main/java/org/cristalise/kernel/lifecycle/instance/Activity.java#L334)
            1. run extra logic in predefined steps (overridden method in predefined steps)
         1. set new state and reservation
         1. unmarshal Outcome
         1. `History.addEvent()`
         1. `Gateway.getStorage().put()` called for the `outcome`
         1. `Gateway.getStorage().put()` called for the `attachment`
         1. `Gateway.getStorage().put()` called for the `viewpoint`
         1. `Gateway.getStorage().put()` called for the `last` `viewpoint`
         1. `Activity.updateItemProperties()`
         1. `runNext`
         1. `pushJobsToAgents`
   1. store the new workflow if state changed
   1. handle `Erase`
   1. `commit` - called for the Workflow **locker** object: commits all the previous `put()` changes
