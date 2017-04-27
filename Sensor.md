### Instrukcja uruchomienia sensora na lokalnym komputerze:
1. pobieramy z repozytorium katalog: `sensor/out/artifacts/sensor3_jar` zawierający plik wykonywalny oraz plik konfiguracyjny
2. uruchamiamy sensor z poziomu konsoli (z katalogu sensor3_jar): `java -jar sensor.jar`

### konfguracja sensora - config.xml
* `interval_values` - odstęp (w sekundach) między kolejnymi komunikatami sensora zawierającymi wartości pomiarowe.
* `interval_metadata` -  odstęp (w sekundach) między kolejnymi komunikatami sensora zawierającymi metadane.
* `address` - adres IP serwera, na którym uruchomiony jest monitor odbierający komunikaty.
* `port` - port, na którym nasłuchuje monitor
* `metric` - nazwa zasobu, który jest mierzony (CPU lub MEMORY)

### Struktura komunikatu zawierającego metadane (przykład dla MEMORY):
```json
{
  "resourceId": "Resource_608",  
  "unit": "percent",
  "metricName": "MemoryUtilization",
  "description": "measure Memory Utilization in percents",
  "resourceName": "Memory",
  "time": "2017-04-27  21:47:40"
}
```

### Struktura komunikatu zawierającego wartości pomiarowe (przykład dla MEMORY):
```json
{
  "resourceId": "Resource_608",
  "time": "2017-04-27  21:47:40",
  "value": 79
}
```

### Uwagi
* Po uruchomieniu sensora jako pierwszy wysyłany jest komunikat z metadanymi
* `resourceId` jest generowany losowo przy uruchomieniu sensora