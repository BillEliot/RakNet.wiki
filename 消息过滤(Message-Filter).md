> 消息过滤概述(Message Filter Overview)

*通过类别限制接收的消息*  

对于客户端/服务器拓扑结构，通常不希望任意系统可以发送任何消息。例如，也许只有服务器可以发送击杀消息，或者将玩家划分为几个群体，已连接服务器但尚未提供密码的玩家群体仍无法发送游戏消息。MessageFilter被设计用来自动处理这些问题。  

MessageFilter插件通过“filterSet”定义用户类别，“filterSet”是一个由用户提供的数字标识符，例如，可能有一个用于新连接系统的过滤集，另一个为已认证系统的过滤集。对于每一个过滤集，你可以：  
* 自动增加新连接
* 允许RPC调用
* 限制何种消息或消息范围可被接收，并决定该状态为违规时应执行何种操作(踢出/ban掉/警告)
* 删除过滤集

**实例**：  
```c++
messageFilter.SetAutoAddNewConnectionsToFilter(0);
messageFilter.SetAllowMessageID(true, ID_USER_PACKET_ENUM, ID_USER_PACKET_ENUM, 0);
messageFilter.SetAllowMessageID(true, ID_USER_PACKET_ENUM+1, ID_USER_PACKET_ENUM+1, 1);
```

该配置将会自动将所有的新连接加入到过滤集0，并只允许ID_USER_PACKET_ENUM消息可被接收。其也使用filterSet id 1创建了一个新的过滤集，该过滤集只允许ID_USER_PACKET_ENUM+1可被接收。  

**不受限制的消息(过滤这些消息没有效果)**  
* ID_CONNECTION_LOST
* ID_DISCONNECTION_NOTIFICATION
* ID_NEW_INCOMING_CONNECTION
* ID_CONNECTION_REQUEST_ACCEPTED
* ID_CONNECTION_ATTEMPT_FAILED
* ID_NO_FREE_INCOMING_CONNECTIONS
* ID_RSA_PUBLIC_KEY_MISMATCH
* ID_CONNECTION_BANNED
* ID_INVALID_PASSWORD
* ID_MODIFIED_PACKET
* ID_PONG
* ID_ALREADY_CONNECTED
* ID_ADVERTISE_SYSTEM
* ID_REMOTE_DISCONNECTION_NOTIFICATION
* ID_REMOTE_CONNECTION_LOST
* ID_REMOTE_NEW_INCOMING_CONNECTION
* ID_DOWNLOAD_PROGRESS

参阅*Samples/MessageFilter*获得完整实例，参阅*MessageFilter.h*获得所有有记录的函数和参数的完整列表。  

## 参阅(See Also)

* [Index](http://www.jenkinssoftware.com/raknet/manual/index.html)