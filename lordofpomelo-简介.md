#Lord of Pomelo介绍
Lord of pomelo（简称LOP）是一个基于pomelo框架开发的分布式MMO RPG游戏Demo。

##Lord of Pomelo 的主要内容
涵盖了主流MMORPG的核心内容：多个不同游戏场景，8种不同职业，多种类型的游戏任务，丰富多彩的道具和武器，以及与各种怪物和boss战斗。玩家可以在多个虚拟场景中穿梭，完成各种任务，提升等级，并和其他玩家互动.

Lord of Pomelo采用了基于分区场景管理，一张地图表示一个游戏场景，与一个独立的场景服务器对应，由该服务器提供对应的服务。这种设计在避免复杂的跨服事务的同时提供了对服务器扩展的支持，开发者可以通过加入新的游戏场景来提高整个服务端的负载能力。为了考察pomelo服务器的响应能力，我们这场景中采用了实时游戏模式：玩家的攻击，技能释放，道具的检取、使用等行为都是实时进行的。

整个游戏采用了pomelo框架的标准开发模式，实现了集群化服务器管理，并且可以通过LOP中对线性扩展的支持，加入新的服务器来提高总体的负载能力。在经过多轮性能测试与优化后，达到了单场景800人的负载能力，同时可以保证良好的响应时间，具体优化流程和结果见（链接）。

##Lord of Pomelo 整体架构

<img src="http://pomelo.netease.com/resource/documentImage/lordofpomelo/lordofpomelo-all-arch.png" alt="lord of pomelo overall architecture" width="600px"></img>

如上图所示，LOP包括两种类型的服务器：game-server和web-server。web-server是基于http的web服务器，玩家通过web-server实现登录和注册逻辑。在玩家完成验证之后就会通过websocket连接到game-server集群，进入实际的游戏场景之中。Game-server是LOP的核心服务器集群，包括一组前端的websocket服务器，以及后端的游戏逻辑服务器集群，game-server的架构如下图：

<img src="http://pomelo.netease.com/resource/documentImage/lordofpomelo/game-server.png" alt="game server" width="600px"></img>

上图中的Client可以是任何支持websocket的客户端，LOP中自带的客户端是通过html5实现的，不但可以运行在PC的浏览器上，而且可以运行在支持html5的终端中（如iphone，ipad和配置较高的android设备），不同平台之间的玩家可以进行对等、实时的互动。

如图所示，Game-server 中的服务器也分为两类：frontend server和backend server，frontend server 是一组websocket服务器集群，用来处理与websoket客户端之间消息通讯，负责消息的转发，过滤，以及消息广播等功能。
Backend server则主要用来处理游戏逻辑，包括多种不同类型的游戏逻辑服务器。其中，场景服务器是最重要的游戏服务器，主要负责游戏场景管理，游戏数据的更新和保存，客户端请求的处理，以及怪物和NPC的行为的驱动等，这些功能是通过与其他服务器的协同工作来实现的。同时，场景服务器也采取了可扩展的形式，每个场景对应一个对立的场景服务器，可以通过增加游戏场景的来分散单个服务器压力，提高整体负载。

##Lord of Pomelo的启动流程

Lord of Pomelo的启动过程也采用了Pomelo中的启动模式，在阅读下面内容前，请先阅读[pomelo 的启动】

App.js是lord of pomelo启动的入口，其任务主要包括三部分：加载组件，启动master服务器，启动其他服务器。

### 组件的配置和加载
LOP 中使用了多个外部组件，这些组件在服务器启动时加载，提供各种服务：如数据统计，路由功能的替换，游戏场景的初始化等。

Lord of Pomelo中使用了基于脚本的统计，这些组件通过运行自定义的脚本信息，收集服务器运行数据并生成报告，更加具体的功能，见：

![monitor](http://pomelo.netease.com/resource/documentImage/lordofpomelo/monitor.png)

Lord of Pomelo启动时还会加载areas的配置文件，用来建立场景和服务器之间的映射。

![area map](http://pomelo.netease.com/resource/documentImage/lordofpomelo/areaMap.png)

为了能在多个场景服务器中正确的路由，LOP中加载了自定义的路由组件，通过使用场景与服务器之间的映射信息，可以确保玩家的请求被分发到对应场景服务器上。关于路由组件的更多功能，见：

![route](http://pomelo.netease.com/resource/documentImage/lordofpomelo/route.png)

除了服务器的通用配置以外，app.js中还负责不同服务的初始化工作，如全局服务器的初始化、场景的初始化，以及寻路服务器的初始化，这些初始化会根据服务器的类型进行不同的初始化过程。

![area init](http://pomelo.netease.com/resource/documentImage/lordofpomelo/areaInit.png)

寻路服务和mysql的初始化。

![path mysql](http://pomelo.netease.com/resource/documentImage/lordofpomelo/path_mysql.png) 

### 服务器的启动

Lord of Pomelo中的启动也采用了Pomelo框架中的启动方式，即将master作为一个默认组件，在app.js调用app.setart()方法后加载，启动master服务。

Master组件会负责启动其他所有服务。这个启动过程分为两个阶段：第一阶段，master服务启动其他所有服务器，在服务器启动完毕后，其中的monitor组件会连到master上对应的监听端口上，表明该服务器启动完毕。第二阶段，在所有服务器都启动完毕之后，mater会调用所有服务器上的afterStart接口，来进行启动后的处理工作。

##Lord of Pomelo 分析
* [Lord of Pomelo 代码结构](https://github.com/NetEase/pomelo/wiki/Lord-of-Pomelo-%E4%BB%A3%E7%A0%81%E7%BB%84%E7%BB%87)
* [Lord of Pomelo服务器介绍](https://github.com/NetEase/pomelo/wiki/Lord-of-Pomelo-%E6%9C%8D%E5%8A%A1%E5%99%A8%E4%BB%8B%E7%BB%8D)