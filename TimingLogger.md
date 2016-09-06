Android SDK内置的`TimingLogger`有以下缺陷：
* 输出控制固定为`Log.isLoggable(DEBUG)`，无法修改;
* 输出管道固定为`Log.d`，无法重定向。

PLog针对这两个问题，在library里提供了一份修改后的`TimingLogger`，并将其方法代理到`PLog`类中，与其他日志打印方法统一。  
使用方法举例：
```Java
        PLog.resetTimingLogger();
        PLog.addTimingSplit("Timing operation");

        emulateTimeOperation();
        PLog.addTimingSplit("Operation Step 1");

        emulateTimeOperation();
        PLog.addTimingSplit("Operation Step 2");

        PLog.dumpTimingToLog();
```