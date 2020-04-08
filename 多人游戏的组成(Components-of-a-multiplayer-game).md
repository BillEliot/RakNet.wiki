### 制作多人游戏的主要部分

多人游戏发展早期只需有一个IP地址和一个下载。现如今有很多整合的第三方系统，例如Steam、补丁、语音聊天、多游戏模式、跨平台游戏等等。我在下面按类别列举了一些主要系统，以及每个系统的利弊和解决这些问题的可选项。这篇文档适用于任何一款多人游戏，并非只有使用了RakNet的游戏，尽管在每部分最后都明确列举了RakNet的解决方案。

## 探索其它系统

### 直接IP式(Direct IP entry)

这是最古老和最简单的方式，包括直接输入你想连接的用户的IP地址。远端用户可以到例如[whatismyip](http://www.whatismyip.com/)的网站获得他们的IP地址，然后通过例如电子邮件和即时消息的其他通讯渠道和你交换IP地址。如果远端用户在路由之后，那么他们必须打开防火墙的相宜端口来确保可以接受连接。如果远端用户在防火墙之后，他们也同样必须配置防火墙。

### DNS式(DNS entry)

适用于客户端/服务器模式中的独立服务器，你可以拥有一个指向服务器的DNS节点。客户端可以连接DNS节点而不是固定的IP地址。如果服务器的IP地址可能变动的话，这将很有用。这项服务可以通过[dyndns](http://www..com/)免费获得。RakNet也提供了一个类来更新DynDNS，这个类实现在Source/DynDNS.h 和 Source/DynDNS.cpp。这通常用在拥有独立服务器的客户端/服务器模式的游戏中。

### 局域网广播(LAN Broadcast)

如果远端计算机在同一局域网中，你可以向IP地址255.255.255.255发送一个数据包来发现这台计算机，前提是远端计算机正在监听发送数据包的端口，之后远端计算机会回复一个数据包。RakNet通过Ping()和AdvertiseSystem()函数提供该方式。

### 大厅服务器(Lobby server)

例如XBOX 360、PS3等主机和例如Steam等服务都提供大厅系统。大厅系统往往也提供例如DLC、成就、好友和房间等服务。RakNet提供SteamLobby插件，以及在XBOX和PS3上使用各自的大厅类实现相同的服务。

### 管理服务器(Master server)

和房间服务器相似，管理服务器维护一个正在运行游戏的列表。典型的，当终端用户开始游戏时，他们上传游戏的统计数据到一个允许查询已上传游戏的管理服务器。RakNet使用`hosted master server`免费提供该服务。

## 网络拓扑

### 客户端/服务器模式 - 运营商管理服务器

通常用于大型多人游戏。你将运行一台或多台包含提供给玩家游戏世界的服务器。这也是花销最多的方案，因为必须拥有保证正常运行时间的独立服务器并支付高昂带宽。

### 客户端/服务器模式 - 用户管理服务器

当服务器掉线时，整个游戏会话都将掉线，尽管如此，该模式仍广泛应用因其以下优势：
* 易编程，因为单一系统可解决客户端间的竞争
* 可支持大量玩家，因为可运行大带宽的独立服务器
* 对长时间游戏会话更友好，因为独立服务器不易掉线或发生问题
* 独立服务器可部署在全球各处，ping值较低

### P2P

该方式多用于没有独立服务器的非正式游戏。这是主机游戏(Console Game)最普遍的网络拓扑，因为主机不允许独立服务器。其唯一优点就是不需要独立服务器。其缺点如下：
* 仍然需要某种服务器来寻找正在运行的游戏会话
* 必须穿透路由器
* 必须处理主机迁移
* 必须处理竞争。如果两个客户端同时进行相同的互斥操作，该如何解决？

Raknet提供插件使P2P编程更简单：NATPunchthrough、ReadyEvent、ConnectionGraph2,、FullyConnectedMesh2、TeamBalancer。

## 游戏和为网络而做的游戏设计修改

### 关卡加载(Level Loading)

不像单人游戏那样一次性加载所有物体，多人游戏中物体需要根据它们对网络的影响程度分类
* 仍然正常加载的物体是那些总是存在于关卡中并且不被网络代码引用的物体
* 物体可能仍随关卡加载，但是需要被网络代码引用，例如事件触发器(Event Trigger)。这些物体既可以随NetworkID(64 bit GUID)加载，也可以编程加载时获取这些类型的物品并为其分配id
* 关卡加载时物体可能存在或不存在，需要动态加载。例如玩家、创建(spawn)的武器、子弹等。这些物体中的某些需要在关卡加载时预加载，以免其最终被创建时对硬盘的运行时访问

一般的，关卡加载完成后，直到所有玩家加载完毕才开始游戏。 ~~甚至在主机上，磁盘可能会损坏，因此系统可能采用不同的时间加载一个关卡。~~ 在考虑关卡加载完成前：
* 传输其他用户的影响我们加载状态的选择。例如其他用户选择的人物模型
* 关卡中的模型/材质需要根据其他用户选择加载
* 直到所有玩家加载完成前，需要一直停留在加载画面。[readyevent](http://www.jenkinssoftware.com/raknet/manual/readyevent.html)可应用于此。

中局加入游戏也是如此，只是跳过了加载画面。然而，如果当你加载游戏时，游戏会话结束了，你应该可以结束加载并进入游戏结束时所显示的任何一个加载进程。

### 游戏对象(Game Objects)

需要网络同步的对象需要实现一个接口来支持[replicamanager3](http://www.jenkinssoftware.com/raknet/manual/replicamanager3.html)
* 对象必须返回一个标识来表明该对象属于何类，例如返回ENUM_BULLET 或者 "CBullet"来表明该对象为子弹
* 对象必须可以基于标识实例化并初始化数据。有时这将通过类工厂完成(class factory)
* 对象应该实现一个接口，允许它们序列化数据以进行构造，析构和每帧序列化
* 当玩家离开游戏会话时，属于该玩家且需要被销毁的对象应该支持销毁操作。例如，如果一个远端用户角色被删除，本机游戏会话不应该结束

主机或其他用户拥有的游戏对象可能需要支持一个半交互的“幽灵状态(Ghost State)”，该“幽灵状态”对象可被渲染和应用动画，但是一般都禁用物理并不支持触发器。然而：
* 半交互的“幽灵对象”仍可发出声音，例如脚步声
* 半交互的“幽灵对象”仍可触发视觉效果(visual effect)触发器

游戏对象是否处于全交互状态取决于是否需要唯一主机来解决冲突。游戏对象需要根据带宽和玩法进行归类：
* 对象只有在主机上才是全交互状态，例如以某种方式影响游戏玩法的触发器
* 对象在所有系统上都处于全交互状态，例如带有触发器的粒子特效
* 对象只在拥有其的系统上处于全交互状态，例如你自己的角色

### 主机迁移(Host Migration)

主机迁移适用于P2P游戏。一些平台提供主机迁移系统，我们有一个跨平台解决方案[fullyconnectedmesh2](http://www.jenkinssoftware.com/raknet/manual/fullyconnectedmesh2.html)

### 用户(Users)

在游戏中，一个用户类应该被实现，其包含例如分数、昵称、用户id、成就等信息。一些游戏可能支持在同一系统上支持多用户，例如分屏游戏。

### 远程系统(Remote Systems)

一个远程系统类应该被实现，其包含例如关卡加载状态或作弊检查信任指标等信息。如果游戏只支持每系统一个用户，有时这也可以整合到用户类。

### 队伍(Teams)

如果游戏支持不同队伍，这需要包括玩家、队伍得分等信息的序列化。[teammanager](http://www.jenkinssoftware.com/raknet/manual/teammanager.html)插件支持队伍管理。其支持任何网络拓扑模式，离线队伍和诸如切换队伍等高级特性。

### 世界/游戏状态(World/Game State)

不是所有游戏信息都由游戏对象保存，例如比赛倒计时。通常这可使用`Replica3`代替，或者可直接通过网络通信(network messages)更新。

### 关卡结束(Level End)

当主机决定结束关卡时，该游戏需要有支持暂停游戏，销毁所有玩家和显示一些游戏结束分数画面的能力。这期间分数更新应该暂停，并且其他游戏事件应该终止。如果该游戏会话的统计信息需要传输给服务器，则可以再这期间完成。

### 旁观/回放(Spectating/Replay)

一些游戏允许玩家从特定摄像机视口旁观游戏和玩家，或者死亡回放。

### 赛后统计和UI(Post-Game statistics and UI)

游戏会话结束之后，有时一系列UI会在关卡卸载之后显示。之后，游戏或者退回到浏览界面，或者仍和刚才一起游戏的玩家留在房间里。

## 补丁

### 基于文件差异的补丁(Per-file difference based patching)

给用户打补丁的一个最高级但是耗时的方式是对比用户文件和当前版本文件的差异，这种方式下可以发送最小增量包并应用于文件。如果打补丁失败(例如一个未知版本的文件)，那么整个文件将会被传输。应用该方案需要维护一个补丁数据库，因为运行时生成补丁非常耗时。  
RakNet提供[AutopatcherServer and AutopatcherClient](http://www.jenkinssoftware.com/raknet/manual/autopatcher.html)插件作为基于差异的补丁系统

### 文件补丁(Per-file patching)

打补丁的一种简单方式是找到客户端改动或丢失文件的列表并发送这些文件。该方式的一个优势是可以用于部署于终端用户的服务器。例如，连接服务器的一个客户端缺少服务器拥有的某个地图或皮肤，这些文件会在游戏开始前下载到该客户端上。  
RakNet提供[FileListTransfer](http://www.jenkinssoftware.com/raknet/manual/filelisttransfer.html)插件传输文件列表和[DirectoryDeltaTransfer](http://www.jenkinssoftware.com/raknet/manual/directorydeltatransfer.html)插件传输改动或丢失的文件。

## 调试(Debugging)

### 日志(Logging)

多人游戏难于调试，因为一个bug可以分布于两个系统。例如，系统A执行了一个动作，但是系统B没有看到或看到的动作不一致。bug还可能由延迟造成，这仅在某些负载下显示。性能和其他问题可能将伴随游戏玩家数量更多时出现。输出日志可以帮助解决这些问题，由于各系统时间不同，因此这些日志很难互相关联。  
RakNet提供两个日志输出方案。第一个是[sqlite3loggerplugin](http://www.jenkinssoftware.com/raknet/manual/sqlite3loggerplugin.html)，其基于主机上的SQLite3数据库。所有日志都传输到同一服务器并被自动关联。日志可以在支持SQLite的查看器上查看，RakNet也提供一个名为[echochamber](http://www.jenkinssoftware.com/echochamber/manual/)的免费且开源的查看器。独立的游戏和连接消息日志可使用[packetlogger](http://www.jenkinssoftware.com/raknet/manual/packetlogger.html)插件在每一系统上输出。

### 小存储器转储文件(Minidump)

因为崩溃很难复现，Windows应用可以产生[minidump](http://msdn.microsoft.com/en-us/library/ms680369%28v=vs.85%29.aspx)文件。如果知道造成崩溃的代码版本，就可以像当时连接调试器一样调试崩溃。  
RakNet提供[CrashReporter](http://www.jenkinssoftware.com/raknet/manual/crashreporter.html)系统使该方式变得更简单。它还提供诸如给无人值守服务器的开发者发送邮件的额外功能。

## 数据持久化

### 持久化用户数据

需保存数据的多会话游戏需要一个创建用户账户的系统。用户账户可保存诸如游戏统计数据、昵称和头像的数据。用户也可以有好友，战队和进行其他的社交活动。为了编写这样一个系统，一个基于持久服务器的保存这些数据的后端数据库是必要的。用户不应该发送任意查询语句到数据库，因此服务器需要编程构造基于用户输入的查询语句。  
RakNet提供一个名为[LobbyServer and LobbyClient](http://www.jenkinssoftware.com/raknet/manual/lobby.html)的系统为PC提供这项功能。Steam、PS3和XBOX已经在其后端保存了这些数据。对于此，RakNet使用相同的[LobbyClient](http://www.jenkinssoftware.com/raknet/manual/lobby.html)接口以对所有系统提供统一接口。

## 安全

流行的竞技游戏将吸引作弊者，作弊者将会通过以下几点攻击游戏：
1. 修改EXE以发送未授权的数据包(发送击杀消息)
2. 修改EXE以查看额外数据(透视)
3. 修改将要发送的数据包
4. 重复发送数据包来模拟登录或其他游戏事件(挂机)
5. 引发延迟以获得竞技优势

游戏应尽可能验证所有输入是否合法，即使没有作弊者，这也是很有必要的，因为延迟也可能造成非法数据包。  
RakNet提供[secure connection](http://www.jenkinssoftware.com/raknet/manual/secureconnections.html)自动抵御来自#3和#4的攻击。用于保护EXE免受PC修改的解决方案早已存在。防止基于延迟的作弊只需编写恰当的设计决策，例如不信任client/peer的输入。