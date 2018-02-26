## 参考文档章节
[29. Working with SQL Databases](https://docs.spring.io/spring-boot/docs/current-SNAPSHOT/reference/htmlsingle/#boot-features-sql)

## 1.数据库连接属性配置

在application.properties文件中进行数据库的配置。

数据库的连接属性参见[DataSourceProperties](https://github.com/spring-projects/spring-boot/blob/master/spring-boot-project/spring-boot-autoconfigure/src/main/java/org/springframework/boot/autoconfigure/jdbc/DataSourceProperties.java)的相关属性，其中包括了数据库的URL，用户名，密码等信息。

一个简单的配置如下：
> spring.datasource.url=jdbc:mysql://localhost/test  
spring.datasource.username=dbuser  
spring.datasource.password=dbpass

## 2.连接池配置
Spring boot使用如下算法来选择数据库连接池：  
+ 优先选用HikariCP，因为他的性能及并发。如果HikariCP是可用的，就总是会选用它。  
+ 其次，如果Tomcat数据库连接池可用，我们会选用它。  
+ 再其次，我们会选用Commons DBCP2。  

可以使用spring.datasource.hikari.*，spring.datasource.tomcat.*，spring.datasource.dbcp2.*等属性配置控制连接池的配置
例如：
> spring.datasource.tomcat.max-wait=10000  
spring.datasource.tomcat.max-active=50  
spring.datasource.tomcat.test-on-borrow=true  

也可以配置自己的连接池：  
Additional connection pools can always be configured manually. If you define your own DataSource bean, auto-configuration does not occur.


## 3.JPA
### 3.1.Entity Classes
被加了@EnableAutoConfiguration 或者 @SpringBootApplication注解的类所属的包和子包都会自动扫描，所有加了@Entity, @Embeddable, 或者 @MappedSuperclass注解的类都会被考虑为Entity。  

也可以使用@EntityScan来制定扫描范围，提高启动效率。例子如下：
> @Configuration  
@EnableAutoConfiguration  
@EntityScan(basePackageClasses=City.class)  
public class Application {  //...  }    

### 3.2.Spring Data JPA Repositories
Spring Data repositories是一系列接口用于访问数据，JPA查询方法可以通过方法名自动实现。  
Spring Data repositories通常是继承自Repository或者CrudRepository接口，如果启用了自动配置，repositories会自动扫描到。 

### 3.3.创建/删除表
默认情况下，只有当使用了内置型的数据库(H2,HSQL,Derby)的时候，JPA才会自动创建数据库表。可以通过使用"spring.jpa.*"类型的配置来觉得是否要自动创建、删除表。
> spring.jpa.hibernate.ddl-auto=create-drop

### 3.4.hibernate配置
Hibernate’s own internal property name for this (if you happen to remember it better) is hibernate.hbm2ddl.auto. You can set it, along with other Hibernate native properties, by using spring.jpa.properties.* (the prefix is stripped before adding them to the entity manager). The following line shows an example of setting JPA properties for Hibernate:  

> spring.jpa.properties.hibernate.globally_quoted_identifiers=true  
The line in the preceding example passes a value of true for the hibernate.globally_quoted_identifiers property to the Hibernate entity manager.

By default, the DDL execution (or validation) is deferred until the ApplicationContext has started. There is also a spring.jpa.generate-ddl flag, but it is not used if Hibernate auto-configuration is active, because the ddl-auto settings are more fine-grained.
