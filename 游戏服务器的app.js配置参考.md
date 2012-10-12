在pomelo中有两个app.js，它们分别在game-server目录和web-server目录下，分别对应游戏服务器与web服务器，并且它们都是各自服务器的入口。以下内容主要是针对game-server中的app.js的配置说明。

# 应用入口设置
app.js是pomelo项目的入口，在使用pomelo命令行创建一个新项目时，会根据项目的相关信息生成默认的app.js文件。其主要内容如下：
```javascript
var pomelo = require('pomelo');
var app = pomelo.createApp();

app.set('name', 'nameofproject');
app.set('dirname', __dirname);
app.defaultConfiguration();

app.start();
```

首先根据pomelo创建一个应用；然后对该应用进行基本的配置，包括设置应用名称、设置应用所在目录、接着会进行pomelo的默认配置，这些配置都是创建一个项目必要条件；最后配置完成后就可以启动项目。

# 设置变量与状态
应用的变量可以通过set和get方法进行存取，例如要存取server对象，具体代码如下：

```javascript
app.set('server',server);
var server = app.get('server');
```

应用的状态信息可以通过enable和disable来激活和关闭，例如要激活或者关闭应用的schedulerService状态，具体代码如下：

```javascript
app.enable('schedulerService');
app.disable('schedulerService');
```

同时，用户可以通过enabled和disabled对相应的状态进行判断，如果该状态存在则返回true,反之返回false。例如需要判断schedulerService是否激活，具体代码如下：

```javascript
app.enabled('schedulerService');
app.disabled('schedulerService');
```

# app.configure规则
服务器的配置主要由configure()方法完成，该方法主要包括三种使用方式：

```javascript
app.configure(function(){
});
```

这种配置将对所有的模式（development/production）下的所有服务器生效。

```javascript
app.configure('development', function(){
});
```
这种配置则只针对固定某个模式下所有服务器生效。
```javascript
app.configure('development', 'chat', function(){
});
```

这种配置则针对development模式下的chat服务器生效。

在configure中开发者可以根据应用的不同需求在不同的服务器中进行相关配置，例如在全局配置mysql的启动文件：
```javascript
app.configure('development|production', function(){
     app.set('mysql', app.get('dirname')+'/config/mysql.json');
});
```
另外也可以选择在具体的服务器中进行应用的配置，例如：
```javascript
var initArea = function(){
   //area init
};
app.configure('development|production', 'area', function(){
     initArea();
});
```

# 加载component
component是pomelo的组件，主要包括：master、monitor、logger、proxy、handler、remote、server、sync和connection，其主要功能如下：
* master： master组件主要负责启动master服务器。
* monitor： monitor组件主要负责监控各个服务器，同时所有服务器节点会定期向master服务器发送心跳包和当期服务器的基本信息主要包括cpu和内存使用情况。
* logger： logger组件主要负责启动服务器中日志记录服务。
* proxy：  proxy组件主要负责生成服务器rpc客户端，由于系统中存在多个服务器进程，不同服务器进程之间相互通信需要通过rpc调用（master服务器除外）。
* handler：handler组件主要负责加载前端服务器中的handler目录下的文件。
* remote： remote组件主要负责加载后端服务器的服务并生成服务器rpc服务端。
* server：server组件主要负责启动前端服务器。
* sync： sync组件主要负责启动数据同步模块并对外提供数据同步功能。
* connection: connection组件主要负责启动用户连接信息的统计服务。

系统会默认加载大多数组件，用户也能够根据应用的需要自定义组件。组件的加载主要是使用load方法，例如：
```javascript
app.load(pomelo.proxy);
```


# 配置router
# 配置filter
当一个客户端请求到达服务器后，经过filter链和handler处理，最后生成响应返回给客户端。handler是业务逻辑实现的地方，filter则是准备工作和清理工作实现的地方，方便代码模块化和复用。pomelo本身提供了一些filter，另外用户可以根据应用的需要自定义filter。filter的配置如下：
* serialFilter： 主要负责保证所有从客户端到服务端的请求能够按顺序地发送。
```javascript
app.filter(pomelo.serialFilter);
```
* timeFilter： 主要负责统计请求的相应时间。
```javascript
app.filter(pomelo.timeFilter);
```


# 一个完整样例参考
```javascript
var pomelo = require('pomelo');
var world = require('./app/domain/world');
var area = require('./app/domain/area/area');
var dataApi = require('./app/util/dataApi');
var pathRemote = require('./app/path/remote/pathFindingRemote');
var routeCalculator = require('./app/util/routeCalculator');

/**
 * Init app for client
 */
var app = pomelo.createApp();
app.set('name','lord of pomelo');
app.set('dirname', __dirname);
app.set('calculator', routeCalculator);
app.defaultConfiguration();

/**
 * Init area
 */
var initArea = function() {
	app.set('areas', __dirname + '/config/areasMap.json');
	var areaMap = app.get('areas');
	// reverse the server id to area id map
	var areaIdMap = {};
	for(var serverId in areaMap) {
		areaIdMap[areaMap[serverId]] = serverId;
	}
	app.set('areaIdMap', areaIdMap);
};


app.configure('production|development', function() {
	if(app.serverType !== 'master') {
		initArea();
	}
	app.set('mysql', app.get('dirname') + '/config/mysql.json');
});

app.configure('production|development', 'area', function(){
	var areaId = app.get('areas')[app.serverId];
	if(!areaId || areaId < 0) {
		throw new Error('load area config failed');
	}
	world.init(dataApi.area.all());
	area.init(dataApi.area.findById(areaId));
});

app.configure('production|development', 'path', function(){
	pathRemote.init();
});


app.configure('production|development', 'area|login|connector|master', function(){
	var dbclient = require('./app/dao/mysql/mysql').init(app);
	app.load(pomelo.sync,{path:__dirname + '/app/dao/mapping',dbclient:dbclient});
});

app.start();

```