## 创建包(Creating Packets)

> 如何将你的游戏数据编码为包

运行RakNet的系统，事实上互联网中的所有系统，都普遍使用包(Packet)来通信。更确切的说，在UDP下为数据包(datagram)。每个由RakNet创建的包内含一或多个消息，消息可由你来创建(例如位置信息或生命值)，或有时由RakNet内部创建(例如ping)。RakNet协议规定，消息的第一个字节为一个从0至255的数字标识符，其用来表明该消息的类型。RakNet已经拥有一个供内部或插件使用的大型消息集，在MessageIdentifiers.h中可查看。  

例如，设置游戏世界中的一个有时限性的矿物，我们需要以下数据：  
* 矿物的坐标。其为3个浮点数：x, y, z, 你也可以使用自己的vector类型来代替浮点数。
* 一些所有系统都兼容的引用到该矿物的方法。[NetworkIDObject](http://www.jenkinssoftware.com/raknet/manual/networkidobject.html)类非常适合于此，假定Mine类继承自NetworkIDObject，之后我们需要存储的就只是矿物的NetworkID(获取更多信息，参考[Receiving Packets](http://www.jenkinssoftware.com/raknet/manual/receivingpackets.html)，[Sending Packets](http://www.jenkinssoftware.com/raknet/manual/sendingpackets.html))。
* 谁拥有该矿物。如果有人拾取了该矿物，我们就知道该把矿物归属于谁。内建的玩家引用————SystemAddress，适合于此，你可以使用GetExternalID()来获取SystemAddress。
* 何时放置该矿物。假设该矿物会在10s后自动解体，我们需要获得正确的时间以致于该矿物在不同客户端上不会以不同的时间解体，这非常重要。幸运的是，RakNet可以使用内建的[Timestamping](http://www.jenkinssoftware.com/raknet/manual/timestamping.html)处理此问题。

> 使用structure还是bitstream

无论如何，最后你发送的数据都将是字符流。有两种简单的方法将你的数据编码为字符流，一种是创建一个结构体并将其转换为(char*)，另一种是内建的[BitStream](http://www.jenkinssoftware.com/raknet/manual/bitstreams.html)类。  

创建结构体的优势是非常便于修改数据结构并查看具体发送的数据，因为发送者和接收者共享同一定义该结构体的源文件，所以可以避免数据转换时出错，还没有数据错乱或使用错误类型的风险。创建结构体的劣势是必须经常修改并重新编译很多文件，失去bitstream类的自动压缩功能，并且RakNet不能自动按字节序交换(endian-swap)结构体成员。  

使用bitstream的优势是无需修改外部文件就可以使用它，只需创建bitstream，然后按任何序列写入数据即可。你可以使用'compressed'版本的写和读方法来写入数据，它会使用更少的bit，并且bool只占用一个bit。你可以动态地写数据，在某些条件为True或False时写入某些值。BitStream将会自动按字节序交换(endian-swap)使用Serialize()、Write()和Read()写入的数据。使用bitstream的劣势是当下很容易出错，可能读取数据与写入数据的方式不一致————错误的次序、错误的数据类型或其他错误。  

我们将会介绍创建包的两种方式。  

## 使用结构体创建包(Creating Packets with structs)

正如之前提到的，RakNet协议规定了如何标识包的类型，数据的首字节为单字节枚举类型(enum)，其明确了数据类型，随后是需传输的数据。包含时间戳(time stamp)的包，首字节为ID_TIMESTAMP，随后的四个字节为实际时间戳值，之后才是包的标识符，最后为实际需传输的数据。  

> 非Timestamping包

```c++
#pragma pack(push, 1)
struct structName
{
    unsigned char typeId; // Your type here
    // Your data here
};
#pragma pack(pop)
```

注意`#pragma pack(push,1)`和`#pragma pack(pop)`，其强制编译器(本文为VC++)将结构体按字节对齐(byte-aligned)打包(pack)。查看编译器文档以获取更多信息。

> Timestamping包

```c++
#pragma pack(push, 1)
struct structName
{
    unsigned char useTimeStamp; // Assign ID_TIMESTAMP to this
    RakNet::Time timeStamp; // Put the system time in here returned by RakNet::GetTime() or some other method that returns a similar value
    unsigned char typeId; // Your type here
    // Your data here
};
#pragma pack(pop)
```

注意当发送结构体时，RakNet对于时间戳(timeStamp)采用网络字节序(network order)，在时间戳域最好使用BitStream::EndianSwapBytes()，之后接收数据读取时间戳时，使用`if (bitStream->DoEndianSwap()) bitStream->ReverseBytes(timeStamp, sizeof(timeStamp)`。如果使用BitStreams的话，这些不是必须的。  

对于我们具有时限性的矿物，我们需要使用时间戳(timestamping)的形式，因此最后的结构体应该像下面这样:  
```c++
#pragma pack(push, 1)
struct structName
{
    unsigned char useTimeStamp; // Assign ID_TIMESTAMP to this
    RakNet::Time timeStamp; // Put the system time in here returned by RakNet::GetTime()
    unsigned char typeId; // You should put here an enum you defined after the last one defined in MessageIdentifiers.h, lets say. 
    ID_SET_TIMED_MINE
    float x,y,z; // Mine position
    NetworkID networkId; // NetworkID of the mine, used as a common method to refer to the mine on different computers
    SystemAddress systemAddress; // The SystenAddress of the player that owns the mine
};
#pragma pack(pop)
```

正如以上注释，我们必须为自己的包类型定义枚举，这样当数据流被接受时，我们才知道这个包代表什么。你应将枚举定义为从ID_USER_PACKET_ENUM开始，如下所示：  
```c++
// Define our custom packet ID's
enum {
    ID_SET_TIMED_MINE = ID_USER_PACKET_ENUM,
    // More enums....
};
```

**注意不能在结构体中直接或间接使用指针**  
一个相当普遍的错误是在结构体中使用单纯指针或指向类的指针并认为该指针指向的数据会通过网络传输，然而并非是这样————传输的只是这个指针的地址。  

> 嵌套结构

对于嵌套结构也没问题，只需注意首字节永远决定该包的类型。  
```c++
#pragma pack(push, 1)
struct A
{
    unsigned char typeId; // ID_A
};
struct B
{
    unsigned char typeId; // ID_A
};
struct C // Struct C is of type ID_A
{
    A a;
    B b;
}
struct D // Struct D is of type ID_B
{
    B b;
    A a;
}
#pragma pack(pop)
```

## 使用Bitstreams创建包(Creating Packets with Bitstreams)

> 使用bitstreams以更少消耗写入数据

以前面的矿物例子为例，这次使用bitstream，所有数据与之前一样。  
```c++
MessageID useTimeStamp; // Assign this to ID_TIMESTAMP
RakNet::Time timeStamp; // Put the system time in here returned by RakNet::GetTime()
MessageID typeId; // This will be assigned to a type I've added after ID_USER_PACKET_ENUM, lets say ID_SET_TIMED_MINE
useTimeStamp = ID_TIMESTAMP;
timeStamp = RakNet::GetTime();
typeId=ID_SET_TIMED_MINE;
Bitstream myBitStream;
myBitStream.Write(useTimeStamp);
myBitStream.Write(timeStamp);
myBitStream.Write(typeId);
// Assume we have a Mine* mine object
myBitStream.Write(mine->GetPosition().x);
myBitStream.Write(mine->GetPosition().y);
myBitStream.Write(mine->GetPosition().z);
myBitStream.Write(mine->GetNetworkID()); // In the struct this is NetworkID networkId
myBitStream.Write(mine->GetOwner()); // In the struct this is SystemAddress systemAddress
```

如果我们将myBitStream传递给RakPeerInterface::Send，其在内部与类型转换后的结构体完全一致。现在来尝试改进一下，假定因为某些原因，具有时限性的矿物在(0,0,0)。  
```c++
unsigned char useTimeStamp; // Assign this to ID_TIMESTAMP
RakNet::Time timeStamp; // Put the system time in here returned by RakNet::GetTime()
unsigned char typeId; // This will be assigned to a type I've added after ID_USER_PACKET_ENUM, lets say ID_SET_TIMED_MINE
useTimeStamp = ID_TIMESTAMP;
timeStamp = RakNet::GetTime();
typeId=ID_SET_TIMED_MINE;
Bitstream myBitStream;
myBitStream.Write(useTimeStamp);
myBitStream.Write(timeStamp);
myBitStream.Write(typeId);
// Assume we have a Mine* mine object
// If the mine is at 0,0,0, use 1 bit to represent this
if (mine->GetPosition().x==0.0f && mine->GetPosition().y==0.0f && mine->GetPosition().z==0.0f)
{
    myBitStream.Write(true);
}
else
{
    myBitStream.Write(false);
    myBitStream.Write(mine->GetPosition().x);
    myBitStream.Write(mine->GetPosition().y);
    myBitStream.Write(mine->GetPosition().z);
}
myBitStream.Write(mine->GetNetworkID()); // In the struct this is NetworkID networkId
myBitStream.Write(mine->GetOwner()); // In the struct this is SystemAddress systemAddress
```

这无形中节省了发送三个浮点数的消耗，现在只需1bit。  

> 普遍错误

当向bitstream写入首字节时，一定要将其转换为(MessageID) 或 (unsigned char)。如果只是直接写入枚举，就要写一个全整形(4 bytes)。  

*正确：*  
```c++
bitStream->Write((MessageID)ID_SET_TIMED_MINE);
```
*错误：*  
```c++
bitStream->Write(ID_SET_TIMED_MINE);
```

错误写法下，RakNet会认为首字节为0(ID_INTERNAL_PING，内部保留值)，你将永远不会获取到它。  

> 写字符串

使用数组写字符串可能会溢出BitStream，一种可行方式是写长度(length)，之后的数据如下：  
```c++
void WriteStringToBitStream(char *myString, BitStream *output)
{
    output->Write((unsigned short) strlen(myString));
    output->Write(myString, strlen(myString);
}
```

解包也是类似的。然而，这种方式不是很有效。RakNet提供内建的字符串压缩功能，为stringCompressor，它是一个全局实例，使用它，WriteStringToBitStream就变成了：  
```c++
void WriteStringToBitStream(char *myString, BitStream *output)
{
    stringCompressor->EncodeString(myString, 256, output);
}
```

其不仅编码字符串(因此不易被包嗅探器(packet sniffers)读取)，而且还压缩字符串。解码字符串将使用：  
```c++
void WriteBitStreamToString(char *myString, BitStream *input)
{
    stringCompressor->DecodeString(myString, 256, input);
}
```

256是写和读字节的最大值，在EncodeString()中，如果字符串小于256，将会写入全部字符串；如果大于256，将会被截断，以便解码为具有256个字符的数组，包含null结束符。  

RakNet也有一个字符串类，RakNet::RakString，见RakString.h。  
```c++
RakNet::RakString rakString("The value is %i", myInt);
bitStream->write(rakString);
```

RakString的速度大约为std::string的3倍。  
使用RakWString以支持Unicode。  

> 程序员笔记

1. 你还可以将结构体直接写入Bitstream，只需将其转换为(char*)。其将使用memcpy复制该结构体。对于结构体，其不会解析指针，因此不应该将指针写入bitstream。  
2. 如果经常使用某个字符串，可以使用StringTable类，其原理与StringCompressor一样，但是可以发送两个字节代替一个已知字符串。  

## 参阅

* [Index](http://www.jenkinssoftware.com/raknet/manual/index.html)
* [Sending Packets](http://www.jenkinssoftware.com/raknet/manual/sendingpackets.html)
* [Receiving Packets](http://www.jenkinssoftware.com/raknet/manual/receivingpackets.html)
* [Timestamping](http://www.jenkinssoftware.com/raknet/manual/timestamping.html)