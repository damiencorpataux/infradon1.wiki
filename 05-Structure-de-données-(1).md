Dans la session précédente, nous avons la dérivation de diagrammes de classes jusqu'au *niveau implémentation* c'est à dire le *langage SQL* et *l'exécution de requêtes* par *le moteur Postgres*.

Nous allons maintenant voir deux *primitives structurelle SQL* couramment utilisées: les VIEW et les INDEX.

Mais tout d'abord un petit rappel pratique.


Rappel: Requêtes SQL `SELECT`
-
Structure d'une *requête SQL* de type `SELECT`:
<br>![Requête SQL SELECT](img/sql-select.png)
<br>Source: https://learnsql.com/blog/sql-query-basic-elements/


Rappel: SQL `JOIN`
-
Nous avons 4 variantes de jointures: 
![SQL Joins](img/sql-joins.png)
<br>Source: https://www.w3schools.com/sql/sql_join.asp

Concernant les clauses JOIN, il est important de voir la nature combinatoire du moteur SQL:
<br>`SELECT * FROM person, status` nous retourne toutes les combinaisons possibles entre les lignes de la table `person` et celles de la table `status`. Vérifiez par vous-même sur votre Postgres local.

Afin de faire la jointure, nous pouvons exprimer
<br>`SELECT * FROM person, status WHERE person.status_id = status.id` afin de ne retourner que les lignes satisfaisant la condition WHERE, c'est-à-dire les lignes de `status` qui correspondent à la valeur de `person.status_id`. Vérifiez par vous-mêmes.

Ainsi, les 2 requêtes suivantes donnent le même résultat, elle sont équivalentes mais l'une indique clairement que nous voulons faire une jointure (JOIN) tandis que pour l'autre, nous devons deviner (WHERE).
- `SELECT * FROM person, status WHERE person.status_id = status.id`
- `SELECT * FROM person JOIN person ON person.status_id = status.id`

Afin de le vérifier de manière pratique, nous pouvons comparer ce que fait le moteur SQL lors de l'exécution de chacune des requêtes:
- `EXPLAIN SELECT * FROM person, status WHERE person.status_id = status.id`
- `EXPLAIN SELECT * FROM person JOIN status ON person.status_id = person.status_id`

Notez que la suite des opérations effectuées par le moteur est identique pour les 2 requêtes. Vérifiez par vous-même !

💡 Maintenant traduisez chaque type de clause `JOIN` (`LEFT`, `RIGHT`, `INNER`, `FULL OUTER`)
<br>en clause `SELECT ... WHERE ...`, par exemple:
- `RIGHT JOIN`: `SELECT FROM t1, t2 WHERE t1.id = t2.a_id OR t2 IS NULL`
- `LEFT JOIN`: ...


Les quotes (guillemets)
-
Il est important de comprendre la partie syntaxe SQL concernant la signification des guillemets (quotes). En effet, le *moteur SQL Postgres* interprète les différents guillemets (`'`, `"` et `` ` ``) de manière bien précise.

Démonstration:
1. `CREATE TABLE test espace (name espace TEXT NOT NULL);`
1. `CREATE TABLE 'test espace' ('name espace' TEXT NOT NULL);`
1. `CREATE TABLE "test espace" ("name espace" TEXT NOT NULL);`
1. `INSERT INTO 'test espace' ('name espace') VALUES ('Il faut échapper (escape) l''apostrophe');`
1. `INSERT INTO "test espace" ("name espace") VALUES ("Ca s'rait sympa mais ca marche pas: les guillemets, c'est pour désigner une colonne ou une table");`
1. `INSERT INTO "test espace" ("name espace") VALUES ('Il faut échapper (escape) l''apostrophe');`
1. `DROP TABLE "test espace";`


Rappel: SQL Contenu: `INSERT INTO` & Cie
-
Il y a plusieurs moyens d'insérer des données. Nous allons utiliser pour l'instant `INSERT INTO`:

Pour insérer insérer un enregistrement unique:
```sql
INSERT INTO <table> (<colonnes-csv>) VALUES (<values-csv>)
```

Pour insérer insérer des enregistrements multiples:
```sql
INSERT INTO <table> (<colonnes-csv>) VALUES
  (<values-csv>),
  (<values-csv>),
  ...
  (<values-csv>);
```

Nous verrons, dans les sessions ultérieures, les autres moyens d'insérer des données:
- En groupe avec l'instruction SQL `TRANSACTION`
- En masse avec l'instruction SQL `COPY`
- En masse avec les *commandes CLI* `pg_dump` et `pg_restore`, à exécuter dans *shell système* (*bash*, *zsh* ou *powershell*)


Les `VIEW`
-
En SQL, les vues permettent de factoriser une requête SQL afin de la réutiliser. Pour ce faire, nous déclarons une vue:
```sql
CREATE VIEW view_person_status
    SELECT
        person.id AS id,
        status.id AS status_id,
        person.name AS name,
        status.name AS status_name
    FROM person
    JOIN status ON person.status_id = person.status_id;
```

Ensuite, nous pouvons interroger cette vue:
```sql
SELECT * FROM view_person_status;
```

L'usage d'une `VIEW` peut améliorer les performances des requêtes y relatives, car le SGBDR Postgres peut faire *cache* sur ces objets. 

Une vue se comporte comme une table, nous pouvons donc applique les clauses `WHERE`, `ORDER BY`, `GROUP BY`, `JOIN`, etc.

Essayez avec le modèle de données de l'[exercice `01-contacts-model.sql`]((../blob/main/example/01-contacts-model.sql)):
- `SELECT * FROM view_person_status WHERE status_id = 1`

- `SELECT * FROM view_person_status ORDER BY status_id DESC`

- `SELECT status.id, status.name, COUNT(status_id) FROM view_person_status GROUP BY status_id`

- `SELECT status.id, status.name, COUNT(status_id) FROM view_person_status GROUP BY status_id`

- `SELECT * FROM view_person_status JOIN rel_message ON rel_message
  JOIN rel_message AS rel_message_source ON rel_message_source.contact_id_source = view_person_status.id
  JOIN rel_message AS rel_message_destination ON rel_message_destination.contact_id_source = view_person_status.id`

- Faites une requête SQL de base sur la table `view_person_status` et ajouter successivement les clauses et fonctions ci-dessus: `WHERE`, `JOIN`, `GROUP BY`, `ORDER BY`
  <br>Pouvez-vous expliquer ce qui se passe derrière, dans le moteur SQL de Postgres, pour chacune de ces requêtes ?

- Maintenant, préfixez chacune des requêtes successives que vous avez produites avec l'instruction `EXPLAIN`
<br>Pour chaque requête expliquez au professeur ce que vous lisez, à tour de role pour chaque requête


Les `MATERIALIZED VIEWS`
-
Les *vues matérialisées* sont plus rapides que les *vues* car les données sont pré-calculée. Cependant, les *vues matérialisées* doivent être re-calculées de manière explicite via l'instruction `REFRESH MATERIALIZED VIEW <view_name>` pour que les données soient à jour.

Explications: https://www.postgresqltutorial.com/postgresql-views/postgresql-materialized-views/

A vous de jouer: Vérifiez pratiquement le fonctionnement des vues matérialisées décrites dans le tutoriel ci-dessus.


Les `INDEX`
-
Pour accélérer les clauses WHERE, nous pouvons créer des index pour les colonnes sur lesquelles nous appliquons des clauses WHERE.

A vous de jouer:
- Trouver des explications sur le fonctionnement d'un INDEX, les différentes sortes d'INDEX, etc.
- Ajouter 1'000'000 de lignes à une table d'une database d'exemple (par exemple `contacts`) et faire un SELECT contenant une clause WHERE sur une colonne en testant les 2 cas: avec et sans INDEX


Les `SEQUENCE`
-
A vous de jouer: voyez par vous-même. Par exemple:
- `CREATE TABLE test (id SERIAL, name NOT NULL)`
  <br>Que se passe-t-il ici ?

- `\d`
  <br>Que comprenez vous ici ?

- `\d test`
  <br>Qu'est-ce que c'est ceci ?

- `\d test_id_seq`
  <br>Qu'est-ce que c'est cela ?

- `INSERT INTO test (name) VALUES ('Inséré sans spécifier l''id')`
  <br>Que se passe-t-il ici ?
  <br>By the way, le `''` ? Est-ce nécessaire ? Si oui, pourquoi ?

- `INSERT INTO test (id, name) VALUES (2, 'Inséré en spécifiant l''id')`
  <br>Que se passe-t-il là ?

- `SELECT * FROM test`
  <br>Quels mécanismes ont été actionner pour produire cet état des choses ?

- `INSERT INTO test (name) VALUES ('Inséré sans spécifier l''id')`
  <br>Que s'est-il passé ici ?

- `INSERT INTO test (name) VALUES ('Inséré sans spécifier l''id')`
  Que s'est-il passé là ?

- `DROP TABLE test`
  Pourquoi fait-on ceci ?


Exercice: Import des données d'exemple
-
Nous allons importer un *gros modèle de données* pour *expérimenter* avec les éléments de *requêtage SQL* que nous avons vu jusqu'ici.

Nous importons le jeu d'exemple afin de pratiquer l'utilisation du langage SQL sur Postgres.

A nous de jouer:
- Inspectons le jeu de données dans le répertoire [/data du dépôt github](../blob/main/data)

A vous de jouer:
- [Population du jeu de données d'exemple](../blob/main/data) pour les 2 environnements
  - Expliquez ce qui s'est passé par une liste d'étape sous forme de bullet-points, dont vous choisissez le niveau de granularité.

- Populez la base de données avec le jeu de données d'exemple [en suivant les instruction pratiques](../blob/main/data)
- Essayez des requêtes SQL de type SELECT sur le jeu de données
  - `SELECT * FROM customer;`
  - `SELECT COUNT(*) FROM customer;`

- Comprenons la base de données et jouons un peu avec
  - Examiner le contenu des [fichiers à importer](../blob/main/data/)
  - Lister les tables et voir leur description (`\l`, `\d`, `\d <table>`)
  - Extraire le *diagramme relationnel* avec `PgAmin4` - trouvez comment sur un moteur de recherche !


---
Si vous n'êtes pas présent à cette séance, il vous est fortement recommendé de la rattraper en communiquant avec vos collègues - pour avoir le jeu de données d'exemple que nous sommes susceptibles d'utiliser ces prochaines séances pour pratiquer, expérimenter et se démontrer comment fonctionne le *moteur Postgres*.
