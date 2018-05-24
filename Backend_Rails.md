# Routes
## Api
### Hospitals
`/api/hospitals` - returns a json with all hospitals and their attributes as an array.

```
[{"id":286,
"name":"RehaClinic Baden",
"streetAndNumber":"Bäderstrasse 16",
"zipCodeAndCity":"5401 Baden",
"longitude":8.3123294,
"latitude":47.4787866,
"hospital_attributes":[{"code":"KT","year":2016,"value":"AG"}]
}]
```

### AttributeTypes 
`/api/attributeTypes` - returns a json with two attributeTypeArrays, one for strings and one for numberical attributeTypes

```
{"attribute_types_string":[
{
"id":543,
"code":"Typ",
"category":"string",
"nameDE":"Spitaltyp, gemäss BFS Spitaltypologie",
"nameFR":"Type de l’établissement selon la typologie de l’OFS",
"nameIT":"Tipo di ospedale secondo la tipologia ospedalieraUST",
"created_at":"2018-05-22T15:02:04.086Z",
"updated_at":"2018-05-22T15:02:04.086Z"}
],
"attribute_types_number":[
{"id":548,
"code":"AnzStand",
"category":"number",
"nameDE":"Anzahl Standorte",
"nameFR":"Nombre de sites",
"nameIT":"Numero di sedi",
"created_at":"2018-05-22T15:02:04.086Z",
"updated_at":"2018-05-22T15:02:04.086Z"}
]
}
```

## MVC
For a easier usage of the backend there exists a simple mvc application for uploading and parsing the data.
### Uploads
* `uploads/index` - lists all the uploaded files
* `uploads/new` - functionality for uploading a new file
* `uploads/create` - accessible via `uploads/new`, saves the newly uploaded file
* `uploads/delete` - accessible via `uploads/index` deletes an uploaded file

### Parses
* `parsers/details` - accessible via `uploads/index`, parses the uploaded file and shows its sheets and the name of the file
* `parsers/parse` - accessible via `parsers/details`,parses a selectet sheet of the uploaded file, shows its content and links to the modelparsers in the modelcontrollers.

### Hospitals
* `hospitals/index` - shows all saved hospitals
* `hospitals/details` - accessible via `hospitals/index` shows all attributes of a hospital
* `hospitals/parse` - POST, accessible via `parsers/parse` inserts all hospital from the selected file into the database with its attributes
* `hospitals/coords` - geocodes all hospitals with their locations and saves the coordinates in a nummerical format
* `hospitals/coords_single` - POST geocodes a hospital and saves the coordinates in a nummerical format 
* `hospitals/edit` - accessible via `hospitals/details` gives functionality to delete the hospital
* `hospitals/delete` - POST accessible via `hospitals/edit` deletes the hospital