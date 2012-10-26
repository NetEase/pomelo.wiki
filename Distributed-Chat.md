## why chat?
Pomelo is a game framework, why the tutorial starts from chat?

Pomelo is really a game framework, but it is essentially a high real-time, scalable, multi-process application framework. In addition to the special part of the game library in the library section, the rest of the frame can be completely used for the development of real-time web application. And compared with some node.js high real-time application framework such as derby, socketstream, meteor etc, it has a better scalability.


Because of the complexity of the game in scene management, client Animation, they are not suitable entry level application for the pomelo. Chat application is usually the first application which developers contact with node.js, and therefore more suitable for the tutorial.

Generally the entry application of node.js is based on the socket.io development of ordinary chat rooms. Because it is based on the single-process node.js development, it hit a discount in scalability. For example, to extend to a similar the irc as multi-channel chat room, the increase of the number of channels will inevitably lead to a single-process node.js not support.