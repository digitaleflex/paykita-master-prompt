# AUTH

- Définir une politique de mot de passe forte (longueur minimale, variations de caractères).
- Exiger une authentification multifactorielle pour les comptes sensibles et administratifs.
- Verrouiller ou ralentir les tentatives de connexion après échecs répétés.
- Chiffrer les mots de passe avec Argon2, bcrypt ou PBKDF2.
- Protéger les jetons d'authentification en HttpOnly et Secure pour les cookies.
- Expirer les sessions inactives et les jetons de rafraîchissement.
- Forcer la ré-authentification pour les actions critiques.
- Valider et limiter le flux de réinitialisation de mot de passe.
- Utiliser une double vérification pour l'inscription de nouveaux comptes.
- Empêcher la réutilisation de mots de passe anciens.
- Gérer les sessions concurrentes et offrir une révocation utilisable.
- Stocker les secrets de façon sécurisée dans un vault ou gestionnaire de secrets.
- Protéger les endpoint d'authentification contre le CSRF.
- Utiliser des en-têtes d'authentification standardisés (Bearer, API key).
- Vérifier la validité et l'intégrité des JWT signés.
- Isoler les privilèges d'administrateur et limiter l'accès en UX.
- Consigner les changements d'authentification et d'élévation de privilèges.
- Auditer régulièrement les configurations et les règles de session.

