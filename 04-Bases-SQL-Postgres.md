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

Les objets dans Postgres (structure)
-
Postgres met donc à disposition un ensemble d'*objets* qui nous permettent d'*implémenter la structure* de notre base de données, en fonction du *modèle de données* que nous avons conceptualisé en amont.

### Databases
- `\c` ou `\connect` (dans `psql`): Changer la base de données active (celle où on est en train de travailler)
- `\l` ou `\list` (dans `psql`): Lister les bases de données existantes
  <br>https://www.postgresql.org/docs/current/sql-createdatabase.html
- `\d`: Lister les table de la database active
- `\d <table>`: Lister le détail d'une table (colonnes et types, contraintes, index, etc.)
- `CREATE DATABASE`: Créer base de données
  <br>https://www.postgresql.org/docs/current/sql-createdatabase.html
- `ALTER DATABASE`: Modifier les paramètres d'une base de données (ceci influence sont comportement et son fonctionnement)
  <br>https://www.postgresql.org/docs/current/sql-alterdatabase.html
- `DROP DATABASE`: Supprimer une base de données
  <br>https://www.postgresql.org/docs/current/sql-dropdatabase.html
- `pg_dump -U postgres -t 'contact' --schema-only micromessenger` (depuis un shell système): Obtenir la description SQL d'une table
- `pg_dump -U postgres --schema-only micromessenger` (depuis un shell système): Obtenir la définition SQL d'une database
- `pg_dump -U postgres --schema-only micromessenger` (depuis un shell système): Obtenir la description SQL d'une database et toutes ses données

### Tables
- `CREATE TABLE`: Créer
  <br>https://www.postgresql.org/docs/current/sql-createtable.html
- `\d` (dans `psql`): Lister
- `ALTER TABLE`: Modifier
  <br>https://www.postgresql.org/docs/current/sql-altertable.html
- `DROP TABLE`: Supprimer
  <br>https://www.postgresql.org/docs/current/sql-droptable.html

### Les types de colonnes
<br>
Au sens large, un *type de donnée* définit la manière dont une donnée va être encodée (en binaire) lors de son insertion dans un système numérique - ici un *SGBDR*.

Parmi les types les plus répandus, nous avons par exemple:
- Booléen (`BOOLEAN`)
- Nombre entier (`SMALLINT`, `INTEGER`, `BIGINT`)
- Nombre à virgule flottante (`NUMERIC`)
- Chaine de caractère à longueur variable (`VARCHAR`)
- Chaine de caractère à longueur arbitraire (`TEXT`)
- Séquqnce (`SERIAL`), nombre auto-incrémenté utilisé pour les clés primaire

### Les qualifieurs de colonnes
- `PRIMARY KEY`: Traîte la colonne comme PRIMARY KEY: notamment, applique une index UNIQUE sur la colonne
- `FOREIGN KEY <definition>`: Applique une contraine de type FOREIGN KEY sur la colonne
- `NOT NULL`: Applique une containe NOT NULL sur la colonne (la colonne ne peut pas contenir une valeur `NULL`)
- `DEFAULT <value>`: Assigne une valeur par défaut sur la colonne (appliquée lorsque `INSERT INTO` ne spécifie pas de valeur pour la colonne)
- `CONSTRAINT <definition>`: Ajoute
- `UNIQUE`: Crée un index UNIQUE sur la colonne
- Il existe une multitude de qualifiers:
  <br>https://www.postgresql.org/docs/7.2/sql-createtable.html

Par exemple:
```sql
CREATE TABLE contact (
    id SERIAL PRIMARY KEY,
    name TEXT NOT NULL UNIQUE,
    status_id INTEGER DEFAULT 1,
    CONSTRAINT status_id FOREIGN KEY(status_id) REFERENCES status(id)
)
```


Dans Postgres, nous trouvons:
- Les types *built-in*: intégrés nativement au système
  - https://www.postgresql.org/docs/current/datatype.html
- Les types personalisé: définissable par le language PL/SQL, que nous ne verrons pas dans ce cours
  - Par exemple, PostGIS (type géographiques)
    <br>https://postgis.net/documentation/getting_started/

### Les opérateurs
- `+`, eg. `SELECT 1+1`
- `-`, eg. `SELECT 10-1`
- `*`, eg. `SELECT 2*2`
- `/`, eg. `SELECT 10/2`
- `^`, eg. `SELECT 3^2`
  - Trouvez sur internet une liste de fonctions built-in Postgres et essayez en quelques unes
  - Notez vos essais, résultats et surtout: vos observations personnelles

### Les fonctions
- `SUM()`, eg. `SELECT SUM(1, 2, 3)`
- `AVG()`, eg. `SELECT AVG(1, 2, 3)`
- `CONCAT()`, eg. `SELECT CONCAT('abc', ' ', 'def')`
- `COUNT()`, eg. `SELECT COUNT(*) FROM table`
  - Trouvez sur le web une liste de fonctions built-in dans Postgres, leurs définition et usage - et essayez en quelques unes
  - Notez vos essais, résultats et surtout: vos observations personnelles


Manipulation des données (contenu)
-
### Actions sur les données
- `INSERT INTO table VALUES (...)`: Créer un enregistrement
  <br>https://www.postgresql.org/docs/current/sql-insert.html
- `DELETE FROM table WHERE ...`: Supprimer un ou plusieurs enregistrements
  <br>https://www.postgresql.org/docs/current/sql-delete.html
- `UPDATE table SET ... WHERE ...`: Modifier un ou plusieurs enregistrements
  <br>https://www.postgresql.org/docs/current/sql-update.html
- Condition (sinon postgres applique l'action sur toute la table):
  - `WHERE`
    <br>https://www.postgresql.org/docs/7.1/queries.html
    <br>https://www.postgresqltutorial.com/postgresql-tutorial/postgresql-where/

### Interrogation, requêtage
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


Structure vs. Contenu
-
Notez que nous pouvons classer les commandes SQL en deux groupes:
- La partie structure: `CREATE`, `ALTER`, `DROP`
- La partie contenu: `INSERT INTO`, `UPDATE`, `DELETE FROM`, ``SELECT`


Exercice: Bases
-
Opérations de base (sans stockage de données):
- `SELECT 1+1;`
- `SELECT SUM(1, 1);`
- `SELECT CONCAT('1' || '1');`
- `SELECT CONCAT('1' || 1);` - lisez bien le message d'erreur
- etc...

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
