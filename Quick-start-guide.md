Pomelo is a high-performance framework for node.js. Through some simple command, it can help you for avoid boring rehanding and underlying logic.

## Installation

Install pomelo by npm(node package manager):

>npm install pomelo -g

Also you can down the source code by the command of `git clone https://github.com/NetEase/pomelo.git`.

## Usage

### Create new project


Both the command "pomelo init ./helloWorld" and "mkdir helloWorld && cd helloWorld && pomelo init ." 
can created a new project. The first one will automatically mkdir helloWorld directory and init it.
At last, the dependencies should be installed by command "sh npm-install.sh" 
 

A new project is made up of many folders as follows:

![directory structure](http://pomelo.netease.com/resource/documentImage/helloWorldFolder.png)

The directory structure corresponds to the game logic, and you can fill code in related directory. 

More infomation about this directory:

#### game-server

Game-server made of pomelo contains all of the game logic and components. In practical
work, all code about game logic and components should be fill here. 

#### config

Generally, a project needs a lot of configurations and you can finish them by JSON file here. In the game 
project, some configurations have be created such as log, master-server and other servers at initialization.
Also, you can add database, map and numerical tabular etc.

#### logs

Logs which are essential for the project contains a number of infomation, you can get the project status by them.  

#### shared

Both some configurations and code resources  can be shared between front end and back end if you choose javascript 
to run client.

#### web-server

Web server made of express receives player's requests. 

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

