* Are there any performance issues with nodejs comparing to traditional languages like c++ etc ?

> Node.js is built on chrome's v8 javascript engine which is fairly fast. The io advantage of node.js is amazing, which is better than any traditional language. The only disadvantage is dealing with compute-intensive problems, which we can solve with a well-designed architecture. In our actual game development, node.js performs better than the traditional languages.

* c++ 언어와 같은 전통적인 언어와 비교해서 노드는 성능 이슈가 있나요 ?

> 노드는 매우 빠른 크롬 v8 자바스크립트 엔진에 내장 됩니다. Node.js 의 IO 이점은 다른 전통적인 언어 보다 더 놀랍습니다. 유일한 단점인 연산 집약 문제들을 다루는 일은 잘 설계된 아키텍처로 해결할 수 있습니다. 실제 게임 개발에서 Node.js는 전통적인 언어 보다 성능이 좋습니다.

* Do I have to develop using node.js on the server side because of using pomelo framework?

> At present, pomelo does not support multi-language extension. But the language which can be compiled to js 
like coffeescript is ok.  

* 포멜로 프레임워크를 이용하기 위해서는 Node.js를 사용해서 개발해야 하나요?

> 현재, 포멜로은 다중 언어 확장을 지원하지 않습니다. 그러나 coffeescript와 같이 js로 컴파일 될 수 있는 언어는 ok입니다.

* What operating system do pomelo framework support?

> Linux, Windows and Mac os.

* 어떤 운영 체제가 포멜로 프레임 워크를 지원합니까?

> 리눅스(Linux), 윈도우즈(Windows), 맥(Mac) 운영체제.

* Does pomelo framework work well in project without javascript on client side?

> Yes, it does. Almost all client languages are supported by pomelo because it is built on socket.io,  which supports clients of almost all languages. You can read reference in [wiki of socket.io](https://github.com/LearnBoost/socket.io/wiki) 

* 포멜로 프레임워크는 클라이언트 측에 자바스크립트가 없는 프로젝트에서도 잘 작동합니까?

> 네, 그렇습니다. 거의 모든 언어의 클라이언트를 지원하는 socket.io를 내장하고 있기 때문에 포멜로는 거의 모든 클라이언트 언어로 지원 됩니다. [위키 socket.io](https://github.com/LearnBoost/socket.io/wiki)에 있는 참고 사항을 읽어보세요.

* Is there any difference between `pomelo start` and `cd game-server && node app` to start game server?

> Generally, `pomelo start` is recommended because it records the started server states like daemon and production/development mode, and `pomelo stop` will work 
well to shutdown all the servers. if you use `cd game-server && node app`, there may be port conflicts when restart a new project because the servers are not thoroughly killed.

* 게임 서버를 시작할 때 `pomelo start`와 `cd game-server && node app`의 차이점이 있나요?

> 일반적으로, deamon과 production/development 모드와 같이 시작된 서버 상태를 기록하기 때문에 `pomelo start`를 권장하고, `pomelo stop`은 모든 서버를 중지하는 하는 일을 잘 작동합니다. 만약 `cd game-server && node app`를 사용하면, 서버가 확실히 죽지 않아 재시작 했을 때 포트 충돌이 발생할 수 있습니다.

* How can I deal with the port conflicts caused by project already running in the backgroud?

> If the servers run in development mode, you can use ‘pomelo kill’ or ‘pomelo kill –force’ to kill the background processes. If in production mode, you should use ‘pomelo stop’ which is more safer.

* 백그라운드에서 이미 실행되고 있는 프로젝트에 의해서 발생하는 포트 충돌을 어떻게 다뤄야 하나요?
 
> 만약에 서버를 development 모드로 실행하면, `pomelo kill` 또는 `pomelo kill –force`를 백그라운드 프로세스를 죽이는데 사용할 수 있습니다. 만약에 production 모드라면, 좀 더 안전한 `pomelo stop`를 사용할 수 있습니다.

* How to add parameters to command line for some process?

> Modify configuration file './game-server/config/server.json' and add parameters to target server. For instance, you can add 
parameters to connector server:

```json
 {"connector":[{"id":"connector-server-1", "host":"127.0.0.1", "port":4050, "wsPort":3050, 
"args":"--debug=[port] --trace --prof --gc"}]}
```

* 커맨드라인에 프로세스 파라메터를 어떻게 추가하나요?

> `./game-server/config/server.json` 설정 파일을 수정하고, 타겟 서버에 파라메서들을 추가하세요. 예를들어 컨넥터 서버를 위한 파라메터를 추가한 것입니다.

```json
 {"connector":[{"id":"connector-server-1", "host":"127.0.0.1", "port":4050, "wsPort":3050, 
"args":"--debug=[port] --trace --prof --gc"}]}
```

* What is the difference between development and production environment?

> By default, the project runs in development environment. If running in production environment,
the project needs start parameter 'production'. And the parameter '--daemon' can make the project run in background, which requires the module 'forever' be installed

* development와 production 환경의 차이점은 무엇인가요?

> 기본적으로, 프로젝트는 development 환경에서 실행합니다. production 환경에서 실행 한다면, 프로젝트를 시작하는데  'production' 파라메터가 필요합니다. 그리고 설치된 'forever' 모듈이 필요한 '--daemon' 파라메터는 프로젝트를 백그라운드에서 실행되게 합니다.

* How can you extend servers in production environment?

> If you just want to extend server numbers, you can simply add the server configuration to './game-server/config/server.json'. If you want to divide some business logic to other servers, things will be a little complicated. 

* 어떻게 production 환경에서 서버를 확장 할 수 있나요?

> 만약 서버의 숫자만 늘리고 싶다면, 간단하게 서버 설정 './game-server/config/server.json'을 추가 하세요. 만약에 비즈니스 로직을 다른 서버로 나누고 싶다면, 조금 복잡해 집니다.

* What can I do if I can not login to the game lordofpomelo in local deployment?

> Please checkout your browser and make sure it supports websocket which can be tested in the website of http://websocketstest.com.
If any port conflicts, please modify the configuration file './game-server/config/server.json'.

* 로컬에서 lordofpomelo 게임에 로그인 할 수 없는데 무엇을 해야하나요?

> 브라우저를 확인하고, http://websocketstest.com 웹사이트에서 테스트 할 수 있는 websocket 지원 여부를 알아보세요.
만약에 포트 충돌이라면, './game-server/config/server.json' 설정 파일을 수정하세요.

* How do I contribute to pomelo?

> Welcome anyone contribute code to pomelo, we will put your name on the contributor list. You can follow us on github, and contribute code or modules to pomelo project.

* 어떻게 포멜로에 기여할 수 있나요?

포멜로에 코드 기여는 누구나 환영합니다. 당신의 이름을 기여자 목록에 올릴 것입니다. 우리의 github에 팔로우 할 수 있으며, 포멜로 프로젝트에 코드나 모듈을 기여할 수 있습니다.
