# The architecture overview of pomelo

This article is about the design and technical choice of pomelo. 
Why we choose node.js, why we use this architecture and why we design in this way. It is based on our experience of game development and a lot of studies on previous game server solutions.

# Pomelo 아키텍처 개요

이 문서는 포멜로의 디자인과 기술적인 선택에 관한 것 입니다. 우리가 왜 Node.js를 선택했는지, 왜 이 기술을 사용했는지, 그리고 왜 이러한 방식을 구상했는지. 그것은 우리의 게임 개발의 경험과 이전의 게임 서버 솔루션에 대한 많은 연구에 기반을 두고 있습니다.

## Why do we choose node.js?
Node.js is astonishingly suitable for game server development.
In the definition of node.js, fast, scalable, realtime, network, all these features are quite suitable for game server. 

Game server is a high density real time network application, the network io advantage makes node.js and game server a perfect match.
But IO is not the only reason for us to choose node.js, here is all the reasons why we choose node.js:
* Network IO and scalability. Perfect match for game servers, which requires realtime, scalability, high density network IO.
* The node.js thread model. Single thread is quite suitable for game server, it helps us to handle all the troubles about concurrency, lock and other annoying questions. Multi-process, single thread is ideal for game server.
* The language advantages. Javascript is powerful, popular and performance good. Further more, if you choose HTML 5 for client, you can reuse a lot of code logic between server and client.

## 왜 우리는 Node.js를 선택 했는가?

Node.js는 게임 서버 개발에 놀라울 정도로 적합합니다. Node.js에 정의된 고속, 규모 가변적, 리얼타임, 네트워크등의 이러한 모든 기능들은 게임 서버 개발에 굉장히 적합합니다. 

게임 서버는 고밀도 리얼타임 네트워크 어플리케이션인데, 이 네트워크 IO의 장점은 Node.js와 게임 서버를 완벽하게 매치되게 합니다. 그러나 IO는 우리가 node.js를 선택하게된 유일한 이유는 아니고, 다음에 우리가 왜 node.js를 선택하게 된 모든 이유가 있습니다:
* 네트워크 IO 및 확장 성. 실시간, 확장성, 고밀도 네트워크 IO가 요구되는 게임 서버와 완벽한 일치.
* Node.js 스레드 모델입니다. 싱글 스레드는 게임 서버에 대한 매우 적합한데, 우리가 병렬처리(concurrency), 자원고정(lock) 그리고 다른 성가신 의문에 대한 모든 문제를 처리하는 데 도움이됩니다. 멀티 프로세스, 싱글 스레드는 게임 서버에 이상적입니다.
* 언어의 장점. 자바 스크립트는 강력하고 인기있으며 성능이 좋습니다. 뿐만아니라 당신이 클라이언트로 HTML5를 선택한다면, 서버와 클라이언트의 많은 코드 로직을 재사용 할 수 있습니다.

### The game server runtime architecture

A scalable game server runtime architecture must be multi-process, single process does not scale, even node.js. [gritsgame](http://code.google.com/p/gritsgame) from google and [browserquest](https://github.com/mozilla/BrowserQuest) from mozilla all use node.js as game server, but only single process, which means their online users are limited.

### A typical multi-process MMO runtime is following:

 ![runtime architecture of MMO](http://pomelo.netease.com/resource/documentImage/mmoArchitecture.png)

### 게임 서러 런타임 아키텍처

규모 가변적인 게임 서버 런타임 아키텍처는 반드시 멀티 프로세스여야 합니다. 싱글 프로세스는 가변적이지 않습니다. 구글의 gritsgame과 mozilla의 browerquest는 모두 Node.js를 게임 서버로 씁니다. 오직 싱글 프로세스라면 이것은 온라인 유저의 제한을 뜻합니다.

#### Memo of runtime architecture
* Clients connect to the servers through websocket
* Connectors do not handle logic, it just forward the messages to backend server
* The backend servers include area, chat, status and other type servers, they all handle logic. Most of the game related logics are handled in area servers.
* The backend servers will send back the result to connector, connector then broadcast to related clients.
* Master manages all these servers, including startup, monitor, close etc.

### 런타임 아키텍처의 요점
* 클라이언트는 웹소켓(websocket)을 통해 서버에 연결
* 커넥터(Connectors)는 로직을 처리하지 않고, 그냥 백엔드 서버(backend server)로 메시지를 전달
* 백엔드 서버는 area, chat, status 그리고 다른 타입의 서버들 포함하고 그것들이 로직을 처리합니다. 게임과 관련되 대부분의 로직은 area 서버에서 처리됩니다.
* 백엔드 서버가 커넥터에 결과를 다시 보내고, 그 다음 커넥터는 관련 고객에게 전파 합니다.
* 마스터(Master)는 시작, 모니터, 종료등을 포함해서 이러한 서버들을 관리합니다.

### The difference between game servers and web servers
It looks like web servers and game servers are similar, but actually it's not:
* Long connection VS short connection. The game servers must connect with socket, which is critical for realtime network application. Long connection architecture makes it all different, since all the servers are tightly coupled.
* Difference partition strategies. Game server is based on area based partition strategy, because it can minimize cross process invocation. But web servers can be partitioned based on any load balance strategies, which makes web app more scalable.
* Stateful VS stateless. Because of the partition strategy, the game server is stateful, which limits game server's scalability.
* Broadcast VS request/response. Not like web, Game servers need a lot of broadcasts, even a small action must be notified to related players. These broadcasts make network communication a big burden.

### 게임 서버와 웹 서버의 차이점
웹 서버와 게임 서버는 유사한 것처럼 보이지만 실제로는 그렇지 않습니다:
* 롱 커넥션 대 숏 커넥션. 게임 서버는 실시간 네트워크 응용 프로그램에 중요한 소켓과 연결해야합니다. 모든 서버가 긴밀하게 결합되어 있기 때문에 롱 커넥션 아키텍처는 모든게 다릅니다.
* 파티션 전략 차이. 크로스 프로세스 호출을 최소화 할 수 있기 때문에 게임 서버는 에어리어 파티션 전략을 기반으로 합니다. 그러나 웹 서버는 웹 응용 프로그램을 더욱 확장하는 로드 밸런싱 전략을 바탕으로 분할 될 수 있습니다.
* 상태 유지 대 상태 비유지. 분할 전략으로, 게임 서버는 확장을 막도록 상태를 유지 합니다.
* 전파 대 요청/응답. 웹과 달리, 게임 서버는 많은 전파를 필요로 하는데, ​​심지어 작은 액션도 관련 플레이어들에게 통지 되어야 해야합니다.