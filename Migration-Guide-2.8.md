## `quarkus-undertow-websockets` is gone

The long time deprecated `quarkus-undertow-websockets` legacy extension is now removed. Use `quarkus-websockets` instead.

## Assertj moved out of the BOM

We had frequent problems with Assertj binary compatibility (running tests compiled with an older version didn't work well with the version enforced in the BOM) so we decided to move Assertj outside of the Quarkus BOM.

That means you will have to define the version of Assertj in your own POM:

```xml
<dependency>
    <groupId>org.assertj</groupId>
    <artifactId>assertj-core</artifactId>
    <version>3.22.0</version>
</dependency>
```

## quarkus.datasource.devservices removed

Long time deprecated `quarkus.datasource.devservices` config property has been removed.
Use `quarkus.datasource.devservices.enabled` instead.

## Hibernate MariaDB Dialect updated to 10.6

Hibernate is now using `org.hibernate.dialect.MariaDB106Dialect` by default.
If you are working with MariaDB 10.3, 10.4 or 10.5 you should configure the following:

```
quarkus.hibernate-orm.dialect=org.hibernate.dialect.MariaDB103Dialect
```