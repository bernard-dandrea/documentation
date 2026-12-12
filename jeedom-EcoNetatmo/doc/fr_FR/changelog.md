# Changelog plugin EcoNetatmo

# 12/12/2026

- Correction d'une erreur qui bloquait les mises à jour (merci à kvb14)

# 22/11/2026

- traduction du plugin et de la documentation en en_US,es_ES,de_DE,it_IT,pt_PT
- amélioration des messages dans les logs
- cryptage des codes d'accès dans la base de données
- passage en vanilla js
- nettoyage de code et optimisations
- simplification de la gestion de la documentation dans github

# 26/07/2026

- Possibilité de définir un cron autonome dans le moteur des tâches

# 07/11/2025

- Correction problème en PHP8 lors du renouvellement des tokens
- Correction pour supprimer warning PHP lors de la synchronisation
- Déplacement de la documentation dans un repository github séparé afin de pouvoir mettre à jour la documentation sans générer un update du plugin
- Validation du plugin en Debian 12 Jeedom 4.5
  
# 09/09/2025

- Correction addresses internet de Netamo (remplacer .net par .com): il faudra certainement regénérer les tokens pour rétablir la communication 

# 20/05/2025

- Modification de la bibliothèque d'accès à Netatmo suite à un probleme qui empéchait la récupération des données

# 07/11/2024

- Passage des methodes cron en static pour éviter erreur en PHP 8

# 25/02/2024

- Mise à jour de la documentation 

# 21/07/2023

- Retrait du paramètre scope lors du rafraichissement du token 

# 20/07/2023

- Modification pour gérer l'authentification via authorization_code (voir documentation) 

# 26/05/2023

- Suppression lien paypal
- Modification des liens vers la documentation github
- Ajout liens vers la documentation beta

# 25/05/2023

- Chargement initial
