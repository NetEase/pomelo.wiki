A pomelo project exists two app.js files, one is in game-server directory and the other is in web-server directory.They correspond to the game server and the web server respectively, and each of them is their server's entry. The following app.js configuration reference is only for the game server.

## Entrance of Application Setting

The app.js is the entrance of pomelo project.When using the pomelo command line to create a new project, a default app.js file will be generated according to the basic project information. The main content is as follows:
```javascript
var pomelo = require('pomelo');
var app = pomelo.createApp();

app.set('name', 'nameofproject');
app.set('dirname', __dirname);
app.defaultConfiguration();

app.start();
```
First it creates an application using pomelo; then it should make some basic configurations for the application, including setting application name and directory. After that it makes default configuration of pomelo. These configurations are necessary conditions to create a project, and finally you can start the application.


## Variables and States Setting

Application variables can be accessed through the set and get methods. For example, to access the server object, the specific code is as follows:
```javascript
app.set('server',server);
var server = app.get('server');
```
Application states information can be activated and inactivated by the enable and disable methods. Furthermore, users can call enabled and disabled methods to check states' existence, if exists returns true, otherwise returns false. For example, you want to activate or inactivate application's filter state and check its states' existence, specific code is as follows:

```javascript
app.enable('filter');
app.enabled('filter'); //return true
app.disable('filter');
app.disabled('filter'); //return true
```

Users can load configuration files and services through loadConfig and loadService methods, after loading the file parameters will be mounted directly to the application object. For example to load mysql.json file, the specific code as follows:


```json
{
  "development":
    {
      "host":"127.0.0.1",
      "port":"3306",
      "database":"pomelo" 
    }
}
```

```javascript
app.loadConfig('mysql.json');
var host = app.mysql.host; //return 127.0.0.1
app.loadService('scheduleService');
```

## Rules of Configuration

The server configuration is mainly done by the configure () method, a complete app.configure configuration parameters are as follows:
```javascript
app.configure([env], [serverType], [function]);
```

The first two parameters are optional, the following parameter description:
* env: Runtime environment, can be set to development, production or development | production.
* serverType: Server type, if set this parameter only do initialization on this type of server, otherwise all servers perform initialization function.
* function: The specific initialization operation, the internal can contain any js method.

Some configuration examples are as follows:

### Example One
```javascript
app.configure(function(){
});
```

This configuration will bring all servers under all modes (development / production) into effect.

### Example Two
```javascript
app.configure('development', function(){
});
```

This configuration will only bring all servers under a fixed mode into effect.

### Example Three
```javascript
app.configure('development', 'chat', function(){
});
```

This configuration will only bring chat servers under development mode into effect.

### Initial Content Examples
Users can make different configurations for different servers according to various demands of the application, for example to configure the startup file of mysql in the global
```javascript
app.configure('development|production', function(){
     app.set('mysql', app.get('dirname')+'/config/mysql.json');
});
```
Furthermore you can make configurations on a specific server, such as:

```javascript
var initArea = function(){
   //area init
};
app.configure('development|production', 'area', function(){
     initArea();
});
```

## Load Components
Each component has a life cycle, and it is usually loaded during the initialization of application.
The components of pomelo are as follows: master, monitor, filter, proxy, handler, remote, server, sync and connection, and their main function are as follows:

* master: master component is primarily responsible for starting the master server.
* monitor: monitor component is primarily responsible for starting each server monitor service, the service is responsible for collecting information of servers and regularly pushing the message to the master, maintaining the master server heartbeat connection.
* proxy: proxy component is primarily responsible for generating server rpc client, multiple server processes exist in the system, between different server processes to communicate with each other through rpc call(master server exclude).
* handler: handler component is primarily mainly responsible for loading the file the handler directory of front-end server.
* filter: filter component is primarily responsible for loading the filter for requests service, including the filter after the calling of rpc and pre-filter before the calling of rpc.
* remote: remote component is primarily  responsible for loading the back-end servers, and generates rpc server.
* server: server component is primarily responsible for the start of the front-end server.
* sync: sync component is primarilyresponsible for the start data synchronization module and provide  external data synchronization service.
* connection: connection component is primarily responsible for starting the service of user connection statistical data.

Most of components will be loaded by default.Components loading can use the load method, for example:

```javascript
app.load(pomelo.proxy, [options]);  //[options] optional
```

Users can have custom components depending on the application needs, custom components design can refer to the Custom Component Development Reference.

## Router Configuration

The router is mainly responsible for maintaining the routing information, route calculation, route result cache, switch routing strategies and update routing information according to the application demands. The user can customize different routing rules for different servers, and these can be configured in app.js. Such as chat server configuration routing rules:

```javascript
app.route('chat', routeUtil.chat);
```

Users can define the routing rules for different servers, for example:

```javascript
routeUtil.chat = function(session, msg, app, callback) {
    var chatServers = app.getServersByType('chat'); 
    if (!chatServers) {
     	callback(new Error('can not find chat servers.'));
		return;
    }
    var server = dispatcher.dispatch(session.rid, chatServers);
    callback(null, server.id);
};
```

The callback function returns the id of the server, and here uses the dispatcher on session.rid which just uses the hash processing to do server selection.

## Filter Configuration

When a client request reaches the server, it will be processed by filter chain and handlers, and finally generate a response back to the client. The handler is the business logic implemented, the filter is ready to work and clean-up work to achieve facilitate code modularization and reuse. Pomelo itself provides some filters, users can customize the filter according to the application needs.

* serial： mainly responsible for ensuring that all requests from the client to the server will be sent in order.
```javascript
app.filter(pomelo.filters.serial());
```
* time： mainly responsible for recording requests response time.
```javascript
app.filter(pomelo.filters.time());
```
* timeout: mainly responsible for monitoring requests response time, if the timeout happens it gives a warning.
```javascript
app.filter(pomelo.filters.timeout());
```

## Complete Reference Sample
```javascript
var pomelo = require('pomelo');
var routeUtil = require('./app/util/routeUtil');
/**
 * Init app for client.
 */
var app = pomelo.createApp();
app.set('name', 'chatofpomelo');
app.set('dirname', __dirname);
app.defaultConfiguration();


// app configure
app.configure('production|development', function() {
	// route configures
	app.route('chat', routeUtil.chat);
	app.route('connector', routeUtil.connector);
        
        // remote configures
	app.set('remoteConfig', {
		cacheMsg: true, 
		interval: 30
	});

        // filter configures
	app.filter(pomelo.filters.timeout());	
       
       // mysql configures
        app.loadConfig('mysql', app.get('dirname') + '/config/mysql.json');
});

// start app
app.start();

```