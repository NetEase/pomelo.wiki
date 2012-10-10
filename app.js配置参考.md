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
## 服务器配置
