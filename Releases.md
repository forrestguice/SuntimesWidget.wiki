# Latest Release

[![GitHub release](https://img.shields.io/github/release/forrestguice/SuntimesWidget.svg)](https://github.com/forrestguice/SuntimesWidget/releases)
[![GitHub Release Date](https://img.shields.io/github/release-date/forrestguice/suntimeswidget.svg)]()

### F-Droid Links
* Repository page: https://f-droid.org/en/packages/com.forrestguice.suntimeswidget/
* Technical info: https://f-droid.org/wiki/page/com.forrestguice.suntimeswidget
* Build Metadata: https://gitlab.com/fdroid/fdroiddata/blob/master/metadata/com.forrestguice.suntimeswidget.txt
* Last Build: https://f-droid.org/wiki/index.php?title=com.forrestguice.suntimeswidget/lastbuild&redirect=no
* F-Droid Status page: https://f-droid.org/wiki/page/Main_Page
---

# Release Cycle
[![Github commits (since latest release)](https://img.shields.io/github/commits-since/forrestguice/suntimeswidget/latest.svg)]()
[![GitHub last commit](https://img.shields.io/github/last-commit/forrestguice/suntimeswidget.svg)]()
[![Build Status](https://travis-ci.org/forrestguice/SuntimesWidget.svg?branch=master)](https://travis-ci.org/forrestguice/SuntimesWidget)

There isn't a release cycle, but commits to master should be tagged _early and often_. For this project that means:

* _at least_ once a month
* _at most_ once a week
* _no more_ than once per F-Droid checkupdate cycle (https://f-droid.org/wiki/page/checkupdates)

## To Cut a Release

1. create a release branch (`prep-release-v#`).
2. increment `versionCode` and `versionName`; commit.
3. run lint: fix major errors/warnings; commit.
4. build w/ cmd line: `gradlew build`; confirm the build completes without errors (_lintVitalRelease succeeds_).
5. build w/ fdroidserver using the most recent commit; confirm the build completes without errors.
6. install and test the signed release apk on an actual device.
   * if there's a bug.. fix it on the `master` branch, sync the `prep-release` branch, and retest the build (repeat 3, 4, 5, and 6 until happy).
7. create a pull request; merge `prep-release` into `master` (and cleanup / delete it).
8. draft a new release; browse the tracker / commit history and add a note summarizing each issue (or major commit).
9. publish the release; each release is tagged with `v<major>.<minor>.<patch>`.
10. attach signatures to download artifacts (https://wiki.debian.org/Creating%20signed%20GitHub%20releases)
11. wait for fdroid to detect the new release; monitor the fdroid wiki page for build errors (https://f-droid.org/wiki/index.php?title=com.forrestguice.suntimeswidget/lastbuild&redirect=no).


## To Generate Screenshots

1. Connect a device/emulator to adb.
`adb devices`
2. Run the SuntimesScreenshots instrumentation test:
`gradlew connectedAndroidTest -Pandroid.testInstrumentationRunnerArguments.class='com.forrestguice.suntimeswidget.SuntimesScreenshots'`
3. Copy files from the device.
`adb pull sdcard/Android/data/com.forrestguice.suntimeswidget/files/Pictures/test-screenshots/<version>/<locale>`
4. Upload select files to docs branch; see https://gist.github.com/joncardasis/e6494afd538a400722545163eb2e1fa5.

## Release Testing

Useful Resources
* [Samsung Remote Test Lab](http://developer.samsung.com/rtlLanding.do) .. free remote testing on Samsung devices
