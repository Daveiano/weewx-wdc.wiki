Welcome to the weewx-wdc wiki!

Feel free to open a new [issue](https://github.com/Daveiano/weewx-wdc/issues) or start a new [discussion](https://github.com/Daveiano/weewx-wdc/discussions) if any topic is not yet covered.

## Installation and Update

Please have a look at the readme for [Installation](https://github.com/Daveiano/weewx-wdc#installation) and [Update](https://github.com/Daveiano/weewx-wdc#updating-the-skin) instructions.

For a complete list of all changes see the [changelog](https://github.com/Daveiano/weewx-wdc/blob/2.x/changelog.md)

## Links

[WDC Skin Google Group post](https://groups.google.com/g/weewx-user/c/sDK4kzO4vBw)

## FAQ

**Q: The graphs are showing very odd lines**

**A:** This most likely is because your data is not continuous. For example, if using a weewx test system which is only occasional started with the simulator driver. This results in "holes in the data". The default `curve` type `natural` interpolates this in some "special way". This problem should be solved once your station gathers data continuously. Another way to change this is by changing the `curve` of the chart, see https://github.com/Daveiano/weewx-wdc/wiki/Configuration#diagrams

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