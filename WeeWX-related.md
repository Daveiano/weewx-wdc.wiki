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