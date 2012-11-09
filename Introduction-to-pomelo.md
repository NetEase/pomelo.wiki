# Introduction to pomelo


### What is pomelo?
Pomelo is a fast, scalable, distributed game server framework for [node.js](http://nodejs.org).
It provides the basic development framework and a lot of related components, including libraries and tools. 
Pomelo is also suitable for realtime web application, its distributed architecture makes pomelo scales better than other realtime web framework.

The following is the composition of pomelo:

<center>
 ![pomeloFramework](http://pomelo.netease.com/resource/documentImage/pomeloFramework.png)
</center>

pomelo includes the following parts:
* Framework is the core of pomelo, it is a scalable, distributed game server framework, and really easy to use.
* Libraries, we provide a lot of libraries for game development, including ai, path finding, aoi(area of interested) etc.
* Tools, we provide a lot of tools, including admin console, command line tool, stress testing tool.

### Features
* High scalable multi-process architecture, supporting MMO based area partition and other partition strategies
* Easy extention mechnisam, you can scale up your server types and server instances conveniently.
* Easy request, response, broadcast and rpc mechnisam, almost zero configuration.
* Focus on performance, a lot of stress testing and tune in performance and scalability
* Providing a lot tools and libraries, which are quite useful for game development.
* Providing full MMO demo code(html5 client), for good development reference.
* Based on socket.io, which means it can support all the clients that compatible with socket.io.

### Why should you use pomelo?
Fast, scalable, realtime game server development is not an easy job. A good container or framework can reduce the complexity.
Unfortunately, not like web, the game server framework solution is quite rare, especially open source. Pomelo will fill this blank, providing a full solution for building game server framework.
The following are the advantages:
* The architecture is scalable. It uses multi-process, single thread runtime architecture, which has been proved in industry and  especially suitable for node.js thread model.
* Easy to use, the development model is quite similiar to web, using convention over configuration, almost zero config. The api is also easy to use.
* The framework is extensible. Based on node.js micro module principle, the core of pomelo is small. All the components, libraries and tools are individual npm modules, anyone can create their own module to extend the framework.
* The reference is quite complete, we have complete documents.Besides documents, we also provide a full open source MMO demo(html5 client), which is a far more better reference than any books.


### How to develop with pomelo?
With the following references, we can quickly familiar the pomelo development process:
* [the architecture overview of pomelo](https://github.com/NetEase/pomelo/wiki/Architecture-overview-of-pomelo)
* [quick start guide](https://github.com/NetEase/pomelo/wiki/Quick-start-guide)
* [tutoiral](https://github.com/NetEase/pomelo/wiki/Tutorial)
* [FAQ](https://github.com/NetEase/pomelo/wiki/FAQ)

You can also learn from our MMO demo:
* [an introduction to demo --- lord of pomelo](https://github.com/NetEase/pomelo/wiki/Introduction-to--Lord-of-Pomelo)

The home of all references:
* [Home of pomelo](https://github.com/NetEase/pomelo/wiki)
