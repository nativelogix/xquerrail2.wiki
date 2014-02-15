Controllers Modules are XQuery libraries that support interacting with your application.  XQuerrail will route all incoming controller request to your controller library by following the conventions of the controller pattern.  

##Configuring your first controller

Creating a controller is starts by creating a file in your `/application/controller` directory.  The pattern is `**{controller-name}**-controller.xqy`.  Your first controller will require a few imports to ensure all request/responses managed by your controller functions can see the global scope.  The following conventions can be used as a template for creating a controller.

```xquery
xquery version "1.0-ml";
(:Define your namespace and controller name:)
module namespace controller = "http://myapp/demo/controller/my-controller-name";
(:Required Imports:)
import module namespace request = "http://xquerrail.com/request"
    at "/_framework/request.xqy";
import module namespace response = "http://xquerrail.com/response"
    at "/_framework/response.xqy";
(:Each action is a function that takes zero arguments:)
(:Accessing parameters is done through making calls the request:param() function :)
declare function controller:index() {...};
declare function controller:get() {...};
declare function controller:delete() {...};
```

##Accessing Request Methods

[TODO]

##Writing Response output

[TODO]

##Extending/Overriding Scaffolded Controllers.

[TODO]
