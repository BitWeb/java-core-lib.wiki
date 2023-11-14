This will configure JSON message converter for both serialization and deserialization. If Trace ID propagation is enabled, Trace ID propagation will be also auto-configured for AMQP messages. By default error handling is configured to drop messages if listener throws an exception. Recommended way to avoid data loss is to configure Dead Letter Exchange.

# Enabling feature

In order to enable the feature, following property should be added to `application.properties` file

```text
ee.bitweb.core.amqp.auto-configuration=true
```


