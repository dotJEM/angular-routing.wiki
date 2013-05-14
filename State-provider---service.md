The state service provides a number of methods for accessing states and doing transitions.

* `$state.root`
* `$state.current`
* [`$state.goto(state, params)`](https://github.com/dotJEM/angular-routing/wiki/State-provider---service#goto)
* [`$state.lookup(path)`](https://github.com/dotJEM/angular-routing/wiki/State-provider---service#lookup)
* `$state.reload()`
* `$state.reload(state)`

#### Goto

To transition to another state, use `goto`...

* state: either the full name of a state or a state object (e.g. use `lookup` to get that object).
* params: a set of parameters to use for the state.

If the state has an associated route, that route will be activated and the location with change it the address bar of the browser. It is also important that all parameters are defined for such route, however if the previous state defines any of those, they won't need to be redefined.

#### Lookup

To lookup a state, use `lookup`...

* path: a path to the state that can either be relative to the current state or from the root.
