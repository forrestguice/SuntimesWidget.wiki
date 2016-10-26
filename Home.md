Welcome to the SuntimesWidget wiki!

Random project documentation here...

## How to Cut a release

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
10. wait for fdroid to detect the new release (usually within 24 - 48hrs)
   * monitor the fdroid wiki page for build errors (https://f-droid.org/wiki/page/com.forrestguice.suntimeswidget/lastbuild_7).
