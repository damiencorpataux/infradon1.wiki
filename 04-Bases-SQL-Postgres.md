Données relationnelles dans Postgres
-
Un SGBDR comme Postgres permet de gérer des *données relationnelles*. Ces données sont stockées sous forme d'*enregistrements* dans des *tables* composées de *colonnes*, chaque *colonne* étant définie par un *type*, et d'autres options comme des *index*, des *contraintes*, etc.

Les *tables* peuvent être organisées par projet dans une *database*, éventuellement sous-organisés via des *schemas*. Ce sont les *schémas* qui contiennent directement les *tables* qui contiennent nos précieuses données.

Entre les *tables*, il y a des *relations* qui sont à la base du concept de *données relationnelles*.

Dans Postgres, nous trouverons notamment les objets suivants:
- **Database**: Unité racine d'un ensemble de données (personnes, clients, commandes, paiements, etc.), les databases sont cloisonnées et n'ont pas accès entre elles
- **Schema**: Permet de séparer les *tables* en groupes sémantiquement cohérents - nous utilisons uniquement le schéma par défaut `public`
- **Table**: Permet de définir un *entité* et ses *champs* (terme relationnel: les *colonnes*)
- **Column**: Unité représentant un *champs* d'une entité
- **Type**: Unité définissant el type de donnée contenu dans un *colonne* (booléen, numérique, caractère, chaîne de caractère, etc.)
- **Relation**: Unité liant une ou plusieurs *tables*
- **Constraint**: Unité permettant le contrôle des données lors de la modification de données 
- **Index**: Unité permettant d'accélérer l'interrogation des données

![Data objects in Postgres](img/postgres-objects-hierarchy.drawio.png)


Les opérations CRUD
-
Nous parlons d'opérations CRUD pour
- **Create**: créer des entités (`CREATE` ou `INSERT INTO`)
- **Read**: lire le contenu des entités, ou les lister
- **Update**: modifier le contenu des entités
- **Delete**: supprimer le contenu du entités

Afin de *créer*, *peupler* et *interroger* notre *modèle de données*, nous utilisons des *instructions SQL* (ou *SQL statements*):

**Databases**
- `CREATE DATABASE`: Créer base de données
  <br>https://www.postgresql.org/docs/current/sql-createdatabase.html
- `\list` ou `\l` (dans `psql`): Lister les bases de données existantes
  <br>https://www.postgresql.org/docs/current/sql-createdatabase.html
- `ALTER DATABASE`: Modifier les paramètres d'une base de données (ceci influence sont comportement et son fonctionnement)
  <br>https://www.postgresql.org/docs/current/sql-alterdatabase.html
- `DROP DATABASE`: Supprimer une base de données
  <br>https://www.postgresql.org/docs/current/sql-dropdatabase.html
- `\connect` (dans `psql`): Changer la base de données active (celle où on est en train de travailler)

**Tables**
- `CREATE TABLE`: Créer
  <br>https://www.postgresql.org/docs/current/sql-createtable.html
- `\d` (dans `psql`): Lister
- `ALTER TABLE`: Modifier
  <br>https://www.postgresql.org/docs/current/sql-altertable.html
- `DROP TABLE`: Supprimer
  <br>https://www.postgresql.org/docs/current/sql-droptable.html

**Données**
- `INSERT INTO table VALUES (...)`: Créer un enregistrement
  <br>https://www.postgresql.org/docs/current/sql-insert.html
- `DELETE FROM table WHERE ...`: Supprimer un ou plusieurs enregistrements
  <br>https://www.postgresql.org/docs/current/sql-delete.html
- `UPDATE table WHERE ...`: Modifier 
  <br>https://www.postgresql.org/docs/current/sql-update.html
- Condition:
  - `WHERE`
    <br>https://www.postgresql.org/docs/7.1/queries.html
    <br>https://www.postgresqltutorial.com/postgresql-tutorial/postgresql-where/

**Interrogation, requêtage**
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


Elements de base
-
Les types
<br>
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
<br>
- `+`, eg. `SELECT 1+1`
- `-`, eg. `SELECT 10-1`
- `*`, eg. `SELECT 2*2`
- `/`, eg. `SELECT 10/2`
- `^`, eg. `SELECT 3^2`
  - Trouvez sur internet une liste de fonctions built-in Postgres et essayez en quelques unes
  - Notez vos essais, résultats et surtout: vos observations personnelles

Les fonctions
<br>
- `SUM()`, eg. `SELECT SUM(1, 2, 3)`
- `AVG()`, eg. `SELECT AVG(1, 2, 3)`
- `CONCAT()`, eg. `SELECT CONCAT('abc', ' ', 'def')`
- `COUNT()`, eg. `SELECT COUNT(*) FROM table`
  - Trouvez sur le web une liste de fonctions built-in dans Postgres, leurs définition et usage - et essayez en quelques unes
  - Notez vos essais, résultats et surtout: vos observations personnelles

Structure vs. Contenu
-
Notez que nous pouvons classer les commandes SQL en deux groupes:
- La partie structure: `CREATE`, `ALTER`, `DROP`
- La partie contenu: `INSERT INTO`, `UPDATE`, `DELETE FROM`, ``SELECT`

Exercice: Bases
-
Opérations de base (sans stockage de données):
- `SELECT 1+1;`
- ...

Opérations sur la *structure de données*:
- `CREATE DATABASE mydatabase`
- List databases (dans `psql`: `\l`)
- Select database (dans `psql`: `\c mydatabase`)
- `CREATE TABLE personne (id SERIAL PRIMARY KEY, name TEXT)`
- List tables (dans `psql`: `\d` ou `\dt`)
- Describe table (dans `psql`: `\d personne`)

Opérations sur les *données* (peuplement du contenu):
- `INSERT INTO personne (name) VALUES ('Name 1')`
- `INSERT INTO personne (name) VALUES ('Nom 2')`
- `INSERT INTO personne (name) VALUES ('Näme 3')`

Interrogation des données:
- `SELECT * FROM personne`
- `SELECT * FROM personne WHERE name = 'Name 1'`
- `SELECT * FROM personne WHERE name = 'Name 1' OR name = 'Nom 2'`
- `SELECT * FROM personne WHERE name LIKE 'Name'`
- `SELECT * FROM personne WHERE name LIKE 'Name%'`
- `SELECT * FROM personne WHERE name LIKE '%'`
- `SELECT * FROM personne WHERE name LIKE 'Mon%' OR name LIKE 'Ton%'`
- `SELECT * FROM personne WHERE NOT name LIKE 'Son%'`
- `SELECT COUNT(*) FROM personne`
- `SELECT string_agg(name, ', ') FROM personne`


Exercice: Dérivation des modèles
-
A l'aide de quelques exemples minimalistes, nous allons démontrer tout le *workflow* pour passer d'un *diagramme de classes (niveau conceptuel)* au *code SQL (niveau implémentation)* pour faire réellement fonctionner notre service SGBDR.

Votre serviteur va vous proposer différents diagrammes, tirés des [exemples du cours](../blob/main/examples), que nous allons *dériver* pour les *implémenter* au niveau SQL.


Take Away
=
...todo
