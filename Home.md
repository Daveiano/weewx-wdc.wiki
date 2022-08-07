Welcome to the weewx-wdc wiki!

Feel free to open a new issue if any topic is not yet covered.

## FAQ

**Q: The graphs are showing very odd lines**

**A:** This most likely is because your data is not continuous. For example, if using a weewx test system which is only occasional started with the simulator driver. This results in "holes in the data". The default `curve` type `natural` interpolates this in some "special way". This problem should be solved once your station gathers data continuously. Another way to change this is by changing the `curve` of the chart, see https://github.com/Daveiano/weewx-wdc/wiki/Configuration#diagrams

For more info about this, see here https://github.com/Daveiano/weewx-wdc/issues/41