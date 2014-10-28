# Description of project's dependencies

## For web-application

| groupId                            | artifactId                           | Description |
| ---------------------------------- | ------------------------------------ | ----------- |
| `org.mortbay.jetty`                | `servlet-api`                        |  |
| `javax.inject`                     | `javax.inject`                       |  |
| `javax.mail`                       | `javax.mail-api`                     |  |
| `javax.validation`                 | `validation-api`                     |  |
| `org.hibernate.javax.persistence`  | `hibernate-jpa-2.1-api`              |  |
| `org.springframework`              | `spring-webmvc`                      |  |
| `org.springframework`              | `spring-orm`                         |  |
| `org.springframework`              | `spring-tx`                          |  |
| `org.springframework`              | `spring-context-support`             |  |
| `org.springframework.data`         | `spring-data-jpa`                    |  |
| `org.springframework.security`     | `spring-security-web`                |  |
| `org.springframework.security`     | `spring-security-config`             |  |
| `org.hibernate`                    | `hibernate-core`                     |  |
| `org.hibernate`                    | `hibernate-entitymanager`            |  |
| `org.apache.commons`               | `commons-lang3`                      |  |
| `commons-beanutils`                | `commons-beanutils`                  |  |
| `commons-io`                       | `commons-io`                         |  |
| `commons-collections`              | `commons-collections`                |  |
| `org.thymeleaf`                    | `thymeleaf-spring4`                  |  |
| `org.thymeleaf.extras`             | `thymeleaf-extras-springsecurity3`   |  |
| `com.github.heneke.thymeleaf`      | `thymeleaf-extras-togglz`            |  |
| `org.liquibase`                    | `liquibase-core`                     |  |
| `com.mattbertolini`                | `liquibase-slf4j`                    |  |
| `org.togglz`                       | `togglz-core`                        |  |
| `org.togglz`                       | `togglz-spring`                      |  |
| `org.togglz`                       | `togglz-spring-security`             |  |
| `org.togglz`                       | `togglz-slf4j`                       |  |
| `org.togglz`                       | `togglz-console`                     |  |
| `org.webjars`                      | `bootstrap`                          |  |
| `org.webjars`                      | `jquery`                             |  |
| `org.projectlombok`                | `lombok`                             |  |
| `cglib`                            | `cglib-nodep`                        |  |
| `org.springframework`              | `spring-test`                        |  |
| `com.sun.mail`                     | `javax.mail`                         |  |
| `xml-apis`                         | `xml-apis`                           |  |
| `org.hibernate`                    | `hibernate-validator`                |  |
| `org.hibernate`                    | `hibernate-validator-annotation-processor` | [Hibernate Validator Annotation Processor](http://docs.jboss.org/hibernate/validator/5.1/reference/en-US/html_single/#validator-annotation-processor) used only during compilation for checking correctness of placement of validation annotations |
| `org.slf4j`                        | `slf4j-api`                          |  |
| `org.slf4j`                        | `jcl-over-slf4j`                     |  |
| `org.slf4j`                        | `slf4j-log4j12`                      |  |
| `commons-dbcp`                     | `commons-dbcp`                       |  |
| `mysql`                            | `mysql-connector-java`               |  |
| `org.springframework`              | `spring-jdbc`                        |  |
| `com.h2database`                   | `h2`                                 |  |

## For unit tests

| groupId                            | artifactId                           | Description |
| ---------------------------------- | ------------------------------------ | ----------- |
| `org.spockframework`               | `spock-core`                         |  |
| `org.togglz`                       | `togglz-testing`                     |  |

## For integration tests

| groupId                            | artifactId                           | Description |
| ---------------------------------- | ------------------------------------ | ----------- |
| `org.testng`                       | `testng`                             |  |
| `org.easytesting`                  | `fest-assert-core`                   |  |
| `org.seleniumhq.selenium`          | `selenium-java`                      |  |
| `org.subethamail`                  | `subethasmtp`                        |  |
