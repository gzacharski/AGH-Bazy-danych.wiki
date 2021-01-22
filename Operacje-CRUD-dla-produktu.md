## Złożone operacje CRUD dla Produktu

| Metoda | URL | Opis | Status |
| --- | --- | --- | --- |
|`GET` | `localhost:3000/api/products` | Pokaż wszystkie produkty | Zrobione |

Zapytanie w języku Cypher:

![](https://github.com/gzacharski/AGH-Bazy-danych/blob/main/wiki/images/GetAll.png)

gdzie: `node_label = 'Product'`

Tok postępowania przy tworzeniu i realizacji zapytania:
- Wyciągnięcie z bazy danych wszystkich węzłów, których label to Product

| Metoda | URL | Opis | Status |
| --- | --- | --- | --- |
|`GET` | `localhost:3000/api/products/:id` | Pokaż produkt o określonym `id` | Zrobione |

Zapytanie w języku Cypher:

![](https://github.com/gzacharski/AGH-Bazy-danych/blob/main/wiki/images/GetProductById.png)

Tok postępowania przy tworzeniu i realizacji zapytania:
- Wyciągnięcie z bazy danych wszystkich węzła o labelu Product dla podanego ID

| Metoda | URL | Opis | Status |
| --- | --- | --- | --- |
|`POST` | `localhost:3000/api/products` | Stwórz produkt. W ciele zapytania podaj pary klucz-wartość w formacie JSON, w tym `id` dostawcy (Supplier) oraz listę `id` kategorii (Category). | Zrobione |

Zapytanie w języku Cypher:

![](https://github.com/gzacharski/AGH-Bazy-danych/blob/main/wiki/images/AddNewProduct.png)

Tok postępowania przy tworzeniu i realizacji zapytania:
- Utworzenie węzła Product o podanych w ciele parametrach
- Transformacja listy kategorii na pojedyncze rekordy
- Zmergowanie istniejącej kategorii i dostawcy z nowo dodanym produktem oraz utworzenie relacji SUPPLIES i BELONGS_TO
- Zwrócenie wyniku


| Metoda | URL | Opis | Status |
| --- | --- | --- | --- |
|`PUT` | `localhost:3000/api/products/:id` | Uaktualnij dane produktu o określonym `id`. W ciele zapytania podaj pary klucz-wartość w formacie JSON. | Zrobione |

Zapytanie w języku Cypher:

![](https://github.com/gzacharski/AGH-Bazy-danych/blob/main/wiki/images/UpdateProduct.png)

Tok postępowania przy tworzeniu i realizacji zapytania:
- Znalezienie powiązań między produktem, kategorią i dostawcą wg ID produktu
- Usunięcie relacji SUPPLIES i BELONGS_TO, które łączą się bezpośrednio z produktem.
- Transformacja listy kategorii na pojedyncze rekordy
- Wyszukanie aktualnej kategorii i aktualnego dostawcy i powiązanie go z istniejącym produktem - utworzenie relacji SUPPLIES i BELONGS_TO
- Aktualizacja właściwości produktu
- Zwrócenie wyniku

| Metoda | URL | Opis | Status |
| --- | --- | --- | --- |
|`DELETE` | `localhost:3000/api/products/:id` | Usuń produkt o określonym `id` z bazy danych wraz z jego relacjami | Zrobione |

Zapytanie w języku Cypher:

![](https://github.com/gzacharski/AGH-Bazy-danych/blob/main/wiki/images/DeleteProduct.png)

Tok postępowania przy tworzeniu i realizacji zapytania:
- Wyszukanie produktu wg jego ID
- Usunięcie węzła produktu wraz z powiązanymi z nimi relacjami