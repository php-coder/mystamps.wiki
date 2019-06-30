# How to check by PMD/CPD

## How to run

    ./mvnw pmd:check
    ./mvnw pmd:cpd-check

## Where to find results

Results will be printed on console.

## Configuration

Configuration file: `src/main/config/pmd.xml`

## Notes

At this moment, CPD isn't being run on TravisCI (see [#55](https://github.com/php-coder/mystamps/issues/585)).

## Links

* [Maven PMD Plugin](http://maven.apache.org/plugins/maven-pmd-plugin/)
* [PMD](http://pmd.sourceforge.net)