As stated under the basic configuration, the new `$routeProvider` ships with a `legacy module` that enables the old style routing and use of `ng-view`.

Simply load the `ui.routing.legacy` module as well

```javascript
angular.module('phonecat', ['dotjem.routing', 'dotjem.routing.legacy']).
  config(['$routeProvider', function($routeProvider) {
  $routeProvider
      .when('/phones', {
          templateUrl: 'partials/phone-list.html',
          controller: PhoneListCtrl})
      .when('/phones/:phoneId', {
          templateUrl: 'partials/phone-detail.html',
          controller: PhoneDetailCtrl})
      .otherwise({redirectTo: '/phones'});
}]);
```

This should enable big existing web-applications to migrate a bit at a time.