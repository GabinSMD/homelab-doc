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
2. **Pare-feu Proxmox** : en entrée, seul SSH depuis penny est ouvert. En sortie, tout le réseau local est fermé **sauf le DNS** ; internet reste ouvert (API du modèle, Telegram, mises à jour). Vérifié : penny, l'interface Proxmox et n8n sont injoignables depuis le LXC.
3. **Compte `hermes` sans sudo** : il ne peut modifier ni la mémoire qu'on lui donne, ni les skills partagés.

Pour agir, Hermes propose une marche à suivre, qu'on exécute ou qu'on confie à une session Claude Code.

## La mémoire partagée : format OKF
Hermes connaît le homelab par la **mémoire de travail de Claude Code**, des centaines de faits, décisions et pièges notés au fil des sessions. Elle lui est donnée au format **[Open Knowledge Format](https://github.com/open-knowledge-format/open-knowledge-format) (OKF) v0.3**, une spécification ouverte : un dossier de fichiers Markdown avec une entête YAML, un concept par fichier, un `index.md` comme point d'entrée.

Pourquoi ce format plutôt qu'un export maison :

- **Aucun outil n'est captif** : n'importe quel agent, et n'importe quel humain, lit le même dossier.
- **Le format dit ce qui est périmé** : `status: deprecated` et `superseded_by` marquent un service retiré (Beszel, Firefly, Sucre…) sans effacer l'historique.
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
- **Abonnement Claude dans un outil tiers** : les conditions de Claude Code réservent la connexion par abonnement à Claude Code lui-même et demandent une clé d'API aux produits tiers. Voir la décision sur l'authentification dans l'issue de suivi.
