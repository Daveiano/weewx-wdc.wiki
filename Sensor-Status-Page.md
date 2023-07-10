You can optionaly enable a Sensor Status page to show metrics of your system (signal quality, battery voltages).

To enable it, uncomment the entry under `[CheetahGenerator]` in skin.conf:

```
[CheetahGenerator]
    ...
    [[ToDate]]
        ...
        [[[sensor_status]]]
            template = sensor-status.html.tmpl
```

<figure style="width:100%; display: block;">
<img src="https://public-images-social.s3.eu-west-1.amazonaws.com/Sensor-Status-Sensor-Stauts-page-2-firefox-linux.png" alt="Sensor Status Page" style="width:75%">
</figure>

The following configurations are available:

`sensor_stat_tile_observations` - Which observations to show as stat tiles.

`sensor_diagram_observations` - Which observations to show as diagrams.

`sensor_table_observations` - Which observations to show in the data-table (you can hide the table completly by uncommenting `sensor_table_observations`).

`sensor_battery_status` - Which battery status to show.

`sensor_diagram_period` - The time period (day, week, month or year) to use for the diagrams/table (the stat tiles always show the current value).

You can also add combined diagrams to the page by defining them in `[[diagrams]][[[combined_observations]]]`, see https://github.com/Daveiano/weewx-wdc/wiki/Configuration#combined-diagrams.

