#pomelo-robot
pomelo-robot 是一个用来对pomelo游戏框架进行性能测试的工具，也可以测试其他基于socket.io的服务的性能。


本模块可以采用单机测试模式，也可以采用分布式测试模式。


pomelo-robot 模块通过沙箱的方式执行用户自定义的Javascript脚本，运行中各客户端会自动把数据汇报给主节点，
主节点把所有节点的测试数据进行清洗与合并，算出最大最小及平均响应时间等统计数据，然后定时发关给内置的HTTP服务器进行界面展示。


##使用

新建NODEJS工程
安装依赖
npm install pomelo-robot
实现以下的业务代码及自定义脚本LORD.JS。

``` javascript

var Robot = require('pomelo-robot').Robot;
//developer custom data source with data application
var queryHero = require('./app/data/mysql').queryHero;
//config the master and app,detail by demo 
var config = require('./app/config/config');
var fs = require('fs');

var robot = new Robot(config);

if (robot.server==='master') {
    robot.runMaster(__filename);
} else {
    var mysql =config[robot.env].mysql;
    var Client = require('mysql').Client;
    var client = new Client();
    client.host = mysql.host;
    client.user = mysql.user;
    client.password = mysql.password;
    client.database = mysql.database;
    var args = process.argv;
    var i = 5;
    var limit = args[i++];
    var offset= args[i++];
    //developer execute script
    var script = fs.readFileSync(process.cwd() + '/app/config/lord.js', 'utf8');
    queryHero(client,limit,offset,function(error,users){robot.runAgent(users,script)});
}

``` 

配置config.json里的应用的IP地址和各客户端的地址。
可参数示例的文档修改即可。

运行node main.js

打开浏览器访问如下地址
http://localhsot:8889

点击准备按钮，可以看到连接上来的客户端，当所有的客户端准备好了，点击运行即可。
管理界面会定时得到后台数据与展示出来。

###注意
当分布时使用时，各客户端配置的机器的目录是统一的，并且主节点能通过SSH访问到各节点。
否则需要开发人员自行登录到各客户端通过参数自行手工启动。
