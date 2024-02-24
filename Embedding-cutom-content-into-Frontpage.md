The skin supports adding own custom content to the front page. You can add iFrames, images or videos, whatever you want - full HTML is supported here. Each layout (altervative and classic) provides different "Regions" to place the content.

Please add the templates named below into your weewx-wdc skin folder (see https://weewx.com/docs/5.0/usersguide/where/, it should be at e.g. `SKIN_ROOT/weewx-wdc/custom-content-top.inc`):

The snippets at https://github.com/Daveiano/weewx-wdc/wiki/Code-Snippets#basic-layouts can be used to structure these regions.

## Alternative layout

- `custom-content-top.inc` - This template is placed at the top of the page, above the stat tiles (or gauges).
- `custom-content-after-stat.inc` - This template is placed after the stat tiles and before the diagram tiles.
- `custom-content-bottom.inc` - This template is placed at the bottom of the page, below the table.

![Screenshot](https://public-images-social.s3.eu-west-1.amazonaws.com/wdc-custom-content-alternative.png?t=1)

## Classic layout

- `custom-content-left.inc` - This template is placed at the bottom left side of the page.
- `custom-content-top.inc` - This template is placed at the top of the page, above the stat tiles (or gauges).
- `custom-content-bottom.inc` - This template is placed at the bottom of the page, below the table.

![Screenshot](https://public-images-social.s3.eu-west-1.amazonaws.com/wdc-custom-content-classic.png)