This tutorial will teach you about how to setup a basic module in Angular.js. Then we will create a controller and manipulate the $scope.

### Modules

The module is what all controllers, factories, services, and directives are attached to. The module code looks like this:

`var app = angular.module('myAppName', ['ngResource'])`

_'ngResource'_ is a dependency that is being injected into the module.  

https://embed.plnkr.co/q0RF5rCNzSx529RZqyfv/