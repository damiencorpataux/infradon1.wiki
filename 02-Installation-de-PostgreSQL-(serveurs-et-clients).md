Client, Serveur... Development, testing, staging, production...

Architecture client/serveur
-
Dans notre cas d'utilisation, nous avons un ou plusieurs clients qui se connectent au serveur pour exécuter des requêtes SQL afin de manipuler et interroger les données.

- **Serveur**: Machine faisant tourner un OS qui fait tourner une application qui fournit un service
- **Client**: Machine faisant tourner un OS qui fait tourner une application qui utilise le service fourni par le serveur
- Une architecture client/serveur peut être *centralisée* ou *décentralisée*.

![Architecture client/serveur](img/architecture-client-serveur.drawio.png)

<!-- ![Architecture client/serveur](https://upload.wikimedia.org/wikipedia/commons/d/db/Modèle-client-serveur.svg)
<br>Source: Wikimedia -->


Environnements de déploiement (2)
-
Le concept d'environnement de déploiement vient de l'idée qu'il faut un espace de travail pour chaque étape du développement d'un système IT.
De plus, chaque élément du système IT doit tourner dans chaque environnement (database, application et autres services).
- **Développement**: Environnement personnel de l'ingénieur, sur son ordinateur
- **Testing**: Environnement où sont exécutés les tests unitaires, sur un serveur interne
- **Staging**: Environnement permettant aux super-user de tester en vrai une nouvelle version, sur un server semi-interne
- **Production**: Environnement réellement utilisé pour l'opérationnel quotidien, sur un serveur publique

Dans notre cas, l'installation de PostgreSQL et ses données (une instance) se fait dans un *environnement* dans lequel on *déploie* une application.
Ceci permet de faire des esssais-erreurs dans les environnements *développement* ou *testing*, mais *pas* dans l'environnement de *production*.


Installation PostgreSQL (en local)
-
Dans notre cas d'utilisation, nous mettons en place 2 environnements:
- **Développement**
  - PostgreSQL installé en local sur nos machines
  - Répondant au port 5432
- **Production**
  - PostgreSQL installé dans un container Docker en local sur nos machines
  - Répondant au port non-standard 5433

Nous avons déjà installé PostgreSQL (production) dans la session précédente, nous allons installer PostgreSQL (développement) en local sur nos machines.

A vous de jouer:
- [Installation de PostgreSQL en local](../blob/main/infra)

Comparaison: Bare metal - Virtual Machine - Container (Docker):
<br>![Comparison](img/baremetal-virtual-container.png)
<br>Source: https://medium.com/techmormo/what-is-virtualization-bare-metal-vs-virtual-machines-vs-containers-f3d8be22ad34


Clients PostgreSQL
-
Le client permet de se connecter au serveur PostgreSQL pour exécuter des requêtes SQL, notamment.
- **CLI**: Command Line Interface: Moins lisible mais plus automatisable
- **GUI**: Graphical User Interface: Plus lisible mais moins automatisable
- **Web**: Plus accessible, moins de fonctionnalités
- Librairies: Brique programmatiques (Java, Python, C#, etc.)

A vous de jouer:
- [Installation des clients GUI et CLI](../blob/main/infra) en local
- [Population du jeu de données d'exemple](../blob/main/infra) pour les 2 environnements


Import des données d'exemple
-
Nous importons le jeu d'exemple afin de pratiquer l'utilisation du langage SQL sur Postgres.

A nous de jouer:
- Inspectons le jeu de données dans le répertoire [/data du dépôt github](../blob/main/data)

A vous de jouer:
- Populez la base de données avec le jeu de données d'exemple [en suivant les instruction pratiques](../blob/main/infra)
- Essayez des requêtes SQL de type SELECT sur le jeu de données
  - `SELECT * FROM customer;`
  - `SELECT COUNT(*) FROM customer;`