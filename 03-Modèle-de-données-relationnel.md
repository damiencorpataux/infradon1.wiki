Un SGBDR permet de gérer des *modèles de données relationnels* contient des *databases* qui contiennent des *schemas* qui contiennent des *tables* qui contiennent des *colonnes* qui sont formés de *types*, de *relations*, de *contraintes* et d'*indexes*.

Dans un modèle de données relationnel, nous trouverons notamment les éléments suivants:
- **Database**: Unité racine d'un ensemble de données (personnes, clients, commandes, paiements, etc.)
- **Schema**: Permet de séparer les *tables* en groupes sémantiquement cohérents
- **Table**: Permet de définir un *entité* et ses *champs* (terme relationnel: les *colonnes*)
- **Column**: Unité représentant un *champs* d'une entité
- **Type**: Unité définissant el type de donnée contenu dans un *colonne* (booléen, numérique, caractère, chaîne de caractère, etc.)
- **Relation**: Unité liant une ou plusieurs *tables*
- **Constraint**: Unité permettant le contrôle des données lors de la modification de données 
- **Index**: Unité permettant d'accélérer l'interrogation des données

Afin de *créer*, *peupler* et *interroger* notre *modèle de données*, nous utilisons des *requêtes SQL*:
- Créer:
  - Statement: `CREATE`, `ALTER`, `DROP`
- Peupler (ou modifier):
  - Statement: `INSERT`, `DELETE`, `SELECT`
  - Condition: `WHERE`
  - Valeurs: `VALUES(...)`
- Interroger
  - Statement: `SELECT`
  - Jointure: `JOIN` (ou `WHERE`)
  - Opérateur: `AND`, `OR`, etc.
  - Fonction: `SUM()`, `AVG()`, etc.


Les types
-
Au sens large, un *type de donnée* définit la manière dont une donnée va être encodée (en binaire) lors de son insertion dans un système numérique. Par exemple:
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
  - Trouvez sur le web une liste de fonctions built-in dans Postgres, leurs définition et usage - et essayez en quelques unes
  - Notez vos essais, résultats et surtout: vos observations personnelles


Example
-
- `SELECT 'A' + 1`
- `SELECT CONCAT('A', 'B')`
- `SELECT CONCAT('A', CAST(1 AS TEXT))`
- `SELECT AVG(2, 4)`
- `SELECT AVG(2, '4')`
- `SELECT AVG(2, CAST('4' AS INTEGER))`


Take Away
=
...todo
