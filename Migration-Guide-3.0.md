## CDI

### Interceptor annotations on private methods

Adding a CDI interceptor annotation such as `@Transactional` to a private method was never supported, and used to result in a warning in logs because the annotation is ignored.

When such an annotation is ignored, Quarkus will now trigger a build failure instead:

```
javax.enterprise.inject.spi.DeploymentException: @Transactional will have no effect on method com.acme.MyBean.myMethod() because the method is private. [...]
```

Ideally you should remove such annotations since they are ignored, but if that's not possible, set the configuration property `quarkus.arc.fail-on-intercepted-private-method` to `false` to revert to the previous behavior (warnings in logs).

## RESTEasy Reactive

* Class `org.jboss.resteasy.reactive.server.core.multipart.MultipartFormDataOutput` has been moved to `org.jboss.resteasy.reactive.server.multipart.MultipartFormDataOutput`
* Class `org.jboss.resteasy.reactive.server.core.multipart.PartItem` has been moved to ` org.jboss.resteasy.reactive.server.multipart.PartItem`

### REST Client

The REST Client no longer uses the server specific MessageBodyReader and MessageBodyWriter classes associated with Jackson (which used to be the case, but was unintentional). 
The result is that applications that use both `quarkus-resteasy-reactive-jackson` and `quarkus-rest-client-reactive` now have to include `quarkus-rest-client-reactive-jackson`

## JPA / Hibernate ORM

### Using `persistence.xml` files and `quarkus.hibernate-orm.*` configuration properties in the same application will fail

When configuring the Hibernate ORM extension through both a `persistence.xml` file and `quarkus.hibernate-orm.*` properties in `application.properties`, Quarkus used to ignore `quarkus.hibernate-orm.*` properties, even though documentation stated the application would fail to start.
  
Quarkus will now fail as expected when it can detect such situations.
  
You can still chose between `persistence.xml` and `quarkus.hibernate-orm.*` properties:

* To ignore `persistence.xml` files, set the configuration property `quarkus.hibernate-orm.persistence-xml.ignore` to `true`.
* To use `persistence.xml files`, remove all `quarkus.hibernate-orm.*` properties from `application.properties`.

### Configuration property `quarkus.hibernate-orm.globally-quoted-identifiers` is deprecated

Use [`quarkus.hibernate-orm.quote-identifiers.strategy = all`](https://quarkus.io/version/main/guides/hibernate-orm#quarkus-hibernate-orm_quarkus.hibernate-orm.quote-identifiers.strategy) instead. 

## Kubernetes/OpenShift

### Removed deprecated properties

| Deprecated Property | Property to use |
|----------|:-------------:|------:|
| quarkus.kubernetes.expose | quarkus.kubernetes.ingress.expose |
| quarkus.openshift.expose | quarkus.openshift.route.expose |
| quarkus.kubernetes.host | quarkus.kubernetes.ingress.host |
| quarkus.openshift.host | quarkus.openshift.route.host |
| quarkus.kubernetes.group | quarkus.kubernetes.part-of |
| quarkus.openshift.group | quarkus.openshift.part-of |

Plus, properties without the `quarkus.` prefix will now be ignored. For example, before this version, we could add the property `kubernetes.name` and this property was mapped to `quarkus.kubernetes.name`. After this version, we're not going to do this any longer to avoid issues like https://github.com/quarkusio/quarkus/issues/30850.

### The HTTPS container port is added to generated Pod resources

* Before, the generated container and service resources were only mapping the HTTP port of the Quarkus application. Now, the HTTPS port is also being mapped unless SSL is explicitly disabled using the property `quarkus.http.insecure-requests=disabled`. 
* New property to select the port name to be used by the generated Ingress resource: `quarkus.kubernetes.ingress.target-port=https` (by default, its value is `http`).

## `SameSite` is `Lax` by default for OIDC session cookie

In the `2.16.0` and `2.16.1` releases, in OIDC `web-app` applications, OIDC session cookie had a `SameSite` attribute set to `Strict` by default. However `SameSite=Strict` introduced unpredictability in the way the session cookie can be handled by different browsers.
Therefore starting from `3.0`, the session cookie will again have a `SameSite=Lax` attribute set by default.

If you do have a `2.16.0` or `2.16.1` based application working with the session cookie having `SameSite=Strict` attribute, then please add the following configuration: `quarkus.oidc.authentication.cookie-same-site=strict`