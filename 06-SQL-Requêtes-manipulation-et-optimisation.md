Rappel: Résumé d'une requête SQL `SELECT`
-
Structure d'une *requête SQL* de type `SELECT`:
<br>![Requête SQL](https://learnsql.com/blog/sql-query-basic-elements/1.jpg)
<br>Source: https://learnsql.com/blog/sql-query-basic-elements/


Rappel: Les jointures `JOIN`
-
Nous avons 4 variantes de jointures: 
<div style="background-color:white; text-align:center">
    <img src="img/sql-join-inner.png">
    <img src="img/sql-join-left.png">
    <img src="img/sql-join-right.png">
    <img src="img/sql-join-full-outer.png">
    <br>Source: https://www.w3schools.com/sql/sql_join.asp
</div>

Il est important de voir la nature combinatoire du moteur SQL:
<br>`SELECT * FROM person, status` nous retourne toutes les combinaisons possibles entre les lignes de la table `person` et celles de la table `status`.

Afin de faire la jointure, nous pouvons exprimer
<br>`SELECT * FROM person, status WHERE person.status_id = status.id` afin de ne retourner que les lignes satisfaisant la condition WHERE, c'est-à-dire les lignes de `status` qui correspondent à la valeur de `person.status_id`.

Ainsi, les 2 requêtes suivantes donnent le même résultat, elle sont équivalentes mais l'une indique clairement que nous voulons faire une jointure (JOIN) tandis que pour l'autre, nous devons deviner (WHERE).
- `SELECT * FROM person, status WHERE person.status_id = status.id`
- `SELECT * FROM person JOIN person ON person.status_id = status.id`

Afin de le vérifier de manière pratique, nous pouvons comparer ce que fait le moteur SQL lors de l'exécution de chacune des requêtes:
- `EXPLAIN SELECT * FROM person, status WHERE person.status_id = status.id`
- `EXPLAIN SELECT * FROM person JOIN status ON person.status_id = person.status_id`

Notez que la suite des opérations effectuées par le moteur est identique pour les 2 requêtes.


SQL Manipulation de données: INSERT, UPDATE, DELETE
-
...todo: plusieurs moyens d'insérer les données (unitaire, transaction overview, bulk, pg_import)


Les vues
-
En SQL, les vues permettent de factoriser une requête SQL afin de la réutiliser. Pour ce faire, nous déclarons une vue:
```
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
```
SELECT * FROM view_person_status;
```

Une vue se comporte comme une table, nous pouvons donc filter, order, grouper, joindre:
- `SELECT * FROM view_person_status WHERE status_id = 1`
- `SELECT * FROM view_person_status ORDER BY status_id DESC`
- `SELECT status.id, status.name, COUNT(status_id) FROM view_person_status GROUP BY status_id`
- `SELECT * FROM view_person_status JOIN rel_message ON rel_message.`
    JOIN rel_message AS rel_message_source ON rel_message_source.contact_id_source = view_person_status.id
    JOIN rel_message AS rel_message_destination ON rel_message_destination.contact_id_source = view_person_status.id


Exercice
-
Nous allons importer un *gros modèle de données* pour *expérimenter* avec les éléments de *requêtage SQL* que nous avons vu jusqu'ici.

Import des données d'exemple
-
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


Si vous n'êtes pas présent à cette séance, il vous est fortement recommendé de la rattraper en communiquant avec vos collègues - pour avoir le jeu de données d'exemple que nous sommes susceptibles d'utiliser ces prochaines séances pour pratiquer, expérimenter et se démontrer comment fonctionne le *moteur Postgres*.
