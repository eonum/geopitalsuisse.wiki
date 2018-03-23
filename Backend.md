# Routen
## /api
Liefert Daten in json Format, die Daten kommen als 
* /api/geopital Liefert zwei Dummy Hospitals mit Addressen **DEPRECATED**
* /api/geopital/dummy Liefert ein Json Array mit 3 Spitälern und deren Koordinaten **DEPRECATED**
* /api/hospital Liefert die Addresen der in der Datenbank vorhandenen Spitälern mit Addressen **DEPRECATED**
* /api/hospital/id/dummy Liefert ein Spital mit einer Addresse zurück, id muss ersetzt werden mit 1,2 oder 3 **DEPRECATED**
* /api/hospital/public/dummy Liefert alle Spitäler mit Adressen und Koordinaten
* /api/hospital/id[NUMBER]/dummy Liefert Spital mit id und allen dazugehörigen Attributen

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
## /mvc
Zeigt Informationen zu den Datensätzen

# Modelle
## Hospital
* year : Aus welchem Jahr stammt der Datensatz
* name : Name des Spitals
* address : Adresse des Spitals als Objekt

```javascript
var hostpitalSchema = Schema({
	year: {type: Number},
  name: {type: String},
  address: {type: Schema.Types.ObjectId, ref:'Address'}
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

# Zukünftige Entwicklung
## Umstieg auf csv Parser
Für ein einfacheres Handling der Dateien kann ein csv parser mit Script verwendet werden, der Aufwand die csv vorzubereiten ist gering, dafür kann das Skript transparenter arbeiten.

## Geocoding für die Adressen
Mittels Geocoding werden für sämtliche Adressen die dazugehörigen Koordinaten ermittelt.

# Konventionen
Code reviews zeigten dass die Namesgebung der Methoden noch definiert werden sollte.
## Naming
* Methodennamen in Services und Controllers sollten nicht identisch sein.
* 

## Kommentare
* Bei auskommentiertem Code muss eine Existenzberechtigung angegeben werden. Ansonsten wird Code gelöscht.
* Code der nicht mehr verwendet werden sollte, muss mit DEPRECATED vor der Funktion kommentiert sein und ein Eintrag in der Console machen. 