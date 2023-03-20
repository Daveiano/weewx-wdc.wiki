The skin provides Support for embedding a radar image/iFrame and also the possibility to embed one to four images/iFrames (free HTML allowed) from external devices, for example webcams or from external services (via iFrame).

The radar can be changed via the `radar_html` key, see https://github.com/Daveiano/weewx-wdc/wiki/Configuration#extras

For your Webcams (externals) use the the keys `external_1` to `external_4` in `[Extras]`:

```
[[external_1]]
    source = '<img src="http://your-server.com/uploads/webcam01.jpg" />'
    title = Webcam 1
    title_long = "Webcam 1, facing North"

[[external_2]]
    source = '<img src="http://your-server.com/uploads/webcam02.jpg" />'
    title = Webcam 2
    title_long = "Webcam 2, facing South"

[[external_3]]
    source = '<img src="http://your-server.com/uploads/webcam01.gif" />'
    title = Webcam 1
    title_long = "Webcam 1, Timelapse"

[[external_4]]
    source = '<img src="http://your-server.com/uploads/webcam02.gif" />'
    title = Webcam 2
    title_long = "Webcam 2, Timelapse"
```

`source` is meant to accept raw html

When enabling an external, a Tab switcher is shown on the front page to switch between radar and externals:

<figure>
<img src="https://public-images-social.s3.eu-west-1.amazonaws.com/weewx-wdc-webcam-tabs.png" alt="Externals Tabs" style="width:50%">
</figure>

## Webcams/Externals Page

You can also enable a seperate "Webcams/Externals" Page. To do so, un-comment the entry under `[CheetahGenerator][[Static]]`:

```
[[[externals]]]
    template = externals.html.tmpl
    title = Webcams/Externals
```

This will generate a simple page with a 2-Column layout to show your webcams. For help on cusomizing this page, please have a look at https://github.com/Daveiano/weewx-wdc/wiki/Code-Snippets#basic-layouts