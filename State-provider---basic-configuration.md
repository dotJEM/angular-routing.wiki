Configuration of the `$stateProvider` is very similar to the way the `$routeProvider` is configured using `when`, except you use `state` and the first argument is a name of the state rather than a `route`.

Here is a very basic example of configuring states.

```javascript
angular.module('phonecat', ['ui.routing']).
  config(['$stateProvider', function($stateProvider) {
  $stateProvider
      .state('phones', { /*.. Parameters for the state ..*/ })
      .state('tablets', { /*.. Parameters for the state ..*/ });
}]);
```

In it self that is not really useful, but the state it self can have views added as well as onEnter/onExit handlers.

