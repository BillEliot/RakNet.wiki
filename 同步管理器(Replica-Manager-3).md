> 同步管理器插件接口实现(Replica Manager 3 Plugin Interface Implementation)

## 同步管理器实现概述

任何需要在游戏进行中创建和销毁对象(object)的游戏，几乎是所有的游戏，都面临至少三个问题：  
* 如何广播现存游戏对象给新连接玩家
* 如何广播新创建游戏对象给现存玩家
* 如何广播已销毁游戏对象给现存玩家

其他潜在问题取决于复杂度和优化程度  
* 当玩家移动时，如何动态创建和销毁对象
* 出于编程或图形原因(例如发射子弹)，必要时如何允许客户端在本地创建对象
* 如何更新随时间推移而改变的对象

大多数这些问题的解决方案通常都是很简单的，然而还是需要相当的工作和Debug，对于每个对象都要有几十行代码。  

ReplicaManager3被设计成一个普遍的、可重写的插件用来自动处理尽可能多的这些细节。ReplicaManager3可以自动创建和销毁对象，下载游戏世界给新玩家，管理玩家和根据需要自动序列化，它也包括自动转发消息和当序列化的成员数据改变时自动序列化对象这样的高级功能。  

### 运行次序(Order of operations)

对象按照它们使用ReplicaManager3::Reference()注册的次序来远程创建。所有在同一tick中创建或销毁的对象都将在同一包中创建或销毁，这意味着所有构建和销毁对象的调用都由同一RakPeerInterface::Receive()调用触发。  

Serialize()在构造函数(Construction)后调用，因此，所有对象都将被创建并且对于任何创建的更新tick的对象，DeserializeConstruction()都早于Serialize()调用。不像构造函数，根据带宽能力，Serialize()调用可能会扩散到RakPeerInterface::Receive()的多个调用，因此，确保在初始SerializeConstruction()调用中发送了正确设置对象所需的所有必要数据，因为不能保证在同一tick中收到Deserialize()。  

对象第一次发送到远端系统后，一旦所有对象都被构建和Deserialized()，将会调用Connection_RM3::DeserializeOnDownloadComplete()。  

### 依赖解决方案(Dependency resolution)

如果一个对象引用了另一个对象(例如，一把枪有一个指向其拥有者的指针)，那么依赖对象就需要首先被创建，对于一把有一个指向其拥有者指针的枪，其拥有者将会被首先创建，这把枪将会序列化其拥有者的NetworkID，并在它的DeserializeConstruction()调用中查找其拥有者。这可以通过按照该次序使用ReplicaManager3::Reference()注册对象实现。  

有时会出现一个不能通过重新排序解决的依赖链，例如，一个玩家有一个背包列表，背包中的每个物品都有一个指向其拥有者的指针，这时或者可能出现循环链(circular chain)，在该链中，A依赖B，B依赖C，C依赖A，或者可能无法对对象重新排序。对于这些情况，可以在Replica3::PostDeserializeConstruction()回掉中解决依赖问题，在给定的更新tick中，PostDeserializeConstruction()在所有对象的DeserializeConstruction()完成后调用，因此所有将要被创建的对象都要通过它创建。  

### 静态对象(Static Objects)

有时某个对象已经存在游戏世界中了并且所有系统都已知晓，例如，关卡加载的一扇门。这种情况下，通常不希望服务器传递对象创建消息，因为这会导致出现两扇相同的门。然而还是想引用和序列化该对象，例如开门和关门，或者门的剩余生命值。  
1. 将对象继承自Replica3。
2. 对对象调用replicaManager3->Reference()之前，调用replica3Object->SetNetworkIDManager(replicaManager3->GetNetworkIDManager())。
3. 对对象调用replicaManager3->Reference()之前，调用replica3Object->SetNetworkID(unique64BitIDLoadedWithLevel)。
4. 自host/server的QueryConstruction()返回RM3CS_ALREADY_EXISTS_REMOTELY，否则返回RM3CS_ALREADY_EXISTS_REMOTELY_DO_NOT_CONSTRUCT。作为选择，使用QueryConstruction_PeerToPeer()的R3P2PM_STATIC_OBJECT_CURRENTLY_AUTHORITATIVE或R3P2PM_STATIC_OBJECT_NOT_CURRENTLY_AUTHORITATIVE。  
5. WriteAllocationID(), SerializeConstruction(), DeserializeConstruction()不能用于静态对象，且可有空实现。
6. 如果对象不会通过网络销毁，执行QueryActionOnPopConnection()返回RM3AOPC_DO_NOTHING。SerializeDestruction(), DeserializeDestruction(), DeallocReplica()可有空实现。
7. 从QueryRemoteConstruction()返回您想要的任何内容，因为它不会被调用。
8. 使用QuerySerialization()从序列化对象的系统中返回RM3QSR_CALL_SERIALIZE，典型的是P2P主机或服务器。如果一个系统目前不是，但是以后可以成为一台主机，例如使用主机迁移(host migration)的P2P，返回RM3QSR_DO_NOT_CALL_SERIALIZE，否则返回RM3QSR_NEVER_CALL_SERIALIZE。作为选择，使用QuerySerialization_PeerToPeer()的R3P2PM_STATIC_OBJECT_CURRENTLY_AUTHORITATIVE或R3P2PM_STATIC_OBJECT_NOT_CURRENTLY_AUTHORITATIVE。
9. 将一次性的初始化数据写入SerializeConstructionExisting()中的BitStream，在DeserializeConstructionExisting()中读取。仅当QueryConstruction()返回RM3CS_ALREADY_EXISTS_REMOTELY时才调用该函数。
10. 在Serialize()中写入每tick的序列化数据，在Deserialize()中读取。

RM3CS_ALREADY_EXISTS_REMOTELY使ReplicaManager3考虑了存在于其他系统上的门，因此当Serialize()调用时，更新将仍会发送到其他系统，但是会跳过SerializeConstruction()调用和对象创建。  

## 结合FullyConnectedMesh2

