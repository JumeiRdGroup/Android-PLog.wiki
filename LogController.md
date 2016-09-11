PLog提供`LogController`以方便控制日志的输出。
> `LogController` 只控制**是否**输出日志，而**如何**输出则交给`Logger`来处理。

### 使用`EasyController`
大部分应用对于日志的封装只需要一个开关，对于这些应用来说，使用`EasyController`就足够了。  
例如，需要在debug版本开启所有日志，release版本关闭所有日志，只需要在初始化时加入以下代码：
```Java
      PLog.init(PLogConfig.newBuilder()
                .controller(new EasyController(BuildConfig.DEBUG, BuildConfig.DEBUG))
                .build());
```

### 自定义Controller
如果`EasyController`不能满足使用，那么自定义Controller也非常简单，只需要提供两个方法的实现即可。  
例如，需要在正式版本关闭所有计时日志，并且关闭WARN以下级别的日志：  
```Java
    public class SampleController implements LogController {
        
        @Override
        public boolean isLogEnabled(int level, String tag, String msg) {
            return BuildConfig.DEBUG && level >= Log.WARN;
        }

        @Override
        public boolean isTimingLogEnabled() {
            return false;
        }
    }
```