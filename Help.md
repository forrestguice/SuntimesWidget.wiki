# Help
**TODO**
* [ ] glossary; technical definitions of sunrise/sunset, twilight events, etc.
* [ ] link this page from the app's help dialog.




# Data Sources

Library                 |     | Description
------------------------| --- | ------------
`sunrisesunsetlib`      | ***<sup>Not Recommended</sup>*** |  Somewhat inaccurate and sometimes buggy. Does not support GPS altitude, seconds-based calculation, solstice, equinox, or sun position. Based on "Almanac for Computers" by the USNO.
`ca.rmen.sunrisesunset` | ***<sup>Partially Recommended</sup>*** |   Similar to `sunrisesunsetlib` but with reasonable precision. Does not support GPS altitude, solstice, equinox, or current sun position. Based on the algorithms published by NOAA.
`time4a-simple`         | ***<sup>Not Recommended</sup>*** |   Somewhat inaccurate.  Does not support GPS altitude. Based on "Almanac for Computers" by the USNO.
`time4a-noaa`           | ***<sup>Partially Recommended</sup>*** |  Same algorithm used by `ca.rmen.sunrisesunset` with reasonable precision. Does not support GPS altitude. Based on the algorithms published by NOAA.
`time4a-cc`             | ***<sup>Recommended</sup>***  |   Good precision taking the altitude of GPS-bases locations into account. Based on "Calendrical Calculations" by Dershowitz/Reingold. Supports all features.
`time4a-time4j`         | ***<sup>Recommended [Default]</sup>*** |   Best precision taking the altitude of GPS-based locations, the elliptic shape of the earth and typical weather conditions into account. Based on "Astronomical Algorithm" by Jean Meeus. Supports all features.
