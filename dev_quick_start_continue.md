# How to start working on an issue?

* create a separate branch where you will be working on the issue. This branch should be based on the `master` branch:

```console
$ git checkout -b ghXXX_meaningful_name master
```

where `XXX` is the issue number and `meaningful_name` is a very short description of the issue.

* modify files that needed to add a feature/fix the issue, create commit(s)

* after fixing an issue, [run integration tests](https://github.com/php-coder/mystamps/wiki/integration-tests) to be sure that you didn't break anything else

* push branch to the GitHub

* [create Pull Request](https://help.github.com/articles/creating-a-pull-request/) and add `Addressed to #XXX` to its description

* check the report from TravisCI and fix possible errors from different tools for static analysis

* wait for a code review

* (optional) create more commits to fix comments after code review

* (optional) [squash all the commits to one](http://gitready.com/advanced/2009/02/10/squashing-commits-with-rebase.html) (and do `git push -f`)