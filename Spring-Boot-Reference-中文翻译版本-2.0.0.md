## 29.SQL数据库

The Spring Framework provides extensive support for working with SQL databases, from direct JDBC access using JdbcTemplate to complete “object relational mapping” technologies such as Hibernate. Spring Data provides an additional level of functionality: creating Repository implementations directly from interfaces and using conventions to generate queries from your method names.
Spring框架对数据库操作提供了广泛的支持，用户可以使用JdbcTemplate进行JDBC直连，也可以使用Hibernate这种关系映射的方式。Spring Data提供了一个额外的功能：继承Repository接口后，可以从命名来根据惯例直接生成查询方法。

## 29.1 Configure a DataSource