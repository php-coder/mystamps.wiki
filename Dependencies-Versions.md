## Build and Runtime Dependencies

| Name                | Version        | Upstream Version                                                     | Up-to-date? | Comment |
| ------------------- | -------------- | ---------------------------------------------------------------------| ----------- | ------- |
| Spring Boot         | 2.3.12.RELEASE | [3.2.0.RELEASE](https://spring.io/projects/spring-boot#support)      | X           | #1244 #1458 #1507 #1538 #1552 #1553 #1608 #1626 | 
| Spring Framework    | 5.2.25.RELEASE | [6.1.1.RELEASE](https://spring.io/projects/spring-framework#support) | X           |         |
| Spring Security     | 5.3.13.RELEASE | [6.2.0.RELEASE](https://spring.io/projects/spring-security#support)  | X           |         |
| Thymeleaf           | 3.0.11.RELEASE | [3.1.2.RELEASE](https://www.thymeleaf.org/download.html)             | X           | #1480 #1554 |
| Hibernate Validator | 6.1.7.Final    | [8.0.1.Final](https://hibernate.org/validator/releases/)             | X           | #1528 #1569 dependabot: only patch releases |
| Liquibase           | 4.25.1         | [4.25.1](https://www.liquibase.com/download)                         | V           | dependabot  |
| H2                  | 2.2.224        | [2.2.224](https://www.h2database.com/html/download.html)             | V           | dependabot   |
| Togglz              | 2.0.1.RELEASE  | [4.4.0](https://github.com/togglz/togglz)                            | X           | #1460 #1644 |
| thymeleaf-extras-togglz|2.0.1.RELEASE| [2.0.1.RELEASE](https://github.com/heneke/thymeleaf-extras-togglz)   | V           |         |
| thymeleaf-extras-springsecurity5| 3.0.4.RELEASE | [3.0.5.RELEASE](https://github.com/thymeleaf/thymeleaf-extras-springsecurity) | X |
| HikariCP            | 4.0.3          | [5.1.0](https://github.com/brettwooldridge/HikariCP)                 | X           | #1509   |
| mysql-connector-java| 5.1.49         | [8.2.0](https://dev.mysql.com/downloads/connector/j/)                | X           | #1473   |
| postgresql          | 9.4.1212.jre7  | [42.7.0](https://jdbc.postgresql.org/download/)                      | X           | #1173 why it's `jre7`?  |
| jakarta.mail        | 1.6.7          | | | |
| jakarta.validation-api| 2.0.2        | | | used indirectly |
| thumbnailator       | 0.4.20         | [0.4.20](https://github.com/coobird/thumbnailator) | | dependabot |
| commons-lang3       | 3.14.0         | [3.14.0](https://commons.apache.org/proper/commons-lang/)           | V | dependabot |
| commons-text        | 1.11.0         | [1.11.0](https://commons.apache.org/proper/commons-text/)           | V | dependabot |
| jsoup               | 1.17.1         | [1.17.1](https://jsoup.org/news/)                                   | V | dependabot |
| slf4j               | 1.7.36         | [2.0.9](https://www.slf4j.org/download.html)                        | X | |
| javax.servlet-api   | 4.0.1          | | | used indirectly |
| Lombok              | 1.18.30        | [1.18.30](https://projectlombok.org/download)                       | V | dependabot |
| Jetty               | 9.4.19.v20190610| [12.0.4](https://eclipse.dev/jetty/download.php)                   | X | consider using provided version |


## Testing Dependencies

| Name               | Version        | Upstream Version                                                           | Up-to-date? | Comment |
| ------------------ | -------------- | -------------------------------------------------------------------------- | ----------- | ------- |
| RobotFramework     | 3.2.2          | [7.0 alpha 2](https://github.com/robotframework/robotframework)            | X           | #1535 #1571 #1597 #1642 |
| robotframework-httprequestlibrary | 0.0.15 | [0.0.19](https://github.com/MarketSquare/robotframework-httprequestlibrary)| X           | #1267   |
| robotframework-seleniumlibrary | 3.141.59.26535 | [4.0.0](https://github.com/MarketSquare/robotframework-seleniumlibrary-java) | X | |
| Selenium           | 3.141.59       | [4.16.1](https://www.selenium.dev/downloads/)                              | X           | used indirectly |
| Wiremock           | 2.27.2         | [3.3.1](https://github.com/wiremock/wiremock)                              | X       | #1568 #1643 |
| HtmlUnit           | 2.46.0         | [3.9.0](https://htmlunit.sourceforge.io/)                                  | X | #1519 #1558 #1598 |
| cglib-nodep        | 2.2.2          | [3.3.0](https://github.com/cglib/cglib)                                    | X | used indirectly |
| spring-test-context-cache-limiter | boot2-v1.2 | [boot2-v1.2](https://mvnrepository.com/artifact/com.teketik/spring-test-context-cache-limiter) | V | no version for Spring Boot 3 |
| datagen            | 2.5.1          | [2.5.1](https://github.com/qala-io/datagen)                                | V | |
| assertJ            | 3.14.0         | [3.24.2](https://github.com/assertj/assertj)                               | X | |
| jUnit Jupiter      | 5.3.2          | [5.10.1](https://github.com/junit-team/junit5)                             | X | |
| jUnit              | 4.13.2         | [4.13.2](https://mvnrepository.com/artifact/junit/junit)                   | V | planned for removal |
| Groovy             | 2.0.8          | [4.0.16](https://groovy.apache.org/download.html)                          | X | planned for removal |
| Spock              | 1.0-groovy-2.0 | [2.4-M1](https://github.com/spockframework/spock)                          | X | planned for removal |


## Maven Plugins

| Name           | Version | Upstream Version | Up-to-date? | Comment |
| -------------- | ------- | -----------------| ----------- | ------- |
| Maven          | 3.6.3   | [3.9.6](https://maven.apache.org/download.cgi)                    | X | #1542 |
| JaCoCo         | 0.8.8   | [0.8.11](https://www.eclemma.org/jacoco/index.html)               | X | #1645 |
| Javadoc        | 3.4.0   | [3.6.3](https://maven.apache.org/plugins/maven-javadoc-plugin/)   | X | #1591 |
| Resources      | 3.2.0   | [3.3.1](https://maven.apache.org/plugins/maven-resources-plugin/) | X | #1592 used indirectly |
| Compiler       | 3.8.1   | [3.12.0](https://maven.apache.org/plugins/maven-compiler-plugin/) | X | #1560 used indirectly |
| Clean          | 3.0.0   | [3.3.2](https://maven.apache.org/plugins/maven-clean-plugin/)     | X | used indirectly |
| RobotFramework | 1.7.2   | | ? | #1524 |
| Wiremock       | 8.0.0   | | X | #1568 has dependency on `wiremock-jre8` |
| PMD            | 3.12.0  | [3.21.2](https://maven.apache.org/plugins/maven-pmd-plugin/)       | X | #1250 |
| Enforcer       | 3.0.0-M3| [3.4.1](https://maven.apache.org/enforcer/maven-enforcer-plugin/)  | X | #1539 |
| Dockerfile     | 1.4.6   | | X | #1191 |
| CheckStyle     | 2.17    | [3.3.1](https://maven.apache.org/plugins/maven-checkstyle-plugin/) | X | #1015 |
| SortPOM        | 2.5.0   | | X | #1174 |
| Surefire       | 2.22.0  | [3.2.3](https://maven.apache.org/surefire/maven-surefire-plugin/)  | X | #1176 |
| Frontend       | 1.7.6   | [1.15.0](https://github.com/eirslett/frontend-maven-plugin)        | X | #1179 |
| SpotBugs       | 3.1.11  | [4.8.2.0](https://spotbugs.github.io/spotbugs-maven-plugin/)       | X | #1190 |
| native2ascii   | 2.0.1   | [2.1.0](https://github.com/mojohaus/native2ascii-maven-plugin)     | X |       |
| License        | 3.0     | [4.3](https://github.com/mathieucarbou/license-maven-plugin)       | X |       |
| Minify         | 1.7.6   | [1.7.6](https://github.com/samaxes/minify-maven-plugin)            | V |       |
| War            | 3.3.1   | [3.4.0](https://maven.apache.org/plugins/maven-war-plugin/)        | X | used indirectly |
| gmavenplus     | 1.5     | | ? | planned for removal |
| CodeNarc       | 0.22-1  | | ? | planned for removal |
| javassist (for RF)| 3.21.0-GA | | ? | consider removal |


## Frontend Dependencies

| Name         | Version | Upstream Version | Up-to-date? | Comment |
| ------------ | ------- | -----------------| ----------- | ------- |
| selectize.js | 0.13.3  | [0.15.2](https://github.com/selectize/selectize.js) | X | #1587 |
| Bootstrap    | 3.4.1   | [5.3.2](https://github.com/twbs/bootstrap) | X | #1209 |
| React        | 16.8.6  | [18.2.0](https://github.com/facebook/react) | X | #1188 |
| axios        | 0.19.2  | [1.6.2](https://github.com/axios/axios) | X | #1497 |
| jQuery       | 1.9.1   | [3.7.1](https://jquery.com/download/) | X | #1211 |
| NodeJS       | 10.16.0 | [20.10.0 LTS / 21.4.0](https://nodejs.org/en) | X | #1442 |


## CI Dependencies

| Name         | Version | Upstream Version | Up-to-date? | Comment |
| ------------ | ------- | -----------------| ----------- | ------- |
| actions/cache           | 4.0.0 | [4.0.0](https://github.com/actions/cache)            | V | dependabot |
| actions/checkout        | 4.1.1 | [4.1.1](https://github.com/actions/checkout)         | V | dependabot |
| actions/setup-java      | 4.0.0 | [4.0.0](https://github.com/actions/setup-java/)      | V | dependabot |
| actions/upload-artifact | 4.1.0 | [4.1.0](https://github.com/actions/upload-artifact/) | V | dependabot |
| PMD          | 3.12.0           | [7.0.0-rc4](https://pmd.github.io/)                  | X | #1250 #1646 |
| SpotBugs     |                  | [4.8.3](https://github.com/spotbugs/spotbugs)        | X | #1258 |
| CheckStyle   |                  | [10.12.6](https://checkstyle.sourceforge.io/)        | X | #1015 |
| CodeNarc     | 0.27.0           | [3.3.0](https://github.com/CodeNarc/CodeNarc)        | X | #1187 planned for removal |
| ansible-lint | 4.3.7            | [6.22.1](https://github.com/ansible/ansible-lint)    | X | #1515 #1570 |
| bootlint     | 1.1.0            | [1.1.0](https://github.com/twbs/bootlint)            | V | will be removed with Bootstrap update |
| rflint       | 1.1              | [1.1](https://pypi.org/project/robotframework-lint/) | V | |
| shellcheck   |                  | [0.9.0](https://github.com/koalaman/shellcheck)      | ? | |
| html5validator | 0.4.2          | [0.4.2](https://github.com/svenkreiss/html5validator)| V | |
| Terraform    | 0.13.7           | [1.6.5](https://developer.hashicorp.com/terraform/install?product_intent=terraform) | X | #1613 |
| ErrorProne   | 2.3.4            | [2.23.0](https://github.com/google/error-prone)      | X | #1440 |
| Ansible      | 2.10.17          | [9.1.0](https://pypi.org/project/ansible/)           | X | #1531 |

## Server Dependencies

| Name      | Version | Upstream Version | Up-to-date? | Comment |
| --------- | ------- | -----------------| ----------- | ------- |
| Ubuntu    |   | | | |
| JDK       | 8 | | X | #1158 #1556 |
| MySQL     |   | | X | #1017 |