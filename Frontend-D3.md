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

## The map

* Creating the map is explained in the Frontend Map Documentation: [https://github.com/eonum/geopitalsuisse/wiki/Frontend-map](https://github.com/eonum/geopitalsuisse/wiki/Frontend-map)