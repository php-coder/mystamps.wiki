# How to check by CheckStyle

## How to run

    mvn checkstyle:check

In case you want to have an HTML report:

    mvn checkstyle:checkstyle

## Where to find results

Results will be printed on console. HTML report will be available at `target/site/checkstyle.html`

## Configuration

Configuration file: `src/main/config/checkstyle.xml`

Suppressions file: `src/main/config/checkstyle-suppressions.xml`

## Links

* [Maven Checkstyle Plugin](http://maven.apache.org/plugins/maven-checkstyle-plugin/)
* [Checkstyle](http://checkstyle.sourceforge.net/)