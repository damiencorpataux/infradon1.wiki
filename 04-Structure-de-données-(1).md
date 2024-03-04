Un *modèle de données relationnel* vu dans la séance précédente implique des *structures* et des *types de données*:
- Structure de données: Tout ce qui concerne la composition et l'agencement des *entités* et des *relations*
- Types de données: Tout ce qui concerne le contenu des *champs* des *entités* et des *relations*

On parle de modélisation:
1. Conception: Par exemple, le *modèle Entité-Relation*
1. Implémentation: Le *modèle Relationnel*

Modèles *Entité-Relation* vs. *Relationnel*
<br>...todo: diagram ER -> Relational
<br>Note: Ce modèle est simplifié et minimalisé pour se focaliser sur les différences entre les 2 modélisations - observez que la *cardinalité* des relations sont omises.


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
