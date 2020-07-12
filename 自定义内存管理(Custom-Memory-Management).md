## 自定义内存管理(Custom Memory Management)

> 重写new、delete、malloc、free和realloc

希望提供自定义内存管理函数的用户可以通过RakMemoryOverride.cpp实现。  

该文件中定义了3个预定义默认值的全局指针：  
```c++
void* (*rakMalloc) (size_t size) = RakMalloc;
void* (*rakRealloc) (void *p, size_t size) = RakRealloc;
void (*rakFree) (void *p) = RakFree;
```

只需将这些变量值设置为其他某些值就可以实现重写，例如，重写malloc，可能这样写：  
```c++
#include "RakMemoryOverride.h"

void *MyMalloc(size_t size)
{
return malloc(size);
}

int main()
{
rakMalloc=MyMalloc;
// ...
}
```

之后编辑RakNetDefinesOverrides.h并添加  
```c++
#define _USE_RAK_MEMORY_OVERRIDE 1
```

作为选择，也可以编辑RakNetDefinesOverrides.h _USE_RAK_MEMORY_OVERRIDE。

## 参阅

* [Index](http://jenkinssoftware.com/raknet/manual/index.html)
* [NetworkIDObject](http://jenkinssoftware.com/raknet/manual/networkidobject.html)