# Routes
## Api
At the moment the backend runs as a herokuapp and the frontend takes it's data from there. If you want to change the backend you have to edit the files: geopitalFrontend/src/app/services/characteristics.service.ts and geopitalFrontend/src/app/services/hospital.service.ts. You have to replace https://geopital.herokuapp.com with your own address. 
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

## Database
When installing ruby on rails the SQLite database is included, to change the database to PostgreSQL see: https://www.digitalocean.com/community/tutorials/how-to-setup-ruby-on-rails-with-postgres. The code supports both databases because they're both relational databases using ActiveRecord as ORM (Object-Relational Mapping).
### Data Input
The data input gets stored in database in two stages:
1. Upload Excel File: the excel file form BAG can be uploaded here `upload/new`
2. Parse Sheet from uploaded file: three different sheets can get parsed to db "Kennzahlen", "KZ2016_KZP16", "Standorte 2016 KZP16" (the sheet names can vary). The parsing logic is found in the helper modules geopitalBackend/app/helpers => (hospitals_helper.rb, locations_helper.rb, attribute_types_helper.rb)

For more information about how, see further down in section "Manual".

### Data Output
The frontend calls the data via two paths:
1. `../api/hospitals` - this information is cached form the software to increase performance. With every change in the database the first call will take longer, for the cache has to be regenerated
2. `../api/attributeTypes` - this information is read directly from database

For more information about the sent json files see further up in section "API"

## Code Structure
* Orange Arrows: called by click (Frontend or Backend-Frontend)
* Blue Arrows: Internal calls
![Code Structure](https://github.com/eonum/geopitalsuisse/blob/master/images/code_structure.PNG)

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

### Attribute Types
* `attribute_types/index` - shows all saved attributes types
* `attribute_types/parse` - POST, accessible via `parsers/parse` inserts all attribute types from the selected file into the database

### Hospital Location
* `location/parse` - POST, accessible via `parsers/parse` inserts all hospital locations from the selected file into the database

## Data
The backend is implemented for the following data  structure:
* Attribute Types: The code of the attribute types is a combination of the rows "KZ-Code" and "Akt"
* Hospitals: "Inst" -> Hospital name, "Adr" -> Hospital streetAndNumber, "Ort" -> Hospital zipCodeAndCity, the rest are attributes and get stored with the head line as code
* Locations: "Standort" -> Location name, "Adr_Standort" -> Location streetAndNumber, "_Standort_Ort" -> Location zipCodeAndCity, "Inst" -> is the name of the connected hospital: Location hospital_id (The location is only stored if the address isn't the same as that of the connected hospital)
### Known issues:
* In the given excel file the field do not behave the same. Some delete "-" and other don't. Therefor it can occur that there is no hospital found for a location or a location is saved even the hospital has the same address.
* The BAG changes the excel file, which is our data source, some times. Therefor the backend has to be updated each time. Right now the newest data can't be uploaded. The attribute types loosed the row "Akt" and the repeated attribute types for every field are only listed once. The data can be downloaded here: https://github.com/eonum/geopitalsuisse/blob/data/kzp16_old.xls

# Models
## Hospital
* name - string: **has to be unique**, **present**
* streetAndNumber - string
* zipCodeAndCity - string
* latitide - float
* longitude - float
* created_at - datetime
* updated_at - datetime
## HospitalLocation
* name - string: **unique with streetAndNumber and zipCodeAndCity**, **present**
* kanton - string
* streetAndNumber - string: **unique with name and zipCodeAndCity**
* zipCodeAndCity - string: **unique with name and streetAndNumber**
* latitude - float
* longitude - float
* la - string: Leistungsangebot
* hospital_id - integer: to connect with the hospital, **present**
* created_at - datetime
* updated_at - datetime
## HospitalAttribute
* code - string: **unique with year and hospital_id**, **present**
* year - integer: **unique with name and hospital_id**, **present**
* value - string: **present**
* hospital_id - integer: to connect with hospital: **unique with name and year**, **present**
* created_at - datetime
* updated_at - datetime
## AttributeType
* code - string: **unique**
* category - string: if numeric or string, has to be "string" or "number"
* nameDE - string
* nameFR - string
* nameIT - string
* created_at - datetime
* updated_at - datetime
## Upload
* name - string: **present**
* attachment - string
* created_at - datetime
* updated_at - datetime

# Geocoder
* We use the geocoding service from google with an API key. A Google Geocoding API Key is free and can get requested here: https://developers.google.com/maps/documentation/geocoding/get-api-key?hl=de
* Limitations: 2500 request ervery day and 5 requests per second
* Uses SSL

# Manual
## How to upload a new file
1. Download new excel file from https://www.bag.admin.ch/bag/de/home/service/zahlen-fakten/zahlen-fakten-zu-spitaelern/kennzahlen-der-schweizer-spitaeler.html
2. Save file in the old format .xls
3. Open app - it starts on `uploads/index`, so it is ready to upload. Otherwise click on "Uploads" on the menu
4. Click on "New Upload" - Enter name for the file and choose the file with "Browse" - click on save
5. The new uploaded file is listed now

## How to store attribute types
1. Click on "Uploads" on the menu
2. Click on "Parse" next to the file name of which you want to store the attribute types
3. All sheets of the file are listed, click on "Kennzahlen" (sheet name may have changed)
4. All rows are listed, click on "Parse" to upload them to database - **Only Attributes Types with new Codes are stored**
5. Click on "Attribute Types" on the menu to see all attribute types

## How to store new hospitals and/or new values
1. Click on "Uploads" on the menu
2. Click on "Parse" next to the file name of which you want to store the hospitals
3. All sheets of the file are listed, click on "KZ20??_KZP??" (sheet name may have changed)
4. All rows are listed, click on "Parse" to upload them to database - **Only hospitals with new names are newly crated. Existing hospitals get new attribute values if the year is new. The year is read of the sheet name.**
5. Click on "Hospitals" on the menu to see all hospitals

## How to store hospital locations
1. Click on "Uploads" on the menu
2. Click on "Parse" next to the file name of which you want to store the hospitals
3. All sheets of the file are listed, click on "Standorte *" (sheet name may have changed)
4. All rows are listed, click on "Parse" to upload them to database - **Only new locations are stored. The location with the same address as the connected hospital don't get stored**
5. Click on "Hospitals" on the menu to see all uploaded hospitals. Click on a hospital to see its locations.

## How to geocode hospitals and locations
1. Click on "Hospitals" on the menu
2. To geocode all hospitals without coordinates and their locations click on "Geocode Hospitals"
3. To geocode a single hospital, click on the hospital and then click on "Geocode" - **Only the hosptial gets coordinates, not the locations. This option is only available if the hospital is missing coordinates.**

## How to delete a hospital
1. Click on "Hospitals" on the menu
2. Choose the hospital you want to delete
3. Click on "Edit"
4. The "Delete" button appears, click it

## How to delete a file
1. Click on "Uploads" on the menu
2. Click on "Delete" next to the file you want to delete