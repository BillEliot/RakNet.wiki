实现基本的网络通信，你只需在程序中创建一个RakPeer实例。  
这些是你需要最常用的头文件：

## 头文件(Headers)

```c++
#include "MessageIdentifiers.h"
#include "RakPeerInterface.h"
#include "RakNetTypes.h"
```

`MessageIdentifiers.h`包含大量枚举类型，其表示RakNet发送的消息的原生消息标识，例如断开连接通知。因为开发者可能需要自定义消息标识，因此自定义枚举值应为MessageIdentifiers.h中的最大枚举值+1。`RakPeerInterface.h`是RakPeer类的接口。`RakNetTypes.h`中定义了RakNet中使用的结构体，包括`SystemAddress`————该系统的唯一标识和当你获取数据或需要给你发送数据时API返回的`Packet`。  

## 实例(Instancing)

```c++
RakNet::RakPeerInterface* peer = RakNet::RakPeerInterface::GetInstance();
```

该代码会创建一个peer实例，通常一个exe中只需有一个该实例。  
下一步就该进行连接了，不论客户端还是服务端。  
例如：

## 客户端连接(Connection as Client)

```c++
peer->Startup(1, &SocketDescriptor(), 1)
peer->Connect(serverIP, serverPort, 0, 0);
```

调用Startup()启动network线程。  
第一个参数表示最大连接数，作为纯客户端，我们使用1。  
第二个参数(SocketDescriptor())指定监听的端口/IP地址，因为我们只是客户端，所以不需要指定端口/IP地址。  
调用Connect()连接服务器。  
第一个参数是服务器的IP地址或域名，如果你想连接到本地服务器，例如运行两个同一程序，使用“127.0.0.1”或“localhost”，IPv6是“::1”。  
第二个参数是连接服务器的端口号，如果指定一个不允许数据传输的服务器端口，就像输入错误IP地址一样无法连接。IP和端口总是作为一个完整地址捆绑工作。如何知道需要连接的端口号？作为开发者，你需要提前确定一个端口号并将其硬编码到程序中。如何选择一个端口号？你可以选择你想要的任意一个端口号，只要该端口号未被占用且限于2^16(0~65535)即可。然而，某些端口号是为一些既定程序保留的，例如浏览器、telnet和FTP。你可以在网上查找这些端口分配，但是一个快速但不恰当的答案是，大部分小于32000的端口号都是保留端口号，大于32000的端口号对用户开放。  

实际中，每个程序一般都使用#define定义端口号且不再变更，例如：  
```c++
#define SERVER_PORT 60005
#define CLIENT_PORT 60006
```
基于此，服务端会知道要回复哪个端口号，客户端也会知道连接到哪个端口号，这也免除了终端用户输入端口号的麻烦。  
注意连接尝试是异步的。如果尝试连接成功，函数会立即返回CONNECTION_ATTEMPT_STARTED，但是这并不意味着连接成功。当你调用RakPeerInterface::Receive()并且返回一个以ID_CONNECTION_ACCEPTED为头字节的Packet时，意味着连接成功。  
连接失败时会收到ID_CONNECTION_ATTEMPT_FAILED消息。  
RakNet可快速连接，因此如果几秒内不连接，其将不再连接。ID_CONNECTION_ATTEMPT_FAILED将会返回以通知该状态。  
启动服务器也是相似的流程。  

## 服务器连接(Connection as Server)

```c++
peer->Startup(maxConnectionsAllowed, &SocketDescriptor(serverPort,0), 1);
peer->SetMaximumIncomingConnections(maxPlayersPerServer);
```
Startup()的第一个参数表示允许同时连接的客户端数。  
第二和第三个参数指定监听端口。  
调用SetMaximumIncomingConnections()设定允许接受的连接数。  
需要注意的是，如果你设定游戏允许服务器充当玩家，那么实际玩家数量将多于所支持的客户端数。如果服务器为独立服务器或者游戏客户端和服务器位于同一系统，那么显然玩家数量也会相应改变。  

## P2P连接(Peer to peer connections)

```c++
RakNet::SocketDescriptor sd(serverPort,0);
peer->Startup(maxConnectionsAllowed, &sd, 1);
peer->SetMaximumIncomingConnections(4);
```
Startup()设定10个允许连接。一个允许连接可以是入连接，也可以是出连接。其使用60000端口接收数据。  
如果你想其他计算机(peers)连接到你，那么SetMaximumIncomingConnections()是必须的，但是如果你打算只连接其他计算机(peers)，那么该函数就不是必要的，该例中其被设置为4，这是一个最大值而不是保守值，因此仍可以说连接8台计算机(peers)之后，只能接受2个入连接，除非取消1台或多台计算机(peers)的连接。  

## 读包(Reading Packets)

```c++
RakNet::Packet *packet = peer->Receive();
```
就是如此简单。如果packet为0，即无数据可读，你可以继续执行游戏，否则要获取数据时，通常需要在一个循环体中调用该语句，例如
```c++
RakNet::Packet *packet;
for (packet=peer->Receive(); packet; peer->DeallocatePacket(packet), packet=peer->Receive()) {
}
```
你可以获取两种类型的数据：
* 来自引擎的消息
* 来自其他RakNet实例的消息(同一计算机或其他计算机)
两者用同一方法处理。

让我们来看一下Packet的结构：
```c++
namespace RakNet
{
struct Packet
{
/// The system that send this packet.
SystemAddress systemAddress;
/// A unique identifier for the system that sent this packet, regardless of IP address (internal / external / remote system)
/// Only valid once a connection has been established (ID_CONNECTION_REQUEST_ACCEPTED, or ID_NEW_INCOMING_CONNECTION)
/// Until that time, will be UNASSIGNED_RAKNET_GUID
RakNetGUID guid;
/// The length of the data in bytes
unsigned int length;
/// The length of the data in bits
BitSize_t bitSize;
/// The data from the sender
unsigned char* data;
}
} // Namespace
```
systemAddress明确包的来源，每一个连接的系统拥有一个独一无二的自动分配的SystemAddress。注意在连接的整个生命周期中，SystemAddress为常量。