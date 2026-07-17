# Changelog

## v1.0.0 - 2026-07-17

Première version publique.

- Wrapper CLI + TUI complet autour du moteur `Reset-KrbTgt-Password-For-RWDCs-And-RODCs.ps1` v4.0.
- Menu interactif avec bannière ASCII, procédure guidée en 8 étapes.
- Garde-fous de sécurité : vérification d'élévation, d'appartenance Domain/Enterprise Admins, confirmation par saisie du FQDN du domaine, fail-closed en mode non-interactif.
- Double rotation fiable via tâche planifiée Windows (survit à une déconnexion/redémarrage).
- Classification fine des résultats (`Success`, `PartialFailure`, `Simulated`, `Completed`, `Failure`, `Unknown`) — les échecs partiels sur un scope multi-cibles ne sont plus jamais confondus avec un succès complet.
- Distribution en un seul fichier : le moteur est embarqué (Base64) et matérialisé à l'exécution dans un processus enfant isolé.
- Sortie JSON et codes de sortie distincts pour l'automatisation/monitoring.
