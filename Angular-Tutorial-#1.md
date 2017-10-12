This tutorial will teach you about how to setup a basic module in Angular.js. Then we will create a controller and manipulate the $scope.

### Modules

The module is what all controllers, factories, services, and directives are attached to. The module code looks like this:

`var app = angular.module('myAppName', ['ngResource']);`

_'ngResource'_ is a dependency that is being injected into the module.  

### Controllers

A controller is a function which can use factories, services, and directives. It is a like a complex function. Here is what the basic code for controllers look like:

`app.controller('controllerName', ['$scope', function($scope){`
`                                                      `
`$scope.books = ['book1', 'book2', 'book3'];`
`                                                      `
`}]);`

https://embed.plnkr.co/q0RF5rCNzSx529RZqyfv/