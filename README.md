# Arquivos da aula de banco de dados (03/11/2025)

Esse repositório contém arquivos da aula.

## Como rodar

Dentro da pasta que contém o `docker-compose.yml`, execute:  

`docker compose up -d`

## Acesse o browser

O Neo4j Browser é uma página web. Ele foi usado para executar as queries na database durante a aula.  

Ele é acessível em:  
`localhost:7474`

Se conecte com a database com as seguintes credenciais (que foram especificadas no Docker Compose):  

Username: `neo4j`  
Password: `teste123`  

## Comandos executados durante a aula

Os comandos abaixos não possuem as mesmas strings que os comandos usados durante a aula.  

`CREATE (f:Pessoa {nome: "Roberto", cidade: 'Belford Roxo'})`  
`CREATE (f:Pessoa {nome: "Carlos", cidade: 'Tanguá'})`  
`CREATE (f)-[:CONHECE]->(g);`  
`MATCH (n) RETURN (n);`  

## Observações

Os arquivos dentro da pasta plugins (gerada após iniciar o contêiner Docker) não são binários. Note que os arquivos são `.jar`, ou "**J**ava **AR**chive" (JAR).  

Por se tratar de um ficheiro (archive), você pode alterar a extensão do arquivo de `.jar` para `.zip` e acessar o seu conteúdo. Ele pode não ser muito "legível", pois deve conter bytecode (código Java compilado) e outros recursos que não são necessariamente código Java.  

Portanto, arquivos `.jar` não são binários, mas um arquivo que agrega as classes e recursos do programa (e metadados).
