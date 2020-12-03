## Relations
| Method | URL | Description |
| --- | --- | --- |
|`PUT` | `localhost:3000/api/orderbyrelation/order/:order/customer/:customer` | Create **Order By** relation between Order and Customer.|
|`GET` | `localhost:3000/api/suppliers/products` | Get all Suppliers and Products with relationship.|
|`GET` | `localhost:3000/api/suppliers/:supplier/products/:product` | Get relationship between Supplier and Product.|
|`POST` | `localhost:3000/api/suppliers/:supplier/products/:product` | Create relationship **Order_By** between Supplier and Product.|
|`PUT` | `localhost:3000/api/suppliers/:supplier/products/:product` | Update relationship **Order_By** between Supplier and Product.|
|`DELETE` | `localhost:3000/api/suppliers/:supplier/products/:product` | Delete relationship **Order_By** between Supplier and Product.|