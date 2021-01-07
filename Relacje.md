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

## Endpoints
| Method | URL | Description | Status
| --- | --- | --- | --- |
|`GET` | `localhost:3000/api/suppliers/products` | Get all Suppliers and Products with relationship.|
|`GET` | `localhost:3000/api/suppliers/:supplier/products/:product` | Get relationship between Supplier and Product.|
### Ordered By
| Method | URL | Description | Status
| --- | --- | --- | --- |
|`GET` | `localhost:3000/api/orders/customers/all` | Get **Ordered By** relationships.|  Done
|`GET` | `localhost:3000/api/orders/:order/customers/:customer` | Get **Ordered By** relationships between specific Order and Customer.|  Done
|`GET` | `localhost:3000/api/orders/:id/customers` | Get Cutomers who order the Order.|  Done
|`GET` | `localhost:3000/api/customers/:id/orders` | Get Orders ordered by the Customer.|  Done
|`POST` | `localhost:3000/api/orders/:order/customers/:customer` | Create **Ordered By** relationships between Order and Customer.| Done
|`DELETE` | `localhost:3000/api/orders/:order/customers/:customer` | Delete all **Ordered By** relationships between Order and Customer.| Done
### Supplies
| Method | URL | Description | Status
| --- | --- | --- | --- |
|`GET` | `localhost:3000/api/suppliers/products/all` | Get all **Supplies** relationships.|  Done
|`GET` | `localhost:3000//api/suppliers/:supplier/products/:product` | Get **Supplies** relationships between specific Supplier and Product.|  Done
|`GET` | `localhost:3000/api/suppliers/:id/products` | Get Products supplied by Supplier.|  Done
|`GET` | `localhost:3000//api/products/:id/suppliers` | Get Suppliers which supplies Product.|  Done
|`POST` | `localhost:3000/api/suppliers/:supplier/products/:product` | Create **Supplies** relationship between Supplier and Product.| Done
|`PUT` | `localhost:3000/api/suppliers/:supplier/products/:product` | Update **Supplies** relationship between Supplier and Product.|
|`DELETE` | `localhost:3000/api/suppliers/:supplier/products/:product` | Delete relationship **Supplies** between Supplier and Product.| Done
### Belongs To
| Method | URL | Description | Status
| --- | --- | --- | --- |
|`GET` | `localhost:3000/api/products/categories/all` | Get all **Belongs To** relationships.|  Done
|`GET` | `localhost:3000/api/products/:product/categories/:category` | Get **Belongs To** relationships between specific Product and Category.|  Done
|`GET` | `localhost:3000/api/products/:id/categories` | Get Categories assigned to the Product.|  Done
|`GET` | `localhost:3000/api/category/:id/products` | Get Products which Belong to category.|  Done
|`POST` | `localhost:3000/api/products/:product/categories/:category` | Create **Belongs To** relationship between Product and Category.| Done
|`DELETE` | `localhost:3000/api/orders/:order/products/:product` | Delete **Belongs To** relationship between Product and Category.| Done
### Contains
| Method | URL | Description | Status
| --- | --- | --- | --- |
|`GET` | `localhost:3000/api/orders/products/all` | Get all **Contains** relationships.|  Done
|`GET` | `localhost:3000/api/orders/products/:id` | Get **Contains** relationship by ID.|  Done
|`GET` | `localhost:3000/api/orders/:order/products/:product` | Get **Contains** relationships between specific Order and Product.|  Done
|`GET` | `localhost:3000/api/orders/:id/products` | Get Products contained in the Order.|  Done
|`GET` | `localhost:3000/api/products/:id/orders` | Get Orders which contain the Product.|  Done
|`POST` | `localhost:3000/api/orders/:order/products/:product` | Create **Contains** relationship between Order and Product.| Done
|`DELETE` | `localhost:3000/api/orders/:order/products/:product` | Delete **Contains** relationship between Order and Product.| Done
|`DELETE` | `localhost:3000/api/orders/products/:id` | Delete **Contains** relationship by ID.| Done
|`PUT` | `localhost:3000/api/orders/products/:id` | Update **Contains** relationship by ID.| Done
##### Sample Contains relationship body
```
  {
     "odId": 1,
     "unitPrice" : 15.89,
     "quantity" : "6",
     "discount" : "11.5"
   }
```