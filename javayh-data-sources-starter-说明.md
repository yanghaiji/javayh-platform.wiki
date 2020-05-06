## javayh-data-sources-starter 使用说明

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

    <artifactId>javayh-demo-common</artifactId>

    <dependencies>
        <dependency>
            <groupId>com.javayh</groupId>
            <artifactId>javayh-data-sources-starter</artifactId>
            <optional>true</optional>
        </dependency>
    </dependencies>

</project>
```

如果您在项目启动时出现循环调用，请在启动类加上 @EnableAutoConfiguration(exclude={DataSourceAutoConfiguration.class})

## 配置文件

````
   spring:
      datasource:
        dynamic:
          enable: true #开启多数据源，如果不开启多数据源，改为false，
        druid:
          # JDBC 配置(驱动类自动从url的mysql识别,数据源类型自动识别,可以配置多个驱动，这里仅以Mysql为例)
          core:  #关闭多数据时请去掉，走正常的配置即可
            url: jdbc:mysql://localhost:3306/db1?useUnicode=true&characterEncoding=utf-8&allowMultiQueries=true&useSSL=false
            username: root
            password: root
            driver-class-name:  com.mysql.jdbc.Driver
          follower:
            url: jdbc:mysql://localhost:3306/db2?useUnicode=true&characterEncoding=utf-8&allowMultiQueries=true&useSSL=false
            username: root
            password: root
            driver-class-name:  com.mysql.jdbc.Driver
````

### 数据源切换使用

        public void get(){
            DataSourceHolder.setDataSourceKey(DataSourceKey.core);
            SysMenu sysMenu = menuMapper.findMenu("用户管理界面");
            DataSourceHolder.setDataSourceKey(DataSourceKey.follower);
            SysUser sysUser = userMapper.selectUserByName("admin");
            log.info("sysMenu ={}",sysMenu);
            log.info("sysUser ={}",sysUser);
        }

### 获取指定数据源

     @DataSource(name = "core")
     public void get(){
         SysMenu sysMenu = menuMapper.findMenu("用户管理界面");
         log.info("sysMenu ={}",sysMenu);
     }         