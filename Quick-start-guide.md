Pomelo is a high-performance and distributed framework for node.js. It can help you avoid boring rehanding and underlying logic with some simple commands. Please run pomelo under linux or mac os for it runing under windows 
with not tested.

## Installation

Install pomelo by npm(node package manager):

>npm install pomelo -g

Also you can install with source from git through the commands
 
`git clone https://github.com/NetEase/pomelo.git `

`cd pomelo `

`npm install -g`

## Usage

### Create new project


Both the command "pomelo init ./helloWorld" and "mkdir helloWorld && cd helloWorld && pomelo init ." 
can creat a new project. The first one will automatically create a  helloWorld directory and init it.
At last, the dependencies should be installed by command "sh npm-install.sh" (linux) or npm install -d (windows) 
 

A new project is made up of many folders as follows:

![directory structure](http://pomelo.netease.com/resource/documentImage/helloWorldFolder.png)

The directory structure corresponds to the game logic, and you can fill code in related directory. 

More infomation about this directory:

#### game-server

Game-server made of pomelo contains all of the game logic and components. In practical
work, all codes about game logic and components should be fill here. 

#### config

Generally, a project needs a lot of configurations and you can finish them by JSON files here. In game 
project, some configurations have be created such as log, master-server and other servers at initialization.
Also, you can add database, map and numerical tabular configuration etc.

#### logs

Logs are essential for the project and contain a number of infomations which you can get the project runing state from.  

#### shared

Both some configurations and code resources  can be shared between front end and back end if you choose javascript 
to run client.

#### web-server

Web server made of express receives requests from players. Beside express, you can choose other web server like nginx.

### Start project

Both game-server and web-server should be started, and game-server can be started by command 

`pomelo start [development | production] [--daemon]` 

while web-server is

 `cd web-server && node app`

Runing in different environment, the project needs different start arguments. If the runing environment is development,
argument is development,  while production environment is production. By default the project runs in the foreground, 
and the argument '--daemon' can let project run in the background.

Runing in daemon, the module 'forever' should be installed by command `npm install forever -g`

After project started, you can visit website of 'http://localhost:3001' or 'http://127.0.0.1:3001' by browser with
websocket support.

### Query server status

Query server status with command `pomelo list`, and the result is shown as follows:

![test](http://pomelo.netease.com/resource/documentImage/pomeloList.png)

The result shows six kinds of state:

* serverId: the id of server which is same with configuration
* serverType: the type of server which is same with configuration
* pid: the pid of process corresponding to server 
* cpuAvg: the cpu utilization rate of server
* memAvg: the memory utilization rate of server
* time: the start time of this project

### Shutdown project

Both command `pomelo stop` and `pomelo kill` can shutdown the project. The command `pomelo stop` is recommended for some
reasons as follows:

* front-end server disconnect to keep players from coming in 
* Guarantee game logic with closing all of the servers by certain order
* Ensure data integrity with writing plays' infomation to the database in time 
 
Please avoid the way with command `pomelo kill` in production environment for it killing process without any remedies. 

## AdminConsole

AdminConsole is a power tool which can monitor the project and get valuable infomation. You can do many things with
adminConsole.

* Monitor server status, logs, online users and scene data etc.
* Get related infomation by script flexibily.
* Trace and analyze memory stack, cpu consumption 

### Install adminConsole

>git clone https://github.com/NetEase/pomelo-admin-web.github

>cd pomelo-admin-web

>npm install -d

>node app

Open the console by visiting website of 'http://localhost:7001' with browser which supports websocket. If any port conflicts,
please fix configuration in 'config/admin.json'.

## Project in production environment

If multi-server, not only all the servers should support 'ssh agent forward' but also the project directory structure of each
server is exactly the same in production environment ,

Some references about 'ssh agent forward':

* [Getting Started with SSH](http://kimmo.suominen.com/docs/ssh/)
* [What is an SSH Agent](http://en.wikipedia.org/wiki/Ssh-agent)
* [How SSH Agent Forwarding Works](http://unixwiz.net/techtips/ssh-agent-forwarding.html)
* [What are deploy keys?](https://help.github.com/articles/managing-deploy-keys)