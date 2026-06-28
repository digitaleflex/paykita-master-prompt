# BACKEND

- Appliquer une validation serveur complète sur toutes les entrées.
- Mettre en place des contrôles d'accès basés sur le rôle et le contexte.
- Journaliser les opérations sensibles et les accès critiques.
- Protéger les erreurs pour ne pas divulguer d'information interne.
- Sécuriser les appels interservices avec authentification mutuelle lorsque possible.
- Isoler les environnements de test, développement et production.
- Prévenir les fuites de données via les caches ou les journaux.
- Chiffrer les secrets et variables sensibles en mémoire et au repos.
- Utiliser des versions de bibliothèques maintenues et patchées.
- Contrôler le modèle de flux de données entre services.
- Implémenter des protections contre la fuite d'informations de configuration.
- Utiliser un mécanisme de circuit breaker pour les appels instables.
- Vérifier les comportements en cas d'échec de service.
- Restreindre les endpoints internes aux réseaux autorisés.
- Auditer les changements de configuration et de déploiement.
- Vérifier le niveau de privilège des processus backend.
- Tester les workflows métiers pour détecter les abus logiques.
- Mettre en place des garde-fous sur les modifications de données sensibles.

