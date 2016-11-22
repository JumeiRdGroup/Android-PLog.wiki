PLog提供`Logger`接口供客户端自行实现，并在默认情况下使用`DefaultLogger`。提供`Logger`接口主要基于以下场景考虑：
* 客户端需要自定义日志输出管道，比如**重定向到文件、网络**，甚至是**打印到View**。
* 客户端需要对不同的Level做不同的重定向。

> **重要提醒：请不要试图在`Logger`的实现中控制日志是否输出，这些逻辑判断应该交给`LogController`来完成。**

## 使用DefaultLogger
`DefaultLogger`是内置的默认实现，所有的方法均直接调用`android.util.Log`类的对应方法。

## 使用SinglePipeLogger
如果子类只是希望重定向输出，而又不想在每个方法中都复制一次代码，可以继承自`SinglePipeLogger`，只需要重写一个方法即可。  
可以参考Sample中重定向到View的操作。

## 使用FileLogger
`FileLogger`类实现了`Logger`接口，通过`HandlerThread`实现了保存到本地文件的功能，可以自定义单个文件的大小、存储路径和命名规则。  
> 注意：
* 如果你希望保存到外部存储路径，请注意是否有对应的写入权限，尤其是Android M以后的动态权限。关于动态权限，请参考官方文档说明。
* 使用`FileLogger`需要library version >= 1.7.0。


## 完全自定义Logger
子类直接实现`Logger`接口，好处是可以完全精细化控制，但是可能会有代码冗余。请自行斟酌实现。
