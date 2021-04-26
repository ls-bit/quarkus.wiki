## JDK 11

The minimal JDK version supported by Quarkus 2.0 is JDK 11.

JDK 8 is not supported anymore.

## SmallRye JWT

`smallrye.jwt.sign.key-location` has been renamed to `smallrye.jwt.sign.key.location`.

## Avro
Avro has been integrated with the Quarkus code generation mechanism. To use it with Maven, make sure you have the `generate-code` 
goal enabled for the `quarkus-maven-plugin`, it should be enabled by default if you created your project fairly recently.
For Gradle no specific task is required.

This replaces the need to use Avro plugin, such as the `avro-maven-plugin`, for projects that use Avro.

## Kubernetes / Openshift

### VCS annotations

The value `app.quarkus.io/vcs-url` is no longer converted to an `http` url and will now match the url of the `origin` remote. Users that need the prefer the use of the `http` protocol over `git`, will have to configure that on git level.

### Service port mapping

Services that are exposing http ports are now automatically mapped to port `80`. The change makes the generated `Service` easier to consume by external tools, or services as knowledge of the actual container port is no longer needed by consumers.
This may affect services that were using the service dns name and container port combination to communicate with each other.