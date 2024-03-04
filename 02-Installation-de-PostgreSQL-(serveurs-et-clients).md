Client, Serveur... Connection à distance... Development, testing, staging, production...

Architecture client/serveur
-
Rappel: nous avons utilisé `psql`, le *client* PostgreSQL CLI, pour nous connecter au *serveur* de base de données PostgreSQL. Nous nous somme même connectés à 2 serveurs différents. Nous sommes dans *une architecture client/serveur*.

Dans notre cas d'utilisation, nous avons un ou plusieurs clients qui se connectent à un serveur pour exécuter des requêtes SQL afin de manipuler et interroger les données.

- **Serveur**: Machine faisant tourner un OS qui fait tourner une application qui fournit un service
- **Client**: Machine faisant tourner un OS qui fait tourner une application qui utilise le service fourni par le serveur
- Une architecture client/serveur peut être *centralisée* ou *décentralisée*.

![Architecture client/serveur](img/architecture-client-serveur.drawio.png)

<!-- ![Architecture client/serveur](https://upload.wikimedia.org/wikipedia/commons/d/db/Modèle-client-serveur.svg)
<br>Source: Wikimedia -->


Utilisation du client PostgreSQL
-
Pour se connecter à un *serveur* de bases de données PostgreSQL avec un *client*, nous devons indiquer l'adresse du serveur auquel nous voulons nous connecter.

De plus, un même serveur (c'est-à-dire une machine) peut tourner plusieurs *services* (ou *instances*) de bases de données PostgreSQL. Si c'est le cas, nous devons également spécifier un port car chaque *instance* du *service* de bases de données PostgreSQL tournant sur le même serveur occupe un port différent - en effet, un port ne peut être utilisé que par un service. Par défaut, le port utilisé pour PostgreSQL est le `5432`.

Ainsi, si j'ai 3 *service* sur un même *serveur*, je pourrais choisir les couples IP:port suivants (ce sont des *sockets*):
- localhost:5432
- localhost:5433
- localhost:5434

C'est bon à savoir losque nous travaillons sur plusieurs projets en même temps et que nous voulons cloisonner nos *environnements*.
Nous verrons cette notion d'IP et ports réseaux plus en détail dans une session suivante.

![IP + Ports = Socket](img/ip-ports-sockets.drawio.png)

Pour l'instant, vous voulons tester la connection au serveur depuis notre machine...

A vous de jouer:
- [Connectez-vous](../blob/main/infra#clients-postgresql) à votre serveur local avec le client PostgreSQL CLI, puis au serveur distant
  - Faites un diagrame avec les clients, leurs IP et ports utilisés, ainsi que les serveurs, leurs IP et ports utilisés. Montrez qui initie la connection avec une flèche.
- [Connectez-vous](../blob/main/infra#clients-postgresql) à votre serveur local avec le client PostgreSQL GUI, puis au serveur distant
  - Vérifiez votre diagrame.


Environnements de déploiement
-
Le concept d'environnement de déploiement vient de l'idée qu'il faut un espace de travail pour chaque étape du développement d'un système IT.
De plus, chaque élément du système IT doit tourner dans chaque environnement (database, application et autres services).
- **Développement**: Environnement personnel de l'ingénieur, sur son ordinateur
- **Testing**: Environnement où sont exécutés les tests unitaires, sur un serveur interne
- **Staging**: Environnement permettant aux super-user de tester en vrai une nouvelle version, sur un server semi-interne
- **Production**: Environnement réellement utilisé pour l'opérationnel quotidien, sur un serveur publique

Dans notre cas, l'installation de PostgreSQL et ses données (une instance) se fait dans un *environnement* dans lequel on *déploie* une application.
Ceci permet de faire des esssais-erreurs dans les environnements *développement* ou *testing*, mais *pas* dans l'environnement de *production*.

Donc:
- Modèle couramment utilisé:
  <br>Local ⮕ Développement ⮕ Testing ⮕ Staging ⮕ Production
- Adaptation à notre cas:
  <br>Développement (local) ⮕ Staging (docker)
- Raison:
  <br>Tout le monde développe et teste son code dans son environnement de *développement* pour ensuite le déployer dans l'environnement de *production*. 

Nous verrons cette notion d'*environnements* plus en détail dans une session suivante.

![Exemple d'un modèle d'environnements de déploiement](img/deployment-environments.png)
<br>Source: https://tinaeldevresse.eu/fr/blog/deployment-environments


Import des données d'exemple
-
Nous importons le jeu d'exemple afin de pratiquer l'utilisation du langage SQL sur Postgres.

A nous de jouer:
- Inspectons le jeu de données dans le répertoire [/data du dépôt github](../blob/main/data)


A vous de jouer:
- [Population du jeu de données d'exemple](../blob/main/infra) pour les 2 environnements
  - Expliquez ce qui s'est passé par une liste d'étape sous forme de bullet-points, dont vous choisissez le niveau de granularité.

- Populez la base de données avec le jeu de données d'exemple [en suivant les instruction pratiques](../blob/main/infra)
- Essayez des requêtes SQL de type SELECT sur le jeu de données
  - `SELECT * FROM customer;`
  - `SELECT COUNT(*) FROM customer;`


<!-- 
Installation de PostgreSQL (Docker)
-
Pour simuler l'*environnement de production* - séparé de l'*env de dév* - nous utilisons un *container Docker*
pour faire tourner une *2ème instance* du *serveur PostgreSQL* sur votre machine.
- Containeriser un processus: séparation totale jusqu'au kernel (non-compris)
- Vs. virtualiser un OS: séparation totale jusqu'au BIOS (y compris)

Note: Puisque nous installons 2 serveurs PostgreSQL sur nos machines,
nous utilisons le terme *instance* pour désigner l'un ou l'autre des serveurs installés.
Par convention, utilisons les termes:
- Instance docker (environnement de production)
- Instance locale (environnement de développement)

A vous de jouer:
- [Installation de PostgreSQL dans Docker](../blob/main/infra)

Comparaison: Bare metal - Virtual Machine - Container (Docker):
<br>![Comparison](img/baremetal-virtual-container.png)
<br>Source: https://medium.com/techmormo/what-is-virtualization-bare-metal-vs-virtual-machines-vs-containers-f3d8be22ad34
 -->


Take Away
=
...todo