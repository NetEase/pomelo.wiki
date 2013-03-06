#Pomleo 数据压缩协议
在pomelo 0.3中，为了减少数据传输带宽，提高传输效率，我们支持了基于字典的route压缩和基于protobuf的传输数据压缩。
##基于字典的route压缩

###pomelo中的route
pomelo中的route是用来确定消息的分发路径，将其交给相应的服务器和服务处理的。route分为两类，由客户端发给服务端消息时使用的route和服务端向客户端广播时使用的route。
* 前一种route是由服务器自动生成的，其中的字段就代表了对应的方法在服务端的位置。如“area.playerHandeler.attack”则表示在“area”服务器上的“playerHandler”接口中提供的“attack”方法。
* 后一种route是服务端想客户端推送消息时使用，如“onMove”，“onAttack”等，这些字段是由用户自己定义的。
在一般的web应用等带宽不敏感的环境中，route字段的开销是可以接受的。而在一些移动应用中，带宽～money的情况下，精简route字段就变得有必要了。

###Pomelo中route压缩的问题
原有的route模式不能支持方便的数据压缩；
* 对pomelo生成的route来说，如“area.playerHandeler.attack”,其中的每一个都表示系统中的路径，因此除非修改目录和方法名称，否则无法进行精简。
* 用户自定义的route，如“onMove”，“onAttack“等可以较方便的进行精简。但是用户直接可对内容修改会导致route名与实际的语义脱离，从而降低代码的可读性，而简化后的route也增加了路由冲突的可能性，更整个项目的管理带来困难。

### Pomelo 0.3中的路由压缩
Pomelo 0.3版中实现了基于字典的route压缩，其基本的思路如下：
* 对于系统生成的route，如“area.playerHandler.attack"，在系统启动时会对每一个route生成唯一的字典（16位的short int）。
* 对于用户自定义的route，如“onMove”，“onAttack”，则需要用户提供一个自定义的route列表，pomelo会根据这一个列表对每个用户自定义的route生成一个字典项。
	在开启字典功能并生成字典之后，在系统运行时，当发生消息交互时，如果改消息有对应的字典项，则在传输过程中会被pomelo自动替换为一个16位的short int，而在收到时会自动解包。这个过程对于用户而言是完全透明的，如果用户要使用这一功能，只需要在项目的app.js中加入以下配置。
```
	app.set('connectorConfig',
		{
			connector : pomelo.connectors.hybridconnector,
			heartbeat : 3,
			useDict : true,
			handshake : function(msg, cb){
				cb(null, {});
			}
		});
```
其中的userDic：true就表示打开字典压缩。默认的系统字典只包括所有系统自动生成的route，即"area.playerHandeler.move"之类的，而用户自定义的route则需要用户在项目的config目录下加入dictionary.json文件，其中列出需要压缩的自定义route，pomelo会自动对其进行压缩。dictionary.json的示例如下：
```
[
	"onDropItem",
	"onAttack",
	"onDied",
	"onMove",
	"onUpgrage",
	"onPickItem",
	"onRevive",
	"addEntities",
	"onRemoveEntities",
	"onPathCheckout"
]
```
dictionary.json的内容就是一个string的数组，其中的内容是需要压缩的route。

##基于protobuf的数据编码协议 
在Pomelo 中，我们实现了基于protobuf的数据编码协议，与其他的编码协议如xml，json相比，protobuf有着更好的传输效率和压缩比率。在我们的lordofpomelo项目中，使用protobuf进行数据编码后要比原有的基于Json的编码平均节省80%左右的带宽。
###protobuf介绍
protobuf协议是由Google制定的，主要用于其内部的rpc调用和文件编码。google提供的protobuf包括两部分内容：基于二进制的数据编码协议和基于proto元数据的代码生成器。首先，需要根据每条消息来编写对应的proto文件，然后使用google提供的代码生成器，基于proto文件来生成相应的编码器和解码器，然后使用生成的编/解码器来进行编/解码操作，对应的流程如下图：


这种方式的优势是代码静态生成，运行时时不需要proto信息，而且可以根据具体的信息内容进行优化。但缺点也是十分明显的：使用流程复杂（涉及到代码生成，编译，部署），改动成本高昂（需要重新生成，编译代码，并对代码进行部署），当消息较多时需要生成，管理大量代码（每个消息都需要一个独立的编码/解码器）。

关于protobuf协议的更多内容，可以参见其官网（link）
###Pomelo 中的protobuf
与google实现的protobuf解析器不同，pomelo中实现了基于protos文件对protobuf编码的动态解析。我们实现了一个通用的编/解码器，通过分析proto文件来实现对消息的编码/解码。这样，当修改/添加消息类型时，只需要修改对应的proto文件就可以了，而不需要实现复杂的代码生成，编译部署流程。我们的实现方式如下图所示：

从上图可以看出，与原生的protobuf生成代码的方式相比，pomelo中的解决方案要更将灵活，轻量。当需要对原有的编码消息进行修改时，不需要重新生成对应的编码代码，只需要修改proto文件就可以了，通用的编码/解码器会根据修改后的proto内容来实现对新的消息格式的编码/解码。

对于具体的消息，我们没有实现一个消息与，而是将所有的proto定义放在一个json文件中，不同的消息编码通过route来进行区分，如下图所示：
```
"onMove" : {
    "required uInt32 entityId" : 1,
    "message Path": {
      "required uInt32 x" : 1,
      "required uInt32 y" : 2
    },
    "repeated Path path" : 2,
    "required uInt32 speed" : 3
  },
  "onAttack" : {
    "required uInt32 attacker" : 1,
    "required uInt32 target" : 2
  }
```

