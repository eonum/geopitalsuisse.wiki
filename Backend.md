# Routen
## /api
Liefert Daten in json Format, die Daten kommen als 
* /api/geopital Liefert zwei Dummy Hospitals mit Addressen **DEPRECATED**
* /api/geopital/dummy Liefert ein Json Array mit 3 Spitälern und deren Koordinaten
* /api/hospital Liefert die Addresen der in der Datenbank vorhandenen Spitälern mit Addressen **DEPRECATED**
* /api/hospital/id/dummy Liefert ein Spital mit einer Addresse zurück, id muss ersetzt werden mit 1,2 oder 3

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