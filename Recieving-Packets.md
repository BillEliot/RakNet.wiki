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
* 