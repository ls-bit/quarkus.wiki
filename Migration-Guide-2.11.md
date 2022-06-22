## GraphQL endpoints are singleton by default

Previously, the default scope attached to a `@GraphQLApi` endpoint was `@Dependent`. Now, unless you explicitly add a scope annotation to your endpoint, it will act as a `@Singleton` bean. This is thus aligned with the default behavior of JAX-RS endpoints.

## Unification of database dev services configuration

All database Dev Services now use the same database name, username and password:

- Database name: `quarkus`
- Username: `quarkus`
- Password: `quarkus`

Except for Microsoft SQL Server, for which both the database and Testcontainers are less flexible:

- Database name: none
- Username: `SA`
- Password: `Quarkus123`