## 大厅服务端(Lobby Server)

> 提供好友、房间、邮件、排名等等服务的数据库

大厅服务端是一个提供[PostgreSQL](http://www.postgresql.org/)数据库驱动的持久化游戏数据和匹配系统等功能的插件。大厅服务端本身不需要很多的用户交互————相反，命令行都通过LobbyClient_PC类执行。  

Lobby Server被分为两个类，**LobbyServer**本身仅提供网络功能，其通过虚函数调用通用数据库的接口。位于DependentExtensions\Lobby\LobbyServer_PostgreSQL\LobbyServer_PostgreSQL.h的**LobbyServerPostgreSQL**是**LobbyServer**使用PostgreSQL驱动数据库的实现。  

基类有连接数据库，创建和删除基础需求表(basic required table)的函数。样例位于Samples/LobbyServerTest/LobbyServerTest.cpp，在LobbyServer工程中，其相当清晰地演示了这些功能。  

一个新增需求是**Functor**类的使用。functor是RakNet中一个实现了在**FunctionThread**中异步运行特定功能单元的类，FunctionThread是RakNet中的另一个工具类。绝大多数情况下，你不必关心该功能————然而，有一个functor你必须关心，就是新增title(游戏/应用程序)到数据库中。  

如何实现已经在下例中描述了：  
```c++
/// This functor asynchronously adds a title to the database. Full sample in LobbyDB_PostgreSQLTest
AddTitle_PostgreSQLImpl *functor = AddTitle_PostgreSQLImpl::Alloc();
printf("Adds a title to the database\n");
printf("Enter title name: ");
gets(inputStr);
if (inputStr[0]==0) strcpy(inputStr, "Hangman EXTREME!");
functor->titleName = inputStr;
printf("Enter title password (binary): ");
gets(inputStr);
if (inputStr[0]==0) strcpy(inputStr, "SECRET_PER_GAME_LOGIN_PW_PREVIOUSLY_SETUP_ON_THE_DB");
functor->titlePassword = AddTitle_PostgreSQLImpl::AllocBytes((int) strlen(inputStr));
functor->titlePasswordLength = (int) strlen(inputStr);
memcpy(functor->titlePassword, inputStr, functor->titlePasswordLength);
functor->allowClientAccountCreation=true;
functor->lobbyIsGameIndependent=true;
functor->defaultAllowUpdateHandle=true;
functor->defaultAllowUpdateCCInfo=true;
functor->defaultAllowUpdateAccountNumber=true;
functor->defaultAllowUpdateAdminLevel=true;
functor->defaultAllowUpdateAccountBalance=true;
functor->defaultAllowClientsUploadActionHistory=true;
/// Puts this functor on the processing queue. It will process sometime later in a thread.
/// See projects LobbyDB_PostgreSQLTest, TitleValidationDB_PostgreSQLTest, RankingServerDBTest for a complete demo of these and other functors
lobbyServer.PushFunctor(functor);
```

其增加了一个title到数据库，并使用了各种属性表明何种操作对于该title是允许的。参阅AddTitle_Data在DependentExtensions\Lobby\TitleValidationDBSpec.h中的类声明以获得各参数的完整解释。其他很多函数对于执行各种数据库操作都是可用的。DependentExtensions/*_PostgreRepository文件夹下包含这些实现，DependentExtensions\Lobby\*DBSpec.h包含数据成员和这些功能的使用文档。对于functor的测试应用程序和演示程序位于TitleValidationDB_PostgreSQLTest，RankingServerDB_PostgreSQLTest和LobbyDB_PostgreSQLTest工程。  

参阅LobbyServerTest查看可以运行LobbyServer的控制台程序。  

**需求文件(使用PostgreSQL)**  
* 位于 DependentExtensions\Lobby 所有文件，不包括LobbyClient
* 位于 DependentExtensions\Lobby\LobbyDB_PostgreRepository 所有文件
* 位于 DependentExtensions\Lobby\LobbyServer_PostgreSQL 所有文件
* 位于 DependentExtensions\Lobby\RankingServerDB_PostgreRepository 所有文件
* 位于 DependentExtensions\Lobby\TitleValidationDB_PostgreRepository 所有文件
* 位于 DependentExtensions\PostgreSQLInterface 所有文件
* 位于 Samples\LobbyServerTest 所有文件, 应该使用的默认控制台程序。

**依赖(使用PostgreSQL)**  
PostgreSQL 8.2或更新版本，安装在C:\Program Files\PostgreSQL\8.2，如果安装目录不同，则更改工程属性路径。不要忘记确认PostgreSQL安装包中的开发工具，否则头文件和库不会被安装。  

## 大厅客户端(Lobby Client)

> 使用数据库接口

### 快速开始：
1. 将插件附加到RakPeerInterface实例并连接服务端
2. 使用派生自LobbyClientInterfaceCB的实现调用SetCallbackInterface()。该系统的一般设计是所有调用都是异步的，因此每个调用都会返回结果(成功或失败)到你注册的回调函数。
3. 如果还未拥有一个账户，调用RegisterAccount()在大厅创建一个用户账户。等待LobbyClientInterfaceCB::RegisterAccount_Result()查看是否成功，一个可能的失败是用户名已存在或者不被允许(不雅词汇)。
4. 使用表明正在游戏的title信息调用SetTitleLoginId()(如果每个大厅都允许多个游戏，则可以稍后进行)，这本应该硬编码进应用程序，当title添加进服务端的时候返回(正如以上文档所述)。
5. 使用刚刚创建的账户(或者之前保存的)调用Login()，等待LobbyClientInterfaceCB::Login_Result()查看是否成功。如果你有好友的话，他们应该在你上线的时候调用了LobbyClientInterfaceCB::FriendStatus_Notify()。
6. 使用DownloadRooms()基于搜索过滤(search filter)获取房间列表，紧跟着就是JoinRoom()，SetReadyToPlayStatus()和StartGame()。或者使用QuickMatch()自动开始一场给定游戏玩家数量的游戏。
7. 游戏开始后，就会调用LobbyClientInterfaceCB::StartGame_Notify()，其将会提供所有玩家和参与者的IP地址，谁是房主，用户句柄和其他有关这场游戏的信息。这时可以断开与大厅的连接，如果不断开连接的话，就会自动返回主大厅(任何房间之外)。

参阅DependentExtensions\Lobby\LobbyClientPC.h以获取完整函数列表和参数文档。  

**需求文件**  
* 位于 DependentExtensions\Lobby 所有文件，除了LobbyServer.h和LobbyServer.cpp。
* 位于 Samples\LobbyClientTest 所有文件，可以使用默认控制台应用程序作为框架来建立您自己的GUI实现。

## 参阅

* [Index](http://jenkinssoftware.com/raknet/manual/index.html)
* [SteamLobby](http://jenkinssoftware.com/raknet/manual/steamlobby.html)