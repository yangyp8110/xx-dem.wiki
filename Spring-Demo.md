# demo : [Demo](https://github.com/yangyp8110/xx-dem/tree/master/java/SpringDemo)
----
# 说明
## demo.bean.config.factory ： bean的配置方式   
* demo.bean.config.factory/CarFactoryBean ： FactoryBean<Car>配置方式 对应配置文件：spring-config-creatBean.xml  
* demo.bean.config.factory/InstanceFactory ： 实例工厂方式 对应配置文件：spring-config-creatBean.xml  
* demo.bean.config.factory/staticFactory ： 静态工厂方式 对应配置文件：spring-config-creatBean.xml  

## demo/ioc/annotation ： 注解配置bean
* 对应配置文件：spring-config-annotation.xml

## spring 4.0新特性 泛型依赖注入  
  > inject ： spring 4.0新特性 泛型依赖注入
  > *  对应配置文件：spring-config-inject.xml
  >
  > injectExtension ： spring 4.0新特性 泛型依赖注入（依赖接口）
  > *  对应配置文件：spring-config-inject.xml

## Proxy/demo ： 代理  

## Aspect：  
* Aspect/Anotation/Aop ： AspectJ框架注解Aop Demo  
* Aspect/Config/Aop ： 
  > 包含两部分 : 
  >> 1、 AspectJ的Xml配置方式
  >>  * Aspect/Config/Aop/AspectXmlConfig ： AspectJ的Xml配置方式 对应配置文件：spring-config-aspectjAop.xml
  >>
  >> 2、 Spring自带Aop的Xml配置方式  
  >>  * Aspect/Config/Aop/SpringSelf ： Spring自带Aop的Xml配置方式 对应配置文件：spring-config-springAop.xml

## [注解传参数](https://github.com/yangyp8110/xx-dem/wiki/aop%E4%BC%A0%E5%8F%82%E6%95%B0)