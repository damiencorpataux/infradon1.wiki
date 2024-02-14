Website ? Cloud ? Kubernetes ? Docker ? Linux ? CLI ? Everywhere beyond our fingers.

Introduction aux infrastructures de données
-
Le rôle d'une *infrastructure* est de mettre à disposition un ou plusieurs *services*. Dans notre cas, une *base de donnée relationnelle* disponible sur le port 5432 (et 5433 pour l'*environnement de développement*).

Voici une vision générale d'un système d'information:

![Infrastructure de donnée](<img/systeme-d-information.drawio.png>)

Où est la limite du domaine des infrastructures de données ?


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

Introduction à Linux
-
- Unix (POSIX) -> Linux (POSIX = Portable Operating System Interface for Computer Environments, [norme IEEE 1003](https://standards.ieee.org/ieee/1003.1/4020/))
- Système d'exploitation majoritairement utilisé dans les infrastructures serveurs (vs. workstations)
- Simple, versatile, efficace (oui, oui!) - IoT, Android, ChromeOS, etc.
- Inévitable pour certains use-cases - charge, disponibilité, scalabilité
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
- Modèle:
  <br>Local ⮕ Développement ⮕ Testing ⮕ Staging ⮕ Production
- Adaptation à notre cas:
  <br>Développement (local) ⮕ Staging (docker)
- Raison:
  <br>Tout le monde développe et teste son code dans son environnement de *développement* pour ensuite le déployer dans l'environnement de *production*. 

![Exemple d'un modèle d'environnements de déploiement](img/deployment-environments.png)
<br>Source: https://tinaeldevresse.eu/fr/blog/deployment-environments


Docker container
-
Pour simuler l'environnement de production - séparé de l'env de dév - nous utilisons un *container Docker*
pour faire tourner une 2ème instance serveur PostgreSQL.
- Containeriser un processus: séparation totale jusqu'au kernel (non-compris)
- Vs. virtualiser un OS: séparation totale jusqu'au BIOS (y compris)

A vous de jouer: [Installation de PostgreSQL dans Docker](../blob/main/infra)

Comparaison: Bare metal - Virtual - Container:
<br>![Alt text](img/baremetal-virtual-container.png)
<br>Source: https://medium.com/techmormo/what-is-virtualization-bare-metal-vs-virtual-machines-vs-containers-f3d8be22ad34