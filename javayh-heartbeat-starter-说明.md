## javayh-heartbeat-starter 使用说明

##  1.依赖导入

```
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <parent>
        <artifactId>javayh-demo</artifactId>
        <groupId>com.javayh</groupId>
        <version>1.0.0</version>
    </parent>
    <modelVersion>4.0.0</modelVersion>

    <artifactId>javayh-demo-mail</artifactId>

    <dependencies>
        <dependency>
            <groupId>com.javayh</groupId>
            <artifactId>javayh-heartbeat-starter</artifactId>
            <optional>true</optional>
        </dependency>
    </dependencies>

</project>
```

## 配置文件
需要在被监听的客户端进行配置
````
  heartbeat:
    server:
      host: 127.0.0.1
      port: 8001
      channel-id: 100
   
````

## 服务心跳进行监听

-  启动javayh-heartbeat-server
-  启动需要监听的服务
-  监听 
![heartbeat01](img/heartbeat01.png)
![heartbeat02](img/heartbeat02.png)
