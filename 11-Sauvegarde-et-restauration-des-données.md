Dans PostgreSQL, plusieurs méthodes peuvent être utilisées pour sauvegarder et restaurer les données d'une base de données. Voici les options principales...

Chacune de ces méthodes a ses avantages et ses inconvénients, et le choix de l'une d'entre elles dépendra de vos besoins spécifiques en matière de récupération, de la taille de votre base de données, et de votre environnement de serveur.


`pg_dump` et `pg_restore`
-
**`pg_dump`** est l'outil le plus couramment utilisé pour sauvegarder une base de données PostgreSQL. Il permet de créer un fichier de sauvegarde contenant les données de la base de données, qui peut inclure les tables, les vues, les rôles et les permissions. La commande de base pour utiliser `pg_dump` sont:

```bash
pg_dump -U username -F format -f "file_path" dbname
```
Où:
- `username` est le nom d'utilisateur pour se connecter à la base de données.
- `format` peut être p (plain SQL), d (directory), t (tar) ou c (custom).
- `file_path` est le nom de fichier où la sauvegarde sera stockée.
- `dbname` est le nom de la base de données à sauvegarder.

**`pg_restore`** est outil est utilisé pour restaurer une base de données à partir d'un fichier de sauvegarde créé par `pg_dump`. La commande de base est:

```bash
pg_restore -U username -d dbname "file_path"
```
Où:
- `username` est le nom d'utilisateur pour se connecter à la base de données.
- `dbname` est le nom de la base de données où les données seront restaurées.
- `file_path` est le chemin du fichier de sauvegarde à restaurer.

Notez que `pg_restore` peut resaurer un *dump* au format *tar*. Pour restaurer un fichier *sql*, faut utiliser `psql` avec l'argument `-f`.

Voyez les explications plus détaillées dans [ce tutorial (in english)](https://simplebackups.com/blog/postgresql-pgdump-and-pgrestore-guide-examples/).


Autres méthodes
-

### Copie de fichiers de base de données (Backup physique)

Vous pouvez également effectuer un backup physique en copiant simplement les fichiers de données de PostgreSQL. Cela peut être fait en s'assurant que la base de données n'est pas en cours d'utilisation ou en utilisant des outils comme pg_basebackup qui créent une copie cohérente des données sans arrêter la base de données.

```bash
pg_basebackup -D /path/to/backup/dir -Fp -Xs -z -P -v
```
Cet outil sauvegarde l'ensemble du cluster de bases de données, y compris toutes les bases de données, les paramètres de configuration et les fichiers de journalisation.


### Snapshots de volume

Si vous utilisez une infrastructure qui supporte les snapshots de volume, vous pouvez prendre des instantanés du stockage au niveau du système d'exploitation. Cela permet de restaurer rapidement tout le système de base de données à un point donné dans le temps.

Parmi les infrastructures qui supportent les snapshots, c'est à dire la possibilité de faire un instantané de l'état du disque, il y a typiquement:
- VMWare ou VirtualBox qui permet de faire tourner des OS sous forme de machines virtuelles
- Les machines virtuelles et les stockages cloud (AWS, Azure, etc.)


### Barman

Barman (Backup and Recovery Manager) est un logiciel qui offre une solution de gestion de sauvegarde et de restauration pour PostgreSQL. Il permet la gestion à distance des sauvegardes à plein temps et permet des stratégies de récupération avancées.

Mais il est assez lourd à prendre en main et à configurer.


Pratiques recommandées
-
- Testez vos sauvegardes: Il est crucial de tester régulièrement vos sauvegardes pour vous assurer qu'elles fonctionnent correctement en cas de besoin.

- Automatisez les sauvegardes: L'utilisation de scripts et de tâches cron peut aider à automatiser le processus de sauvegarde.

- Stockage hors site: Conservez les sauvegardes dans un emplacement hors site pour éviter la perte de données en cas de défaillance du site principal.

Exercice
-
Importez le dump du tutoriel suivant: https://www.postgresqltutorial.com/postgresql-getting-started/postgresql-sample-database/