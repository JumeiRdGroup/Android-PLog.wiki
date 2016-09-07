Welcome to the Android-PLog wiki!

Please click links from the right side bar to read what you are interested in.
## Basic Usage
1.Import via gradle, currently the latest version is [ ![Download](https://api.bintray.com/packages/muyangmin/org.mym/Android-PLog/images/download.svg) ](https://bintray.com/muyangmin/org.mym/Android-PLog/_latestVersion)
```Groovy
    compile 'org.mym.plog:android-plog:${latestVersion}'
```
2.Initialize PLog before any log**(Optional)**.
  Typical usage:
```Java
        PLog.init(new PLogConfig.Builder()
                .forceConcatGlobalTag(true)
                .keepInnerClass(true)
                .keepLineNumber(true)
                .useAutoTag(true)
                .maxLengthPerLine(160)
                .build());
```  
All settings are **optional**, and here just show a few part of options.Please see doc for 
advanced usage.  
3.Use `PLog` class to print log, via `v()`, `d()`, `i()` method, and so on. Sample:  
```Java
        PLog.empty();
        PLog.v("This is a verbose log.");
        PLog.d("DebugTag", "This is a debug log.");
        PLog.e("This is an error log.");

        PLog.resetTimingLogger();
        PLog.addTimingSplit("Timing operation");

        emulateTimeOperation();
        PLog.addTimingSplit("Operation Step 1");

        emulateTimeOperation();
        PLog.addTimingSplit("Operation Step 2");

        PLog.dumpTimingToLog();
```

