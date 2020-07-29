> 包记录器概述(Packet Logger Overview)

## 记录到达和发送的消息以便Debug

PacketLogger是一个可以打印所有到达和发送的消息以便于Debug的插件，有必要时它会解析数据，表明某个消息是否为RPC或者时间戳。它也可以将数字MessageID转为相关联的字符串。该插件的默认输出是以逗号分隔，作为[CSV file](http://en.wikipedia.org/wiki/Comma-separated_values)可读的，且可以使用printf()在终端输出。  

想要改变输出位置的话，继承PacketLogger类并重写WriteLog()。  

除了PacketLogger本身，以下实现也已经包括在内：  
* PacketConsoleLogger - 配合ConsoleServer使用。
* PacketFileLogger - 记录到文件，调用StartLog()来打开文件。
* ThreadsafePacketLogger - 和PacketLogger一样，但是会延迟WriteLog()直到退出RakNet线程。如果需要记录大量数据就要用这个(除了printf)。

> 参阅(See Also)

* [Index](http://www.jenkinssoftware.com/raknet/manual/index.html)