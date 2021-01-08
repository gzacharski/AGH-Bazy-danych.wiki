## Relations
### Generic Cypher Methods implementations
#### Create Relationship between two existing Nodes
_query:_ `MATCH (a:Node),(b:Node) WHERE a.id =$idA AND b.id=$idB CREATE (a)-[r:RELTYPE]->(b) RETURN type(r)`<br>
_params:_ `{idA: Number.parseInt(idA), idB: Number.parseInt(idB)}`
#### Search Relationship between two existing Nodes
_query:_ `MATCH (a:Node)-[r:RELTYPE]->(b:Node) RETURN r`
#### Update Relationship properties
_query:_ `MERGE (a:Node)-[r:RELTYPE{id:$id}]->(b:Node) SET r+=$properties RETURN r`<br>
_params:_ `{id: Number.parseInt(id), properties: bodyParsed}`
#### Delete Relationship by ID
_query:_ `MATCH (a:Node)-[r:RELTYPE]->(b:Node) WHERE r.id=$id DELETE r`<br>
_params:_ `{id: Number.parseInt(id)}`
#### Delete all Relationship between two Nodes
_query:_ `MATCH (a:Node)-[r:RELTYPE]->(b:Node) WHERE a.id=$idA AND a.id=$idB DELETE r`<br>
_params:_ `{idA: Number.parseInt(idA), idB: Number.parseInt(idB)}`

### Creating relationship in Express.js
#### Prerequisites
1. Created project schema

#### Creating a relationship
1. Create endpoint eg. _/api/nodes/all_
1. Declare method related with endpoint in _index.js_ file
1. Implement logic in _Controller.js_ file

### "ordered by" (Order ordered by Customer)
| Metoda | URL | Opis | Status
| --- | --- | --- | --- |
|`GET` | `localhost:3000/api/orders/customers/all` | Pokaż wszystkie relacje typu "ordered by". |  Zrobione
|`GET` | `localhost:3000/api/orders/:order/customers/:customer` | Pokaż relacje "ordered by" pomiędzy podanym klientem i zamówieniem. |  Zrobione
|`GET` | `localhost:3000/api/orders/:id/customers` | Pokaż klientów który zamówili dane zamówienie. |  Zrobione
|`GET` | `localhost:3000/api/customers/:id/orders` | Pokaż zamówienia zamówione przez danego klienta. |  Zrobione
|`POST` | `localhost:3000/api/orders/:order/customers/:customer` | Utwórz relację "ordered by" pomiędzy zamówieniem a klientem. | Zrobione
|`DELETE` | `localhost:3000/api/orders/:order/customers/:customer` | Usuń relację pomiędzy zamówieniem a klientem. | Zrobione
### "supplies" (Supplier supplies Product)
| Metoda | URL | Opis | Status
| --- | --- | --- | --- |
|`GET` | `localhost:3000/api/suppliers/products/all` | Pokaż wszystkie relacje typu "supplies". |  Zrobione
|`GET` | `localhost:3000//api/suppliers/:supplier/products/:product` | Pokaż relacje typu "supplies" pomiędzy danym dostawcą a danym produktem. |  Zrobione
|`GET` | `localhost:3000/api/suppliers/:id/products` | Pokaż produkty dostarczane przez danego dostawcę. |  Zrobione
|`GET` | `localhost:3000//api/products/:id/suppliers` | Pokaż dostawcę dostarczającego dany produkt. |  Zrobione
|`POST` | `localhost:3000/api/suppliers/:supplier/products/:product` | Utwórz relację "supplies" pomiędzy danym dostawcą a danym produktem. | Zrobione
|`PUT` | `localhost:3000/api/suppliers/:supplier/products/:product` | Uaktualnij relację "supplies" pomiędzy danym dostawcą a danym produktem. |
|`DELETE` | `localhost:3000/api/suppliers/:supplier/products/:product` | Usuń relację "supplies" pomiędzy danym dostawcą a danym produktem.| Zrobione
### "belongs to" (Product belongs to Category)
| Metoda | URL | Opis | Status
| --- | --- | --- | --- |
|`GET` | `localhost:3000/api/products/categories/all` | Pokaż wszytkie relacje typu "belongs to". |  Zrobione
|`GET` | `localhost:3000/api/products/:product/categories/:category` | Pokaż relację typu "belongs to" pomiędzy danym produktem i daną kategorią. |  Zrobione
|`GET` | `localhost:3000/api/products/:id/categories` | Pokaż kategorie do których należy dany produkt. |  Zrobione
|`GET` | `localhost:3000/api/category/:id/products` | Pokaż produkty, które należą do danej kategorii. |  Zrobione
|`POST` | `localhost:3000/api/products/:product/categories/:category` | Utwórz relację "belongs to" pomiędzy danym produktem a daną kategorią. | Zrobione
|`DELETE` | `localhost:3000/api/orders/:order/products/:product` | Usuń relację "belongs to" pomiędzy danym produktem a daną kategorią.| Zrobione
### "contains" (Order contains Product)
| Metoda | URL | Opis | Status
| --- | --- | --- | --- |
|`GET` | `localhost:3000/api/orders/products/all` | Pokaż wszystkie relacje typu "contains". |  Zrobione
|`GET` | `localhost:3000/api/orders/products/:id` | Pokaż relację typu "contains" dla danego produktu. |  Zrobione
|`GET` | `localhost:3000/api/orders/:order/products/:product` | Pokaż relację typu "contains" pomiędzy danym zamówieniem a danym produktem. |  Zrobione
|`GET` | `localhost:3000/api/orders/:id/products` | Pokaż produkty zawarte w danym zamówieniu. |  Zrobione
|`GET` | `localhost:3000/api/products/:id/orders` | Pokaż zamówienia na dany produkt. |  Zrobione
|`POST` | `localhost:3000/api/orders/:order/products/:product` | Utwórz relację typu "contains" pomiędzy danym zamówieniem a produktem. | Zrobione
|`DELETE` | `localhost:3000/api/orders/:order/products/:product` | Usuń relację typu "contains" pomiędzy danym zamówieniem a produktem. | Zrobione
|`DELETE` | `localhost:3000/api/orders/products/:id` | Usuń relację typu "contains" na podstawie jej ID. | Zrobione
|`PUT` | `localhost:3000/api/orders/products/:id` | Uaktualnij relację typu "contains" na podstawie jej ID. | Zrobione
##### Przykładowe body zapytania dla relacji Contains
```
  {
     "odId": 1,
     "unitPrice" : 15.89,
     "quantity" : "6",
     "discount" : "11.5"
   }
```