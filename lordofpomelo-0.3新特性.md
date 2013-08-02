# Lordofpomelo介绍
Lordofpomelo是一个基于pomelo框架开发的分布式MMO RPG游戏Demo。

## Lordofpomelo 的组队功能模块
组队功能是玩家之间互动的一种方式. 玩家可以创建队伍并邀请其他玩家加入, 其他玩家也可以主动向队长提出申请加入队伍, 队伍的人数上限为3, 如下图所示:
<img src="http://pomelo.netease.com/resource/documentImage/lordofpomelo/team.png" width="765px"></img>
同一队伍中的玩家可以进入同一个组队副本.

## Lordofpomelo 的副本功能模块
目前有两种副本可以供玩家进入: 组队副本和单人副本. 在desert场景(Scene I)中的Malygos, Illidan可以分别把玩家带入组队副本和单人副本, 如下图所示:
<img src="http://pomelo.netease.com/resource/documentImage/lordofpomelo/gameCopy.png" width="765px"></img>
创建组队副本时, 副本的id与队伍id相关. 当队伍中有两个及以上玩家时, 队长点击Malygos进入组队副本时, 队伍中的队员会被同时拉入副本中. 队伍中的其他队员也可以进入组队副本, 但不会触发将队伍中的其他成员拉入副本的操作, 其他成员可以分别进入该副本.

上图中的Client可以是任何支持websocket的客户端，lordofpomelo中自带的客户端是通过html5实现的，不但可以运行在PC的浏览器上，而且可以运行在支持html5的终端中（如iphone，ipad和配置较高的android设备），不同平台之间的玩家可以进行对等、实时的互动。

如图所示，Game-server 中的服务器也分为两类：frontend server和backend server，frontend server 是一组websocket服务器集群，用来处理与websoket客户端之间消息通讯，负责消息的转发，过滤，以及消息广播等功能。
Backend server则主要用来处理游戏逻辑，包括多种不同类型的游戏逻辑服务器。其中，场景服务器是最重要的游戏服务器，主要负责游戏场景管理，游戏数据的更新和保存，客户端请求的处理，以及怪物和NPC的行为的驱动等，这些功能是通过与其他服务器的协同工作来实现的。同时，场景服务器也采取了可扩展的形式，每个场景对应一个对立的场景服务器，可以通过增加游戏场景的来分散单个服务器压力，提高整体负载。

##Lordofpomelo 分析
* [Lordofpomelo 启动流程](https://github.com/NetEase/pomelo/wiki/Lordofpomelo-%E5%90%AF%E5%8A%A8%E6%B5%81%E7%A8%8B)
* [Lordofpomelo 代码结构](https://github.com/NetEase/pomelo/wiki/Lordofpomelo-%E4%BB%A3%E7%A0%81%E7%BB%84%E7%BB%87)
* [Lordofpomelo 服务器介绍](https://github.com/NetEase/pomelo/wiki/Lordofpomelo-%E6%9C%8D%E5%8A%A1%E5%99%A8%E4%BB%8B%E7%BB%8D)
* [Lordofpomelo 中的数据压缩](https://github.com/NetEase/pomelo/wiki/Pomelo-%E6%95%B0%E6%8D%AE%E5%8E%8B%E7%BC%A9%E5%8D%8F%E8%AE%AE)