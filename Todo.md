### Todo:


Api usage example:

```
state = observable({
  selectedProjectId: null
})
extendMeteorData(state, {
  projectTodos() {
    return Todos.find({ projectId: this.selectedProjectId })
  }
})
```
or
```
class MyTodos {
    @observable selectedProjectId = null;

    @meteorData get projectTodos() {
      Todos.find({ projectId: this.selectedProjectId })
    }
}
```

And

- a new `autorun` method will be invoked both when mobx reactive data changed or Meteor.Tracker data changed.
- you can not update (even in action) `projectTodos`, but you can invoke Meteor.call in action.