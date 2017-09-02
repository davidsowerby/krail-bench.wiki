
# Change Log for krail-bench


# [0.10.0.0.4a79200](https://github.com/davidsowerby/krail-bench/tree/0.10.0.0.4a79200) (2017-08-22)

## Summary

- Krail to 0.9.10.24
- Krail to 0.9.10.21
- Krail to 0.9.10.10
- Krail to 0.9.10.9
- Krail to 0.9.10.8
- Krail to 0.9.10.7
- Krail to 0.9.10.6
- Krail to 0.9.10.4
- Kril to 0.9.10.2
- Kril to 0.9.10.1
- Added gradlew files to Git


## Issues closed
   None

## Detail

Krail to 0.9.10.24


---

Krail to 0.9.10.21


---

Krail to 0.9.10.10


---

Krail to 0.9.10.9


---

Krail to 0.9.10.8


---

Krail to 0.9.10.7


---

Krail to 0.9.10.6


---

Krail to 0.9.10.4


---

Kril to 0.9.10.2


---

Kril to 0.9.10.1


---

Added gradlew files to Git


---
---

# [0.9.0.0.23599ef](https://github.com/davidsowerby/krail-bench/tree/0.9.0.0.23599ef) (2017-07-27)

## Summary

- Applied kaytee-plugin, removed redundant build instructions and files
- Removed VaadinVersion detection from test, even though it is not removed from TestBench until 4.2.0
- corrected gitignore


## Issues closed
   None

## Detail

Applied kaytee-plugin, removed redundant build instructions and files


---

Removed VaadinVersion detection from test, even though it is not removed from TestBench until 4.2.0


---

corrected gitignore


---
---

# [0.8.4](https://github.com/davidsowerby/krail-bench/tree/0.8.4) (2016-02-18)

## Summary

- Released at version 0.8.4
- Release notes and version.properties generated
- Version info updated
- Fix [10](https://github.com/davidsowerby/krail-bench/issues/10) Separated from master project


## Issues closed

### Tasks
- [10](https://github.com/davidsowerby/krail-bench/issues/10) Separate from master project
- [9](https://github.com/davidsowerby/krail-bench/issues/9) assertj 2.1.0
 


## Detail

Released at version 0.8.4

---

Release notes and version.properties generated

---

Version info updated


---

Fix [10](https://github.com/davidsowerby/krail-bench/issues/10) Separated from master project

Set up with Travis and Coveralls
Upgraded to Vaadin TestBench 4.0.3 - test was failing on previous version
Also Fix [9](https://github.com/davidsowerby/krail-bench/issues/9), although version is '3.3.0'


---
---

# [0.8.3](https://github.com/davidsowerby/krail-bench/tree/0.8.3) (2016-02-13)

## Summary

- Released at version 0.8.3
- Release notes and version.properties generated
- Version files updated
- [36](https://github.com/davidsowerby/krail-master/issues/36) rename build file
- [340](https://github.com/davidsowerby/krail/issues/340) FindBugs analysis complete
- Reverted to waitForUrl
- removed delay in waitForUrl
- ResourceUtils changed, see [89](https://github.com/davidsowerby/krail/issues/89)
- Added 'login with enter key' to LoginFormPageObject


## Issues closed
   None

## Detail

Released at version 0.8.3

---

Release notes and version.properties generated


---

Version files updated


---

[36](https://github.com/davidsowerby/krail-master/issues/36) rename build file

reverted to 'build.gradle' to enable Travis


---

[340](https://github.com/davidsowerby/krail/issues/340) FindBugs analysis complete


---

Reverted to waitForUrl

Spurious test failures occurring again - reinstated the use of waitForUrl()


---

removed delay in waitForUrl

Tests all passed still, testApp run time reduce by approx 20%


---

ResourceUtils changed, see [89](https://github.com/davidsowerby/krail/issues/89)


---

Added 'login with enter key' to LoginFormPageObject


---
---

# [0.8.2](https://github.com/davidsowerby/krail-bench/tree/0.8.2) (2015-12-30)

## Summary

- Released at version 0.8.2
- Release notes and version.properties generated
- Updated version and version description
- Timeout for URL changed to 6s
- Adjustments to tests


## Issues closed
   None

## Detail

Released at version 0.8.2

---

Release notes and version.properties generated

---

Updated version and version description


---

Timeout for URL changed to 6s


---

Adjustments to tests

- Adjusted timeout for navigating to URL


---
---

# [0.8.1](https://github.com/davidsowerby/krail-bench/tree/0.8.1) (2015-08-09)

## Summary

- Released at version 0.8.1
- Release notes and version.properties generated
- Pre-release - update version descriptions and version properties
- SubPagePanelPageObject revised


## Issues closed
   None

## Detail

Released at version 0.8.1

---

Release notes and version.properties generated

---

Pre-release - update version descriptions and version properties


---

SubPagePanelPageObject revised

The previous method for returning the visible sub-pages fails.  Cause is not certian, but could be the change of theme - the old method relied on the getText() method of the panel.

 Revised to actually look for the navigation buttons


---
---

# [0.8.0](https://github.com/davidsowerby/krail-bench/tree/0.8.0) (2015-06-14)

## Summary

- Released at version 0.8.0
- Release notes and version.properties generated
- Updated version information
- Added "waitForUrl()" so arbitrary pause() statements can be removed.


## Issues closed
   None

## Detail

Released at version 0.8.0

---

Release notes and version.properties generated

---

Updated version information


---

Added "waitForUrl()" so arbitrary pause() statements can be removed.
Added loop to login, in case login form is a bit slow to come up


---
---

# [0.7.16](https://github.com/davidsowerby/krail-bench/tree/0.7.16) (2015-06-02)

## Summary

- Released at version 0.7.16
- Release notes and version.properties generated
- Version info updated
- Simplified login with alternative credentials
- Tests modified for [292](https://github.com/davidsowerby/krail/issues/292)


## Issues closed
   None

## Detail

Released at version 0.7.16

---

Release notes and version.properties generated

---

Version info updated


---

Simplified login with alternative credentials


---

Tests modified for [292](https://github.com/davidsowerby/krail/issues/292)


---
---

# [0.7.15](https://github.com/davidsowerby/krail-bench/tree/0.7.15) (2015-05-19)

## Summary

- Released at version 0.7.15
- Release notes and version.properties generated
- Updated version info
- Bintray upload changes
- Update README.md


## Issues closed
   None

## Detail

Released at version 0.7.15

---

Release notes and version.properties generated

---

Updated version info


---

Bintray upload changes

dryRun=true by default (set by krail-master), unless overridden by individual projects


---

Update README.md

---
---

# [0.7.14](https://github.com/davidsowerby/krail-bench/tree/0.7.14) (2015-04-20)

## Summary

- Released, see tag for version
- Generated Release Notes
- Updated version information
- Merge branch 'krail317' into develop
- Fix [317](https://github.com/davidsowerby/krail/issues/317) Guice 4
- Testapp Tests pass on host tomcat 7


## Issues closed

### Tasks
- [317](https://github.com/davidsowerby/krail/issues/317) Guice 4?
 


## Detail

Released, see tag for version

---

Generated Release Notes


---

Updated version information


---

Merge branch 'krail317' into develop


---

Fix [317](https://github.com/davidsowerby/krail/issues/317) Guice 4

The change to Guice 4 highlighted a Tomcat issue with handling a trailing slash - it is not clear why this was an issue for Guice 4, and not Guice 3, but amending tests to handle the trailing slash enabled all regression tests to pass on Tomcat 7 and Tomcat 8


---

Testapp Tests pass on host tomcat 7


---
---

# [0.7.13](https://github.com/davidsowerby/krail-bench/tree/0.7.13) (2015-03-21)

## Summary

- Released, see tag for version
- Release notes and version.properties generated
- Version update information
- [353](https://github.com/davidsowerby/krail/issues/353) Vaadin 7.4.2
- Fix [7](https://github.com/davidsowerby/krail-bench/issues/7) Vaadin Testbench 4.0.2


## Issues closed

### Tasks
- [7](https://github.com/davidsowerby/krail-bench/issues/7) Testbench 4.0.2
 


## Detail

Released, see tag for version

---

Release notes and version.properties generated

---

Version update information


---

[353](https://github.com/davidsowerby/krail/issues/353) Vaadin 7.4.2

Updated tests.  Had to undo the fix of #152, as it was causing mock to fail for VaadinSession.  Raised a new ticket #354.
rechecked and eliminated some 'force' statements in the Gradle ResolutionStrategy


---

Fix [7](https://github.com/davidsowerby/krail-bench/issues/7) Vaadin Testbench 4.0.2


---
---

# [0.7.12](https://github.com/davidsowerby/krail-bench/tree/0.7.12) (2015-03-14)

## Summary

- Released, see tag for version
- Release notes and version.properties generated
- Updated version information
- See [346](https://github.com/davidsowerby/krail/issues/346) ViewChangeListeners replaced by Event Bus
- Fix [6](https://github.com/davidsowerby/krail-bench/issues/6) Browsers not closing in test
- See [304](https://github.com/davidsowerby/krail/issues/304) Change to logback


## Issues closed

### Fixes
- [6](https://github.com/davidsowerby/krail-bench/issues/6) Test not closing browsers
 

### Quality
- [6](https://github.com/davidsowerby/krail-bench/issues/6) Test not closing browsers
 


## Detail

Released, see tag for version

---

Release notes and version.properties generated

---

Updated version information


---

See [346](https://github.com/davidsowerby/krail/issues/346) ViewChangeListeners replaced by Event Bus


---

Fix [6](https://github.com/davidsowerby/krail-bench/issues/6) Browsers not closing in test

Was using the driver variable directly, which does not set the driver up properly for TestBench


---

See [304](https://github.com/davidsowerby/krail/issues/304) Change to logback

Logging configuration files changed


---
---

# [0.7.11](https://github.com/davidsowerby/krail-bench/tree/0.7.11) (2015-03-01)

## Summary

- Released, see tag for version
- Release notes and version.properties generated
- Updated version information
- Fix [3](https://github.com/davidsowerby/krail-bench/issues/3) Chrome driver added


## Issues closed
   None

## Detail

Released, see tag for version

---

Release notes and version.properties generated

---

Updated version information


---

Fix [3](https://github.com/davidsowerby/krail-bench/issues/3) Chrome driver added

Not yet in use but method is in KrailTestBenchTestCase


---
---

# [0.7.10](https://github.com/davidsowerby/krail-bench/tree/0.7.10) (2015-02-16)

## Summary

- Released, see tag for version
- Release notes and version.properties generated
- Update version information
- gitattributes added


## Issues closed
   None

## Detail

Released, see tag for version

---

Release notes and version.properties generated

---

Update version information


---

gitattributes added

To overcome Linux/Windows line ending issues


---
---

# [0.7.9](https://github.com/davidsowerby/krail-bench/tree/0.7.9) (2015-01-31)

## Summary

- Released, see tag for version
- Release notes and version.properties generated
- Release notes and version.properties generated
- Merge branch 'master' into develop
- Set version information
- Updated README files to conform to q3c-gradle format.  See davidsowerby/krail-master#315.
- Fix [2](https://github.com/davidsowerby/krail-bench/issues/2) Removed IDEA project files from Git


## Issues closed
   None

## Detail

Released, see tag for version

---

Release notes and version.properties generated

---

Release notes and version.properties generated

---

Merge branch 'master' into develop

Conflicts:
	krail-bench.iml


---

Set version information


---

Updated README files to conform to q3c-gradle format.  See davidsowerby/krail-master#315.


---

Fix [2](https://github.com/davidsowerby/krail-bench/issues/2) Removed IDEA project files from Git


---
---

# [0.7.5](https://github.com/davidsowerby/krail-bench/tree/0.7.5) (2015-01-27)

## Summary

- Recovering from failed fast-forward during release
- Updated version control file version.properties
- Reset after failed release task
- Restored multi-project build, regression tests green
- Restored multi-project build, regression tests green
- Uses krail 0.7.7
- krail 0.7.6
- Upgraded to Krail 0.7.4 - using Java Optional in place of Guava Optional
- Upgraded to Vaadin TestBench 4.0.1
- added gradle wrapper
- added gradle wrapper
- tests green, all dependencies external
- tests green, dependency on V7 via local jar
- Create README.md
- Migrated from v7 multi-project
- Cleanup after rename to krail-bench, regression tested
- cleaning up git
- renamed testbench krail-bench see #290


## Issues closed
   None

## Detail

Recovering from failed fast-forward during release


---

Updated version control file version.properties

---

Reset after failed release task


---

Restored multi-project build, regression tests green


---

Restored multi-project build, regression tests green


---

Uses krail 0.7.7


---

krail 0.7.6


---

Upgraded to Krail 0.7.4 - using Java Optional in place of Guava Optional


---

Upgraded to Vaadin TestBench 4.0.1
Upgraded to Krail 0.7.2


---

added gradle wrapper


---

added gradle wrapper


---

tests green, all dependencies external


---

tests green, dependency on V7 via local jar


---

Create README.md

---

Migrated from v7 multi-project


---

Cleanup after rename to krail-bench, regression tested


---

cleaning up git


---

renamed testbench krail-bench see #290


---
---
