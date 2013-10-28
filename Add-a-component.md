Pomelo core is composed by a series of loosely-coupled component, and we can also implement our own component to support our specific functionality. For our example application chat, Here we try to add an additional component to it, aiming to demonstrate how to add a component to  pomelo without concerning about the actual functionality of this component. Well, traditionally, we add a component `HelloWorld` to pomelo, which will print "HelloWord" periodically to console, and make this component be loaded only on the master server.

chat application
=============

The code is in branch `add-component`, use the following command to switch:

    $ git checkout add-component

* First, create file component/HelloWorld.js in the directory game-server/app, the content of HelloWorld.js is shown below:

```javascript

// components/HelloWorld.js
module.exports = function(app, opts) {
  return new HelloWorld(app, opts);
};

var DEFAULT_INTERVAL = 3000; // print cycle

var HelloWorld = function(app, opts) {
  this.app = app;
  this.interval = opts.interval | DEFAULT_INTERVAL;
  this.timerId = null;
};

HelloWorld.name = '__HelloWorld__';

HelloWorld.prototype.start = function(cb) {
  console.log('Hello World Start');
  var self = this;
  this.timerId = setInterval(function() {
    console.log (self.app.getServerId() + ": Hello World!");
  }, this.interval);
  process.nextTick (cb);
}

HelloWorld.prototype.afterStart = function(cb) {
  console.log ('Hello World afterStart');
  process.nextTick (cb);
}

HelloWorld.prototype.stop = function(force, cb) {
  cosole.log ('Hello World stop');
  clearInterval (this.timerId);
  process.nextTick (cb);
}

```

There are several callback should be defined for a component, start, afterStart and stop, which are used to manage the component's lifecycleby pomelo. For the component startup , pomelo always first call its load provided for each component function start , when all call finished, only to call it loads each component of afterStart method, where the call is always in order . In afterStart , some work needs to be placed on a global -ready done here , because the call afterStart , when all component 's start now call completed. stop for the end of the program on the component is used to clean up . Although our example is very simple, but illustrates how pomelo customize your own component, and use . We HelloWorld which enabled the start of a timer at regular intervals to console print a HelloWorld. Then stop in to close it

* Then, make master server load this component, the code is as follows:

```javascript
// app.js
var helloWorld = require ('./app/components/HelloWorld');

app.configure ('production|development', 'master', function() {
  app.load (helloWorld, {interval: 5000});
});

```
Well, we implement a simple component, to understand how to implement your own custom component, of course, this component is very simple , nor what practical significance, but it is a complete component, a complete life- cycle management , we adopted this examples have learned component to create and load.

Some notes
==========

* Defined here HelloWorld component in a factory is being exported out of the function , rather than an object . When the app loads component , if it is a factory function , then the app will own context information as well as behind opts passed as a parameter to this function , use the return value of this function as a component object. Similarly, you can directly module.exports assigned to an object , in that case , it can be used directly instead of calling the factory function , but so lost and the specific configuration parameters using the app , not flexible enough , so use the factory method is a way of good choice .

* For start and afterStart execution , pomelo always executed sequentially by pressing the start after all component only after the component in order to perform all the afterStart, so you can afterStart need to execute some other component can be performed only after the implementation of the start logic.

* In fact , pomelo entire run of the application process can be considered a component of the management of its life cycle , pomelo all functions through its built-in component to achieve. Users can easily customize your own component, and then load into it, so it is easy to realize the pomelo expansion.

Summary
===========

In this section, we give the chat application " superfluous " like adding a HelloWorld component, so that you can better understand how to customize your own component, and load it. pomelo framework is very flexible , has good scalability, from our example, we can see , can easily be extended to pomelo . pomelo can not only extend component, pomelo also provides a flexible and scalable server monitoring management framework [ Next ] ( increase admin-module " add admin-module"), we will give our chat application to add a control module, let the application server automatically reported to master their own local time , an example of how the pomelo in order to customize their own monitoring and management modules.Add a component
