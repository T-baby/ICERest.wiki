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

***

**MongoPlugin**

- 与MongoDB版本同步，完美支持最新的3.2.6版本.

- 使用方式更像是自然语言，用起来更舒适。

- 简化mongodb java driver 的操作，降低学习成本。

- 支持MongoDB的授权机制（可以使用用户名和密码登录）、支持连接MongoDB副本集、读写分离、安全写入、SSL连接等特性。

[GitHub](https://github.com/T-baby/MongoDB-Plugin)

***

**Cron4J**

cron4j是一个轻量级的java任务调度工具，可以采用Unix Crontab语法来设置任务调度时间。

在加载[官方插件依赖](https://github.com/T-baby/ICEREST-PLUGIN/wiki)后即可使用。

[使用文档](https://github.com/T-baby/ICEREST-PLUGIN/wiki/Cron4J)

***

**Quartz**

Quartz是一个轻量级的java任务调度工具，可以采用Unix Crontab语法来设置任务调度时间。

在加载[官方插件依赖](https://github.com/T-baby/ICEREST-PLUGIN/wiki)后即可使用。

[使用文档](https://github.com/T-baby/ICEREST-PLUGIN/wiki/Quartz)

***

**C3p0**

C3P0是一个开源的JDBC连接池，它实现了数据源和JNDI绑定，支持JDBC3规范和JDBC2的标准扩展。目前使用它的开源项目有Hibernate，Spring等。

在加载[官方插件依赖](https://github.com/T-baby/ICEREST-PLUGIN/wiki)后即可使用。

[使用文档](https://github.com/T-baby/ICEREST-PLUGIN/wiki/C3p0)

***

**Redis**

这个大家都熟悉不用介绍了吧，如果是分布式的redis可以看[分布式redis插件](https://github.com/T-baby/ICEREST-PLUGIN/wiki/Redis-Cluster)

在加载[官方插件依赖](https://github.com/T-baby/ICEREST-PLUGIN/wiki)后即可使用。

[使用文档](https://github.com/T-baby/ICEREST-PLUGIN/wiki/Redis)

***

**Zbus**

ZBUS = MQ + RPC + PROXY  支持消息队列, 发布订阅, RPC, 代理(TCP/HTTP/DMZ) 亿级消息堆积能力、支持HA高可用 超轻量级,单个Jar包无依赖

在加载[官方插件依赖](https://github.com/T-baby/ICEREST-PLUGIN/wiki)后即可使用。

[使用文档](https://github.com/T-baby/ICEREST-PLUGIN/wiki/Zbus)


**Motan**

Motan是一套基于java开发的RPC框架，除了常规的点对点调用外，Motan还提供服务治理功能，包括服务节点的自动发现、摘除、高可用和负载均衡等。Motan具有良好的扩展性，主要模块都提供了多种不同的实现，例如支持多种注册中心，支持多种rpc协议等。

在加载[官方插件依赖](https://github.com/T-baby/ICEREST-PLUGIN/wiki)后即可使用。

[使用文档](https://github.com/T-baby/ICEREST-PLUGIN/wiki/Motan)

**Beetl**

Beetl目前版本是2.5.2,相对于其他java模板引擎，具有功能齐全，语法直观,性能超高，以及编写的模板容易维护等特点。使得开发和维护模板有很好的体验。是新一代的模板引擎。

在加载[官方插件依赖](https://github.com/T-baby/ICEREST-PLUGIN/wiki)后即可使用。

[使用文档](https://github.com/T-baby/ICEREST-PLUGIN/wiki/Beetl)
