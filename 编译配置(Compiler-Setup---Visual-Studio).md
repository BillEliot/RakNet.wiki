## 开始之前(Before you begin)

使用源码(source)，静态库(static lib)还是动态库(DLL)？  
RakNet包括源代码，以及用于制作DLL和静态库的项目及示例，不再包括预先构建的动态库或其他库 - 这是因为与众多编译器不兼容。我们建议直接使用源码，你也可以使用动态库或静态库项目构建自己的库。  
*构建动态库/静态库的项目和示例仅支持Microsoft Visual Studio .Net 2003 和 2005，其他编译器用户必须创建各自的项目。*  

## 动态库用户(DLL Users)

> 创建动态库(Creating a DLL)

1. 创建一个动态库项目，我们假设你知道该如何做。在MSVC 7中，你将创建一个空项目，然后在Application Settings下勾选DLL和empty project。  
2. 将/Source目录下的源文件添加到该项目。  
3. 将源文件路径添加到"Additional Include Directories"。  
4. 引用ws2_32.lib，如果没有安装Winsock 2的话则引用wsock32.lib。在MSVC 7中，你可以右键该项目，选择configuration properties / linker / input / additional dependencies，键入ws2_32.lib。  
5. 将你的项目设置为使用多线程运行时库。在MSVC 7中，你可以右键该项目，选择configuration properties / C/C++ / Code Generation / Runtime Library，将其改为Multi-threaded (/MT)。  
6. 在预编译宏中添加_RAKNET_DLL。Project Properties -> Configuration Properties -> C/C++ -> PreProcessor -> Preprocessor Definitions。  
7. 将编码集设置为“not set”。Project Properties -> Configuration Properties -> General-> Character Set。  
8. 选择性地设置[preprocessor directives](http://www.jenkinssoftware.com/raknet/manual/preprocessordirectives.html)(http://www.jenkinssoftware.com/raknet/manual/preprocessordirectives.html)。  
9. 按下F7或你设置的其他编译热键来编译DLL和lib。  

![](http://www.jenkinssoftware.com/raknet/manual/makedll.jpg)  
![](http://www.jenkinssoftware.com/raknet/manual/multithreadeddebug.jpg)  
![](http://www.jenkinssoftware.com/raknet/manual/ws2_32include.jpg)  

> 游戏设置(Game Setup)

1. 复制刚刚创建的DLL和lib到你的游戏目录。  
2. 在游戏项目中添加.lib。  
3. 在游戏项目中添加/Source中的所有头文件。  

*如果你想了解实现原理，查看[Basic code tutorial](http://www.jenkinssoftware.com/raknet/manual/tutorial.html)*  
*更多细节请查看[Detailed Implementation](http://www.jenkinssoftware.com/raknet/manual/detailedimplementation.html)*  

## 源码用户(Source users)

> 游戏设置(Game Setup)

1. 添加/Source目录下的文件到你的游戏项目。这些文件不是所有都是严格必要的，不使用某些文件并不会有太大问题。  
2. 引用ws2_32.lib，如果没有安装Winsock 2的话则引用wsock32.lib。在MSVC 7中，你可以右键该项目，选择configuration properties / linker / input / additional dependencies，键入ws2_32.lib。  
3. 将你的项目设置为使用多线程运行时库。在MSVC 7中，你可以右键该项目，选择configuration properties / C/C++ / Code Generation / Runtime Library，将其改为Multi-threaded (/MT)。  
4. 设置一个“additional include path”来引用RakNet源文件(如果你复制源文件到一个不同的目录)。  
5. 选择性地设置[preprocessor directives](http://www.jenkinssoftware.com/raknet/manual/preprocessordirectives.html)。  

![](http://www.jenkinssoftware.com/raknet/manual/multithreadeddebug.jpg)  
![](http://www.jenkinssoftware.com/raknet/manual/ws2_32include.jpg)  

## 第三方依赖(3rd party dependencies)

**项目默认不会编译**  

没有安装第三方依赖的话，不是所有的项目会编译，使用RakNet的大部分功能是不需要这些的，但是你将会错失某些特性或demo。  
[3rd party dependencies page](http://www.jenkinssoftware.com/raknet/manual/dependencies.html)  

## 参阅(See Also)

* [Index](http://www.jenkinssoftware.com/raknet/manual/index.html)
* [3rd party dependencies](http://www.jenkinssoftware.com/raknet/manual/dependencies.html)
* [Introduction](http://www.jenkinssoftware.com/raknet/manual/introduction.html)
* [System Overview](http://www.jenkinssoftware.com/raknet/manual/systemoverview.html)
* [Detailed Implementation](http://www.jenkinssoftware.com/raknet/manual/detailedimplementation.html)
* [Tutorial](http://www.jenkinssoftware.com/raknet/manual/tutorial.html)
* [Preprocessor directives](http://www.jenkinssoftware.com/raknet/manual/preprocessordirectives.html)