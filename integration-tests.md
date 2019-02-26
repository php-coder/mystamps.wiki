# How to run integration tests

## How to run

    mvn verify

## Where to find tests' results

Tests results will be printed on console.

HTML report is also available at:
- `target/failsafe-reports/index.html` (from TestNG framework)
- `target/robotframework-reports/report.html` (from Robot framework)

## Where to find tests' code

There are 2 types of the tests:

- the old ones use TestNG framework. They are located under `src/test/java` directory.
- the new ones use Robot framework. They are located under `src/test/robotframework` directory.

## Links

* [Maven Failsafe Plugin](http://maven.apache.org/surefire/maven-failsafe-plugin/)
* [TestNG](http://testng.org)
* [Robot Framework official site](http://robotframework.org/)
* [robotframework-maven-plugin](http://robotframework.org/MavenPlugin/examples/seleniumlibrary.html)
* [Selenium library for Robot Framework](https://github.com/MarkusBernhardt/robotframework-selenium2library-java)
* [The list of Selenium keywords](https://repo1.maven.org/maven2/com/github/markusbernhardt/robotframework-selenium2library-java/1.4.0.8/robotframework-selenium2library-java-1.4.0.8-libdoc.html)