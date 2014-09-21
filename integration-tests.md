# How to run integration tests

## How to run

    mvn verify

## Where to find tests' results

Tests' results will be printed on console. HTML report also available at `target/failsafe-reports/index.html`.

## Where to find tests' code

Tests use TestNG framework and located under `src/test/java` directory.

## Links

* [Maven Failsafe Plugin](http://maven.apache.org/surefire/maven-failsafe-plugin/)
* [TestNG](http://testng.org)