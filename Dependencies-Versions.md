## Build and Runtime Dependencies

| Name                | Version        | Upstream Version                                                     | Up-to-date? | Comment |
| ------------------- | -------------- | -------------------------------------------------------------------- | ----------- | ------- |
| Spring Boot         | 2.3.12.RELEASE | [3.4.0.RELEASE](https://spring.io/projects/spring-boot#support)      | X | #1244 #1458 #1507 #1538 #1552 #1553 #1608 #1626 #1665 #1697 | 
| Spring Framework    | 5.2.25.RELEASE | [6.1.1.RELEASE](https://spring.io/projects/spring-framework#support) | X |         |
| Spring Security     | 5.3.13.RELEASE | [6.2.0.RELEASE](https://spring.io/projects/spring-security#support)  | X |         |
| Thymeleaf           | 3.0.11.RELEASE | [3.1.2.RELEASE](https://www.thymeleaf.org/download.html)             | X | #1480 #1554 |
| Hibernate Validator | 6.1.7.Final    | [8.0.1.Final](https://hibernate.org/validator/releases/)             | X | #1528 #1569 dependabot: only patch releases |
| Liquibase           | 4.31.1         | [4.31.1](https://www.liquibase.com/download)                         | V | dependabot |
| H2                  | 2.2.224        | [2.2.232](https://www.h2database.com/html/download.html)             | X | dependabot #1710 requires JDK 11 |
| Togglz              | 2.0.1.RELEASE  | [4.4.0](https://github.com/togglz/togglz/releases)                   | X | #1460 #1644 |
| thymeleaf-extras-togglz|2.0.1.RELEASE| [2.0.1.RELEASE](https://github.com/heneke/thymeleaf-extras-togglz)   | V |         |
| thymeleaf-extras-springsecurity5| 3.0.4.RELEASE | [3.0.5.RELEASE](https://github.com/thymeleaf/thymeleaf-extras-springsecurity) | X |
| HikariCP            | 4.0.3          | [6.2.1](https://github.com/brettwooldridge/HikariCP/releases)        | X | #1509 requires JDK11 |
| mysql-connector-java| 5.1.49         | [8.2.0](https://dev.mysql.com/downloads/connector/j/)                | X | #1473   |
| postgresql          | 9.4.1212.jre7  | [42.7.0](https://jdbc.postgresql.org/download/)                      | X | #1173 why it's `jre7`?  |
| jakarta.mail        | 1.6.7          | | | |
| jakarta.validation-api| 2.0.2        | | | used indirectly |
| thumbnailator       | 0.4.20         | [0.4.20](https://github.com/coobird/thumbnailator/releases)         | V | dependabot |
| commons-lang3       | 3.17.0         | [3.17.0](https://commons.apache.org/proper/commons-lang/)           | V | dependabot |
| commons-text        | 1.12.0         | [1.12.0](https://commons.apache.org/proper/commons-text/)           | V | dependabot |
| jsoup               | 1.18.3         | [1.18.3](https://jsoup.org/news/)                                   | V | dependabot |
| slf4j               | 1.7.36         | [2.0.16](https://www.slf4j.org/download.html)                       | X | |
| javax.servlet-api   | 4.0.1          | | | used indirectly |
| Lombok              | 1.18.36        | [1.18.36](https://projectlombok.org/download)                       | V | dependabot |
| Jetty               | 9.4.19.v20190610| [12.0.4](https://eclipse.dev/jetty/download.php)                   | X | consider using provided version |


## Testing Dependencies

| Name               | Version        | Upstream Version                                                           | Up-to-date? | Comment |
| ------------------ | -------------- | -------------------------------------------------------------------------- | ----------- | ------- |
| RobotFramework     | 3.2.2          | [7.0 alpha 2](https://github.com/robotframework/robotframework/releases)   | X | #1535 #1571 #1597 #1642 |
| robotframework-httprequestlibrary | 0.0.15 | [0.0.19](https://github.com/MarketSquare/robotframework-httprequestlibrary/releases) | X           | #1267   |
| robotframework-seleniumlibrary | 3.141.59.26535 | [4.0.0](https://github.com/MarketSquare/robotframework-seleniumlibrary-java/releases) | X | |
| Selenium           | 3.141.59       | [4.16.1](https://www.selenium.dev/downloads/)                              | X | used indirectly |
| Wiremock           | 2.35.1         | [3.3.1](https://github.com/wiremock/wiremock/releases)                     | X | #1643 |
| HtmlUnit           | 2.70.0         | [3.9.0](https://htmlunit.sourceforge.io/)                                  | X | #1558 #1598 |
| cglib-nodep        | 2.2.2          | [3.3.0](https://github.com/cglib/cglib/releases)                           | X | used indirectly |
| spring-test-context-cache-limiter | boot2-v1.2 | [boot2-v1.2](https://mvnrepository.com/artifact/com.teketik/spring-test-context-cache-limiter) | V | no version for Spring Boot 3 |
| datagen            | 2.5.1          | [2.5.1](https://github.com/qala-io/datagen/releases)                       | V | planned for removal |
| assertJ            | 3.14.0         | [3.24.2](https://github.com/assertj/assertj/releases)                      | X | |
| jUnit Jupiter      | 5.3.2          | [5.10.1](https://github.com/junit-team/junit5/releases)                    | X | |
| jUnit              | 4.13.2         | [4.13.2](https://mvnrepository.com/artifact/junit/junit)                   | V | planned for removal |
| Groovy             | 2.0.8          | [4.0.16](https://groovy.apache.org/download.html)                          | X | planned for removal |
| Spock              | 1.0-groovy-2.0 | [2.4-M1](https://github.com/spockframework/spock/releases)                 | X | planned for removal |


## Maven Plugins

| Name           | Version | Upstream Version | Up-to-date? | Comment |
| -------------- | ------- | -----------------| ----------- | ------- |
| Maven          | 3.6.3   | [3.9.9](https://github.com/apache/maven/releases)                    | X | #1542 |
| Maven Wrapper  | 0.5.5   | ? | ? | |
| Resources      | 3.2.0   | [3.3.1](https://maven.apache.org/plugins/maven-resources-plugin/) | X | #1592 used indirectly |
| Compiler       | 3.14.0  | [3.14.0](https://maven.apache.org/plugins/maven-compiler-plugin/) | V | dependabot |
| Clean          | 3.0.0   | [3.3.2](https://maven.apache.org/plugins/maven-clean-plugin/)     | X | used indirectly |
| RobotFramework | 1.7.2   | | X | #1524 #1535 #1571 #1597 #1642 |
| Wiremock       | 8.0.0   | [8.0.0](https://github.com/ipastusi/wiremock-maven-plugin/releases) | X | #1643 has dependency on `wiremock-jre8`; 8.0.0 requires JDK11 |
| Enforcer       | 3.0.0-M3| [3.5.0](https://github.com/apache/maven-enforcer/releases) | X | #1539 |
| Dockerfile     | 1.4.6   | | X | #1191 |
| Surefire       | 2.22.0  | [3.5.2](https://github.com/apache/maven-surefire/releases) | X | #1176 |
| Frontend       | 1.7.6   | [1.15.0](https://github.com/eirslett/frontend-maven-plugin/releases) | X | #1179 |
| native2ascii   | 2.0.1   | [2.1.0](https://github.com/mojohaus/native2ascii-maven-plugin/releases) | X | planned for removal afterm JDK9 update |
| License        | 3.0     | [4.3](https://github.com/mathieucarbou/license-maven-plugin/releases) | X |       |
| Minify         | 1.7.6   | [1.7.6](https://github.com/samaxes/minify-maven-plugin/releases) | V |       |
| War            | 3.3.1   | [3.4.0](https://maven.apache.org/plugins/maven-war-plugin/)      | X | used indirectly |
| gmavenplus     | 1.5     | | ? | planned for removal |
| javassist (for RF)| 3.21.0-GA | | ? | consider removal |


## Frontend Dependencies

| Name         | Version | Upstream Version | Up-to-date? | Comment |
| ------------ | ------- | -----------------| ----------- | ------- |
| selectize.js | 0.13.3  | [0.15.2](https://github.com/selectize/selectize.js/releases) | X | #1587 |
| Bootstrap    | 3.4.1   | [5.3.3](https://github.com/twbs/bootstrap/releases) | X | #1209 #1667 |
| React        | 16.8.6  | [18.2.0](https://github.com/facebook/react/releases) | X | #1188 planned for removal |
| axios        | 0.19.2  | [1.6.2](https://github.com/axios/axios/releases) | X | #1497 planned for removal |
| jQuery       | 1.9.1   | [3.7.1](https://jquery.com/download/) | X | #1211 planned for removal |
| NodeJS       | 10.16.0 | [20.10.0 LTS / 21.4.0](https://nodejs.org/en) | X | #1442 planned for removal |


## CI Dependencies

| Name                    | Version | Upstream Version | Up-to-date? | Comment |
| ----------------------- | ------- | -----------------| ----------- | ------- |
| actions/cache           | 4.2.1   | [4.2.1](https://github.com/actions/cache/releases)           | V | dependabot |
| actions/checkout        | 4.2.2   | [4.2.2](https://github.com/actions/checkout/releases)        | V | dependabot |
| actions/setup-java      | 4.7.0   | [4.7.0](https://github.com/actions/setup-java/releases)      | V | dependabot |
| actions/upload-artifact | 4.4.3   | [4.4.3](https://github.com/actions/upload-artifact/releases) | V | dependabot |
| jdx/mise-action         | 2.1.11  | [2.1.11](https://github.com/jdx/mise-action/releases) | V | dependabot |
| mise                    | 2025.4.1| [2025.4.0](https://github.com/jdx/mise/releases) | V | UPDATES MANUALLY |
| Terraform               | 1.11.4  | [1.11.3](https://developer.hashicorp.com/terraform/install?product_intent=terraform) | V | UPDATES MANUALLY |
| digitalocean/digitalocean |2.49.0 | [2.49.0](https://github.com/digitalocean/terraform-provider-digitalocean/releases) | V | dependabot |
| vexxhost/uptimerobot    | 0.8.2   | [0.8.2](https://github.com/vexxhost/terraform-provider-uptimerobot/releases) | V | dependabot |
| wgebis/mailgun          | 0.7.7   | [0.7.7](https://github.com/wgebis/terraform-provider-mailgun/releases)    | V | dependabot |
| Ansible                 | 3.4.0   | [11.0.0](https://pypi.org/project/ansible/)                               | X | #1737 |
| community.general       | 1.3.6   | [10.0.1](https://galaxy.ansible.com/ui/repo/published/community/general/) | X | require Ansible >= 2.15.0 |
| ansible.posix           | 1.1.1   | [1.6.2](https://galaxy.ansible.com/ui/repo/published/ansible/posix/) | X | require Ansible >= 2.15.0 |
| pdd                     | 0.24.0  | [0.24.0](https://github.com/cqfn/pdd/releases) | V | |

## Server Dependencies

| Name      | Version                 | Upstream Version | Up-to-date? | Comment     |
| --------- | ----------------------- | -----------------| ----------- | ----------- |
| Ubuntu    | 16.04.7 LTS             | [24.04.1 LTS](https://wiki.ubuntu.com/Releases) | X | #1657 |
| JDK       | 8u151-1+webupd8+0       | [21 LTS](https://www.oracle.com/java/technologies/java-se-support-roadmap.html) | X | #1158 #1556 |
| MySQL     | 5.7.27-0ubuntu0.16.04.1 | [8.4 LTS](https://endoflife.date/mysql) | X | #1017 |
| nginx     | 1.20.1-1~xenial         | [1.27.3](https://endoflife.date/nginx) | X | |
