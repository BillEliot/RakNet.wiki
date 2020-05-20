## 启动RakNet(Starting RakNet)

> StartupResult RakNet::RakPeerInterface::Startup( unsigned short maxConnections, SocketDescriptor *socketDescriptors, unsigned socketDescriptorCount, int threadPriority );

你应该做的第一件事就是调用RakPeerInterface::Startup()，Startup()将会：
1. 生成RakNetGUID，一个独一无二的标识该RakPeerInterface实例的标识符，你可以通过`RakNetGUID g = rakPeer->GetGuidFromSystemAddress(UNASSIGNED_SYSTEM_ADDRESS);`获取到该RakNetGUID。  
2. 分配一个可靠连接槽(reliable connection slots)数组，其由maxConnections参数定义。这可能是你的游戏最多可以连接的玩家数，或者你可能想给一些缓冲槽(buffer slot)分配额外的空间并手动控制某个玩家是否可以进入游戏。  
3. 创建一个或多个sockets，其由socketDescriptors参数定义。  

调用Startup()之前，一般只有原生UDP函数可用，其包括Ping(), AdvertiseSystem() 和 SendOutOfBand()。  

> maxConnections

RakNet会预先分配最多内存用于连接其他系统，明确maxConnections作为该RakPeerInterface实例和其他实例之间最多支持连接数(传入和传出)。注意如果你想让其他系统连接到你，你还需要使用一个小于等于maxConnections的值调用SetMaximumIncomingConnections()。  

> socketDescriptors

95%情况下，你可以这样传递该参数：  
```c++
SocketDescriptor(MY_LOCAL_PORT, 0);
```
对于MY_LOCAL_PORT，如果跑的是server或peer，你必须将其设置为server或peer运行的的端口，这是你将传递给Connect()的remotePort参数。如果跑的是client，如果你想的话也可以设置，或者使用0来自动选择一个空闲端口。注意在Linux上，你需要有管理员权限才能使用小于等于1000的端口。一些端口是保留的，尽管没有什么阻止你使用它们。查看[http://www.iana.org/assignments/port-numbers](http://www.iana.org/assignments/port-numbers)  
如果需要的话，你也可以创建一个socket descriptors数组：  
```c++
SocketDescriptor sdArray[2];
sdArray[0].port=SERVER_PORT_1;
strcpy(sdArray[0].hostAddress, "192.168.0.1");
sdArray[1].port=SERVER_PORT_2;
strcpy(sdArray[1].hostAddress, "192.168.0.2");
if (rakPeer->Startup( 32, 30, &sdArray, 2 )
OnRakNetStarted();
```
这是提供给高级用户以便其绑定多块网卡，例如一张卡连接LAN后的安全服务器，另一张连接internet。为了访问不同的绑定，你可以传递绑定索引(index of the binding)给RakPeerInterface中具有connectionSocketIndex参数的函数来使用。  
IPV6是较新的网络协议，不像94.198.81.195这样的地址，你可能得到类似fe80::7c:31f7:fec4:27de%14的地址。使用16字节编码而不是4字节，因此对于游戏来说，IPV6效率不高，积极的一面是，NAT穿透不再需要了且不应该使用IPV6，因为IPV6有足够的地址以至于路由器不需要创建地址映射(address mappings)。  
IPV6默认关闭，想要开启IPV6支持，将socket family设置为AF_INET6，例如：  
```c++
socketDescriptor.socketFamily=AF_INET6;
```
IPV6套接字只能连接到其他的IPV6套接字，相似的，IPV4(默认)套接字只能连接到其他的IPV4套接字。  

> threadPriority

对于Windows系统，这是传递给_beginthreadex()的RakPeer更新线程的优先级。对于Linux系统，它被传递给pthread_attr_setschedparam()用于pthread_creat()。默认为-99999，在Windows上意为使用优先级0(NORMAL_PRIORITY)，在Linux上意为使用优先级1000。对于Windows，使用默认值即可，对于Linux，你需要将其设置为通常用于普通优先级线程的任何值。  

## 参阅

* [Index](http://www.jenkinssoftware.com/raknet/manual/index.html)
* [FAQ](http://www.jenkinssoftware.com/raknet/manual/faq.html)