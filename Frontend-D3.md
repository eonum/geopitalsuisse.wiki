# Install D3

## Imports

* That we can use the D3 Data Visualization Framework we needed to import D3 in the **index.html** and the **angular-cli.json** file
* The scripts that we use in the Javascript files we downloaded that we can access them directly from the assets folder
* All scripts and styles that are loaded in the index.html are globally accessible in the whole Frontend

```javascript
      "scripts": [
        "../node_modules/jquery/dist/jquery.min.js",
        "../node_modules/popper.js/dist/umd/popper.min.js",
        "../node_modules/bootstrap/dist/js/bootstrap.min.js",
        "assets/mapInitializer.js",
        "assets/d3.min.js",
        "assets/leaflet.js",
        "assets/leafletAdd.js"
      ],
```

```HTML
  <script src="https://cdnjs.cloudflare.com/ajax/libs/d3/3.5.5/d3.min.js"></script>
  <script src="http://labratrevenge.com/d3-tip/javascripts/d3.tip.v0.6.3.js"></script>
```

## General Information D3

* **D3.js** is a JavaScript library for manipulating documents based on data. D3 helps you bring data to life using HTML, SVG, and CSS. D3’s emphasis on web standards gives you the full capabilities of modern browsers without tying yourself to a proprietary framework, combining powerful visualization components and a data-driven approach to DOM manipulation.
* Examples and a documentation is found here: [https://d3js.org/](https://d3js.org/)

# The Data Visualization

## The map and its layers

* Creating the map is explained in the Frontend Map Documentation: [https://github.com/eonum/geopitalsuisse/wiki/Frontend-map](https://github.com/eonum/geopitalsuisse/wiki/Frontend-map)
* That we can work on the map we put a Leaflet layer on it (see Frontend Map documentation)
* The D3 part is now on a new layer on this Leaflet layer, called the SVG
 
```javascript
  // add SVG element to leaflet's overlay pane (group layers)
  svg = d3.select(map.getPanes().overlayPane).append("svg").attr('id', 'circleSVG');
```

* We need the SVG element to adapt to our hospitals, that the range of the visible part is right
* This is the function where we calculate the bounds of the SVG Layer

```javascript
  function calculateSVGBounds(hospitals) {
    var xMax = 0;
    var yMax = 0;
    var heightPadding = 100;
    var widthPadding = 300;
    hospitals.forEach(function(d) {
      xMax = Math.max(projectPoint(d.longitude, d.latitude).x, xMax);
      yMax = Math.max(projectPoint(d.longitude, d.latitude).y, yMax);
    });
    svg
      .style("left", 0)
      .style("width", xMax + widthPadding)
      .style("top", 0)
      .style("height", yMax + heightPadding);
  }
```
## The Tool-Tip

* This tool-tip is shown when the users gets on a circle on the map
* It then shows the name of the hospital that is there
* This code snippet shows how the div for the tooltip is created (inital it's hidden)

```javascript
  // Define the div for the tooltip (used for mouseover functionality)
  div = d3.select("body").append("div")
    .attr("class", "tooltip")
    .style("opacity", 0.0);
```

* Here you have the code for the transition from hidden to visible

```javascript
/**
 * Displays tooltip when hovering over a marker
 * @param d data which is displayed as a circle
 */
function showTooltip(d) {
  div.transition()
        .duration(1)
        .style("opacity", .98);
      div.html(d.name)
        .style("left", (d3.event.pageX) + "px")
        .style("top", (d3.event.pageY - 0) + "px");
}
```

* Here the code for the transition from visible to hidden

```javascript
/**
 * Let's the tooltip disappear when hovering out of a marker
 * @param d data which is displayed as a circle
 */
function removeTooltip(d) {
  div.transition()
        .duration(500)
        .style("opacity", 0);
}
```



```javascript
```
```javascript
```
```javascript
```
```javascript
```
