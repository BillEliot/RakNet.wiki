> 发送包(Sending packets)

## 步骤1：决定数据

如[Creating Packets](http://www.jenkinssoftware.com/raknet/manual/creatingpackets.html)中所述，找到所需要的数据，并决定使用bitstream还是struct。  

## 步骤2：决定权限

通常只希望发送某个行为(action)的触发器(trigger)，而不是反复发送该行为的结果。一般来说，包的来源分为以下三类：  
* 来自执行该行为的函数
* 来自执行该行为函数的触发器
* 来自数据监视器(data monitor)

*每种方法都有优势和劣势。*  

### 来自执行该行为的函数(From the function that does the action)

**实例**  
有一个名为ShootBullet()的函数，其有很多参数，例如射击类型、射击原点、射击方向等，每次当ShootBullet()执行时，我就想发送一个包告知网络该射击行为已经发生。  

**优势**  
易维护。ShootBullet()可能从很多不同的地方调用(鼠标输入、键盘输入、AI)，我们不必担心追踪从任一地方发送的问题。很容易移植进单人游戏。  

**劣势**  
难编程。如果使用ShootBullet()初始化包，那么当网络想执行射击行为的时候，它该调用什么呢？如果ShootBullet()初始化包并且网络调用ShootBullet()，那么另一个包就会被发送，造成反馈循环(feedback loop)。因此我要么写另一个函数，像DoShootBullet()，要么传递一个参数给ShootBullet()来告知它是否要发送包。也必须要考虑权限问题，客户端可以立即发射子弹吗？或者客户端发射子弹前需要首先获得服务器的授权吗？如果需要授权，那么ShootBullet()就应该发送一个包并立即返回，除非其由网络调用，这种情况下就无需发送包，但是要执行行为。网络可能也需要ShootBullet()不具备的额外数据，例如剩余子弹数量，有时可以从上下文(context)中获取该数据，有时则不行。该种编程风格需要时间和经验积累，甚至我(译者注：指RakNet作者)编程时有时也会出bug。  

### 来自执行该行为函数的触发器(From the trigger to the function that does the action)  

**实例**  
继续使用ShootBullet的例子，然而，这次不从ShootBullet()内部发送包，而是从ShootBullet()的触发器中发送包。例如，当用户点击鼠标时，AI决定射击时和空格键按下时。  

**优势**  
可以从网络调用ShootBullet()函数而不必担心反馈循环。通常，我也可以从函数本身之外获得更多信息，因此，如果网络需要，是很容易发送这些数据的。  

**劣势**  
高维护；如果之后新增另一种发射子弹的方式，可能忘记为其发送包。  

### 来自数据监视器(From a data monitor)

**实例**  
每当玩家生命值为0时就发送包。然而，我不会在生命值真正为0时这样做，我将代码添加在每帧执行的函数中，也许是更新玩家信息的函数。当该代码第一次发现生命值为0时就发送包，之后记录该包已经发送，无需再次发送。  

**优势**  
从网络视角来看非常简洁。不必担心反馈循环和修改执行行为的函数。无需维护除非其他人修改了我正在监视的值。可以实现网络效率算法，例如“每秒不要发送该包超过一次”。  

**劣势**  
从设计角度来看不严谨。只能用于确定的数据类型。当正在监视的对象重置时，需要额外的工作来重置监视代码。要求项目中的其他程序员了解该监视代码，以防他们决定修改你正在监视的数据的工作方式。  

## 步骤3：决定需要的可靠类型(reliability type)和次序流(ordering stream)

*PacketPriority.h*包含这些枚举。有四个优先级可选：*IMMEDIATE_PRIORITY, HIGH_PRIORITY, MEDIUM_PRIORITY, LOW_PRIORITY*  
每个优先级的发送频率大概是其下一优先级的两倍。因此例如，如果发送2个HIGH_PRIORITY消息，同时发送另一个IMMEDIATE_PRIORITY消息，可能IMMEDIATE_PRIORITY会首先送达，尽管这不能保证。  
可靠类型(reliability type)在[Detailed Implementation](http://www.jenkinssoftware.com/raknet/manual/detailedimplementation.html)中介绍。对于游戏通常使用RELIABLE_ORDERED，对于所有次序类型(ordered type)，都将要选择一个次序流(ordering stream)，如下所述。  

## 步骤4：调用*RakPeerInterface.h*中的Send()函数

Send()函数不会修改你的数据而是做一个拷贝，因此从程序员视角来说，到这步就基本完成了。  

> 次序流(ordering streams)

有32个次序流可用于次序包(ordered packet)，32个次序流可用于序列包(sequenced packet)。你可以把流理解为一个相关的次序流，在该流中，所有相同次序类型的包都彼此相对有次序。说明该问题的最简单方式就是举例子，假设给所有聊天消息，所有玩家移动数据包，所有玩家射击数据包排序，并且序列化所有剩余弹药数据包。希望聊天消息按序送达，但是不想因为还未收到较早发送的玩家移动数据包而延误某条聊天消息。玩家移动数据包与聊天消息没有相关性，因此无需在意他们以何次序送达，所有可以对其使用不同的次序流，也许聊天消息使用0，玩家移动数据包使用1。然而，玩家射击数据包必须与玩家移动数据包有相关次序，因为不希望玩家从错误的位置射击，因此应将玩家射击数据包与玩家移动数据包设为同一次序流(stream 1)，这样，如果移动数据包晚于射击数据包到达，而实际上早于射击数据包发送，射击数据包将不会传递给你直到移动数据包到达。  

序列化包会丢弃旧包，因此如果假设收到包2，之后是包1，再然后是包3，最终结果将是收到包2，包1将会被丢弃，收到包3。这对弹药数据很有用，因为弹药量只会减少，如果收到一个会增加弹药量的旧包，这就是错误的。由于序列包与次序包位于不同的流集上，因此可以使用所需的任何流编号，例如0，只是要注意这与聊天消息无关，因为聊天消息使用次序流集而不是序列流集。  

既不是次序包也不是序列包的包，也就是UNRELIABLE和RELIABLE，其与序位无关，对于这些类型的包，Send()函数会忽略其序位参数。  

> 参阅(See Also)

* [Index](http://www.jenkinssoftware.com/raknet/manual/index.html)
* [Receiving Packets](http://www.jenkinssoftware.com/raknet/manual/receivingpackets.html)
* [Creating Packets](http://www.jenkinssoftware.com/raknet/manual/creatingpackets.html)
* [Timestamping your packets](http://www.jenkinssoftware.com/raknet/manual/timestamping.html)