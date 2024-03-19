Exercices à préparer
-
Pour cette séance, vous avez eu des exercices à prépaper:
<!-- 
### 01-contacts
 -->

### 02-micromessenger

Vous faites partie de la team DB d'un projet de messagerie et vous reçevez une implémentation SQL produite par la team Conception. Le Product Owner vous transmet les souhaits de la team Produit.

- Commencez un peu par regarder les erreurs, oublis ou ce qui peut être amélioré.

- Transformez la déclaration de la table `contact` pour déclarer la *colonne* `status_id` en tant que `FOREIGN KEY` en une ligne

- Il est décidé qu'il ne peut pas y avoir de doublon dans les valeurs de la colonne `name` de la table `contact`, et ceci de manière *case-insensitive* - c'est-à-dire que les valeurs `Alice` et `alice` sont considérées comme doublons
<br>Modifiez la colonne concernée en conséquence

- Faites en sorte que la vue `view_contacts` retourne les contacts par ordre alphabétique sur le nom du contact

- Faites en sorte que, lors de la création d'un contact, une colonne `creation` contienne le `TIMESTAMP` du moment de la création du contact

- Faites en sorte qu'un message puisse être envoyé à tout le monde

- De la part du Product Owner, vous n'avez pas reçu de précision concernant la possibilité d'envoyer un message à soi-même, que faites-vous ?

- Ajoutez la notion de groupe dans le modèle de données, et créez la `VIEW view_group_messages` qui fait le joint entre les messages, les groups, les contacts et status
  - Elaborez 2 modèle différentes d'implémenter cette fonctionnalité dans le modèle de données

- Ajoutez la notion de status de message en créant la `TABLE message_status` comme catalogue pour contenir le jeu de status possibles (received, read, deleted, etc.), et modifiez les vues `view_messages` et `view_group_messages` afin d'inclure le status des messages

- L'équipe marketing demande de stocker l'historique des status des contacts. Modifiez le modèle de données en conséquence, et assurez-vous que les vues `view_contacts` et `view_messages` pour qu'elle donnent le même résultat qu'avant la modification (c'est-à-dire le status actuel de chaque contact)

- Ajoutez la colonne `contact.last_seen` et faites en sorte que, lors d'un `INSERT INTO rel_message`, le champs `last_seen` du `contact` concerné par la valeur du champs `contact_id_source` soit `UPDATE`é avec `CURRENT_TIMESTAMP`.

### 03-goodgrade

- Ajoutez le possibilité d'avoir des groupes de notes, ces groupes étant pondérés entre eux - selon le même principe que la pondération des notes entres elles au sein d'un même module