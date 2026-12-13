# ntfy — notifications

Toutes les alertes du homelab arrivent ici : `homelab_monitor.sh`, les règles
Grafana, les webhooks PVE et PBS, les sondes de fraîcheur. C'est l'unique canal.

| | |
|---|---|
| Image | `binwiederhier/ntfy:latest` (épinglée par digest) |
| Emplacement | LXC 104 `entree` sur galahad (`192.168.1.40`) — le [point d'entrée](../architecture/reseau.mdx#le-point-dentrée-lxc-104), avec Traefik, Authelia et CrowdSec |
| URL interne | `https://ntfy.home.gabin-simond.fr` — servie directement par le Traefik du LXC 104 (routeur `ntfy@file`) |
| URL publique | `https://entree.tail8850a4.ts.net` (Tailscale Funnel du LXC 104) |
| Écoute | `127.0.0.1:8090` du LXC 104 uniquement |
| Config | `entree/ntfy/server.yml` et `entree/docker-compose.yml` dans `homelab-config` ; routeur Traefik dans `entree/traefik/dynamic/ntfy.yml` |
| Santé | `https://ntfy.home.gabin-simond.fr/v1/health` — c'est ce qu'interroge la pastille de Homepage |
| Topic | `homelab`, `auth-default-access: deny-all`, jeton obligatoire |

## Pourquoi sur le point d'entrée, et plus sur penny

Le serveur ntfy a longtemps tourné sur penny, le Raspberry Pi. Or penny
est justement l'une des machines dont la mort doit être annoncée : une alerte « penny
ne répond plus » ne pouvait pas passer par un serveur qui tournait sur penny. C'est
l'objet de l'issue #288 de `homelab-config` (fermée le 2026-12-10), éprouvé par le test
« penny éteinte » du 2026-12-06.

- **Le 2026-11-24**, un second serveur ntfy est monté sur le point d'entrée.
- **Depuis le 2026-12-07**, tous les émetteurs publient sur le ntfy du LXC 104. L'URL
  interne n'a pas changé ; c'est le Traefik du LXC 104 qui la sert directement.
- **Depuis le 2026-12-10**, le ntfy de penny est **retiré** : conteneur supprimé,
  `ntfy/server.yml` supprimé du dépôt, Funnel Tailscale de penny coupé. L'ancienne URL
  publique `https://penny.tail8850a4.ts.net` ne répond plus.

Les comptes, jetons et droits (`user.db`) ont été recopiés depuis penny : les jetons
des émetteurs et de l'application n'ont pas changé.

## Pourquoi deux URL

C'est le seul service **publiquement** exposé du homelab, et c'est une contrainte,
pas un choix : **les notifications push iOS exigent une URL publique.** Le Funnel
Tailscale du LXC 104 sert exactement ça, et rien d'autre ne passe par là. Il relaie
vers `127.0.0.1:8090` du LXC.

:::danger[`base-url` doit égaler le « Default Server » de l'app]
`base-url` vaut `https://entree.tail8850a4.ts.net`. Si le « Default Server » de l'app
iOS en diffère, l'app s'abonne à un serveur et reçoit des messages signés d'un autre :
les notifications n'arrivent jamais, sans erreur visible. Un téléphone resté sur
l'ancienne URL de penny ne reçoit donc plus rien. Le Funnel refuse par ailleurs tout
domaine personnel — c'est un nom en `.ts.net` ou rien.
:::

## Pour un script qui doit notifier

Passer par l'outil commun [`notif`](../operations/notifications.md#loutil-notif) : il
connaît l'URL, le jeton, le format et le repli. Son URL par défaut, comme celle de
`homelab_monitor.sh`, est `https://ntfy.home.gabin-simond.fr`. Pour un essai à la
main :

```bash
curl -s -H "Authorization: Bearer $NTFY_TOKEN" \
     -H "Title: Sujet" -H "Priority: high" -H "Tags: warning" \
     -d "Le corps du message" \
     https://ntfy.home.gabin-simond.fr/homelab-essai
```

Avant le 2026-12-07, la règle était « toujours `127.0.0.1:8090`, jamais le nom de
domaine », pour qu'une alerte de penny ne dépende ni d'AdGuard, ni de Traefik, ni du
certificat. Cette adresse locale n'existe plus sur penny : les émetteurs dépendent
désormais de la résolution DNS et du Traefik du point d'entrée. Si ntfy est
injoignable, `notif` bascule sur le
[canal de secours](../operations/notifications.md#le-canal-de-secours).

:::warning[Les en-têtes sont en latin-1 strict]
`Title`, `Tags` et `Priority` passent par des en-têtes HTTP. Un caractère
non-latin-1 fait échouer la requête. C'est la raison d'être du relais
`ntfy-relay` (LXC 101), un sidecar Python qui reformate le JSON d'Alertmanager en
en-têtes ntfy — Grafana 12 n'a pas de type de contact ntfy natif.
:::

## Diagnostiquer un flot de notifications

Interroger l'API **avant** de couper quoi que ce soit : le cache retient 24 h et
permet de compter par titre plutôt que de deviner.

```bash
curl -s -H "Authorization: Bearer $NTFY_TOKEN" \
     "https://ntfy.home.gabin-simond.fr/homelab/json?poll=1&since=24h" \
  | jq -r '.title' | sort | uniq -c | sort -rn
```

Sans jeton sous la main, la base de cache donne la même chose, **dans le LXC 104**
(depuis galahad : `pct enter 104`) :

```bash
docker cp ntfy:/var/lib/ntfy/cache.db /tmp/c.db
sqlite3 /tmp/c.db "SELECT count(*) n, title FROM messages GROUP BY title ORDER BY n DESC;"
```

C'est cette requête qui a montré, le 2026-08-26, qu'une seule règle Grafana
orpheline produisait **60 % du trafic du topic** — voir
[règle orpheline](../operations/incidents-recurrents.md#regle-grafana-orpheline-apres-retrait-dun-service).

## Le point aveugle

Tant qu'il vivait sur penny, ntfy tournait **dans le stack qu'il surveillait**. Quand
ce stack tombait, la livraison tombait avec lui : 57 minutes de silence le 2026-08-06.

Depuis son déménagement sur le point d'entrée, la mort de penny ne coupe plus le canal.
Le point aveugle s'est **déplacé**, il n'a pas disparu : si le LXC 104 ou galahad
tombe, ntfy tombe avec eux. Le filet reste le même — un basculement vers Healthchecks
(`/fail`) quand la livraison échoue, un canal qui ne partage pas le destin de ce qu'il
annonce.

## Surveiller le chemin public (`funnel-public-check`)

Timer horaire sur penny depuis le **2026-09-21**. Il ferme un angle mort qui s'était
ouvert trois fois pour trois causes différentes. Depuis le 2026-12-10, il vérifie le
Funnel du point d'entrée, `entree.tail8850a4.ts.net` (avant : celui de penny), et
signale une panne par l'incident `funnel-ntfy`, machine `entree`.

L'iPhone reçoit ses notifications **en deux temps** :

1. ntfy publie une demande de réveil vers `ntfy.sh` — **en sortant**. Ne passe pas par le
   Funnel, marche même si l'ingress est mort.
2. le téléphone vient **chercher** le contenu sur `https://entree.<tailnet>.ts.net`, donc
   par l'anycast public de Tailscale.

Quand l'étape 2 casse, l'utilisateur voit « New message » sans contenu — le symptôme
détaillé dans [ntfy iOS n'affiche que « New message »](../operations/incidents-recurrents.md#ntfy-new-message).
Rien ne le signalait : on l'apprenait en n'arrivant plus à lire une notification. Trois
occurrences, trois causes : fetch anonyme (05/08), NXDOMAIN public (01/09), ingress
décroché (21/09) — et à chaque fois **le canal d'alerte lui-même était la victime**.

### Deux particularités qui changent la conception

**Le Funnel est en anycast.** Le nom rend plusieurs A et le téléphone en tire un au sort.
Le 21/09, `.63` et `.145` rendaient 200 pendant que `.46` échouait systématiquement :
panne **partielle**, chez Tailscale. La sonde teste donc **toutes** les adresses et
n'alerte que si **elles échouent toutes**. Une panne partielle est journalisée, pas
notifiée : elle dégrade sans empêcher, et le bruit quotidien est ce qui tue un canal
d'alerte.

**Il faut résoudre par un résolveur public** (`1.1.1.1` par défaut). En local, MagicDNS
rend l'adresse du tailnet du LXC 104 et on mesurerait le chemin interne — qui marche
toujours. Deux diagnostics ont déjà été invalidés par cette erreur.

### Ce qu'est une réponse saine

`200`, `401` et `403` valent tous **succès** : la requête a traversé le Funnel et ntfy a
répondu. Le `403` (code `40301`) est même la réponse **normale** à une sonde sans
identifiants. L'échec, c'est `000` — TLS ou TCP mort avant toute réponse.

:::note[Limite assumée]
Si le Funnel est totalement mort, la notification que cette sonde envoie arrivera elle
aussi en « New message » illisible. C'est inévitable : ce canal **est** l'objet surveillé.
Elle reste utile pour deux raisons — la bannière seule est déjà un signal (tu sais
désormais ce qu'elle veut dire), et le journal donne la cause immédiatement au lieu d'une
heure d'enquête.
:::

### Quand l'incident `funnel-ntfy` sonne

Le remède de première intention est de **redémarrer `tailscaled` dans le LXC 104** :

```bash
pct enter 104                     # depuis galahad
systemctl restart tailscaled
```

Si le nom ne se résout plus du tout depuis Internet, c'est la panne DNS déjà vue chez
Tailscale : voir [ntfy iOS n'affiche que « New message »](../operations/incidents-recurrents.md#ntfy-new-message).
