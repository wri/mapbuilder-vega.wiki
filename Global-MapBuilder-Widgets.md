## Global MapBuilder Widgets

This page provides an overview of the global MapBuilder widget which are use to display the results of Global GFW Analysis. This widgets are used in the Base Configuration of MapBuilder, and in Forest Atlases. 


The tables below list the global MapBuilder widgets which are included in the Global folder of this repository. The table includes:

1) Widget name in this repository
2) A description of what the analysis is used for
3) The datasetID in API
4) The WidgetID in API
5) A link to the widget in the API
6) The analysis url used in the Vega
7) A list of parameters which must be passed from MapBuilder to the VEGA.
8) A working call to the analysis endpoint in the Resource Watch API, in which the necessary parameters have been added to the call.

#### Aggregated Annual Tree Cover Loss

This widget is used by MapBuilder to display results for aggregated tree cover loss and gain call. It requries that MapBuilder pass a tcd treshold, period, and geostore to the Vega Widget which will be apended to the Vega url analysis call.

| Widget Name     |totallossgain.json|
| -----------     |---|
| Description     |This widget is used to calculate aggregated tree cover loss|
| DatasetID       |a97036a8-5526-4b85-8ffb-9ee2cdd9b34a|
| WidgetID        |95c2c559-ca78-4b7a-b18b-7b2bca14ce83|
| API Widget Link |https://production-api.globalforestwatch.org/v1/dataset/a97036a8-5526-4b85-8ffb-9ee2cdd9b34a/widget/95c2c559-ca78-4b7a-b18b-7b2bca14ce83|
| VEGA Analysis Url|https://production-api.globalforestwatch.org/v1/umd-loss-gain?|
| Parameters to Pass|period,tresh,geostore|
| Analysis Endpoint |https://production-api.globalforestwatch.org/v1/umd-loss-gain?period=2001-01-01,2018-12-31&geostore=502aa120e1b3cf334a8312e232275a52&thresh=30|

#### Disagregated Annual Tree Cover Loss

This widget is used by MapBuilder to display results for tree cover loss analysis disaggregated by year. It requries that MapBuilder pass a tcd treshold, period, and geostore to the Vega Widget which will be apended to the Vega url analysis call.

| Widget Name     |annualtclloss.json|
| -----------     |---|
| Description     |This widget is used to calculate annual tree cover loss disaggregated by year|
| DatasetID       |a97036a8-5526-4b85-8ffb-9ee2cdd9b34a|
| WidgetID        |e53e541c-92cd-4b00-9aa7-2c7bb36d4697|
| API Widget Link |https://production-api.globalforestwatch.org/v1/dataset/a97036a8-5526-4b85-8ffb-9ee2cdd9b34a/widget/e53e541c-92cd-4b00-9aa7-2c7bb36d4697|
| VEGA Analysis Url|https://production-api.globalforestwatch.org/v1/umd-loss-gain?aggregate_values=false&table=true|
| Parameters to Pass|period,tresh,geostore|
| Analysis Endpoint |https://production-api.globalforestwatch.org/v1/umd-loss-gain?aggregate_values=false&table=true&period=2001-01-01,2018-12-31&geostore=eafd61c47ccfc34c39a390783fcbd302&thresh=30|

#### Carbon Emissions from Biomass Loss

This widget is used by MapBuilder to display results of the biomass loss analysis. It requries that MapBuilder pass a tcd treshold, period, and geostore to the Vega Widget which will be apended to the Vega url analysis call.

| Widget Name     |Carbon-Emissions.json|
| -----------     |---|
| Description     |This widget is used to calculate carbon emissions from above ground biomass loss|
| DatasetID       |ca7ddf2b-4c4b-485f-afe7-3c1d3eea0c1f|
| WidgetID        |ac38fdbd-fdb1-4d8e-9109-674013fb51a2|
| API Widget Link |https://production-api.globalforestwatch.org/v1/dataset/ca7ddf2b-4c4b-485f-afe7-3c1d3eea0c1f/widget/ac38fdbd-fdb1-4d8e-9109-674013fb51a2|
| VEGA Analysis Url|https://production-api.globalforestwatch.org/v2/biomass-loss?table=true|
| Parameters to Pass|period,tresh,geostore|
| Analysis Endpoint |https://production-api.globalforestwatch.org/v2/biomass-loss?table=true&period=2001-01-01,2018-12-31&geostore=18fe450d0cfd37754d61416e9113a9bd&thresh=30

#### Tree Cover Loss in Intact Forest Landscape

This widget is used by MapBuilder to calculate tree cover loss in Intact Forest Landscapes.It requries that MapBuilder pass a tcd treshold, period, geostore, and layer name to the Vega Widget which will be appended to the Vega url analysis call. The layername for this analysis should be `layer=ifl2000`.

| Widget Name     |IFLLoss.json|
| -----------     |---|
| Description     |This widget is used to calculate Annual Tree Cover Loss in Intact Forest Landscapes (IFL)|
| DatasetID       |d7287e09-77b5-4885-a88d-8df715cb7b67|
| WidgetID        |2083a1bc-440d-43fe-8b50-ff9918a37c57|
| API Widget Link |https://production-api.globalforestwatch.org/v1/dataset/d7287e09-77b5-4885-a88d-8df715cb7b67/widget/2083a1bc-440d-43fe-8b50-ff9918a37c57|
| VEGA Analysis Url|https://production-api.globalforestwatch.org/v1/loss-by-landcover?|
| Parameters to Pass|period,tresh,geostore,layer|
| Analysis Endpoint |https://api.resourcewatch.org/v1/widget/2083a1bc-440d-43fe-8b50-ff9918a37c57?period=2001-01-01,2018-12-31&geostore=30162bca77fb7d761578557e88fb9384&thresh=30&layer=ifl2000

#### Tree Cover Loss by Land Cover Class

This widget is used by MapBuilder to calculate tree cover loss by land cover class. It requires that MapBuilder pass a tcd treshold, period, geostore, and layer name to the Vega Widget which will be appended to the Vega url analysis call. This analysis calculates loss using the land cover classifications from 2000 as a baseline. Land cover data is provided by [ESA](https://maps.elie.ucl.ac.be/CCI/viewer/)and reclassified according to IPCC categories. The layername for this analysis should be `layer=gfw-landcover-2000`.

| Widget Name     |losslandcover.json|
| -----------     |---|
| Description     |This widget is used to calculate Annual Tree Cover Loss in Intact Forest Landscapes (IFL)|
| DatasetID       |aa640197-7d85-424f-be58-3ce7a44ea7b3|
| WidgetID        |31f78466-fc0b-42f9-a7ae-bea8559740d8|
| API Widget Link |https://production-api.globalforestwatch.org/v1/dataset/aa640197-7d85-424f-be58-3ce7a44ea7b3/widget/31f78466-fc0b-42f9-a7ae-bea8559740d8|
| VEGA Analysis Url|https://production-api.globalforestwatch.org/v1/loss-by-landcover?|
| Parameters to Pass|period,tresh,geostore,layer|
| Analysis Endpoint |https://production-api.globalforestwatch.org/v1/loss-by-landcover?period=2001-01-01,2018-12-31&geostore=30162bca77fb7d761578557e88fb9384&thresh=30&layer=gfw-landcover-2000

#### GLAD Alerts per month

This widget is used by MapBuilder to calculate the number of GLAD Alerts per month from 2016 - present. It requires that MapBuilder pass a geostore to the VEGA analysis url. This GLAD Alert widget is used in the base [MapBuilder Template](http://my.gfw-mapbuilder.org/v1.latest/) and for forest atlases countries where GLAD Alerts are only available from 2018 - 2019. 

| Widget Name     |Gladpermonth.json|
| -----------     |---|
| Description     |This widget is used to calculate the number of GLAD alerts occurring per month from 2016 - 2019|
| DatasetID       |4f633c1b-af4c-435a-af01-4bba913f5041|
| WidgetID        |0734ba0a-3a6c-4388-aa4a-5871791b1d1f|
| API Widget Link |https://production-api.globalforestwatch.org/v1/dataset/4f633c1b-af4c-435a-af01-4bba913f5041/widget/0734ba0a-3a6c-4388-aa4a-5871791b1d1f|
| VEGA Analysis Url|https://production-api.globalforestwatch.org/v1/glad-alerts?period=2016-01-01,2019-12-31&aggregate_values=true&aggregate_by=month|
| Parameters to Pass|geostore|
| Analysis Endpoint |https://production-api.globalforestwatch.org/v1/glad-alerts?period=2016-01-01,2019-12-31&aggregate_values=true&aggregate_by=month&geostore=30162bca77fb7d761578557e88fb9384

#### GLAD Alerts per month average

This widget is used by MapBuilder to calculate the number of GLAD Alerts per month. It requires that MapBuilder pass a geostore to the VEGA analysis url. This GLAD Alert widget is used for forest atlases countries where GLAD Alerts are available for 2015 - 2019 (i.e: Central Africa Congo Basin & Brazil).

| Widget Name     |GLADpermonthav.json|
| -----------     |---|
| Description     |This widget is used to calculate the number of GLAD alerts occurring per month in the past 2 years and compares the number of alerts to the historical average (2015 - 2019)|
| DatasetID       |4f633c1b-af4c-435a-af01-4bba913f5041|
| WidgetID        |0734ba0a-3a6c-4388-aa4a-5871791b1d1f|
| API Widget Link |https://production-api.globalforestwatch.org/v1/dataset/4f633c1b-af4c-435a-af01-4bba913f5041/widget/0734ba0a-3a6c-4388-aa4a-5871791b1d1f|
| VEGA Analysis Url|https://production-api.globalforestwatch.org/v1/glad-alerts?period=2016-01-01,2019-12-31&aggregate_values=true&aggregate_by=month|
| Parameters to Pass|geostore|
| Analysis Endpoint |https://production-api.globalforestwatch.org/v1/glad-alerts?period=2016-01-01,2019-12-31&aggregate_values=true&aggregate_by=month&geostore=30162bca77fb7d761578557e88fb9384

#### GLAD Alerts Badge

This widget is used by MapBuilder to calculate the total number of GLAD Alerts occurring between the analysis dates you select. It requires that MapBuilder pass a geostore & analysis period to the vega analysis url.

| Widget Name     |GLAD_Badge.json|
| -----------     |---|
| Description     |This widget is used to calculate the total number of GLAD alerts occurring within a selected time period|
| DatasetID       |4f633c1b-af4c-435a-af01-4bba913f5041|
| WidgetID        |16ff6282-8ceb-4055-938a-43726a62b205|
| API Widget Link |https://production-api.globalforestwatch.org/v1/dataset/4f633c1b-af4c-435a-af01-4bba913f5041/widget/16ff6282-8ceb-4055-938a-43726a62b205|
| VEGA Analysis Url|https://production-api.globalforestwatch.org/v1/glad-alerts?aggregate_values=true&aggregate_by=day|
| Parameters to Pass|geostore|
| Analysis Endpoint |https://production-api.globalforestwatch.org/v1/glad-alerts?aggregate_values=true&aggregate_by=day&period=2018-01-01,2019-10-10&geostore=e3fcfa3615dde6e1d7af68364f5c37bf

#### VIIRS Active Fires

This widget calculates the number of fires occurring in the past 7 days in your area of interest. It requires that MapBuilder pass a geostore to the analysis endpoint.

| Widget Name     |Fires_Analysis.json|
| -----------     |---|
| Description     |This widget is used to calculate the total number of fires occurring in the past 7 days in your area of interest|
| DatasetID       |3011713e-0812-4b55-853e-88613a78216f|
| WidgetID        |15d696f96-e6c7-4323-8bda-4c99cd6b0cb4|
| API Widget Link |https://production-api.globalforestwatch.org/v1/dataset/3011713e-0812-4b55-853e-88613a78216f/widget/5d696f96-e6c7-4323-8bda-4c99cd6b0cb4|
| VEGA Analysis Url|https://production-api.globalforestwatch.org/v1/viirs-active-fires?period=2018-01-01%2C2028-11-17|
| Parameters to Pass|geostore|
| Analysis Endpoint |https://production-api.globalforestwatch.org/v1/viirs-active-fires?period=2018-01-01%2C2028-11-17&geostore=e681dbf977e74062421db20b9cb05330

#### Land Cover Composition

This widget is used by MapBuilder to calculate the land cover composition for an areas. It requires that MapBuilder pass a layer and geostore to the Vega Widget which will appended to the Vega url analysis call. This analysis calculates land cover composition based on the year 2015. Land cover data is provided by [ESA](https://maps.elie.ucl.ac.be/CCI/viewer/)and reclassified according to IPCC categories. The layername for this analysis should be `layer=gfw-landcover-2015`.

| Widget Name     |landcover.json|
| -----------     |---|
| Description     |This widget is used to calculate the land cover composition for your area of interest|
| DatasetID       |4f633c1b-af4c-435a-af01-4bba913f5041|
| WidgetID        |0734ba0a-3a6c-4388-aa4a-5871791b1d1f|
| API Widget Link |https://production-api.globalforestwatch.org/v1/dataset/4f633c1b-af4c-435a-af01-4bba913f5041/widget/0734ba0a-3a6c-4388-aa4a-5871791b1d1f|
| VEGA Analysis Url|https://production-api.globalforestwatch.org/v1/landcover?layer=gfw-landcover-2015|
| Parameters to Pass|geostore, layer|
| Analysis Endpoint |https://production-api.globalforestwatch.org/v1/landcover?geostore=e681dbf977e74062421db20b9cb05330&layer=gfw-landcover-2015

