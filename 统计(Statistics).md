## 统计(Statistics)

> 如何读取并说明RakNet的统计数据

统计数据对在线游戏很重要，因为它让你知道网络瓶颈在哪里。  

RakPeerInterface提供RakNetStatistics结构体，其由GetStatistics()返回，该结构体定义在Source/RakNetStatistics.h。同样提供的StatisticsToString()函数可将这些统计数据转换为格式化的缓冲区。  

以下这些保留的枚举就是运行时的全部值：  
```c++
/// How many bytes per pushed via a call to RakPeerInterface::Send()
USER_MESSAGE_BYTES_PUSHED,

/// How many user message bytes were sent via a call to RakPeerInterface::Send(). This is less than or equal to USER_MESSAGE_BYTES_PUSHED.
/// A message would be pushed, but not yet sent, due to congestion control
USER_MESSAGE_BYTES_SENT,

/// How many user message bytes were resent. A message is resent if it is marked as reliable, and either the message didn't arrive or the message ack didn't arrive.
USER_MESSAGE_BYTES_RESENT,

/// How many user message bytes were received, and returned to the user successfully.
USER_MESSAGE_BYTES_RECEIVED_PROCESSED,

/// How many user message bytes were received, but ignored due to data format errors. This will usually be 0.
USER_MESSAGE_BYTES_RECEIVED_IGNORED,

/// How many actual bytes were sent, including per-message and per-datagram overhead, and reliable message acks
ACTUAL_BYTES_SENT,

/// How many actual bytes were received, including overead and acks.
ACTUAL_BYTES_RECEIVED,
```

如果想获取以往的统计数据，我们也提供Source/StatisticsHistoryPlugin.h，参阅样例工程StatisticsHistoryTest。它获取用户定义时间的数据并对数据集做各种计算。RakPeerInterface::GetStatistics()是自动读取的。这有一个获取sin和cos波的样例代码：  
```c++
DataStructures::Queue<StatisticsHistory::TimeAndValue> histogram;
StatisticsHistory::TimeAndValueQueue *tav;
StatisticsHistory::TimeAndValueQueue tavInst;
StatisticsHistory statisticsHistory;
statisticsHistory.SetDefaultTimeToTrack(10000);
statisticsHistory.AddObject(StatisticsHistory::TrackedObjectData(HO_SIN_WAVE,0,0));
statisticsHistory.AddObject(StatisticsHistory::TrackedObjectData(HO_COS_WAVE,0,0));
while (1) {
double f = (double) ((double)GetTime() / (double)1000);
statisticsHistory.AddValueByObjectID(HO_SIN_WAVE,"Waveform",sin(f),GetTime(), false);
statisticsHistory.AddValueByObjectID(HO_COS_WAVE,"Waveform",cos(f),GetTime(), false);
RakSleep(30);
}
```

## 参阅

* [Index](http://jenkinssoftware.com/raknet/manual/index.html)