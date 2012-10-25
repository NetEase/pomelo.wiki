#LOP代码组织

![LOP_arch](http://pomelo.netease.com/resource/documentImage/lordofpomelo/code/LOP_arch.png)

Lord of pomelo 的代码主要包括两部分，后端服务器代码game-server和前端代码web-server。game-server是游戏服务端，包括所有的游戏逻辑代码和游戏服务器代码。Web-server是游戏客户端，包括登录界面和用户注册代码，以及一个用html5编写的游戏客户端。除了这两部分之外，还有一个公用的shared目录，用来存放前后端共用的代码和配置。

作为一个分布式的游戏服务器，Lord of Pomelo会同时运行在多台服务器上，但是在代码上并不会进行分离，不同的服务器运行的代码是相同的，是通过启动命令和服务器配置文件来控制启动的服务器类型和配置。对于不同的服务器，会暴露不同的rpc接口来供外部调用。下图是Lord of Pomelo的代码结构：

## game-server服务端代码分析

![game-server](http://pomelo.netease.com/resource/documentImage/lordofpomelo/code/game-server.png)

game-server根目录下的app.js是服务器代码的入口，其他目录的功能如下：
* /app ：服务端js代码，下面会继续分析。
* /bin ：命令行工具已经相关的配置和脚本，用来执行pomelo相关的命令。
* /config ：LOP中的配置文件。
* /logs ：服务器端生成的日志文件。
* /scripts ：统计模块对应的本地脚本，这些js脚本会被本地monitor agent调用，生成统计信息，并汇总到统计服务器上。
* /test : LOP中的测试用例
App的目录下最重要的两部分代码是逻辑代码（domain目录下）和服务器代码（servers目录下），除此之外还有ai代码，dao代码，和工具类代码。

### 逻辑代码

逻辑代码主要用来完成具体的业务逻辑，如用来驱动怪物的AI代码，用来计算地图中路径的的寻路代码等，逻辑代码在/app/domain目录下.。

![logic](http://pomelo.netease.com/resource/documentImage/lordofpomelo/code/logic.png)

* /action ：负责处理客户端的请求的。由于场景是基于tick驱动，而tick的间隔一般较小（默认100ms），当请求需要在多个tick中执行的时候就会被封装为一个action来执行。
* /aoi ：aoi相关逻辑，包括aoi消息的封装，以及对aoi消息的处理。
* /area ：场景相关逻辑，提供场景中的主要接口，包括：场景中实体的加入、更新和删除，广播消息的推送，场景中服务的访问（AOI，AI等），场景信息的获取等。同时还包括一个tick，用来驱动场景中的逻辑。
* /entity ：场景中的所有实体，包括玩家，怪物，npc，宝物，装备。
* /event ：用来集中处理场景逻辑中产生的各种事件，包括玩家消息，怪物消息等。
* /map ：用来完成地图的加载和解析，以及地图中区域的抽象。
* /task ：任务相关的代码，控制任务的执行和取消，以及任务奖励的获得。

### 服务器代码。

![servers](http://pomelo.netease.com/resource/documentImage/lordofpomelo/code/servers.png)

服务器代码在/servers目录下，通过规约的形式组织，对外提供rpc接口，处理客户端和服务端的请求并返回结果。LOP中使用的服务器包括：
* /area ：场景服务器，用来储存场景信息，处理客户端的请求，如用户添加，删除，攻击等操作。
* /chat ：聊天服务器，处理聊天信息
* /connector ：连接服务器，负责维护用户session，接受用户数据，并将服务端的广播数据推送给玩家
* /login ：登录服务器，用来验证用户登录信息
* /path ：寻路服务器，用来完成路径计算功能。
* /status ：状态服务器，用来维护玩家登录状态。

## web-server代码架构

![web server](http://pomelo.netease.com/resource/documentImage/lordofpomelo/code/web_server.png)

LOP的页面端代码主要分为两个部分，基于html5开发的ui代码和使用colorbox（链接）开发的游戏逻辑代码。ui代码包括登录，注册页面，游戏场景中的各种选项和菜单。这些代码基于html5开发，使用css3进行渲染。游戏场景的绘制和游戏逻辑的驱动则是基于colorbox开发，并使用到了html5中的很多特性。

除此之外，web-server中还包括用户注册代码和oauth验证的逻辑，这些代码在lib目录下。

下图是页面端的内容：

![client & html](http://pomelo.netease.com/resource/documentImage/lordofpomelo/code/client_html.png)

* /animation_json ：动画相关的json描述
* /css ：代码中所用到的css所在文件夹。
* /image ：代码中用到的图片资源
* /js ：所有客户端的js文件
* /Index.html ：是LOP的入口文件

![client & html](http://pomelo.netease.com/resource/documentImage/lordofpomelo/code/game_client.png)

下图是游戏js代码组织：

* /config ：客户端的配置信息
* /handler ：客户端的handler，专门用来处理服务端请求
* /lib ：colorbox和pomelo的客户端通讯库代码
* /model ：客户端的逻辑代码
* /ui ：ui部分代码
* /utils ：下是客户端用到的工具
* /app.js ：客户端的初始化入口，负责初始化客户端的逻辑代码。