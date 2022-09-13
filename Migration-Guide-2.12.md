## `quarkus.hibernate-search-orm.enabled` was renamed to `quarkus.hibernate-search-orm.active`

If you were previously using the configuration property `quarkus.hibernate-search-orm.enabled` to enable/disable Hibernate Search at runtime (by setting the config in deployment configuration files, environment variables or commandline parameters), then you should use the configuration property `quarkus.hibernate-search-orm.active` instead.

`quarkus.hibernate-search-orm.enabled` is now aligned with Quarkus conventions and disables the extension at *build time*, which cannot be reverted at runtime.

## Gradle 7.5.1

Quarkus now requires Gradle 7.5.1. If your project is using Gradle Wrapper, make sure to [update it](https://docs.gradle.org/current/userguide/gradle_wrapper.html#sec:upgrading_wrapper).
This upgrade should solve build issues such as out of memory and non-existent tasks that have been seen with previous Gradle versions.
