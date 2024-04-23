L'ingégrité des données garanti que la forme de ce que nous insérons dans notre base de donnée (via `INSERT INTO`) est conforme à la structure définie (via `CREATE TABLE`).

Chaque table définit des *colonnes* et des *contraintes de tables*. Et chaque *colonne* définit un *type* de donnée et des *containtes de colonnes*.

Dans Postgres, les *type* et *contraintes* sont bien définis.


Les types de données (`TYPE`)
-
Dans l'optique de garantir l'intégirté des données, le rôle d'un `TYPE` est de *qualifier* et *contraindre* le *format* du contenu de chaque *colonne* d'une *table*, pour tout *enregistrement* (*ligne*) contenu dans cette *table*.

Les types font autant partie de la structure que des contraintes. Par exemple, un `INTEGER` est un nombre entier encodé sur 16 bits - si on essaye d'y insérer un texte, on est probablement en train de faire une erreur et on est content que le système nous en empêche.

Exemples courants:
  - `SERIAL`: Définit la colonne avec un type `INTEGER`, la valeur de cette colonne est *auto-incrémentée*, pour autant qu'on ne spécifie pas de valeur lors d'un `INSERT INTO` - implique la création d'une `SEQUENCE`
  - `INTEGER` ou `INT`, `SMALLINT`, `BIGINT`
  - `NUMERIC`ou `NUMERIC(<precision>)` ou `NUMERIC(<precision>, <scale>)`
  - `TEXT`
  - `VARCHAR(<n>)`
  - `BOOLEAN`
  - `ENUM`

Documentation:
  - Tutorial: https://www.postgresqltutorial.com/postgresql-tutorial/postgresql-data-types/
  - Doc technique: https://www.postgresql.org/docs/current/datatype.html

Par exemple, créez une table avec une colonne par type (les plus courants), et voyez comment insérer des données, les interroger et créer des clauses WHERE.
```sql
DROP TABLE IF EXISTS test;
CREATE TABLE test (
    varchar VARCHAR(50),
    text TEXT,
    boolean BOOLEAN,
    smallint SMALLINT,
    integer INTEGER,
    bigint BIGINT,
    ...
);
```


Les contraintes (`CONSTRAINT`)
-
Dans l'optique de garantir l'intégirté des données, le rôle d'une `CONSTRAINT` est aussi de *contraindre* le contenu de chaque *colonne* d'une *table*.

Exemples de contraintes courantes:
  - `PRIMARY KEY`: Définit la colonne comme clé primaire - implique notamment la création d'un index `UNIQUE` et la définition de la colonne comme `NOT NULL`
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
  - `DEFAULT ...`: [Exemple avancé sur SQL-Fiddle](https://sqlfiddle.com/postgresql/online-compiler?&id=e9fe219c-f872-4512-b8b9-b2d702829e3b)
  - `UNIQUE NULLS NOT DISTINCT`: Refuse tout doublon, sauf pour la valeur NULL

Documentation, aussi à lire et à pratiquer:
  - Tutorials: https://www.postgresqltutorial.com/postgresql-tutorial/postgresql-check-constraint/
  - Doc technique: https://www.postgresql.org/docs/current/ddl-constraints.html
  - Doc technique pour `DEFAULT`: https://www.postgresql.org/docs/current/ddl-default.html

Notez qu'il y a 2 manières de déclarer une contrainte sur une colonne:
  - En ligne avec la déclaration de la colonne:
    ```sql
    DROP TABLE IF EXISTS test;
    CREATE TABLE test (
        id SERIAL PRIMARY KEY,
        name VARCHAR(50) NOT NULL UNIQUE CHECK (LENGTH(name) > 1),
        test_id INTEGER REFERENCES test(id)
    );
    ```
  - Après la déclaration de la colonne, seul moyen pour déclarer des contraintes sur plusieurs champs:
    ```sql
    DROP TABLE IF EXISTS test;
    CREATE TABLE test (
        id SERIAL,
        name VARCHAR(50) NOT NULL,
        test_id INTEGER,
        FOREIGN KEY (test_id) REFERENCES test (id),-- peut déclarer une fkey multi-colonnes
        CONSTRAINT test_pkey PRIMARY KEY (id),     -- peut déclarer une pkey multi-colonnes
        CONSTRAINT test_name_key UNIQUE (name),    -- peut déclarer un index multi-colonnes
        CONSTRAINT test_name_check CHECK (LENGTH(name) > 1)  -- peut déclarer un test multi-colonnes
    );
    ```
  - Comparez le résultat de ces 2 variantes de requêtes SQL

<!--TODO: Les contraintes multi-colonnes -->


Exercice
-
Dans les 3 modèles SQL de nos [exemples de cours](../blob/main/examples/webapps),
  - Détectez les `CONSTRAINT` manquantes pour les colones existantes

  - Ajoutez les colonnes qui manquent clairement d'une manière évidente - par exemple, `creation` pour toutes les tables - en définissant le `TYPE` et les `CONSTRAINT` appropriés

  - Ajoutez quelques colonnes qui vous semblent utiles ou fun dans différentes tables - en définissant le `TYPE` et les `CONSTRAINT` appropriés

  - Vérifiez la pertinence de vos modification en testant tous les cas d'insertions de données via `INSERT INTO` - pratiquez le cycle d'*amélioration continue* par les cycles d'*essais-erreurs* successifs, jusqu'à arriver au résultat prévu (ou voulu)


---
Si vous n'êtes pas présent à cette séance, il vous est fortement recommendé de la rattraper en communiquant avec vos collègues - une grande quantité de connaissance est transmise par la pratique ce jour-là.
