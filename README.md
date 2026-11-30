# 🎵 Algoritmo de Recomendação de Músicas com Grafos (Neo4j)

Projeto do desafio da DIO: um sistema simples de recomendação de músicas usando banco de dados em grafos com Neo4j.

## Contexto do problema
Como recomendar músicas para uma pessoa com base no que outras pessoas parecidas já ouviram?

## Por que grafos?
Recomendação é um problema de **conexões**: usuário → música → artista → gênero. Em um banco relacional isso exigiria vários JOINs. No grafo, basta seguir os relacionamentos com uma consulta curta e legível.

## Modelo do grafo
![Modelo do grafo](modelo-grafo.png)

- **Usuario** (id, nome)
- **Musica** (id, titulo)
- **Artista** (nome)
- **Genero** (nome)
- `(Usuario)-[:OUVIU {execucoes}]->(Musica)`
- `(Musica)-[:INTERPRETADA_POR]->(Artista)`
- `(Musica)-[:DO_GENERO]->(Genero)`

## Dataset
Arquivos na pasta `data/`: `usuarios.csv` (8), `musicas.csv` (14) e `audicoes.csv` (33).

## Como executar
1. Crie uma instância no Neo4j (Aura Free).
2. Abra o **Query** e rode os scripts abaixo, um por vez.

```cypher
// Constraints (evitam duplicados)
CREATE CONSTRAINT usuario_id IF NOT EXISTS FOR (u:Usuario) REQUIRE u.id IS UNIQUE;
CREATE CONSTRAINT musica_id IF NOT EXISTS FOR (m:Musica) REQUIRE m.id IS UNIQUE;
CREATE CONSTRAINT artista_nome IF NOT EXISTS FOR (a:Artista) REQUIRE a.nome IS UNIQUE;
CREATE CONSTRAINT genero_nome IF NOT EXISTS FOR (g:Genero) REQUIRE g.nome IS UNIQUE;
```

```cypher
// 1) Usuários
LOAD CSV WITH HEADERS FROM 'https://raw.githubusercontent.com/leticiarozante010-web/Neo4j-musica/main/data/usuarios.csv' AS linha
MERGE (u:Usuario {id: toInteger(linha.id)})
SET u.nome = linha.nome;
```

```cypher
// 2) Músicas, artistas e gêneros
LOAD CSV WITH HEADERS FROM 'https://raw.githubusercontent.com/leticiarozante010-web/Neo4j-musica/main/data/musicas.csv' AS linha
MERGE (m:Musica {id: toInteger(linha.id)})
SET m.titulo = linha.titulo
MERGE (a:Artista {nome: linha.artista})
MERGE (g:Genero {nome: linha.genero})
MERGE (m)-[:INTERPRETADA_POR]->(a)
MERGE (m)-[:DO_GENERO]->(g);
```

```cypher
// 3) Audições (quem ouviu o quê e quantas vezes)
LOAD CSV WITH HEADERS FROM 'https://raw.githubusercontent.com/leticiarozante010-web/Neo4j-musica/main/data/audicoes.csv' AS linha
MATCH (u:Usuario {id: toInteger(linha.usuario_id)})
MATCH (m:Musica {id: toInteger(linha.musica_id)})
MERGE (u)-[o:OUVIU]->(m)
SET o.execucoes = toInteger(linha.execucoes);
```

Resultado: 34 nós e 61 relacionamentos (OUVIU 33, INTERPRETADA_POR 14, DO_GENERO 14).

![Grafo completo](grafo-completo.jpeg)

## Queries de negócio

### 1. Que músicas recomendar para a Ana?
Músicas que ela ainda não ouviu, mas que foram ouvidas por usuários com gosto parecido.

```cypher
MATCH (u:Usuario {nome:'Ana'})-[:OUVIU]->(:Musica)<-[:OUVIU]-(outro:Usuario)-[:OUVIU]->(rec:Musica)
WHERE NOT (u)-[:OUVIU]->(rec)
RETURN rec.titulo AS recomendacao, count(*) AS relevancia
ORDER BY relevancia DESC;
```
![Recomendação para a Ana](recomendacao-ana.jpeg)

**Insight:** "País Tropical" (5) e "Do Leme ao Pontal" (4) lideram, porque vários usuários que ouvem o mesmo que a Ana também ouvem essas faixas.

### 2. Quais são os artistas mais ouvidos?
```cypher
MATCH (:Usuario)-[o:OUVIU]->(:Musica)-[:INTERPRETADA_POR]->(a:Artista)
RETURN a.nome AS artista, sum(o.execucoes) AS total
ORDER BY total DESC;
```
![Artistas mais ouvidos](top-artistas.jpeg)

**Insight:** Charlie Brown Jr. (21) e Marisa Monte (20) são os mais ouvidos.

## Dificuldades e como resolvi
- **Relacionamento OUVIU não aparecia:** o script de audições ainda não tinha sido executado. Rodei o `LOAD CSV` e conferi com `MATCH ()-[r]->() RETURN type(r), count(*)`.
- **Título de música diferente do CSV:** corrigi o dado no banco e rodei a consulta de novo.
- **Query não executava:** o editor ofereceu uma sugestão de IA (Accept/Reject) e não rodou sozinho. Resolvi aceitando e clicando em Run.

## Tecnologias
Neo4j Aura, Cypher, Arrows.app, GitHub.
