# All kinds of server introduction

LOP distributed design, the server is a server cluster, including: multiple scenes server, a single or multi-stage routing server, chat server, global server, long connected servers, etc..

![Backend server] (http://pomelo.netease.com/resource/documentImage/lordofpomelo/backend.png)

## Scene server

In the online game, in consideration of the performance and load large game world will always be divided into multiple areas, these different areas is the scene. In LOP, a game map is a scene corresponding to the server, and a scene. A scene can not be divided, but also can not be a simple parallel extensions. Therefore, the scene is the basic unit of the LOP game world scene server is responsible for maintaining all the entities in the scene, and integration of related services.

The the scene server handles almost all logic in the game interface to manipulate scene data, as well as other service providers. While the scene itself can not be divided in the LOP, but by adding new scenes to increase the capacity of the game scene services can also be run independently for horizontal expansion.

### Wayfinding server

Pathfinding service is one of the basic services of the game server, players running monster mobile wayfinding services to support its function is based on the start and end points of the map, to get the optimal path one between these two points. Wayfinding is a typical state, compute-intensive calculations in the LOP, we will find road logic and scenes logic separation, on a separate server wayfinding, thereby reducing the pressure of the scene server. Pathfinding server can also be based on the need for simple parallel extensions.
LOP pathfinding algorithm A *, provides a general-purpose computing interface, and packaged as a module specific information (see link).

### Chat server

The chat service is one of the basic services of the online games, chat service service separation and the scene in LOP, through a separate server. Chat server maintains a list of all the online user data, these data connector server communication, even if the communication between players.

### Connecter server

Unlike the short web connection mode, are long established client server network game connection. Long connection requires a certain amount of resources to maintain, LOP, we use websocket to establish a connection between the client and the server, and the connector server is used to maintain these connections, and transit between the client and the server. the place of the message. LOP in the client service side of the connection status through an abstract session to maintenance of the session is a client in the service side of the logo, used to maintain the user's login status, user's basic information, as well as the user's websocket connection information .

### Authentication server

Verify that the server is responsible for user registration and authentication. Entrance as a unified user authentication, remote call interface for other server calls to user authentication. The no handler interface authentication server, indicating that the authentication server does not deal directly with the front-end user request, just as the back-end services to provide the appropriate interface.

### Scene management with the introduction of the

The LOP scene service responsibility and all the entities in the game management and management of the game world. For security, consistency considerations, all of the game logic verification are carried out on the back end, and the scene services include the processing logic game. The LOP scene service is the most complex part of the core of the game, but also the logic, the following analysis on the scene in the LOP services:

### LOP scene management

LOP each scene corresponding to a separate scene server, all the business logic in the scene inside the server. Cross-scene operation through a global server for processing. The following diagram is a single scene server functionality:

![Area] (http://pomelo.netease.com/resource/documentImage/lordofpomelo/area.png)

#### Entity management

All entities will enter the scene in the game scene is loaded into memory, after all the modifications will be directly in memory, and timing data synchronization module to synchronize to the database. This design scene data manipulation into a direct memory operations, improve overall performance, circumvent the slow IO operations.

LOP in the definition of the entities in the domain directory entity folder, designed using object-oriented design ideas, are inherited from the entity object. Entities are added and deleted by an inlet area to handle, thereby reducing the cost of object management.

#### Message Service

LOP message service can be divided into two types: one-to-one RPC request - response, as well as one-to-many broadcast messages.
LOP logic verification is carried out in the service side, most of the requests of the client, the server will have a direct response to deal with such a reply is used in similar web request / response mode .

For broadcast service, LOP, using the list of players based on the the AOI region notification service, i.e. the receipt of a broadcast message, according to the message type, obtained by the AOI services require notification, and then broadcast through the list, thereby greatly reducing the number of messages .


#### AOI Service

The player's field of vision is often far less than the size of the scene, the scene of most of the message, a simple scene broadcast is not necessary and can not afford. When news occurs, and how to determine the need to notify the object of the message is the AOI module.

The LOP achieve AOI service is based on the lighthouse, the basic way the entire map is divided into large tower, each tower service maintains a list of objects, object point in this tower range. Then, at the basis of this data structure up to trigger various AOI event.