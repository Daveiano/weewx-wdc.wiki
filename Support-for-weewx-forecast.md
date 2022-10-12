First, install the weewx-forecast extension. I am personally not using the original extension https://github.com/matthewwall/weewx-forecast,
but a fork of it: https://github.com/chaunceygardiner/weewx-forecast. The original produced an error for me preventing it to work (https://github.com/matthewwall/weewx-forecast/issues/7).
![dwd-forecast-dwd-icons](https://user-images.githubusercontent.com/3184897/195224350-227b9a02-1875-4f3b-85a1-df1c15b72c67.png)

For help on configuring the extension, see https://github.com/chaunceygardiner/weewx-forecast.

Then, add `user.forecast.ForecastVariables` and `user.weewx_wdc_forecast.WdcForecastUtil` to `[CheetahGenerator].search_list_extensions` in weewx-wdc skin.conf.

It should look like this

```
...
[CheetahGenerator]
    encoding = html_entities
    search_list_extensions = user.weewx_wdc.WdcGeneralUtil, user.weewx_wdc.WdcStatsUtil, user.weewx_wdc.WdcDiagramUtil, user.weewx_wdc.WdcCelestialUtil, user.weewx_wdc.WdcArchiveUtil, user.weewx_wdc.WdcTableUtil, user.weewx_wdc_forecast.WdcForecastUtil, user.forecast.ForecastVariables
...
```

## Configuration

Located in skin.conf, section `[Extras]`:

`forecast_zambretti` Enable/Disable Zambretti forecast.

`forecast_table_settings` Predefined and tested configuration values for the forecast table template (the descriptions are partly taken from https://github.com/matthewwall/weewx-forecast/blob/master/skins/forecast/forecast_table.inc):

|                   |                                                                                                                           |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------- |
| `source=WU`       | **Important:** Please set `source` to your used forecast source (NWS, WU, OWM, UKMO, Aeris, DS).                          |
| `num_periods=72`  | How many forecast periods should be considered? Up to 40 for NWS, up to 240 for WU. More periods take longer to generate. |
| `num_days=5`      | If number of days is specified, then display up to that many days                                                         |
| `show_legend=1`   | Show the legend column?                                                                                                   |
| `show_hourly=0`   | Not yet supported.                                                                                                        |
| `show_day=1`      | Show the day (Mon, Tue, Wed, ...)?                                                                                        |
| `show_date=1`     | show the date (02 Aug, 03 Aug, 04 Aug, ...)?                                                                              |
| `show_outlook=1`  | Show the outlook icon?                                                                                                    |
| `show_temp=1`     | Show the temperature?                                                                                                     |
| `show_dewpoint=0` | Show the dew point?                                                                                                       |
| `show_humidity=0` | Show the humidity?                                                                                                        |
| `show_wind=1`     | Show the wind speed?                                                                                                      |
| `show_tides=0`    | Show the tides?                                                                                                           |
| `show_sun=1`      | Show sunrise and sunset?                                                                                                  |
| `show_moon=1`     | Show moonrise and moonset?                                                                                                |
| `show_pop=1`      | Show the probability of precipitation?                                                                                    |
| `show_precip=1`   | Show the precipitation?                                                                                                   |
| `show_obvis=0`    | Not yet supported.                                                                                                        |

`show_hourly` and `show_obvis` are not yet supported.