
1. Wystartowanie Neo4j w kontenerze Dockerowym:
    ```shell script
    docker-compose up -d
    ```
1. Utworzenie bazy Northwind (o ile nie była wcześniej utworzona) i dodanie danych:
    ```shell script
    docker exec neo4j-db cat /createNorthwind.cql | cypher-shell -u neo4j -p test
    ```
1. Wystartowanie aplikacji:
    ```shell script
    npm start
    ```