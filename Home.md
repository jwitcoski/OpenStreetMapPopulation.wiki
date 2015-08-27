Welcome to the OpenStreetMapPopulation wiki!

# [Project Page](http://jwitcoski.github.io/OpenStreetMapPopulation/)

Steps to complete project

## 1. Open a OpenStreetMap Map

[Mapbox tutorial](https://www.mapbox.com/mapbox.js/example/v1.0.0/)

Get the Bounds of the map
`getBounds() `

## 2. Count the Number of Buildings in OpenStreetMap
[TurfJS Count API](http://turfjs.org/static/docs/module-turf_count.html)

Overpass Query for the different types of buildings

Buildings that are not other categories listed:

`(`
  `// query part for: “Building”`
  `way["building"]["building"!="house"]["building"!="residential"]["building"!="apartments"]["building"!="commercial"]["building"!="industrial"]({{bbox}});`
  `relation["building"]["building"!="house"]["building"!="residential"]["building"!="apartments"]["building"!="commercial"]["building"!="industrial"]({{bbox}});`
`);`

Houses

`(`
  `// query part for: “House”`
  `node["building"="house"]({{bbox}});`
  `way["building"="house"]({{bbox}});`
  `relation["building"="house"]({{bbox}});`
`);`

Residential

`(`
  `// query part for: “building=residential”`
  `node["building"="residential"]({{bbox}});`
  `way["building"="residential"]({{bbox}});`
  `relation["building"="residential"]({{bbox}});`
`);`

Apartments

`(`
  `// query part for: “building=apartments”`
  `node["building"="apartments"]({{bbox}});`
  `way["building"="apartments"]({{bbox}});`
  `relation["building"="apartments"]({{bbox}});`
`);`

Commercial

`(`
  `// query part for: “building=commercial”`
  `node["building"="commercial"]({{bbox}});`
  `way["building"="commercial"]({{bbox}});`
  `relation["building"="commercial"]({{bbox}});`
`);`

Industrial

`(`
  `// query part for: “building=industrial”`
  `node["building"="industrial"]({{bbox}});`
  `way["building"="industrial"]({{bbox}});`
  `relation["building"="industrial"]({{bbox}});`
`);`

OverPass Query to only count

[Count of Elements](http://wiki.openstreetmap.org/wiki/Overpass_API/Overpass_QL#Counting_of_elements)

`out count;`

Creates a JSON file with 
`{
  "count": {
    "total": 7402,
    "nodes": 6214,
    "ways": 1187,
    "relations": 1,
    "areas": 0
  }
}`
## 2a. Load data from json into the html
[jquery load json file](http://www.electrictoolbox.com/jquery-load-json-data/)

The easiest way to load some JSON data in jQuery is with the $.getJSON() function and using the callback to do something with the data. If the URL to get the JSON data is at /json/somedata.json then it can be retrieved and something done with it like so:
1
	$.getJSON('/json/somedata.json', function(data) {
2
	    // do something with the data here
3
	});

## 3. Housing Unit Method Summary Equation

* [Possible Calculation](https://training.measureevaluation.org/non-certficate-courses/pap/lesson-5)
Housing Unit Method Summary Equation
Population = Population in Group Housing + Occupied Units * average household size

1. Population living in group housing

Residents of group housing include individuals residing in institutional housing such as dormitories, military barracks, prisons, and patients living in long-term care facilities such as mental hospitals and nursing homes. It also includes individuals and families living in non-institutional facilities such as boarding houses. In some countries, this information is collected as part of the census. The accuracy of this estimate can be improved by contacting institutions and boarding homes to collect information on the number of residents living in group housing. Ensure that the institutions contacted are within the geographic boundaries of the estimation area.

* [Fine-resolution population mapping using OpenStreetMap points-of-interest](http://www.tandfonline.com/doi/abs/10.1080/13658816.2014.909045?af=R#preview)
* [Studies that use this study](http://scholar.google.com/scholar?cites=17842220737696718881&as_sdt=5,47&sciodt=0,47&hl=en)
* [Measuring Completeness of Building Footprints in OpenStreetMap over Space and Time](http://www.mdpi.com/2220-9964/2/4/1066)
> 60% of buildings have only 4 corners... not very detailed
> In Germany completeness is estimated to be between 7.9% to 92.7% with growth rates of between 15.6-85.6%

## 4. Display on Map
[Project Page](http://jwitcoski.github.io/OpenStreetMapPopulation/)
***
