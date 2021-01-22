# Pisanie kodu Cypher

Więcej przykładów znajduje się w [CRUD dla produktu](https://github.com/gzacharski/AGH-Bazy-danych/wiki/Operacje-CRUD-dla-produktu), [CRUD dla zamówień](https://github.com/gzacharski/AGH-Bazy-danych/wiki/Operacje-CRUD-do-sk%C5%82adania-zam%C3%B3wie%C5%84) oraz [Statystyki](https://github.com/gzacharski/AGH-Bazy-danych/wiki/Statystyki).

## Relacje

#### Utworzenie relacji pomiędzy dwoma istniejącymi węzłami
_query:_ `MATCH (a:Node),(b:Node) WHERE a.id =$idA AND b.id=$idB CREATE (a)-[r:RELTYPE]->(b) RETURN type(r)`<br>
_params:_ `{idA: Number.parseInt(idA), idB: Number.parseInt(idB)}`
#### Wyszukaj relację pomiędzy dwoma istniejącymi węzłami
_query:_ `MATCH (a:Node)-[r:RELTYPE]->(b:Node) RETURN r`
#### Zaktualizuj właściwości (properties) relacji
_query:_ `MERGE (a:Node)-[r:RELTYPE{id:$id}]->(b:Node) SET r+=$properties RETURN r`<br>
_params:_ `{id: Number.parseInt(id), properties: bodyParsed}`
#### Usuń relację na podstawie jej ID
_query:_ `MATCH (a:Node)-[r:RELTYPE]->(b:Node) WHERE r.id=$id DELETE r`<br>
_params:_ `{id: Number.parseInt(id)}`
#### Usuń wszystkie relacje pomiędzy dwoma węzłami
_query:_ `MATCH (a:Node)-[r:RELTYPE]->(b:Node) WHERE a.id=$idA AND a.id=$idB DELETE r`<br>
_params:_ `{idA: Number.parseInt(idA), idB: Number.parseInt(idB)}`

### Utworzenie relacji w Express.js
#### Warunki wstępne
1. Utworzony schemat bazy danych

#### Utworzenie relacji
1. Utwórz endpoint eg. _/api/nodes/all_
1. Zadeklaruj funkcję związaną z endpointem w pliku _index.js_
1. Zaimplementuj logikę funkcji w pliku _Controller.js_