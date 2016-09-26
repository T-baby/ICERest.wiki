# XXS防御和SQL注入防御

在web.xml上设置：

````xml
<filter>
    <filter-name>WafFilter</filter-name>
    <filter-class>com.cybermkd.filter.WafFilter</filter-class>
    <init-param>
      <param-name>whitelists</param-name>
      <param-value>/test/a.html;</param-value>
    </init-param>
    <init-param>
      <param-name>filter_xss</param-name>
      <param-value>true</param-value>
    </init-param>
    <init-param>
      <param-name>filter_sql_injection</param-name>
      <param-value>true</param-value>
    </init-param>
  </filter>
  <filter-mapping>
    <filter-name>WafFilter</filter-name>
    <url-pattern>/*</url-pattern>
  </filter-mapping>
````

# GZIP压缩

````xml

  <filter>
    <filter-name>Gzip</filter-name>
    <filter-class>com.cybermkd.filter.GzipFilter</filter-class>
  </filter>
  <filter-mapping>
    <filter-name>Gzip</filter-name>
    <url-pattern>/*</url-pattern>
  </filter-mapping>

````

# main方法启动

以com.cybermkd.route.ICEREST作为main class，运行参数如 src/main/webapp 8080 / 5

# 异常处理

在application.properties中配置

exceptionHolder=异常拦截类所在的位置

apiPrefix="api" 用于作为api开头的标识

可以参考com.cybermkd.route.holder.DefaultExceptionHolder的实现