# Actions

Suntimes can perform user-defined actions when a widget is clicked, or when an alarm or notification is shown or dismissed.

* [Common Intents](https://developer.android.com/guide/components/intents-common)
* [Intents and Intent Filters (docs)](https://developer.android.com/guide/components/intents-filters)

To add an action... create an Intent by declaring:

Intent | (leave fields empty for an implicit intent)
---|---
<u>Action</u>|An action string. <small>e.g. [android.intent.action.ACTION_VIEW](https://developer.android.com/reference/android/content/Intent#ACTION_VIEW)</small>
<u>Class</u>|A fully qualified class name (case-sensitive). This must be a complete definition that includes both the package and class name. <br/>The class is required for <em>explicit intents</em> - leave it blank to allow the system to decide which class to launch. <br/><small>e.g `net.osmand.plus.activities.MapActivity`</small>
<u>Data</u>|A Uri that contains or points to attached data. <small>e.g. `geo:30,31`. Limited `%`substitutions are supported. e.g. `geo:%lat,%lon`</small>
<u>Mime</u>|The mime type of attached data (if applicable). Leave blank for most types of data.
<u>Extras</u>|An `&` delimited string containing key-value pairs. Values may be <em>Strings</em>, <em>int</em>, <em>long</em>, <em>double</em>, <em>float</em>, or <em>boolean</em>. Limited `%`substitutions are supported. <br/><small>e.g. `key1="some string" & key2=1 & key3=1L & key4=1D & key5=1F & key6=true & key7=%dm`</small>

An app that displays [package info](https://f-droid.org/en/packages/com.oF2pks.applicationsinfo/) is useful for discovering Activities, which can then be launched with an explicit intent.

***

# Alarms

### Battery Optimization
Suntimes must be **`not optimized`** for alarms to work reliably.<br/>
`Settings > Apps > Suntimes > Battery > Unrestricted`

On most devices the `optimized` setting _may delay_ alarms up to 15 minutes. Other devices _may restrict_ alarms without special configuration.

The following devices are affected: [Asus](https://dontkillmyapp.com/asus), [Blackview](https://dontkillmyapp.com/blackview), [Huawei](https://dontkillmyapp.com/huawei), [LENOVO](https://dontkillmyapp.com/lenovo), [Meizu](https://dontkillmyapp.com/meizu), [OnePlus](https://dontkillmyapp.com/oneplus), [OPPO](https://dontkillmyapp.com/oppo), [realme](https://dontkillmyapp.com/realme), [Samsung](https://dontkillmyapp.com/samsung), [Sony](https://dontkillmyapp.com/sony), [Unihertz](https://dontkillmyapp.com/unihertz), [Vivo](https://dontkillmyapp.com/vivo), [WIKO](https://dontkillmyapp.com/wiko), and [Xiaomi](https://dontkillmyapp.com/xiaomi). Check https://dontkillmyapp.com/ for solutions.

### Notification Settings
Notifications must be enabled for alarms to display correctly.<br/>
`Settings > Apps > Suntimes > Notifications > Show Notifications`

***

# Data Sources

Suntimes uses third-party libraries to perform astronomical calculations. 

The <b>data source</b> settings allow for choosing between different libraries (or choosing between different algorithms offered by those libraries). These are advanced settings that affect the speed and accuracy of calculations, and may limit which features are available.

### Available Data Sources

Library                 |     | Description
------------------------| --- | ------------
`sunrisesunsetlib`      | ***<sup>Not Recommended</sup>*** |  Somewhat inaccurate and sometimes buggy. Does not support altitude, seconds-based calculation, solstice, equinox, or sun position. Based on "Almanac for Computers" by the USNO. [github.com/mikereedell/sunrisesunsetlib-java](github.com/mikereedell/sunrisesunsetlib-java)
`ca.rmen.sunrisesunset` | ***<sup>Partially Recommended</sup>*** |   Similar to `sunrisesunsetlib` but with reasonable precision. Does not support altitude, solstice, equinox, or sun position. Based on the algorithms published by NOAA. [github.com/caarmen/SunriseSunset](github.com/caarmen/SunriseSunset)
`time4a-simple`         | ***<sup>Not Recommended</sup>*** |   Somewhat inaccurate.  Does not support altitude. Based on "Almanac for Computers" by the USNO.
`time4a-noaa`           | ***<sup>Partially Recommended</sup>*** |  Same algorithm used by `ca.rmen.sunrisesunset` with reasonable precision. Does not support altitude. Based on the algorithms published by NOAA.
`time4a-cc`             | ***<sup>Recommended</sup>***  |   Good precision taking the altitude of locations into account. Based on "Calendrical Calculations" by Dershowitz/Reingold. Supports all features.
`time4a-time4j`         | ***<sup>Recommended Default</sup>*** |   Best precision taking the altitude of locations, the elliptic shape of the earth and typical weather conditions into account. Based on "Astronomical Algorithm" by Jean Meeus. Supports all features. [github.com/MenoData/Time4A](github.com/MenoData/Time4A)


A few important details:
* Do not expect precision better than minutes.<br/>The app hides seconds by default (but this can be enabled).
* The precision of the USNO and NOAA algorithms tends to be very inaccurate in polar regions.
* The `time4j` and `cc` algorithms may differ substantially (up to 10 minutes) from algorithms that do not account for altitude.
* One difference between the `time4j` and `cc` algorithms is that `cc` only assumes the altitude of the observer by an approximated geodetic model, while `time4j` does it using a spheroid (WGS84) and the assumption of a standard atmosphere (for refraction).
* None of these algorithms are able to account for local topology (a mountain directly in front of you), or deviating local weather conditions.

### Adding Data Sources

The app can be extended to add additional data sources by implementing the [SuntimesCalculator](https://github.com/forrestguice/SuntimesWidget/wiki/Interfaces#suntimescalculator) interface.

***

# Data Substitutions

Suntimes supports limited `%`substitutions, a set of tags that are replaced with values from the data set.<br/>
Substitutions may be used within widget title text, or within action data or extras.

<b>Date/Time:</b>
* `%t` for time zone (id) (e.g. US/Arizona)
* `%d` for formatted date (e.g. February 12)
* `%dd` for day (short) (e.g. Mon)
* `%dD` for day (long) (e.g. Monday)
* `%dY` for year (e.g. 2018)
* `%dt` for formatted time (of last update)
* `%dT` for formatted time with seconds (of last update)
* `%dm` for time in milliseconds (of last update)
* `%eot` for formatted 'equation of time' (of last update)
* `%eot_m` for 'equation of time' milliseconds (of last update)

<b>Location:</b>
* `%loc` for label (e.g. Phoenix)
* `%lat` for latitude
* `%lon` for longitude
* `%lel` for elevation (e.g. 385 meters)

<b>Misc:</b>
* `%s` for data source (e.g. sunrisesunsetlib)
* `%id` for appWidgetID

<b>Sun Widgets:</b>
* `%m` for mode (short) (e.g. Civil)
* `%M` for mode (long) (e.g. Civil Twilight)
* `%o` for order (e.g. Last/Next, Today)
* `%em@<event>` event milliseconds
* `%et@<event>` event formatted time
* `%eT@<event>` event formatted time (with seconds)
* `%eA@<event>` event altitude
* `%eZ@<event>` event azimuth
* `%eD@<event>` event declination
* `%eR@<event>` event right ascension

where `<event>` is:
<table>
<tr><th>Sun Widgets</th><th>Sun Position Widgets</th></tr>
<tr><td>

||`<event>`|
|--|--|
|rising|`sr`|
|setting|`ss`|
|noon|`sn`|

</td><td>

||rising|setting|
|--|--|--|
|civil twilight|`cr`|`cs`|
|nautical twilight|`nr`|`ns`|
|astronomical twilight|`ar`|`as`|
|blue hour 4deg|`b4r`|`b4s`|
|blue hour 8deg|`b8r`|`b8s`|
|golden hour|`gr`|`gs`|

</td></tr> 
</table>

<b>Moon Widgets:</b>
* `%i` for moon illumination (e.g. 25%)
* `%M` for moon phase (e.g. Waxing Crescent)
* `%o` for order (e.g. Last/Next, Today)

<b>Solstice Widgets:</b>
* `%m` for mode (short) (e.g. Solstice)
* `%M` for mode (long) (e.g. Winter Solstice)
* `%o` for order (e.g. Closest Event, Upcoming Event)

### Examples

`%loc`, `%M`, or `%t` can be used to include the location name, event name, or time zone as part of a widget's title.

`%dm` and `%em@<event>` can be used to pass time (milliseconds) as part of an action; e.g. uri `content://com.android.calendar/time/%dm` opens the calendar app.

`%lat` and `%lon` can be used to pass the location as part of an action; e.g. uri `geo:%lat,%lon` opens the map app.

***

# World Map

Suntimes can be configured to display a custom world map background.

### Download Backgrounds

Projection | Map Backgrounds (_click for full-size image_)
---- | ---- |
**Equidistant Rectangular** | [![world_topo_bathy_eqc_1024](https://forrestguice.github.io/SuntimesWidget/doc/worldmap/bluemarble/thumbnails/thumbnail_world_topo_bathy_eqc_1024.jpg)](https://forrestguice.github.io/SuntimesWidget/doc/worldmap/bluemarble/world_topo_bathy_eqc_1024.jpg) [![land_shallow_topo_eqc_1024](https://forrestguice.github.io/SuntimesWidget/doc/worldmap/bluemarble/thumbnails/thumbnail_land_shallow_topo_eqc_1024.jpg)](https://forrestguice.github.io/SuntimesWidget/doc/worldmap/bluemarble/land_shallow_topo_eqc_1024.jpg) [![eo_base_2020_eqc_1024](https://forrestguice.github.io/SuntimesWidget/doc/worldmap/bluemarble/thumbnails/thumbnail_eo_base_2020_eqc_1024.png)](https://forrestguice.github.io/SuntimesWidget/doc/worldmap/bluemarble/eo_base_2020_eqc_1024.png) 
**Equidistant Azimuthal** | [![world_topo_bathy_aeqd_90,0](https://forrestguice.github.io/SuntimesWidget/doc/worldmap/bluemarble/thumbnails/thumbnail_world_topo_bathy_aeqd_90,0.png)](https://forrestguice.github.io/SuntimesWidget/doc/worldmap/bluemarble/world_topo_bathy_aeqd_90,0.png) [![world_topo_bathy_aeqd_-90,0](https://forrestguice.github.io/SuntimesWidget/doc/worldmap/bluemarble/thumbnails/thumbnail_world_topo_bathy_aeqd_-90,0.png)](https://forrestguice.github.io/SuntimesWidget/doc/worldmap/bluemarble/world_topo_bathy_aeqd_-90,0.png) [![world_topo_bathy_aeqd_33,-111](https://forrestguice.github.io/SuntimesWidget/doc/worldmap/bluemarble/thumbnails/thumbnail_world_topo_bathy_aeqd_33,-111.png)](https://forrestguice.github.io/SuntimesWidget/doc/worldmap/bluemarble/world_topo_bathy_aeqd_33,-111.png)  [![basic_map_aeqd_30,31](https://forrestguice.github.io/SuntimesWidget/doc/worldmap/naturalearth/thumbnails/thumbnail_basic_map_Cairo_aeqd_30,31.png)](https://forrestguice.github.io/SuntimesWidget/doc/worldmap/naturalearth/basic_map_Cairo_aeqd_30,31.png)  [![world_topo_bathy_aeqd_30,31](https://forrestguice.github.io/SuntimesWidget/doc/worldmap/bluemarble/thumbnails/thumbnail_world_topo_bathy_aeqd_Cairo_30,31.png)](https://forrestguice.github.io/SuntimesWidget/doc/worldmap/bluemarble/world_topo_bathy_aeqd_Cairo_30,31.png) 

> Made with Natural Earth. https://www.naturalearthdata.com/about/terms-of-use/

> NASA Earth Observatory. Blue Marble: Next Generation. https://visibleearth.nasa.gov/view_cat.php?categoryID=1484

To use backgrounds... Save full-sized images somewhere on your device, then open with `Set background`. Suntimes uses URI permissions to access images stored on the sdcard.

### Creating Backgrounds

* The background image should be a `png` or `jpeg`, with recommended dimensions `1024 x 512` or `1024 x 1024` or greater (will be scaled to fit the screen).
* The default maps use [vector data](https://github.com/forrestguice/SuntimesWidget/tree/master/app/src/main/artwork/map) from [Natural Earth](https://www.naturalearthdata.com/), and [raster data](https://earthobservatory.nasa.gov/features/BlueMarble) from [Blue Marble: Next Generation](https://visibleearth.nasa.gov/collection/1484/blue-marble).
* The [default maps](https://github.com/forrestguice/SuntimesWidget/blob/master/app/src/main/res/drawable-nodpi/worldmap.png) use a `white foreground` (landmasses), and `transparent background` (ocean). The final coloring is determined by the app's theme.
* The graticule and other markings are drawn behind the background image (requires transparency).
* The background image *must* have the appropriate map projection, center, and aspect ratio to align correctly.

World Map | Aspect | Projection | Center | proj4
----| ------ | -----------| ----- | ---
Basic | `2:1` | [Equidistant Rectangular](https://en.wikipedia.org/wiki/Equirectangular_projection) | `[0,0]` | `+proj=eqc +lat_ts=0 +lat_0=0 +lon_0=0 +x_0=0 +y_0=0 +a=6371007 +b=6371007 +units=m +no_defs`
Polar [north] | `1:1` | Equidistant Azimuthal | `[90,0]` | `+proj=aeqd +lat_0=90 +lon_0=0 +x_0=0 +y_0=0 +datum=WGS84 +units=m +no_defs"`
Polar [south] | `1:1` | Equidistant Azimuthal | `[-90,0]` | `+proj=aeqd +lat_0=-90 +lon_0=0 +x_0=0 +y_0=0 +datum=WGS84 +units=m +no_defs"`
Azimuthal Equidistant | `1:1` | [Equidistant Azimuthal](https://en.wikipedia.org/wiki/Azimuthal_equidistant_projection) | `[LAT,LON]` | `+proj=aeqd +lat_0=LAT +lon_0=LON +x_0=0 +y_0=0 +a=6371000 +b=6371000 +units=m +no_defs"` where `LAT` and `LON` define the center of the projection.

A GIS application (e.g. [QGIS](https://www.qgis.org)) can be used to create new map backgrounds. The map data needs to be re-projected or warped (see proj4 definitions), and exported to an image with the appropriate aspect ratio. The final image should be optimized to reduce its size (e.g. [pngquant](https://pngquant.org/)).
