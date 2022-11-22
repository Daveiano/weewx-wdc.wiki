First, install the weewx-forecast extension. I am personally not using the original extension https://github.com/matthewwall/weewx-forecast,
but a fork of it: https://github.com/chaunceygardiner/weewx-forecast. The original produced an error for me preventing it to work (https://github.com/matthewwall/weewx-forecast/issues/7).

For help on configuring the extension, see https://github.com/chaunceygardiner/weewx-forecast.

Then, add `user.forecast.ForecastVariables` to `[CheetahGenerator].search_list_extensions` in weewx-wdc skin.conf.

It should look like this

```
...
[CheetahGenerator]
    encoding = html_entities
    search_list_extensions = user.weewx_wdc.WdcGeneralUtil, user.weewx_wdc.WdcStatsUtil, user.weewx_wdc.WdcDiagramUtil, user.weewx_wdc.WdcCelestialUtil, user.weewx_wdc.WdcArchiveUtil, user.weewx_wdc.WdcTableUtil, user.weewx_wdc.WdcForecastUtil, user.forecast.ForecastVariables
...
```

## Configuration

Located in skin.conf, section `[Extras]`:

`forecast_zambretti` Enable/Disable Zambretti forecast.

`forecast_table_settings` Predefined and tested configuration values for the forecast table template (the descriptions are partly taken from https://github.com/matthewwall/weewx-forecast/blob/master/skins/forecast/forecast_table.inc):

|                   |                                                                                                                           |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------- |
| `source=WU`       | **Important:** Please set `source` to your used forecast source (NWS, WU, OWM, UKMO, Aeris, DS).                          |
| `num_periods=72`  | How many forecast periods should be considered? This will only be used together with the `show_hourly` option. Eg. WU provides two periods per day: 07:00 and 19:00, while OWM provides a 3-hour forecast, so 8 periods per day. This setting controls how many hourly forecast periods are shown.  |
| `num_days=5`      | If number of days is specified, then display up to that many days (only for the daily forecast, not the hourly forecast)                                                        |
| `show_legend=1`   | Show the legend column?                                                                                                   |
| `show_hourly=1`   | Show a hourly forecast (WU only supports forecasts for 19:00 and 07:00, while eg. OWM supports 3-hourly forecasts)        |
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
| `show_precip=1`   | Show the precipitation?                                                                                                  |

<figure style="width:100%; display: block;">
<img src="https://raw.githubusercontent.com/Daveiano/weewx-wdc/3.x/test/e2e-tests/forecast/forecast-front.png" alt="DWD-Icons" style="width:75%">
<figcaption align="left"><br/><b>Forecast with WU and Zambretti</b></figcaption>
</figure>