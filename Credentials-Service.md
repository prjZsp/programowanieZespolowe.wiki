### Instrukcja uruchomienia credentialsService na lokalnym komputerze:
1. Uruchamiamy bazę danych zgodnie z wiki dostępnym [tutaj.](https://github.com/prjZsp/programowanieZespolowe/wiki/Baza-danych) 
2. Dostosowujemy plik config.js :
```javascript
var config = {};

config.dbAddress = 'localhost';

config.httpPort = 1335;

module.exports = config;

```

3. Wszystkie wymagane pakiety zostaną zainstalowane po wykonaniu komendy
* cmd -> npm install

która powinna zostać wykonana w folderze w którym znajduję się plik package.json (credentialsService/)

Następnie samo uruchomienie jest wykonywane komendą : 
cmd -> node credentialsService.js

4. CredentialsService już działa. Można odwołać się do niego restowo za pomocą curla lub postmana. Przykładowy zapytania znajdują się w credentialsService\curlExamples.txt . Opis znajduje się w dokumentacji REST API dostępnej [tutaj.](https://github.com/prjZsp/programowanieZespolowe/wiki/REST-API)