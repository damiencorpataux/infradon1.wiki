Avant de nous focaliser sur les détail du SGBD PostgreSQL et son *moteur SQL*, prenons un peu d'altitude pour avoir une vue d'avion, et atterrissons progressivement dans les détails du serveur PostgreSQL.


Niveaux d'approches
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

Pareil pour approcher système complet, par exemple une Application Web, Mobile ou encore un *gros système d'information multi-tiers et distribué*:
- Global: Nous pouvons voir son fonctionnement global, nous représenter les interactions entre les différents *composants* du système - vu d'avion sans nous attarder dans les détails et cas particuliers
- Local: Nous pouvons focaliser (scoper) sur un *composant* ou un *sous-composant* pour analyser le détail, les cas particuliers dans les fonctionnement de chaque élément, etc.


Dans notre cas
-
Nous tournons un *SGBDR Postgres version 16* qui possède sa propre *implémentation* fonctionnelle
de gestion de *données relationnelles* et du *langage SQL* permettant de les manipuler. Cette implémentation respecte les *standards* de *modèles relationnels* et de *langage SQL* ([histoire de la norme SQL](https://fr.wikipedia.org/wiki/Structured_Query_Language#Historique)).

Ceci implique cela: nous devons donc dériver nos *diagrammes relationnels* vers du *code SQL* en respectant les spécifications d'implémentation *Postgres*, c-à-d la *documentation technique*, c-à-d la manière dont Postgres *inerprète* le *langage SQL* que nous lui donnons à *exécuter*.

Pour cela, nous pouvons partir sur quelques exemples de bases de données en SQL. Nous allons commencer par voir l'ensemble des composant d'un *système d'information* **minimaliste**. Il fonctionne correctement en respectant les *protocoles* (*HTML*, *JS*, *HTTP*, *SQL*), mais n'est pas viable en production car il n'*implémente aucune sécurité*, ni *tenue de charge*.


Exemple minimaliste complet (POC/MVP)
-
Monter un service de bases de données n'a de sens que si il est utilisé, c'est-à-dire qu'un client s'y connecte pour *consommer ce service*. Votre service SGBDR fait partie d'un tout.

A l'aide d'un exemple minimaliste, nous allons démontrer les composants d'une Webapp et les interactions qu'il existe entre eux. Cette Webapp est à l'état de POC, voire MVP:
- POC: Proof of concept
- MVP: Minimal viable product

### Explication
Votre serviteur va vous faire la démo d'une App Web: https://github.com/damiencorpataux/infradon1/tree/main/examples.

Mais d'abord, explications *vue d'avion*, voici un schéma de composants de l'App Web. Laissez-moi vous raconter:
<br><br>![Good Grade architecture](https://raw.githubusercontent.com/wiki/damiencorpataux/infradon1/img/goodgrade-architecture.drawio.png)

Donc, un client peut faire partie d'un service consommé par un autre service (chaîne de couples clients-serveur), comme dans les [applications d'exemple](https://github.com/damiencorpataux/infradon1/tree/main/examples) que nous avons vues:

Dans le *diagramme de composants* ci-dessus, nous avons:
- En **bleu**: les *composants client*
- En **rouge**: les *composants serveur*
- La chaine client-serveur:
  <br>*Client HTTP* (naviageur) ↔ *Service HTTP* / psql (serveur web) ↔ *Service SGBDR* (base de données) <!-- TODO: A diagram with draw.io -->
- L'existence des couples client-serveur *DNS* et *DHCP* (ceci est hors scope de l'Application: ce sont des services internet fondamentaux, utilisé partout et tout le temps)
- Le *service HTTP* qui est en fait le *backend* (Controller: ici un script bash) faisant le lien entre
  - le *frontend* (View, du JS/HTML chargé dans le naviageur)
  - et le *service SGBDR* (Model, exprimé en SQL)

### Démonstration
**Prenons le temps d'expérimenter** le dialogue client-serveur en mode "bas-niveau". Car oui, en plus d'interagir avec les données à travers le *GUI* (ici, l'interface Web composée de HTML+JS), *nous pouvons parler directement* avec le *service SGBDR*, ou parler à son intermédiaire le *service HTTP*.
- Faire une requête SQL en CLI:
  <br>`psql -h localhost -p 5432 -U postgres -d micromessenger -c "SELECT * FROM view_contacts"`
- Faire une requête HTTP en CLI, avec le client HTTP `curl`:
  <br>`curl -v http://perdu.com/`
- Faire une requête HTTP en CLI, à la main avec un terminal, par exemple `telnet`:
  <br>*Observer que, lorsque nous tappons `perdu.com` dans la barre d'adresse d'un navigateur, il se passe plein de choses que le navigateur fait pour nous (couche d'automatisation) !*

  ```s
  telnet perdu.com 80
  ```
  ```s
  Trying 104.21.5.178...
  Connected to perdu.com.
  Escape character is '^]'.
  GET / HTTP/1.1
  Host: perdu.com

  HTTP/1.1 200 OK
  Date: Thu, 14 Mar 2024 16:31:17 GMT
  Content-Type: text/html
  Transfer-Encoding: chunked
  Connection: keep-alive
  Last-Modified: Thu, 02 Jun 2016 06:01:08 GMT
  ETag: W/"cc-5344555136fe9-gzip"
  Cache-Control: max-age=600
  Expires: Thu, 14 Mar 2024 16:41:16 GMT
  Vary: Accept-Encoding,User-Agent
  CF-Cache-Status: DYNAMIC
  Report-To: {"endpoints":[{"url":"https:\/\/a.nel.cloudflare.com\/report\/v4?s=tjMy1b6zPrvNGNzJfUGrgXJGgEEhWJKSJQtS65syNHHe8HpGILQALO2wZUx7R1BEPQa3Ua%2BJqKwEnBMEO4amxd7HcazgRaLEWRtU2oWBvpvXvuugpLgq9bsvKZ4%3D"}],"group":"cf-nel","max_age":604800}
  NEL: {"success_fraction":0,"report_to":"cf-nel","max_age":604800}
  Server: cloudflare
  CF-RAY: 8645a7259c1e7900-CDG
  alt-svc: h3=":443"; ma=86400


  cc
  <html><head><title>Vous Etes Perdu ?</title></head><body><h1>Perdu sur l'Internet ?</h1><h2>Pas de panique, on va vous aider</h2><strong><pre>    * <----- vous &ecirc;tes ici</pre></strong></body></html>
  ```

- Voir comment le schéma d'un cycle d'une requête illustre ce qui ce passe ci-dessus:
  ![Cycle d'une requête](img/client-server-request-cycle.drawio.png)

- Le service HTTP est un script bash vulnérable.
  <br>Avec un script `bash` (ou `zsh` sous Mac). Provoquez un dénial of service ce service HTTP,
  <br>en utilisant le shell `bash` de `pingouin.heig-vd.ch` si vous n'avez pas de shell `bash` ou `zsh`:
  ```sh
  while true; do
    curl --silent --show-error localhost:8080/api/messages 1>/dev/null;
  done;
  ```
  - Ceci est une boucle for en `bash` ou `zsh`.

- L'implémentation du service HTTP est vulnérable.
  <br>Floodez le système de messages:
  ```sh
  while true; do
    curl --silent --show-error -X POST localhost:8080/api/messages/1/2/Hello 1>/dev/null;
  done;
  ```
  - Nous utilsons le *client HTTP* `curl` pour faire nos requeêtes vers le *service correspondant*.
  - Nous passons l'*argument* `-X POST` à la commande `curl` afin d'envoyer une requête HTTP *POST* vers le *service HTTP*.
  - Nous passons les *arguments* `--silent` et `--show-error` à la commande et ajoutons le suffixe `1>/dev/null` afin de n'afficher que les erreurs - et masquer le contenu des réponses HTTP.

- Faites exactement la même chose en parlant non pas avec le *service HTTP* mais directement avec le *service SGBDR* (c'est malin):
  ```sh
  while true; do
    echo "\n*** Sending message: $url";
    sql="INSERT INTO rel_message (contact_id_source, contact_id_destination, content) VALUES (1, 2, 'Hello')"
    psql -h localhost -p 5432 -U postgres -d micromessenger -c "$sql"
    sleep 3;
  done;
  ```
  - Nous utilisons le *client* `psql` pour nous connecter directement vers le *service SGBDR* (la base de données).
  - Nous mettons l'URL à appeler entre `"` car il contient un espace.

- Comprenez la nécessité des couches de sécurité: *authentification*, *prévention d'attaques*, *cryptage des données transférées*, et surtout: mettre un *Front-end* (ici le *service HTTP*) qui fait front entre l'utilisateur et la base de données (le *service SGBDR*). C'est le *Front-end* qui assure une partie de la sécurité.

- Créez un "bot" qui donne l'heure toutes les 3 secondes (c'est malin):
  ```sh
  while true; do
    url=$(echo "localhost:8080/api/messages/1/2/Salut on est le $(date)");
    url_encoded=$(echo $url | sed 's/ /%20/g');
    echo "\n*** Sending message: $url";
    curl -vv -XPOST "$url_encoded";
    sleep 3;
  done;
  ```
  - Le *protocole* HTTP nous demande d'*encoder* l'*URL*, notamment remplacer les espaces ` ` par `%20` - mais pas que: https://en.wikipedia.org/wiki/Percent-encoding
  - Notez que dans `"Nous somme le $(date)` le `$()` a pour effet d'exécuter la commande bash `date` et de remplacer le tout par le retour de cette commande `date`.

- Faites exactement la même chose en parlant non pas avec le *service HTTP* mais directement avec le *service SGBDR* (c'est malin):
  ```sh
  while true; do
    echo "\n*** Sending message: $url";
    sql="INSERT INTO rel_message (contact_id_source, contact_id_destination, content) VALUES (1, 2, '$(date)')"
    psql -h localhost -p 5432 -U postgres -d micromessenger -c "$sql"
    sleep 3;
  done;
  ```
  - Notez que le service HTTP n'a pas besoin de tourner pour effectuer cette opération. C'est tout naturel: nous parlons directement avec la DB, c-à-d le *service SGBDR*, via `psql`.

- Comprenez que l'*implémentation du service HTTP* (le script bash) n'est pas viable en *production*. Elle a l'avantage d'être ultra-simple dans un but pédagogique. Mais elle est aussi très efficace, mesurez le temps que met une réponse avec beaucoup de données (après le flood de messages):
  - `time curl -i localhost:8080/api/messages` - pour 1 requête (faible charge)
  - `while true; do time curl --silent --show-error localhost:8080/api/messages 1>/dev/null; done` - pour n requêtes (grosse charge), notez que le service HTTP n'arrive pas à répondre à toutes les requêtes !

Votre Misson
-
Vous devez reproduire chez vous ces manipulation, si nécessaire en utilisant le *shell systàme (bash)* du *serveur* `pingouin.heig-vd.ch`, afin d'avoir *les outils* pour effectuer les opérations (le shell `bash` ou `zsh` et les logiciels CLI: `psql`, `ncat` et `curl`).

Vous devez comprendre ce qui se passe, particulièrement ce qui se passe du point de vue du service *SGBDR Postgres*:
- La mise en place de la database (*import* du SQL contenu dans le fichier `.sql`)

- Avoir conscience que le serveur Postgres est un logiciel qui écoute au port `:5432`, ce qui en fait un *service*

- Comprendre que n *clients* peuvent se connecter via le réseau (ou directement via le *socket unix*) et *exécuter* des *instructions SQL*

- Comprendre qu'il existe plusieurs types de *clients PostgreSQL*:
  - Le logiciel `psql`, avec une *interface utilisateur* sous forme de *ligne de commande* (*CLI*)

  - Le logiciel *PgAdmin4*, avec une *interface utilisateur* sous forme *graphique* (*GUI*)

  - Les librairies afin de créer un *client postgres* au sein de code *Java*, *PHP* ou *Python* (utilisé pour monter un *back-end*)
    - ici, notre *service HTTP* écrit en bash, qui utilise simplement la commande CLI `psql`)
    - voici un exemple de librairie en Python: https://www.psycopg.org/psycopg3/docs/basic/usage.html

  - La mécanique des choses et des protocoles:
    - Le *front-end*, c-à-d l'interface utilisateur de l'*application web* µessenger, c-à-d votre nativateur (qui *exécute* la *logique applicative* écrite en *Javscript*) ne peut pas interagir avec les données en *accédant* (en discutant) directement au *service SGBDR*
    - Le code *Javascript* éxécuté passe par un intermédiaire (le *back-end*) qui transforme les *requêtes HTTP* en *requêtes SQL* et transforme les réponses du SGBDR en réponses HTTP contenant les données converties au format JSON à l'attention du code *Javascript* qui va afficher ces données à l'utilisateur en manipulant le contenu *HTML* de la *page web*

- Etre conscient que pour démontrer le fonctionnement global de cette Web App minimaliste, nous sommes passés dans différents domaines:
  - *Données* en SQL/Posgres/MachineLocale sons oublier notre Conceptuel en Diagramme de classe/Relationnel/SQL
  - *Back-end* en Bash/HTTP/SQL/psql
  - *Front-end* en HTML/JS/HTTP/Navigateur

- Nous avons aussi utilisé *différents niveaux* de détail pour nous expliquer ce que se passe (la mécanique des choses). Vous imaginez bien, il ne faut pas apprendre par coeur le *dialogue HTTP* pour l'examen, mais vous devez avoir une idée de quoi il est fait.
  <br>En revanche, pour le dialogue entre `psql` et le *service Postgres*, la seule bonne préparation pour l'examen et de le pratiquer.


---
Si vous n'êtes pas présent à cette séance, il vous est fortement recommendé de la rattraper en communiquant avec vos collègues - une grande quantité de connaissance est transmise par la pratique ce jour-là.
