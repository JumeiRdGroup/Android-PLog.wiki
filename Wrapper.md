很多App在开源项目选型时要给自己留一条后路，简单说就是要方便日后换库。PLog本身非常轻巧且功能正在日趋完善，当然要换也是有办法的。

## 思路介绍
封装日志类非常简单，这里提供一种思路：  
```Java
interface IAppLogger{
  //Define methods your app needed 
}

class PLogImpl implements IAppLogger {
 //Implement methods by PLog
}

class LogFactory {
    static IAppLogger createLogger{
        //define and switch Logger here
        return new PLogImpl();
    }
}

//Also can be named as {YourApplicationName}Log :)
//This class is optional; you can use LogFactory.createLogger.v(xxx); but obviously too redundant and long.
class LogWrapper{
    static IAppLogger sLogger;
    //create and delegate sLogger methods as static, then enjoy it!
}
```

## Bonus
如果你看到这里，恭喜！PLog 提供了一份上述思路的实现，这份实现可以在app module的wrapper包下[找到](https://github.com/Muyangmin/Android-PLog/blob/master/app/src/main/java/org/mym/prettylog/wrapper/LogWrapper.java)；也可以从[Gist](https://gist.github.com/Muyangmin/cae2b61fe43a799f01b5d923ce7bc646)上获取。