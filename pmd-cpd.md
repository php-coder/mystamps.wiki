# How to check by PMD/CPD

## How to run

    mvn pmd:check
    mvn pmd:cpd-check

## Where to find results

Results will be printed on console.

## Configuration

Configuration file: `src/main/config/pmd.xml`

## Notes

CPD isn't being run on TravisCI.

## Links

* [Maven PMD Plugin](http://maven.apache.org/plugins/maven-pmd-plugin/)
* [PMD](http://pmd.sourceforge.net)