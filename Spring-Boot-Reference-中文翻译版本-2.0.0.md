## 29.SQL数据库

> The Spring Framework provides extensive support for working with SQL databases, from direct JDBC access using JdbcTemplate to complete “object relational mapping” technologies such as Hibernate. Spring Data provides an additional level of functionality: creating Repository implementations directly from interfaces and using conventions to generate queries from your method names.

Spring框架对数据库操作提供了广泛的支持，用户可以使用JdbcTemplate进行JDBC直连，也可以使用Hibernate这种关系映射的方式。Spring Data提供了一个额外的功能：继承Repository接口后，可以从命名来根据惯例直接生成查询方法。

## 29.1 Configure a DataSource

> Java’s javax.sql.DataSource interface provides a standard method of working with database connections. Traditionally, a 'DataSource' uses a URL along with some credentials to establish a database connection.

Java的javax.sql.DataSource接口提供了一个标准的方法用于数据库连接，传统上，一个“DataSource”使用一个URL，以及一些认证信息来建立数据库连接。

> See the “How-to” section for more advanced examples, typically to take full control over the configuration of the DataSource.

查看79.1 Configure a Custom DataSource 章节，那里有更多高级的例子。

## 29.1.1 Embedded Database Support
## 29.1.2 Connection to a Production Database