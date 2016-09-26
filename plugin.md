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

**Motan**

eetl目前版本是2.5.2,相对于其他java模板引擎，具有功能齐全，语法直观,性能超高，以及编写的模板容易维护等特点。使得开发和维护模板有很好的体验。是新一代的模板引擎。总得来说，它的特性如下：

功能完备：作为主流模板引擎，Beetl具有相当多的功能和其他模板引擎不具备的功能。适用于*各种应用场景*，从对响应速度有很高要求的大网站到功能繁多的CMS管理系统都适合。Beetl本身还具有很多独特功能来完成模板编写和维护，这是其他模板引擎所不具有的。

非常简单：类似Javascript语法和习俗，只要半小时就能通过半学半猜完全掌握用法。拒绝其他模板引擎那种非人性化的语法和习俗。同时也能支持html 标签，使得开发CMS系统比较容易

超高的性能：Beetl 远超过主流java模板引擎性能(引擎性能5-6倍与freemaker，2倍于JSP。参考附录），而且消耗较低的CPU

易于整合：Beetl能很容易的与各种web框架整合，如Spring MVC，JFinal,Struts,Nutz，Jodd，Servlet等。

支持模板单独开发和测试，即在MVC架构中，即使没有M和C部分，也能开发和测试模板。

扩展和个性化：Beetl支持自定义方法，格式化函数，虚拟属性，标签，和HTML标签. 同时Beetl也支持自定义占位符和控制语句起始符号也支持使用者完全可以打造适合自己的工具包.

在加载[官方插件依赖](https://github.com/T-baby/ICEREST-PLUGIN/wiki)后即可使用。

[使用文档](https://github.com/T-baby/ICEREST-PLUGIN/wiki/Beetl)
