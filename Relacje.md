## Relations
| Method | URL | Description | Status
| --- | --- | --- | --- |
|`POST` | `localhost:3000/api/orders/:order/customers/:customer` | Create **Ordered By** relation between Order and Customer.| In progress
|`GET` | `localhost:3000/api/suppliers/products` | Get all Suppliers and Products with relationship.|
|`GET` | `localhost:3000/api/suppliers/:supplier/products/:product` | Get relationship between Supplier and Product.|
|`GET` | `localhost:3000/api/suppliers/:id/products` | Get Products supplied by Supplier.|  In progress
|`GET` | `localhost:3000//api/products/:id/suppliers` | Get Suppliers which supplies Product.|  In progress
|`POST` | `localhost:3000/api/suppliers/:supplier/products/:product` | Create relationship **Supplies** between Supplier and Product.| In progress
|`PUT` | `localhost:3000/api/suppliers/:supplier/products/:product` | Update relationship **Supplies** between Supplier and Product.|
|`DELETE` | `localhost:3000/api/suppliers/:supplier/products/:product` | Delete relationship **Supplies** between Supplier and Product.|