## What is this?

This guide is intended as a quick reference about the most common issues when migration from Hibernate ORM 5.6 to 6.2 in the context of Quarkus (Quarkus 2 to 3).

It is **not** intended as a complete reference, but should be updated regularly based on issues most reported by the community.

For a complete reference, refer to the official Hibernate ORM migration guides:

* [From Hibernate ORM 5.6 to 6.0](https://github.com/hibernate/hibernate-orm/blob/6.0/migration-guide.adoc)
* [From Hibernate ORM 6.0 to 6.1](https://github.com/hibernate/hibernate-orm/blob/6.1/migration-guide.adoc)
* [From Hibernate ORM 6.1 to 6.2](https://github.com/hibernate/hibernate-orm/blob/6.2/migration-guide.adoc)

## API

### Packages and hints: `javax.persistence.*` becomes `jakarta.persistence.*`

#### Affected applications

Any application using JPA directly. The vast majority of Hibernate ORM applications use JPA directly to some extent.

Such application would import JPA packages (`import javax.persistence.<something>;`)
or use JPA query hints (`query.setHint("javax.persistence.<something>", ...)`)

#### Breaking change

Hibernate ORM 6 implements Jakarta Persistence instead of Java EE Persistence API.

See [here](https://github.com/hibernate/hibernate-orm/blob/6.0/migration-guide.adoc#jakarta-persistence) for more information.

#### Symptoms

* Compilation failure.
* Ignored query hints.

#### Actions

* Replace all references to packages `javax.persistence.*` with `jakarta.persistence.*`
* Replace all references to [query hints](https://docs.jboss.org/hibernate/orm/6.2/userguide/html_single/Hibernate_User_Guide.html#jpql-query-hints) starting with `javax.persistence.*` with `jakarta.persistence.*`.
Alternatively (and preferably), use constants from `org.hibernate.jpa.AvailableHints` instead of hardcoding the hint names.

### Legacy Hibernate Criteria API

#### Affected applications

Any application importing legacy Hibernate Criteria API types.

Such applications would necessarily call `Session#createCriteria` at some point.

#### Breaking change

The deprecated, legacy Hibernate Criteria API (`org.hibernate.Criteria`) has been removed.

See [here](https://github.com/hibernate/hibernate-orm/blob/6.0/migration-guide.adoc#legacy-hibernate-criteria-api) for more information.

#### Symptoms

Compilation failure.

#### Actions

Migrate existing code that relies on legacy Hibernate Criteria API to the [JPA Criteria API](https://docs.jboss.org/hibernate/orm/6.2/userguide/html_single/Hibernate_User_Guide.html#criteria).

## Mapping/schema changes

### <a id="database-orm-compatibility" /> Best-effort Hibernate ORM 5.6 compatibility switch

TODO mention the property introduced in https://github.com/quarkusio/quarkus/pull/31540

### One identifier generator (sequence/table) per entity hierarchy instead of a single `hibernate_sequence`

NOTE: This is addressed by the <a href="#user-content-database-orm-compatibility">5.6 compatibility feature</a>.

#### Affected applications

Any application using `@GeneratedValue` on an entity identifier
without assigning an identifier generator explicitly
(no `@SequenceGenerator`/`@TableGenerator`/`@GenericGenerator`).

#### Breaking change

Hibernate ORM will now assign a distinct identifier generator
to each entity hierarchy by default.

This means Hibernate ORM will expect a different database schema,
where each entity hierarchy has its own sequence, for example,
instead of a single `hibernate_sequence` for all entities.

See [here](https://github.com/hibernate/hibernate-orm/blob/6.0/migration-guide.adoc#implicit-identifier-sequence-and-table-name) for more information.

#### Symptoms

1. If schema validation is enabled, it will fail, mentioning an incorrect increment size for your sequences.
2. Otherwise, persisting new entities will fail with exceptions referring to missing or undefined sequences/tables.

#### Actions

* Optionally, configure the identifier generation of each entity explicitly: 
[sequence](https://docs.jboss.org/hibernate/orm/6.2/userguide/html_single/Hibernate_User_Guide.html#identifiers-generators-sequence), [identity column](https://docs.jboss.org/hibernate/orm/6.2/userguide/html_single/Hibernate_User_Guide.html#identifiers-generators-identity) or [table](https://docs.jboss.org/hibernate/orm/6.2/userguide/html_single/Hibernate_User_Guide.html#identifiers-generators-table).
* Start your application with the setting `quarkus.hibernate-orm.database.generation=validate` to have Hibernate ORM log all schema incompatibilities, which will list all sequences that are missing.
Depending on your mapping (e.g. if your mapping defines an identifier generator explicitly for each entity), there may not be any.
* Update your database schema:
  * Use DDL (SQL such as `create sequence [...]`) to create the missing sequences
  * Use DDL to initialize sequences with the right value (which might be more than the maximum identifier currently in use: see the next section).

### Increment size for sequences defaults to 50 instead of 1

NOTE: This is addressed by the <a href="#user-content-database-orm-compatibility">5.6 compatibility feature</a>.

#### Affected applications

* Any application using `@GeneratedValue` on an entity identifier,
with the corresponding identifier generator uses database sequences,
and without an explicitly defined increment size.
* Any application using an SQL import script to initialize data and
then setting the sequence's current value to exactly the highest identifier + 1.

#### Breaking change

Hibernate ORM will now assume a sequence has an increment size of 50 instead of 1 by default.

Upon retrieving the next value of a sequence,
Hibernate ORM will [pool the 50 previous integer values](https://docs.jboss.org/hibernate/orm/current/userguide/html_single/Hibernate_User_Guide.html#identifiers-generators-optimizer) to use them as identifier IDs.

#### Symptoms

1. If schema validation is enabled, it will fail, mentioning an incorrect increment size for your sequences.
2. Otherwise, persisting new entities will fail with exceptions referring to duplicate keys or violated primary key constraints.

#### Actions

* Update your database schema:
  * Use DDL (SQL such as `alter sequence [...]`) to set the increment size of your sequences to the right value.
  * Use DDL to set the value of your sequences to something compatible with pooling,
  i.e. `<the maximum identifier> + <increment size> + 1`, e.g. `(select max(id) + 50 + 1 from my_table)`.
* Update your import scripts, if any:
  * When updating the value of sequences at the end of a script, use the same formula as above.
* Alternatively, if you do not wish to benefit from pooled identifier generation,
set increment sizes explicitly in your mapping when you define identifier generators,
using for example `@SequenceGenerator(..., allocationSize = 1)` .
See [here](https://docs.jboss.org/hibernate/orm/current/userguide/html_single/Hibernate_User_Guide.html#identifiers-generators-sequence)
for more information.
