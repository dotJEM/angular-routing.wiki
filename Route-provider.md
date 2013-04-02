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

### With States
Using this with the `$stateProvider` simply configure each route with the appropriate state to activate.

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

### With Legacy
Using this with the Legacy module, the old way of configuring templates and controllers become possible, and this will work with the `ng-view` directive. Where as the `$viewProvider` uses the new `ui-view` directive instead. 

```javascript
angular.module('phonecat', []).
  config(['$routeProvider', function($routeProvider) {
  $routeProvider.
      when('/phones', {templateUrl: 'partials/phone-list.html', controller: PhoneListCtrl}).
      when('/phones/:phoneId', {templateUrl: 'partials/phone-detail.html', controller: PhoneDetailCtrl}).
      otherwise({redirectTo: '/phones'});
}]);
```
# Parameter Converters

Parameter support has been extended so they now support what is called converters. Converters can provide two things.

1. Parameters can be validated already, which means that different parameters values can actually target different routes.
2. Parameters can be converted before they are passed on from the route provider.

In order to use these new features, a new syntax for parameters has to be used, this means that we use curly brackets (`{}`) for parameters that uses anything else than the standard converter, for regular parameters the colon syntax still works (`:`).

### Number Converter

In the example above, we might want the `phoneId` only to match numbers. In order to do so we can use the new syntax with a converter instead.

```javascript
angular.module('phonecat', []).
  config(['$routeProvider', function($routeProvider) {
  $routeProvider.
      when('/phones', { state: 'phones' }).
      when('/phones/{num:phoneId}', { state: 'phones.detail' }).
      otherwise( { redirectTo: '/phones' } );
}]);
```

Here we state that the `phoneId` should be converted using the `num` converter, which is a pre-registered converter and short for `number`.

Now if we go to `/phones/fubar` we won't match the route and get redirected to `phones`

### Regular Expression Converter

Another pre-registered converter is the `regex` converter, which is short for Regular Expression, since this converter needs a regular expression to match the parameter against, we have to provide that as a parameter to the converter as demonstrated below:

```javascript
angular.module('phonecat', []).
  config(['$routeProvider', function($routeProvider) {
  $routeProvider.
      when('/phones', { state: 'phones' }).
      when('/phones/{regex(^ph-[0-9]*$):phoneId}', { state: 'phones.detail' }).
      otherwise( { redirectTo: '/phones' } );
}]);
```

Here we say that the `phoneId` must match the regular expression `^ph-[0-9]*$` in order to activate the route. An alternative to the above is to use: `{regex( { "exp" : "^ph-[0-9]*$", "flags": "i" } ):phoneId}` which allows us to provide flags for the regular expression as well, and in this case make it case-insensitive

### Custom Converters

It is also possible to create your own converters. To do this, use the `convert` function on the `$routeProvider`. Bellow is shown how the to pre-registered converters are added. 

```javascript
angular.module('phonecat', []).
  config(['$routeProvider', function($routeProvider) {
  $routeProvider.
      .convert('num', function() {
              return function(param) {
                  var accepts = !isNaN(param);
                  return {
                      accept: accepts,
                      value: accepts ? Number(param) : 0
                  };
              }
          });
      .convert('regex', function(arg) {
              var exp,
                  flags = '',
                  regex;

              if (isObject(arg) && isDefined(arg.exp)) {
                  exp = arg.exp;
                  if (isDefined(arg.flags))
                      flags = arg.flags;

              } else if (isString(arg) && arg.length > 0) {
                  exp = arg;
              } else {
                  throw new Error("The Regular-expression converter was not initialized with a valid object.");
              }

              regex = new RegExp(exp, flags);
              return function(param) {
                  var accepts = regex.test(param);
                  return {
                      accept: accepts,
                      value: accepts ? regex.exec(param) : null
                  };
              }
          });
      .convert('', function() { return function(param) { return true; }; });
}]);
```


# Decorators

# Case Sensitivity

# A Word on Trailing Slashes

# Legacy Support