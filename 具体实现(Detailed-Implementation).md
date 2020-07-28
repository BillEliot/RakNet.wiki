实现基本的网络通信，你只需在程序中创建一个RakPeer实例。  
这些是你需要最常用的头文件：

## 头文件(Headers)

```c++
#include "MessageIdentifiers.h"
#include "RakPeerInterface.h"
#include "RakNetTypes.h"
```

`MessageIdentifiers.h`包含大量枚举类型，其表示RakNet发送的消息的原生消息标识，例如断开连接通知。因为开发者可能需要自定义消息标识，因此自定义枚举值应为MessageIdentifiers.h中的最大枚举值+1。`RakPeerInterface.h`是RakPeer类的接口。`RakNetTypes.h`中定义了RakNet中使用的结构体，包括`SystemAddress`——系统的唯一标识和当你获取数据或需要给你发送数据时API返回的`Packet`。  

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
        /// Only valid once a connection has been established (ID_CONNECTION_REQUEST_ACCEPTED, or                                 ID_NEW_INCOMING_CONNECTION)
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
`systemAddress`明确包的来源，每一个连接的系统拥有一个独一无二的自动分配的SystemAddress。注意在连接的整个生命周期中，SystemAddress为常量。某些本机网络消息使用SystemAddress成员，例如`ID_REMOTE_DISCONNECTION_NOTIFICATION`表明另一个客户端与本客户端断开连接，systemAddress用来明确客户端。`UNASSIGNED_SYSTEM_ADDRESS`是“未指定”的保留值。你不应该使用systemAddress作为一台远程计算机的唯一标志符，这是因为同一计算机对不同连接有不同的systemAddress。使用`RakNetGUID`作为RakPeerInterface具体实例的唯一标志符。  
`bitSize `表明该结构体数据域有多少bits。  
现在你获得一个数据包后，需要查明其意义。通常数据的第一个字节是一个明确类型的枚举(查看[creating packets](http://www.jenkinssoftware.com/raknet/manual/creatingpackets.htm l)获取更多)，这并不总是你以后会遇到的情况，因为有一些包会包含时间戳，为使问题简单化，当一个包含有时间戳的时候，有一个函数可以获得其标志符。  
```c++
unsigned char GetPacketIdentifier(Packet *p)
{
    if ((unsigned char)p->data[0] == ID_TIMESTAMP)
        return (unsigned char) p->data[sizeof(MessageID) + sizeof(RakNet::Time)];
    else
        return (unsigned char) p->data[0];
}
```
返回的unsigned char与一个定义在MessageIdentifiers.h中的枚举相关。  
引擎会返回一些只与客户端有关的消息，一些只与服务器有关的消息，一些二者都有关的消息，这些消息的完整解释定义在MessageIdentifiers.h，其中需要注意的是ID_NEW_INCOMING_CONNECTIO和ID_CONNECTION_REQUEST_ACCEPTED，其表明服务器或端(peer)有新连接的客户端，并且客户端或端(peer)都各自连接成功，这时你就可以发送自己的消息了。  
如果包标志符不是预先定义标志符中的任何一个，就表明获取到了另一个系统发送的用户数据，你可以解包并恰当地在游戏中处理它。查看[creating packets](http://www.jenkinssoftware.com/raknet/manual/creatingpackets.htm l)获取关于编码和解码数据的信息。  
**当你处理完数据后，不要忘记释放包！将其传递给DeallocatePacket即可。**  
```c++
peer->DeallocatePacket(p);
```

## 发送数据(Sending Data)

解释发送数据的最好方法就是举例：  
```c++
const char* message = "Hello World";

// To all connected systems:
peer->Send((char*)message, strlen(message)+1, HIGH_PRIORITY, RELIABLE, 0, UNASSIGNED_RAKNET_GUID, true);
```
* 第一个参数是你的数据且其类型必须是字节流(byte stream)，因为我们发送的数据类型是string，并且string是字节流，所以我们可以直接发送而不用转换。  
* 第二个参数是发送数据的字节数。在这个例子中是string的长度加一位末尾空终止符(null terminator)。  
* 第三个参数是包的优先级。其是这四个值其中之一：  
  + IMMEDIATE_PRIORITY 给RakNet更新线程发送信号立即更新，假设带宽足够，数据会被立即发送。
  + HIGH_PRIORITY 数据会放到缓冲区，到RakNet更新线程的下一更新周期(每10毫秒)时，数据会被发送。这三个优先级对带宽利用更有效率，因为多个数据会聚合到一个数据包，RakNet显然会这样做。对于每个较高的优先级，发送的数据是前者的两倍，因此，如果全部优先级的数据等待发送，8 IMMEDIATE_PRIORITY, 4 HIGH_PRIORITY, 2 MEDIUM_PRIORITY, 和 1 LOW_PRIORITY将会被发送。显然，如果只有LOW_PRIORITY的数据等待发送，这些数据将会尽可能快地全部发送。  
  + MEDIUM_PRIORITY 见HIGH_PRIORITY
  + LOW_PRIORITY 见HIGH_PRIORITY
* 第四个参数有五个主要的值。假设发送数据为1，2，3，4，5，6，这是你可能得到数据的顺序：(更多细节见PacketPriority.h)  
  + UNRELIABLE - 5, 1, 6
  + UNRELIABLE_SEQUENCED - 5 (6 was lost in transit, 1,2,3,4 arrived later than 5)
  + RELIABLE - 5, 1, 4, 6, 2, 3
  + RELIABLE_ORDERED - 1, 2, 3, 4, 5, 6
  + RELIABLE_SEQUENCED - 5, 6 (1,2,3,4 arrived later than 5)
* 第五个参数(例子中为0)是使用的次序流(ordering stream)，它用于对与同一流上的其他包相关的包进行相对排序，现在它并不重要，但是你可以查看[Sending Packets](http://www.jenkinssoftware.com/raknet/manual/sendingpackets.html)获得更多信息。  
* 第六个参数(例子中为UNASSIGNED_RAKNET_GUID)是要发送的远端系统，UNASSIGNED_RAKNET_GUID是保留值，其意义为“未指定”。这个参数的意义为：你想发送给谁或不想发送给谁，取决于最后一个参数的广播值。  
* 第七个参数(例子中为true)是是否广播到所有连接的系统。这个参数和第六个参数协同作用，如果broadcast为true，第六个参数则表示不需要发送的目标；如果为false，则第六个参数则表示需要发送的目标。如果我们想广播给任何人，那么第六个参数指定UNASSIGNED_RAKNET_GUID即可。这只会在转发数据包时发挥作用，因为获取的数据包中的Packet::systemAddress会明确发送人，除了发送人，我们可以转发数据包给任何一个人，因为我们通常不想把相同的信息返回给刚刚发送给我们的人，这样才有意义。

## 结束(Shutting Down)

结束很简单且几乎是即时的，只需在端对象(peer object)调用`Shutdown()`，然后销毁(destroy)它。  
```c++
somePeer->Shutdown(300);
```
Shutdown()会停止网络线程，如果指定一个大于0的参数给Shutdown()，Shutdown()将会阻塞这段时间并通知所有连接的系统(如果有的话)断开连接，远端系统将在10s内检测到连接丢失并返回ID_CONNECTION_LOST。  

## 清理(Cleaning Up)

只需把引擎创建的实例传递给DestroyRakPeerInterface即可，你可能想通过该mid-program释放内存，但这是不需要的。  
```c++
RakNet::RakPeerInterface::DestroyInstance(rakPeer);
```

## 参阅(See Also)

* [Index](http://www.jenkinssoftware.com/raknet/manual/index.html)
* [Introduction](http://www.jenkinssoftware.com/raknet/manual/introduction.html)
* [System Overview](http://www.jenkinssoftware.com/raknet/manual/systemoverview.html)
* [Tutorial](http://www.jenkinssoftware.com/raknet/manual/tutorial.html)
* [Compiler Setup](http://www.jenkinssoftware.com/raknet/manual/compilersetup.html)