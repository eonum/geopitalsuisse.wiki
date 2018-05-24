# Routen
## /api
Liefert Daten in json Format, die Daten kommen als json Array

* /api/hospital/public/dummy Liefert dummy Spitäler mit Adressen und Koordinaten
* /api/hospital/id[NUMBER]/dummy Liefert dummy Spital mit id und allen dazugehörigen Attributen

* /api/hospital/public Liefert alle Spitäler mit Adressen und Koordinaten
* /api/hospital/id[NUMBER] Liefert Spital mit id und allen dazugehörigen Attributen
* /api/hospital/all/data Gibt alle Spitäler mit allen Informationen

## API JSONs
### /geopital/dummy
```json
status	200
data	
0	
name	"Inselspital"
coordinates	
latitude	"46°56'52.7N"
longitude	"7°25'29.2E"
1	
name	"Unispital Zürich"
coordinates	
latitude	"47°22'36.4N"
longitude	"8°33'03.8E"
2	
name	"Unispital Basel"
coordinates	
latitude	"47°33'44.3N"
longitude	"7°34'59.7E"
message	"Succesfully received Dummys"
```
### /api/hospital/1/dummy
```json
status	200
data	
name	"Inselspital"
address	
street	"Freiburgstrasse"
streetNumber	"8"
plz	"3010"
city	"Bern"
message	"Succesfully received Dummys"
```
### /api/hospital/all/data
```json
status	200
data	
_id	"5adb400212048b3c0ccaa67d"
name	"Inselspital"
year	"2015"
address	
street	"Freiburgstrasse"
streetNumber	"8"
plz	"3010"
city	"Bern"
coordinates
latitude "47.454653
longitude "8.280527
attributes
value	"190798434"
code	"AwBesold"
name
	de	"Personalaufwand"
	fr	"Charges de personnel"
	it	"Costi del personale"
group
	de	"Finanz­ und Betriebsdaten"
	fr	"Finances et exploitation"
	it	"Dati finanziari e d’esercizio"
```
## /mvc
Zeigt Informationen zu den Datensätzen

* /mvc/init/start Erzeugt Datenbank mit 289 Spitälern, Adressen, Koordinaten und Attributen. Benötigt Internetverbindung für die Koordinaten. Das Init Skript hat keine DB Prüfung, man sollte zuvor die DB leeren.

# Modelle
## Hospital
* year : Aus welchem Jahr stammt der Datensatz
* name : Name des Spitals
* address : Adresse des Spitals als Objekt

```javascript
var hostpitalSchema = Schema({
  year: {type: Number},
  name: {type: String},
  address: {type: Schema.Types.ObjectId, ref:'Address'},
  coordinates: {type : Schema.Types.ObjectId, ref: 'Coordinates'},
  attributes: [{type: Schema.Types.ObjectId, ref: 'Attribute'}]
});
```
## Address
* street : Strasse
* streetNumber: Nummer
* plz: plz des Ortes
* city: Stadt
```javascript
var addressSchema = new mongoose.Schema({
    hospital: { type: Schema.Types.ObjectId, ref:'Hospital'},
    street: String,
    streetNumber: String,//A street number can contain a letter: 23a
    plz: Number,
    city: String
});
```
## Coordinates
```javascript
var coordinateSchema =  Schema({
  hospital : {type : Schema.Types.ObjectId, ref:'Hospital'},
  latitude: { type: String},
  longitude: { type: String}
});
```
## AttributeType
```javascript
var attributeTypeSchema = Schema({
  code: {type : String},
  name: {type : String, intl: true},
  group: {type: String, intl: true}
});
```
## Attribute
```javascript
var attributeSchema = Schema({
  attributeType : {type : Schema.Types.ObjectId, ref: 'AttributeType'},
  value: {type : String}
});
```
# Zukünftige Entwicklung
## Umstieg auf csv Parser 
Für ein einfacheres Handling der Dateien kann ein csv parser mit Script verwendet werden, der Aufwand die csv vorzubereiten ist gering, dafür kann das Skript transparenter arbeiten.

## Geocoding für die Adressen **DONE**
Mittels Geocoding werden für sämtliche Adressen die dazugehörigen Koordinaten ermittelt.

## Attribute für Spitäler **DONE**
Alle Attribute der Spitäler erfassen und Attributtypen mit mehrsprachigen Text erstellen.

# Konventionen
Code reviews zeigten dass die Namesgebung der Methoden noch definiert werden sollte.
## Naming
* Methodennamen in Services und Controllers sollten nicht identisch sein.
* 

## Kommentare
* Bei auskommentiertem Code muss eine Existenzberechtigung angegeben werden. Ansonsten wird Code gelöscht.
* Code der nicht mehr verwendet werden sollte, muss mit DEPRECATED vor der Funktion kommentiert sein und ein Eintrag in der Console machen. 