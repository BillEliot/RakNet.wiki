## IPV6支持(IPV6 support)

> IPV6地址和与IPV4的差别

IPV6是新一代IP地址，IPV6被开发出来的原因是所有可用的IPV4地址都已经被分配掉了。随时间推移，行业会逐渐过渡到IPV6，因此为未来一代的应用支持IPV6是很有必要的。  

IPV4使用4字节代表IP地址，例如127.0.0.1。IPV6使用16字节，例如fe80::7c:31f7:fec4:27de。当RakNetDefines.h中的RAKNET_SUPPORT_IPV6设为1时(默认就是)，IPV6支持将会构建进RakNet。  

IPV4的回环(loopback)地址是127.0.0.1，IPV6的回环地址是::1。IPV4的广播(broadcast)地址是255.255.255.255，IPV6不支持广播，如果配置你的路由器，它确实可以支持多播(multicast)，IPV6没有默认的多播地址，意味着如果最终用户不手动配置的话，那么LANServerDiscovery就不会起作用。  

当只使用IPV6时，NAT穿透不是必要的，只要知道某个系统的IP地址，就可以直接连接到该系统，即使该系统在路由之下。  

IPV4的sockets/IP地址不能连接到IPV6的sockets/IP地址，反之亦然。  

在同一端口开启两套socket是很有效的，一套用于IPV4，另一套用于IPV6，你可以在下面的代码片段看到。  

### 支持IPV6

该代码源于ChatExampleServer工程。如果条件允许，它就开启两套socket，第二套socket支持IPV6。不是所有的操作系统都默认或完全支持IPV6，因此让步是很有必要的。  
```c++
RakNet::SocketDescriptor socketDescriptors[2];
socketDescriptors[0].port=atoi(portstring);
socketDescriptors[0].socketFamily=AF_INET; // Test out IPV4
socketDescriptors[1].port=atoi(portstring);
socketDescriptors[1].socketFamily=AF_INET6; // Test out IPV6
bool b = server->Startup(4, socketDescriptors, 2 )==RakNet::RAKNET_STARTED;
server->SetMaximumIncomingConnections(4);
if (!b)
{
    printf("Failed to start dual IPV4 and IPV6 ports. Trying IPV4 only.\n");
    // Try again, but leave out IPV6
    b = server->Startup(4, socketDescriptors, 1 )==RakNet::RAKNET_STARTED;
    if (!b)
    {
        puts("Server failed to start. Terminating.");
        exit(1);
    }
}
```

正如你所见，启用IPV6的方法就是将SocketDescriptor结构体中的socketFamily设为AF_INET6，默认是AF_INET(IPV4)。  

截至本文编写时，RakNet的主机平台(console platform)不支持IPV6。

## 参阅

* [Index](http://jenkinssoftware.com/raknet/manual/index.html)