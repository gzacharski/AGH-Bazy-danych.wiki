# Pisanie kodu Cypher

## Relacje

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