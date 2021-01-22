## Złożone operacje CRUD dla Produktu

| Metoda | URL | Opis | Status |
| --- | --- | --- | --- |
|`GET` | `localhost:3000/api/products` | Pokaż wszystkie produkty | Zrobione |

Zapytanie w języku Cypher:

| Metoda | URL | Opis | Status |
| --- | --- | --- | --- |
|`GET` | `localhost:3000/api/products/:id` | Pokaż produkt o określonym `id` | Zrobione |

Zapytanie w języku Cypher:

| Metoda | URL | Opis | Status |
| --- | --- | --- | --- |
|`POST` | `localhost:3000/api/products` | Stwórz produkt. W ciele zapytania podaj pary klucz-wartość w formacie JSON, w tym `id` dostawcy (Supplier) oraz listę `id` kategorii (Category). | Zrobione |

Zapytanie w języku Cypher:

| Metoda | URL | Opis | Status |
| --- | --- | --- | --- |
|`PUT` | `localhost:3000/api/products/:id` | Uaktualnij dane produktu o określonym `id`. W ciele zapytania podaj pary klucz-wartość w formacie JSON. | Zrobione |

Zapytanie w języku Cypher:

| Metoda | URL | Opis | Status |
| --- | --- | --- | --- |
|`DELETE` | `localhost:3000/api/products/:id` | Usuń produkt o określonym `id` z bazy danych wraz z jego relacjami | Zrobione |

Zapytanie w języku Cypher: