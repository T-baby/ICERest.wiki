**如何开发插件？**

想要为ICEREST非常简单，只需要继承Plugin即可实现start和stop即可。

````java
public class TestPlugin implements Plugin {

    @Override
    public boolean start() {
    }

    @Override
    public boolean stop() {
    }


}
````

**MongoPlugin**

- 与MongoDB版本同步，完美支持最新的3.2.6版本.

- 使用方式更像是自然语言，用起来更舒适。

- 简化mongodb java driver 的操作，降低学习成本。

- 支持MongoDB的授权机制（可以使用用户名和密码登录）、支持连接MongoDB副本集、读写分离、安全写入、SSL连接等特性。

[GitHub](https://github.com/T-baby/MongoDB-Plugin)