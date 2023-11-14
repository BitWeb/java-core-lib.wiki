Introducing Audit logging support. Audit logging allows to create a singular log entry about a request. Audit logging is flexible.

>CAUTION! Given feature can produce alot of data in logs, please be considerate. Consider separating these logs to separate log storage with low retention. Enable this feature for environments that really need it. 

If default logging adapter is used, logs are separated into 2 distinct logs entries. First one is an INFO level and will contain all the data except for request payload and response payload. Request payload and response body are included into second log entry, which is DEBUG level. This helps to avoid excessive data flow into the logging stream. In order to enable debug log entry, set logger "AuditLogger" to DEBUG level.

## Enabling feature

In order to enable the feature, following property should be added to `application.properties` file.

```text
ee.bitweb.core.audit.auto-configuration=true
```

Library does not include any transitive dependencies, thus in order to use this feature, following dependencies should be included:

```text
    implementation 'org.springframework.boot:spring-boot-starter-web'
```
 


Property | Default value | Description
-- | -- | --
ee.bitweb.core.audit.auto-configuration | false | Enables audit log autoconfiguration. Adds automatically filter to filter chain.
ee.bitweb.core.audit.maxLoggableResponseSize | 3072 | Maximum amount (in bytes) of response body to log. Can be helpful to reduce the amount of data logged.
ee.bitweb.core.audit.maxLoggableRequestSize | 3072 | Maximum amount (in bytes) of request payload to log.
ee.bitweb.core.audit.requestHeaders | User-Agent, Origin | List of request headers to include in audit log.
ee.bitweb.core.audit.responseHeaders |   | List of response headers to include in audit log.
ee.bitweb.core.audit.sensitiveHeaders | Authorization | List of headers, whose value is considered confidential. These headers will be obfuscated.
ee.bitweb.core.audit.mappers | forwarded, request_headers, method, url, request_body, response_body, response_status, trace_id | List of data mappers to include by default.
ee.bitweb.core.audit.blacklist | /actuator/ | List of paths to not generate audit log for. This is useful to exclude some requests to reduce noise.
ee.bitweb.core.audit.includeDuration | true | Include duration of the request in the log entry


