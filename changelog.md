
# Change Log for krail-bench


# [0.11.0.0](https://github.com/davidsowerby/krail-bench/tree/develop) (2017-09-12)

## Summary

- Headless option added, using PhantomJS, see [5](https://github.com/davidsowerby/krail-bench/issues/5).  Driver logic changed to use a default driver.


## Issues closed
   None

## Detail

Headless option added, using PhantomJS, see [5](https://github.com/davidsowerby/krail-bench/issues/5).  Driver logic changed to use a default driver.

New logic could easily be adapted to accommodate changing broswer type from, say, external properties


---
---

# [0.10.1.0](https://github.com/davidsowerby/krail-bench/tree/0.10.1.0) (2017-09-02)

## Summary

- Krail to 0.10.2.0, kaytee plugin to 0.18.2.0


## Issues closed
   None

## Detail

Krail to 0.10.2.0, kaytee plugin to 0.18.2.0


---
---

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
