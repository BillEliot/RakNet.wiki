### 架构(System Architecture)

RakNet代码可分为三类：网络通信，使用网络通信的插件和常规游戏功能。
网络通信由两个用户类支持，RakPeerInterface和TCPInterface。RakPeerInterface是游戏使用的主要类，其基于UDP。它提供诸如连接、连接管理、拥塞控制、远程服务器检测、带外信息、连接统计、延迟和丢包模拟、屏蔽列表和安全连接等功能。
TCPInterface是TCP的封装，其用于与外部基于TCP的系统通信。例如，用于发送远程服务器崩溃信息的[EmailSender](http://www.jenkinssoftware.com/raknet/manual/emailsender.html)类接口于TCP。TCPInterface也被大多数插件支持，建议用其传输文件，例如自动补丁程序。
RakNet中的插件是一组可以附加到RakPeer或PacketizedTCP实例的类。其使用了[chain of responsibility](http://en.wikipedia.org/wiki/Chain-of-responsibility_pattern)设计模式。附加的插件可在被附加者掉用Receive()时自动更新，并过滤或向网络流中注入消息。其功能包括P2P环境中的主机检测、文件传输、NAT穿透、语音交流、远程过程掉用(RPC)和游戏对象的同步复制。
常规游戏功能包括管理服务器(master server)、崩溃报告、通过GMail pop服务器发送邮件和一个SQL日志服务器。

### RakPeer内部架构(RakPeer internal architecture)

