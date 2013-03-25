## Modification fo server.json

`wsPort` in `servers.json` is replaced with `clientPort` since the protocol supported in Pomelo is not only websocket yet and the `wsPort` which means 'websocket port' is not suitable anymore. 

And a new field `frontend` is imported to indicate a server is whether a frontend server or backend server which is checked by the `wsPort` whether is specified in the previous versions. So for the frontend servers *MUST* set the `frontend` to true while the backend servers could set it to false or leave it empty by default.

For example, in [lordofpomelo](https://github.com/NetEase/lordofpomelo), the modification of [servers.js](https://github.com/NetEase/lordofpomelo/blob/master/game-server/config/servers.json) is as below:

connector server configuration：

```
"connector": [
  {"id": "connector-server-1", "host": "127.0.0.1", "port": 3150, "clientPort": 3010, "frontend": true},
  {"id": "connector-server-2", "host": "127.0.0.1", "port": 3151, "clientPort":3011, "frontend": true}
]
```

gate server configuration：

```
"gate": [
  {"id": "gate-server-1", "host": "127.0.0.1", "clientPort": 3014, "frontend": true}
]
```

And remember to modify the dependecies of the `wsPort` in the codes. Such as replace the `res.wsPort` with `res.clientPort` in [gateHandler](https://github.com/NetEase/lordofpomelo/blob/master/game-server/app/servers/gate/handler/gateHandler.js#L29).


##Configuration of connectors

The code based on socket.io in the previous version can be ported to 0.3 version without any modification.

To use the new connector which based on socket and websocket, just only need to add a simple configuration in the `app.js` as following:

```
app.configure('production|development', 'connector', function(){
  app.set('connectorConfig', {
    connector: pomelo.connectors.hybridconnector,
    heartbeat: 3,
    useDict: true,
    useProtobuf: true,
    checkClient: function(type, version) {
    	// check the client type and version then return true or false
    },
    handshake: function(msg, cb){
      cb(null, {/* message pass to client in handshake phase */});
    }
  });
});
```

More details of connectors, please refer to [New features of Pomelo 0.3](#).

##Configure route compression
Route compression support compress the route to a 2 bytes integer at transport time. User can open this function without change any code.  The below code is how to open the route compression function at app.js:

```
  app.set('connectorConfig', {
    connector: pomelo.connectors.hybridconnector,
    heartbeat: 3,
    useDict: true,
    handshake: function(msg, cb){
      cb(null, {/* message pass to client in handshake phase */});
    }
  });
```
The 'userDict : true' means to open the route compression. The default route compression will compress all the system generated routes, like 'area.playerHandler.move' etc.

To add the dictionary for user defined route, like 'onMove', 'onAttack', you need to add all the use defined routes at the /game-server/config/dictionary.json file, the format of the file is as follow: 

```
[
	"onDropItem",
	"onAttack",
	"onDied",
	"onMove",
	"onUpgrage",
	"onPickItem",
	"onRevive",
	"addEntities",
	"onRemoveEntities",
	"onPathCheckout"
]
```

For more information of route compress, see [pomelo data compression protocol](https://github.com/NetEase/pomelo/wiki/Pomelo-data-compression-protocol).

##Protobuf encode config
In pomelo 0.3, we support message compression based on protobuf. The protbuf encode protocol will reduce the message size dramaticly, comprae to JSON format. The average compressed rate is 20% in the demo lordofpomelo.
 
To use the protobuf fuction, you need to open it in app.js, the config is as follow:
```
	app.set('connectorConfig',
		{
			connector : pomelo.connectors.hybridconnector,
			heartbeat : 3,
			useProtobuf : true,
			handshake : function(msg, cb){
				cb(null, {});
			}
		});
```
The 'useProtobuf:true' is the flag, after set that, pomelo will transport the protos data to client, and open protobuf decompress function.

After set the protbuf flag in app.js, to encode a message with protobuf, all you need to do is to add the protobuf protos in the proto file. There are two porotos files in pomelo:  /game-sever/config/serverProtos.json and /game-server/config/clientProtos.json, which means Server->Client message and Client->Server messages, the content format is as follow:

```
"onMove" : {
    "required uInt32 entityId" : 1,
    "message Path": {
      "required uInt32 x" : 1,
      "required uInt32 y" : 2
    },
    "repeated Path path" : 2,
    "required uInt32 speed" : 3
  },
  "onAttack" : {
    "required uInt32 attacker" : 1,
    "required uInt32 target" : 2
  }
```
To get more information about protobuf compression, you can see [Pomelo compression protocal](https://github.com/NetEase/pomelo/wiki/Pomelo-data-compression-protocol), and [Pomleo-protobuf module](https://github.com/pomelonode/pomelo-protobuf).

##web客户端build配置

客户端js代码目前采用以[component](https://github.com/component/component)的形式统一管理与维护。如果升级客户端代码则需要进行简单的配置，比如在lordofpomelo的web-server下面的js库代码就只剩下，component.json，local文件夹，以及colorbox文件夹  
其中，component.json包含了指向local这个文件夹所指定的本地component，用于在component build的时候作为初始化操作  
而local文件夹里面有一个boot component，里面对lordofpomelo需要用到的客户端js库进行了配置，配置类似于npm的配置方式  

```  
{  
  "name": "boot",  
  "description": "Main app boot component",  
  "dependencies": {  
    "component/emitter":"master",  
    "NetEase/pomelo-protocol": "0.3.x",  
    "pomelonode/pomelo-protobuf": "*",  
    "pomelonode/pomelo-jsclient-websocket": "master",  
    "component/jquery": "*"  
  },  
  "scripts": ["index.js"]  
}    
```  

其中index.js 则是对component的具体使用开发逻辑，在lordofpomelo中，我们只是把各个依赖的库给挂到windows作用域下面，以兼容老的代码    
如果你是新开发的话，完全可以利用component的规范采用类似node.js的开发方式来开发客户端js代码  

最后使用component之前，需要进行build，比如在lordofpomelo中，为了便于开发，在web-server目录的bin文件夹下面，有一个 component.sh 
web-server目录下执行命令，即可完成install和build客户端代码的工作  
```  
sh bin/component.sh  
```  

如果你只是修改了本地的component而不需要install线上的版本，那么你可以在web-server目录下执行命令  

```  
sh bin/build-component.sh  
```  

即可对本地的component进行build操作，而不去线上install  

最后你只需要把build完成之后的 build.js 引入到你的前端页面中即可  

具体详情还请到 [component](https://github.com/component/component) 上去了解  