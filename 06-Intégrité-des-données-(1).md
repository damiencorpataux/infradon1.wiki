L'ingégrité des données garanti que la forme de ce que nous insérons dans notre base de donnée (via `INSERT INTO`) est conforme à la structure définie (via `CREATE TABLE`).

Chaque table définit des *colonnes* et des *contraintes de tables*. Et chaque *colonne* définit un *type* de donnée et des *containtes de colonnes*.

Dans Postgres, les *type* et *contraintes* sont bien définis.


Les types de données (`TYPE`)
-
Dans l'optique de garantir l'intégirté des données, le rôle d'un `TYPE` est de *qualifier* et *contraindre* le *format* du contenu de chaque *colonne* d'une *table*, pour tout *enregistrement* (*ligne*) contenu dans cette *table*.

Ce sont des contraintes dures. Par exemple, un `INTEGER` est un nombre entier encodé sur 16 bits, un point c'est tout.

Exemples courants:
  - `SERIAL`: Définit la colonne avec un type `INTEGER` *auto-incrémenté*, pour autant qu'on ne spécifie pas de valeur lors d'un `INSERT INTO` - implique la création d'une `SEQUENCE`
  - `INTEGER`, `INT`, `SMALLINT`, `BIGINT`
  - `TEXT`, `VARCHAR(<n>`
  - `BOOLEAN`
  - `ENUM`

Documentation, à lire et pratiquer:
  - Tutorial: https://www.postgresqltutorial.com/postgresql-tutorial/postgresql-data-types/
  - Doc technique: https://www.postgresql.org/docs/current/datatype.html


Les contraintes (`CONSTRAINT`)
-
Dans l'optique de garantir l'intégirté des données, le rôle d'une `CONSTRAINT` est aussi de *contraindre* le contenu de chaque *colonne* d'une *table*.

Exemples de contraintes courantes:
- `PRIMARY KEY`: Définit la colonne comme clé primaire - implique notamment la création d'un index `UNIQUE`
- `FOREIGN KEY`: Définit une intégrité référentielle via le concept de clés étrangères
  <br>Tutorial: https://www.postgresqltutorial.com/postgresql-tutorial/postgresql-foreign-key/
- `NOT NULL`: Définit la colonne comme ne pouvant pas contenir de valeur `NULL`
- `UNIQUE`: Définit la colonne comme ne pouvant pas contenir de valeurs à double (pas de *doublons*, no *duplicates*) - implique la création d'un index *UNIQUE*
- `CHECK(<condition>)`: Par exemple `CHECK (price > 0)`
- `DEFAULT <value>`: Valeur appliqué si aucune valeur n'est spécifiée pour la *colonne*, par exemple dans une instruction `INSERT INTO` - peut fait appel à une `FUNCTION` *PL/SQL* (le *language de script* Postgres, que nous verrons à la session "Fonctions avancées")
  <br>Doc technique: https://www.postgresql.org/docs/current/ddl-default.html

Ces contraintes sont plus versatiles que les *types* (statiques), c'est-à-dire que leur comportement est modulable. Par exemple:
- `FOREIGN KEY ... ON DELETE CASCADE`: Au lieu refuser de supprimer un élément référencé, supprime toutes les références implicitement
- `DEFAULT nextval('products_product_no_seq')`: Appelle la fonction `nextval(...)` - ceci est implicite losque nous définissons une colonne avec un type `SERIAL`

Documentation, aussi à lire et à pratiquer:
  - Tutorials: https://www.postgresqltutorial.com/postgresql-tutorial/postgresql-check-constraint/
  - Doc technique: https://www.postgresql.org/docs/current/ddl-constraints.html
  - Doc technique pour `DEFAULT`: https://www.postgresql.org/docs/current/ddl-default.html


Exercice
-
Dans les 3 modèles SQL de nos [exemples de cours]((../blob/main/examples)),
- Détectez les `CONSTRAINT` manquantes pour les colones existantes

- Ajoutez les colonnes qui manquent clairement d'une manière évidente - par exemple, `creation` pour toutes les tables - en définissant le `TYPE` et les `CONSTRAINT` appropriés

- Ajoutez quelques colonnes qui vous semblent utiles ou fun dans différentes tables - en définissant le `TYPE` et les `CONSTRAINT` appropriés

- Vérifiez la pertinence de vos modification en testant tous les cas d'insertions de données via `INSERT INTO` - pratiquez le cycle d'*amélioration continue* par les cycles d'*essais-erreurs* successifs, jusqu'à arriver au résultat prévu (ou voulu)


---
Si vous n'êtes pas présent à cette séance, il vous est fortement recommendé de la rattraper en communiquant avec vos collègues - une grande quantité de connaissance est transmise par la pratique ce jour-là.
