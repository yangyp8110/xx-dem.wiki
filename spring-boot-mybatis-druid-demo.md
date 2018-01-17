* 使用druid监控页

  ![druid home page](https://raw.githubusercontent.com/yangyp8110/markdown-images/master/spring-boot%2Bmybatis%2Bdurid/durid-monitor-page.png)

* 在Mybatis配置文件使用select 查询时,返回值类型是map，即 resultType="map"，如果要查询的字段没有值，在返回的map中会出现找不到这个属性的情况 。 要解决这个问题需要 指定 callSettersOnNulls 属性:
```java
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE configuration PUBLIC "-//mybatis.org//DTD SQL MAP Config 3.1//EN"
        "http://mybatis.org/dtd/mybatis-3-config.dtd">
<configuration>
    <settings>
        <setting name="callSettersOnNulls" value="true"/>
    </settings>
</configuration>
```
参考[mybatis配置参数](https://github.com/yangyp8110/xx-dem/wiki/mybatis-settings)。

* druid参数配置参考：[官方配置](https://github.com/alibaba/druid/wiki/DruidDataSource%E9%85%8D%E7%BD%AE%E5%B1%9E%E6%80%A7%E5%88%97%E8%A1%A8)