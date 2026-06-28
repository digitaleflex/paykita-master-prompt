# FRONTEND

- Utiliser le CSP pour bloquer l'exécution de scripts non autorisés.
- Protéger les cookies avec les drapeaux Secure et HttpOnly.
- Implémenter des contrôles anti-CSRF sur les formulaires et actions sensibles.
- Valider et échapper toute entrée utilisateur affichée dans la page.
- Ne pas stocker de secrets ou clés API dans le code frontend.
- Restreindre les origines autorisées via des règles CORS strictes.
- Positionner les données sensibles hors du DOM lorsque possible.
- Utiliser des composants sécurisés pour le rendu de HTML dynamique.
- Protéger les routes client lors de la navigation côté client.
- Éviter l’exposition de modes debug ou de logs en production.
- Protéger les champs de paiement et de KYC sur la page.
- Utiliser des entêtes de sécurité supplémentaires (X-Frame-Options, X-Content-Type-Options).
- Valider les redirections client pour éviter les open redirects.
- Prévenir le clickjacking pour les interfaces sensibles.
- Tester les chargements de ressources tierces et les dépendances frontales.
- Contrôler les accès aux API depuis le navigateur.
- Restreindre les données exposées dans les propriétés HTML et JS.
- Vérifier la robustesse des composants contre l'injection de données.

