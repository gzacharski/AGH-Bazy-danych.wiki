Aby stworzyć REST API, które pod spodem wykonuje zapytania w języku Cypher do bazy danych Neo4j należy wykonać następujące kroki:
1. Konfiguracja i łączenie z bazą danych przy pomocy Node.js
1. Konfiguracja aplikacji webowej, która będzie udostępniać REST API
1. Utworzenie odpowiednich mapowań dla REST API
1. Utworzenie funkcji, które pod spodem korzystają z bazy danych i będą wywoływane gdy REST API otrzyma zapytanie

## Konfiguracja i łączenie z bazą danych przy pomocy Node.js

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
(Kod w naszej aplikacji: [dbconfig.js](https://github.com/gzacharski/AGH-Bazy-danych/blob/main/config/dbconfig.js).)


## Konfiguracja aplikacji webowej, która będzie udostępniać REST API

Na początek można ustawić opcjonalne parametry, w tym wypadku umożliwiamy aplikacji używanie formatu JSON, wsparcie dla ciasteczek (cookies) oraz dodatkowe headery, które później pozwolą innym aplikacjom takim jak aplikacja frontendowa wysyłanie zapytań do REST API: 
```javascript
const bodyParser=require('body-parser');
const cookieParser = require('cookie-parser');
const express = require('express');

const app=express();
app.use(bodyParser.json());
app.use(bodyParser.urlencoded({extended:true}));
app.use(cookieParser());
app.use(function(req,res,next){
    res.header("Access-Control-Allow-Origin","*");
    res.header("Access-Control-Allow-Headers","Origin, X-Requested-With, Content-Type, Accept");
    next();
});
```
(Kod w naszej aplikacji: [app.js](https://github.com/gzacharski/AGH-Bazy-danych/blob/main/app.js).)

Następnie definiujemy router, który będzie odpowiedzialny za kierowanie zapytań pod odpowiednie adresy URL (na tą chwilę nie ma żadnych mapowań, ale tym zajmiemy się w następnym kroku), dodatkowo definiujemy port na którym serwer będzie nasłuchiwać:
```javascript
const router = express.Router();
app.use('/',router);
const serverPort=3000;
app.set('port', process.env.PORT || serverPort);
app.listen(app.get('port'), ()=>{
    console.log(`Listening on ${server.address().port}`);
});
```
(Kod w naszej aplikacji: [server.js](https://github.com/gzacharski/AGH-Bazy-danych/blob/main/server.js) oraz [app.js](https://github.com/gzacharski/AGH-Bazy-danych/blob/main/server.js).)

## Utworzenie odpowiednich mapowań dla REST API na przykładzie pobierania wszystkich klientów (getAllCustomers). 
```javascript
router.get('/api/customers', getAllCustomers);
```
Powyższe mapowanie zapewnia, że po otrzymaniu zapytania typu GET pod adres `localhost:3000/api/customers` (przy lokalnym uruchomieniu aplikacji) zostanie wywołana funkcja `getAllCustomers`. Router umożliwia także definiowanie więcej niż jednej funkcji do obsłużenia zapytania, na przykład:
```javascript
router.get('/api/customers', urgentTaskBeforeGettingCustomers, getAllCustomers);
```
W ten sposób najpierw zostanie wywołana funkcja `urgentTaskBeforeGettingCustomers`, a następnie po jej zakończeniu wywołana zostanie funkcja `getAllCustomers`. Tej drugiej metody używamy w aplikacji, jednak dla przejrzystości tego tutoriala w dalszej jego części będziemy używać prostszej metody pierwszej (`router.get('/api/customers', getAllCustomers)`).

(Kod w naszej aplikacji: [index.js](https://github.com/gzacharski/AGH-Bazy-danych/blob/main/routes/index.js).)

## Utworzenie funkcji, które pod spodem korzystają z bazy danych i będą wywoływane gdy REST API otrzyma zapytanie
```javascript
router.get('/api/customers', getAllCustomers);
```
Mamy teraz utworzone mapowanie dla pokazywania wszystkich klientów, brakuje jedynie implementacji funkcji `getAllCustomers`.

Używając wcześniej utworzonych `driver` oraz `config` możemy rozpocząć sesję bazodanową:
```javascript
getAll = async (request, response) => {
    const session = driver.session(config);
    const nodeLabel = "Customer";
    const query = `MATCH (n:${nodeLabel}) RETURN n`;
    try {
        const result = await session.readTransaction(tx => tx.run(query));
        const nodes = result.records.map(record => record.get(0).properties);
        /*
          operacja powiodła się, można zwrócić wynik
        */
    } catch (error) {
        /*
          obsługa błędu
        */
    } finally {
        await session.close();
    }
}
```
Następnie tworzymy zapytanie Cypher, które ma zwrócić wszystkie węzły typu `Customer`. Po tym wywołujemy to zapytanie w obrębie transakcji (`session.readTransaction(tx => tx.run(query))`). Ze każdego zwróconego rekordu wyciągamy jedynie pierwszy wynik, który jest węzłem. W przypadku gdyby nasz kod Cypher wyglądał np. `MATCH (o:Order)-[r:ORDERED_BY]->(c:Customer) RETURN r,c` nasz rekord składałby się z dwóch elementów (r - ORDERED_BY oraz c - Customer), wtedy należałoby inaczej utworzyć wynik. Jeśli wszystko zakończyło się bezbłędnie, możemy zwrócić wynik, jeśli zaś nie, zwracamy błąd. Na sam koniec zamykamy sesję bazodanową, niezależnie od tego czy wcześniej wystąpił błąd czy nie.

Tak wygląda cały kod wraz ze zwróceniem odpowiedniego statusu HTTP oraz wyniku lub wiadomości o błędzie:
```javascript
getAll = async (request, response) => {
    const session = driver.session(config);
    const nodeLabel = "Customer"
    try {
        const query = `MATCH (n:${nodeLabel}) RETURN n`;
        const result = await session.readTransaction(tx => tx.run(query));
        const nodes = result.records.map(record => record.get(0).properties);
        response
            .status(200)
            .send({
                quantity: nodes.length,
                nodes
            })
    } catch (error) {
        response
            .status(500)
            .send({
                message: error.message
            });
    } finally {
        await session.close();
    }
}
```
(Kod w naszej aplikacji: [Controller.js](https://github.com/gzacharski/AGH-Bazy-danych/blob/main/controllers/Controller.js).)