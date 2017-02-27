Android SDK内置的`TimingLogger`有以下缺陷：
* 输出控制固定为`Log.isLoggable(DEBUG)`，无法修改;
* 输出管道固定为`Log.d`，无法重定向。

PLog针对这两个问题，在library里提供了一份修改后的`TimingLogger`，

#### 使用2.x版本的PLog（**推荐**）
第一步，引入Gradle依赖（参见[依赖列表](https://github.com/Muyangmin/Android-PLog/wiki/Dependencies)）:
```Groovy
    compile "org.mym.plog:plog-core:${VERSION_NAME}"        //核心库，必选
    compile "org.mym.plog:plog-timing:${VERSION_NAME}"      //计时日志包
```
第二步，使用修改后的TimingLogger，用法与原生库完全一样：
```Java
     TimingLogger timings = new TimingLogger(TAG, "methodA");
     // ... do some work A ...
     timings.addSplit("work A");
     // ... do some work B ...
     timings.addSplit("work B");
     // ... do some work C ...
     timings.addSplit("work C");
     timings.dumpToLog();
```
请注意import的是**org.mym.plog.timing.TimingLogger**，而不是**andorid.util.TimingLogger**！

#### 使用1.x版本的PLog
1.x版本中，修改的的打点方法被代理到`PLog`类中，与其他日志打印方法统一。  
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