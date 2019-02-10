# How to check by CodeNarc

## How to run

    mvn codenarc:codenarc

## Where to find results

Results will be printed on console. HTML report will be available at `target/site/codenarc.html`.

## Notes

On TravisCI we use a strict configuration that treat warnings as violations and fail the build if they are found.

## Links

* [CodeNarc Maven Plugin](https://gleclaire.github.io/codenarc-maven-plugin/)
* [CodeNarc](http://codenarc.sourceforge.net/)
* [Suppressing A Rule From Within Source Code](http://codenarc.sourceforge.net/codenarc-configuring-rules.html#Suppressing_A_Rule_From_Within_Source_Code)
* [List of all available rules](http://codenarc.sourceforge.net/codenarc-rule-index.html)
