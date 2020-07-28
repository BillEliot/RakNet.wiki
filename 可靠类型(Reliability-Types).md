## 可靠类型(Reliability Types)

> 控制包优先级和可靠性类型的方式和时间

```c++
/// These enumerations are used to describe when packets are delivered.
enum PacketPriority
{
	IMMEDIATE_PRIORITY, /// The highest possible priority. These message trigger sends immediately, and are generally not buffered or aggregated into a single datagram.
	Messages at HIGH_PRIORITY priority and lower are buffered to be sent in groups at 10 millisecond intervals
	HIGH_PRIORITY,   /// For every 2 IMMEDIATE_PRIORITY messages, 1 HIGH_PRIORITY will be sent.
	MEDIUM_PRIORITY,   /// For every 2 HIGH_PRIORITY messages, 1 MEDIUM_PRIORITY will be sent.
	LOW_PRIORITY,   /// For every 2 MEDIUM_PRIORITY messages, 1 LOW_PRIORITY will be sent.
	NUMBER_OF_PRIORITIES
};
```

PacketPriority很简单。高优先级包先于中优先级包发送，中优先级包先于低优先级包发送。最初，我提高了那些需要很长时间才发送的包的优先级，但是在实际中这可能扰乱正在进行的游戏，因为关于新连接的不重要的数据(例如地图数据)可能妨碍游戏数据。
```c++
/// These enumerations are used to describe how packets are delivered.
enum PacketReliability
{
	UNRELIABLE,
	UNRELIABLE_SEQUENCED,
	RELIABLE, 
	RELIABLE_ORDERED,
	RELIABLE_SEQUENCED
        UNRELIABLE_WITH_ACK_RECEIPT,
        UNRELIABLE_SEQUENCED_WITH_ACK_RECEIPT,
        RELIABLE_WITH_ACK_RECEIPT,
        RELIABLE_ORDERED_WITH_ACK_RECEIPT,
        RELIABLE_SEQUENCED_WITH_ACK_RECEIPT,
};
```

*Unreliable*  
不可靠包直接由UDP发送，它们可能杂乱无章的被接收到，或者根本不是。这对于不重要的数据或者频繁发送的数据是极好的，即使一些包丢失，新包也会补偿掉。  
**优势** - These packets don't need to be acknowledged by the network, saving the size of a UDP header in acknowledgment (about 50 bytes or so). The savings can really add up.  
**劣势** - 包是无序的；包可能永远不会被接收到；当发送缓冲区(send buffer)填满时，这些包会被首先丢弃。  

*Unreliable sequenced*  
不可靠序列包同不可靠包大致一样，不同点是其仅接收最新包，旧包会被忽略。  
**优势** - 同不可靠包一样的低消耗；无需担心旧包会将数据改为旧值。  
**劣势** - 大量包将会被丢弃，因为UDP的缘故，它们可能永远不会被接收到，甚至它们确实被接收到了，但依然会被丢弃；当发送缓冲区(send buffer)填满时，这些包会被首先丢弃；最后发送的包可能永远不会被接收到，如果在某些特定点停止发送包，可能会出现问题。  

**注意三种可靠包类型(reliable packets type)之一的传输是连接丢失检测所必须的，如果你从不发送可靠包，就需要手动执行连接丢失检测。**  
*Reliable*  
可靠包是由一个可靠层(reliablilty layer)监视的UDP包，其确保可传输到目的地。  
**优势** - 接收方一定可接收到包。  
**劣势** - 重发送(Retransmission)和“接收确认(acknowledgment)”需要相当的带宽消耗；如果网络繁忙的话，包可能会传输的很慢；无序包。  

*Reliable ordered*  
可靠次序包是由一个可靠层(reliablilty layer)监视的UDP包，其确保可传输到目的地并且在目的地是规则有序的。  
**优势** - 接收方一定可接收到包并且保持发送时的次序；这是到目前为止最简单的编程方式，因为不必担心由于乱序或者丢包引起的奇怪bug。  
**劣势** - 重发送(Retransmission)和“接收确认(acknowledgment)”需要相当的带宽消耗；如果网络繁忙的话，包可能会传输的很慢；一个延迟包可以造成之后到达的多个包的延迟，导致相当的滞后高峰(lag spike)，然而，其可以通过灵活使用顺序流(ordering streams)而缓和。  

*Reliable sequenced*  
可靠序列包是由一个可靠层(reliablilty layer)监视的UDP包，其确保可传输到目的地并且在目的地是序列的。  
**优势** - 获得包的可靠性，有序包的顺序，而且不必等待旧包；与不可靠序列包相比，使用序列包接收的包将更多，而且会更均匀的分布；最重要的优势是最新发送的包将会被接收到，如果使用不可靠序列包，最新发送的包可能不会被接收到。  
**劣势** - 带宽浪费，因为它使用可靠UDP包的开销来确保延迟到达的包始终被忽略。  

### 确认回执

**_WITH_ACK_RECEIPT*  
通过明确某个包含_WITH_ACK_RECEIPT的PacketReliability类型，你可以请求RakPeerInterface在远程系统确认收到消息或超时时通知你。  
调用RakPeerInterface::Send()或者RakPeerInterface::SendLists()时会返回一个4字节的unsigned integer，其代表该发送消息的ID，当使用_WITH_ACK_RECEIPT且调用RakPeerInterface::Receive()时，该ID也会返回给你。在包中，第0字节会是ID_SND_RECEIPT_ACKED或者ID_SND_RECEIPT_LOSS，第1~4字节会是Send()或SendLists()返回给你的相同的值。  
* ID_SND_RECEIPT_ACKED意为消息被接收到。对于可靠发送，这就是获得的全部。
* ID_SND_RECEIPT_LOSS只是UNRELIABLE_WITH_ACK_RECEIPT和UNRELIABLE_SEQUENCED_WITH_ACK_RECEIPT包的返回值。意为该消息的确认消息(acknowledgment)在消息重发送的阈值(大约是ping的数倍)内未被接收到，可能是以下几种情况：  
  + 消息在传输过程中丢失。
  + 消息被接收到，但是确认消息(ack)在传输过程中丢失。
  + 消息被接收到，确认消息也被接收到，但是比阈值(ping卡顿)晚被接收到。
大多数情况下是前两种。  
这有一个读取回执的例子：  
```c++
packet = rakPeer->Receive();
while (packet)
{
    switch(packet->data[0])
    {
        case ID_SND_RECEIPT_ACKED:
            memcpy(&msgNumber, packet->data+1, 4);
            printf("Msg #%i was delivered.\n", msgNumber);
        break;
        case ID_SND_RECEIPT_LOSS:
            memcpy(&msgNumber, packet->data+1, 4);
            printf("Msg #%i was probably not delivered.\n", msgNumber);
        break;
}
sender->DeallocatePacket(packet);
packet = sender->Receive();
```

使用确认回执的一个典型原因就是想知道不可靠消息是否被接收到。有时你想重新发送不可靠消息，但是是用最新数据，而不是依靠RELIABLE重新发送旧数据直到被接收到，基于此，当你发送不可靠数据时，将会在内部创建一个由Send()或SendLists()返回的数值与回执(return receipt)被接收到时该数值的引用之间的映射，如果回执是ID_SND_RECEIPT_LOSS，就可以重新调用Send()或SendLists()发送任何消息。  

### 高级发送类型

*使用“重发送”发送最新消息*  

当RakNet重发送消息时，只能发送原始传递的值。对于实时改变的数据(例如坐标)，你可能只希望重发送最新的值，基于此，要使用UNRELIABLE_WITH_ACK_RECEIPT发送数据，调用RakPeer::GetNextSendReceipt()并将值传递给RakPeer::Send()，在内存中存储的是消息类型与发送回执之间的关联。如果返回的是ID_SND_RECEIPT_ACKED，则删除该关联(消息已经送达)；如果返回的是ID_SND_RECEIPT_LOSS，则使用最新值重发送消息。  

如果希望数据也是序列化的，就要和消息一起写入自己的序列值。远端应该保存接收到的最高序列值，如果接收消息的序列值比最高序列值低，表明其是旧消息且应该被忽略。  

这有一段使用unsigned char序列值的代码，只要发送的消息不超过127次序，它就能正常工作：  
```c++
typedef unsigned char SequenceNumberType;

bool GreaterThan(SequenceNumberType a, SequenceNumberType b)
{
// a > b?
const SequenceNumberType halfSpan = (SequenceNumberType)(((SequenceNumberType)(const SequenceNumberType)-1)/(SequenceNumberType)2);
return b != a && b-a > halfSpan;
}
```
*序列化数据，而不是序列化消息*  

RakNet的序列化只对完整消息有作用，然而，有时想要在更细分地序列化数据，例如，假设你要序列化坐标和生命值。  
* MessageA 包含生命值
* MessageB 包含生命值和坐标
* MessageC 包含坐标

使用一般序列化的话，如果消息以A,C,B次序到达，消息B将会被丢弃，然而，这样就丢失了有用的信息，因为消息B包含了更新的生命值且本该被使用的。  

你可以通过为正在序列化的每个变量编写序列值的方式来手动子序列化数据(就像上文提到的)，然后根据需求使用一个非序列化发送类型(UNRELIABLE, UNRELIABLE_WITH_ACK_RECEIPT, RELIABLE等等)来发送数据。然而这样做会导致更多的带宽和计算开销，其优势就是每次更新都会尽可能快的进行处理。  

## 参阅

* [Index](http://jenkinssoftware.com/raknet/manual/index.html)
* [Sending Packets](http://jenkinssoftware.com/raknet/manual/sendingpackets.html)