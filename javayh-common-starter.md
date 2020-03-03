## javayh-common-starter 说明

javayh-common-starter是本项目的核心依赖

## 一.使用方式

### 1.1 依赖引入

这里一Demo案例为编写条件

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <parent>
        <artifactId>javayh-platform</artifactId>
        <groupId>com.javayh</groupId>
        <version>1.0.0</version>
    </parent>
    <modelVersion>4.0.0</modelVersion

    <dependencies>
        <dependency>
            <groupId>com.javayh</groupId>
            <artifactId>javayh-common-starter</artifactId>
        </dependency>
    </dependencies>

</project>
```

依赖引入后，即可计入开发阶段

### 1.2 启动类配置

这里与以往的SpringBoot项目有些差别，启动注解不在是SpringBootApplication而是@JavayhBootApplication，案例如下：

```java
@JavayhBootApplication
public class DemoApplication {

    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class,args);
    }
}
```

这里使用 @JavayhBootApplication ，会将服务自动注册到注册中心，还会提供全局异常处理机制！

### 1.3 异常处理

包含了全局异常，Feign服务异常处理

### 1.4 一些常用的工具

如：

- IPUtils
- RequestUtils
- SpringUtils
- ResultData
- ......

......未完待续......