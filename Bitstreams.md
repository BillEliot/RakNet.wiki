## Bitstream概述(Bitstream Overview)

> 描述

bitstream类为RakNet命名空间(namespace)下的一个辅助类，其用来包裹(warp)动态数组以打包和解包bit。其有四个主要好处：  
1. 动态创建包
2. 压缩
3. 写bit
4. 字节序交换

使用结构体就必须预先定义结构体并将其转换为(char*)，使用bitstream就可以基于上下文(context)选择实时(runtime)写区块(blocks)。Bitstreams可以使用SerializeBitsFromIntegerRange()和SerializeFloat16()压缩原生类型。  

你也可以写bit，大多数情况下无需关心这个，然而，当写bool时，它会自动地只写一个bit，这也对加密很有用，因为你的数据不再是字节对齐(byte aligned)。  

> 写数据

Bitstream是模板化(templated)的，因此其支持任何类型的数据，如果是内建类型，例如NetworkIDObject，它会使用部分专门化的模板更有效率的写类型；如果是原生类型或结构体，它会写独立的bit，类似memcpy。你可以将包含多数据成员的结构体传递给bitstreams，然而，你可能希望序列化每个独立的元素来进行正确的[字节序交换(endian swapping)](http://en.wikipedia.org/wiki/Endianness)(例如用于PC和Mac的通信)。  
```c++
struct MyVector
{
float x,y,z;
} myVector;

// No endian swapping
bitStream.Write(myVector);

// With endian swapping
#undef __BITSTREAM_NATIVE_END
bitStream.Write(myVector.x);
bitStream.Write(myVector.y);
bitStream.Write(myVector.z);

// You can also override operator left shift and right shift
// Shift operators have to be in the namespace RakNet or they might use the default one in BitStream.h instead. Error occurs with std::string
namespace RakNet
{

RakNet::BitStream& operator << (RakNet::BitStream& out, MyVector& in)
{
out.WriteNormVector(in.x,in.y,in.z);
return out;
}
RakNet::BitStream& operator >> (RakNet::BitStream& in, MyVector& out)
{
bool success = in.ReadNormVector(out.x,out.y,out.z);
assert(success);
return in;
}

} // namespace RakNet

// Read from bitstream
myVector << bitStream;
// Write to bitstream
myVector >> bitStream;
```

可选 - 构造函数可将字节长度作为参数，如果对数据大小有所想法，你可以在创建bitstream时传递该数字以避免内部重分配。  
参阅[Creating Packets](http://jenkinssoftware.com/raknet/manual/creatingpackets.html)查看更多细节。  

> 读数据

读数据同样简单。创建一个bitstream，然后在构造函数中分配你的数据。  
```c++
// Assuming we have a Packet *
BitStream myBitStream(packet->data, packet->length, false);
struct MyVector
{
float x,y,z;
} myVector;

// No endian swapping
bitStream.Read(myVector);

// With endian swapping (__BITSTREAM_NATIVE_END should just be commented in RakNetDefines.h)
#undef __BITSTREAM_NATIVE_END
#include "BitStream.h" bitStream.Read(myVector.x);
bitStream.Read(myVector.y);
bitStream.Read(myVector.z);
```

参阅[Receiving Packets](http://jenkinssoftware.com/raknet/manual/receivingpackets.html)查看更多细节。  

> 序列化数据

可以使用BitStream::Serialize()一个函数来读和写，而不是用Read()或者Write()。
```c++
struct MyVector
{
float x,y,z;
// writeToBitstream==true means write, writeToBitstream==false means read
void Serialize(bool writeToBitstream, BitStream *bs)
{
bs->Serialize(writeToBitstream, x);
bs->Serialize(writeToBitstream, y);
bs->Serialize(writeToBitstream, z);
}
} myVector;
```

参阅[Receiving Packets](http://jenkinssoftware.com/raknet/manual/receivingpackets.html)查看更多细节。 

## 实用函数(Useful functions)

> 查看BitStream.h查看完整函数列表

* Reset() - 重置bitstream，清空所有数据。
* Write() - 写数据到bitstream尾端，应使用类似的Read()读取数据。
* Read() - 按从头到尾的顺序读取bitstream中已存在数据，bitstream中无数据时，Read()返回false。
* WriteBitsFromIntegerRange(), ReadBitsFromIntegerRange(), SerializeBitsFromIntegerRange() - 如果某个数值只使用特定范围的值(例如10~20)，这些函数将自动确定该范围中数值所需的bit。
* WriteCasted(), ReadCasted() - 将某类型变量转换为另一种类型并写入。例如，WriteCasted<char>(5)与char c=5; Write(c)是等价的。
* WriteNormVector(), ReadNormVector() - 读写法向量，其中x，y，z范围为-1~+1，大小为16bit。
* WriteFloat16(), ReadFloat16() - 给定浮点数的最小值和最大值，将该范围除以65535并将结果以16字节写入(失精)。
* WriteNormQuat(), ReadNormQuat() - 以16*3+4bit写四元数。(失精)
* WriteOrthMatrix(), ReadOrthMatrix() - 将正交矩阵转换为四元数，之后掉用WriteNormQuat()/ReadNormQuat()。
* GetNumberOfBitsUsed()，GetNumberOfBytesUsed() - 获取写入的bit或字节值。
* GetData() - 获取bitstream内部数据的指针，这是一个由malloc()分配的(char*)指针，为了使你直接获取数据。

## 参阅

* [Index](http://jenkinssoftware.com/raknet/manual/index.html)
* [Creating Packets](http://jenkinssoftware.com/raknet/manual/creatingpackets.html)
* [Receiving Packets](http://jenkinssoftware.com/raknet/manual/receivingpackets.html)