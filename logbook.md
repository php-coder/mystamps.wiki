TODO: add 8ec711fcf1fc2918262bbfa821d56ccaa9767b65 (emulating `<fmt:formatNumber>`)

TODO: add 3708eac0c7f8554b0b26005567d22e5128cbc937 (non-minified selectize.js)

TODO: add https://github.com/php-coder/mystamps/issues/246 (bootstrap-languages)

TODO: mention truncated logs

TODO: mention transition to trusty and broken MySQL

TODO: CSP and unsafe-inline

TODO: CSP and unsafe-eval

TODO: mention about dependency between mocks and /image/1

TODO: https://github.com/yegor256/0pdd/issues/206 and eaa432546975f44e23b09c21f9740161fb90092d

***

29.11.2019

After update of **html5validator** to 0.3.2 the regression has been identified: the `--ignore-re` has stopped to work.

Issue: https://github.com/php-coder/mystamps/issues/1156

Issue: https://github.com/svenkreiss/html5validator/issues/64

Commits: [9a0d695cc](https://github.com/php-coder/mystamps/commit/9a0d695ccac1deeba0c4280779bbac11ebf3ac4d)

TODO: update to a newer version when this issue will be solved by the upstream.

***

19.04.2019

During upgrade of **H2** to a newer version, one of the Liquibase migrations [has started to fail](https://travis-ci.org/php-coder/mystamps/jobs/522277579) because of precondition hasn't been met. It seems like a bug in H2 1.4.198 and 1.4.199 I've rolled back to the working version (1.4.197) and submitted the issue to upstream.

Issue: https://github.com/h2database/h2database/issues/1874

Commits: [f087be359](https://github.com/php-coder/mystamps/commit/f087be3596f32d06e1007f1a20d5e20aa4e09b99), [f6c7deca9](https://github.com/php-coder/mystamps/commit/f6c7deca90f12b491dcc20fdd50e8d9e0377b98a)

UPDATE(22.04.2019): after investigation it has been found that it was caused by the SQL query with undefined behavior (that has been changed in the latest H2 versions). I've fixed the query in [cdeec7fb4](https://github.com/php-coder/mystamps/commit/cdeec7fb4396e674a55dc57ac117cf825e7e2b5b)

***

28.02.2019

During upgrade of **htmlunit** to a newer version, some tests have started to fail because uploaded image (`test.png`) now has an incorrect application/octet-stream content type. It happens because all emulated browsers don't support this image type. I've applied a workaround by renaming a file to `test.jpg` because JPEG format isn't affected by this bug.

Bug: https://github.com/HtmlUnit/htmlunit/issues/18

TODO: add commit with workaround (when it will be merged to master)

TODO: revert workaround when bug will be fixed

***

16.01.2019

I tried to use **errorprone-slf4j** plugin but it fails with an error and without any clue on what is wrong. I've reported a bug.

Issue: https://github.com/KengoTODA/errorprone-slf4j/issues/22

TODO: start using this plugin when it will be possible to use it

***

16.01.2019

One more tool for static analysis has been added: **errorprone**. I've disabled `MissingOverride` check because we use `@Getter` from Lombok that doesn't add `@Override` annotation by default. I think that placing a more complex annotation on every required field doesn't worth the effort. I've also disabled `ParameterName` check to workaround an existing bug in the current version.

Commits: [6aeba7da9](https://github.com/php-coder/mystamps/commit/6aeba7da9aaf50298ec42b3259274048f452d4bf), [8a5542eb4](https://github.com/php-coder/mystamps/commit/8a5542eb48e0da67837ccbf4d4d318bee4a7f4ff)

Issue: https://github.com/google/error-prone/issues/780

UPDATE(25.05.2019): `ParameterName` check has been enabled again after update to 2.3.3 version

***

12.01.2019

A newer version of 0pdd brought a new version of **pdd** that has a backward incompatible change: it has started to treat simple TODO comments as pdd instructions. Because we have many of them across the project and none of them are intented to satisfy pdd requirements, the latter started to fail a build. I've replaced TODO work in comments by FIXME to make it work again.

Yet another regression has been identified: pdd started to complain on XML attribute like `value="TODO|XXX|NOPMD"`. I've filled a bug about that.

Issue: https://github.com/yegor256/0pdd/issues/260

Issue: https://github.com/yegor256/pdd/issues/117

TODO: revert a9ebbc44d (and probably ef7b41ee4)

TODO: revert ff2556312 when pdd #117 will be fixed

Commits: [ef7b41ee4](https://github.com/php-coder/mystamps/commit/ef7b41ee44b225de0a5a0c610b7f693fb3650e41), [ff2556312](https://github.com/php-coder/mystamps/commit/ff255631214be2581b2cf1533bda2e68644e5e9c), [a9ebbc44d](https://github.com/php-coder/mystamps/commit/a9ebbc44d462f88f82815ab807eb5b6ce681fbb0)

***

23.12.2018

"Show similar series" feature has been added with the following notes:
- there is no limit for number of series that will be displayed. I thought about limiting of 3 but decided to leave it as-is for now
- the order of series isn't defined. In my initial idea, I thought about showing just 3 series in a random order but it's hard to do in a database-agnostic way

Commits: [054f826ef](https://github.com/php-coder/mystamps/commit/054f826ef6706f82b4a7c04d73715d161d0c1a28)

***

14.10.2018

Because our existing infrastructure lives in Moscow time and data is stored in this format, I've configured **Docker container** to use `Europe/Moscow` timezone instead of UTC that was used by default.

TODO: use UTC timezone again once [#76](https://github.com/php-coder/mystamps/issues/76) will be solved.

Commits: [8c4e9db272](https://github.com/php-coder/mystamps/commit/8c4e9db272b103818d74c94a68ba95d1b082d3a4)

***

06.10.2018

During migration to Selenium3, I faced the following error:

> java.lang.NoSuchMethodError: org.apache.commons.io.IOUtils.toString(Ljava/io/InputStream;Ljava/nio/charset/Charset;)Ljava/lang/String;

It has happened because of a conflict between dependencies: a newer `htmlunit` uses a method from `commons-io` that was introduced in version 2.3. At the same time, **robotframework-maven-plugin** depends on `plexus-io:2.7` that pulls `commons-io:2.2` Because the old version of the library was in a classpath, the tests were failing with that error. In order to fix this, I made a fork of robotframework-maven-plugin, that has updated version of `plexus-io` (and `commons-io` as a consequence). Until my pull request isn't merged, we will use a forked version of the plugin.

TODO: switch back to original version of robotframework-maven-plugin

Pull Request: https://github.com/robotframework/MavenPlugin/pull/47

Commits: [TODO](https://github.com/php-coder/mystamps/commit/TODO)

***

06.10.2018

During integration of the **dockerfile-maven-plugin**, I faced up a limitation that I can't have Dockerfile in a separate directory. I wanted to continue to use `docker` directory but the plugin wants to have it in the root directory or at least in the same directory as a WAR file. There is a related pull request that adds support for a separate directory but it's not merged yet. Until it's merged, we will use a workaround: `mvn package` now also copies `docker/Dockerfile` into `target` and that directory is being used as a docker context.

TODO: remove this workaround

Pull Request: https://github.com/spotify/dockerfile-maven/pull/89

Commits: [c09aa64814](https://github.com/php-coder/mystamps/commit/c09aa648142e4582bca0b160cb80988b078679f9)

***

29.09.2018

After upgrade of **mysql-connector-java** to 5.1.47, the bug that [causes NullPointerException](https://travis-ci.org/php-coder/mystamps/jobs/435000067) was revealed. I had to revert version upgrade back to 5.1.46 version.

TODO: update mysql-connector-java when this bug will be fixed

Issue: https://bugs.mysql.com/bug.php?id=92089

Commits: [3cb0dac9f](https://github.com/php-coder/mystamps/commit/3cb0dac9fb62bbc12331b7ea1378f3b56746714d)
***

30.12.2017

Because **Travis CI** has **MySQL** version 5.6.43, we couldn't have an unique index on a column that has a length that exceeds 767 bytes. Our production server is running on 5.7.20 that doesn't have such limitation. In order to be able to run migrations on all the environments, I set type of the `series_import_requests.url` column to `VARCHAR(767)` (instead of `VARCHAR(768)` or `VARCHAR(1024)` as I wanted before).

Commits: [33dd90250](https://github.com/php-coder/mystamps/commit/33dd902500501d3fdc3a744229ad921982adbc01)

***

14.12.2017

0pdd complained on `@todo` marker inside a comment in the `checkstyle.xml` file. I filled an issue and got an advice to replace it by `&#x40;todo`. I applied this workaround.

Commit: [c6899e756](https://github.com/php-coder/mystamps/commit/c6899e756af5dcbf37472a78fa43d3a0ec88d4fc)

Issue: https://github.com/yegor256/0pdd/issues/168

***

22.09.2017

After enabling Content Security Policy, I've started to get errors from a browser on the **H2** web console about using `style` attribute. I added workaround for them by using hash-sums and also submitted an issue to the upstream.

Commits: [bd7216d29](https://github.com/php-coder/mystamps/commit/bd7216d297eb71fe543fb8b454169bcbe98c46bd)

Issue: https://github.com/h2database/h2database/issues/612

***

21.09.2017

After enabling Content Security Policy, I've started to get errors from a browser on the **Togglz** web console about using `style` attribute. I added workaround for them by using hash-sums and also submitted an issue to the upstream.

Commits: [d9b322ecf](https://github.com/php-coder/mystamps/commit/d9b322ecf4e6003cf7a337969f39176bec9510b8)

Issue: https://github.com/togglz/togglz/issues/248

UPDATE(15.12.2017): one of the `style` attributes gone after I updated Togglz to 2.5.0 version in the commit [47a2dffd0](https://github.com/php-coder/mystamps/commit/47a2dffd0823b08dce85610c9f96aafa192ed694)

UPDATE(19.08.2018): the last `style` attribute was removed in Togglz 2.6.0 version in the commit [9c896a6d1](https://github.com/php-coder/mystamps/commit/9c896a6d1aef6d679a8eeb8c8df8f8f1d7c54977)

***

07.09.2017

**TravisCI** [environment has been changed](https://docs.travis-ci.com/user/build-environment-updates/2017-09-06/#Added) and now it contains `_JAVA_OPTIONS="-Xmx2048m -Xms512m"` variable. This innocent change breaks our build because **html5validator** shows warning about that variable. I added a workaround for that and reported to the upstream.

Commits: [69cb4df5d](https://github.com/php-coder/mystamps/commit/69cb4df5db80291ee2680750864daebe501d4b5c)

Issues: https://github.com/php-coder/mystamps/issues/634

Issue: https://github.com/svenkreiss/html5validator/issues/34

UPDATE(14.01.2018): workaround has been removed in the commit [242d5ed37](https://github.com/php-coder/mystamps/commit/242d5ed3790e33fffc4c715c1ff7d5aaf82f17b6) as this warning were fixed by upstream in the 0.2.8 version.

***

26.08.2017

**CodeNarc** produces `SpaceAfterComma` false positive. I've reported about it to the upstream.

TODO: remove these suppressions when the issue will be fixed in the upstream

Commits: [3878ba2d9](https://github.com/php-coder/mystamps/commit/3878ba2d9303166b2c2c4b95ae9ba9e0854e6898)

Issue: https://github.com/CodeNarc/CodeNarc/issues/225

***

01.08.2017

Buggy **TravisCI** has started to trim the build logs. To be able to find out why Robot Framework tests fail, I tried to reduce output from the builds by gzipping the report. Later I also decided to use XML report that contains just a raw data. Unfortunately, it didn't help but the changes are good to having them permanently.

Issue: https://github.com/travis-ci/travis-ci/issues/8189

Commits: [921974d9f](https://github.com/php-coder/mystamps/commit/921974d9f9092fd4395479811f501b041c234d18), [a3090467a](https://github.com/php-coder/mystamps/commit/a3090467aee4843137459bad072df23d0e0b74c4)

***

20.07.2017

Most of our **checks on CI** now get executed only when files with a certain type were modified. This should provide a faster feedback loop.

Checks are also being run when their configuration has been changed. If check performed by a maven plugin, it will be always run when `pom.xml` is modified. The same logic applies to the tools that are being installed from the `.travis.yml` file. Unfortunately, we have to unconditionally run checks even if change in a file wasn't related to the plugin/tool configuration.

Also there is no way to disable skipping logic and if you need to run a specific check there is no way to force its execution. I was thinking about introducing environment variable or using a special magic comment from a commit message but decided to leave it as-is for a now (although it can be added later).

Commit: [7da91a53a](https://github.com/php-coder/mystamps/commit/7da91a53a1d7f43670d67adfce359814fa7ee27a)

***

13.07.2017

It turned out that **Thymeleaf Tooglz** dialect has a regression that prevents it from removing `xmlns:togglz` attribute from the document. It has been reported to the upstream.

Issue: https://github.com/heneke/thymeleaf-extras-togglz/issues/10

UPDATE(23.08.2017): PR has been submitted: https://github.com/heneke/thymeleaf-extras-togglz/pull/11

UPDATE(23.08.2017): workaround has been added: [bbc3f66f5](https://github.com/php-coder/mystamps/commit/bbc3f66f592a78397b48a39136f2630b4c1026ae)

UPDATE(27.08.2017): a new version was released and workaround has been removed in commit [2d98048dd](https://github.com/php-coder/mystamps/commit/2d98048ddad04ad8f3790c54a8c41a2cbf7dde6d)

***

30.05.2017

When authenticated user is opening `//series/add` URL, an exception `org.thymeleaf.exceptions.TemplateInputException: Error resolving template "/series/add", template might not exist or might not be accessible by any of the configured Template Resolvers` occurs. Because this looks like a but in the **Spring Framework**, I've created an issue for that.

Issue: https://github.com/php-coder/mystamps/issues/599

Issue: https://jira.spring.io/browse/SPR-15596

***

29.05.2017

In order to import **test image** into the database I had to move an image file from the `src/test/resources` into the `src/main/resources` directory because **liquibase** is executing during the app startup and it doesn't distinguish between test and main resources (it just searches in a class path).

Commit: [646bb1670](https://github.com/php-coder/mystamps/commit/646bb16706d3dc41fe8d613f101ac6679ac5cc92)

***

27.05.2017

During writing a test, it turned out that the keyword `Textfield Value Should Be` from **Selenium2Library** fails with NullPointerException, when it's used for getting a value from the `<input type=url>`. I've filled an issue to the upstream.

TODO: remove this workaround when it will be fixed in the upstream

Commits: [690505272](https://github.com/php-coder/mystamps/commit/690505272a11daa4ae7293e8cb82e3e7c0b845de#diff-41a31e3d76a8d79f1b3b7e123d8a0c59R12), [e79793d89](https://github.com/php-coder/mystamps/commit/e79793d89b5718eaeb82f05c8b7e8f4102fbc8f4)

Issue: https://github.com/MarkusBernhardt/robotframework-selenium2library-java/issues/92

Issue: https://github.com/Hi-Fi/robotframework-seleniumlibrary-java/issues/52

UPDATE(17.10.2017): workaround has been added.

UPDATE(13.08.2018): workaround has been extracted into separate keyword in the commit [03d6175a3](https://github.com/php-coder/mystamps/commit/03d6175a335a1c7560ab4afc2002e2d5eb1c0381)

UPDATE(20.08.2018): after migrating to `Hi-Fi/robotframework-seleniumlibrary-java` library, the problem is still here. I have created an issue for that.

***

06.05.2017

When we were implementing a suggestion link on the /series/add page, we had 2 options: return a suggestion together with a page or request it later, as AJAX call, when page will be loaded in a browser. We decided to stick with a second approach because **suggestion feature** is an optional. We don't want to make more queries on the server during page rendering.

Commit: [9827abb91](https://github.com/php-coder/mystamps/commit/9827abb910f24432811017516d0a8f36d517752d)

***

15.04.2017

**html5validator** has started to fail with `This document appears to be written in Danish but the "html" start tag has "lang="en"` error since 0.27 version. Workaround has been added by ignoring such warnings.

TODO: remove this workaround when false positive will be fixed in the upstream

Commits: [a09a3f523](https://github.com/php-coder/mystamps/commit/a09a3f52398b0c68cc242040fe7f8302eac302ed), [0abdb8103](https://github.com/php-coder/mystamps/commit/0abdb8103d3b3569ef99835f91644f580343e4e2), [27d56377b](https://github.com/php-coder/mystamps/commit/27d56377bba2b95826fab53bc42728709a8a335a)

Issue: https://github.com/svenkreiss/html5validator/issues/32

UPDATE(29.12.2017): it still there and I created an issue in our tracker: https://github.com/php-coder/mystamps/issues/783

UPDATE(14.01.2018): in the commit [883918435](https://github.com/php-coder/mystamps/commit/883918435b15432ff01277a72c636ff74744bb25), I removed all workarounds and has started to use a new `--no-langdetect` option that was introduced in html5validator 0.2.10

***

08.04.2017

At present we have 4 tests that fail time to time. Until we fix them completely, they might fail builds and show PRs as having errors. Because **flaky tests** don't relate to code from PRs, this fact could frustrate contributors. To improve this situation I added **a special tag `unstable`** that can be added to flaky tests to ignore their failures.

Commits: [56e848f73](https://github.com/php-coder/mystamps/commit/56e848f73b7a06691b886d4be156e3f95752afc0)

***

06.04.2017

**Thymeleaf Tooglz dialect** doesn't have an easy way to set an attribute value depends on the feature state. I had to use 2 tags with different `togglz:active`/`togglz:inactive` attributes.

UPDATE(19.04.2017): I decided to not use Togglz for an attribute but move it to the controller. Approach with 2 tags didn't work because integration tests were failing (they were expecting a new URL but server was returning an old one).

Issue: https://github.com/php-coder/mystamps/issues/387

Issue: https://github.com/heneke/thymeleaf-extras-togglz/issues/9

***

05.04.2017

**danger** has started to fail with `'find_merge_base': Cannot find a merge base between danger_base and danger_head` on pull requests. To workaround this error I rolled back to last working version 4.3.1

Commits: [f0db7759d](https://github.com/php-coder/mystamps/commit/f0db7759d092331d104c832f2a8f56c001b48feb), [ad3a23e31](https://github.com/php-coder/mystamps/commit/ad3a23e312d8450dc80ff3b3ee0221eddfe42f43)

Issue: https://github.com/danger/danger/issues/768

UPDATE(21.07.2017): I suspect that it caused by the [08bb9a48b](https://github.com/php-coder/mystamps/commit/08bb9a48b03f1a00cf31deb24ee7ac184a0a4d79) commit where I decreased the depth of git clone. In order to validate this theory I've reverted all 3 commits (see [a922225bc](https://github.com/php-coder/mystamps/commit/a922225bcb33da1cda238e0f55f274f4efbdad1c), [b7f42d326](https://github.com/php-coder/mystamps/commit/b7f42d32649c615b4f80351746d0eee865f7f636), [a502b7e17](https://github.com/php-coder/mystamps/commit/a502b7e17ec4b52a9150b44bf969d178f07f46d3)).

***

14.03.2017

John Shkarin has reported that **checkstyle** on Windows complains about a lot of errors. We suspect that this happens because `src/main/config/checkstyle-suppressions.xml` file isn't taking into account at all or some of the suppressions are ignored (probably because of `/` vs `\`). We tried to follow the [instructions from this blog](http://rolf-engelhard.de/2012/11/using-checkstyles-suppression-filters-on-windows-and-linux/) but it didn't help.

Report: https://github.com/php-coder/mystamps/pull/547#issuecomment-286550307

UPDATE(04.08.2018): fixed in [e15abf3e8](https://github.com/php-coder/mystamps/commit/e15abf3e8434e5a7ccd9adcf0b305551f5d0a3d3)

***

01.03.2017

`Input Text` keyword from **Selenium2Library** doesn't support Russian characters in the report. I've created a bug report.

Issue: https://github.com/MarkusBernhardt/robotframework-selenium2library-java/issues/90

UPDATED(23.09.2019): I've re-submitted it to the new upstream: https://github.com/Hi-Fi/robotframework-seleniumlibrary-java/issues/92
***

27.02.2017

**Selenium2Library** shows poor error message when we're trying to interact with an invisible element: `You may only interact with visible elements`. It doesn't contain locator of this element, for example. I've created an issue for that in upstream but author said that it should be implemented in the Selenium itself.

Issue: https://github.com/robotframework/SeleniumLibrary/issues/769

UPDATED(26.04.2017): I've created this in the Selenium: https://github.com/SeleniumHQ/selenium/issues/3917

***

24.02.2017

`sed` (from Ubuntu 12.04) that is installed in **Travis CI** doesn't support `-z` option. I had to rewrite script on Perl as a workaround.

Commits: [feea131a3](https://github.com/php-coder/mystamps/commit/feea131a36f0cbae5c31a3826c4d061c878fe114), [aab6c7d97](https://github.com/php-coder/mystamps/commit/aab6c7d9735e7ae30d3434d27cda75832963a564), [54152eb22](https://github.com/php-coder/mystamps/commit/54152eb22bbfff1875afdadb9aac5b527a77bbeb), [e6ed0e855](https://github.com/php-coder/mystamps/commit/e6ed0e855f342abff2c5b1d3b3ac356d3dec2a47)

UPDATE(21.01.2020): because a proper solution has been found this script that we used as a workaround has been removed completely.

***

26.01.2017

When **Selenium2Library** and **htmlunit** are used together, the latter prints a lot of messages to the console. I asked upstream but didn't get an answer. To workaround this, I created a script that is filtering out these noise messages from the output.

Issue: https://github.com/MarkusBernhardt/robotframework-selenium2library-java/issues/85

Issue: https://github.com/php-coder/mystamps/issues/538

UPDATE(30.04.2019): the issues has been filled against RobotMaven plugin: https://github.com/robotframework/MavenPlugin/issues/65

UPDATE(21.01.2020): after debugging this deeper it has been turned out that the plugin uses logger configuration from Maven that in turn use slf4j and its SimpleLogger. It has been configured to not output these annoying messages and the workaround has been removed.

Commits: [e6ed0e855](https://github.com/php-coder/mystamps/commit/e6ed0e855f342abff2c5b1d3b3ac356d3dec2a47)

***

06.01.2017

I was needed to render categories with its subcategories. Database is returning data in the form (sub category name + category name or null). It turns out that it's impossible to render this data with **Thymeleaf** as a `<select>` with `<optgroup>` elements. I had to do a data transformation inside of a service method.

Commit: [b7fe1dac7](https://github.com/php-coder/mystamps/commit/b7fe1dac7a7f0bc09e9e153a8408687fd899c79f)

Example: https://gist.github.com/php-coder/d3020e4d8d00b8c5befe755c46f06f1b

***

05.10.2016

Because **codenarc-maven-plugin** doesn't pick up `codenarc.properties` file, I had to use `@SuppressWarnings` for ignoring some rules.

TODO: these workarounds should be removed when we'll find a way of using `codenarc.properties`

Commits: [24c47c2d6](https://github.com/php-coder/mystamps/commit/24c47c2d60ad92504cac10182910970b7fc7e907)

Issue: https://github.com/gleclaire/codenarc-maven-plugin/issues/14

Issue: https://github.com/php-coder/mystamps/issues/539

***

05.10.2016

**CodeNarc** produces false positive on Spock tests that uses `||` as a delimiter for test data. I've reported about it to the upstream.

TODO: remove these workarounds when the issue will be fixed in the upstream

Commits: [24c47c2d6](https://github.com/php-coder/mystamps/commit/24c47c2d60ad92504cac10182910970b7fc7e907)

Issue: https://github.com/CodeNarc/CodeNarc/issues/176

***

30.09.2016

Deploy to prod with **ansible** has started to fail with `{"assertion": "war_file.stat.exists", "changed": false, "evaluated_to": false, "failed": true}` To workaround this error I rolled back to last working version 2.1.1.0

Commits: [fc72d3b93](https://github.com/php-coder/mystamps/commit/fc72d3b931903033c004cf0fad8dd849ab3816a5)

Issue: https://github.com/ansible/ansible-modules-core/issues/5115

UPDATE(21.09.2017): the new address of the issue is https://github.com/ansible/ansible/issues/29618

UPDATE(10.11.2019): this problem has been resolved in the [1bf3966bf](https://github.com/php-coder/mystamps/commit/1bf3966bf77eb324bdffac8d8bfb2162adb35ab6) commit by using the paths that are relative to the playbook instead of relying on the current directory.

***

28.09.2016

Because **Travis CI** has **MySQL** version 5.5.53 (that is less than 5.6.5 but the latest for Ubuntu 12.04), we couldn't create a column with a NOW() as a default value. We did the same in 3 steps to support this old version.

Commits: [d55cd6cc0](https://github.com/php-coder/mystamps/commit/d55cd6cc0842bc938c5c30f9aaaf78697ba84f45), [566d72f05](https://github.com/php-coder/mystamps/commit/566d72f053d785afb58234a6c7d69510a35bb7c4)

***

30.01.2016

**html5validator** complained about `An "img" element must have an "alt" attribute`. I've suppressed this error until #314 will be fixed.

TODO: revert this commit when #314 will be fixed

Commit: [ec40a6ad43](https://github.com/php-coder/mystamps/commit/ec40a6ad431b77c922195bd3225a4963416cea43)

Issue: https://github.com/php-coder/mystamps/issues/314

***

19.01.2016

When I tried to switch to using docker based infrastructure in **Travis CI**, integration tests has started to fail because `Spring application did not start before the configured timeout (30000ms)`. Increasing a log levels didn't help to reveal root cause. I've asked Spring Boot developers on chat and they said that they also tried to use docker infrastructure in Travis and gave up at the end. So I decided to stay with the non-docker based version too.

Build log: https://travis-ci.org/php-coder/mystamps/jobs/103406690

Build log with enabled debug messages: https://travis-ci.org/php-coder/mystamps/jobs/103409336

***

04.02.2014

`MultipartFile.transferTo()` from Spring Framework works incorrectly with Jetty: it saves a file relative to a directory from `multipart-config/location` (in `web.xml`). As a result instead of saving file to /data/uploads it tries to write it to /tmp/data/uploads. I added a workaround for this behavior by not using `transferTo()` method and writing a file manually.

TODO: remove this workaround because it was fixed in Spring Framework 4.3.8 (see https://jira.spring.io/browse/SPR-15257)

Commit: [a3bb652ff](https://github.com/php-coder/mystamps/commit/a3bb652ffb8b423656b0807382d6ab1e39d67e34)

Issue: https://jira.spring.io/browse/SPR-12650