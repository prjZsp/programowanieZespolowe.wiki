### Instrukcja uruchomienia monitora na lokalnym komputerze:
1. Uruchamiamy bazę danych zgodnie z wiki dostępnym [tutaj.](https://github.com/prjZsp/programowanieZespolowe/wiki/Baza-danych) 
2. Uruchamiamy odpowiednio skonfigurowane sensory, przykładowo na porcie 1333: 
```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<!DOCTYPE properties SYSTEM "http://java.sun.com/dtd/properties.dtd">
<properties>
<comment>interval in seconds. Available Metrics: CPU, MEMORY</comment>
<entry key="address">127.0.0.1</entry>
<entry key="interval_metadata">60</entry>
<entry key="port">1333</entry>
<entry key="metric">CPU</entry>
<entry key="interval_values">1</entry>
<entry key="hostName">thisHostName1</entry>
</properties>
```

3. Dostosowujemy plik config.js z Monitora do sensorów, dla trzech sensorów powyżej będzie to :
```javascript
var config = {};

config.sensorsData = [
	{port: 1333}
];

config.location = "http://127.0.0.1:1331/measurements/"

config.sensorsCount = config.sensorsData.length;

config.dbAddress = 'localhost';

config.httpPort = 1331;

module.exports = config;

```

4. Wszystkie wymagane pakiety zostaną zainstalowane po wykonaniu komendy
* cmd -> npm install

która powinna zostać wykonana w folderze w którym znajduję się plik package.json (monitor/)

Następnie samo uruchomienie jest wykonywane komendą : 
cmd -> node monitor.js

5. Monitor już działa. Można odwołać się do niego restowo za pomocą curla lub postmana. Przykładowy link postman : http://localhost:8888/measurements . Odwołania do kolejnych endpointów zgodnie z dokumentacją REST API dostępną [tutaj.](https://github.com/prjZsp/programowanieZespolowe/wiki/REST-API)