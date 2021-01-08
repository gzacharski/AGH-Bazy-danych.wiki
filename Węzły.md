## Customer
| Metoda | URL | Opis | Status |
| --- | --- | --- | --- |
|`GET` | `localhost:3000/api/customers` | Pokaż wszystkich klientów | Zrobione |
|`GET` | `localhost:3000/api/customers/:id` | Pokaż klienta o określonym `id` | Zrobione |
|`POST` | `localhost:3000/api/customers` | Stwórz klienta. W ciele zapytania podaj pary klucz-wartość w formacie JSON.| Zrobione |
|`PUT` | `localhost:3000/api/customers/:id` | Uaktualnij dane klienta o określonym `id`. W ciele zapytania podaj pary klucz-wartość w formacie JSON.| Zrobione |
|`DELETE` | `localhost:3000/api/customers/:id` | Usuń klienta o określonym `id` z bazy danych | Zrobione |

## Supplier
| Metoda | URL | Opis | Status |
| --- | --- | --- | --- |
|`GET` | `localhost:3000/api/suppliers` | Pokaż wszystkich dostawców | Zrobione |
|`GET` | `localhost:3000/api/suppliers/:id` | Pokaż dostawcę o określonym `id` | Zrobione |
|`POST` | `localhost:3000/api/suppliers` | Stwórz dostawcę. W ciele zapytania podaj pary klucz-wartość w formacie JSON.| Zrobione |
|`PUT` | `localhost:3000/api/suppliers/:id` |  Uaktualnij dane dostawcy o określonym `id`. W ciele zapytania podaj pary klucz-wartość w formacie JSON.| Zrobione |
|`DELETE` | `localhost:3000/api/suppliers/:id` | Usuń dostawcę o określonym `id` z bazy danych | Zrobione |

## Category
| Metoda | URL | Opis | Status |
| --- | --- | --- | --- |
|`GET` | `localhost:3000/api/categories` | Pokaż wszystkie kategorie | Zrobione |
|`GET` | `localhost:3000/api/categories/:id` | Pokaż kategorię o określonym `id` | Zrobione |
|`POST` | `localhost:3000/api/categories` | Stwórz kategorię. W ciele zapytania podaj pary klucz-wartość w formacie JSON. | Zrobione |
|`PUT` | `localhost:3000/api/categories/:id` | Uaktualnij dane kategorii o określonym `id`. W ciele zapytania podaj pary klucz-wartość w formacie JSON. | Zrobione |
|`DELETE` | `localhost:3000/api/categories/:id` | Usuń kategorię o określonym `id` z bazy danych | Zrobione |

## Product
| Metoda | URL | Opis | Status |
| --- | --- | --- | --- |
|`GET` | `localhost:3000/api/products` | Pokaż wszystkie produkty | Zrobione |
|`GET` | `localhost:3000/api/products/:id` | Pokaż produkt o określonym `id` | W toku |
|`POST` | `localhost:3000/api/products` | Stwórz produkt. W ciele zapytania podaj pary klucz-wartość w formacie JSON, w tym `id` dostawcy (Supplier) oraz listę `id` kategorii (Category). | W toku |
|`PUT` | `localhost:3000/api/products/:id` | Uaktualnij dane produktu o określonym `id`. W ciele zapytania podaj pary klucz-wartość w formacie JSON. | W toku |
|`DELETE` | `localhost:3000/api/products/:id` | Usuń produkt o określonym `id` z bazy danych | W toku |

## Order
| Metoda | URL | Opis | Status |
| --- | --- | --- | --- |
|`GET` | `localhost:3000/api/orders` | Pokaż wszystkie zamówienia | Zrobione |
|`GET` | `localhost:3000/api/orders/:id` | Pokaż zamówienie o określonym `id` | W toku |
|`POST` | `localhost:3000/api/orders` | Stwórz zamówienie. W ciele zapytania podaj pary klucz-wartość w formacie JSON, w tym `id` klienta (Customer) oraz listę `id` produktów (Product). | W toku |
|`PUT` | `localhost:3000/api/orders/:id` | Uaktualnij dane zamówienia o określonym `id`. W ciele zapytania podaj pary klucz-wartość w formacie JSON. | W toku |
|`DELETE` | `localhost:3000/api/orders/:id` | Usuń zamówienie o określonym `id` z bazy danych | W toku |