## 系统地址(SystemAddresses)

> 什么是系统地址

SystemAddresses是包含二进制IP地址和系统网络端口的结构体，其定义在RakNetTypes.h，下面是一些需要用到SystemAddress的情况：  
* 服务端从特定客户端接收消息并想将其转发给其他所有客户端，你就需要在broadcast为True的Send()函数中明确发送者的SystemAddress(Packet::systemAddress)。游戏世界中的某些物品，比如属于某个特定玩家的矿物和给予某个玩家的击杀点。  

**实用函数：**  
* ToString() - 将SystemAddresses结构体转换为点分IP地址。
* FromString() - 将点分IP地址转换为结构体的binaryAddress。

**重要的注意事项：**  
1. 包的接收者会自动知道发给他包的任何系统的SystemAddress，因为其由发送者的IP/Port确定。如果只是需要服务器知道SystemAddress，则发送者不需要在数据结构体中编码他自己的SystemAddress，发送方的SystemAdddress会自动传递给Receive()返回的Packet结构体。
2. 当使用Client/Server模式时，客户端不知道包原始发送者的SystemAddress，就客户端而言，所有包都来自服务器，因此如果某个客户端有必要知道另一个客户端的SystemAddress，必须在数据结构体中增加SystemAddress域，你可以在客户端发送时包含SystemAddress，或者在服务器从原始发送者获得包时再包含SystemAddress。
3. 对于一个特定的RakPeer实例，系统地址在整个连接过程中都不会改变，[Router2](http://jenkinssoftware.com/raknet/manual/router.html)插件例外，其并非对所有系统都一样(例如某系统位于对称式NAT下)。对于某个独一无二的标识符，在包结构体中使用rakNetGUID。RakPeerInterface有操作RakNetGUID的函数。
4. 最好通过RakNetGUID引用远程系统，而不是SystemAddress。RakNetGUID是一个基于RakPeer的独一无二的标识符，SystemAddress不是，而且如果使用[Router2](http://jenkinssoftware.com/raknet/manual/router.html)的话，RakNetGUID是唯一选择。

## 参阅

* [Index](http://jenkinssoftware.com/raknet/manual/index.html)
* [Router2](http://jenkinssoftware.com/raknet/manual/router.html)