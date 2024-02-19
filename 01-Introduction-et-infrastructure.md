Website ? Cloud ? Kubernetes ? Docker ? Linux ? CLI ? Everywhere beyond our fingers.

Introduction aux infrastructures de données
-
Le rôle d'une *infrastructure* est de mettre à disposition un ou plusieurs *services*.
<br>Dans notre cas, une *base de donnée relationnelle* accessible sur le port 5433 pour l'*environnement de production* (et 5432 pour l'*environnement de développement*).

Note: Nous utilisons le port postgres standard 5432 pour l'environnement de développement (en local sur votre machine) pour ceux qui ont déjà un serveur Postgres installé.

Voici une vision générale d'un système d'information:

![Infrastructure de donnée](<img/systeme-d-information.drawio.png>)

Où est la limite du domaine des infrastructures de données ?

L'usage de toute technologie (ici un SGBD) implique un *workflow* et des *best practices*: une méthode éprouvée pour assurer le coup. Typiquement:
- Logiciels SGBD installés, configurée, populés et fonctionnels
- Systèmes d'exploitation fonctionnels pour les logiciels SGBD et permettre d'y accéder
- Modèles et techniques de gestion pour le stockage, l'utilisation et la pérennité des données
- Environnements séparés pour le développement et la production
- Containerisation et virtualisation pour cloisonner et optimiser les ressources serveurs

Cet ensemble d'éléments constitue une *infrastructure de données*.


Introduction aux SGBD
-
- Permet le stockage de données relationnelles
- Permet la manipulation et l'interrogation de ces données
- Permet de gérer des volumes de données importants grâce à des techniques d'optimisation
  - Optimisation des requêtes: implicite (automatique) et explicite (manuel)
  - Optimisation des structures: indexes
- Permet de garantir l'intégrité des données
  - Contraintes de colonnes et de tables
  - Intégrité référentielle

Tous les systèmes cloud que nous utilisons font abondamment usage de cette *technologie: les DBMS (SGBD)*.
- DBMS: Database Management System
- SGBD: Système de Gestion de Bases de Données

Nous utiliserons le SGBD [PostgreSQL](https://www.postgresql.org)
- Installé en local sur votre machine (Windows/MacOS/Linux)
- *Et* sur une machine containerisée (Linux) tournant en local sur votre machine (via Docker).


Introduction à Linux
-
- Système d'exploitation majoritairement utilisé dans les infrastructures serveurs (vs. workstations)
- Simple, versatile, efficace (oui, oui!) - IoT, Android, ChromeOS, etc.
- Inévitable pour certains use-cases - charge, disponibilité, scalabilité
- Unix (POSIX) -> Linux (POSIX = Portable Operating System Interface for Computer Environments, [norme IEEE 1003](https://standards.ieee.org/ieee/1003.1/4020/))
- *"96.3% of the top 1 million web servers are running Linux. The remainder is split between Windows, 1.9%, and FreeBSD, 1.8%."*  - [ZDNet](https://www.zdnet.com/home-and-office/networking/can-the-internet-exist-without-linux/)

![Linux penguin](https://upload.wikimedia.org/wikipedia/commons/thumb/3/35/Tux.svg/1200px-Tux.svg.png)
<br>Donc, Linux prend une place importante...

Introduction à la CLI
-
- Command Line Interface
- Manière atomique et composable d'interagir avec le système d'exploitation (OS),
  <br>en utilisant notamment un ensemble de *commandes*
- Scriptable: permet d'automatiser des tâches système - opérations *bulk*, inter-processus, etc.
- Simple, versatile, efficace (oui, oui!) - vs. GUI: cosmétique, cadrage fonctionnel fort

Exemples de commandes:
- `ls`
- `ls -l`
- `mkdir <directory>`
- `cd <directory>`
- `touch <filename>`
- `cat <filename>`
- `echo 123 > <filename>`
- `echo 456 > <filename>`
- `echo 789 >> <filename>`
- `rm <filename>`
- `cd ..`
- `rmdir <directory>`

[![asciicast](https://asciinema.org/a/Y8mLZyBoyq1hABnePi4JfhUaG.svg)](https://asciinema.org/a/Y8mLZyBoyq1hABnePi4JfhUaG)


Environements de déployement (1)
-
- Modèle courant:
  <br>Local ⮕ Développement ⮕ Testing ⮕ Staging ⮕ Production
- Adaptation à notre cas:
  <br>Développement (local) ⮕ Staging (docker)
- Raison:
  <br>Tout le monde développe et teste son code dans son environnement de *développement* pour ensuite le déployer dans l'environnement de *production*. 

Nous verrons cette notion plus en détail dans la session suivante.

![Exemple d'un modèle d'environnements de déploiement](img/deployment-environments.png)
<br>Source: https://tinaeldevresse.eu/fr/blog/deployment-environments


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


Utiliser la CLI
-
A vous de jouer:
- [Lancer un CLI Linux](../blob/main/infra) dans votre container Docker
- Trouver un tutoriel `bash` et essayer les commandes
