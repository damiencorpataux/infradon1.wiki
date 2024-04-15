Bienvenue au cours Infrastructures de données !
-
Voici un modèle de l'imbrication des connaissances permettant la mise en place d'un *système d'information*, par exemple une application web:
<br><br>![Imbrication des connaissances](img/acquis-necessaires.drawio.png)

Suite à votre cours "De la donnée à l'information", vous avez ici l'occasion de voir les bases théoriques *et pratiques* de comment mettre en place une infrastructure de données, stocker et manipuler vos *données relationnelles* à l'aide d'un *SGBD* et l'architecture système y relative.


Méthodologie et contenu
-
Pour ce cours, appliquons la philosohie Agile - nous avançons par étapes, *de manière itérative* 
par exploration des éléments fondamentaux qui composent une *infrastruce données*.

La *manière itérative* signifie que nous faisons des allers-retours entre différents domaines - comme un maître d'ouvrage tourne autour de son oeuvre. Typiquement, nous transitons régulièrement entre le *conceptuel (diagramme de classe)* et *l'implémentation (SQL)*.

De même, nous nous intéressons au fonctionnement du SGBDR Postgres au niveau fontionnel (SQL), mais aussi à son installation sur le système d'expoitation local (notre machine Mac/Windows) et comment l'administrer (exécution de scripts SQL, import et export des données, gestion des droits d'accès).

Nous abordons aussi la notion d'*environnements*. Notre *environnement de développement* (c-à-d notre installation locale de Postgres) et l'*environnement de production* qui est le serveur `pingouin.heig-vd.ch`. Nous développons notre database dans notre environnement local, pour ensuite *déployer une version* testée et fonctionnelle sur l'environnement de production.

Enfin, nous survolons les fondamentaux des interactions entre les composants d'un système d'information comme la partie réseau (adresse ip, hostname et ports), la partie client-serveur et son cycle de requêtes-réponses, ainsi que comment est consommé le service DB par un service HTTP (Web).


Cheatsheet
-
Il vous est demandé de produire une cheatsheet contenant

- Les structures principales du SGBDR concernant le stockage logique des données
    <br>*💡 typiquement: définition et articulation de database, schema, table, column, type, constrint, index, etc.*

- Les éléments du language SQL que nous avons couramment pratiqué en cours
    <br>*💡 typiquement: CREATE, DROP, \l, \c, \d, INSERT INTO, INT, SERIAL, NOT NULL, PRIMARY KEY, SELECT FROM, WHERE, OR, LIKE, etc.*

Le but de cette cheatsheet est de:

- Etre fonctionnelle
    <br>*💡 typiquement: vous devez tester tout ce que vous écrivez sur la sheet*

- Contenir un résumé des éléments et pratiques vues en cours
    <br>*💡 une excellente préparation pour l'examen et entaîner votre capacité à *faire la différence entre* ce qui est *indispensable*, *important*, *utile*, *secondaire*, *inutile*, etc.*

- Présenter un niveau de détail choisi
    <br>*💡 un ingénieur maitrise le niveau de détail de chaque élément choisi, en fonction de la fréquence d'utilisation ou sa criticité pour le fonctionnement du modèle de données*

Le format, le style et le choix du contenu vous est laissé à votre goût, la lisibilité et l'aspect *actionnable* sont prioritaires.

<!--
Exemples de cheatsheets:
- ...todo: add an example cheatsheet for 1. structures (diagrams) and 2. language (SQL) 
-->


Documentation
-
- Support de cours: les 15 sessions du cours sont sur votre gauche

- Support pratique (installation infrastructure):
  <br>https://github.com/damiencorpataux/infradon1/tree/main/infra

- Documentation officielle PostreSQL en ligne
  <br>https://docs.postgresql.fr/

- Ouvrage PostgreSQL - Administration et exploitation de vos bases de données (4e édition)
  <br>PGSQL-AEBD, accès gratuit à la version numérique depuis le site (avec vos accès HEIG-VD)
  <br>https://bibliotheques.hes-so.ch/eni/?library_guid=57357e0f-027e-477a-a5b4-be62075eb7fc

- Descriptifs HEIG-VD
  <br>Cours: https://gaps.heig-vd.ch/public/fiches/uv/uv.php?id=6070&plan=725
  <br>Module: https://gaps.heig-vd.ch/public/fiches/mv/mv.php?id=2382&plan=785

Evaluations
-
Dates:
- Mercredi 17 avril 2024 (3 classes en même temps, avec surveillants)
- Mardi 11 juin 2024 (3 classes en même temps, avec surveillants)

Calcul de la note finale:
- 2 tests comptant pour 1/2 chacun:
  - 1h30
  - 20 Questions QCM + 1 Question ouverte
- Bonus 0.4 pour *[cheatsheet](#cheatsheet)* perso, dont la réalisation peut vous aider à intégrer la connaissance du cours
  - A rendre le cours précédent le test du 11 juin

Philosophie et hints:
- Aucun matériel autorisé
- Vous êtes testés sur votre capacité à sythétiser la connaissance qui vous est transmise
    <br>*💡 tout comme en cuisine, vous ne devez pas apprendre la recette par cœur, mais identifier est mémoriser les points d'articulation fondamentaux de chaque ingrédient, ici le contenu du cours, donné oralement et sur support ainsi que les documents référencés*

- Limiter l'apprentissage par cœur: seulement les fondamentaux minimaux:
    <br>*💡 tout comme dans la modélisation de la donnée, s'intéresser d'abord à la structure de la connaissance, ensuite au contenu*

- Pratiquer chaque semaine les éléments vus en cours
    <br>*💡 tout comme dans la musculation ou la diète, on ne change pas son métabolisme vite la nuit d'avant la compétition ou l'été - par exemple, 2x 30 minutes par semaine apporte la fluidité nécessaire pour réussir l'examen*

- Faire un répertoire de définition de chaque *terme en italique* dans ce support de cours - ils concernent souvent (mais pas tout le temps) des points d'*articulation* fondamentaux liés à la connaissance de infrastructures de données.

- Vous êtes aussi testés sur votre capacité à être cohérent dans vos choix et expliquer losque vous avez fait des exceptions
    <br>*💡 tout comme en cuisine, eh bien... on ne mélange pas le sel et le sucre (ok on le fait, mais pas n'importe comment)*

- Tous les éléments du support de cours qui ne traîtent pas du *service SGBDR* ou des élément directement liés, typiquement la partie dialogue HTTP entre le *Front-end* et le *Back-end* dans l'exemple *"full-stack"*, ne figureront en détail pas dans les examens.
  <br>En revanche, vous devez être bien conscient des différentes manière de consommer le *service SGBDR*, typiquement via `psql`, ou les librairies de différents langages de programmation (Java, PHP, Python, etc.)
  <br>*💡 vous devez apprendre à choisir judicieusement le niveau de détail de chaque élément de connaissance que vous intégrez*


Niveau du cours
-
Acquis nécessaires:
- Bases de modélisation de données relationnelles
- Bases du langage SQL

Objectifs de la fiche de cours:
- Connaître la problématique générale des infrastructures de données et du stockage de l’information en fonction des différents types de données.
- Maîtriser la transformation de la modélisation conceptuelle de données dans un modèle physique (SQL).
- Maîtriser les bases de l’administration d’une base de données relationnelles.
- S’initier aux principes de bases liées à la sécurité des infrastructures de données: contrôle d’accès, sauvegarde
- Connaître les problématiques liées à l’optimisation d’une base de données relationnelles dans le contexte d’une application Web.
- Pratiquer la mise en place d’une base de données relationnelle.


<!--
---
Merci
- Claude P: pour la base, l'articulation et la structure du cours
- Student A: pour l'idée de la cheatsheet perso
-->


Horaires
-
https://horaires.chabloz.eu