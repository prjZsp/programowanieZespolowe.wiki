# Uwagi początkowe
* Uwierzytelnianie użytkowników domyślnie realizowane będzie za pomocą HTTP Basic Auth. Dane logowania będą wysyłane standardową metodą w polu nagłówkowym `Authorization`.

# Spis zapytań
* [GET /measurements](#get-measurements)
* [GET /measurements/{id}](#get-measurementsid)
* [POST /measurements](#post-measurements)
* [DELETE /measurements/{id}](#delete-measurementsid)
* [GET /hosts](#get-hosts)

# GET /measurements
Pobiera listę strumieni pomiarów i opcjonalnie filtruje ją w oparciu o parametry URL.
## Informacje o zasobie
| Format zapytania | Format odpowiedzi | Wymaga uwierzytelniania |
|-|-|-|
| tylko parametry URL | JSON | nie |
## Parametry zapytania
| Nazwa | Wymagany | Opis | Wartość domyślna | Przykład |
|-|-|-|-|-|
| resource | nie | Nazwa lub część nazwy zasobu. | | Host |
| metric | nie | Nazwa lub część nazwy metryki. | | CPU |
| unit | nie | Jednostka. | | % |
| description | nie | Opis lub część opisu. | | procesor |
| isComposite | nie | Określa, czy pomiar jest złożony. | | false |
## Typowe kody odpowiedzi
| Kod | Znaczenie |
|-|-|
| 200 | Zapytanie zostało prawidłowo zrealizowane. |
## Przykładowe zapytanie i odpowiedź:
> GET http://www.example.com/measurements?metric=CPU%unit=%25
```json
{
  "streams": [
    {
      "id": 1,
      "location": "http://www.example.com/measurements/1",
      "metadata": {
        "resourceName": "Host",
        "metricName": "CPU Utilization",
        "unitName": "%",
        "description": "Procent użycia procesora.",
        "isComposite": false
      }
    }
  ]
}
```

# GET /measurements/{id}
Pobiera listę najnowszych pomiarów z danego strumienia lub pomiarów archiwalnych, kiedy sprecyzowane są parametry `from` i `to`.
## Informacje o zasobie
| Format zapytania | Format odpowiedzi | Wymaga uwierzytelniania |
|-|-|-|
| tylko parametry URL | JSON | nie |
## Parametry zapytania
| Nazwa | Wymagany | Opis | Wartość domyślna | Przykład |
|-|-|-|-|-|
| limit | nie | Maksymalna liczba pomiarów, które mają zostać pobrane. | 10 | 3 |
| from | nie | Początek okresu, z jakiego pobrane zostaną pomiary. | | 2017-06-05T22:23 |
| to | nie | Koniec okresu, z jakiego pobrane zostaną pomiary. | | 2017-06-05T22:25 |
## Typowe kody odpowiedzi
| Kod | Znaczenie |
|-|-|
| 200 | Zapytanie zostało prawidłowo zrealizowane. |
| 400 | Parametr zapytania ma nieprawidłową wartość. |
| 404 | Zasób o podanym ID nie istnieje |
## Przykładowe zapytanie i odpowiedź:
> GET http://www.example.com/measurements/1?limit=3
```json
{
  "metadata": {
    "resourceName": "Host",
    "metricName": "CPU Utilization",
    "unitName": "%",
    "description": "Procent użycia procesora.",
    "isComposite": false
  },
  "measurements": [
    {
      "value": 42,
      "timestamp ": 1256953732
    },
    {
      "value": 43,
      "timestamp ": 1256963732
    },
    {
      "value": 45,
      "timestamp ": 1256973732
    }
  ]
}
```

# POST /measurements
Definiuje nowy pomiar złożony.
## Informacje o zasobie
| Format zapytania | Format odpowiedzi | Wymaga uwierzytelniania |
|-|-|-|
| JSON | JSON | tak |
## Wysyłane dane
| Nazwa | Wymagany | Opis | Wartość domyślna | Przykład |
|-|-|-|-|-|
| id | tak | ID strumienia pomiarów, które będą agregowane. | | 1 |
| name | tak | Nazwa pomiaru złożonego. | | Średnie użycie procesora |
| period | tak | Okres, jaki będzie brany pod uwagę przy dokonywaniu pomiaru (wyrażony w sekundach). | | 300 |
| interval | tak | Odstęp między kolejnymi pomiarami (wyrażony w sekundach). | | 60 |
## Typowe kody odpowiedzi
| Kod | Znaczenie |
|-|-|
| 201 | Pomiar złożony został prawidłowo zdefiniowany. |
| 400 | Parametry zapytania są niekompletne lub błędne. |
| 401 | Wymagane jest uwierzytelnienie. |
## Przykładowa odpowiedź
```json
{
  "id": 2,
  "location": "http://www.example.com/measurements/2",
  "metadata": {
    "resourceName": "Host",
    "metricName": "Średnie użycie procesora",
    "unitName": "%",
    "description": "Okres: 300 s, interwał: 60 s.",
    "isComposite": true
  }
}
```

# DELETE /measurements/{id}
Usuwa istniejący pomiar złożony.
## Informacje o zasobie
| Format zapytania | Format odpowiedzi | Wymaga uwierzytelniania |
|-|-|-|
| N/A | tylko kod HTTP | tak |
## Typowe kody odpowiedzi
| Kod | Znaczenie |
|-|-|
| 200 | Pomiar złożony został usunięty. |
| 401 | Wymagane jest uwierzytelnienie. |
| 403 | Zalogowany użytkownik nie ma uprawnień do usunięcia tego pomiaru złożonego. |
| 404 | Zasób o podanym ID nie istnieje |

# GET /hosts
Pobiera listę znanych hostów wraz z powiązanymi z nimi strumieniami pomiarów i opcjonalnie filtruje ją w oparciu o parametr URL.
## Informacje o zasobie
| Format zapytania | Format odpowiedzi | Wymaga uwierzytelniania |
|-|-|-|
| tylko parametry URL | JSON | nie |
## Parametry zapytania
| Nazwa | Wymagany | Opis | Wartość domyślna | Przykład |
|-|-|-|-|-|
| name | nie | Nazwa lub część nazwy hosta. | | Host |
## Typowe kody odpowiedzi
| Kod | Znaczenie |
|-|-|
| 200 | Zapytanie zostało prawidłowo zrealizowane. |
## Przykładowe zapytanie i odpowiedź:
> GET http://www.example.com/hosts?name=Host
```json
{
  "hosts": [
    {
      "name": "Host",
      "streams": [
        {
          "id": 1,
          "location": "http://www.example.com/measurements/1",
          "metadata": {
            "resourceName": "Host",
            "metricName": "CPU Utilization",
            "unitName": "%",
            "description": "Procent użycia procesora.",
            "isComposite": false
          }
        },
        {
          "id": 2,
          "location": "http://www.example.com/measurements/2",
          "metadata": {
            "resourceName": "Host",
            "metricName": "Średnie użycie procesora",
            "unitName": "%",
            "description": "Okres: 300 s, interwał: 60 s.",
            "isComposite": true
          }
        }
      ]
    }
  ]
}
```