## Product Order
### CRUD dla zamówienia REST API
| Method | URL | Description | Status
| --- | --- | --- | --- |
|`GET` | `http://localhost:3000/api/orders` | Pokaż wszystkie zamówienia wraz z klientem, detalami (właściwościami relacji Contains), produktami|  Zrobione
|`GET` | `http://localhost:3000/api/orders/customers/:id` | Pokaż wszystkie zamówienia klienta o danym nr ID detalami (właściwościami relacji Contains), produktami|  Zrobione
|`GET` | `http://localhost:3000/api/orders/:id/customer/orderdetails` | Pokaż szczegóły zamówienia o danym nr ID - klient, właściwości relacji Contains, Produkty. |  Zrobione
|`POST` | `http://localhost:3000/api/orders` | Utwórz nowe zamówienie składające się z kilku produktów.|  Zrobione

Przykładowe ciało zapytania dodającego nowe zamówienie do bazy:
```
{
    "customer": {
            "country": "Mexico",
            "address": "Mataderos  2312",
            "city": "M?xico D.F.",
            "phone": "(5) 555-3932",
            "postalCode": "5023",
            "name": "Antonio Moreno",
            "company": "Antonio Moreno Taquer?a",
            "id": "ANTON",
            "title": "Owner"
        },
    "orderProperties":{
            "shipCity": "Reims",
            "freight": 0,
            "requiredDate": "1996-08-01",
            "shipName": "Vins et alcools Chevalier",
            "shipPostalCode": "51100",
            "shipCountry": "France",
            "shippedDate": "1996-07-16",
            "shipAddress": "59 rue de l''Abbaye"
        },
    "orderDetails": [
            {
                "productId": 22,
                "unitPrice": 20.00,
                "quantity": 1,
                "discount" : 5.5
            },
            {
                "productId": 23,
                "unitPrice": 10.99,
                "quantity": 2,
                "discount" : 0
            }
        ]
}
```
Zapytanie w języku Cypher:


| Method | URL | Description | Status
| --- | --- | --- | --- |
|`PUT` | `http://localhost:3000/api/orders/existing` | Edytuj obecne zamówienie na produkty - korekta właściwości węzła Order i istniejących właściwości relacji Contains. Nie można dodać ani odjąć nowych produktów, można natomiast edytować np. ilość sztuk zamówienia konkretnego produktu, który istniał w pierwotnej wersji zamówienia.|  Zrobione

Przykładowe ciało zapytania aktualizującego obecne elementy zamówienia:
```
{
    "customer": {
            "country": "Mexico",
            "address": "Mataderos  2312",
            "city": "M?xico D.F.",
            "phone": "(5) 555-3932",
            "postalCode": "5023",
            "name": "Antonio Moreno",
            "company": "Antonio Moreno Taquer?a",
            "id": "ANTON",
            "title": "Owner"
        },
    "orderProperties":{
            "shipCity": "Reims",
            "freight": 1,
            "requiredDate": "1996-08-01",
            "id": 131693,
            "shipName": "Vins et alcools Chevalier",
            "shipPostalCode": "51100",
            "shipCountry": "France",
            "shippedDate": "1996-07-16",
            "orderDate": "1996-07-04",
            "shipAddress": "59 rue de l''Abbaye"
        },
    "orderDetails": [
            {
                "productId": 32,
                "odID": 214340,
                "unitPrice": 8.99,
                "quantity": 1,
                "discount" : 5.0
            }
        ]
}
```

| Method | URL | Description | Status
| --- | --- | --- | --- |
|`PUT` | `http://localhost:3000/api/orders/new` | Edytuj obecne zamówienie na produkty - korekta właściwości węzła Order, usunięcie obecnych i stworzenie nowych relacji Contains z odniesieniem do aktualnych produktów i szczegółów zamówienia.|  Zrobione

Przykładowe ciało zapytania aktualizującego obecne zamówienie - usunięcie i dodanie nowych elementów:
```
{
    "customer": {
            "country": "Mexico",
            "address": "Mataderos  2312",
            "city": "M?xico D.F.",
            "phone": "(5) 555-3932",
            "postalCode": "5023",
            "name": "Antonio Moreno",
            "company": "Antonio Moreno Taquer?a",
            "id": "ANTON",
            "title": "Owner"
        },
    "orderProperties":{
            "shipCity": "Reims",
            "freight": 1,
            "requiredDate": "1996-08-01",
            "id": 131693,
            "shipName": "Vins et alcools Chevalier",
            "shipPostalCode": "51100",
            "shipCountry": "France",
            "shippedDate": "1996-07-16",
            "orderDate": "1996-07-04",
            "shipAddress": "59 rue de l''Abbaye"
        },
    "orderDetails": [
            {
                "productId": 32,
                "unitPrice": 8.99,
                "quantity": 1,
                "discount" : 5.0
            }
        ]
}
```
| Method | URL | Description | Status
| --- | --- | --- | --- |
|`DELETE` | `http://localhost:3000/api/orders/:id` | Usuń zamówienie o podanym ID wraz z relacjami Ordered By i Contains .|  Zrobione

### Do celów porównania czasu działania
#### Dodanie jednego produktu - kilka prostych zapytań do bazy vs jedno złożone
| Method | URL | Description | Status
| --- | --- | --- | --- |
|`POST` | `http://localhost:3000/api/customers/:customer/products/:product` | Utwórz zamówienie na jeden produkt przy wykorzystaniu kilku prostych zapytań.|  Zrobione

Przykładowe ciało powyższego zapytania dodającego zamówienie na jeden wybrany produkt przy wykorzystaniu kilku prostych zapytań:
```
{
     "orderDate": "2020-01-01",
     "requiredDate" : "2020-06-01",
     "shippedDate" : "2020-01-05",
     "freight" : 1,
     "shipName" : "Grdgtr Gdx Ivgjov",
     "shipAddress" : "Evydnh St. 56",
     "shipCity" : "Waviyoyim",
     "shipPostalCode" : "9154-92838",
     "shipCountry" : "Sweden",
     "unitPrice" : 20.00,
     "quantity" : 1,
     "discount" : 5.5           
}
```
| Method | URL | Description | Status
| --- | --- | --- | --- |
|`POST` | `http://localhost:3000/api/orders/oneproduct` | Utwórz zamówienie na jeden produkt przy wykorzystaniu jednego złożonego zapytania.|  Zrobione

Przykładowe ciało powyższego zapytania dodającego zamówienie na jeden wybrany produkt przy wykorzystaniu jednego złożonego zapytania:
```
{
    "customerId": "ALFKI",
    "productId": 1,
    "orderDate": "2020-01-01",
    "requiredDate" : "2020-06-01",
    "shippedDate" : "2020-01-05",
    "freight" : 1,
    "shipName" : "Grdgtr Gdx Ivgjov",
    "shipAddress" : "Evydnh St. 57",
    "shipCity" : "Waviyoyim",
    "shipPostalCode" : "9154-92838",
    "shipCountry" : "Sweden",
    "unitPrice" : 21.79,
    "quantity" : 1,
    "discount" : 4.5
}
```