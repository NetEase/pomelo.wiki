## Summary of startup procedure

The startup model diagram of Pomelo is as follow:

![start_model](http://pomelo.netease.com/resource/documentImage/start_model.png)

## Startup Entrance

The file app.js in game-server directory is the entrance of project which you develop with Pomelo. The startup code in app.js is as follow:

```javascript
var pomelo = require('pomelo');
var app = pomelo.createApp();
app.set('name', 'nameofproject');
app.defaultConfiguration();
app.start();
``` 

Firstly, it creates an application using pomelo; then it sets the application name. After that it makes default configuration of pomelo. These configurations are necessary conditions to create a pomelo project, and finally you can start the application. When app.js is running, Pomelo will start different components and servers according to the configurations of the application.

### Servers and components startup

After starting the application, it firstly loads components, including handler, filter, master, monitor, proxy, remote, server, sync, connection. Component is the bridge between Pomelo and dependencies of Pomelo, different servers load different components; Users can load different components based on demands of the application, furthermore, users can develop their own components.

Component also has its lifetime, including before start, start, after start, stop etc. Users can implement these methods in component and server launch corresponding methods at different life time of component.

Master server will first load master component, and master server is started by the master component. When the master component is started, it loads the adminConsole module. Then it starts all other servers according to user configuration file servers.json and parameters received by the master server. All servers start from app.js, load corresponding components, and start at last.

## Detail of startup procedure

## Application creation and startup
All servers start from app.js. And each server creates an application object in the global after starting, and all server information mounts in this object including server physical information, server logic information and pomelo components information. Moreover, this object provide management and configuration methods of application. After invoking app.start() method in app.js, application object loads default components using loadDefaultComponents method.

## Load components
When loading components, different servers load different components according to the information of its own application object. For example, the framework loads master component and monitor component for master server, and loads proxy, filter, handler and server components for other servers in default. It may load special component in certain server, for example, frontend servers load connection component, and backend server load remote component, the specific instructions are as follow:

* master: primarily responsible for starting the master server.
* monitor: primarily responsible for starting each server's monitor service, the service is in charge of collecting information of servers and regularly pushing messages to the master, maintaining the master server's heartbeat connection.
* proxy: primarily responsible for generating server rpc client, multiple server processes exist in the system, between different server processes to communicate with each other through rpc call(master server exclude).
* handler: primarily mainly responsible for loading handlers in front-end server.
* filter: primarily responsible for loading filters for requests service, including filters before and after the calling of rpc.
* remote: primarily responsible for loading the back-end servers, and generates rpc server.
* server: primarily responsible for starting the front-end server.
* sync: primarily responsible for starting data synchronization service and provide external data synchronization service.
* connection: primarily responsible for starting the service of user connection statistical data.

Components loading diagram is as follow：

![components_load](http://pomelo.netease.com/resource/documentImage/components_load.png)




