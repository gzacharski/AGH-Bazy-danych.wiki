## Wstęp
Celem tej sekcji jest opis transformacji danych pochodzących z relacyjnej bazy danych do modelu grafowego w bazie Neo4j.\
Dane wyjściowe zostały dostarczone przez Prowadzącego zajęcia z przedmiotu "Bazy danych". 

## Baza Northwind
Przedmiotem analizy jest baza danych Northwind opisująca system sprzedaży produktów tzn. przechowywanie danych o klientach, produktach, zamówieniach realizowanych przez klientów, stan magazynowy, informacje o dostawcach oraz spedytorach, jak również dane o pracownikach. 
![](https://github.com/gzacharski/AGH-Bazy-danych/blob/main/wiki/images/BazaNorthwind_tabele.PNG "ERD")\
Rys 1. Diagram związków encji (ERD) dla bazy Northwind

## Transformacja do modelu grafowego
Rozpoczynając modelowanie w bazie Neo4j trzeba zaznaczyć kilka poniższych faktów, które są obligatoryjne do poprawnego przekształcenia relacyjnej bazy danych na grafową: 
1. Każdy wiersz w tabeli z relacyjnej bazy danych odpowiada węzłowi węzłowi w grafowej bazie danych.
1. Nazwa tej tabeli odpowiada etykiecie jaką posiada danych węzeł.
1. Złącznie (JOIN) lub klucz obcy stanowi relację pomiędzy węzłami.

Pamiętając o tych trzech powyższych faktach, możemy przystąpić do modelowania grafowej bazy danych w Neo4j.

#### Modelowanie węzłów
* Każdy **wiersz** tabeli _Suppliers_ zostanie zamodelowany jako osobny **węzeł** z etykietą _Supplier_. Atrybuty (kolumny) każdego wiersza zostają zapisane w polu properties każdego węzła.

Podobnie postępujemy z innymi tabelami:
* Każdy **wiersz** tabeli _Products_ jest modelowany jako osobny **węzeł** z etykietą _Product_.
* Każdy **wiersz** tabeli _Categories_ jest modelowany jako osobny **węzeł** z etykietą _Category_.
* Każdy **wiersz** tabeli _Orders_ jest modelowany jako osobny **węzeł** z etykietą _Order_.
* Każdy **wiersz** tabeli _Employees_ jest modelowany jako osobny **węzeł** z etykietą _Employee_.
* Każdy **wiersz** tabeli _Shippers_ jest modelowany jako osobny **węzeł** z etykietą _Shipper_.
* Każdy **wiersz** tabeli _Shippers_ jest modelowany jako osobny **węzeł** z etykietą _Shipper_.
* Każdy **wiersz** tabeli _Customers_ jest modelowany jako osobny **węzeł** z etykietą _Customer_.
* Każdy **wiersz** tabeli _Territories_ jest modelowany jako osobny **węzeł** z etykietą _Territory_.
* Każdy **wiersz** tabeli _Regions_ jest modelowany jako osobny **węzeł** z etykietą _Regions_.
* Każdy **wiersz** tabeli _CustomerDemographics_ jest modelowany jako osobny **węzeł** z etykietą _Demography_.

Analizując diagram związków encji bazy Northwind (rys.1) możemy zauważyć, że nie zostały uwzględnione jeszcze następujące tabele: OrderDetails, EmployeeTerritories oraz CustomerCustomerDemo. Są to tabele łącznikowe realizujące relacje wiele do wielu i w bazie grafowej są one modelowane w postaci relacji pomiędzy węzłami.

#### Modelowanie relacji


## Model grafowy bazy danych Northwind
![](https://github.com/gzacharski/AGH-Bazy-danych/blob/main/wiki/images/graph.png)