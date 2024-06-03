`INHERITS` (errata)
-
Votre consoeur a regardé de plus près: il semble que l'héritage dans PostgreSQL ne soit pas complétement implémenté, d'où l'absence d'héritage de certaines contraintes importantes.

- Selon la documentation officielle: <https://www.postgresql.org/docs/current/ddl-inherit.html#:~:text=All%20check%20constraints%20and%20not,key%20constraints)%20are%20not%20inherited>.

- Selon ChatGPT (attention: un LLM peut "halluciner"): https://chatgpt.com/share/0f7f6152-d824-46b0-b87f-7d97a65032d9


`CONSTRAINT`: TABLE & COLUMN
-
Etant donné qu'une contrainte (`PRIMARY KEY`, `UNIQUE`, `INDEX`, `CHECK`, etc.) peut être appliquée à **1..n colonnes**, on appelle:

- Les **contraintes de colonnes**, qui s'appliquent à une **seule colonne**
- Les **contraintes de tables**, qui s'appliquent à **plusieurs colonnes**

Ainsi, on peut (UNIQUE multiple):
```sql
CREATE TABLE person (
  id SERIAL PRIMARY KEY,
  name TEXT NOT NULL,
  surname TEXT NOT NULL,
  UNIQUE (name, surname)
)
```

Ou même (PRIMARY KEY multiple):
```sql
DROP TABLE person;
CREATE TABLE person (
  name TEXT NOT NULL,
  surname TEXT NOT NULL,
  PRIMARY KEY (name, surname)
)
```
Et donc (FOREIGN KEY multiple):
```sql
CREATE TABLE person_order (
  id SERIAL PRIMARY KEY,
  person_name TEXT NOT NULL,
  person_surname TEXT NOT NULL,
  amount NUMERIC NOT NULL CHECK (amount >= 0),
  FOREIGN KEY (person_name, person_surname) REFERENCES person (name, surname)
)
```


`WITH` & `UNION`
-
`WITH`
  <br>Note: WITH vs. VIEW
  <br>https://www.postgresql.org/docs/current/queries-with.html

`UNION`
  <br>Note: horizontal JOIN vs. vertical UNION
  <br>https://www.postgresql.org/docs/current/queries-union.html
  <br>https://www.postgresql.org/docs/current/sql-values.html (see examples with UNION) 


`FUNCTION` & `TRIGGER`
-
`FUNCTION`: Ecrite en langage **PL/pgSQL**, permet d'automatiser des commandes SQL arbitraires
  <br>Explications: https://www.postgresql.org/docs/current/sql-createfunction.html

`TRIGGER`: Permet de déclencer l'exécution d'une `FUNCTION` lorsque un événement spécifié se produit, p.ex lors d'un: `INSERT INTO personne (...) VALUES (...)`
  <br>ou `DELETE FROM personne WHERE id = 1`
  <br>Explications: https://www.postgresql.org/docs/current/sql-createtrigger.html
  <br>Example: Update field `lastmodified`: https://stackoverflow.com/a/8745713/1300775


`VACUUM`
-
<!-- TODO: Move this to 12-Administration.md -->
Pour être très performant au quotidien, PostgreSQL ne nettoie pas toujours ses données de travail: les modifications de données laissent des "trous" dans les stockages de tables, d'index, etc.

Ainsi, il faut effectuer un `VACUUM`, manuellement ou de manière automatisée, pendant les heures creuse d'utilisation du serveur.

Pour ce faire, il faut exécuter la commande `VACUUM`. Voici la [documentation officielle PostgreSQL](https://www.postgresql.org/docs/current/sql-vacuum.html) et faites vos propres recherches.


`EXPLAIN`
-
En préfixant votre requête SQL par l'instruction `EXPLAIN`, PostgreSQL vous explique exactement ce qu'il a fait pour vous fournir le resultat !

Ceci est utile pour comprendre quels mécanismes internes ont été mis en action, et pour optimiser les requêtes et la structure de données (typiquement ajouter des INDEX sur les colonnes impliquées dans les WHERE).

Voyez par vous-même: https://www.postgresqltutorial.com/postgresql-tutorial/postgresql-explain/
