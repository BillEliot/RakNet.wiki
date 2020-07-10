## 接收包(Recieving Packets)

当网络中的包到来时，也就是Receive()返回非空值，共有三个步骤来处理它：  
1. 确定包的类型。其由以下代码返回：  
```c++
unsigned char GetPacketIdentifier(Packet *p)
{
    if ((unsigned char)p->data[0] == ID_TIMESTAMP)
        return (unsigned char) p->data[sizeof(unsigned char) + sizeof(unsigned long)];
    else
        return (unsigned char) p->data[0];
}
```

2. 处理数据

## 接收结构体

如果发送的是结构体，可以按照如下将其转回：  
```c++
if (GetPacketIdentifier(packet)==/* User assigned packet identifier here */)
	DoMyPacketHandler(packet);

// Put this anywhere you want.  Inside the state class that handles the game is a good place
void DoMyPacketHandler(Packet *packet)
{
    // Cast the data to the appropriate type of struct
    MyStruct *s = (MyStruct *) packet->data;
    assert(p->length == sizeof(MyStruct)); // This is a good idea if you’re transmitting structs.
    if (p->length != sizeof(MyStruct))
        return;

    // Perform the functionality for this type of packet, with your struct,  MyStruct *s
}
```

*可用性注释*  
* 将包数据转换为适当的结构体指针来避免如果实际创建结构体的开销。然而，这样如果修改结构体中的数据，也会同样修改包中的数据，这可能是或不是我们期望的，服务器端回复消息时要注意此，避免意外bug。 
* 发送包的时候，如果设置了错误的标识符或者错误的大小(size)，assert(非必须的)将对找bug非常重要。  
* 当某人设法发送无效大小或类型的数据包来使客户端或服务端崩溃时，例子中的if语句将非常有用，实际中这还从未出现过，但安全无伤大雅。  

> 接收bitstream

如果发送的是bitstream，我们要创建一个bitstream按照发送端写入bitstream的顺序来解析数据。使用数据和包长度(length of the packet)来创建一个bitstream，然后在之前使用Write()函数的位置使用Read()函数，在之前使用WriteCompressed()函数的位置使用ReadCompressed()函数，如果数据有附加条件，就按照与之前相同的逻辑分支来写。下面这个例子完全展示了从[creating packets](http://jenkinssoftware.com/raknet/manual/creatingpackets.html)创建的矿物读取数据：  
```c++
void DoMyPacketHandler(Packet *packet)
{
	Bitstream myBitStream(packet->data, packet->length, false); // The false is for efficiency so we don't make a copy of the passed data
	myBitStream.Read(useTimeStamp);
	myBitStream.Read(timeStamp);
	myBitStream.Read(typeId);
	bool isAtZero;
	myBitStream.Read(isAtZero);
	if (isAtZero==false)
	{
		x=0.0f;
		y=0.0f;
		z=0.0f;
	} else {
		myBitStream.Read(x);
		myBitStream.Read(y);
		myBitStream.Read(z);
	}
	
	myBitStream.Read(networkID); // In the struct this is NetworkID networkId
	myBitStream.Read(systemAddress); // In the struct this is SystemAddress systemAddress
}
```

3. 将包传递给RakPeerInterface实例的DeallocatePacket(Packet *packet)来释放该包。  

## 参阅

* [Index](http://jenkinssoftware.com/raknet/manual/index.html)
* [Creating Packets](http://jenkinssoftware.com/raknet/manual/creatingpackets.html)
* [Sending Packets](http://jenkinssoftware.com/raknet/manual/sendingpackets.html)