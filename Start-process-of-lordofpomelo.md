Lordofpomelo is developed under Pomelo framework standard, the boot process adopt Pomelo's startup mode, [pomelo start, please read before reading the following content]

App.js is the entrance of lordofpomelo start process, it's duty mainly includes three different parts: loading components, start the master server, start other servers.

###  Loading Components
In lordofpomelo use script-based statistics method, by running custom scripts , the monitor module can collect servers' running data and information to generate reports.

``` javascript
	var sceneInfo = require('./app/modules/sceneInfo');
	var onlineUser = require('./app/modules/onlineUser');
	if(typeof app.registerAdmin === 'function'){
		app.registerAdmin('sceneInfo', new sceneInfo());
		app.registerAdmin('onlineUser',new onlineUser(app));
	}
```

Lordofpomelo startup also load area configuration to create the mapping between scenes and area servers.

``` javascript
	if (app.serverType !== 'master') {
		var areas = app.get('servers').area;
		var areaIdMap = {};
		for(var id in areas){
			areaIdMap[areas[id].area] = areas[id].id;
		}
		app.set('areaIdMap', areaIdMap);
	}
```

In order to routing among the servers, lordofpomelo loaded custom routing components.It uses scene mapping to make sure players can be routed to correct area server.

``` javascript
	app.route('area', routeUtil.area);
	app.route('connector', routeUtil.connector);
```

In addition to the server generic configuration, app is also responsible for the initialization of the different services, such as global server initialization and the area server initialization, as well as path finding servers. The initialization process will distinguish between different servers, depending on the type of the server.

``` javascript
app.configure('production|development', 'area', function(){
	var areaId = app.get('curServer').area;
	if(!areaId || areaId < 0) {
		throw new Error('load area config failed');
	}
	world.init(dataApi.area.all());
	area.init(dataApi.area.findById(areaId));
});
```

Path finding services and mysql initialization.

``` javascript
app.configure('production|development', 'path', function(){
	pathRemote.init();
});

app.configure('production|development', 'area|auth|connector|master', function() {
	var dbclient = require('./app/dao/mysql/mysql').init(app);
	app.load(pomelo.sync, {path:__dirname + '/app/dao/mapping', dbclient: dbclient});
});
```

### Server startup

The Master component responsible for starting all other services. The startup process is divided into two step: in step one, master will start all other server via ssh command. After a server is started, the monitor component will connect to master, indicating that the server is booted. At step two, after all the server is booted, mater will call all the server on afterStart interface, to do after start job.
