1.Import via gradle:  
```Groovy
    compile 'org.mym.plog:android-plog:1.2.0'
```
2.Initialize PLog before any log**(Optional)**.
  Typical usage:
```Java
        PLog.init(PLogConfig.newBuilder()
                .useAutoTag(true)
                .keepInnerClass(true)
                .keepLineNumber(true)
                .maxLengthPerLine(180)
                .build());
```  
All settings are **optional**, and here just show a few part of options.Please see doc for 
advanced usage.  
3.Use `PLog` class to print log, via `v()`, `d()`, `i()` method, and so on. Sample:  
```Java
        PLog.empty();
        PLog.v("This is a verbose log.");
        PLog.d("DebugTag", "This is a debug log.");
        PLog.i("InfoTag", "This is an info log.");
        PLog.w("This is a warn log.");
        PLog.e("This is an error log.");
```