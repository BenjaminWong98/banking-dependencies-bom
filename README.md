# Banking Dependencies BOM

This Maven bill of materials defines the dependency versions shared by the banking microservices. It imports the Spring Boot and Spring Cloud BOMs and manages additional libraries and internal artifacts, including `banking-models` and the opt-in `banking-common-utils` modules. Importing the BOM supplies versions; it does not add dependencies to a project.

## Managed platform

| Item | Version |
| --- | --- |
| Banking BOM | `0.0.1-SNAPSHOT` |
| Spring Boot | `4.0.5` |
| Spring Cloud | `2025.1.1` |

See [pom.xml](pom.xml) for the full dependency policy. The banking parent POM imports this BOM, so projects that inherit the parent do not need to import it again. Maven plugin versions and Java compiler settings are managed in the parent POM.

## Local development

Install this POM before building the banking parent or its consumers:

```sh
mvn install
```

For platform dependency upgrades, update the version in this POM and verify the consumers against the updated BOM. The BOM is a POM artifact; it has no application to run.
