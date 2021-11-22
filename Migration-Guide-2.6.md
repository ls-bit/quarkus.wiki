## Deprecated OIDC `TokenConfigResolver` and `TokenStateManager` methods, `quarkus.oidc.authentication.auto-refresh-timeout` property removed

OIDC `TokenConfigResolver` methods [deprecated in 2.2](https://github.com/quarkusio/quarkus/wiki/Migration-Guide-2.2#deprecated-method-in-oidc-tenantconfigresolver) and `TokenStateManager` methods [deprecated in 2.3](https://github.com/quarkusio/quarkus/wiki/Migration-Guide-2.3#deprecated-methods-in-oidc-tokenstatemanager) have now been removed.

It should have a minimum impact if any at all since only `TokenConfigResolver` and `TokenStateManager` methods returning `Uni` can work without blocking the IO thread and thus should be used in the real world applications.

A long time deprecated `quarkus.oidc.authentication.auto-refresh-timeout` property has also been removed - please use a better named `quarkus.oidc.authentication.refresh-token-skew` from now on.