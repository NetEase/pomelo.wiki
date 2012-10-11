# lord of pomelo介绍

Lord of pomelo 是一个基于pomelo游戏框架开发的MMORPG(大型多人在线角色扮演游戏)的游戏demo，具有角色、怪物、装备、战斗、聊天、技能、升级系统、任务系统等较为完整的游戏功能。

该游戏服务端采用pomelo框架，前端应用了基于html5的客户端框架colorbox，在不到2个月的时间内实现快速开发，服务端和客户端各约6000行的代码，支持单场景1000人以上的并发访问，响应时间控制在200ms左右。

# 运行环境

* 操作系统：Linux 或Mac os
* 数据库：mysql

# 安装lord of pomelo

## 下载源码

`git clone https://github.com/NetEase/lordofpomelo.git`
## 安装依赖包 

进入目录：
`cd lordofpomelo`

安装依赖包：
`npm install -d`

# 创建mysql数据库

## 创建数据库
建表sql文件位置：./config/schema/Pomelo.sql

* 安装mysql数据库(略)
* 登录mysql:
`mysql –u用户名 –p密码`
(登录成功提示符：mysql>)
* 创建数据库:
`mysql> create database Pomelo;`
* 选择数据库:
`mysql> use Pomelo;`
* 导入sql文件:
`mysql> source ./config/schema/Pomelo.sql;`
## 修改数据库配置
数据库配置文件为./config/mysql.json

    {
	    "development":
        {
          "host" : "192.168.147.207",
          "port" : "3306",
          "database" : "Pomelo",
          "user" : "xy",
          "password" : "dev"
        },

	    "production":
        {
         "host" : "app47v2.photo.163.org",
          "port" : "3306",
          "database" : "Pomelo",
          "user" : "xy",
          "password" : "dev"
        }
    }

     