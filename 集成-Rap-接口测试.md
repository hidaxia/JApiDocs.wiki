非常激动宣布 [JApiDocs](https://github.com/YeDaxia/JApiDocs) 支持发布接口到 Rap 了，只要配置好几个参数就可以工作了，下面我们介绍相关的配置吧。

### 引入相关依赖

由于发布到 rap 的配置会比较复杂，所以目前我们只支持代码配置模式，你可以直接在相关工程中加入依赖，也可以新建一个工程模块，不过会麻烦一些。

**Maven**:
```
<dependency>
  <groupId>io.github.yedaxia</groupId>
  <artifactId>japidocs</artifactId>
  <version>1.1</version>
</dependency>
```
**Gradle**:
```
compile 'io.github.yedaxia:japidocs:1.1'
```

### 接入我搭建的 RAP :+1: 推荐

传送门：[点我](http://rap.yedaxia.me/)

1. 注册 RAP 账号，创建一个Project。
2. 获取 projectId, 可以在网址上看到：

![rap project id](http://ohb4y25jk.bkt.clouddn.com/yedaxia_rap_mock_project.png?imageView2/0/w/500)

3. 配置相关代码，然后运行它：
```java
       Docs.DocsConfig config = new Docs.DocsConfig();
       config.setProjectPath(projectPath);
       config.setRapProjectId("1"); // your project Id
       config.setRapHost("http://rap.yedaxia.me/"); //your rap host 
       config.setRapAccount("***"); //your rap accout
       config.setRapPassword("123456"); //your rap password
``` 

### 接入官方或者自己搭建的 RAP

1. 注册登录相关 [rap](http://rapapi.org/) 账号，获取 cookie 信息：

这是个非常曲线的方式，由于验证码的存在，所以暂时还不能直接用程序进行登录，必须要手动拿到 cookie，登录之后随便一个链接的请求头里面都带有，cookie 会过期，所以记得**每次**提交到 Rap 之前都要获取一次新的 cookie。

![rap cookie](http://ohb4y25jk.bkt.clouddn.com/yedaxia_chrome_rap_cookie.png?imageView2/0/w/800)

2. 获取 projectId，不明白看上面。
3. 配置相关代码，然后运行它：

```java
       Docs.DocsConfig config = new Docs.DocsConfig();
       config.setProjectPath(projectPath);
       config.setRapProjectId("1"); // your project Id
       config.setRapHost("http://rap.taobao.org"); //your rap host 
       config.setRapLoginCookie(""); //you rap login cookie
```

如果你搭建了自己 rap 服务，rapHost 可以填自己的地址，如果没有，也可以用官方提供的。

### 自定义 Response 的数据结构

默认返回的 response 的数据结构是：

```
{
    code : 0,
    data: ${response}
    msg: 'success'
}
```

你可以通过下面的接口来设置自己的结构，只支持用 map 对象，记得把 responseNode 添加到map里面，要在 buildHtmlDocs 之前设置好。

```
Docs.setResponseWrapper(new IResponseWrapper() {
            @Override
            public Map<String,Object> wrapResponse(ResponseNode responseNode) {
                Map<String,Object> resultMap = new HashMap<>();
                resultMap.put("code", 0);
                resultMap.put("data", responseNode);
                resultMap.put("msg","success");
                return resultMap;
            }
});
```

### mock 数据支持

默认会根据字段**类型信息**来生成相应的 mock 规则，一般是不太合适的，如果你想为每个字段制定好自己的规则，则可以通过 `@RapMock` 注解在相关 `View Class` 的字段上进行设置即可。

对应规则如图：

![RapMock](http://ohb4y25jk.bkt.clouddn.com/rap-mock-limt-value.png?imageView2/0/w/800)

例子可以参考 [SpringDemo](https://github.com/YeDaxia/JApiDocs/tree/master/springDemo/src/main/java/result/user)。

更多 mock 规则和接口参考 [rap](http://rapapi.org/) 项目文档和 [mockJs](http://mockjs.com/) 文档。



