Given library provides basic functionality that is required by any HTTP web service. Contains only generic functionality that is not specific to any field/subject. Heavily influenced by Spring Boot. 

## Contributors

* Erich Jagomägis
* Rain Ramm
* Merit Laidroo
* Taavi Sikk
* Enno Eller
* Priit Pärkson
* Silver Ohlo

## Compatibility

* Compatible with Spring Boot 3
* Java 17 and Java 21

## Usage

```text
// https://mvnrepository.com/artifact/ee.bitweb/spring-core
implementation group: 'ee.bitweb', name: 'spring-core', version: '4.0.0'

``` 

**Review available versions in [Maven Central](https://mvnrepository.com/artifact/ee.bitweb/spring-core).**

If you want to use auto configured components, make sure to add base package to scan:

```text
@SpringBootApplication(scanBasePackages = {"ee.bitweb.core.*", "com.example.*"})
```

## Features 

* [Actuator security](https://github.com/BitWeb/java-core-lib/wiki/Actuator-security)
* [Amqp support](https://github.com/BitWeb/java-core-lib/wiki/AMQP-Support)
* [Audit log](https://github.com/BitWeb/java-core-lib/wiki/Audit-log)
* [Controller Advisor](https://github.com/BitWeb/java-core-lib/wiki/Controller-advisor)
* [CORS autoconfiguration](https://github.com/BitWeb/java-core-lib/wiki/CORS-autoconfiguration)
* [ObjectMapper autoconfiguration](https://github.com/BitWeb/java-core-lib/wiki/Object-mapper-autoconfiguration)
* [Retrofit autoconfiguration](https://github.com/BitWeb/java-core-lib/wiki/Retrofit)
* [Scheduled job](https://github.com/BitWeb/java-core-lib/wiki/Scheduled-job)
* [Trace Id](https://github.com/BitWeb/java-core-lib/wiki/Trace-Id)

## Development

```
repositories {
    mavenLocal()
    mavenCentral()
}
```

After this is done, you'll need to run gradle `publishToMavenLocal` in this project, to generate the jar file and add it to the local Maven Repository in your machine. Then, in the project that's using this library, you need [reimport](https://www.jetbrains.com/help/idea/work-with-gradle-projects.html#gradle_refresh_project) the Gradle project. In some cases reimport might not be needed.


> All changes made to the public API or behaviour of methods, must be documented to the corresponding version paragraph in release notes section of this document. Documentation must be done before making a pull request.

## Versioning 

[Semver](https://semver.org/) standard is used for versioning.

major.minor.patch

* Major - Backwards incompatible public API change
* Minor - New features added to public API, all changes are backwards compatible within current Major version
* Patch - Bug fixes. No features added to public API

**SNAPSHOT - Indicates version in progress. DO NOT use snapshot versions for production or staging**