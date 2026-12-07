# Hermes Agent (essai)

:::info[En essai depuis le 2026-12-01]
Agent IA open source ([Hermes Agent](https://hermes-agent.nousresearch.com/), Nous Research, licence MIT), joignable depuis le téléphone. À la fin de l'essai, soit il devient un vrai service (IaC, Alloy, sauvegarde dédiée), soit il est retiré avec le guide [Retirer un service](../guides/retirer-service.md).
:::

| | |
|---|---|
| Accès | Messagerie (Telegram), réservé au seul compte de l'administrateur |
| Où | LXC 113 `hermes` sur galahad, `192.168.1.41` |
| Installation | script officiel, sous un compte `hermes` sans sudo |
| Réglages | `homelab-config/hermes/` (`reglages.sh`, skills, copie du pare-feu) |
| Sauvegarde | job nocturne `vzdump` de galahad (toutes les LXC) |

## Pourquoi
Claude Code travaille sur l'infra depuis penny, mais seulement quand on ouvre une session. Hermes est l'assistant qu'on interroge à tout moment depuis le téléphone (« pourquoi lancelot a-t-il redémarré en août ? », « comment j'avais réglé le SSD ? »). Il ne remplace pas Claude Code : il ne **fait** rien sur l'infra.

## Lecture seule sur l'infra : comment c'est garanti
On ne se repose pas sur une consigne donnée au modèle. La lecture seule est imposée à trois niveaux :

1. **Aucun identifiant** sur le LXC : ni clé SSH vers les autres machines, ni jeton d'API du homelab.
2. **Pare-feu Proxmox** : en entrée, seul SSH depuis penny est ouvert. En sortie, **liste blanche** : le DNS local, l'API Anthropic et Telegram, rien d'autre, en IPv4 comme en IPv6. Raison : un agent qui a la mémoire du homelab, qui reçoit des messages de l'extérieur et qui peut sortir sur internet a tout ce qu'il faut pour faire fuiter cette mémoire. Les outils web, navigateur et image sont aussi retirés.
3. **Compte `hermes` sans sudo** : il ne peut modifier ni la mémoire qu'on lui donne, ni les skills partagés.

Pour agir, Hermes propose une marche à suivre, qu'on exécute ou qu'on confie à une session Claude Code.

## Sa place à côté de Vigie et de Claude Code
Trois outils, trois rôles qui ne se chevauchent pas :

| | Rôle | Pouvoir d'agir |
|---|---|---|
| **Hermes** | **Discuter et proposer** : répondre depuis la mémoire, réfléchir, rédiger, apprendre des skills | Aucun |
| **Vigie** | **Décider** : la tour de contrôle des projets, où l'administrateur valide les PR, répond aux questions bloquantes et lance du travail | Celui que l'administrateur exerce |
| **Pilote et sessions Claude Code** | **Exécuter** : le pilote enchaîne les sessions selon les ordres validés, les sessions codent | Délimité par les règles du dépôt et la CI |

Pourquoi ne pas tout confier à Hermes, qui est le plus agréable à utiliser :

- **Sécurité** : c'est la pièce la plus exposée (messages entrants, skills qu'il réécrit lui-même). Lui donner des droits d'écriture, c'est permettre à un message piégé ou à un skill mal appris d'agir sur l'infra.
- **Fiabilité** : le pilote est du code déterministe testé en CI ; un modèle de langage se trompe (première évaluation : 72,5 %).
- **Coût** : le pilote ne consomme aucun token, les sessions passent par l'abonnement ; Hermes est facturé à l'appel.
- **Disponibilité** : Vigie reste joignable quand le homelab est en panne, Hermes non.

Évolution possible si l'essai est concluant : Hermes **lit** l'état de Vigie pour répondre à « qu'est-ce qui m'attend ? », et peut **déposer une proposition** dans la file de Vigie, que l'administrateur valide. Jamais d'action directe.

La personnalité d'Hermes (`hermes/SOUL.md`) le dit explicitement, et seuls 4 des skills fournis restent actifs : les autres (mail, agenda, Obsidian, GitHub, web…) lui faisaient promettre des accès qu'il n'a pas.

## La mémoire partagée : format OKF
Hermes connaît le homelab par la **mémoire de travail de Claude Code**, des centaines de faits, décisions et pièges notés au fil des sessions. Elle lui est donnée au format **[Open Knowledge Format](https://github.com/open-knowledge-format/open-knowledge-format) (OKF) v0.3**, une spécification ouverte : un dossier de fichiers Markdown avec une entête YAML, un concept par fichier, un `index.md` comme point d'entrée.

Pourquoi ce format plutôt qu'un export maison :

- **Aucun outil n'est captif** : n'importe quel agent, et n'importe quel humain, lit le même dossier.
- **Le format dit ce qui est périmé** : `status: deprecated` et `superseded_by` marquent un service retiré ou un chantier abandonné sans effacer l'historique.
- **Le format dit qui a écrit et qui a vérifié** : `generated` et `verified` distinguent ce que l'agent a noté de ce qu'un humain a confirmé. Aujourd'hui tout est « non vérifié », et c'est la vérité.

### Le circuit
```
mémoire de Claude Code (penny, format imposé par Claude Code, jamais modifiée)
   │  memoire-okf-export.py, toutes les heures (timer systemd)
   ▼
bundle OKF  /mnt/ssd/memoire-okf   (dépôt git local : historique des changements)
   │  rsync, clé SSH limitée par rrsync à l'écriture dans /srv/memoire
   ▼
LXC 113 : /srv/memoire  →  skills « okf-consume » (officiel) + « memoire-homelab »
```

- Un souvenir qui **ressemble à un secret** n'est pas publié : le passage échoue et se voit. Les secrets vivent dans Vaultwarden.
- `guardrail-liveness` surveille le témoin de l'export : sans lui, Hermes répondrait avec une mémoire figée sans le savoir.
- Pour marquer un souvenir périmé, on ajoute `status: deprecated` (et `superseded_by`) **dans la source** : le bundle est régénéré, ne jamais l'éditer.

## Pièges rencontrés à l'installation
- **`pct create` échoue en « Read-only file system »** sur `/etc/pve` dans une session SSH : c'est le confinement voulu de sshd, pas un problème de quorum. Passer par `sudo nsenter -t 1 -m -- pct create …`.
- **Mémoire native de Hermes minuscule** (`MEMORY.md` limité à environ 2 200 caractères, aucun moyen de la pointer ailleurs). La mémoire partagée passe donc par un skill, pas par la mémoire de Hermes.
- **Abonnement Claude dans un outil tiers** : les conditions de Claude Code réservent la connexion par abonnement à Claude Code lui-même et demandent une clé d'API aux produits tiers. Décision : une clé d'API dans un espace de travail dédié, avec un plafond de dépense mensuel. Sonnet pour la conversation, Haiku pour les tâches de fond.
- **Hermes installe ses paquets Python à la demande** (le client Anthropic au premier appel, celui de Telegram au démarrage de la passerelle), ce que la liste blanche bloque. Ouvrir le pare-feu ne suffit pas : la passerelle déjà lancée continue d'échouer. Il faut la redémarrer pendant la fenêtre, avec un délai de téléchargement allongé (`UV_HTTP_TIMEOUT=120`), puis refermer. Même chose à chaque `hermes update`.
