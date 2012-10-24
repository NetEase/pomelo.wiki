Pomelo是为了实现一个多进程，单线程的符合大型游戏开发的基于node的轻量级游戏框架。

该框架的总体架构如下图：

## 启动流程概述

该框架启动的模型如下图：

### 启动入口
在使用pomelo进行游戏开发时，game-server目录中的app.js是整个游戏服务器的入口，pomelo的启动也是从app.js的运行进入。app.js创建项目并启动的代码如下：
```javascript
var pomelo = require('pomelo');
var app = pomelo.createApp();
app.set('name', 'nameofproject');
app.set('dirname', __dirname);
app.defaultConfiguration();
app.start();
``` 
从上面的代码可以看出，开发者首先需要在项目中引入pomelo框架，然后创建application，接着完成一些基本的应用配置，最后应用就可以启动了。当app.js运行起来后，pomelo会根据游戏的配置启动不同的服务器及相关组件。

### 服务器及组件启动
在启动应用后，应用首先会加载pomelo中的components，包括：handler, logger, master, monitor, proxy, remote, server, sync。Component是连接服务器和相关组件的桥梁，不同的服务器会选择性加载不同的组件；另外开发者可以根据应用的需求，对不同服务器进行配置从而加载不同的组件。对于master服务器，只需要加载master组件，在该组件中会启动master组件，接着在master服务器则会启动其它所有的服务器。