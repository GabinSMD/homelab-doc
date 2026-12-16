# n8n — automatisation

:::info[En service depuis le 2026-12-16]
Essai du 2026-11-05 au 2026-12-16 (LXC 112, plage d'essai), concluant : trois workflows sans
aucun échec pendant six semaines. Au passage en service, le LXC a été renuméroté **110**
(sauvegarde PBS puis restauration, même IP), déclaré dans l'IaC, et Alloy y envoie ses
journaux dans Loki. Pas de SSO : l'OIDC de n8n est réservé à la licence payante, Authelia
reste devant.
:::

| | |
|---|---|
| Accès | `https://n8n.home.gabin-simond.fr` (Authelia, puis le compte propriétaire de n8n) |
| Où | LXC 110 `n8n` sur galahad, `192.168.1.39` (IaC : `110-lxc-n8n.tf`) |
| Version | 2.46.6, épinglée par empreinte (mise à jour par Renovate) |
| Compose | `homelab-config/n8n/docker-compose.yml`, déployé dans `/opt/n8n` |
| Sauvegarde | job nocturne `vzdump` de galahad (toutes les LXC) |

## Pourquoi
Premier usage prévu : **un résumé quotidien des notifications mineures**, pour que ntfy ne pousse en direct que ce qui demande une action. C'est la phase 2 du ménage de la supervision.

## Choix de mise en place
- **Pare-feu** : le port 5678 n'est ouvert qu'à penny (Traefik). L'ouvrir au LAN contournerait Authelia.
- **Rien ne sort vers n8n.io** : télémétrie, annonces de version et modèles distants désactivés.
- **Historique d'exécution purgé à 14 jours**, mémoire plafonnée à 1 Go, journaux Docker limités à 3 × 10 Mo.
- **Accès à ntfy** : un compte ntfy dédié `n8n`, limité au sujet `homelab`, authentifié par jeton.

## Clé de chiffrement
La **clé de chiffrement** de n8n (`/opt/n8n/data/config`) protège les identifiants enregistrés dans les workflows. Une copie est dans Vaultwarden (« n8n — clé de chiffrement (LXC 110) ») : sans elle, une restauration rendrait ces identifiants illisibles. Elle ne se tourne pas : la changer rendrait illisibles les identifiants déjà enregistrés.
