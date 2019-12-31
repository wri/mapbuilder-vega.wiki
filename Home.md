For general documentation and guidance on Vega please consult the [vega documentation](https://vega.github.io/vega/docs/). The Vega github also includes a built in [editor](https://vega.github.io/editor/#/) which is helpful for developing widgets.

You can also find working examples of Vegas used in MapBuilder in this repository. To use the widgets in this repository in the editor you will need copy the configuration and then make sure you append the appropriate parameters to the url in order to get a working call to the API. Documentation on the parameters to pass for each widget is available here:

* Global MapBuilder Widgets: [https://github.com/wri/mapbuilder-vega/wiki/Global-MapBuilder-Widgets](https://github.com/wri/mapbuilder-vega/wiki/Global-MapBuilder-Widgets)

The section below highlights best practices for building Vega Widgets using MapBuilder. All Vega widgets included in MapBuilder should support dynamic resizing based on the height and width of the vega since widgets are dynamically resized in the MapBuilder report. MapBuilder also support translating widget by using a language signal.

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

## Signals / Translations

MapBuilder uses [signal](https://vega.github.io/vega/docs/signals/) to support translations of widgets into Multiple languages. MapBuilder passes a language value to the language signal in a widget. Thus, if you wish to translate your widget into multiple languages you must include a `signal` named `language`. Below is an example of such a signal. The input for the signal should always be set to `hidden`so that is not visible and the language signal should include a bind which specifies the supported languages. The name for the bind should also be set to `" "`. This will ensure that the bind is not visible in the widget.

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

The language should flow down and cause the other components of the widget to be translated. For example, I could have x-axis and y-axis labels signals which are dependent on my signal as shown below:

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
    },
    {
      "name": "ylabel",
      "value": "Gross carbon emissions (t CO2)",
      "update":"if(language=='en','Gross carbon emissions (t CO2)', if(language=='fr','Émissions brutes de carbone (en tonnes de CO2)',if(language=='es','Emisiones de carbono brutas (t CO2)',if(language=='pt','Emissões de carbono brutas (CO₂ t)',if(language=='ka','ნახშირის საერთო ემისია (ტ CO2)',if(language=='zh','总碳排放量 (t吨 二氧化碳 CO2)','Emisi karbon kotor (t CO2)'))))))"
    },
    {
      "name": "xlabel",
      "value": "Year",
      "update": "if(language=='en','Year', if(language=='fr','Année',if(language=='es','Año',if(language=='pt','Ano',if(language=='ka','წელი',if(language=='zh','年','Tahun'))))))"
    }
```
You can also use the language signal to make a tooltip available in multiple languages as shown below, by using nested if statements. 

```JSON
"tooltip": {"signal": "if(language=='en',datum.en + ' : ' + format(datum.result, ',.0f') + ' ha',if(language=='fr',datum.fr + ' : ' + format(datum.result, ',.0f') + ' ha',if(language=='es',datum.es + ' : ' + format(datum.result, ',.0f') + ' ha',if(language=='pt',datum.pt + ' : ' + format(datum.result, ',.0f') + ' ha',if(language=='ka',datum.ka + ' : ' + format(datum.result, ',.0f') + ' ha',if(language=='id',datum.id + ' : ' + format(datum.result, ',.0f') + ' ha',datum.zh + ' : ' + format(datum.result, ',.0f') + ' ha'))))))"}
```

## Resizing Widgets

The section below highlights best practices for ensuring that widgets dynamically resize in reports. It is important to make sure the height and width of the marks used in your widget is not hard-coded in order to allow for resizing. The sections highlight best practices for ensuring that pie, bar, line, and badge charts resize appropriately. 

### Bar & Line

For bar and line charts the default settings available in the [Vega Examples](https://vega.github.io/vega/examples/) support dynamic resizing of charts. Please ensure that the chart is set so that the [Scale ranges](https://vega.github.io/vega/docs/scales/#range) are configured to `width` or `height`. This will ensure that the axes size is equal to width of the vega and will resize when the width is changed. 

An example of this is shown below: 

```JSON
       "scales": [
        {
            "name": "x",
            "type": "band",
            "range": "width",
            "domain": {
                "data": "table",
                "field": "year"
            },
            "padding": 0.3
        },
        {
            "name": "y",
            "type": "linear",
            "range": "height",
            "domain": {
                "data": "table",
                "field": "co2LossByYear"
            }
        }
    ],
    "axes": [
        {
            "orient": "bottom",
            "scale": "x",
            "labelBound": true,
            "labelAngle": -90,
            "labelAlign": "right",
            "labelBaseline":"middle"
        },
        {
            "orient": "left",
            "scale": "y",
            "tickCount": 5,
            "format": ",.0f",
            "grid":true,
            "gridOpacity":0.6
        }
    ]
```

Other working examples are available on the Vega github:

* Bar chart: https://vega.github.io/vega/examples/bar-chart/
* Stacked bar chart: https://vega.github.io/vega/examples/stacked-bar-chart/
* Grouped bar chart: https://vega.github.io/vega/examples/grouped-bar-chart/
* Line chart: https://vega.github.io/vega/examples/line-chart/

## Pie charts

In order for a pie chart to resize dynamically the values of the `"x"`, `"y"` and `"outerRadius"` for the [arc](https://vega.github.io/vega/docs/marks/arc/) mark should be based on a signal which references the width and height of the chart. In the example below, the `"x"`, `"y"` and `"outerRadius"` marks are equal to the width or height divided by 2.

```JSON
[
    {
      "type": "arc",
      "from": {"data": "table_viz"},
      "encode": {
        "enter": {
          "fill": {"scale": "color", "field": {"signal": "language"}},
          "x": { "signal":"width / 2"},
          "stroke": {"value": "white"},
          "strokewidth": {"value": 0.5},
          "y": { "signal":"height / 2"},
          "startAngle": {"field": "startAngle"},
          "endAngle": {"field": "endAngle"},
          "outerRadius":{ "signal":"height / 2"}
      }}}]
```

## Badge charts

Badge charts typically include a rectangle marks and text marks. In order to allow for dynamic resizing, the positioning of the marks (`x` and `y`) should always be based on a signal which references the `width` or `height` of the chart. Note the signal should only include division and should not include addition. Using division will ensure that the positioning is proportional to the width and height of the widget. 

An example of this for the fires badge chart used in MapBuilder is shown below:

```JSON
"marks": [
{
"type": "rect",
"encode": {
"enter": {
"y": {
"signal": "height/7"
},
"height": {
"signal": "height/1.2"
},
"width": {
"signal": "width/1.2"
},
"x": {
"signal": "width/13"
},
"stroke": {
"value": "#F0AB00"
},
"fill": {
"value": "white"
},
"strokeWidth": {
"value": 4
}
}
}
},
{
"type": "text",
"from": {
"data": "table"
},
"encode": {
"enter": {
"x": {
"signal": "width/2"
},
"y": {
"signal": "height/1.7"
},
"align": {
"value": "center"
},
"baseline": {
"value": "middle"
},
"text": {
"signal": "fires"
},
"fontSize": {
"value": 17
}
}
}
},
{
"type": "text",
"from": {
"data": "table"
},
"encode": {
"enter": {
"x": {
"signal": "width/2"
},
"y": {
"signal": "height/1.3"
},
"align": {
"value": "center"
},
"baseline": {
"value": "middle"
},
"text": {
"signal": "days"
},
"fontSize": {
"value": 17
}
}
}
},
{
"type": "text",
"from": {
"data": "table"
},
"encode": {
"enter": {
"x": {
"signal": "width/2"
},
"y": {
"signal": "height/2.7"
},
"align": {
"value": "center"
},
"fontSize": {
"value": 40
},
"fontWeight": {
"value": "bold"
},
"baseline": {
"value": "middle"
},
"text": {
"field": "fire_count"
},
"fill": {
"value": "#E94E02"
}
}
}
}
]
```

## Other Notes 

**IMPORTANT**: In order to allow for the translation of text content in widgets (i.e: months of the year) a month lookup table is used, and the widgets lookup the name of the month in the appropriate language based on the language signal which is used. For an example of this, consult the GLAD Alerts per month & GLAD Alerts per month average widgets. 

**IMPORTANT**: The current design of the GLAD Alerts per month & GLAD Alerts per month average widgets require that they be updated on an annual basis in order to render correctly and show data for a new year. At the start of a new year, the following updates need to be made:

* Adjust the url to include an additional year of data (i.e: adjust the end date parameter for the period to 2020-12-31, instead of 2019-12-31. 

* The year lookup tables will need to be revised so that they include additional years of data. The GLAD Alerts per month average widget shows the past two years of GLAD alerts as lines, while the GLAD Alerts per month widget shows the past four years of alerts.

* The symbol and line marks need to be revised such that the data for the most recent year uses a thicker line (i.e: 2020 is a thicker line. This is done using a signal for the strokewidth of the line marks & size of the point marks

* In the average chart, the table_av table should be revised to only include data for the current year and previous year. This is done by modifying the filter transformation which removes all data except for the data for the past two years

**IMPORTANT**: VEGA assumes that months of the year use a 0 based scale (0-11) scale for values. However, the GLAD response from the API uses the values 1 – 12 to represent months. For an example, see the month field is this call to the API, which uses a 1 to represent January. To account for this, a VEGA transformation is used on the data in which we subtract 1 from the month in order to convert the months to a 0 – 11 scale. This is used in both the GLAD Alerts per month & GLAD Alerts per month average.
