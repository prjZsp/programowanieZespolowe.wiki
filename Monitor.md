### Instrukcja uruchomienia monitora na lokalnym komputerze:
1. Ściągamy i instalujemy MongoDB (https://www.mongodb.com/)
2. Tworzymy folder C:\data\db jako domyślny folder działania MongoDB
3. Uruchamiamy MongoDB komendą cmd -> mongod (należy dodać ..\MongoDB\Server\3.4\bin do zmiennych środowiskowych)
4. Uruchamiamy odpowiednio skonfigurowane sensory, przykładowo na porcie 9090 : 
```xml
<properties>
    <comment>interval in seconds. Available Metrics: CPU, MEMORY</comment>
    <entry key="interval_values">1</entry>
    <entry key="interval_metadata">60</entry>
    <entry key="address">127.0.0.1</entry>
    <entry key="port">9090</entry>
    <entry key="metric">CPU</entry>
</properties>
```
kolejne sensory mogą mieć kolejne numery portów 9091, 9092, ...

5. Dostosowujemy plik config.js z Monitora do sensorów, dla trzech sensorów powyżej będzie to :
```javascript
var config = {};

config.sensorsData = [
	{address: '127.0.0.1', port: 9090},
	{address: '127.0.0.1', port: 9091},
	{address: '127.0.0.1', port: 9092}
];

config.sensorsCount = config.sensorsData.length;

config.dbAddress = 'localhost';

config.httpPort = 8888;

module.exports = config;
```

6. Wszystkie wymagane pakiety zostaną zainstalowane po wykonaniu komendy
* cmd -> npm install

która powinna zostać wykonana w folderze w którym znajduję się plik package.json (monitor/)

Następnie samo uruchomienie jest wykonywane komendą : 
cmd -> node monitor.js

7. Monitor już działa. Można odwołać się do niego restowo za pomocą curla lub postmana. Przykładowy link postman : http://localhost:8888/measurements . Odwołania do kolejnych endpointów zgodnie z dokumentacją REST API