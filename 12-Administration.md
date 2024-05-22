Profitons du très bon tutoriel PostgreSQL pour comprendre les bases de l'administration des accès dans un serveur PostgreSQL...

Gestion des utilisateurs et droits
-
https://www.postgresqltutorial.com/postgresql-administration/postgresql-roles/

Dans ce **tutoriel PostgreSQL**, section **Administration**, chapitre **Roles & Privilèges**, nous apprenons notamment que:

- Un utilisateur s'appelle un *role*

- Un role peut avoir différents *attributs*: droit au login, date d'expiration du role, etc.

- Un role peut avoir différents *privleges*: droits à la création/lecture/écriture/modification/suppression de databases/tables/colonnes/etc., etc.

- Il est possible de créer un *groupe de roles*: considérons que c'est hors-scope de ce cours, mais par curiosité: regardons ce que c'est...


Gestion de l'authentification dans `pg_hba.conf`
-
https://www.postgresqltutorial.com/postgresql-administration/postgresql-reset-password/

Dans ce **tutoriel PostgreSQL**, section **Administration**, chapitre **Administration Tips**, nous apprenons notamment que:

- Il est possible de configurer le serveur PostgreSQL pour accepter différentes méthodes d'authentificantion, notamment:
  - par mot de passe hashé (méthode `scram-sha-256`)
  - sans mot de passe (méthode `trust`, attention c'est insecure!)

- Notez que dans notre installation PostgreSQL, les fichiers de configuration se trouvent dans le répertoire:
  - sous Windows: `C:\Program Files\PostgreSQL\16\data`
  - sous MacOS: `/Library/PostgreSQL/16/data/`

- Ceci est utile pour changer le mot de passe du super-user `postgres`, créé par l'installeur PostgreSQL - par exemple si on l'a oublié !

- **Attention:** si vous ne déconfigurez pas la méthode `trust`, n'importe qui peut se connecter à votre serveur PostgreSQL local en tant que super-user `postgres` et faire ce qu'il veut sur vos databases !
