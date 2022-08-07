## Configuration

The default skin.conf looks like this:

```
# configuration file for the weewx-wdc skin
SKIN_NAME = Weather Data Center
SKIN_VERSION = 2.0.1

[Extras]
    # Show a link to the GitHub respository of this skin. Set to False to hide.
    github_link = True

    # This radar image would be available as $Extras.radar_img
    #radar_img = https://www.dwd.de/DWD/wetter/radar/radfilm_sac_akt.gif
    # This URL will be used as the image hyperlink:
    #radar_url =	https://www.dwd.de/DE/leistungen/radarbild_film/radarbild_film.html

    [[forecast_zambretti]]
        enable = True

    [[forecast_table_settings]]
        source = WU
        num_periods = 72
        num_days = 5
        show_legend = 1
        show_hourly = 0
        show_day = 1
        show_date = 1
        show_outlook = 1
        show_temp = 1
        show_dewpoint = 0
        show_humidity = 0
        show_wind = 1
        show_tides = 0
        show_sun = 1
        show_moon = 1
        show_pop = 1
        show_precip = 1
        show_obvis = 0

[DisplayOptions]
    layout = 'alternative'
    climatological_days = rainDays, summerDays, hotDays, desertDays, tropicalNights, stormDays, iceDays, frostDays
    table_tile_observations = outTemp, outHumidity, barometer, windSpeed, windGust, windDir, rain, rainRate, snowDepth, dewpoint, windchill, heatindex, UV, ET, radiation, appTemp, cloudbase, extraTemp1, extraHumid1, extraTemp2, extraHumid2, extraTemp3, extraHumid3, extraTemp4, extraHumid4, extraTemp5, extraHumid5, extraTemp6, extraHumid6, extraTemp7, extraHumid7, extraTemp8, extraHumid8
    stat_tile_observations = outTemp, outHumidity, barometer, windSpeed, windGust, windDir, rain, rainRate, snowDepth, dewpoint, windchill, heatindex, UV, ET, radiation, appTemp, cloudbase, extraTemp1, extraHumid1, extraTemp2, extraHumid2, extraTemp3, extraHumid3, extraTemp4, extraHumid4, extraTemp5, extraHumid5, extraTemp6, extraHumid6, extraTemp7, extraHumid7, extraTemp8, extraHumid8
    diagram_tile_observations = temp_min_max_avg, tempdew, outHumidity, barometer, windchill_heatindex, wind, windDir, windRose, rain, rainRate, snowDepth, UV, ET, radiation, cloudbase, appTemp
    stat_tile_winddir_ordinal = True
    diagram_tile_winddir_ordinal = True
    windRose_colors = "#f3cec9", "#e7a4b6", "#cd7eaf", "#a262a9", "#6f4d96", "#3d3b72"
    [[diagrams]]
        [[[combined_observations]]]
            [[[[temp_min_max_avg]]]]
                label = "Temperature Min/Max/Avg"
                pointSize = 3
                [[[[[obs]]]]]
                    [[[[[[outTemp_min]]]]]]
                        observation = "outTemp"
                        aggregate_type = "min"
                        color = "#0198E1"
                    [[[[[[outTemp_average]]]]]]
                        observation = "outTemp"
                        aggregate_type = "avg"
                        color = "#666666"
                    [[[[[[outTemp_max]]]]]]
                        observation = "outTemp"
                        aggregate_type = "max"
                        color = "#8B0000"
            [[[[tempdew]]]]
                label = 'Temperature / Dewpoint'
                [[[[[obs]]]]]
                    [[[[[[temp]]]]]]
                        observation = "outTemp"
                    [[[[[[dew]]]]]]
                        observation = "dewpoint"

            [[[[windchill_heatindex]]]]
                label = 'Windchill / Heatindex'
                [[[[[obs]]]]]
                    [[[[[[chill]]]]]]
                        observation = "windchill"
                        color = '#0099CC'
                    [[[[[[heat]]]]]]
                        observation = "heatindex"
                        color = '#610000'

            [[[[wind]]]]
                label = 'Wind speed / Gust speed'
                [[[[[obs]]]]]
                    [[[[[[speed]]]]]]
                        observation = "windSpeed"
                    [[[[[[gust]]]]]]
                        observation = "windGust"

        [[[line]]]
            lineWidth = 2
            pointSize = 5
            isInteractive = True
            enablePoints = True
            enableCrosshair = True
            # @see https://github.com/plouc/nivo/blob/master/packages/line/index.d.ts#L144
            curve = "natural"
        [[[bar]]]
            enableLabel = False
            isInteractive = True
        [[[windDir]]]
            curve = "basis"
            lineWidth = 0
        [[[radiation]]]
            curve = "basis"
        [[[UV]]]
            curve = "step"
        [[[rainRate]]]
            curve = "linear"

        [[[heights]]]
            [[[[classic]]]]
                height = "220px"
                height_md = "300px"
                height_lg = "250px"
                height_xlg = "225px"
                height_max = "225px"
            [[[[alternative]]]]
                height = "220px"
                height_md = "325px"
                height_lg = "325px"
                height_xlg = "250px"
                height_max = "250px"

[CheetahGenerator]
    encoding = html_entities
    search_list_extensions = user.weewx_wdc.WdcGeneralUtil, user.weewx_wdc.WdcStatsUtil, user.weewx_wdc.WdcDiagramUtil, user.weewx_wdc.WdcCelestialUtil, user.weewx_wdc.WdcArchiveUtil, user.weewx_wdc.WdcTableUtil

    [[SummaryByMonth]]
        # Reports that summarize "by month"
        [[[NOAA_month]]]
            encoding = normalized_ascii
            template = NOAA/NOAA-%Y-%m.txt.tmpl
            #stale_age = 3600 # Every hour
        [[[summary_month]]]
            template = month-%Y-%m.html.tmpl
            #stale_age = 3600 # Every hour

    [[SummaryByYear]]
        # Reports that summarize "by year"
        [[[NOAA_year]]]
            encoding = normalized_ascii
            template = NOAA/NOAA-%Y.txt.tmpl
            #stale_age = 3600 # Every hour
        [[[summary_year]]]
            template = year-%Y.html.tmpl
            #stale_age = 3600 # Every hour

    # Reports that show statistics "to date", such as day-to-date,
    # week-to-date, month-to-date, etc.
    [[ToDate]]
        [[[day]]]
            template = index.html.tmpl

        [[[week]]]
            template = week.html.tmpl

        [[[month]]]
            template = month.html.tmpl

        [[[year]]]
            template = year.html.tmpl
            #stale_age = 3600 # Every hour

        [[[statistics]]]
            template = statistics.html.tmpl
            stale_age = 43200 # Twice a day

        [[[celestial]]]
            template = celestial.html.tmpl

    # Static pages, add as many as you want.
    [[Static]]
        #[[[about]]]
            #template = about.html.tmpl
            #title = About

[Units]
    [[TimeFormats]]
        # @see https://weewx.com/docs/customizing.htm#Units_TimeFormats
        day        = %X
        week       = %x
        month      = %x
        year       = %x
        rainyear   = %x
        current    = %x %X
        ephem_day  = %X
        ephem_year = %x
        stats      = %x %X

[CopyGenerator]
    copy_once = dist/main.js, dist/main.css, plotly-custom-build.min.js, favicon.ico, manifest.json, icon-192x192.png, icon-256x256.png, icon-384x384.png, icon-512x512.png, service-worker.js, offline.html
    # copy_always =

[Generators]
    generator_list = weewx.cheetahgenerator.CheetahGenerator, weewx.reportengine.CopyGenerator
```

### Extras

`github_link` Set to `False` to disable.

`radar_img` and `radar_url` Same as in the default Seasons Skin

### DisplayOptions

`layout` Switch between `classic` or `alternative`. See [Screenshots](#full-page) for comparison. [weewx-hbt.de](https://weewx-hbt.de) uses the alternative layout. The classic layout can be seen here: https://weewx-hbt.de/classic

`climatological_days` E.g. Rain days (days with precipitation) or Summer days (Temp > 25°C). Leave empty to disable. When activated a rain days calendar chart and an average temperature calendar chart are shown alongside.

`table_tile_observations` Defines which observations should be shown in the data table component.
Simply comment this out or leave empty to hide the tables at all pages:
`#table_tile_observations = outTemp, outHumidity, barometer, ...`

`stat_tile_observations` Define which observations should be shown in the stat tiles (at the top of each page). If you enable `windDir` or `windGustDir`, these will not be added as separate tiles (or rows in the classic layout), but be shown along with the corresponding `windSpeed` and `windGust`.

`diagram_tile_observations` Define which observations to show as diagrams. This can include definitions for combined diagrams. There are two different charts available for the wind direction: `windDir` will render a scatter diagram, `windRose` will render a windrose chart.

Combined diagrams (like Temperature and Dew point or Windchill and Heat index) need to be defined in the `[[diagrams]][[combined_observations]]` section like this:

For a combined diagram of Temperature and Dew point:

```
[[[tempdew]]]                           # 1
    label = 'Temperature / Dewpoint'    # 2
    pointSize = 3                       # 3
    curve = "linear"                    # 3
    [[[[obs]]]]                         # 4
        [[[[[outTemp]]]]]
            observation = "outTemp"     # 5
            aggregate_type = "avg"
        [[[[[dewpoint]]]]]
            observation = "dewpoint"    # 5
            aggregate_type = "avg"      # 6
            color = '#610000'           # 7
```

`# 1` Name of the combined diagram, needs to be the same as used in `diagram_tile_observations`.

`# 2` Label of the diagram.

`# 3` Any additional diagram config available (see [[[`diagrams`]]](#diagrams)).

`# 4` Under the key `obs` specify the observations to combine (The keys here are random and only used internally).

`# 5` Set the observation to show.

`# 6` Optionally, define the aggregate type (min, max, avg, sum)

`# 7` Optionally, define a colour.

`stat_tile_winddir_ordinal` Show ordinals (S, E, SE, etc.) on the wind direction stat tile.

`diagram_tile_winddir_ordinal` Show ordinals legend in wind direction diagram.

`windRose_colors` The skin uses six different scales for the windrose, each with its own colour, by default:

- ![#f3cec9](https://via.placeholder.com/15/f3cec9/f3cec9.png) `#f3cec9` for <= Beaufort 1
- ![#e7a4b6](https://via.placeholder.com/15/e7a4b6/e7a4b6.png) `#e7a4b6` for Beaufort 2
- ![#cd7eaf](https://via.placeholder.com/15/cd7eaf/cd7eaf.png) `#cd7eaf` for Beaufort 3
- ![#a262a9](https://via.placeholder.com/15/a262a9/a262a9.png) `#a262a9` for Beaufort 4
- ![#6f4d96](https://via.placeholder.com/15/6f4d96/6f4d96.png) `#6f4d96` for Beaufort 5
- ![#3d3b72](https://via.placeholder.com/15/3d3b72/3d3b72.png) `#3d3b72` for >= Beaufort 6

When changing the colours, you can also use rgb() values or just "red".

#### `[[diagrams]]`

Besides the `combined_observations`, you can configure the look of the diagrams in the skin in the `diagrams` section.

For general behaviour changes, use the options under `[[line]]` and `[[bar]]`:

```
[[[line]]]
    lineWidth = 2
    pointSize = 5
    isInteractive = True
    enablePoints = True
    enableCrosshair = True
    curve = "natural"
[[[bar]]]
    enableLabel = False
    isInteractive = True
```

`lineWidth` The line width (line diagrams)

`pointSize` The point size (line diagrams)

`isInteractive` Enable/disable interactive tooltips (line and bar)

`enablePoints` Show points at all (line diagrams)

`enableCrosshair` Show the crosshair on mouse over (line and bar)

`enableLabel` Show the value as label on the bars (bar)

`curve` Curve interpolation. One of basis, cardinal, catmullRom, linear, monotoneX, monotoneY, natural, step, stepAfter, stepBefore (line diagram)

You can configure every diagram under the given observation key like:

```
[[diagrams]]
    ...
    [[[windDir]]]
        curve = "basis"
    [[[radiation]]]
        curve = "basis"
        color = "black"
    [[[UV]]]
        curve = "step"
        lineWidth = 1
    [[[rainRate]]]
        curve = "linear"
        enablePoints = False
    [[[windSpeed]]]
        curve = "linear"
    [[[windGust]]]
        curve = "linear"
        isInteractive = False
```

`[[[heights]]]` Configure the height of the diagram tiles seperate for each layout, classic and alternative per screen size.

Breakpoints are:

md: > 672px <br/>
lg > 1056px <br/>
xlg > 1312px <br/>
max > 1920px <br/>

### Units

Under the `[[TimeFormats]]` key, you can specify the time formats used to format the headings of the pages. Like the heading "27.06.2022 07:55:00" (current = %x %X) on the index page. For more info see the [weewx documentation](https://weewx.com/docs/customizing.htm#Units_TimeFormats). The TimeFormat `stats` is used for the Min/Max date display in the stat tile and table.
