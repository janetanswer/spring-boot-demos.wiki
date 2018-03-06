## @EnableAutoConfiguration
this annotation is often placed on your main class，it implicitly defines a base “search package” for certain items. 这是个spring boot的注解，这个注解通常放到主类上，它隐式定义了某些项目的基本“搜索包”，会在开启某些功能的时候自动配置。这个注解会告诉spring boot根据添加的jar依赖猜测你想如何配置Spring。比如你添加了jpa的starter，则使用了这个注解的class包里会去找@Entity的item。  

## @ComponentScan
如果不设置basePackage的话，默认会扫描这个注解所在的包下的所有类和子包的所有类。All of your application components(@Component, @Service, @Repository, @Controller etc.)are automatically registered as Spring Beans.  

## @Configuration
表示这个类中定义了Bean，会把这个类中的bean加载到spring容器中。  

## @SpringBootApplication
因为@Configuration，@EnableAutoConfiguration，@ComponentScan，这三个注解总是一起用于spring boot的主类上，所以Spring boot提供了这个注解来替换以上三个注解。@SpringBootApplication相当于 @Configuration、@EnableAutoConfiguration 、 @ComponentScan 三个的作用。

## @EnableScheduling && @Scheduled
@EnableScheduling：要用于@Configuration注解的类上。可以检测容器中所有的@Scheduled注解。  
@Scheduled：这个类用于方法上，这个注解的方法执行时通过注册一个ScheduledAnnotationBeanPostProcessor。可以手工，更方便的是使用<task:annotation-driven/>或者使用 @EnableScheduling注解。  

      @Configuration
      @EnableScheduling
      public class AppConfig {
           @Scheduled(fixedRate=1000)
           public void work() {
               // task execution logic
           }
       }


