<div align="center">

# 🔑 krbrotator

**Boîte à outils de rotation du mot de passe krbtgt pour Active Directory — CLI + TUI, orchestration fiable, distribuée en un seul script PowerShell autonome.**

![PowerShell](https://img.shields.io/badge/PowerShell-5.1%2B%20%7C%207-5391FE?logo=powershell&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?logo=windows&logoColor=white)
![Single File](https://img.shields.io/badge/Distribution-Single%20File-2ea44f)
![Active Directory](https://img.shields.io/badge/Active_Directory-Kerberos-orange)
![Security Tool](https://img.shields.io/badge/security-defensive-green)
![License](https://img.shields.io/badge/License-MIT-yellow)

<img src="docs/screenshots/01-menu-tui.svg" width="820" alt="krbrotator - menu interactif TUI"/>

</div>

---

> KRBTGT est le compte qui signe/chiffre tous les tickets Kerberos (TGT) d'un domaine AD. Si son hash est compromis, un attaquant peut forger des **Golden Tickets** valides jusqu'à la rotation du mot de passe. La bonne pratique est de faire **deux réinitialisations successives**, espacées de la durée de vie maximale d'un TGT (~10h), pour invalider à la fois la clé courante (N) et la précédente (N-1), qu'Active Directory conserve toutes les deux.

`krbrotator` ne réimplémente pas la logique de réplication AD : il pilote le moteur de référence [`Reset-KrbTgt-Password-For-RWDCs-And-RODCs.ps1` v4.0](https://github.com/zjorz/Public-AD-Scripts) (Jorge de Almeida Pinto) et ajoute par-dessus une couche CLI/TUI, des garde-fous de confirmation, une planification fiable de la 2e rotation, et un reporting exploitable en automatisation.

---

## Sommaire

- [Fonctionnalités](#fonctionnalités)
- [Prérequis](#prérequis)
- [Installation](#installation)
- [Utilisation — mode interactif (TUI)](#utilisation--mode-interactif-tui)
- [Utilisation — mode CLI / automatisation](#utilisation--mode-cli--automatisation)
- [Procédure recommandée](#procédure-recommandée)
- [Double rotation fiable](#double-rotation-fiable)
- [Statuts et codes de sortie](#statuts-et-codes-de-sortie)
- [Architecture](#architecture)
- [Journalisation](#journalisation)
- [Limites connues](#limites-connues)
- [Licence et attribution](#licence-et-attribution)
- [Avertissement](#avertissement)

---

## Fonctionnalités

- **Un seul fichier** (`Invoke-KrbtgtRotation.ps1`, ~1 Mo) — le moteur de rotation est embarqué (Base64) et matérialisé sur disque à l'exécution ; aucune dépendance externe à télécharger séparément.
- **TUI colorée** avec bannière ASCII, menu guidé suivant la procédure recommandée (Info → Canary → Test → WhatIf → Reset → Double Reset), configuration interactive du domaine/scope cible.
- **CLI complète** pour l'automatisation (scheduled task, pipeline CI/CD, monitoring), avec sortie JSON et codes de sortie distincts par type d'échec.
- **Garde-fous de sécurité** : vérification d'élévation, d'appartenance Domain/Enterprise Admins, confirmation par saisie du nom de domaine avant toute action destructive, refus par défaut (fail-closed) en mode non-interactif sans `-Force`.
- **Double rotation fiable** : la 2e réinitialisation est planifiée via une **tâche planifiée Windows** (exécutée en tant que SYSTEM), pas un simple `Start-Sleep` — elle survit à une déconnexion, un redémarrage, ou la fermeture de la session.
- **Détection fine des échecs partiels** : sur un scope multi-cibles (RWDC + RODC), si un seul compte krbtgt échoue à être réinitialisé, le run est explicitement remonté en `PartialFailure` — jamais silencieusement confondu avec un succès complet.
- **Journalisation complète** : transcript PowerShell + archivage des logs du moteur, état de rotation persistant (JSON) consultable depuis le menu.

---

## Prérequis

- Windows PowerShell 5.1+ ou PowerShell 7+
- Exécution **élevée** (administrateur local) sur un poste avec les droits nécessaires dans l'AD (Domain Admins / Enterprise Admins selon le scope)
- Module `ScheduledTasks` disponible (inclus nativement sous Windows) pour la fonctionnalité de double rotation planifiée

---

## Installation

```powershell
git clone https://github.com/ayinedjimi/krbrotator.git
cd krbrotator
Unblock-File .\Invoke-KrbtgtRotation.ps1
```

Aucune autre étape : le moteur embarqué est matérialisé automatiquement au premier lancement dans `Logs\.engine-cache\`.

---

## Utilisation — mode interactif (TUI)

```powershell
.\Invoke-KrbtgtRotation.ps1
```

Lance le menu interactif : configuration du domaine/forêt/scope cible (option `0`), puis exécution guidée de chaque étape de la procédure (options `1` à `8`). Chaque action destructive demande de retaper le FQDN du domaine pour confirmer.

---

## Utilisation — mode CLI / automatisation

```powershell
# Information seule, aucune modification
.\Invoke-KrbtgtRotation.ps1 -Mode Info -DomainFQDN corp.contoso.com

# Vérifier que la réplication AD fonctionne (objet canary jetable)
.\Invoke-KrbtgtRotation.ps1 -Mode Canary -DomainFQDN corp.contoso.com

# Dry-run sur le vrai compte krbtgt
.\Invoke-KrbtgtRotation.ps1 -Mode ProdWhatIf -DomainFQDN corp.contoso.com -Scope AllRWDCsAndRODCs

# Rotation double, fiable, entièrement automatisée
.\Invoke-KrbtgtRotation.ps1 -Mode DoubleReset -DomainFQDN corp.contoso.com -Scope AllRWDCsAndRODCs -Force -NonInteractive -Json
```

Paramètres principaux :

| Paramètre | Description |
|---|---|
| `-Mode` | `Info`, `Canary`, `TestWhatIf`, `TestReset`, `ProdWhatIf`, `ProdReset`, `Monitor`, `DoubleReset` |
| `-DomainFQDN` | FQDN du domaine AD ciblé |
| `-ForestFQDN` | FQDN de la forêt (par défaut = `-DomainFQDN`) |
| `-Scope` | `AllRWDCs`, `AllRODCs`, `SpecificRODCs`, `AllRWDCsAndRODCs` |
| `-RODCList` | Liste des RODC FQDN si `-Scope SpecificRODCs` |
| `-WaitHoursBetweenResets` | Délai entre les 2 resets en mode `DoubleReset` (défaut 10h) |
| `-Force` | Ignore la confirmation interactive — réservé à l'automatisation validée |
| `-NonInteractive` | Aucune invite ; échoue proprement (fail-closed) si une confirmation serait requise sans `-Force` |
| `-Json` | Sortie JSON structurée en plus des logs humains |
| `-EnginePath` | Surcharge optionnelle vers une autre version du moteur (sinon celui embarqué est utilisé) |

`Get-Help .\Invoke-KrbtgtRotation.ps1 -Full` pour la référence complète des paramètres.

---

## Procédure recommandée

À valider en environnement de test avant toute utilisation en production.

1. **Info** — affiche l'état courant (dates de dernier reset, DC découverts), aucune modification.
2. **Canary** — crée un objet AD jetable pour vérifier que la réplication converge sur tous les DC.
3. **Test accounts WhatIf** — simulation sur les comptes `krbtgt_TEST`.
4. **Test accounts Reset** — vraie réinitialisation des comptes de test, pour valider le comportement sans toucher à la production.
5. **Prod WhatIf** — simulation sur le vrai compte krbtgt.
6. **Prod Reset (unique)** — une seule réinitialisation réelle.
7. **Double Reset** — réinitialisation immédiate + planification automatique de la 2e, ~10h plus tard (durée de vie max d'un TGT), pour invalider la clé N-1.

---

## Double rotation fiable

<div align="center">
<img src="docs/screenshots/02-doublereset-run.svg" width="960" alt="krbrotator - garde-fous de confirmation et planification de la 2e rotation"/>
</div>

`-Mode DoubleReset` :

1. Exécute la 1ʳᵉ réinitialisation immédiatement.
2. Si (et seulement si) elle se termine avec le statut `Success` (voir plus bas), enregistre une **tâche planifiée Windows** (`KrbtgtRotation-Phase2-<horodatage>`), exécutée en tant que SYSTEM, qui relance le script avec `-Phase2` au moment calculé.
3. Le script se rappelle lui-même (même fichier), matérialise à nouveau le moteur embarqué si besoin, exécute la 2e réinitialisation, met à jour l'état de rotation, puis **se désinscrit automatiquement** de la tâche planifiée.

Ce mécanisme survit à une fermeture de session, un redémarrage, ou une perte de connexion RDP — contrairement à une simple attente en foreground.

> Pour une fiabilité maximale, créez/vérifiez cette tâche planifiée sur le RWDC détenant le rôle FSMO PDC Emulator.

---

## Statuts et codes de sortie

Chaque exécution moteur est classifiée précisément (pas un simple succès/échec binaire) :

| Statut | Signification |
|---|---|
| `Success` | Mode de reset réel : toutes les cibles du scope ont bien vu leur mot de passe changer |
| `PartialFailure` | Mode de reset réel : au moins une cible a été réinitialisée, au moins une autre non — nécessite une revue manuelle |
| `Failure` | Échec dur (exception, script avorté, ou aucune cible réinitialisée) |
| `Simulated` | Mode WhatIf : aucune modification effectuée, comme attendu |
| `Completed` | Mode Info/Canary/Monitor : exécution terminée sans erreur |
| `Unknown` | Impossible de confirmer l'issue depuis le log — à vérifier manuellement |

Codes de sortie du processus :

| Code | Signification |
|---|---|
| `0` | Succès (`Success`, `Completed`, `Simulated`, `Scheduled`) |
| `1` | Échec des pré-vérifications (élévation, paramètres manquants, moteur introuvable) |
| `2` | Échec moteur (`Failure` ou `PartialFailure`) |
| `3` | Action annulée par l'utilisateur (confirmation refusée ou absente en mode non-interactif) |
| `4` | Statut indéterminé — revue manuelle du log requise |

---

## Architecture

`Invoke-KrbtgtRotation.ps1` embarque le moteur `Reset-KrbTgt-Password-For-RWDCs-And-RODCs.ps1` encodé en Base64 (il contient ses propres here-strings PowerShell, incompatibles avec une simple concaténation littérale). Au démarrage :

1. Le payload est décodé et écrit tel quel dans `Logs\.engine-cache\` (octet pour octet identique à l'original).
2. Il est ensuite invoqué **dans un processus enfant séparé**, exactement comme s'il s'agissait d'un fichier externe.

Ce choix est délibéré : le moteur repose massivement sur des variables de portée `$script:`. L'appeler comme une simple fonction dans le même processus PowerShell (ce qui arrive naturellement en TUI, où plusieurs actions s'enchaînent dans une seule session) ferait fuiter cet état d'un appel à l'autre. L'isolation par processus préserve exactement le même comportement que la version à deux fichiers, dans un seul fichier distribuable.

---

## Journalisation

- `Logs\wrapper_<horodatage>.log` — transcript complet de la session wrapper
- `Logs\engine\` — copie archivée du log du moteur pour chaque exécution
- `Logs\.engine-cache\` — copie matérialisée du moteur embarqué (régénérée à chaque lancement)
- `Logs\rotation-state.json` — état de la dernière rotation (utile pour suivre une `DoubleReset` en cours)

---

## Limites connues

- L'état de rotation (`rotation-state.json`) est global par installation : lancer des rotations sur plusieurs domaines en parallèle depuis le même dossier écrasera l'état du domaine précédent. Utilisez un dossier/`-LogDirectory` distinct par domaine si nécessaire.
- La tâche planifiée de la 2e passe s'exécute sur la machine où `-Mode DoubleReset` a été lancé — pour la fiabilité maximale recommandée par le moteur sous-jacent, lancez-la depuis le RWDC PDC Emulator.
- Une mise à jour du moteur en amont nécessite de refaire l'intégration Base64 (voir les commentaires dans le script), pas un simple remplacement de fichier.

---

## Licence et attribution

Le code d'orchestration (CLI/TUI/planification, tout `Invoke-KrbtgtRotation.ps1` hors moteur embarqué) est sous licence MIT — voir [LICENSE](LICENSE).

Le moteur embarqué est un script tiers de Jorge de Almeida Pinto, distribué selon ses propres conditions (freeware, attribution requise, aucune garantie) — voir [NOTICE.md](NOTICE.md) pour le détail et le lien vers la source originale.

---

## Avertissement

Une rotation krbtgt mal réalisée (notamment sans respecter le délai entre les deux réinitialisations, ou sans validation préalable en environnement de test) peut casser l'authentification Kerberos de tout un domaine. **Testez toujours en pré-production d'abord.** Ce dépôt est fourni "en l'état", sans garantie d'aucune sorte — voir [LICENSE](LICENSE) et [NOTICE.md](NOTICE.md).

---

### Auteur

**AYI NEDJIMI Consultants** — [github.com/ayinedjimi](https://github.com/ayinedjimi)

D'autres outils d'audit et de sécurité Active Directory : [ADauditor](https://github.com/ayinedjimi/ADauditor) · [DelegationAudit-AD](https://github.com/ayinedjimi/DelegationAudit-AD) · [DCSyncAudit-AD](https://github.com/ayinedjimi/DCSyncAudit-AD) · [GoldenTicket-Detector](https://github.com/ayinedjimi/GoldenTicket-Detector) · [ntds-hibp-checker](https://github.com/ayinedjimi/ntds-hibp-checker)
