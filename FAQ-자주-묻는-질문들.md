* c++ 언어와 같은 전통적인 언어와 비교해서 node.js는 성능 이슈가 있나요?

> node.js는 상당히 빠른 크롬 v8 자바스크립트 엔진 기반으로 작성되었습니다. IO 측면에서 node.js의 장점은 굉장한 것으로, 기존의 다른 언어에 비해 우수합니다. 단점이 하나 있다면 그것은 컴퓨팅 작업이 많은 작업(compute-intensive)에서 나타나는데, 이것은 우수한 아키텍쳐 설계로써 해결될 수 있습니다. 실제 게임 개발에서 느낀 우리의 경험 상, node.js 플랫폼은 기존의 다른 언어에 비해 우수합니다.

* c++ 언어와 같은 전통적인 언어와 비교해서 노드는 성능 이슈가 있나요 ?

> 노드는 매우 빠름 크롬 v8 자바스크립트 엔진에 내장 됩니다. 

* Do I have to develop using node.js on the server side because of using pomelo framework?

> At present, pomelo does not support multi-language extension. But the language which can be compiled to js 
like coffeescript is ok.  

* What operating system do pomelo framework support?

> Linux, Windows and Mac os.

* Does pomelo framework work well in project without javascript on client side?

> Yes, it does. Almost all client languages are supported by pomelo because it is built on socket.io,  which supports clients of almost all languages. You can read reference in [wiki of socket.io](https://github.com/LearnBoost/socket.io/wiki) 

* Is there any difference between `pomelo start` and `cd game-server && node app` to start game server?

> Generally, `pomelo start` is recommended because it records the started server states like daemon and production/development mode, and `pomelo stop` will work 
well to shutdown all the servers. if you use `cd game-server && node app`, there may be port conflicts when restart a new project because the servers are not thoroughly killed.

* How can I deal with the port conflicts caused by project already running in the backgroud?

> If the servers run in development mode, you can use ‘pomelo kill’ or ‘pomelo kill –force’ to kill the background processes. If in production mode, you should use ‘pomelo stop’ which is more safer.
 

* How to add parameters to command line for some process?

> Modify configuration file './game-server/config/server.json' and add parameters to target server. For instance, you can add 
parameters to connector server:

```json
 {"connector":[{"id":"connector-server-1", "host":"127.0.0.1", "port":4050, "wsPort":3050, 
"args":"--debug=[port] --trace --prof --gc"}]}
```

* What is the difference between development and production environment?

> By default, the project runs in development environment. If running in production environment,
the project needs start parameter 'production'. And the parameter '--daemon' can make the project run in background, which requires the module 'forever' be installed

* How can you extend servers in production environment?

> If you just want to extend server numbers, you can simply add the server configuration to './game-server/config/server.json'. If you want to divide some business logic to other servers, things will be a little complicated. 

* What can I do if I can not login to the game lordofpomelo in local deployment?

> Please checkout your browser and make sure it supports websocket which can be tested in the website of http://websocketstest.com.
If any port conflicts, please modify the configuration file './game-server/config/server.json'.

* How do I contribute to pomelo?

> Welcome anyone contribute code to pomelo, we will put your name on the contributor list. You can follow us on github, and contribute code or modules to pomelo project.