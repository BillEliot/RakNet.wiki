## SQLite3Plugin概述(SQLite3Plugin Overview)

> 使用SQLite存储网络传输的游戏或会话数据

之前版本的RakNet基于[LightweightDatabase](http://jenkinssoftware.com/raknet/manual/lightweightdatabase.html)提供此项服务，它是数据库基于专有接口的C++实现，然而，其已被证实有性能问题，不易用以及较SQL缺乏灵活性。作为替代，SQLite3Plugin诞生了，它允许客户端在运行SQLite的远程系统(主服务器)上执行SQL语句。  

为什么直接使用SQLite？SQLite默认只运行于文件句柄，游戏需要通过实际的网络连接执行语句，SQLite3Plugin解决了这个问题，它通过PacketizedTCP或RakPeerInterface传输语句，将结果解析成结构体返回用户。因为它是RakNet的插件，所以当玩家连接和断开连接时，还可以访问事件回调以及有关这些玩家的信息。  

SQLite是一款开源软件，其被RakNet集成在DependentExtensions\SQLite3Plugin。  

对于客户端和服务端，通常将插件附加在一个已连接的PacketizedTCP或RakPeerInterface实例，从SQLite3PluginResultInterface派生并实现事件发生时所需处理的函数，使用该插件注册派生类。  

在服务端，需要在语句执行之前建立SQLite连接，该示例在内存中建立：  
```c++
sqlite3_open_v2(":memory:", &database, SQLITE_OPEN_READWRITE | SQLITE_OPEN_CREATE, 0)
```

对于sqlite3_open_v2()的细节和其他命令，参阅[http://www.sqlite.org/c3ref/open.html](http://www.sqlite.org/c3ref/open.html)  

使用AddDBHandle()将已打开的数据库传递给插件，AddDBHandle()的dbIdentifier参数只是为了与指针关联查找，其可以随意设定，使其与数据库文件的路径相同可能有些意义。  

在客户端，可以通过SQLite3Plugin::_sqlite3_exec()发送语句，服务端将会应答，结果处理回调也会被调用，成功调用SQLite3PluginResultInterface::_sqlite3_exec()，失败调用SQLite3PluginResultInterface::OnUnknownDBIdentifier(未知数据库标识符)。  

**不要忘记处理用户输入溢出！**RakString::SQLEscape()可以处理这个问题，它将会在字符串中已存在的任一单引号、双引号或反斜杠前添加反斜杠。  

该系统默认是不安全的，因为基本上任何人都可以执行任何查询，如果你期望安全性，可以派生SQLite3Plugin来控制查询语句发送权，或者以各种方式来约束数据库本身。  

注释SQLitePlugin.h顶部的SQLITE3_STATEMENT_EXECUTE_THREADED与否来控制语句是否可以在线程中执行，通常是不注释该语句的(默认)，以致于阻止语句执行也不会阻止应用程序。  

**参阅样例工程DependentExtensions\SQLite3Plugin以查看该插件如何实现**  

## 参阅

* [Index](http://jenkinssoftware.com/raknet/manual/index.html)
* [LightweightDatabase plugin](http://jenkinssoftware.com/raknet/manual/lightweightdatabase.html)
* [PluginInterface](http://jenkinssoftware.com/raknet/manual/plugininterface.html)