# API

- Exiger une authentification forte pour toutes les routes API.
- Valider l'autorisation objet et fonction pour chaque point de terminaison.
- Appliquer une stratégie de rate limiting par utilisateur, IP et client.
- Valider strictement les schémas JSON et les types des paramètres.
- Bloquer les méthodes HTTP non supportées et retour 405.
- Utiliser des identifiants opaques ou UUID pour les ressources sensibles.
- Masquer les champs sensibles dans les réponses API.
- Journaliser les accès et les tentatives d'accès non autorisées.
- Utiliser HTTPS partout et refuser les connexions non chiffrées.
- Implémenter la protection contre les injections de requête et commandes.
- Détecter et bloquer les attaques de masse de requêtes ou burst.
- Valider et normaliser les chemins et paramètres de requête.
- Exiger des en-têtes anti-forgery pour les endpoints sensibles.
- Limiter la taille des requêtes et des fichiers uploadés.
- Contrôler l'exposition des métadonnées de système et de service.
- Utiliser des scopes ou claims JWT pour l'accès intermédiaire.
- Séparer les APIs publiques des APIs internes.
- Documenter précisément les erreurs et ne pas exposer d'informations sensibles.

