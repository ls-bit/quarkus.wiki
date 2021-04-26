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