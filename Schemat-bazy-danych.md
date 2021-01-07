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

### Category

### Order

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

