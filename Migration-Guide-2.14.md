## Kubernetes Client upgraded to 6.1

The Kubernetes Client has been upgraded from 5.12 to 6.1.
Please refer to the [Kubernetes Client 6 migration guide](https://github.com/fabric8io/kubernetes-client/blob/master/doc/MIGRATION-v6.md).

## `@ConfigProperties` was removed

The deprecated annotation `io.quarkus.arc.config.ConfigProperties` was removed.
Users are encouraged to use the `@io.smallrye.config.ConfigMapping` instead.
Please read the [Mapping configuration to objects](https://quarkus.io/guides/config-mappings#config-properties) for more information.

## OpenTelemetry exporters moved

The quarkus-opentelemetry-exporter-jaeger extension was moved to the [quarkus-opentelemetry-exporter](https://github.com/quarkiverse/quarkus-opentelemetry-exporter/tree/main/quarkus-opentelemetry-exporter-jaeger) at Quarkiverse.
The quarkus-opentelemetry-exporter-otlp extension was removed and its code now part of quarkus-opentelemetry, as the default exporter.
Your project dependencies need to be updated accordingly. The config properties remain the same.