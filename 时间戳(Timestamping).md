## 时间戳(Timestamping)

> 如何在同一时间范围内不同计算机上引用事件

时间戳不过就是本地系统时间，不幸的是，每个系统都有不同的本地系统时间，如果只是简单的通过网络发送系统时间，得到的其他机器上的时钟值完全不会告诉你事件何时发生，因为你只知道自己的系统时间，除此之外的都不知道。RakNet的时间戳功能允许时间相对系统时间可读，使你专注于游戏，而无需担心其他系统的本地时间。该功能是全自动的，而且即使在网络波动中也能给出一个相当高精度的值。  

![](http://jenkinssoftware.com/raknet/manual/timestamp.jpg)  

假设某个事件发生在某个客户端上，其本地系统时间为2000，服务端本地时间为12000，另一个客户端的本地时间为8000，如果包不进行时间戳调整的话，服务端将获得的时间是2000，或者说是10000ms前的时间，而实际上该事件发生在ping/2ms前，大概是100。同样的，另一客户端也将会得到2000，相对于它自己的8000本地时间提前了6000ms。  

幸运的是，RakNet已经通过补偿系统时间和ping为你处理了这个问题。使用相对时间，服务端将会得知事件大约在ping/2ms前发生的，另一客户端也将会得知事件大约在ping/2ms(相对每一客户端)前发生。总的来说，只要编码包的话，正确使用时间戳(timestamp)
就可以了，无需担心其他的。  

参阅[Creating Packets](http://jenkinssoftware.com/raknet/manual/creatingpackets.html)来了解如何编码时间戳到你的包中。  

Note：建议使用GetTime.h中的函数获取系统时间，因为这是一个高精度的计时器，你也可以使用Windows函数timeGetTime()，但是精度略低。世界戳也是基于自动ping(automatic pinging)的，因此你需要调用SetOccasionalPing()函数维持精度。  

## 参阅

* [Index](http://jenkinssoftware.com/raknet/manual/index.html)