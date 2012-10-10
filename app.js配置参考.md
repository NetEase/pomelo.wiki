在pomelo中有两个app.js，它们分别在game-server目录和web-server目录下。对于game-server目录中主要是存放有关游戏服务器逻辑，对于web-server主要存放游戏用到的web服务器（包括登录逻辑）、客户端的js、css和静态资源等。在web-server中的app.js主要负责启动web服务器加载相应的静态资源，由于在创建项目时已经生成该文件且无需配置，以下内容主要是针对game-server中的app.js的配置说明。
# 默认配置说明
app.js是pomelo项目的入口，在使用pomelo命令行创建一个新项目时，会根据项目的相关信息生成默认的app.js文件。其主要内容如下：
```javascript
var pomelo = require('pomelo');
var app = pomelo.createApp();

app.set('name', 'nameofproject');
app.set('dirname', __dirname);
app.defaultConfiguration();

app.start();
```
首先根据pomelo创建一个应用；然后对该应用进行基本的配置，包括设置应用名称、设置应用所在目录、然后会进行pomelo的默认配置，这些配置都是创建一个项目必要条件；最后配置完成后就可以启动项目。
# 详细配置说明
## filter配置
当一个客户端的请求到达服务器后，经过filter链和handler处理，最后生成响应返回给客户端。Handler是业务逻辑实现的地方，filter则是准备工作和清理工作实现的地方，方便代码模块化和复用。pomelo本身提供以下三种filter，开发者可以根据需要配置不同的filter。
* mailBoxFilter：主要负责记录rpc调用消耗的时间，同时会将所有的rpc调用在日志中输出，该filter对应用性能消耗较大，建议仅在开发过程中使用。
```javascript
app.enable('mailBoxFilter');
```
* serialFilter： 主要负责保证所有从客户端到服务端的请求能够按顺序地发送。
```javascript
app.proxy.client.filter(pomelo.serialFilter);
```
* timeFilter： 主要负责统计请求的相应时间。
```javascript
app.proxy.client.filter(pomelo.timeFilter);
```

## 服务器配置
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
## router配置