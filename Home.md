Welcome to the weewx-wdc wiki!

Feel free to open a new [issue](https://github.com/Daveiano/weewx-wdc/issues) or start a new [discussion](https://github.com/Daveiano/weewx-wdc/discussions) if any topic is not yet covered.

## Installation and Update

Please have a look at the readme for [Installation](https://github.com/Daveiano/weewx-wdc#installation) and [Update](https://github.com/Daveiano/weewx-wdc#updating-the-skin) instructions.

For a complete list of all changes see the [changelog](https://github.com/Daveiano/weewx-wdc/blob/3.x/changelog.md)

## Links

[WDC Skin Google Group post](https://groups.google.com/g/weewx-user/c/sDK4kzO4vBw)

## FAQ

**Q:** The Pages are white, only the header and the sidebar are visible but look strange.

**A:** Most likely your weewx web root is not at the root of your webserver, so eg. you are accessing your report via  something like `http://host/weewx`. In this case you need to set your `base_path` in the skin.conf accordingly:

`base_path = /weewx/`

Without, your reports will look like this:

![224643020-04e6b2e3-7127-4bd6-b6e6-d10ab2240edf](https://user-images.githubusercontent.com/3184897/224839870-a94a665f-9bf7-4ec0-a4e4-17450c266d2b.png)

More info [here](https://github.com/Daveiano/weewx-wdc/wiki/WeeWX-related#setting-html_root-and-basepath).

---

**Q: "WeeWX uptime" and "Server uptime" are showing as `$station.uptime.long_form` and `$station.os_uptime.long_form`**

**A:** You are using a WeeWX version prior to V4.10. There are two options: Update WeeWX to the latest version or change `$station.uptime.long_form` and `$station.os_uptime.long_form` to `$station.uptime` and `$station.os_uptime` in [includes/footer.inc](https://github.com/Daveiano/weewx-wdc/blob/3.x/skins/weewx-wdc/includes/footer.inc#L10). For more information please have a look at the [WeeWX Upgrade guide](http://www.weewx.com/docs/upgrading.htm#Breaking_changes_for_skins_that_use_delta_times).

---

**Q: The graphs are showing very odd lines**

**A:** This is likely because your data is not continuous. For example, if using a weewx test system which is only occasionally started with the simulator driver. This results in "holes in the data". The default `curve` type `natural` interpolates this in some "special way". This problem should be solved once your station gathers data continuously. Another way to change this is by changing the `curve` of the chart, see https://github.com/Daveiano/weewx-wdc/wiki/Configuration#diagrams

For more info about this, see here https://github.com/Daveiano/weewx-wdc/issues/41

---

**Q: Iam using pressure with inHg units and the diagram looks like a straight line**

**A:** You need to change the default `yScaleOffset` for the pressure (observations pressure, barometer, altimeter) in the skin.conf. Something like `0.1` should be a good value for that:

  ```
  [[[pressure]]]
     yScaleOffset = 0.1
  [[[barometer]]]
     yScaleOffset = 0.1
  [[[altimeter]]]
     yScaleOffset = 0.1
  ```

---

**Q: Why don’t the WDC statistics page (and day/month archive pages) update right after I change settings/templates?**

**A:** WeeWX may skip regenerating existing output unless it’s considered “stale” (older than `stale_age`) or missing; with `stale_age = 43200`, statistics.html may only rebuild about twice a day. Historical day/month archive files also often won’t be touched again once the period is in the past (no underlying data changes), so template/setting changes won’t show up until you delete the affected HTML files and run a report. To force an update: delete the relevant output file(s) and run `weectl report run`.