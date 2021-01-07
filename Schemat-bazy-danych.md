![](https://github.com/gzacharski/AGH-Bazy-danych/blob/main/graph.png)

Nasza aplikacja korzysta z węzłów (oraz relacji które je łączą):
- Supplier
- Product
- Category
- Order
- Customer

## Węzły

### Supplier
* `id` (Integer) - unikalny identyfikator dostawcy, np. 1
* `country` (String) - państwo, np. "United Kingdom"
* `address` (String) - ulica i numer domu, np. "49 Gilbert St."
* `contactTitle` (String) - tytuł do kontaktu, np. "Purchasing Manager"
* `city` (String) - miasto, np. "London"
* `phone` (String) - numer telefonu, np. "(171) 555-2222"
* `contactName` (String) - imię i nazwisko osoby do kontaktu, np. "Charlotte Cooper"
* `postalCode` (String) - kod pocztowy, np. "EC1 4SD"
* `companyName` (String) - nazwa firmy, np. "Exotic Liquids"

### Product
* `id` (Integer) - unikalny identyfikator produktu, np. 1,
* `unitPrice` (Integer) - cena za jednostkę (zawsze 0, gdyż właściwa cena przechowywana jest w relacji `Order contains Product`)
* `unitsInStock` (Integer) - ilość dostępnych jednostek produktu, np. 39
* `reorderLevel` (Integer) - domyślna ilość przy ponownym zamówieniu, np. 10
* `name` (String) - nazwa produktu, np. "Chai"
* `quantityPerUnit` (String) - ilość produktu w jednostce, np. "10 boxes x 20 bags"
* `discontinued` (Boolean) - czy dany produkt został wycofany z obrotu, wartość 0 lub 1
* `unitsOnOrder` (Integer) - ilość jednostek w zamówieniu (zawsze 0, gdyż właściwa ilość przechowywana jest w relacji `Order contains Product`)

### Category
* `id` (Integer) - unikalny identyfikator kategorii, np. 1
* `name` (String) - nazwa kategorii, np. "Beverages"
* `description` (String) - opis, np. "Soft drinks, coffees, teas, beers, and ales"

### Order
* `id` (String) - unikalny identyfikator zamówienia, np. 10248
* `shipCity` (String) - miasto docelowe zamówienia, np. "Reims"
* `freight` (Boolean) - czy zamówienie zostało wysłane drogą morską, wartość 0 lub 1
* `requiredDate` (String) - data do której należało wysłać zamówienie, np. "1996-08-01"
* `shipName` (String) - nazwa przewoźnika, np. "Vins et alcools Chevalier"
* `shipPostalCode` (String) - docelowy kod pocztowy, np. "51100"
* `shipCountry` (String) - docelowe państwo, np. "France"
* `shippedDate` (Date) - data kiedy zamówienie zostało wysłane, np. "1996-07-16"
* `orderDate` (Date) - data zamówienia, np. "1996-07-04"
* `shipAddress` (String) - adres docelowy zamówienia (ulica i numer domu), np. "59 rue de l''Abbaye"

### Customer
* `id` (String) - unikalny identyfikator klienta, np. "ALFKI"
* `country` (String) - państwo, np. "Germany"
* `address` (String) - ulica oraz numer domu, np. "Obere Str. 57"
* `city` (String) - miasto klienta, np. "Berlin"
* `phone` (String) - numer telefonu, np. "030-0074321"
* `postalCode` (String) - kod pocztowy, np. "12209"
* `name` (String) - imię i nazwisko, np. "Maria Anders"
* `company` (String) - nazwa firmy, np. "Alfreds"
* `title` (String) - stanowisko pracy, np. "Sales Representative"
* `fax` (String) - numer fax, np. "030-0076545"

## Relacje

### Relacja "supplies" (Supplier supplies Product)

### Relacja "belongs to" (Product belongs to Category)

### Relacja "contains" (Order contains Product)

### Relacja "ordered by" (Order ordered by Customer)

