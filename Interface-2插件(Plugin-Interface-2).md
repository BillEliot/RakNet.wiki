## Interface 2插件(Plugin Interface 2)

> Plugin Interface 2概述

PluginInterface2.h是一个基于RakNet的类接口，其提供自动功能。它可以在消息到达用户前对其进行拦截、修改和创建。插件可以附加到RakPeerInterface或PacketizedTCP。插件在每次Receive()调用时更新。为了使用插件，派生基类并实现想要处理的虚函数，之后调用RakPeerInterface::AttachPlugin()注册类。  

这些事大多数情况下可能需要处理的虚函数：  
```c++
/// Update is called every time a packet is checked for .
virtual void Update(void);

/// OnReceive is called for every packet.
/// \param[in] packet the packet that is being returned to the user
/// \return True to allow the game and other plugins to get this message, false to absorb it
virtual PluginReceiveResult OnReceive(Packet *packet);

/// Called when a connection is dropped because the user called RakPeer::CloseConnection() for a particular system
/// \param[in] systemAddress The system whose connection was closed
/// \param[in] rakNetGuid The guid of the specified system
/// \param[in] lostConnectionReason How the connection was closed: manually, connection lost, or notification of disconnection
virtual void OnClosedConnection(SystemAddress systemAddress, RakNetGUID rakNetGUID, PI2_LostConnectionReason lostConnectionReason );

/// Called when we got a new connection
/// \param[in] systemAddress Address of the new connection
/// \param[in] rakNetGuid The guid of the specified system
/// \param[in] isIncoming If true, this is ID_NEW_INCOMING_CONNECTION, or the equivalent
virtual void OnNewConnection(SystemAddress systemAddress, RakNetGUID rakNetGUID, bool isIncoming);
```

## 参阅

* [Index](http://jenkinssoftware.com/raknet/manual/index.html)