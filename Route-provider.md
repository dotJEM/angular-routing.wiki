The `$routeProvider` and `$route` are very similar to the existing routing in Angular, and with the use of the legacy layer it is aimed to be 100% backwards compatibly.

# Basic Configuration

In it's basics the configuration of the '$routeProvider' is done in the exact same way as the original version from Angular. And combined with the Legacy module, it should be able to replace any current implementation without having to change anything.

Here is a very basic example of configuring routes.

```javascript
angular.module('phonecat', []).
  config(['$routeProvider', function($routeProvider) {
  $routeProvider.
      when('/phones', { /*.. Parameters for the route ..*/ }).
      when('/phones/:phoneId', { /*.. Parameters for the route ..*/ }).
      otherwise( { redirectTo: '/phones' } );
}]);
```

And when the URL matches any of the above routes a `$routeChangeSuccess` event is raised, just like before. Beyond that this very basic example doesn't do much more.

Pairing this with the `$stateProvider` simply configure each route with the appropriate state to activate.

```javascript
angular.module('phonecat', []).
  config(['$routeProvider', function($routeProvider) {
  $routeProvider.
      when('/phones', { state: 'phones' }).
      when('/phones/:phoneId', { state: 'phones.detail' }).
      otherwise( { redirectTo: '/phones' } );
}]);
```

When using the `$stateProvider` there is an easier way to bind routes to states, but this is covered under the [[State Provider]].

# Parameter Converters



# Decorators

# Case Sensitivity

# A Word on Trailing Slashes

# Legacy Support