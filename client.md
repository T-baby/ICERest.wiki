使用client客户端来验证Api的权限，当使用了登录参数，api访问403没有权限时，会先进行登录，以通过权限验证

````java
//第一个为基础的api路径，第二个参数为登录api(http://127.0.0.1:8081/api/v1.0/sessions)
//第三个为用户名，第四个为密码，第5个为RememberMe
Client client = new Client("http://127.0.0.1:8081/api/v1.0", "/sessions", "awesa", "123", false);
//不需要登录时
Client client = new Client("http://127.0.0.1:8081/api/v1.0");
````

使用client来执行表单请求，返回请求结果ClientResult

````java
ClientRequest request = new ClientRequest("/users/1");
//添加一个参数
uploadRequest.addParameter("parameter", "我是参数");
ClientResult result＝client.build(request).post();
````


使用client来发送application/json数据请求

````java
ClientRequest request = new ClientRequest("/users/1");
request.setJsonParameter(jsonString);
ResponseData result＝client.build(request).post();
````

使用client来上传文件

````java
ClientRequest uploadRequest = new ClientRequest("/tests/ice");
uploadRequest.addUploadFile("oce", ClientTest.class.getResource("/ice.jar").getFile());
uploadRequest.addParameter("des", "test file  paras  测试");
ClientResult uploadResult = client.build(uploadRequest).post();
````


使用client来下载文件，支持断点续传

````java
ClientRequest downloadRequest = new ClientRequest("/tests/file");
//设置下载文件保存目录  
/第二个参数overwrite可以没有,表示遇到同名文件是否覆盖
downloadRequest.setDownloadFile(ClientTest.class.getResource("/").getFile(),false);
ClientResult downloadResult = client.build(downloadRequest).get();
````