# Daten vom Backend holen

* Die Daten werden über die Services in das Frontend geladen und danach in den dazugehörigen Komponenten aufgerufen.

## Services

* Um die Daten im Service aus dem Backend zu holen wird hier der HttpClient verwendet, welcher auf die gewünschten URL's zugreift, wo sich die JSON befinden

```javascript
import { HttpClient, HttpHeaders } from '@angular/common/http';
```

```javascript
constructor(private http: HttpClient) {
}
```

### Hospital Service

* Im Hospital Service holen wir die Spitäler inklusive aller Daten, welche dazugehören (Adresse, Koordinaten, Attribute)

```javascript
  /**
   * Gets all hospitals with all corresponding data (address, coordinates, attributes)
   * @returns {Observable<Hospital[]>} data in form of the defined model Hospital
   */
  getAll(): Observable<Hospital[]> {
    return this.http.get<Hospital[]>('https://geopital.herokuapp.com/' + 'api/hospitals')
    .map(res => {
      return res as Hospital[]

    })
  }
```

### Characteristics Service

* Im Characteristics Service laden wir die numerischen und kategoriellen Attribute getrennt um sie für die Attributauswahl bereitstellen zu können
* Die numerischen Variablen bestimmen die Grösse der Punkte
* Die kategoriellen Variablen bestimmen die Form

```javascript
  /**
   * Gets all attributes which a hospital can have
   * @returns {Observable<Attributes[]>} data in form of the defined model Attributes
   */
  getCategoricalAttributes(): Observable<Attributes[]> {
    return this.http.get<Attributes[]>('https://geopital.herokuapp.com/' + 'api/attributeTypes')
      .map(res => {
        return res['attribute_types_string'] as Attributes[];
      })
  }

  getNumericalAttributes(): Observable<Attributes[]> {
    return this.http.get<Attributes[]>('https://geopital.herokuapp.com/' + 'api/attributeTypes')
      .map(res => {
        return res['attribute_types_number'] as Attributes[];
      })
  }
```

## Components

```javascript
```
```javascript
```
```javascript
```
```javascript
```

