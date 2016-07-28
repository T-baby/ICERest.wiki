在RESTful中，路由也可以被称为资源（resource）。

````java
/**
 * 通过@API 来知道api的url，如果子对象也使用了@API注解，他们的url会拼接
 */
@API("/api/v1.0")
public class ApiResource extends Resource {
  /**
   * 基础的api Resource 用来添加基础的路径或版本号 和一些公用方法
   */
}

/**
 *上面说到@API会被拼接，那么TestResource的api就是 /api/v1.0/tests
 */
@API("/tests")
public class TestResource extends ApiResource {
  /**
   * @GET 没有指定url时，访问改方法的api为 GET /api/v1.0/tests
   */
  @GET
  public WebResult get() {
    //如果需要返回请求状态  使用new WebResult,第一个参数可以设置http状态码
    return new WebResult(HttpStatus.OK, Maper.of("a", "1", "b", "2"));
  }
  /**
   * @GET("/:name") 或 @GET("/{name}") 来设置url参数
   */
  @GET("/:name")
  public WebResult get(String name) {
    //如果需要返回请求状态  使用new WebResult
    return new WebResult(HttpStatus.OK, Maper.of("a", "1", "b", "2"));
  }
  /**
   * 访问改方法的api为 POST /api/v1.0/tests/post
   * 传入参数时 test＝json字符串，通过valid可以放入一个或多个拦截器
   */
  @POST("/post"， valid = {AccountInter.class})
  public Map post(Map<String, String> test) {
    return test;
  }
}
````

ICEREST支持@GET、@POST、@PUT、@PATCH、@DELETE，在路由中如果要获取参数可以通过下面这些方法来获取：

````java

getParams().get("参数名")

getParams().get("参数名"，要序列化类名.class)

getParams().getObject(要序列化类名.class) //将所有参数一起序列化为某个对象

getParams().getNames() //获取所有参数名

getParams().getValues() //获取所有值

getParams().containsName("参数名") //检查某个参数是否存在

getParams().containsValue("value名") //检查某个值是否存在
````

当然如果你想获取request对象和response对象都是可以的：

````java
getRequest();

getResponse();
````

如果你想设置cookie的话可以在拿到getResponse对象后设置，获取cookie可以在拿到request后获取。如：

````java
response.addCookie(key,value,age); //age处可以设置有效时间，如果不加则代表长期有效

request.getCookieValue(key);

response.clearCookie(key); //清除某个cookie
````