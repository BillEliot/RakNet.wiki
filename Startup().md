## 启动RakNet(Starting RakNet)

> StartupResult RakNet::RakPeerInterface::Startup( unsigned short maxConnections, SocketDescriptor *socketDescriptors, unsigned socketDescriptorCount, int threadPriority );

你应该做的第一件事就是调用RakPeerInterface::Startup()，Startup()将会：
1. 生成RakNetGUID，一个独一无二的标识该RakPeerInterface实例的标识符，你可以通过`RakNetGUID g = rakPeer->GetGuidFromSystemAddress(UNASSIGNED_SYSTEM_ADDRESS);`获取到该RakNetGUID。  
2. 分配一个可靠连接槽(reliable connection slots)数组，其由maxConnections参数定义。这可能是你的游戏最多可以连接的玩家数，或者你可能想给一些缓冲槽(buffer slot)分配额外的空间并手动控制某个玩家是否可以进入游戏。  
3. 创建一个或多个sockets，其由socketDescriptors参数定义。  

调用Startup()之前，一般只有原生UDP函数可用，其包括Ping(), AdvertiseSystem() 和 SendOutOfBand()。  

> maxConnections


