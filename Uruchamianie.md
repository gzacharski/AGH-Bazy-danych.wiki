## Uruchamianie
1. Wytworzenie obrazu Dockerowego dla back-endu
   ```shell script
   docker build -t back-end back-end
   ```
1. Wytworzenie obrazu Dockerowego dla front-endu
   ```shell script
   docker build -t front-end front-end
   ```
1. Wystartowanie Neo4j wraz z bazą Northwind, back-endu i front-endu w kontenerach Dockerowych:
   ```shell script
   docker-compose up -d
   ```

## Zatrzymywanie
1. Zatrzymanie działania bazy Neo4j w kontenerze Dockerowym: 
    ```shell script
    docker-compose down
    ```