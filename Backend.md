# Routen
## /api
Liefert Daten in json Format, die Daten kommen als 
* /api/geopital Liefert zwei Dummy Hospitals mit Addressen
* /api/geopital/dummy Liefert ein Json Array mit 3 Spitälern und deren Koordinaten
* /api/hospital Liefert die Addresen der in der Datenbank vorhandenen Spitälern mit Addressen
* /api/hospital/dummy Liefert ein Spital mit einer Addresse zurück

## /mvc
Zeigt Informationen zu den Datensätzen

# Modelle
## Hospital
* year : Aus welchem Jahr stammt der Datensatz
* name : Name des Spitals
* address : Adresse des Spitals als Objekt

## Address
