## 连接到其他系统(Connecting to other systems)

### 寻找连接对象

寻找连接对象的5种方法：
1. 直接IP式(你已经了解了)
2. 局域网广播(LAN Broadcast)
3. 使用 云服务器/云客户端(CloudServer/CloudClient) 插件
4. 使用 大厅服务器(Lobby server) 或 RoomsPlugin
5. 使用MasterServer2(译者按：年代久远，可能已失效。)

> #1：直接IP式

从代码角度讲，最简单的方法是就是硬编码一个IP地址或域名，或者给用户提供一个GUI，让他们输入想要连接的IP地址，大多数的样例使用这种方法，早在网络游戏首次面世时，这是唯一可用的选择。  

**优势：**  
* 可用于没有GUI需求的程序员和美术
* 如果IP和域名是固定的，例如独立服务器，这就是正确的方案

**劣势：**  
* 不灵活的
* 用户将只能与已经了解的玩家游玩

**注意：使用 127.0.0.1 或 localhost 来连接同一计算机上的另一个RakPeer实例或者应用程序**  

> #2: 局域网广播

RakNet提供广播包来寻找局域网中其他系统的功能，其使用可选数据发送和接收以标识应用程序。LANServerDiscovery样例演示了这项技术。  
在RakPeerInterface.h中，Ping()可以这样做，像这样：  
```c++
rakPeer->Ping("255.255.255.255", REMOTE_GAME_PORT, onlyReplyOnAcceptingConnections);
```
`REMOTE_GAME_PORT`应是其他系统上你关注的应用正在使用的端口号。`onlyReplyOnAcceptingConnections`是一个布尔值，其表示其他系统是否应该答复，即时他们没有可用连接供你连接。  
开放系统应该答复ID_UNCONNECTED_PONG，例如：  
```c++
if (p->data[0]==ID_UNCONNECTED_PONG)
{
    RakNet::TimeMS time;
    RakNet::BitStream bsIn(packet->data,packet->length,false);
    bsIn.IgnoreBytes(1);
    bsIn.Read(time);
    printf("Got ping from %s with time %i\n", p->systemAddress.ToString(), RakNet::GetTime() - time);
}
```
想要发送自定义用户数据，调用`RakPeer::SetOfflinePingResponse(customUserData, lengthInBytes);`，RakNet将会复制传递给它的数据并将其附加(append)到ID_UNCONNECTED_PONG返回。  
**注意：RakPeer.cpp中硬编码定义了MAX_OFFLINE_DATA_LENGTH，其限制自定义用户数据的长度。如果你的数据长度大于这个定义值，你可以改变这个值并重新编译。**  

**优势：**  
* 程序启动时，你可以自动加入游戏，不需要GUI或者用户交互
* 在局域网中寻找游戏的最佳方法

**劣势：**  
* 不能用于internet
* 不如[lightweight database plugin](http://www.jenkinssoftware.com/raknet/manual/lightweightdatabase.html)灵活

> #3: 云服务器/云客户端(CloudServer/CloudClient) 插件

[CloudServer/CloudClient](http://www.jenkinssoftware.com/raknet/manual/cloudcomputing.html)插件不需额外修改就可作为一个目录服务器  

**优势：**  
* 可定制
* 当内存从另一个系统更新时，您可以订阅更新通知(You can subscribe to update notifications when memory has been updated from another system)

**劣势：**  
* 只能扩展到几百个用户
* 你必须有一台自己的服务器

> #4：大厅服务器(Lobby server) 或 RoomsPlugin

如果你正在使用的服务不提供lobby，在PC上，我们提供具有相似功能的数据库代码。lobby服务器为用户提供数据库驱动的服务来互动和开始游戏，它提供例如好友、匹配、邮件、排名、即时消息、房间等特性。  
查看示例 Lobby2Server_PGSQL 和 Lobby2Client 来了解如何使用这些特性。  

**优势：**  
* 玩家加入游戏的最灵活方案
* 允许玩家开始游戏前进行互动
* 建立社区
* 支持多标题(Supports multiple titles)

**劣势：**  
* 需要一个独立的专用服务器运行该插件，且该服务器必须支持数据库
* 相较于一个简单的游戏列表，该插件的特性庞大和复杂，在时间和代码上花费较多

> #5: MasterServer2

我们为客户维护着一台master server。(译者按：年代久远，可能已不再维护。)  

**优势：**  
* 简单
* 易用
* 无需自建服务器

**劣势：**  
* 需要特殊授权才可使用该服务器资源

### 初次连接尝试

一旦你知道了要连接的远程系统的IP地址，使用RakPeerInterface::Connect()开始异步连接尝试，连接参数是：  
```c++
ConnectionAttemptResult Connect( const char* host, unsigned short remotePort, const char *passwordData, int passwordDataLength, PublicKey *publicKey=0, unsigned connectionSocketIndex=0, unsigned sendConnectionAttemptCount=6, unsigned timeBetweenSendConnectionAttemptsMS=1000, RakNet::TimeMS timeoutTime=0 )
```
* host是IP地址或域名
* remotePort是远程系统正在监听的端口，也就是传递到Startup()函数的端口号
* passwordData是伴随连接请求发送的可选二进制数据，如果这个数据和传递到RakPeerInterface::SetPassword()的数据不匹配，远程系统将返回ID_INVALID_PASSWORD
* passwordDataLength是passwordData的字节长度
* publicKey是远程系统上传递给InitializeSecurity()的public key参数，如果你不使用安全措施，传递0即可
* connectionSocketIndex是传递给RakPeer::Startup()的socketDescriptors参数的套接字描述符数组的索引，其用于确定连接要用的套接字
* sendConnectionAttemptCount是不能连接放弃之前要发送的数据包量。这也用于三种不同MTU大小的MTU检测，因此该参数默认值为12意为以每个MTU大小发送4次，其应该足够容忍任何合理丢包。较低的值意味着ID_CONNECTION_FAILED将更快地返回给您
* timeBetweenSendConnectionAttemptsMS是尝试下一次连接之前需等待的时间(毫秒)，一个不错的值是预期ping时间的4倍
* timeoutTime是需等待的时间(毫秒)，对于该连接，是消息不能被送达，放弃远程系统之前需等待的时间

Connect()尝试成功会返回CONNECTION_ATTEMPT_STARTED，失败会返回其他。  
**注意：Connect()返回true并不意味着已经连接，成功会收到ID_CONNECTION_REQUEST_ACCEPTED消息，失败会收到错误消息之一。**  

### Packet::data结构体的第一个字节为返回的连接消息

* 连接关闭：ID_DISCONNECTION_NOTIFICATION, ID_CONNECTION_LOST
* 新连接：ID_NEW_INCOMING_CONNECTION, ID_CONNECTION_REQUEST_ACCEPTED
* 连接尝试失败：ID_CONNECTION_ATTEMPT_FAILED, ID_REMOTE_SYSTEM_REQUIRES_PUBLIC_KEY, ID_OUR_SYSTEM_REQUIRES_SECURITY, ID_PUBLIC_KEY_MISMATCH, ID_ALREADY_CONNECTED, ID_NO_FREE_INCOMING_CONNECTIONS, ID_CONNECTION_BANNED, ID_INVALID_PASSWORD, ID_INCOMPATIBLE_PROTOCOL_VERSION, ID_IP_RECENTLY_CONNECTED

### 分析ID_CONNECTION_ATTEMPT_FAILED

ID_CONNECTION_ATTEMPT_FAILED是一个泛泛的消息，其意为没有和远端系统建立通信，可能的原因包括：  
* IP地址是错误的
* 远端系统未运行RakNet，或RakPeerInterface::Startup()未调用
* 远端系统已经运行RakNet，但未调用RakPeerInterface::SetMaximumIncomingConnections()
* 本机或远端系统的防火墙阻断了已选择端口的UDP包
* 远端系统的路由器阻断了已选择端口的接入UDP包，查看[NAT Punchthrough](http://www.jenkinssoftware.com/raknet/manual/natpunchthrough.html)插件解决该问题
* Windows Vista系统上，网络驱动安全服务包(network driver security service pack)有时会中断UDP，不只是RakNet，甚至是DirectPlay。该服务包应该回滚且不被安装。
* [Secure connections](http://www.jenkinssoftware.com/raknet/manual/secureconnections.html)已启用，并且你的系统未通过安全检查
* 你的IP地址被RakPeerInterface::AddToBanList()BAN掉了，注意例如[connection filter](http://www.jenkinssoftware.com/raknet/manual/connectionFilter.html)的插件有可以自动BAN掉IP地址的选项

假设你已成功连接，是时候到下一章了：[Creating Packets](http://www.jenkinssoftware.com/raknet/manual/creatingpackets.html)

## 参阅(See Also)

* [Index](http://www.jenkinssoftware.com/raknet/manual/index.html)
* [Connection Filter](http://www.jenkinssoftware.com/raknet/manual/connectionFilter.html)
* [Creating Packets](http://www.jenkinssoftware.com/raknet/manual/creatingpackets.html)
* [Lightweight Database plugin](http://www.jenkinssoftware.com/raknet/manual/lightweightdatabase.html)
* [NAT Punchthrough plugin](http://www.jenkinssoftware.com/raknet/manual/natpunchthrough.html)
* [Secure connections](http://www.jenkinssoftware.com/raknet/manual/secureconnections.html)
* [FAQ](http://www.jenkinssoftware.com/raknet/manual/faq.html)