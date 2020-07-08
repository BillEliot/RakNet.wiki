## 创建包(Creating Packets)

> 如何将你的游戏数据编码为包

运行RakNet的系统，事实上互联网中的所有系统，都普遍使用包(Packet)来通信。更确切的说，在UDP下为数据包(datagram)。每个由RakNet创建的包内含一或多个消息，消息可由你来创建(例如位置信息或生命值)，或有时由RakNet内部创建(例如ping)。RakNet协议规定，消息的第一个字节为一个从0至255的数字标识符，其用来表明该消息的类型。RakNet已经拥有一个供内部或插件使用的大型消息集，在MessageIdentifiers.h中可查看。  

例如，设置游戏世界中的一个有时限性的矿物，我们需要以下数据：  
* 矿物的坐标。其为3个浮点数：x, y, z, 你也可以使用自己的vector类型来代替浮点数。
* 一些所有系统都兼容的引用到该矿物的方法。[NetworkIDObject](http://www.jenkinssoftware.com/raknet/manual/networkidobject.html)类非常适合于此，假定Mine类继承自NetworkIDObject，之后我们需要存储的就只是矿物的NetworkID(获取更多信息，参考[Receiving Packets](http://www.jenkinssoftware.com/raknet/manual/receivingpackets.html)，[Sending Packets](http://www.jenkinssoftware.com/raknet/manual/sendingpackets.html))。
* 谁拥有该矿物。如果有人拾取了该矿物，我们就知道该把矿物归属于谁。内建的玩家引用——SystemAddress，适合于此，你可以使用GetExternalID()来获取SystemAddress。
* 何时放置该矿物。假设该矿物会在10s后自动解体，我们需要获得正确的时间以致于该矿物在不同客户端上不会以不同的时间解体，这非常重要。幸运的是，RakNet可以使用内建的[Timestamping](http://www.jenkinssoftware.com/raknet/manual/timestamping.html)处理此问题。

> 使用structure还是bitstream

无论如何，最后你发送的数据都将是字符流。有两种简单的方法将你的数据编码为字符流，一种是创建一个结构体并将其转换为(char*)，另一种是内建的[BitStream](http://www.jenkinssoftware.com/raknet/manual/bitstreams.html)类。  
创建结构体的优势是非常便于修改数据结构并查看具体发送的数据，因为发送者和接收者共享同一定义该结构体的源文件，所以可以避免数据转换时出错，还没有数据错乱或使用错误类型的风险。创建结构体的劣势是必须经常修改并重新编译很多文件，失去bitstream类的自动压缩功能，并且RakNet不能自动按字节序交换结构体成员。  

使用bitstream的优势是