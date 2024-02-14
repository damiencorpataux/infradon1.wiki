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

Environements de déployement
-
- Modèle: Développement ⮕ Testing ⮕ Staging ⮕ Production
- Adaptation: Développement (local) ⮕ Staging (docker)

Docker
-
- Containeriser un processus: séparation totale jusqu'au kernel (non-compris)
- Vs. virtualiser un OS: séparation totale jusqu'au BIOS (y compris)
- Installation de Docker pour l'environnement de Production