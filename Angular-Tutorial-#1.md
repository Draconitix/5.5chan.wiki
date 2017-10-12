This tutorial will teach you about how to setup a basic module in Angular.js. Then we will create a controller and manipulate the $scope.

### Modules

The module is what all controllers, factories, services, and directives are attached to. The module code looks like this:

```javascript
var app = angular.module('myAppName', ['ngResource']);
```

_'ngResource'_ is a dependency that is being injected into the module.  

### Controllers

A controller is a function which can use factories, services, and directives. It is a like a complex function. Here is what the basic code for controllers looks like:

```javascript
app.controller('controllerName', ['$scope', function($scope){

$scope.books = ['book1', 'book2', 'book3'];

}]);
```

### Linking script with DOM

After creating your main module you have to link it with your HTML document. Here is an example:

```html
<!DOCTYPE html>
<!-- Attaching module to DOM with ng-app attribute -->
<html ng-app="myAppName">

  <head>
    <script src="https://code.angularjs.org/1.6.4/angular.min.js"></script>
    <link rel="stylesheet" href="style.css" />
    <script src="script.js"></script>
  </head>
  <!-- Attaching controller to body with ng-controller attribute -->
  <body ng-controller="controllerName">
    <!-- Using {{ book }} appends the data into the DOM(Specifically in the repeating li element) -->
    <!-- The attribute ng-repeat repeats elements in the DOM for each index in per say a array -->
    <ul><li ng-repeat="book in books">{{ book }}</li></ul>
  </body>

</html>
```

[Sample Code](https://embed.plnkr.co/q0RF5rCNzSx529RZqyfv/)