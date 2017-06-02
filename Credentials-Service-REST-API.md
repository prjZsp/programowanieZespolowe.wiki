# Uwagi początkowe
* Credentials Service został wydzielony jako funkcjonalność do uwierzytelniania użytkowników za pomocą HTTP Basic Auth. 
* Służy do wszelkiego zarządzania użytkownikami oraz ich uprawnieniami. Pozwala dodawać nowych użytkowników, usuwać istniejących, testować dostęp do danych zasobów oraz wyświetlać wszystkich stworzonych użytkowników.

# Spis zapytań
* [GET /authenticate](#get-authenticate)
* [GET /users](#get-users)
* [POST /users](#post-users)
* [DELETE /users](#delete-users)

# GET /authenticate
Pobiera listę wszystkich użytkowników.
## Informacje o zasobie
| Format zapytania | Format odpowiedzi | Wymaga uwierzytelniania |
|-|-|-|
| N/A | tylko kod HTTP| tak|
## Typowe kody odpowiedzi
| Kod | Znaczenie |
|-|-|
| 200 | Zapytanie zostało prawidłowo zrealizowane. |
| 401 | Wymagane jest uwierzytelnienie. |
## Przykładowe zapytanie i odpowiedź:
> curl -X GET -u admin:admin http://localhost:1335/authenticate

# GET /users
Pobiera listę wszystkich użytkowników.
## Informacje o zasobie
| Format zapytania | Format odpowiedzi | Wymaga uwierzytelniania |
|-|-|-|
| N/A | JSON | tak |
## Typowe kody odpowiedzi
| Kod | Znaczenie |
|-|-|
| 200 | Zapytanie zostało prawidłowo zrealizowane. |
| 401 | Wymagane jest uwierzytelnienie. |
## Przykładowe zapytanie i odpowiedź:
> curl -X GET -u admin:admin -H "Accept: application/json" "http://localhost:1335/users"

```json
{
  "users": [
    {
      "username": "admin"
    },
    {
      "username": "test"
    }
  ]
}
```

# POST /users
Tworzy nowego użytkownika
## Informacje o zasobie
| Format zapytania | Format odpowiedzi | Wymaga uwierzytelniania |
|-|-|-|
| JSON | tylko kod HTTP| nie |
## Wysyłane dane
| Nazwa | Wymagany | Opis | Wartość domyślna | Przykład |
|-|-|-|-|-|
| username| tak | Nazwa użytkownika. | | admin |
| password| tak | Hasło użytkownika. | | admin |
## Typowe kody odpowiedzi
| Kod | Znaczenie |
|-|-|
| 201 | Użytkownik został prawidłowo stworzony. |
| 400 | Parametry zapytania są niekompletne lub błędne. |
| 409 | Użytkownik o danej nazwie już istnieje. |
## Przykładowe zapytanie i odpowiedź:
> curl -i -X POST -H "Content-Type:application/json" -d "{\\"username\\":\\"test\\", \\"password\\":\\"test\\"}" http://127.0.0.1:1335/users"

```
HTTP/1.1 201 Created
X-Powered-By: Express
Access-Control-Allow-Origin: *
Date: Thu, 01 Jun 2017 23:28:37 GMT
Connection: keep-alive
Content-Length: 0
```

# DELETE /users
Usuwa użytkownika który został przesłany w Basic Auth.
## Informacje o zasobie
| Format zapytania | Format odpowiedzi | Wymaga uwierzytelniania |
|-|-|-|
| N/A | tylko kod HTTP | tak |
## Typowe kody odpowiedzi
| Kod | Znaczenie |
|-|-|
| 200 | Użytkownik został usunięty. |
| 401 | Wymagane jest uwierzytelnienie. |

## Przykładowe zapytanie:
> curl -X DELETE -u test:test -H "Accept: application/json" "http://localhost:1335/users"


Więcej przykładów zapytań curl oraz odpowiedzi znajduje się w credentialsService/curlExamples.txt