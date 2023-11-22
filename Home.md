Given library provides basic functionality that is required by any HTTP web service. Contains only generic functionality that is not specific to any field/subject. Heavily influenced by Spring Boot. 

## Contributors

* Erich Jagomägis
* Rain Ramm
* Merit Laidroo
* Taavi Sikk
* Enno Eller

Usage

```text
implementation group: 'ee.bitweb', name: 'spring-core', version: '3.0.0'
``` 

## Features 
## Development

```
repositories {
    mavenLocal()
    mavenCentral()
}
```

After this is done, you'll need to run gradle publishToMavenLocal in this project, to generate the jar file and add it to the local Maven Repository in your machine. Then, in the project that's using this library, you need [reimport](https://www.jetbrains.com/help/idea/work-with-gradle-projects.html#gradle_refresh_project) the Gradle project. In some cases reimport might not be needed.


> All changes made to the public API or behaviour of methods, must be documented to the corresponding version paragraph in release notes section of this document. Documentation must be done before making a pull request.

## Versioning 

[Semver](https://semver.org/) standard is used for versioning.

major.minor.patch

* Major - Backwards incompatible public API change
* Minor - New features added to public API, all changes are backwards compatible within current Major version
* Patch - Bug fixes. No features added to public API

**SNAPSHOT - Indicates version in progress. DO NOT use snapshot versions for production or staging**