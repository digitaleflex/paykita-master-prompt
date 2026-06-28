# WEBHOOK

- Vérifier systématiquement les signatures ou les hachages HMAC du payload.
- Utiliser des secrets dédiés et les renouveler périodiquement.
- Valider que chaque webhook est idempotent ou rejecte les duplications.
- Appliquer un filtre strict sur les sources IP/Domaines autorisés.
- Empêcher l'exposition de endpoints webhook non documentés.
- Restreindre la portée du webhook aux données nécessaires.
- Protéger les endpoints avec un mécanisme de type secret partagé.
- Implémenter des contrôles d'authentification si le webhook est interne.
- Prévenir le replay des payloads grâce à des nonces ou timestamps.
- Valider la structure et le contenu des données reçues.
- Ne pas exécuter de données non validées dans un système d’ordres ou de paiement.
- Journaliser les événements webhook et les erreurs de traitement.
- Testez les webhooks sur des environnements non productifs avant production.
- Utiliser un délai de traitement raisonnable et des retries contrôlés.
- Gérer correctement les erreurs côté émetteur et récepteur.
- Vérifier l'absence de redirections non autorisées dans les callbacks.
- Protéger les points de terminaison contre les attaques DDoS légères.
- Mettre en place une stratégie de conformité pour les données reçues.

