## RPC4插件(RPC4 Plugin)

> 在本地和远端系统上调用C函数

RPC4包含函数的字符串标识符和其指针的映射。  

### 注册函数

使用RegisterSlot()或RegisterBlockingFunction()注册函数。  
```c++
void RegisterSlot(const char *sharedIdentifier, void ( *functionPointer ) ( RakNet::BitStream *userData, Packet *packet ), int callPriority);
bool RegisterBlockingFunction(const char* uniqueID, void ( *functionPointer ) ( RakNet::BitStream *userData, RakNet::BitStream *returnData, Packet *packet ));
```

* 第一个参数是代表该函数的字符串，它可以和函数名一致
* 第二个参数是调用该函数的指针，如果该函数为阻塞函数(blocking function)，参数列表就应包含一个返回数据给调用者的BitStream。  

RPC4GlobalRegistration类可以在函数声明处注册函数，例如：  
```c++
void CFunc1( RakNet::BitStream *bitStream, Packet *packet ) {}
RPC4GlobalRegistration cfunc1reg("CFunc1", CFunc1);
```

如果大量使用RPC4GlobalRegistration，可能需要在RakNetDefines.h中修改RPC4_GLOBAL_REGISTRATION_MAX_FUNCTIONS为一个高值。  

### 调用函数

使用Signal()函数调用非阻塞函数(non-blocking function)，否则使用CallBlocking()。  
```c++
void Signal(const char *sharedIdentifier, RakNet::BitStream * bitStream, PacketPriority priority, PacketReliability reliability, char orderingChannel, const AddressOrGUID systemIdentifier, bool broadcast, bool invokeLocal);
bool CallBlocking( const char* uniqueID, RakNet::BitStream * bitStream, PacketPriority priority, PacketReliability reliability, char orderingChannel, const AddressOrGUID systemIdentifier, RakNet::BitStream *returnData );
```

Signal()可以调用所有使用RegisterSlot()标识符注册的函数，包括同一系统上的。CallBlocking()只能调用单一系统上的单个由RegisterBlockingFunction()注册的函数。CallBlocking()不会返回直到远端系统回复或者该远端系统连接丢失。  

参阅Samples/RPC4查看该插件的演示程序。  

## 参阅

* [Index](http://jenkinssoftware.com/raknet/manual/index.html)