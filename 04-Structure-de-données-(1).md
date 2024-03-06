Niveau d'approches
-
Pour *élaborer un modèle de données* et ensuite *l'implémenter*, nous avons besoin de passer par des niveaux de détail successifs - qu'il est éventuellement une bonne idée de consigner dans une documentation de projet:
- Documents **conceptuels**: vue d'avion (diagramme de classes)
- Documents **de travail**: détails importants uniquement (diagramme relationnel)
- Documents **d'implémentation**: tous les détails (code SQL)

Au niveau *opérationnel*, un SGBDR comme Postgres exécute un *moteur logiciel* qui gère nos *modèles de données relationnels* qui sont ceux qui contiennent nos *structures de données* et nos *données* (c-à-d le vrai contenu).
- Structure de données: Tout ce qui concerne la structure des *tables*, leurs *colonnes* et leur *type*, leur agencement et les *relations* entre ces *tables*
- Données: Tout ce qui concerne les données elles-mêmes, 

On peut ici aussi parler de *niveau de détail*:
- Global: La Conception: Par exemple, le *modèle entité-relation*, *Diagramme de classes*
- Local: L'Implémentation: Par exemple, le SGBDR Postgres et son implémentation des standards du concept de données relationnel, le commandes SQL pour manipuler les *structures* et les *données*.


Dans notre cas
-
Nous tournons un *SGBDR Postgres version 16* qui possède sa propre *implémentation* fonctionnelle
de gestion de *données relationnelles* et du *language SQL* permettant de les manipuler. Cette implémentation respecte les *standards* de *modèles relationnels* et de *language SQL*.


Dérivation des modèles
-
Dans la session précédente, nous avons vu le *niveau implémentation* c'est à dire le *langage SQL* et *l'exécution de requêtes* par *le moteur Postgres*.

A l'aide de quelques exemples minimalistes, nous allons démontrer tout le *workflow* pour passer d'un *diagramme de classes (niveau conceptuel)* au *code SQL (niveau implémentation)* pour faire réellement fonctionner notre système.

Cela se passe ici: https://github.com/damiencorpataux/infradon1/tree/main/examples

Si vous n'êtes pas présent à cette séance, il vous est fortement recommendé de la rattraper en communiquant avec vos collègues - une grande quantité de connaissance est transmise par la pratique ce jour-là.
