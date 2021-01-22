## Statystyki
| Method | URL | Description | Status
| --- | --- | --- | --- |
|`GET` | `http://localhost:3000/stats/products/customers/:customerID/orders?from&to` | Pokaż listę produktów kupionych przez klienta w danym okresie czasu|  Zrobione
|`GET` | `http://localhost:3000/stats/products/:id` | Pokaż statystyki dla konkretnego produktu |  Zrobione
|`GET` | `http://localhost:3000/stats/products` | Pokaż statystyki dla wszystkich produktów |  Zrobione
|`GET` | `http://localhost:3000/stats/categories/:id` | Pokaż statystyki konkretnej kategorii |  Zrobione
|`GET` | `http://localhost:3000/stats/suppliers/:id/customers/:from/:to/manyqueries` | Pokaż listę klientów obsłużonych przez konkretnego dostawcę w danym okresie czasu. Wykorzystanie kilku pojedynczych zapytań - do celów porównawczych z jednym złożonym zapytaniem |  Zrobione
|`GET` | `http://localhost:3000/stats/suppliers/:id/customers/:from/:to/onequery` | Pokaż listę klientów obsłużonych przez konkretnego dostawcę w danym okresie czasu. Wykorzystanie jednego złożonego zapytania. |  Zrobione

Średni pomiar czasu przetwarzania (dla 1000 wywołań) zapytania dla przypadku:

- większej ilości prostych zapytań: _4212 ms_
- jednego złożonego zapytania: _837 ms_

