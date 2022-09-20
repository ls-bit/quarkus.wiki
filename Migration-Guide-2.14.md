## Kubernetes Client upgraded to 6.1

The Kubernetes Client has been upgraded from 5.12 to 6.1.
Please refer to the [Kubernetes Client 6 migration guide](https://github.com/fabric8io/kubernetes-client/blob/master/doc/MIGRATION-v6.md).

## `@ConfigProperties` was removed

The deprecated annotation `io.quarkus.arc.config.ConfigProperties` was removed.
Users are encouraged to use the `@io.smallrye.config.ConfigMapping` instead.
Please read the [Mapping configuration to objects](https://quarkus.io/guides/config-mappings#config-properties) for more information.