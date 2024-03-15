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


Dans notre cas
-
Nous tournons un *SGBDR Postgres version 16* qui possède sa propre *implémentation* fonctionnelle
de gestion de *données relationnelles* et du *language SQL* permettant de les manipuler. Cette implémentation respecte les *standards* de *modèles relationnels* et de *language SQL*.



Exemple minimaliste complet
-
Monter un service de bases de données n'a de sens que si il est utilisé, c'est-à-dire qu'un client s'y connecte pour *consommer ce service*. Votre service SGBDR fait partie d'un tout.

A l'aide d'un exemple minimaliste, nous allons démontrer les composants d'une Webapp et les interactions qu'il existe entre eux.

Votre serviteur va vous faire la démo d'une App Web: https://github.com/damiencorpataux/infradon1/tree/main/examples
<br><br>![Good Grade architecture](https://raw.githubusercontent.com/wiki/damiencorpataux/infradon1/img/goodgrade-architecture.drawio.png)

Donc, un client peut faire partie d'un service consommé par un autre service (chaîne de couples clients-serveur), comme dans les [applications d'exemple](https://github.com/damiencorpataux/infradon1/tree/main/examples) que nous avons vues:

Dans le *diagramme de composants* ci-dessous nous avons:
- En **bleu**: les *composants client*
- En **rouge**: les *composants serveur*
- La chaine client-serveur:
  <br>*Client HTTP* (naviageur) ↔ *Service HTTP* / psql (serveur web) ↔ *Service SGBDR* (base de données)
- L'existence des couples client-serveur *DNS* et *DHCP* (ceci est hors scope de l'Application: ce sont des services internet fondamentaux, utilisé partout et tout le temps)
- Le *service HTTP* qui est en fait le *backend* (Controller: ici un script bash) faisant le lien entre
  - le *frontend* (View, du JS/HTML chargé dans le naviageur)
  - et le *service SGBDR* (Model, exprimé en SQL)

Prenons le temps d'expérimenter le dialogue client-serveur en mode "bas-niveau", nous pouvons:
- Faire une requête SQL en CLI:
  <br>`psql -h localhost -p 5432 -U postgres -d micromessenger -c "SELECT * FROM view_contacts"`
- Faire une requête HTTP en CLI, avec le client HTTP `curl`:
  <br>`curl -v http://perdu.com/`
- Faire une requête HTTP en CLI, à la main avec un terminal, par exemple `telnet`:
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
- Observer que, lorsque nous tappons `perdu.com` dans la barre d'adresse d'un navigateur, il se passe plein de choses que le navigateur fait pour nous (couche d'automatisation) !

- Voir comment le schéma d'un cycle d'une requête illustre ce qui ce passe ci-dessus:
  ![Cycle d'une requête](img/client-server-request-cycle.drawio.png)


Si vous n'êtes pas présent à cette séance, il vous est fortement recommendé de la rattraper en communiquant avec vos collègues - une grande quantité de connaissance est transmise par la pratique ce jour-là.
