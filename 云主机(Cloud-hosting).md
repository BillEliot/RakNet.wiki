## 如何使用RakNet设置云主机(How to setup cloud hosting with RakNet)

例如[autopatcher](http://jenkinssoftware.com/raknet/manual/autopatcher.html)的服务需要一台运行RakNet的服务器，技术上来说，[NATPunchthroughServer](http://jenkinssoftware.com/raknet/manual/natpunchthrough.html)也同样需要，尽管我们做了[provide a free server](http://www.jenkinssoftware.com/forum/index.php?topic=5006.0)，然而还是尽可能地使用一台传统主机运行你的服务端，例如[Hypernia](http://www.hypernia.com/)，这些服务每月大概花费$150。扩展服务也会耗费时间安装代码库，并且这不可能通过编程做到。  

RakNet测试了两家云主机提供商：[Amazon AWS](http://aws.amazon.com/)和[Rackspace Cloud](http://www.rackspace.com/cloud/)。我不能使Amazon AWS接收UDP连接，此外，使用BigPacketTest工程做的loopback表现非常糟糕，Rackspace就没有这些问题，并且他们的低端Linux服务器并不是很贵。我也提供了一个[C++ interface to Rackspace](http://jenkinssoftware.com/raknet/manual/rackspaceinterface.html)，允许你通过编程的方式控制服务器，因此这是一个很好的起点。  

### 注册

![](http://jenkinssoftware.com/raknet/manual/cloudhosting1.jpg)  

### 创建服务器

第一步就是创建一个服务器，使用Hosting / Cloud Servers / Add Server。会有一个菜单询问你选择Linux还是Windows，需要多大内存。低端Linux服务器要比Windows服务器便宜，RakNet应该在两者都能运行。云服务和NAT穿透服务都占用很小内存，Autopatcher需占用很多内存，我建议4G内存为256个用户提供并发服务，或者8G内存为512个用户提供并发服务。  
![](http://jenkinssoftware.com/raknet/manual/cloudhosting2.jpg)  
一旦你的服务器创建好，将会收到一封告知密码和登录IP的邮件。  
![](http://jenkinssoftware.com/raknet/manual/cloudhosting3.jpg)  

对于Windows7，使用远程桌面(位于Start / Accessories)输入用户名，密码和登录IP。  
![](http://jenkinssoftware.com/raknet/manual/cloudhosting4.jpg)  

### 设置服务器

登陆进入服务器，服务器设置和一般计算机别无二样。  
1. 默认安装包含Internet Explorer，可以选装[Firefox](http://www.mozilla.com/en-US/firefox/)或[Chrome](http://www.google.com/chrome)。  
2. 使用浏览器下载[RakNet](http://www.jenkinssoftware.com/download.html)。
3. 在Windows端，可以免费下载Visual C++ 2010 Express。安装过程需要一次重启。
![](http://jenkinssoftware.com/raknet/manual/cloudhosting5.jpg)  

服务器设置好之后，打开RakNet解决方案并编译。现在就拥有了一台使用IP地址的服务器。  

### 备份和扩展服务器

当你按照想要的方式设置好服务器后，就可以创建该服务器的镜像，其本质上是一份硬盘备份。这对可扩展性很重要，因为可以创建一个同镜像相同配置的服务器实例。  
![](http://jenkinssoftware.com/raknet/manual/cloudhosting6.jpg)  

当不再运行服务器时，确保删除该实例并保留更便宜的镜像。不像Amazon AWS只对使用的服务器收费，只要服务器存在，Rackspace就会收费。为了再次开启服务器，或者开启同一服务器的多个实例，使用My Server Images下的Cloud Servers菜单。  
![](http://jenkinssoftware.com/raknet/manual/cloudhosting7.jpg)  

## 参阅

* [Index](http://jenkinssoftware.com/raknet/manual/index.html)
* [Autopatcher](http://jenkinssoftware.com/raknet/manual/autopatcher.html)
* [Cloud Computing](http://jenkinssoftware.com/raknet/manual/cloudcomputing.html)
* [NAT punchthrough](http://jenkinssoftware.com/raknet/manual/natpunchthrough.html)
* [Rackspace interface](http://jenkinssoftware.com/raknet/manual/rackspaceinterface.html)
