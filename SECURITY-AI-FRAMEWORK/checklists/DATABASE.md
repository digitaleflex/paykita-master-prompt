# DATABASE

- Chiffrer les données sensibles au repos et utiliser des clés gérées de manière centralisée.
- Utiliser des requêtes paramétrées ou ORM pour éviter les injections SQL.
- Appliquer le principe du moindre privilège aux comptes de base de données.
- Segmenter les bases de données par environnement et par domaine de données.
- Protéger les sauvegardes avec chiffrement et contrôle d'accès strict.
- Utiliser des connexions réseau sécurisées (TLS) pour accéder à la base.
- Restreindre les accès aux bases de données à des réseaux de confiance.
- Auditer et journaliser les requêtes sensibles.
- Éviter le stockage de secrets en clair dans les colonnes de données.
- Vérifier l'intégrité et la cohérence des index et des schémas.
- Appliquer des contrôles de débit pour limiter les opérations intensives.
- Utiliser la rotation des certificats et des credentials de DB.
- Ne pas exposer les interfaces de gestion de base au public.
- Scanner les privilèges et les comptes inactifs régulièrement.
- Protéger les informations de schéma et métadonnées exposées.
- Séparer les transactions de gestion des transactions utilisateur lorsque pertinent.
- Tester les sauvegardes/restaurations, y compris leur sécurité.
- Réviser les politiques de rétention et anonymisation des données.

