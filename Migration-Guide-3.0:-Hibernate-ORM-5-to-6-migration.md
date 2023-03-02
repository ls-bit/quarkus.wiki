## What is this?

This guide is intended as a quick reference about the most common issues when migration from Hibernate ORM 5.6 to 6.2 in the context of Quarkus (Quarkus 2 to 3).

It is **not** intended as a complete reference, but should be updated regularly based on issues most reported by the community.

For a complete reference, refer to the official Hibernate ORM migration guides:

* [From Hibernate ORM 5.6 to 6.0](https://github.com/hibernate/hibernate-orm/blob/6.0/migration-guide.adoc)
* [From Hibernate ORM 6.0 to 6.1](https://github.com/hibernate/hibernate-orm/blob/6.1/migration-guide.adoc)
* [From Hibernate ORM 6.1 to 6.2](https://github.com/hibernate/hibernate-orm/blob/6.2/migration-guide.adoc)

## API

### Packages and hints: `javax.persistence.*` becomes `jakarta.persistence.*`

Hibernate ORM 6 [implements Jakarta Persistence](https://github.com/hibernate/hibernate-orm/blob/6.0/migration-guide.adoc#jakarta-persistence):

* All references to packages `javax.persistence.*` must be replaced with `jakarta.persistence.*`
* All references to [query hints](https://docs.jboss.org/hibernate/orm/6.2/userguide/html_single/Hibernate_User_Guide.html#jpql-query-hints) starting with `javax.persistence.*` must be replaced with `jakarta.persistence.*`.
  Alternatively (and preferably), use constants from `org.hibernate.jpa.AvailableHints` instead of hardcoding the hint names.

### Legacy Hibernate Criteria API

The [deprecated, legacy Hibernate Criteria API (`org.hibernate.Criteria`) has been removed](https://github.com/hibernate/hibernate-orm/blob/6.0/migration-guide.adoc#legacy-hibernate-criteria-api).

Existing code relying on legacy Hibernate Criteria API must be moved to the [JPA Criteria API](https://docs.jboss.org/hibernate/orm/6.2/userguide/html_single/Hibernate_User_Guide.html#criteria).

## Mapping/schema changes

### Best-effort compatibility switch

TODO mention the property introduced in https://github.com/quarkusio/quarkus/pull/31540

### TODO

TODO - extract information from https://github.com/quarkusio/quarkus/pull/31540 and ORM migration guides