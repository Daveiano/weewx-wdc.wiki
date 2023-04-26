## Changing the unit of an observation for the whole skin

If you want to change the unit of an observation not only for the charts, but also for the stat tiles and tables, you need to make an adjustment like this to your weewx.conf.

The example will change the unit of `rain` from cm to mm.

```
[StdReport]
    ....
    [[WdcReport]]
        skin = weewx-wdc
        enable = true
	unit_system = metric
        [[[Units]]]
            [[[[Groups]]]]
                group_rain = mm 
```

Other widespread changes are (from https://github.com/weewx/weewx/blob/master/weewx.conf#L258):

```
group_altitude     = meter              # Options are 'foot' or 'meter'
group_pressure     = mbar               # Options are 'inHg', 'mmHg', 'mbar', or 'hPa'
group_rain         = mm                 # Options are 'inch', 'cm', or 'mm'
group_rainrate     = mm_per_hour        # Options are 'inch_per_hour', 'cm_per_hour', or 'mm_per_hour'
group_temperature  = degree_C           # Options are 'degree_C', 'degree_F', or 'degree_K'
```

## Setting `HTML_ROOT` and `basePath`

The `HTML_ROOT` setting in weewx.conf sets the path for the generated files and images (where the files should be generated on the machine). The default is `/var/www/html/weewx/`. You can override the setting for the wdc skin by setting  the following: 

```
[StdReport]
    [[WdcReport]]
        skin = weewx-wdc
        enable = true
        HTML_ROOT = /var/www/html/weewx/wdc
```

This will generate all files to `/var/www/html/weewx/wdc`.

The `basePath` setting is only relevant if you are accessing the wdc skin in a subdirectory of your web-server. 

- if you are accessing the skin via https://your-web.server/ there is nothing to change for the `basePath`.
- if you are accessing the skin via https://your-web.server/wdc, you need to set `basePath = /wdc/`

More on `basePath` see here: https://github.com/Daveiano/weewx-wdc/wiki/Configuration#extras