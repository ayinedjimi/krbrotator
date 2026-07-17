# Analyse des scripts de rotation du compte KRBTGT

Téléchargés le 2026-06-04 dans `C:\krbrotate\scripts\`.

## Contexte
Le compte **krbtgt** détient la clé qui signe/chiffre tous les tickets Kerberos (TGT) d'un
domaine AD. Si son hash est compromis, un attaquant peut forger des **Golden Tickets**
valides jusqu'à la rotation du mot de passe. Bonne pratique : **2 réinitialisations
successives** (espacées de la durée de vie max d'un TGT, ~10 h) pour invalider l'historique
(`N` et `N-1`), car AD conserve les 2 dernières clés.

---

## Les fichiers récupérés (2 lignées)

### Lignée A — Microsoft / Jared Poeppelman (« Reset-KrbtgtKeyInteractive »)
| Fichier | Source | Version | Lignes |
|---|---|---|---|
| `mubix_Reset-krbtgt.ps1` | gist mubix (copie TechNet originale) | **v1.4** | 445 |
| `MS_New-KrbtgtKeys_v1.ps1` | github.com/microsoftarchive/.../v1 | **v1.7** | 522 |

- Auteur : Jared Poeppelman (Microsoft). Script officiel publié en 2015 (TechNet Gallery,
  aujourd'hui archivé/retiré).
- Mécanique : `Set-ADAccountPassword -Identity krbtgt -Reset` avec mot de passe aléatoire
  (22 à 32 caractères, AD le remplace de toute façon par une valeur aléatoire en interne).
- Réplication forcée et vérifiée via **`repadmin.exe /replsingleobj`** ; connectivité
  testée via **`rpcping.exe`**.
- Limite connue : **dépend de la langue anglaise** (parse la sortie texte de repadmin/rpcping).
- Réinitialise **une seule fois** par exécution (à relancer pour la 2e rotation).

### Lignée B — Jorge de Almeida Pinto (MVP) « Reset-KrbTgt-Password-For-RWDCs-And-RODCs »
| Fichier | Source | Version | Lignes |
|---|---|---|---|
| `MS_New-KrbtgtKeys.ps1` | github.com/microsoftarchive (master) | ancienne (~v2/v3) | 3731 |
| `zjorz_Reset-KrbTgt-Password-For-RWDCs-And-RODCs.ps1` | github.com/zjorz/Public-AD-Scripts | **v4.0 (2026-04-06)** | 10886 |

- **Script de référence actuel, activement maintenu** (dernière maj avr. 2026).
- N'utilise PAS repadmin.exe/rpcping.exe → indépendant de la langue. Réplication via API
  LDAP native : `rootDSE.Put("replicateSingleObject", ...)` (+ option `:SECRETS_ONLY`).
- Gère **RWDC et RODC** (clés krbtgt spécifiques par RODC).
- Plusieurs **modes d'opération** (paramètre `-modeOfOperation`) :
  - `infoMode` — affiche infos sans rien changer
  - `simulModeCanaryObject` — teste la réplication avec un objet « canary » jetable
  - `simulModeKrbTgtTestAccountsWhatIf` / `resetModeKrbTgtTestAccountsResetOnce` —
    s'entraîne sur des **comptes de test** (krbtgt_TEST) sans toucher la prod
  - `simulModeKrbTgtProdAccountsWhatIf` — simulation sur le vrai compte (dry-run)
  - `resetModeKrbTgtProdAccountsResetOnce` — **vraie** réinitialisation (1 fois)
  - `monitorForGoldenTicket` — surveillance Golden Ticket
- Crée des comptes de test et objets canary, attend/vérifie la convergence de réplication
  sur tous les DC, journalise et peut envoyer un rapport mail.

---

## Recommandation
- **Production / usage actuel : `zjorz_Reset-KrbTgt-Password-For-RWDCs-And-RODCs.ps1` (v4.0)**.
  Le plus complet, sûr (modes simulation/test/canary), multilingue, prend en charge RODC.
- Les scripts Microsoft (lignée A) restent un bon référentiel historique/pédagogique mais
  sont archivés, mono-rotation et dépendants de la langue anglaise.

## Procédure type (à valider sur un environnement de test d'abord)
1. `infoMode` puis `simulModeCanaryObject` → vérifier la réplication.
2. `resetModeKrbTgtTestAccountsResetOnce` → s'entraîner sur comptes de test.
3. `simulModeKrbTgtProdAccountsWhatIf` → dry-run sur le vrai compte.
4. `resetModeKrbTgtProdAccountsResetOnce` → 1re rotation.
5. Attendre la durée de vie max d'un TGT (~10 h) + convergence réplication.
6. Relancer `resetModeKrbTgtProdAccountsResetOnce` → 2e rotation (invalide N-1).

> ⚠️ À tester en pré-prod. Une rotation mal réalisée (sans attendre la réplication entre
> les 2 resets) peut casser l'authentification Kerberos du domaine.
