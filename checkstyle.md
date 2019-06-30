# How to check by CheckStyle

## How to run

    ./mvnw checkstyle:check

In case you want to have an HTML report:

    ./mvnw checkstyle:checkstyle

## Where to find results

Results will be printed on console. HTML report will be available at `target/site/checkstyle.html`

## Configuration

Configuration file: `src/main/config/checkstyle.xml`

Suppressions file: `src/main/config/checkstyle-suppressions.xml`

## Notes

On TravisCI we use a strict configuration that treat warnings as violations and fail the build if they are found.

## Links

* [Maven Checkstyle Plugin](http://maven.apache.org/plugins/maven-checkstyle-plugin/)
* [Checkstyle](http://checkstyle.sourceforge.net/)