Click [here](https://github.com/wri/mapbuilder-vega/wiki/Global-MapBuilder-Widgets) for more information on MapBuilder Global Analysis widgets.

The section below highlights best practices for building Vega Widgets using MapBuilder. All Vega widgets included in MapBuilder should support dynamic resizing based on the height and width of the vega since widgets are dynamically resized in the MapBuilder report.

All MapBuilder should include the following rules:

* `"autosize":"fit"`
* `"background":"white"`
* `"width":"240px"` (the width should not be larger than 290px as this will result in the widget overrunning the layer panel. 
* `"height":"300px"` (the height should not be larger than 290px as this will also result in the widget not fitting properly in the layer panel. B
* `"padding":"2px"` (all widgets should include at least 2px of padding)

Below is an example configuration for the widget:

```.json
"width": 240,
"height": 340,
"padding":2,
"background": "white",
"autosize":"fit"
```


Documentation on custom widgets and best practices for creating widgets in MapBuilder is coming soon.
