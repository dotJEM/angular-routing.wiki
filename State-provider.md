The `$stateProvider` follows the interface provided by https://github.com/angular-ui/ui-router for most parts. But `$state` has a great deal of changes.

In addition, thought a `$stateTransitionProvider` one is able to hook into the transitions, and since the `$view` service exists, one can define views etc. through transitions as an alternative if needed.

The implementation at it's core is very different however.

Below is a list of topics covering parts of the State Provider in detail.

* [[Basic Configuration|State Provider - Basic Configuration]]
* [[Hierarchy Configuration|State Provider - Hierarchy Configuration]]
* [[Views|State Provider - Views]]
* [[Routes|State Provider - Routes]]
* [[Transitions|State Provider - Transitions]]
* [[State Service|State Provider - Service]]
* [[State Service|State Provider - Resolve]]