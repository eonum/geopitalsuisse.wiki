# Install D3

## Imports

* That we can use the D3 Data Visualization Framework we needed to import D3 in the index.html and the angular-cli.json file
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

## Informations D3

* Examples and a documentation is found here: [https://d3js.org/](https://d3js.org/)