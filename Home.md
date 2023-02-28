Welcome to the weewx-wdc wiki!

Feel free to open a new [issue](https://github.com/Daveiano/weewx-wdc/issues) or start a new [discussion](https://github.com/Daveiano/weewx-wdc/discussions) if any topic is not yet covered.

## Installation and Update

Please have a look at the readme for [Installation](https://github.com/Daveiano/weewx-wdc#installation) and [Update](https://github.com/Daveiano/weewx-wdc#updating-the-skin) instructions.

For a complete list of all changes see the [changelog](https://github.com/Daveiano/weewx-wdc/blob/2.x/changelog.md)

## Links

[WDC Skin Google Group post](https://groups.google.com/g/weewx-user/c/sDK4kzO4vBw)

## FAQ

**Q: "WeeWX uptime" and "Server uptime" are showing as `$station.uptime.long_form` and `$station.os_uptime.long_form`**

**A:** You are using a WeeWX version prior to V4.10. There are two options: Update WeeWX to the latest version or change `$station.uptime.long_form` and `$station.os_uptime.long_form` to `$station.uptime` and `$station.os_uptime` in [includes/footer.inc](https://github.com/Daveiano/weewx-wdc/blob/3.x/skins/weewx-wdc/includes/footer.inc#L10). For more information please have a look at the [WeeWX Upgrade guide](http://www.weewx.com/docs/upgrading.htm#Breaking_changes_for_skins_that_use_delta_times).

---

**Q: The graphs are showing very odd lines**

**A:** This is likely because your data is not continuous. For example, if using a weewx test system which is only occasionally started with the simulator driver. This results in "holes in the data". The default `curve` type `natural` interpolates this in some "special way". This problem should be solved once your station gathers data continuously. Another way to change this is by changing the `curve` of the chart, see https://github.com/Daveiano/weewx-wdc/wiki/Configuration#diagrams

For more info about this, see here https://github.com/Daveiano/weewx-wdc/issues/41

---

**Q: The labels of the combined diagrams "Temperature / Dewpoint" or "Windchill / Heatindex" are not translated.**

**A:** The labels of combined diagrams are set static in the skin.conf. If you want these to be translated, you need to update the skin.conf, see https://github.com/Daveiano/weewx-wdc/wiki/Configuration#combined-diagrams.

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