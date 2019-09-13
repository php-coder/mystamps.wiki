# How to run integration tests

## How to run

    ./mvnw verify

## Where to find tests results

Tests results will be printed on console.

HTML report is also available at `target/robotframework-reports/report.html`

## Where to find tests

Tests are written on Robot Framework. They are located under `src/test/robotframework` directory.

## Links

* [Maven Failsafe Plugin](http://maven.apache.org/surefire/maven-failsafe-plugin/)
* [Robot Framework official site](http://robotframework.org/)
* [robotframework-maven-plugin](http://robotframework.org/MavenPlugin/examples/seleniumlibrary.html)
* [Selenium library for Robot Framework](https://github.com/Hi-Fi/robotframework-seleniumlibrary-java) ([the list of keywords](http://central.maven.org/maven2/com/github/hi-fi/robotframework-seleniumlibrary/3.141.59.2653/robotframework-seleniumlibrary-3.141.59.2653.html))
* [HTTP Request library for Robot Framework](https://github.com/Hi-Fi/robotframework-httprequestlibrary) ([the list of keywords](http://central.maven.org/maven2/com/github/hi-fi/robotframework-httprequestlibrary/0.0.15/robotframework-httprequestlibrary-0.0.15.html))