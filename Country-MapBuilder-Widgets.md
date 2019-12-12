This page provides an overview of the country / national widgets which have been developed for MapBuilder. 

All widgets make use of the ArcGIS Proxy service developed in the GFW API, the proxy make calls to ArcGIS Server using the GFW geostore. The proxy fetches the geostore geometry, converts it ESRI JSON and projects it into Web Mercator projections and forwards the call to ArcGIS server. It returns the ArcGIS server response. In its current configuration, the proxy only supports making calls to the compute histogram endpoint in the GFW API. For more information on how to use the ArcGIS Proxy please consult the documentation on the proxy. https://github.com/gfw-api/arcgis-proxy

All country analysis only require that MapBuilder pass a geostore to analysis endpoint used in the vega. Thus, these analysis do not include any uiparams or params. 

The tables below provide a summary of the country analysis which have been developed, the analysis name, and the Widget IDs for the Analysis and atlas where it the custom widget is used.

| Country      |Atlas| Analysis             | WidgetID |
| ----------- |---| --------------------- |----------|
| Liberia     |https://lbr.forest-atlas.org/| Land Cover Composition |f870684d-e59f-413e-b4e6-21dd52937244|
| Ethiopia  |http://eth.restorationatlas.org/| Land use-land cover in areas with combined potential|22aeebf0-d82c-4656-9cbe-6f1ac62c9006|
| Ethiopia  |http://eth.restorationatlas.org/| Slope in areas with combined potential|83ceb30a-ce4f-44e4-a3da-442008eb8979|
| Ethiopia  |http://eth.restorationatlas.org/| Population density in areas with combined potential|b5bd1739-12c6-4e12-8e6e-bba11034db57|
| Ethiopia  |http://eth.restorationatlas.org/|Tree cover in areas with combined potential|b1460ee1-bd54-4d61-a44c-5ca80b50c5e7|
| Ethiopia  |http://eth.restorationatlas.org/|Average annual rainfall in areas with combined potential|a329302f-a6a8-4f83-9258-802a0f0be401|
| Georgia  |https://atlas.mepa.gov.ge/|Aspect in Forested Areas|dc01a94a-58d5-4835-9277-7244399bece3|
| Georgia  |https://atlas.mepa.gov.ge/|Elevation in Forested Areas|e776d408-73a8-4674-b578-c3fbd479a3c9|
| Georgia  |https://atlas.mepa.gov.ge/|Slope in Forested Areas|814e4fd9-6b82-4482-95a2-ffb30935b577|
| Georgia  |https://atlas.mepa.gov.ge/|Hazard Risk in Forested Areas|f42aa3d7-d33b-4067-b2a6-5554e15092b1|
| Georgia  |https://atlas.mepa.gov.ge/|Tree Cover Loss by Dominant Driver|855691a2-6880-4e81-9da8-cd4fd61d6d38|

1) **Liberia:**
* Land Cover Composition

2) **Ethiopia** (Restoration Analysis)
* Total Area with combined potential
* Land use-land cover in areas with combined potential
* Slope in areas with combined potential
* Population density in areas with combined potential
* Tree cover in areas with combined potential
* Average annual rainfall in areas with combined potential

3) **Georgia:**
* Aspect in Forested Areas
* Elevation in Forested Areas
* Slope in Forested Areas
* Hazard Risk in Forested Areas
* Tree Cover Loss by Dominant Driver
