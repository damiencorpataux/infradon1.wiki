Un monde d'information...

Introduction aux infrastructures de données
-
Le rôle d'une *infrastructure* est de mettre à disposition un ou plusieurs *services*. Ici, un service de *base de donnée relationnelle* fourni par le logiciel PostgreSQL.

Le service est ensuite consommé par un ou plusieurs *clients*, par exemple une *application web*, ou un *client CLI* comme `psql`.


Voici une vision générale d'un système d'information:

![Infrastructure de donnée](<img/systeme-d-information.drawio.png>)

Où est la limite du domaine des infrastructures de données ?

L'usage de toute technologie (ici un SGBDR) implique un *workflow* et des *best practices*: une méthode éprouvée pour assurer le coup. Typiquement:
- Logiciels SGBDR installés, configurée, populés et fonctionnels
- Systèmes d'exploitation fonctionnels pour les logiciels SGBDR et permettre d'y accéder
- Modèles et techniques de gestion pour le stockage, l'utilisation et la pérennité des données
- Environnements séparés pour le développement et la production

Cet ensemble d'éléments constitue une *infrastructure de données*.


Introduction aux SGBDR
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
- RDBMS: *Relationnal* Database Management System

En anglais:
- SGBD: Système de Gestion de Bases de Données
- SGBDR: Système de Gestion de Bases de Données *Relationnelles*

Nous utiliserons [le logiciel SGBD PostgreSQL](https://www.postgresql.org/about/)...
- Installé en local sur votre machine (Windows/MacOS/Linux)
- *Et* sur une machine de production (Linux).


Introduction à Linux
-
- Système d'exploitation majoritairement utilisé dans les infrastructures serveurs (vs. workstations)
- Simple, versatile, efficace (oui, oui!) - IoT, Android, ChromeOS, etc.
- Inévitable pour certains use-cases - charge, disponibilité, scalabilité
- Unix (POSIX) -> Linux (POSIX = Portable Operating System Interface for Computer Environments, [norme IEEE 1003](https://standards.ieee.org/ieee/1003.1/4020/))
- *"96.3% of the top 1 million web servers are running Linux. The remainder is split between Windows, 1.9%, and FreeBSD, 1.8%."*  - [ZDNet](https://www.zdnet.com/home-and-office/networking/can-the-internet-exist-without-linux/)

![Linux penguin](https://upload.wikimedia.org/wikipedia/commons/thumb/3/35/Tux.svg/1200px-Tux.svg.png)
<br>Bref, Linux occupe une place importante dans le monde des infrastructures serveur...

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


Utiliser la CLI
-
A vous de jouer:
- [Lancez un CLI Linux](../blob/main/infra#lancer-un-cli-linux) en vous connectant par SSH sur un serveur Linux !
- Trouver un tutoriel `bash` et essayer les commandes
  - Que fait la commande `echo` ?

Installation PostgreSQL (en local)
-
Dans notre cas d'utilisation, nous mettons en place 2 environnements:
- **Développement**
  - PostgreSQL installé en local sur nos machines
  - Répondant au port 5432
- **Production**
  <!-- - PostgreSQL installé dans un container Docker en local sur nos machines -->
  - PostgreSQL installé sur un serveur Linux
  - Répondant au port non-standard 5433

<!-- Nous avons déjà installé PostgreSQL (production) dans la session précédente, n -->
Nous allons installer PostgreSQL (développement) en local sur nos machines.

A vous de jouer:
- [Installation de PostgreSQL en local](../blob/main/infra)


Clients PostgreSQL
-
Le client permet de se connecter au serveur PostgreSQL pour exécuter des requêtes SQL, notamment.
- **CLI**: Command Line Interface: Moins lisible mais plus automatisable
- **GUI**: Graphical User Interface: Plus lisible mais moins automatisable
- **Web**: Plus accessible, moins de fonctionnalités
- Librairies: Brique programmatiques (Java, Python, C#, etc.)

Nous allons installer les clients CLI et GUI et nous connecter aux serveurs PostgreSQL.

A vous de jouer:
- [Installez des clients GUI et CLI](../blob/main/infra#installation-du-serveur-postgresql-en-local) en local
- [Connctez-vous aux serveurs: local et distant](../blob/main/infra#clients-postgresql)


<!-- 
Take Away
=
...todo
-->
