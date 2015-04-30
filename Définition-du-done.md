Une tâche est qualifiée de 'done' si elle respecte les critères suivants:
- Taux de couverture des tests unitaires >= 70%
- Qualité du code >= 85%
- Revue de code
- Pas d'erreurs critiques ou bloquantes
- Moins de 3 erreurs majeures

User story #1: en tant qu'admin/mod, je peux ajouter un produit
- Être capable d'ajouter un produit avec tous ses champs
- Envoyer un message d'erreur en cas de saisie erronée et annuler l'ajout

User story #2: en tant qu'admin/mod, je peux ajouter un client
- Être capable d'ajouter un client avec tous ses champs
- Envoyer un message d'erreur en cas de saisie erronée et annuler l'ajout

User story #3: en tant qu'admin, je peux ajouter un admin/mod
- Être capable d'ajouter un admin/mod avec tous ses champs
- Envoyer un message d'erreur en cas de saisie erronée et annuler l'ajout

User story #4: en tant qu'admin/mod, je peux afficher le détail d'un produit
- Être capable d'afficher tous les champs d'un produit selon son ID

User story #5: en tant qu'admin/mod, je peux afficher le détail d'un admin/mod/client
- Être capable d'afficher tous les champs d'un admin/mod/client selon son ID

User story #6: en tant qu'admin/mod, je peux rechercher un ou plusieurs produits
- Pouvoir rechercher selon les critères suivants:
Nom de produit
Nom de l'article
Prix
Quantité
Nom de catalogue
- 0 résultat renvoyé en cas de mauvaise saisie
- Afficher le résultat de la recherche (nom, ref, prix, qté)
- Pouvoir accéder au détail d'un produit

User story #7: en tant qu'admin/mod, je peux supprimer un produit
- Vérifier que le produit n'est plus présent en BDD

User story #8: en tant qu'admin/mod, je peux modifier un produit
- Être capable de modifier les champs modifiables d'un produit
- Envoyer un message d'erreur en cas de saisie erronée et annuler la modification

User story #9: en tant qu'admin/mod, je peux modifier un client
- Être capable de modifier les champs modifiables d'un client
- Envoyer un message d'erreur en cas de saisie erronée et annuler la modification

User story #10: en tant qu'admin, je peux modifier un admin/mod
- Être capable de modifier les champs modifiables d'un admin/mod
- Envoyer un message d'erreur en cas de saisie erronée et annuler la modification

User story #11: en tant qu'admin/mod, je peux rechercher un ou plusieurs admin/mod/clients
- Pouvoir rechercher selon les critères suivants:
Nom
Prénom
Email
Login
Type (admin, client ou mod)
- 0 résultat renvoyé en cas de mauvaise saisie
- Afficher le résultat de la recherche (nom, prénom, email, login, type)
- Pouvoir accéder au détail d'un admin/mod/client

User story #12: en tant qu'admin/mod, je peux supprimer un client
- Vérifier que le client n'est plus présent en BDD

User story #13: en tant qu'admin, je peux supprimer un admin/mod/client
- Vérifier que l'admin/mod/client n'est plus présent en BDD






