## Uruchamianie
1. Wystartowanie Neo4j wraz z bazą Northwind w kontenerze Dockerowym: 
    ```shell script
    docker-compose up -d
    ```
1. Zainstalowanie bibliotek:
    ```shell script
    npm install
    ```
1. Wystartowanie aplikacji back-endu:
    ```shell script
    npm start
    ```
1. Przejście do folderu front-end:
    ```shell script
    cd front-end
    ```
1. Zainstalowanie bibliotek:
    ```shell script
    npm install
    ```
1. Wystartowanie aplikacji front-endu:
    ```shell script
    npm start
    ```
## Zatrzymywanie
1. Zatrzymanie działania bazy Neo4j w kontenerze Dockerowym: 
    ```shell script
    docker-compose down
    ```
1. Zatrzymanie działania aplikacji front-endu oraz back-endu:\
   W uruchomionych terminalach należy wcisnąć kombinację klawiszy: 
    ```shell script
    Ctrl+C
    ```