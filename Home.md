The section below highlights best practices for building Vega Widgets using MapBuilder. All Vega widgets included in MapBuilder should support dynamic resizing based on the height and width of the vega since widgets are dynamically resized in the MapBuilder report.

## General Specification Settings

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

Click [here](https://github.com/wri/mapbuilder-vega/wiki/Global-MapBuilder-Widgets) for more information on MapBuilder Global Analysis widgets.

## Signals

MapBuilder uses signals to support translations of widgets into Multiple languages. MapBuilder passes a language value to to language signal in a widget. Thus, if you wish to translate your widget into multiple languages you must include a `signal` named `language`. Below is an example of such a signal. The

```JSON
    {
      "name": "language",
      "value": "en",
      "bind": {
        "input": "hidden",
        "name":" ",
        "options": [
          "fr",
          "ka",
          "es",
          "en",
          "pt",
          "zh",
          "id"
        ]
      }
    }
```

