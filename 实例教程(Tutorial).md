## 工程配置(Tutorial Project setup)

在本教程中，所有的图片和接口引用都基于Visual Studio 2005，Microsoft版权所有。为你的编译器使用相同的配置。  

> 创建一个新的Win32控制台项目，并将其命名为ChatServer

![](http://www.jenkinssoftware.com/raknet/manual/tutorial1.jpg)

> 将其设置为Console application，勾选Empty project。Windows application也是可以的。  

![](http://www.jenkinssoftware.com/raknet/manual/tutorial2.jpg)

> 将RakNet源文件添加到你的工程。右键工程名，选择Add->Existing Item，跳转到RakNet安装目录->Source，选择列表中第一个文件，按住Shift，选择列表中最后一个文件，按下OK即可。  

![](http://www.jenkinssoftware.com/raknet/manual/tutorial3.jpg)

> 添加一个main.cpp到你的工程。右键工程名，选择Add->Aew Item，在Visual C++下选择code->c++ file，命名为main.cpp。  

![](http://www.jenkinssoftware.com/raknet/manual/tutorial4.jpg)

> 因为我们将文件放到了目录中，而不是工程中，所以我们需要在引用搜索路径中添加该目录，之后在#include时就不需要键入完整的路径。在工程选项卡中右键"Chat Server"工程名，选择属性(properties)，将Configurations选为“All Configurations“，选择Configuration Properties->C/C++->General，添加RakNet的Source目录路径到Additional Include Directories，点击OK。  

![](http://www.jenkinssoftware.com/raknet/manual/tutorial5.jpg)

> 链接ws2_32.lib，在同一对话框中

![](http://www.jenkinssoftware.com/raknet/manual/tutorial6.jpg)

> 将Character Set修改为Not Set，我们使用非常常规的基于数组的字符串，而不是unicode或宽字符。  

![](http://www.jenkinssoftware.com/raknet/manual/tutorial7.jpg)

> 准备在main.cpp中写代码

## 代码实现(Tutorial Code implementation)

> 设计

我们尽可能的简化chat server以便更容易上手。它将会有两种主要模式：客户端和服务端，服务端会收到客户端的消息，客户端一开始会发送一条消息。我们会硬编码大部分的输入变量，因此没有非网络部分的代码使其变得杂乱。  

> 首次编译

创建你的main函数，询问用户是否要运行客户端或服务器，创建peer实例并以合适的参数为客户端或服务器调用Startup()，结束时销毁该peer。  
自己先尝试写一下，当写完后，查看[Display code sample 1](http://www.jenkinssoftware.com/raknet/manual/tutorialsample1.html)  
按下F7或其他编译快捷键编译代码，应该会成功编译，如果失败，查看[FAQ](http://www.jenkinssoftware.com/raknet/manual/faq.html)，里面有很多编译失败的原因和解决方法，如果里面没有你的问题，在[forum](http://www.jenkinssoftware.com/forum)提交你的问题。  

> 添加功能

现在我们有了实例化的客户端和服务端，我们需要知道它们可以做什么。最好的方法就是看源码：RakPeerInterface.h，它包含该类的所有函数和每个函数详细的注释。请查看Startup()和Connect()函数的注释，最好看一下SetMaximumIncomingConnections。  
代码中，服务端创建后，添加启动该服务器的代码，其包含几个参数 - 基于注释提供的描述，设置你想设置的参数。  
客户端也是相似的操作，在创建客户端代码后，添加连接服务器的代码，它需要一个IP - 添加读取IP的代码。对于服务端端口，或者添加读取端口的代码，或者硬编码服务端所需端口；对于客户端端口，或者添加读取端口的代码，或者设为0自动选择。  
这就是你启动服务端或者连接客户端所需做的全部操作。为了查明连接是否成功，我们需要可以读取来自网络系统的消息，在RakPeerInterface.h中，你可以找到一个Receive()函数，这个函数返回一个“Packet”结构体，其定义在RakNetTypes.h中，它包含一个消息并且相当简洁，现在就去看看吧。  
你可以看到"char *data"类型的成员，所有包都包含一个字节数组，这些字节可以是你想要的任何数据，数组长度由length和bitSize域标示。RakNet的约定是第一个字节永远是标志符，其表明剩余数据具体是什么，这些标志符定义在[MessageIdentifiers.h](http://www.jenkinssoftware.com/raknet/manual/networkmessages.html)，现在去看看吧。  
你可以看到有相当多的预定义枚举，你应该快速浏览每个枚举的注释，现在我们只关注有关连接的枚举，因此你接下来的编程步骤如下：  
1. 创建一个作为程序主体的循环
2. 在循环中，调用Receive()并将其返回值保存于Packet类型的指针
3. 如果packet变量不为0(意味着没有数据可读)，检查Packet::data的第一个字节，查看这个字节与哪个连接相关的枚举匹配(这里switch/case可能会很好用)。
4. 输出与该枚举相关的注释
5. 正如注释中说明的，当你不需要Packet指针的时候，将其传递给DeallocatePacket释放它。  

自己先尝试写一下，当写完后，查看[Display code sample 2](http://www.jenkinssoftware.com/raknet/manual/tutorialsample2.html)  
这时你应该可以跑起两个实例(在Visual Studio中, 点击两次ctrl-F5)，将其互相连接，如果不能连接，你可以查看[FAQ](http://www.jenkinssoftware.com/raknet/manual/faq.html)或者在[forum](http://www.jenkinssoftware.com/forum)发帖。  

### 服务端输出(Server output)

```c++
(C)lient or (S)erver?
s
Starting the server.
A connection is incoming.
```

### 客户端输出(Client output)

```c++
(C)lient or (S)erver?
c
Enter server IP or hit enter for 127.0.0.1
127.0.0.1
Starting the client.
Our connection request has been accepted.
```

我们现在可以准备发送输入数据了。  
你接下来的编程步骤是：  

1. 添加一个用户定义的枚举作为你游戏消息的第一个字节并发送。
2. 当客户端成功连接时，使用RakString()发送一个string，在服务端读取并打印它。  

当你完成后，查看[Display code sample 3](http://www.jenkinssoftware.com/raknet/manual/tutorialsample3.html)  
客户端输出应该和上面类似，服务端也应该输出“Hello World”。  
```c++
(C)lient or (S)erver?
s
Starting the server.
A connection is incoming.
Hello World
```
请参阅Index以获取此处未涵盖的主要系统列表，获取更多关于建立你的工程的信息，参看下一节：[Compiler setup](http://www.jenkinssoftware.com/raknet/manual/compilersetup.html)  

## 参阅(See Also)

* [Index](http://www.jenkinssoftware.com/raknet/manual/index.html)
* [BitStreams](http://www.jenkinssoftware.com/raknet/manual/bitstreams.html)
* [Creating Packets](http://www.jenkinssoftware.com/raknet/manual/creatingpackets.html)
* [FAQ](http://www.jenkinssoftware.com/raknet/manual/faq.html)
* [Network Messages](http://www.jenkinssoftware.com/raknet/manual/networkmessages.html)
* [NetworkIDObject.h](http://www.jenkinssoftware.com/raknet/manual/networkidobject.html)
* [SystemAddress](http://www.jenkinssoftware.com/raknet/manual/systemaddresses.html)
* [Receiving Packets](http://www.jenkinssoftware.com/raknet/manual/receivingpackets.html)
* [Remote Procedure calls](http://www.jenkinssoftware.com/raknet/manual/remoteprocedurecalls.html)
* [Sending Packets](http://www.jenkinssoftware.com/raknet/manual/sendingpackets.html)