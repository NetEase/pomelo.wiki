# lord of pomelo介绍

Lordofpomelo 是一个基于pomelo游戏框架开发的MMORPG(大型多人在线角色扮演游戏)的游戏demo，具有角色、怪物、装备、战斗、聊天、技能、升级系统、任务系统等较为完整的游戏功能。

该游戏服务端采用pomelo框架，前端应用了基于html5的客户端框架colorbox，在不到2个月的时间内实现快速开发，服务端和客户端各约6000行的代码，支持单场景800人以上的并发访问，响应时间控制在100ms左右。

# 运行环境

* [nodejs](http://nodejs.org/)

* Windows、Linux 或Mac 操作系统
* mysql 数据库

# 安装lord of pomelo

## 下载源码

`git clone https://github.com/NetEase/lordofpomelo.git`
## 安装依赖包 

进入目录：
`cd lordofpomelo`

安装依赖包：
`sh npm-install.sh`(Windows: `npm-install.bat`)

### 安装 客户端 components
`cd web-server && sh bin/component.sh`   

# 创建mysql数据库

## 创建数据库
建表sql文件位置：./game-server/config/schema/Pomelo.sql

* 安装mysql数据库(略)
* 登录mysql:
`mysql –u用户名 –p密码`
(登录成功提示符：mysql>)
* 创建数据库:
`mysql> create database Pomelo;`
* 选择数据库:
`mysql> use Pomelo;`
* 导入sql文件:
`mysql> source ./game-server/config/schema/Pomelo.sql;

## 修改数据库配置
数据库配置文件为./game-server/shared/config/mysql.json
```json

    {
      "development": 
      {
         "host": "127.0.0.1",
         "port": "3306",
         "database": "Pomelo",
         "user": "root",
         "password": "123456"
      },
      "production":
      {
         "host" : "127.0.0.1",
         "port" : "3306",
         "database" : "Pomelo",
         "user" : "root",
         "password" : "123456"
      }
    }
```

将development环境下的的数据库修改成自己的配置。
# 运行游戏
必须分别启动game-server和web-server。
game-server的启动方式：

* `pomelo start` (pomelo的安装方法参考[pomelo快速使用指南](https://github.com/NetEase/pomelo/wiki/pomelo快速使用指南))

web-server的启动方式：

* `cd web-server && node app`

# 访问游戏
本地运行，则直接访问 http://localhost:3001 或者 http://127.0.0.1:3001

浏览器需支持websocket，推荐使用chrome。

# 相关问题解决办法
1. 端口冲突

修改服务器配置文件./game-server/config/server.json,内容如下：
```json
{
  "development":
    {
      "connector": [
  	{"id": "connector-server-1", "host": "127.0.0.1", "port": 4050, "wsPort":3050},
      ],
      "area": [
	{"id": "area-server-1", "host": "127.0.0.1", "port": 8050, "area": 1},
	{"id": "area-server-2", "host": "127.0.0.1", "port": 8051, "area": 2},
	{"id": "area-server-3", "host": "127.0.0.1", "port": 8052, "area": 3}
      ],
      "status": [
	{"id": "status-server-1", "host": "127.0.0.1", "port": 9050}
      ],
      "chat":[
        {"id":"chat-server-1","host":"127.0.0.1","port":6050}
      ],
      "path": [
	{"id": "path-server-1", "host": "127.0.0.1", "port": 7050}
      ] 
    },
  "production":
    {
      "connector": [
	{"id": "connector-server-1", "host": "192.168.144.136", "port": 4050, "wsPort":3050}
      ],
      "area": [
	{"id": "area-server-1", "host": "192.168.135.46", "port": 8050, "area": 1},
	{"id": "area-server-2", "host": "192.168.135.46", "port": 8051, "area": 2},
	{"id": "area-server-3", "host": "192.168.135.46", "port": 8052, "area": 3}
      ],
      "status": [
	 {"id": "status-server-1", "host": "192.168.127.146", "port": 9050}
      ]
    }
}
```
该配置文件分别定义了development和production环境下的各个服务器的配置信息，包括服务器类型，地址，端口号等。端口冲突问题可以修改相应的端口号。

或者修改文件./web-server/public/js/config/config.js，内容如下：
```json

IMAGE_URL: "http://pomelo.netease.com/art/",
GATE_HOST: window.location.hostname,
GATE_PORT: 3014
```
该文件是web服务器的常用配置信息，IMAGE_URL是图片等静态资源的地址，GATE_HOST是gate服务器接受websocket的入口，所有的websocket请求须先经过gate服务器获取connector服务器的id,然后和connector建立连接。GATE_PORT是前端gate的端口号。

如果是上次启动的进程没杀干净的情况， 可使用 pomelo kill --force。

# 配置文件汇总说明
* ./game-server/config/master.json

master服务器的配置信息，包括development和production环境下的服务器地址、端口号等。

master服务器负责启动、关闭各服务器，并监控所有服务器的状态信息。
* ./game-server/config/servers.json

area、connector等服务器的配置信息，包括development和production环境下的服务器地址、端口号等。由于connector是前端服务器，用于接收并转发玩家的请求，所以会有websocket port。

* ./game-server/config/mysql.json

数据库配置信息，在安装lord of pomelo之后需要根据自己数据安装的实际情况修改development环境的参数。

* ./web-server/public/js/config/config.js

客户端图片等静态资源及http访问地址的配置。

# 登录问题说明
Lorf of pomelo提供了注册新用户以及使用github, google, facebook, twitter和新浪微博授权的方式进行登录。在使用github等授权方式进行登录的时候需要自己通过OAuth授权认证，然后修改配置信息./web-server/config/oauth.json。