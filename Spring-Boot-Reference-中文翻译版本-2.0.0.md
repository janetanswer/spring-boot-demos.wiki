## 29.SQL数据库

> The Spring Framework provides extensive support for working with SQL databases, from direct JDBC access using JdbcTemplate to complete “object relational mapping” technologies such as Hibernate. Spring Data provides an additional level of functionality: creating Repository implementations directly from interfaces and using conventions to generate queries from your method names.

Spring框架对数据库操作提供了广泛的支持，用户可以使用JdbcTemplate进行JDBC直连，也可以使用Hibernate这种关系映射的方式。Spring Data提供了一个额外的功能：继承Repository接口后，可以从命名来根据惯例直接生成查询方法。

## 29.1 Configure a DataSource

> Java’s javax.sql.DataSource interface provides a standard method of working with database connections. Traditionally, a 'DataSource' uses a URL along with some credentials to establish a database connection.

Java的javax.sql.DataSource接口提供了一个标准的方法用于数据库连接，传统上，一个“DataSource”使用一个URL，以及一些认证信息来建立数据库连接。

> See the “How-to” section for more advanced examples, typically to take full control over the configuration of the DataSource.

查看79.1 Configure a Custom DataSource 章节，那里有更多高级的例子。

### 29.1.1 Embedded Database Support
### 29.1.2 Connection to a Production Database

> Production database connections can also be auto-configured by using a pooling DataSource. Spring Boot uses the following algorithm for choosing a specific implementation:
> 1. We prefer HikariCP for its performance and concurrency. If HikariCP is available, we always choose it.
> 2. Otherwise, if the Tomcat pooling DataSource is available, we use it.
> 3. If neither HikariCP nor the Tomcat pooling datasource are available and if Commons DBCP2 is available, we use it.
> 
> If you use the spring-boot-starter-jdbc or spring-boot-starter-data-jpa “starters”, you automatically get a dependency to HikariCP.
> 
>You can bypass that algorithm completely and specify the connection pool to use by setting the spring.datasource.type property. This is especially important if you run your application in a Tomcat container, as tomcat-jdbc is provided by default.
> 
> Additional connection pools can always be configured manually. If you define your own DataSource bean, auto-configuration does not occur.


生产上的数据库连接会进行数据库连接池的自动配置。Spring boot使用如下算法来选择数据库连接池：
1. 优先选用HikariCP，因为他的性能及并发。如果HikariCP是可用的，就总是会选用它。
2. 其次，如果Tomcat数据库连接池可用，我们会选用它。
3. 再其次，我们会选用Commons DBCP2。

如果使用了“spring-boot-starter-jdbc”或者“spring-boot-starter-data-jpa”，会自动的依赖HikariCP。

也可以完全不用spring-boot帮你选用的连接池，通过设置"spring.datasource.type"属性即可。

可以手工配置其它的数据库连接池，如果自己定义了DataSource，自动配置就不再起作用。


>DataSource configuration is controlled by external configuration properties in spring.datasource.*. For example, you might declare the following section in application.properties:
> 
> spring.datasource.url=jdbc:mysql://localhost/test
> spring.datasource.username=dbuser
> spring.datasource.password=dbpass
> spring.datasource.driver-class-name=com.mysql.jdbc.Driver
> 
> **You should at least specify the URL by setting the spring.datasource.url property. Otherwise, Spring Boot tries to auto-configure an embedded database.**
> 
> **You often do not need to specify the driver-class-name, since Spring Boot can deduce it for most databases from the url.**
> 
> **For a pooling DataSource to be created, we need to be able to verify that a valid Driver class is available, so we check for that before doing anything. In other words, if you set spring.datasource.driver-class-name=com.mysql.jdbc.Driver, then that class has to be loadable.**

DataSource配置由外部的配置属性所控制。例如：你可以声明以下内容在“application.properties”文件中


## 29.3 JPA and "Spring Data"


