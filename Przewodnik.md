## Łączenie z bazą danych przy pomocy Node.js
[Kod w naszej aplikacji](https://github.com/gzacharski/AGH-Bazy-danych/blob/main/config/dbconfig.js)
```javascript
const neo4j=require('neo4j-driver');
const uri='bolt://localhost:7687'; 
const user='neo4j';
const password='test';

const driver=neo4j.driver(uri, neo4j.auth.basic(user,password));
const config={
    database: 'northwind',
    defaultAccessMode: neo4j.session.READ,
}
```
Aby połączyć się z bazą danych Neo4j przy pomocy Node.js należy podać URI na którym nasłuchuje serwer bazy danych, nazwę użytkownika oraz hasło. Dzięki temu otrzymujemy uchwyt `driver`. Podając nazwę bazy danych oraz dodatkowe parametry (w tym wypadku domyślny tryb dostępu) tworzymy konfigurację `config`. Przy pomocy `driver` i `config` możemy utworzyć sesję połączenia do bazy danych i wywoływać zapytania do bazy przy pomocy języka Cypher:
```javascript
const session = driver.session(config);
```

## Tworzenie zapytań do bazy danych
Mając uchwyt do sesji `session` możemy następnie przejść do tworzenia zapytania:
```javascript
const node_label = request.get('node_label');

    try {
        if (!node_label) throw new Error("Node label has not been specified.");

        const query = `MATCH (n:${node_label}) RETURN n`;

        const result = await session.readTransaction(tx => tx.run(query));
        const nodes = result.records.map(record => record.get(0).properties);

        response
            .status(200)
            .send({
                quantity: nodes.length,
                nodes
            })

    } catch (error) {
        //send response with status 500 if error took place
        response
            .status(500)
            .send({
                message: error.message
            });

    } finally {
        await session.close();
    }
```