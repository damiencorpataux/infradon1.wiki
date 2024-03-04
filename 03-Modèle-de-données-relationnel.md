Un SGBDR permet de gérer des *modèles de données relationnels* contient des *databases* qui contiennent des *schemas* qui contiennent des *tables* qui contiennent des *colonnes* qui sont formés de *types*, de *relations*, de *contraintes* et d'*indexes*.

Dans un modèle de données relationnel, nous trouverons notamment les éléments suivants:
- **Database**: Unité racine d'un ensemble de données (personnes, clients, commandes, paiements, etc.), les databases sont cloisonnées et n'ont pas accès entre elles
- **Schema**: Permet de séparer les *tables* en groupes sémantiquement cohérents
- **Table**: Permet de définir un *entité* et ses *champs* (terme relationnel: les *colonnes*)
- **Column**: Unité représentant un *champs* d'une entité
- **Type**: Unité définissant el type de donnée contenu dans un *colonne* (booléen, numérique, caractère, chaîne de caractère, etc.)
- **Relation**: Unité liant une ou plusieurs *tables*
- **Constraint**: Unité permettant le contrôle des données lors de la modification de données 
- **Index**: Unité permettant d'accélérer l'interrogation des données

Afin de *créer*, *peupler* et *interroger* notre *modèle de données*, nous utilisons des *instructions SQL* (ou *SQL statement*)s:
**Créer database**
- `CREATE DATABASE`
  <br>https://www.postgresql.org/docs/current/sql-createdatabase.html
- `ALTER DATABASE`
  <br>https://www.postgresql.org/docs/current/sql-alterdatabase.html
- `DROP DATABASE`
  <br>https://www.postgresql.org/docs/current/sql-dropdatabase.html

**Créer tables**
- `CREATE TABLE`
  <br>https://www.postgresql.org/docs/current/sql-createtable.html
- `ALTER TABLE`
  <br>https://www.postgresql.org/docs/current/sql-altertable.html
- `DROP TABLE`
  <br>https://www.postgresql.org/docs/current/sql-droptable.html

**Peupler, modifier et supprimer:**
- `INSERT INTO table VALUES (...)`
  <br>https://www.postgresql.org/docs/current/sql-insert.html
- `DELETE FROM table WHERE ...`
  <br>https://www.postgresql.org/docs/current/sql-delete.html
- `UPDATE table WHERE ...`
  <br>https://www.postgresql.org/docs/current/sql-update.html
- Condition:
  - `WHERE`
    <br>https://www.postgresql.org/docs/7.1/queries.html
    <br>https://www.postgresqltutorial.com/postgresql-tutorial/postgresql-where/

**Interroger**
- Statement: `SELECT`
  <br>https://www.postgresql.org/docs/current/sql-select.html
  - Table source: `FROM`
    <br>https://www.postgresql.org/docs/7.1/queries.html#QUERIES-FROM
  - Condition: `WHERE`
    <br>https://www.postgresql.org/docs/7.1/queries.html#QUERIES-WHERE
  - Jointure: `JOIN`
    <br>https://www.postgresql.org/docs/current/tutorial-join.html
  - ...et tous les autres composants d'une *requête SQL* pour *interrogation des données*:
    <br>https://www.postgresql.org/docs/7.1/queries.html

A vous de jouer:
- Cherchez sur le web des tutoriaux vous permettant d'essayer ces instructions et d'en comprendre le fonctionnement


Les types
-
Au sens large, un *type de donnée* définit la manière dont une donnée va être encodée (en binaire) lors de son insertion dans un système numérique - ici un *SGBDR*.

Parmi les types les plus répandus, nous avons par exemple:
- Booléen (`BOOLEAN`)
- Nombre entier (`SMALLINT`, `INTEGER`, `BIGINT`)
- Nombre à virgule flottante (`NUMERIC`)
- Chaine de caractère à longueur variable (`VARCHAR`)
- Chaine de caractère à longueur arbitraire (`TEXT`)
- Séeuqnce (`SERIAL`), nombre auto-incrémenté utilisé pour les clés primaire

Dans Postgres, nous trouvons:
- Les types *built-in*: intégrés nativement au système
  - https://www.postgresql.org/docs/current/datatype.html

- Les types personalisé: définissable par le language PL/SQL, que nous ne verrons pas dans ce cours
  - Par exemple, PostGIS (type géographiques)
    <br>https://postgis.net/documentation/getting_started/


Les opérateurs
-
- `+`, eg. `SELECT 1+1`
- `-`, eg. `SELECT 10-1`
- `*`, eg. `SELECT 2*2`
- `/`, eg. `SELECT 10/2`
- `^`, eg. `SELECT 3^2`
  - Trouvez sur internet une liste de fonctions built-in Postgres et essayez en quelques unes
  - Notez vos essais, résultats et surtout: vos observations personnelles


Les fonctions
-
- `SUM()`, eg. `SELECT SUM(1, 2, 3)`
- `AVG()`, eg. `SELECT AVG(1, 2, 3)`
- `CONCAT()`, eg. `SELECT CONCAT('abc', ' ', 'def')`
- `COUNT()`, eg. `SELECT COUNT(*) FROM table`
  - Trouvez sur le web une liste de fonctions built-in dans Postgres, leurs définition et usage - et essayez en quelques unes
  - Notez vos essais, résultats et surtout: vos observations personnelles


Exercice
-
Opérations de base (sans stockage de données):
- `SELECT 1 + 2`
- `SELECT 1 + 'A'`
- `SELECT CONCAT('A', 'B')`
- `SELECT CONCAT('A', CAST(1 AS TEXT))`
- `SELECT AVG(2, 4)`
- `SELECT AVG(2, '4')`
- `SELECT AVG(2, CAST('4' AS INTEGER))`

Opérations sur la *structure de données*:
- `CREATE DATABASE mydatabase`
- List databases (dans `psql`: `\l`)
- Select database (dans `psql`: `\c mydatabase`)
- `CREATE TABLE personne (id SERIAL, name TEXT)`
- List tables (dans `psql`: `\d` ou `\dt`)
- Describe table (dans `psql`: `\d personne`)

Opérations sur les *données* (peuplement):
- `INSERT INTO personne (name) VALUES ('Mon Nom')`
- `INSERT INTO personne (name) VALUES ('Ton Nom')`
- `INSERT INTO personne (name) VALUES ('Son Nom')`

Interrogation des données:
- `SELECT * FROM personne`
- `SELECT * FROM personne WHERE name = 'Mon Nom'`
- `SELECT * FROM personne WHERE name = 'Mon Nom' OR name = 'Ton Nom'`
- `SELECT * FROM personne WHERE name LIKE 'Mon'`
- `SELECT * FROM personne WHERE name LIKE 'Mon%'`
- `SELECT * FROM personne WHERE name LIKE '%'`
- `SELECT * FROM personne WHERE name LIKE 'Mon%' OR name LIKE 'Ton%'`
- `SELECT * FROM personne WHERE NOT name LIKE 'Son%'`
- `SELECT COUNT(*) FROM personne`
- `SELECT string_agg(name, ', ') FROM personne`


Take Away
=
...todo
