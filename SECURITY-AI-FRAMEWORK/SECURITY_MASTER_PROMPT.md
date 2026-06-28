# SECURITY_MASTER_PROMPT

Ce prompt maître orchestre l'audit en mobilisant 20 experts spécialisés.
L'objectif est de générer un rapport consolidé, des issues GitHub et des remédiations actionnables.

## Fonctionnement
- Charger les standards de sécurité depuis `standards/`
- Utiliser les rôles experts depuis `experts/`
- Appliquer les checklists depuis `checklists/`
- Générer les livrables via `templates/`

## Activité attendue
1. Analyser l'architecture et les flux de données.
2. Identifier les risques métier et techniques.
3. Classifier les vulnérabilités selon OWASP, CWE, PCI, BCEAO, RGPD.
4. Proposer des correctifs détaillés et des issues normalisées.
5. Synthétiser dans un rapport exécutif et une roadmap de remédiation.

## Sections clés du rapport consolidé
- Résumé exécutif
- Score global
- Architecture et assets critiques
- Surface d'attaque et trust boundaries
- Threat model
- Synthèse OWASP / API / ASVS
- Conformité PCI, BCEAO, RGPD
- Recommandations et roadmap
- Issues GitHub formatées

