## 1. 创建一个Spring Application
+ 访问[start.spring](http://start.spring.io/)来生成一个Spring Application。  
+ 该工程是一个maven工程，可以使用maven插件运行。Spring boot maven插件里包含一个run的目标，可用于快速编译和运行应用程序，建议在导入eclipse之间，先使用mvn spring-boot:run跑一下，排除依赖等相关问题。

## 2. 工程结构说明
+ 主类：通常建议将应用程序主类放到其他类之上的根包(root package)中。Spring Boot的自动配置会根据注解(@SpringBootApplication)的位置设置自动扫描的基础位置。举例如下：  
> 
     @SpringBootApplication
     public class BusDispatcherApplication {
          
	     public static void main(String[] args) {
		     SpringApplication.run(BusDispatcherApplication.class, args);	
	     }  
     
     }
SpringApplication.run(BusDispatcherApplication.class, args)方法会根据pom里的依赖配置和代码中的注解来加载相应的配置，初始化bean，启动服务。
+ 其它就是标准的maven工程结构

## 3.CommandLineRunner
 参见Chapter23.8。 
 继承了这个接口的类，可以在服务启动前运行一些自己的代码。

     
