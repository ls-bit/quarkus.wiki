## Hibernate ORM

The charset for DDL generation and SQL import files is now UTF-8 by default instead of being the system charset.

You can override it by adding `quarkus.hibernate-orm.database.charset=<your charset>` to your `application.properties`.