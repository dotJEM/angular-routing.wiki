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

In it self that is not really useful, but the state it self can have views added as well as onEnter/onExit handlers. In order to mimic the functionality of the old angular routing, add a single named view and use a single ui-view directive with that name to target that view.

```javascript
angular.module('phonecat', ['ui.routing']).
  config(['$stateProvider', function($stateProvider) {
  $stateProvider
      .state('phones', { views: { 'main': { template: 'phones.html' } })
      .state('tablets', { views: { 'main': { template: 'tablets.html' } });
}]);
```

And you essentially have a working configuration, in order to activate the states use `$state.goto('phones')` as an example.


