Development, testing, staging, production...

Environnements de déployement (2)
-
...todo: schema
- **Développement**: Environnement personnel de l'ingénieur
- **Testing**: Environnement où sont exécutés les tests unitaires
- **Staging**: Environnement permettant aux super-user de tester en vrai une nouvelle version
- **Production**: Environnement réellement utilisé pour l'opérationnel quotidien

Environnement de développement
-
- [Installation de PostgreSQL en local](../blob/master/infra) en tant qu'*environnement de développement*

Environnement de production
-
- [Installation de PostgreSQL dans Docker](../blob/master/infra) pour simuler l'*environnement de *production*

Présentation de l'architecture client/serveur
-
...todo: schema
- Serveur: Machine faisant tourner un OS qui fait tourner une application qui fournit un service
- Client: Machine faisant tourner un OS qui fait tourner une application qui utilise le service fourni par le serveur
- NB: Centralisé ou décentralisé.

Présentation et installation des types de clients (CLI et GUI) pour se connecter à PostgreSQL
-
- CLI: Command Line Interface: Moins lisible mais plus automatisable
- GUI: Graphical User Interface: Plus lisible mais moins automatisable
- [Installation du client PostgreSQL](../blob/master/infra) en local