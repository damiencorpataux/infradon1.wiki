Website ? Cloud ? Kubernetes ? Docker ? Linux ? CLI ? Everywhere beyond our fingers.

Introduction aux SGBD
-
- Permet le stockage de données relationnelles - leur typologie est souvent *en arbre*
- Permet la manipulation et l'interrogation de ces données - le résultat d'une requête est toujours *à plat*
- Permet de gérer des volumes de données importants grâce à des techniques d'optimisation
  - Optimisation des requêtes: implicite (automatique) et explicite (manuel)
  - Optimisation des structures: indexes
- Permet de garantir l'intégrité des données
  - Contraintes de colonnes et de tables
  - Intégrité référentielle

Introduction à Linux
-
- Majoritairement utilisé dans les infrastructures serveurs (vs. workstations)
- Simple, versatile, efficace (oui, oui!) - IoT, Android, ChromeOS, etc.
- Inévitable pour certains use-cases - charge, disponibilité, scalabilité

Introduction à la CLI
-
- Command Line Interface
- Manière atomique et composable d'interagir avec le système d'exploitation (OS)
- Scriptable: permet d'automatiser des tâches système - opérations *bulk*, inter-processus, etc.
- Simple, versatile, efficace (oui, oui!) - vs. GUI: cosmétique, cadrage fonctionnel fort 

Environements de déployement (1)
-
- Modèle: Développement ⮕ Testing ⮕ Staging ⮕ Production
- Adaptation: Développement (local) ⮕ Staging (docker)
- Raison: Tout le monde développe et teste son code dans son environnement de *développement* pour ensuite le déployer dans l'environnement de *production*. 

Docker
-
- Containeriser un processus: séparation totale jusqu'au kernel (non-compris)
- Vs. virtualiser un OS: séparation totale jusqu'au BIOS (y compris)
- [Installation de PostgreSQL dans Docker](../blob/master/infra) pour simuler l'environnement de Production
