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

##Lordofpomelo 分析
* [Lordofpomelo 启动流程](https://github.com/NetEase/pomelo/wiki/Lordofpomelo-%E5%90%AF%E5%8A%A8%E6%B5%81%E7%A8%8B)