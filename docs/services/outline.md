# Outline — wiki

La surface de **rédaction** de la documentation. Ce site-ci en est la surface de
**publication** : le pipeline va d'Outline vers Docusaurus, et dans ce sens
seulement.

| | |
|---|---|
| Hôte | LXC 105 `forge`, lancelot, `192.168.1.42` (Docker, port 3001) |
| Image | `outlinewiki/outline:latest` |
| URL | `wiki.home.gabin-simond.fr`, servie par le Traefik du [point d'entrée](../architecture/reseau.mdx#le-point-dentrée-lxc-104) |
| Auth | OIDC Authelia |
| Base | `postgres:16-alpine` + `redis:7-alpine`, réseau `outline` isolé |
| Stockage fichiers | local, `/opt/forge/outline/data` (base : `/opt/forge/outline/db`) |
| Limite mémoire | 512 Mo |
| Sauvegarde | job PBS `backup-lancelot-daily`, 02:30, mode *stop* |

:::info[Sur le LXC 105 depuis le 2026-12-13]
Outline, sa base Postgres et son Redis tournaient sur penny (le Raspberry Pi)
jusqu'au 2026-12-13. Ils vivent désormais avec [Forgejo](forgejo.md) dans le
LXC 105 `forge` sur lancelot. Le point d'entrée (LXC 104) sert `wiki.home`
directement ; le pare-feu Proxmox du LXC 105 n'ouvre le port 3001 qu'à
l'entrée (`192.168.1.40`). Les anciennes données de penny sont gardées jusqu'au
2027-01-13.
:::

## Surveiller la mémoire

Le conteneur tournait à **392 Mo pour une limite de 512** avant que la synchro vers
Docusaurus n'existe. C'est peu de marge : si le pipeline s'ajoute dans le même
conteneur, la limite est à revoir avant que l'OOM killer ne s'en charge.

## Le pipeline vers cette documentation

Décidé le 2026-08-25, à brancher après la bascule Docusaurus. Trois propriétés non
négociables :

- **Sens unique.** Outline écrit, Docusaurus publie. Pas de synchro
  bidirectionnelle.
- **Les fichiers générés sont commités** dans `homelab-doc`. Sinon le contenu
  rédigé dans Outline échappe à `secret-scan-maison`, qui est la seule couverture
  secrets côté Forgejo.
- **Un verrou anti-édition manuelle** : en-tête « généré » plus des empreintes dans
  un manifeste, et la CI échoue si un fichier généré a été édité à la main.

Deux pièges déjà identifiés : les pièces jointes Outline vivent derrière
`/api/attachments.redirect?id=…`, une URL **authentifiée** donc cassée sur un site
public — il faut les télécharger et réécrire les liens. Et les encadrés Outline
sont déjà en syntaxe `:::info`, directement compatible.

:::note[AFFiNE a été évalué et écarté]
Stockage interne BlockSuite/Yjs et non Markdown, API GraphQL sans contrat de
stabilité, pile plus lourde (Node + son propre Postgres + Redis), OIDC
auto-hébergé moins mûr. Pour un besoin de tableau blanc : Excalidraw, pas AFFiNE.
:::
