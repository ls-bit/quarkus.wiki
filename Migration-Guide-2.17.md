## RESTEasy Reactive

* Class `org.jboss.resteasy.reactive.server.core.multipart.MultipartFormDataOutput` has been moved to `org.jboss.resteasy.reactive.server.multipart.MultipartFormDataOutput`
* Class `org.jboss.resteasy.reactive.server.core.multipart.PartItem` has been moved to ` org.jboss.resteasy.reactive.server.multipart.PartItem`

## JPA / Hibernate ORM

* The configuration property `quarkus.hibernate-orm.globally-quoted-identifiers` is deprecated. Use [`quarkus.hibernate-orm.quote-identifiers.strategy = all`](https://quarkus.io/version/main/guides/hibernate-orm#quarkus-hibernate-orm_quarkus.hibernate-orm.quote-identifiers.strategy) instead. 