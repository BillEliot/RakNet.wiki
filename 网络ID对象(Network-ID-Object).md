## 网络ID对象(Network ID Object)

> NetworkIDObject和NetworkIDManager类允许使用普遍ID查询指针

NetworkIDObject类是一个可继承的可选类，它会自动分配标识符数值(NetworkID)给继承自它的对象。这对多人游戏很有用，因为除此以外，你无法引用在远程系统上动态分配的对象。  

在RakNet4中，NetworkID是全局独一无二的随机分配的8字节数值。旧版本的RakNet需要中央权限(服务端)才能分配NetworkID，这种方法已经被废弃了，因为当游戏模式是P2P或者有许多分布式服务器时，这会为程序员创造很多麻烦，如果某个客户端需要创建对象，这也需要额外工作，因为客户端必须分配一个临时ID，然后向服务端请求真正的NetworkID，之后再进行分配。  

NetworkIDObject类提供下面几个主要函数：  

### SetNetworkIDManager( NetworkIDManager *manager)

NetworkIDManager维护一个NetworkID列表以便查询。因此，它要求在调用GetNetworkID()或SetNetworkID()之前调用SetNetworkIDManager()，该列表不能简单设置为静态的原因是你可能需要多个NetworkIDManager，例如有多个互不交互的游戏世界。  

### NetworkID GetNetworkID( void )

如果之前调用了SetNetworkID()，该函数就会返回之前设置的值，否则就会为该对象生成一个新的，理论上独一无二的NetworkID。就内部而言，对象不会被分配给NetworkID直到GetNetworkID()被实际调用。在Client/Server应用中，如果所有对象都由服务端创建，那么对于客户端来说就没有必要生成NetworkID了。  

### SetNetworkID( NetworkID id )

给对象分配一个networkID。该函数使用的一个例子是服务端创建一个新的游戏对象并将该对象的数据发送给客户端，客户端会同时创建一个类，读取用户消息中编码的NetworkID，之后对该对象调用SetNetworkID()。  

NetworkIDManager类只有一个用户函数：  
```c++
template <class returnType>
returnType GET_OBJECT_FROM_ID(NetworkID x);
```

这是一个模板函数，因此应该像这样写：  
```c++
Solder *soldier = networkIdManager.GET_OBJECT_FROM_ID<Solider*>(networkId);
```

这有一个保存指针到类并再次取回的例子，使用了assert()来确保运行：  
```c++
class Soldier : public NetworkIDObject {}
int main(void)
{
NetworkIDManager networkIDManager;
Soldier *soldier = new Soldier;
soldier->SetNetworkIDManager(&networkIDManager);
NetworkID soldierNetworkID = soldier->GetNetworkID();
assert(networkIDManager.GET_OBJECT_FROM_ID<Soldier*>(soldierNetworkID)==soldier);
}
```

这有一个在远端计算机上创建对象并在服务端和客户端分配同一NetworkID的例子：  
**Server**  
```c++
void CreateSoldier(void)
{
Soldier *soldier = new Soldier;
soldier->SetNetworkIDManager(&networkIDManager);
RakNet::BitStream bsOut;
bsOut.Write((MessageID)ID_CREATE_SOLDIER);
bsOut.Write(soldier->GetNetworkID();
rakPeerInterface->Send(&bsOut,HIGH_PRIORITY,RELIABLE_ORDERED,0,UNASSIGNED_SYSTEM_ADDRESS,true);
}
```
**Client**  
```c++
Packet *packet = rakPeerInterface->Receive();
if (packet->data[0]==ID_CREATE_SOLDIER)
{
RakNet::BitStream bsIn(packet->data, packet->length, false);
bsIn.IgnoreBytes(sizeof(MessageID));
NetworkID soldierNetworkID;
bsIn.Read(soldierNetworkID);
Soldier *soldier = new Soldier;
soldier->SetNetworkIDManager(&networkIDManager);
soldier->SetNetworkID(soldierNetworkID);
}
```

> 静态对象

有时对象无需动态创建，而是已经存在于所有系统上并且预先都是已知的。例如，如果你有一个3面旗帜的地图，这3面旗帜
已经硬编码进了关卡设计，因此当关卡加载时，这3面旗帜就已经创建了，这就是静态对象，仍然可以被NetworkIDManager引用，通常使这些对象派生自NetworkIDObject并且调用SetNetworkIDManager()，之后就只是分配一个你选择的独一无二的ID。ID是什么并不重要，只要是独一无二的就行，因此你可以将旗帜1设为ID0，旗帜2设为ID1，旗帜3设为ID2。  

```c++
// All static network IDs added here.
enum StaticNetworkIDs
{
    CTF_FLAG_1,
    CTF_FLAG_2,
    CTF_FLAG_3,
};

class Flag : public NetworkIDObject
{
    // Level designer named the flag either flag1, flag2, or flag3, and this map will load identically on all systems
    Flag(std::string flagName, NetworkIDManager *networkIDManager) {

        SetNetworkIDManager(networkIDManager);

        if (flagName=="flag1") SetNetworkID(CTF_FLAG_1);
        else if (flagName=="flag2") SetNetworkID(CTF_FLAG_2);
        else if (flagName=="flag3") SetNetworkID(CTF_FLAG_3);
};
```

## 参阅

* [Index](http://jenkinssoftware.com/raknet/manual/index.html)