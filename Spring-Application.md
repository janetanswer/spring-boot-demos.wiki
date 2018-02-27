## 1. 创建一个Spring Application
+ 访问[start.spring](http://start.spring.io/)来生成一个Spring Application。  
+ 该工程是一个maven工程，可以使用maven插件运行。Spring boot maven插件里包含一个run的目标，可用于快速编译和运行应用程序，建议在导入eclipse之间，先使用mvn spring-boot:run跑一下，排除依赖等相关问题。

## 2. 工程结构说明
+ 主类：通常建议将应用程序主类放到其他类之上的根包(root package)中。因为涉及到一些注解的扫描范围。举例如下：  
> 
     @SpringBootApplication
     public class BusDispatcherApplication {
          
	     public static void main(String[] args) {
		     SpringApplication.run(BusDispatcherApplication.class, args);	
	     }  
     
     }
+ 其它就是标准的mavne工程结构

## 3. 自动配置(Auto-configuration)
* 自动配置(Auto-configuration)是spring boot最重要的一个特性，Spring Boot尝试根据项目添加的依赖来进行自动配置。  

     
