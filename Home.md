### Todo:


Api usage example:

```
state = observable({
  selectedProjectId: null
})
state.extendMeteorData({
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

- new `autorun` method will be invoked both when mobx reactive data changed or Meteor.Tracker data changed.
- you can not update (even in action) `projectTodos`