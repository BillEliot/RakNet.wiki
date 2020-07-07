## 创建包(Creating Packets)

> 如何将你的游戏数据编码为包

运行RakNet的系统，事实上互联网中的所有系统，都普遍使用包(Packet)来通信。更确切的说，在UDP下为数据包(datagram)。每个由RakNet创建的包内含一或多个消息，消息可由你来创建(例如位置信息或生命值)，或有时由RakNet内部创建(例如ping)。RakNet协议规定，消息的第一个字节为一个从0至255的数字标识符，其用来表明该消息的类型。RakNet已经拥有一个供内部或插件使用的大型消息集，在MessageIdentifiers.h中可查看。  

例如，