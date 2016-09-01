我们建议通过maven来使用ICEREST

````xml
<dependency>
      <groupId>com.cybermkd</groupId>
      <artifactId>ICEREST</artifactId>
      <version>1.0.1.3</version>
</dependency>
````

在web.xml中进行配置

````xml
<filter>
  <filter-name>IcerestFilter</filter-name>
  <filter-class>com.cybermkd.route.IceFilter</filter-class>
  <init-param>
    <param-name>exclusions</param-name>
    <!--把不经过过滤的文件或者目录配置在这儿，逗号分割-->
    <param-value>/**/*.js,/**/*.gif,/**/*.jpg,/**/*.png,/**/*.css,/**/*.ico,/druid/**</param-value>
  </init-param>
  <init-param>
    <!--核心配置文件，下文有例子-->
    <param-name>configClass</param-name>
    <param-value>com.test.config.Config</param-value>
  </init-param>
</filter>

<filter-mapping>
  <filter-name>IcerestFilter</filter-name>
  <!--过滤的路径-->
  <url-pattern>/*</url-pattern>
</filter-mapping>
````


一个正常的配置文件是长这样的：

````java
public class MyConfig extends Config{

    /**
     * Config constant
     * 配置常量，目前只能配置render，其他全局配置会自动读取根目录下的application.properties文件，建议用默认
     */
    public void configConstant(ConstantLoader constantLoader) {
        //通过后缀来返回不同的数据类型  你可以自定义自己的 render，一般无需配置
        //如：public class FreemarkerRender extends Render{}
        //目前支持json，text，file三种输出
        //constantLoader.addRender("ftl", new FreemarkerRender());
        //constantLoader.setDefaultForward("/"); //单页应用会用到，用来跳过对/的拦截
    }

    /**
     * Config resource
     * 配置Resource路由的扫描目录，ICEREST是自动绑定路由的
     */
    public void configResource(ResourceLoader resourceLoader) {

        resourceLoader.addIncludePackages("com.test.component");
    }

    /**
     * Config plugin
     * 配置插件
     */
    public void configPlugin(PluginLoader pluginLoader) {

    }

    /**
     * Config interceptor applied to all actions.
     * 全局拦截，会在进入路由后，执行方法前执前
     */
    public void configInterceptor(InterceptorLoader interceptorLoader) {
        //权限拦截器
        //interceptorLoader.add(new SecurityInterceptor(2, new MyAuthenticateService()));
        //Resource层事务的拦截器 @Transaction
        //interceptorLoader.add(new TransactionInterceptor());
    }

    /**
     * Config handler
     * 全局的拦截，会在进入路由前执行
     */
    public void configHandler(HandlerLoader handlerLoader) {
        //跨域
        handlerLoader.add(new CORSHandler("GET,POST,PUT,DELETE"));
    }


    /**
     * Call back after ICEREST start
     */
    public void afterStart() {
        //ICEREST启动前执行的操作
    }

    /**
     * Call back before ICEREST stop
     */
    public void beforeStop() {
        //ICEREST停止前执行的操作
    }

}
````

如果你想要看到路由访问信息以及开启开发者模式可以新建一个application.properties并配置：

````properties
app.encoding=UTF-8
app.devMode=true
app.showRoute=true
````
