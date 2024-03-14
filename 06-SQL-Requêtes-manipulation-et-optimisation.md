Rappel SQL
-
Résumé d'une requête SQL `SELECT`
-
Structure d'une *requête SQL* de type `SELECT`:
<br>![Requête SQL](https://learnsql.com/blog/sql-query-basic-elements/1.jpg)
<br>Source: https://learnsql.com/blog/sql-query-basic-elements/

SQL Manipulation de données: INSERT, UPDATE, DELETE
-
...todo: plusieurs moyens d'insérer les données (unitaire, transaction overview, bulk, pg_import)


Les jointures `JOIN`
-
...todo
Rappel: jointures externes
<br>![INNER JOIN](img/inner_join.png)
<br>![LEFT JOIN](img/left_join.png)
<br>![RIGHT JOIN](img/right_join.png)
<br>![FULL OUTER JOIN](img/full_outer_join.png)
<br>Source: https://www.w3schools.com/sql/sql_join.asp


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
