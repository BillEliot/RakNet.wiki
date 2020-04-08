### 架构(System Architecture)

RakNet代码可分为三类：网络通信，使用网络通信的插件和常规游戏功能。  
网络通信由两个用户类支持，RakPeerInterface和TCPInterface。RakPeerInterface是游戏使用的主要类，其基于UDP。它提供诸如连接、连接管理、拥塞控制、远程服务器检测、带外信息、连接统计、延迟和丢包模拟、屏蔽列表和安全连接等功能。  
TCPInterface是TCP的封装，其用于与外部基于TCP的系统通信。例如，用于发送远程服务器崩溃信息的[EmailSender](http://www.jenkinssoftware.com/raknet/manual/emailsender.html)类接口于TCP。TCPInterface也被大多数插件支持，建议用其传输文件，例如自动补丁程序。  
RakNet中的插件是一组可以附加到RakPeer或PacketizedTCP实例的类。其使用了[chain of responsibility](http://en.wikipedia.org/wiki/Chain-of-responsibility_pattern)设计模式。附加的插件可在被附加者掉用Receive()时自动更新，并过滤或向网络流中注入消息。其功能包括P2P环境中的主机检测、文件传输、NAT穿透、语音交流、远程过程掉用(RPC)和游戏对象的同步复制。  
常规游戏功能包括管理服务器(master server)、崩溃报告、通过GMail pop服务器发送邮件和一个SQL日志服务器。  

### RakPeer内部架构(RakPeer internal architecture)

RakPeer.h提供UDP通信的基本功能，预计大多数应用都将使用RakPeer而不是TCP。起初，RakPeer启动两个线程，一个线程等待接受数据包，另一个线程执行周期性的更新，例如确定丢失的连接或ping。开发者需指定最大连接数和根据该大小在内部分配的RemoteSystem结构体数组。每个连接或者尝试连接都被分配一个RemoteSystem结构体，其包含一个管理两个系统间拥塞控制的类。连接被SystemAddress或RakNetGuid标识，RakNetGuid是随机生成的且对每个RakPeer实例唯一。  
连接被包含有连接请求模块的UDP消息和一个“离线消息('offline message)”标识所创建。“离线消息”标识用于区分实际的离线消息和偶然匹配到离线消息配置的在线消息。短时间内重复发送账户的连接请求以解决丢包问题，如果支持，则使用递减MTU进行路径MTU检测。
当一个连接请求被接受时，RakPeer会给其传输内部状态数据，例如RakNetGUID，并检测该连接是否处于屏蔽列表、重复连接列表和其他的安全措施。如果该连接被标记为安全，安全连接协议将被激活并发送附加数据。成功后，将以ID_CONNECTION_REQUEST_ACCEPTED或ID_NEW_INCOMING_CONNECTION告知用户，失败状态也将以相似方式告知用户。  
从用户到其连接系统发出的消息都被备份和内部缓存，如果发出的消息加上头部消息的长度大于MTU，该消息将在内部进行分割。定期地，发出的消息将被整合到单一数据包并根据拥塞控制约束和MTU大小传输。没有接受到ACK的数据包会被重新发送，数据包丢失序列号将发送NAK。非信任发送和不在用户定义阈值内发送的消息会被删除。消息将按优先级发送。ACK不受拥塞控制。然而，对于重发和新发消息，重发消息优先级高于新发消息。  
如前所述，传入消息被一个阻塞的recvfrom线程接受。当数据包接受时，时间戳会立即被记录，该数据包会被放入一个线程安全的队列以供处理线程管理。处理线程是基于信号的，所以它会立即处理消息(如果处于休眠状态)或在下一个可用时间点处理消息。
检查传入消息的字节顺序以表明发送者是否认为其已连接，另外，源IP地址也会被检查。如果消息被标记为未连接，并且发送者也未连接到服务器，将以一窄幅可接受类型检查消息，例如连接请求或者带外消息能力。如果消息被标记为已连接，并且发送者也已连接到服务器，ReliabilityLayer类将会对该消息进行拥塞控制和其他信息相关通讯处理(ACK、NAK、重发送、加密、大消息重组)。  
连接消息会首先被RakPeer处理，当前只用于周期ping和用户未给定阈值发送数据下检测丢失连接。其他所有消息都由插件处理或直接返回给用户。掉用RakPeer::Receive()每帧掉用插件的update函数并返回一个消息。返回用户的消息由RakPeer::Receive()返回，每次调用返回一个消息。在一个循环中掉用Receive()获取所有消息是很有必要的，直到没有消息要返回。  

### 其他(Other systems)

NetworkIDObject类提供引用普通对象的能力和被用于对象成员远程调用。每个对象有一个64位随机数字，其被用于哈希表分配和查找对象指针。  
RakNet使用[SystemAddress](http://www.jenkinssoftware.com/raknet/manual/systemaddresses.html)结构体表示远端系统，它是远端系统IP地址和端口的二进制编码，支持IPv4和IPv6。  
位于BitStream.h的[BitStream](http://www.jenkinssoftware.com/raknet/manual/bitstreams.html)类原生支持RakNet，其既是用户类，又是内部类，其主要用于向流写单比特和自动字节序变换，在RakNetDefines.h中声明__BITSTREAM_NATIVE_END以启用该功能。  
可视化架构请移步[UML Diagram](http://www.jenkinssoftware.com/raknet/manual/RakNetUML.jpg)  

## 带宽支出

### Post 3.6201, using new congestion control

### 3.6201 and earlier in the 3.x series