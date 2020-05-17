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

