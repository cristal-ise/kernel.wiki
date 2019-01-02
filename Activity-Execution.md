[JooqClusterStorage: 111](https://github.com/cristal-ise/jooqdb/blob/1cb92d738c6b711250302ea8ecab9e38e6d2f14c/src/main/java/org/cristalise/storage/jooqdb/JooqClusterStorage.java#L111)
- `createTables` currently disabled, has to be run separately

- For each item an `ItemImplementation` instance is created in the memory.
- When a CORBA call is received, Cristal finds the `ItemImplementation` object for the item and calls `delegatedAction` on it

- [`ItemImplementation.requestAction()`](https://github.com/cristal-ise/kernel/blob/196706c46e7b76c1cb24d4f87b523760c071c042/src/main/java/org/cristalise/kernel/entity/ItemImplementation.java#L218)
`requestAction` is invoked for every action
  - [`ItemImplementation.delegatedAction()`](https://github.com/cristal-ise/kernel/blob/196706c46e7b76c1cb24d4f87b523760c071c042/src/main/java/org/cristalise/kernel/entity/ItemImplementation.java#L226) `delegatedAction` is invoked for all actions and predefined steps <br/>
  The original idea behind `delegated` was that if an authorized agent goes on vacation, he delegates his duties to someone else.
    - get the workflow
    - [`Workflow.requestAction()`](https://github.com/cristal-ise/kernel/blob/618fe12abc80e1db5482843d78c590966608665c/src/main/java/org/cristalise/kernel/lifecycle/instance/Workflow.java#L128)
      - [`Activity.request()`](https://github.com/cristal-ise/kernel/blob/d3cc8fd92607e097dd934e4ed9b674cc36cecdd2/src/main/java/org/cristalise/kernel/lifecycle/instance/Activity.java#L172)
      - this will find the Activity (vertex) and call its `request` method
    - store the new workflow if state changed
    - handle `Erase`
    - `commit`
