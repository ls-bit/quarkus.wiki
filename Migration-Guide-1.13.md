## Removal of the `native-image` Maven goal

The goal `native-image` of `quarkus-maven-plugin` had long been deprecated and the plugin had been logging a warning since `1.11.1.Final`.

It has finally now been removed in 1.13. Please remove the plugin execution from your `pom.xml` and simply add the following property to your native profile:

```xml
<properties>
    <quarkus.package.type>native</quarkus.package.type>
</properties>
```

In case you have been setting non-default configuration parameters like `<enableHttpsUrlHandler>true</enableHttpsUrlHandler>`, replace those with the respective [documented properties](https://quarkus.io/guides/building-native-image#configuration-reference), e.g. `<quarkus.native.enable-https-url-handler>true</quarkus.native.enable-https-url-handler>`.

## Removal of the Maven `uberJar` and Gradle `--uber-jar` parameters

Both the Maven `uberJar` and the Gradle `--uber-jar` parameters had been deprecated since `1.11.2.Final`/`1.12.0.CR1` and have now been removed in 1.13.

As a replacement, add `quarkus.package.type=uber-jar` to your `application.properties` (or e.g. `pom.xml`).