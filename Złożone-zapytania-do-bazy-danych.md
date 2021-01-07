1. CRUD dla Customer, Supplier, Category (done).
1. CRUD dla Order (wszystko przesyłamy w body zapytania):
  - (Create) Składanie zamówienia za pomocą formularza: (POST /api/orders)
    - Ustawienie Order properties
    - Wybranie z listy Customera
    - Wybranie z listy Productów (wiele)
  - (Read) Wyświetlenie wszystkich zamówień (wszystkie powyższe dane) (GET /api/orders)
  - (Update) Edycja wszystkich pól (np. przy zmianie Customera, usunąć stare połączenie do poprzedniego Customera) (PUT /api/orders/:order)
  - (Delete) Usuwanie zamówienia (DELETE /api/orders/:order)
1. CRUD dla Product (wszystko przesyłamy w body zapytania).
  - (Create) Dodawanie produktu (POST /api/products)
    - Ustawienie Product properties
    - Wybranie z listy Suppliera
    - Wybranie z listy Categorii (wiele)
  - (Read) Wyświetlenie wszystkich produktów (GET /api/products)
  - (Update) Edycja wszystkich pól (PUT /api/products/:product)
  - (Delete) Usuwanie produktu (DELETE /api/products/:product)
1. Lista wszystkich produktów zakupiona przez danego Użytkownika (we frontendzie w tej samej zakładce co CRUD dla Customer) (w danym okresie czasu) [Grzegorz]
1. Lista Użytkowników obsłużona przez danego Dostawcę (Supplier) (we frontendzie w tej samej zakładce co CRUD dla Supplier) (w danym okresie czasu) [Bartosz] - zrobione wykorzystując kilka zapytań do bazy: _/api/suppliers/:id/customers/:from/:to/manyqueries_ oraz wykorzystując jedno złożone: _/api/suppliers/:id/customers/:from/:to/onequery_, wykorzystanie tego w przyszłości do pomiarów wydajności
1. Statystyka przychodów dla poszczególnych produktów i ewentualnie później zagregowane dla kategorii (we frontendzie osobna zakładka Stats) [Marcin]