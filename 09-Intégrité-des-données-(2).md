Les Transactions
-

Dans PostgreSQL, une transaction est un ensemble d'opérations SQL exécutées comme une seule unité logique. Les transactions sont essentielles pour maintenir la cohérence des données, assurer l'intégrité et éviter les problèmes de concurrence.

Voyons ceci avec un exampleb d'utilisation (un *use-case*)...

### Modèle de données
Considérons une simple todo list avec deux tables

```sql
CREATE TABLE tasks (
    task_id SERIAL PRIMARY KEY,
    description TEXT,
    status VARCHAR(10)
);
```

```sql
CREATE TABLE task_logs (
    log_id SERIAL PRIMARY KEY,
    task_id INT REFERENCES tasks(task_id),
    action VARCHAR(20),
    timestamp TIMESTAMP
);
```


Exemple d'utilisation des Transactions
-
Imaginons les scénarios suivants où l'utilisation de transactions est cruciale pour éviter des problèmes

Ajout d'une nouvelle tâche
```sql
BEGIN;
INSERT INTO tasks (description, status) VALUES ('Faire les courses', 'à faire');
INSERT INTO task_logs (task_id, action, timestamp) VALUES (1, 'création', NOW());
COMMIT;
```

Mise à jour du statut d'une tâche
```sql
BEGIN;
UPDATE tasks SET status = 'complété' WHERE task_id = 1;
INSERT INTO task_logs (task_id, action, timestamp) VALUES (1, 'mise à jour', NOW());
COMMIT;
```

Suppression d'une tâche
```sql
BEGIN;
DELETE FROM tasks WHERE task_id = 1;
INSERT INTO task_logs (task_id, action, timestamp) VALUES (1, 'suppression', NOW());
COMMIT;
```

`COMMIT` et `ROLLBACK`
-
Ces instructions SQL sont utilisé pour terminer la transaction:

- `COMMIT` applique le contenu de la transaction, pour autant que toutes les requêtes soient exécutées avec succès. Dans le cas contraire, si un erreur est survenue, la transaction est annulée.

- `ROLLBACK` annule l'application du contenu de la transaction, c'est-à-dire qu'aucune requête n'est exécutée.

```sql
BEGIN;
DELETE FROM tasks WHERE task_id = 1;
ROLLBACK;
```


Le problème de concurrence
-
Dans le cas de la suppression d'une tâche dans la todo list, l'utilisation de transactions est cruciale pour éviter des problèmes de concurrence et maintenir l'intégrité des données.

Imaginons deux clients, connectés simultanément à la même base de données, qui tentent de supprimer la même tâche en même temps. Voici comment cela pourrait se dérouler :

1. Le client A commence la suppression de la tâche avec DELETE FROM tasks WHERE task_id = 1;.
1. En même temps, le client B commence également la suppression de la même tâche avec la même requête.
1. La suppression de la tâche est effectuée par le client A.
1. La suppression de la tâche est également tentée par le client B, mais la tâche n'existe plus dans la base de données car elle a déjà été supprimée par le client A. Cela peut entraîner une erreur ou un comportement inattendu pour le client B.

Pour éviter ce problème, l'utilisation de transactions est essentielle. En enveloppant l'opération de suppression dans une transaction, PostgreSQL garantit que cette opération est atomique et sérialisée, c'est-à-dire qu'elle est exécutée de manière isolée et dans un ordre séquentiel.

Avec l'utilisation de la transaction, PostgreSQL s'assure que la suppression de la tâche et l'insertion correspondante dans les logs sont traitées de manière atomique. Ainsi, même si plusieurs utilisateurs tentent de supprimer la même tâche en même temps, la base de données reste cohérente et l'intégrité des données est préservée.


Conclusion
-
Les transactions sont indispensables dans PostgreSQL pour maintenir la cohérence des données et prévenir les problèmes liés à la concurrence et à l'intégrité des données. En regroupant les opérations dans une transaction, on s'assure que toutes les modifications sont traitées de manière atomique, ce qui garantit que la base de données reste dans un état cohérent même en cas d'échec d'une opération.

Ce travail pratique explique l'importance des transactions dans PostgreSQL en utilisant une todo list comme exemple minimaliste de modèle de données. Vous pouvez étendre cet exemple en ajoutant des fonctionnalités supplémentaires ou en explorant d'autres scénarios d'utilisation des transactions.
