# Uwagi początkowe
* Opisana w API możliwość otwierania i zamykania sesji została wprowadzona wyłącznie po to, aby użytkownik nie musiał podawać swojego loginu i hasła za każdym razem, gdy chce wykonać jakąś operację wymagającą uwierzytelniania. W ramach sesji nie będą przechowywane żadne dodatkowe dane poza jej identyfikatorem i ID użytkownika.

# Spis zapytań
* [POST measurement](#post-measurement)
* [GET measurement/sensors](#get-measurementsensors)
* [GET measurement/values/{sensorUuid}](#get-measurementvaluessensoruuid)
* [POST user](#post-user)
* [POST session](#post-session)
* [DELETE session](#delete-session)
* [POST composite-measure](#post-composite-measure)
* [GET  composite-measure](#get-composite-measure)
* [DELETE composite-measure/{measureId}](#delete-composite-measuremeasureid)

# POST measurement
Zapisuje dane pomiarowe pochodzące z sensora. Jeżeli monitor nie otrzymywał wcześniej żadnych danych od tego sensora, zapisuje on jego metadane w celu późniejszej identyfikacji.
## Informacje o zasobie
| Format zapytania | Format odpowiedzi | Wymaga uwierzytelniania |
|-|-|-|
| JSON | JSON | nie |
## Wysyłane dane
| Nazwa | Wymagany | Opis | Wartość domyślna | Przykład |
|-|-|-|-|-|
| sensorUuid | tak | Unikalny identyfikator skojarzony z danym sensorem. | | ogHFpu3yHw0nzYMZ |
| resourceName | nie | Nazwa zasobu (metadana). | | Host |
| metricName | nie | Nazwa mierzonej metryki (metadana). | | CPU Utilization |
| description | nie | Dodatkowy opis (metadana). | | Procent użycia procesora. |
| unitName | nie | Jednostka (metadana). | | % |
| value | tak | Zmierzona wartość. | | 42 |
| timestamp | tak | Czas wykonania pomiaru | | 1256953732 |
## Odbierane dane
| Nazwa | Wymagany | Opis | Wartość domyślna | Przykład |
|-|-|-|-|-|
| metadataRequired | nie | Wartość logiczna, określająca, czy serwer chce w następnym zapytaniu otrzymać od sensora jego metadane. | false | true |

# GET measurement/sensors
Pobiera listę sensorów spełniających zadane kryteria.
## Informacje o zasobie
| Format zapytania | Format odpowiedzi | Wymaga uwierzytelniania |
|-|-|-|
| tylko parametry URL | JSON | nie |
## Parametry zapytania
| Nazwa | Wymagany | Opis | Wartość domyślna | Przykład |
|-|-|-|-|-|
| resource | nie | Nazwa lub część nazwy zasobu. | | Host |
| metric | nie | Nazwa lub część nazwy metryki. | | CPU |
| description | nie | Opis lub część opisu. | | procesor |
| unit | nie | Jednostka. | | % |

Przykładowe zapytanie:
> GET http://www.example.com/measurement/sensors?metric=CPU%unit=%25
## Odbierane dane (w tablicy)
| Nazwa | Wymagany | Opis | Wartość domyślna | Przykład |
|-|-|-|-|-|
| sensorUuid | tak | UUID sensora. | | ogHFpu3yHw0nzYMZ |
| resourceName | tak | Nazwa zasobu. | | Host |
| metricName | tak | Nazwa mierzonej metryki. | | CPU Utilization |
| description | tak | Dodatkowy opis. | | Procent użycia procesora. |
| unitName | tak | Jednostka. | | % |

# GET measurement/values/{sensorUuid}
Pobiera listę najnowszych pomiarów danego sensora.
## Informacje o zasobie
| Format zapytania | Format odpowiedzi | Wymaga uwierzytelniania |
|-|-|-|
| tylko parametry URL | JSON | nie |
## Parametry zapytania
| Nazwa | Wymagany | Opis | Wartość domyślna | Przykład |
|-|-|-|-|-|
| limit | nie | Maksymalna liczba pomiarów, które mają zostać pobrane. | 10 | 1000 |

Przykładowe zapytanie:
> GET http://www.example.com/measurement/values/ogHFpu3yHw0nzYMZ?limit=1000
## Odbierane dane (w tablicy)
| Nazwa | Wymagany | Opis | Wartość domyślna | Przykład |
|-|-|-|-|-|
| value | tak | Zmierzona wartość. | | 42 |
| timestamp | tak | Czas wykonania pomiaru | | 1256953732 |

# POST user
Rejestruje nowego użytkownika. Posiadanie konta użytkownika jest niezbędne do tworzenia i zarządzania swoimi pomiarami złożonymi.
## Informacje o zasobie
| Format zapytania | Format odpowiedzi | Wymaga uwierzytelniania |
|-|-|-|
| JSON | JSON | nie |
## Wysyłane dane
| Nazwa | Wymagany | Opis | Wartość domyślna | Przykład |
|-|-|-|-|-|
| username | tak | Unikalna nazwa użytkownika. | | Adam |
| password | tak | Hasło wykorzystywane do uwierzytelniania. | | TrudneHaslo42 |
## Odbierane dane
| Nazwa | Wymagany | Opis | Wartość domyślna | Przykład |
|-|-|-|-|-|
| success | tak | Wartość logiczna, określająca, czy konto zostało utworzone. | | true |
| error | nie | Komunikat błędu. | | Wybrana nazwa użytkownika jest już zajęta. |

# POST session
Otwiera nową sesję użytkownika. Jeżeli istnieje już inna sesja tego samego użytkownika, zostaje ona zamknięta.
Zapytanie pozwala uzyskać identyfikator sesji, który jest niezbędny do zarządzania pomiarami złożonymi.
## Informacje o zasobie
| Format zapytania | Format odpowiedzi | Wymaga uwierzytelniania |
|-|-|-|
| JSON | JSON | nie |
## Wysyłane dane
| Nazwa | Wymagany | Opis | Wartość domyślna | Przykład |
|-|-|-|-|-|
| username | tak | Nazwa istniejącego użytkownika. | | Adam |
| password | tak | Hasło wykorzystywane do uwierzytelniania. | | TrudneHaslo42 |
## Odbierane dane
| Nazwa | Wymagany | Opis | Wartość domyślna | Przykład |
|-|-|-|-|-|
| success | tak | Wartość logiczna, określająca, czy sesja została utworzona. | | true |
| sessionToken | nie | Identyfikator sesji. | | fQ4SHaycgElClf45J3cMtBe2SjuKZgx0 |
| error | nie | Komunikat błędu. | | Nieprawidłowa nazwa użytkownika lub hasło. |

# DELETE session
Zamyka istniejącą sesję użytkownika.
## Informacje o zasobie
| Format zapytania | Format odpowiedzi | Wymaga uwierzytelniania |
|-|-|-|
| JSON | brak | tak |
## Wysyłane dane
| Nazwa | Wymagany | Opis | Wartość domyślna | Przykład |
|-|-|-|-|-|
| sessionToken | tak | Identyfikator sesji. | | fQ4SHaycgElClf45J3cMtBe2SjuKZgx0 |

# POST composite-measure
Definiuje nowy pomiar złożony.
## Informacje o zasobie
| Format zapytania | Format odpowiedzi | Wymaga uwierzytelniania |
|-|-|-|
| JSON | JSON | tak |
## Wysyłane dane
| Nazwa | Wymagany | Opis | Wartość domyślna | Przykład |
|-|-|-|-|-|
| sessionToken | tak | Identyfikator sesji. | | fQ4SHaycgElClf45J3cMtBe2SjuKZgx0 |
| measureName | tak | Nazwa pomiaru złożonego. | | Średnia ruchoma |
| sensorUuid | tak | UUID sensora. | | ogHFpu3yHw0nzYMZ |
| period | tak | Okres, jaki będzie brany pod uwagę przy dokonywaniu pomiaru (wyrażony w sekundach). | | 300 |
| interval | tak | Odstęp między kolejnymi pomiarami (wyrażony w sekundach). | | 60 |
## Odbierane dane
| Nazwa | Wymagany | Opis | Wartość domyślna | Przykład |
|-|-|-|-|-|
| success | tak | Wartość logiczna, określająca, czy pomiar złożony został zdefiniowany. | | true |
| measureId | nie | ID nowo zdefiniowanego pomiaru złożonego. | | 123 |
| measureName | nie | Nazwa pomiaru złożonego. | | Średnia ruchoma |
| error | nie | Komunikat błędu. | | Nie udało się zdefiniować pomiaru złożonego. |

# GET composite-measure
Pobiera listę pomiarów złożonych zdefiniowanych przez użytkownika.
## Informacje o zasobie
| Format zapytania | Format odpowiedzi | Wymaga uwierzytelniania |
|-|-|-|
| JSON | JSON | tak |
## Wysyłane dane
| Nazwa | Wymagany | Opis | Wartość domyślna | Przykład |
|-|-|-|-|-|
| sessionToken | tak | Identyfikator sesji. | | fQ4SHaycgElClf45J3cMtBe2SjuKZgx0 |
## Odbierane dane (w tablicy)
| Nazwa | Wymagany | Opis | Wartość domyślna | Przykład |
|-|-|-|-|-|
| measureId | nie | ID pomiaru złożonego. | | 123 |
| measureName | nie | Nazwa pomiaru złożonego. | | Średnia ruchoma |
| period | tak | Okres brany pod uwagę przy dokonywaniu pomiaru (wyrażony w sekundach). | | 300 |
| interval | tak | Odstęp między kolejnymi pomiarami (wyrażony w sekundach). | | 60 |

# DELETE composite-measure/{measureId}
Usuwa istniejący pomiar złożony.
## Informacje o zasobie
| Format zapytania | Format odpowiedzi | Wymaga uwierzytelniania |
|-|-|-|
| JSON | JSON | tak |
## Wysyłane dane
| Nazwa | Wymagany | Opis | Wartość domyślna | Przykład |
|-|-|-|-|-|
| sessionToken | tak | Identyfikator sesji. | | fQ4SHaycgElClf45J3cMtBe2SjuKZgx0 |
## Odbierane dane
| Nazwa | Wymagany | Opis | Wartość domyślna | Przykład |
|-|-|-|-|-|
| success | tak | Wartość logiczna, określająca, czy pomiar złożony został usunięty. | | true |
| error | nie | Komunikat błędu. | | Nie udało się usunąć pomiaru złożonego. |