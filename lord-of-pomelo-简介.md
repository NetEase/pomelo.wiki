#Lord of Pomelo介绍
Lord of pomelo（简称LOP）是一个基于pomelo框架开发的MMO RPG游戏Demo。

##Lord of Pomelo 的主要内容
涵盖了主流MMORPG的核心内容：多个不同游戏场景，8种不同职业，多种类型的游戏任务，以及丰富多彩的道具和武器，以及各种怪物和boss。玩家可以在多个虚拟场景中穿梭，完成各种任务，提升等级，并和其他玩家互动.

为了考察pomelo服务器的响应能力，LOP采用了实时战斗模式，玩家的大部分行为行为，包括攻击，使用技能，道具的检取和使用都是实时进行的。在经过多轮优化后，达到了单场景800人的负载能力，同时可以保证良好的响应时间，具体优化流程和结果见（链接）。

整个游戏采用了pomelo框架的标准开发模式，实现了集群化服务器管理，可以支持单场景800人的并发访问，并且可以通过LOP中对并行扩展的支持，通过加入新的服务器来提高总体的响应能力。

##LOP 整体架构
如上图所示，LOP包括两种类型的服务器：game-server和web-server。web-server是基于http的web服务器，玩家在登录时访问的就是web-server，在其中还包括玩家注册逻辑和OAuth验证功能。在玩家完成注册和验证之后，就会进入game-server中，来支持实际的游戏体验。Game-server是LOP的核心服务器集群，包括一组前端的websocket服务器，以及后端的游戏逻辑服务器集群，game-server的架构如下图：

上图中的Client可以是任何支持websocket的客户端，LOP中自带的客户端是通过html5实现的，不但可以运行在PC的浏览器上，而且可以运行在支持html5的终端中（如iphone，ios高配android手机），并且在不同平台之间实时互动。

如图所示，Game-server的服务器也分为两种类型：Fronted Server和Backend Server，frontend server 是一组websocket服务器集群，用来和websoket客户端直接通讯，用来处理客户端的消息通讯，负责消息的转发，过滤，以及向Clients广播后端消息的功能。
Backend Server则主要用来处理游戏逻辑，包括多种不同类型的游戏服务器。其中，场景服务器是最重要的游戏服务器，主要负责游戏场景的维护，游戏中实时数据的更新和保存，已经游戏场景的定时更新和维护等功能，这些功能是通过其中的多个模块已经其他的服务器来协同完成的。同时，场景服务器也采取了可扩展的形式，每个场景对应一个对立的场景服务器，可以通过场景的增加来分散单个服务器压力，分散负载。

##Lord of Pomelo 分析
* [Lord of Pomelo 代码结构](https://github.com/NetEase/pomelo/wiki/Lord-of-Pomelo-%E4%BB%A3%E7%A0%81%E7%BB%84%E7%BB%87)
* [Lord of Pomelo服务器介绍](https://github.com/NetEase/pomelo/wiki/Lord-of-Pomelo-%E6%9C%8D%E5%8A%A1%E5%99%A8%E4%BB%8B%E7%BB%8D)
