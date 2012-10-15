# adminConsole开发文档  
##  整体流程  
### adminConsole 有三种角色，分别是 master,monitor,client  
+ master : 运行在master进程中，监听端口等待monitor和client的连接。主要负责维护所有已注册的连接，消息路由和处理，以及缓存服务器集群状态信息。  

+ monitor : 运行在各个需要监控的服务器进程中（包括master进程）。启动后连接并注册到master，主要负责收集被监控的进程信息，向master汇报。  

+ client : 运行在admin console的web页面。启动后连接并注册到master。主要负责响应用户操作和呈现master返回结果。  

### 三者之间通讯的消息分为两类：需要响应的消息request和不需要响应的消息notify。 
+  request：如巫师指令。  
+  notify：如收集服务器状态信息的消息。  

<pre>
   消息格式定义：
   {
		id: 消息id，标志请求和响应的对应关系。Notify不需要这个字段；
		moduleId: 消息的路由字段，指明处理该消息由哪个模块处理；
		body: 消息内容，处理消息所需的key/value数据
   }
</pre>  

## 类结构定义  
+ consoleService  
是整个监控模块的总入口，master和monitor上都需要创建。各个进程向consoleService注册各自的module。ConsoleService根据当前服务器类型，创建底层的agent实例，并负责agent的启动和关闭。consoleService同时也充当了map的角色，缓存收集到的状态信息。  
+ masterAgent  
在master进程中启动，负责底层网络通讯相关工作。如：监听端口，接收monitor和client连接，分组维护这些连接以及将消息推送给指定的接收者等。  
+ monitorAgent  
在各个需要监控进程中启动（包括master进程）。启动后连接并注册到masterAgent，负责与masterAgent之间的通讯。  
+ module  
监控模块接口，实现监控相关的具体逻辑。定义三个回调接口，分别对应于master，monitor和client上的逻辑。  
具体参见[adminConsole-api-文档](https://github.com/NetEase/pomelo/wiki/adminConsole-api-文档) 

## 自定义监控模块开发  
adminConsole 采用‘类插件’的开发模式，因此为 adminConsole 开发一个新的监控模块是很容易的  
下面就通过一个 adminConsole helloPomelo 模块来进行说明：   
进行开发前请先仔细阅读上面的介绍文档以及 [adminConsole-api-文档](https://github.com/NetEase/pomelo/wiki/adminConsole-api-文档)  