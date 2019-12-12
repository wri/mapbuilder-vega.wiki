This page provides an overview of the country / national widgets which have been developed for MapBuilder. 

All widgets make use of the ArcGIS Proxy service developed in the GFW API, the proxy make calls to ArcGIS Server using the GFW geostore. The proxy fetches the geostore geometry, converts it ESRI JSON and projects it into Web Mercator projections and forwards the call to ArcGIS server. It returns the ArcGIS server response. In its current configuration, the proxy only supports making calls to the compute histogram endpoint in the GFW API. For more information on how to use the ArcGIS Proxy please consult the documentation on the proxy. https://github.com/gfw-api/arcgis-proxy

To date, the following custom country widgets have been developed. All country analysis on require that MapBuilder pass a geostore to analysis endpoint used in the vega. Thus, these analysis do not include any uiparams or params.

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