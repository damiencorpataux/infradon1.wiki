Une infrastructure de données constitue un service destiné à être consommée par un ou plusieurs clients. Ce peut être le client PgAdmin4 ou `psql`, ou un autre service qui a besoin des données stockées en BD pour faire son travail (c-à-d fournir une réponse aux requêtes qu'il reçoit).

Donc, un client peut faire partie d'un service consommé par un autre service (chaîne de couples clients-serveur), comme dans les [applications d'exemple](https://github.com/damiencorpataux/infradon1/tree/main/examples) que nous avons vues:
<br><br>![Composants d'un Application Web](img/goodgrade-architecture.drawio.png)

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
  <br>`curl -v http://www.google.com/`
- Faire une requête HTTP en CLI, à la main avec un terminal, par exemple `telnet`:
  ```
  telnet www.google.com 80
  ```
  ```
  Trying 172.217.168.46...
  Connected to google.com.
  Escape character is '^]'.
  GET / HTTP/1.1
  HTTP/1.1 200 OK
  Date: Thu, 14 Mar 2024 12:40:25 GMT
  Expires: -1
  Cache-Control: private, max-age=0
  Content-Type: text/html; charset=ISO-8859-1
  ... tous les headers HTTP

  3bbd
  <!doctype html><html itemscope="" itemtype="http://schema.org/WebPage" lang="de-CH">
  ... tout le contenu HTML/JS de la page web
  ```
- Observer que, lorsque nous tappons `www.google.com` dans la barre d'adresse d'un navigateur, il se passe plein de choses que le navigateur fait pour nous (couche d'automatisation) !

- Voir comment le schéma d'un cycle d'une requête illustre ce qui ce passe ci-dessus:
  ![Cycle d'une requête](img/client-server-request-cycle.drawio.png)
