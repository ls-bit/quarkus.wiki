## Removal of the `native-image` Maven goal

The goal `native-image` of `quarkus-maven-plugin` has long been deprecated and the plugin has been logging a warning since `1.11.1.Final`.

It has finally been removed in 1.13. Please remove the plugin execution from your `pom.xml` and simply add the following property to your native profile:

```xml
<properties>
    <quarkus.package.type>native</quarkus.package.type>
</properties>
```

In case you have been setting non-default configuration parameters like `<enableHttpsUrlHandler>true</enableHttpsUrlHandler>`, replace those with the respective [documented properties](https://quarkus.io/guides/building-native-image#configuration-reference), e.g. `<quarkus.native.enable-https-url-handler>true</quarkus.native.enable-https-url-handler>`.