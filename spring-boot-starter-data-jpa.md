## 参考文档章节
[29. Working with SQL Databases](https://docs.spring.io/spring-boot/docs/current-SNAPSHOT/reference/htmlsingle/#boot-features-sql)

## 1.数据库连接属性配置

application.properties文件中进行数据库的配置。

数据库的连接属性参见[DataSourceProperties](https://github.com/spring-projects/spring-boot/blob/master/spring-boot-project/spring-boot-autoconfigure/src/main/java/org/springframework/boot/autoconfigure/jdbc/DataSourceProperties.java)的相关属性，其中包括了数据库的URL，用户名，密码等信息。

一个简单的配置如下：
> spring.datasource.url=jdbc:mysql://localhost/test  
spring.datasource.username=dbuser  
spring.datasource.password=dbpass