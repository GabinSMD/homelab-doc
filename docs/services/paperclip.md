# Paperclip — orchestration d'agents IA (retiré)

:::warning[Retiré le 2026-12-16]
En sommeil depuis le 2026-11-23 : le développement passe désormais par des sessions
Claude Code Cloud, lancées et rangées par le pilote, qui livrent seules de l'issue à la PR.
Paperclip ne servait plus et son bug d'authentification Claude n'est pas corrigé en amont.

- Données conservées : sauvegarde PBS **protégée** de la VM 121
  (`vm/121/2026-12-16T01:04:18Z`, VM arrêtée depuis le 23/11, donc complète) et les dumps
  de `/mnt/ssd/backups/paperclip/` (02/11 et 17/11).
- Retirés : VM 121 et son disque de 35 Go, pare-feu de la VM, stockage `penny-vm` et
  export NFS de penny, route statique de penny vers `10.20.0.0/24`, route Traefik et
  passage SNI du point d'entrée, sonde, synchro des issues et reprise automatique,
  anciens volumes Docker de la première installation, secrets de l'inventaire de
  rotation.

La suite décrit le service tel qu'il était.
:::

:::info[Essai de deux semaines depuis le 2026-11-17]
Paperclip revient pour un essai, **plus sur penny** : dans une VM dédiée de galahad
(VM 121, Debian 13, 2 cœurs, 3 Go de RAM), sur le réseau privé `vmbr1` déjà utilisé par
la VM 120. Son disque (35 Go, creux) vit **sur le SSD de penny, par NFS** : l'eMMC de
galahad n'avait que 13 Go libres.

- **Isolement** : le pare-feu Proxmox de la VM interdit toute sortie vers le LAN,
  Tailscale, les plages privées et galahad ; en entrée, seuls le SSH d'administration
  (depuis galahad) et le port de l'interface (depuis penny) passent. Aucun compte n'a de
  `sudo` sans mot de passe, aucune clé ne mène à une autre machine — le compte
  `paperclip-agent` root de la première installation n'est pas reproduit.
- **Accès** : `https://paperclip.home.gabin-simond.fr`, par Traefik et Authelia (2FA)
  sur penny, qui joint la VM par une route statique via galahad. Paperclip n'a toujours
  pas de SSO : son compte local reste une seconde porte, inscription fermée.
- **Version épinglée** : 2026.1106.0 (dernière stable), depuis le 17/11. L'essai a
  démarré sur 2026.916.1, l'image de la première installation ; la 2026.1106.0 pèse
  **5,3 Go compressés, 11,6 Go décompressée** en amd64 (outils d'agents embarqués) et ne
  tenait pas dans le premier disque de 12 Go. Mise à jour faite après sauvegarde (dump de
  la base, archive des données, sauvegarde PBS de la VM) : 95 migrations de base,
  données intactes, agents restés en pause. Pas de mise à jour automatique (Renovate
  l'ignore).
- **Disque sur penny** : penny exporte un répertoire dédié à galahad seul ; Proxmox y
  range le disque de la VM, avec un débit plafonné pour ne pas charger penny. Le revers :
  **penny qui redémarre fige les écritures de la VM** jusqu'à son retour. La VM tolère
  dix minutes de silence du disque ; au-delà, un service de penny, lancé à chaque
  démarrage du serveur NFS, la redémarre (ou la démarre si galahad l'a laissée
  arrêtée).
- **Données** : base et volume restaurés (entreprise, agents, secrets), sans les 482 Mo
  de sauvegardes internes ni la clé SSH de l'ancien compte. Les agents ont été remis
  **en pause** avant le premier démarrage.
- **Sonde quotidienne** : interface, jeton Claude (réponse 200 de l'API), échéance du
  setup-token d'un an (préavis 30 jours), runs aboutis quand des agents sont actifs,
  disque de la VM, montage NFS vu de galahad et place libre de galahad.

Ne jamais cliquer « Connect » / « Reconnect » pour Claude : cela remplace le setup-token
d'un an par un jeton de 8 h. Le remplacement se fait par l'outil
`paperclip-claude-token install` depuis penny.

La suite décrit la première installation (penny, du 29/09 au 02/11) et son retrait.
:::

:::warning[Retiré le 2026-11-02]
Ses agents échouaient en 5 s sans rien produire depuis le **2026-10-02** : le jeton
d'abonnement Claude qu'il utilisait avait expiré, et Paperclip ne sait pas le
renouveler. Personne ne l'a remarqué pendant un mois, alors qu'il coûtait sur penny
~700 Mo de RAM, 20-30 % de CPU et **52 000 lignes de journal par jour**. La
surveillance qu'il assurait est couverte par [Pulse Patrol](pulse.md).

- **Données conservées** : volumes Docker `config_paperclip-db` et
  `config_paperclip-data`, et un dump final de la base
  (`/mnt/ssd/backups/paperclip/paperclip-final-20261102-2046.sql.gz`, 211 tables).
- **Compte hôte `paperclip-agent` neutralisé** : il gardait une clé SSH autorisée et
  une règle `sudo` `NOPASSWD: ALL`, soit un accès root complet. Règle retirée, clé
  retirée, compte expiré, shell `nologin`.
- **Pour le relancer** : reprendre son bloc dans l'historique de
  `docker/docker-compose.yml` et donner à ses agents une **clé API** (couverte par
  les crédits mensuels du plan Team) plutôt qu'un jeton d'abonnement.

La suite de la page décrit le service tel qu'il était.
:::

Orchestration d'agents IA : serveur Node.js et interface React qui pilotent une equipe
d'agents (Claude Code, Codex, Bash, HTTP) avec des objectifs, des budgets et un suivi de
couts. Pose le 2026-09-29.

## Acces

| | |
|---|---|
| URL | `https://paperclip.home.gabin-simond.fr` |
| Host | penny (Docker, reseau dedie `paperclip`) |
| Image | `ghcr.io/paperclipai/paperclip:latest@sha256:a02ac35a…` (index multi-arch) |
| Base | `postgres:17-alpine`, conteneur `paperclip-db`, aucun port publie |
| Auth | Authelia (forwardAuth) **puis** compte local Paperclip |
| Secrets | `PAPERCLIP_AUTH_SECRET`, `PAPERCLIP_DB_PASSWORD` dans `.env.enc` (sops) |

Joignable depuis le LAN sans Tailscale, comme les autres services. Le nom resolvait deja
vers `192.168.1.28` sans qu'aucune entree DNS soit a creer, et un resolveur public ne rend
rien : la resolution reste interne.

**Une seule porte.** Le service a d'abord ete pose avec un port brut sur l'adresse
Tailscale de penny ; il a ete retire lors du passage sous Traefik, pour ne pas laisser
ouverte une entree qui contourne Authelia.

Double ouverture de session — Authelia, puis le compte Paperclip — assumee pour une
console qui pilote des agents executant du code et depensant de l'argent.

:::danger Les agents n'appellent PAS l'API en local par defaut
Affirme a tort ici le 2026-09-30 : « le forwardAuth ne casse aucun battement de cœur,
les agents joignent le serveur en local ». C'etait une supposition. Les agents appellent
`PAPERCLIP_API_URL`, que le demarrage **derive de `PAPERCLIP_PUBLIC_URL`** quand elle
n'est pas fixee — donc leurs requetes ressortaient vers Traefik, donc vers Authelia :
`302` sur tout `/api`, et les deux serveurs MCP tombes en `401`.

Le compose fixe desormais `PAPERCLIP_API_URL: "http://127.0.0.1:3100"`. Les appels
d'agents ne sortent plus du conteneur et la surface publique garde Authelia entiere —
plutot que de percer le proxy pour `/api`, ce qui aurait ouvert l'API au LAN.

**Comment distinguer les deux pannes** : un `401` vient de Paperclip, qui a recu la
requete et refuse faute de jeton. Un `302` vers `auth.home.gabin-simond.fr` vient du
proxy, qui a intercepte avant. Le second signale un probleme de routage, jamais
d'authentification applicative.
:::

Verifie a la bascule : routeur `paperclip@docker` actif avec ses trois intergiciels, et
backend sonde **depuis Traefik** a `HTTP 200`. Un 302 d'Authelia ne dit rien du backend,
il vient du middleware.

:::note Un 403 en sondant par IP est normal
Paperclip verifie l'en-tete `Host` contre son `PAPERCLIP_PUBLIC_URL`. Une sonde par
adresse IP rend donc `403 Forbidden` — c'est son controle d'origine, pas une panne. Avec
`--header="Host: paperclip.home.gabin-simond.fr"` il rend `200`.
:::

## Pourquoi sur penny et pas dans un LXC

Un LXC dedie sur un nœud Proxmox etait le premier choix, pour isoler l'outil des secrets :
penny porte la cle age sops et le `.env` de toute la stack. Le LXC 112 a bien ete cree sur
galahad, avec Docker et Tailscale, puis **detruit**. La mesure a tranche :

- les deux nœuds tournent sur une **eMMC unique de 57,7 Go**, sans disque libre ;
- galahad avait 11 Go de marge, lancelot 6,3 Go ;
- la seule image Paperclip pese **4,63 Go decompressee**, ~7 Go avec Postgres et le
  systeme, avant la moindre donnee.

La premiere extraction a rempli galahad a 91 %. `pct fstrim 112` a rendu 6,1 Go et le nœud
est revenu a 75 % — sans ce TRIM, l'espace libere dans un conteneur ne remonte jamais a
l'hote.

L'isolation est donc au niveau du conteneur. Ce qui la rend acceptable :

- **aucun montage de l'hote**, donc ni la cle age ni le `.env` ne sont visibles ;
- **aucun acces a la socket Docker**, meme pas via `socket-proxy` ;
- **reseau dedie** : Paperclip et sa base ne joignent aucun autre service de la stack.

Le risque qui demeure — les agents peuvent joindre le LAN — etait **identique** dans un
LXC. Le choix ne l'a donc pas aggrave.

## Ecarts par rapport au compose amont

Le depot amont fournit `docker/docker-compose.yml`. Trois ecarts assumes :

| Amont | Ici | Pourquoi |
|---|---|---|
| base publiee sur `5432` de l'hote | aucun port | n'a de sens qu'en developpement |
| mot de passe `paperclip` | engendre, scelle sops | — |
| construction depuis les sources | image publiee, epinglee | le monorepo pnpm fait 293 Mo |

L'epinglage porte sur l'empreinte de l'**index** multi-architecture, verifie comme tel
avant d'etre fige (`application/vnd.oci.image.index.v1+json`) : il resout arm64 sur penny
et amd64 ailleurs. Un digest de manifeste de plateforme aurait casse toute reutilisation.

## Connecter un agent Claude a son abonnement

L'interface propose une commande du genre :

```bash
(export CLAUDE_CONFIG_DIR='/paperclip/instances/default/ai-local-logins/<UUID>' \
  && mkdir -p "$CLAUDE_CONFIG_DIR" && claude auth login)
```

Lancee telle quelle sur son poste, elle echoue avec **« Could not verify the local
subscription »**. Deux raisons, mesurees le 2026-09-30 :

1. **`/paperclip` est un chemin INTERNE au conteneur.** Sur un poste, la commande cree un
   repertoire local que le serveur ne lira jamais. La CLI `claude` est d'ailleurs deja
   presente dans l'image, en `/usr/local/bin/claude`.
2. **Le serveur tourne en `uid 1000` (`node`), pas en root.** Une connexion faite en root
   depose des fichiers que le serveur ne peut pas lire. `docker exec` sans `-u node`
   attaque donc le probleme du mauvais cote.

Un troisieme piege : **l'UUID change a chaque tentative de connexion**. Il faut celui que
l'ecran affiche a cet instant, pas celui d'un essai precedent.

La forme qui marche, depuis penny — **une seule ligne, rien a remplacer** : elle retient
le repertoire de connexion le plus recent, donc celui de l'ecran en cours.

```bash
docker exec -it -u node paperclip bash -lc 'd=$(ls -1dt /paperclip/instances/default/ai-local-logins/*/ | head -1); echo "-> $d"; CLAUDE_CONFIG_DIR="${d%/}" claude auth login'
```

Cliquer « Connect » dans Paperclip **avant** de la lancer, pour que le repertoire vise
soit bien celui de la tentative en cours.

:::caution Ne pas recopier un emplacement entre chevrons
Une commande contenant `<UUID>` collee telle quelle echoue sur
`syntax error near unexpected token` : bash lit `<` comme une redirection. D'ou la forme
ci-dessus, qui n'a aucun emplacement a remplacer.
:::

Le `-it` est indispensable : la CLI affiche un lien puis **attend un code colle**. On
ouvre le lien dans son navigateur, on autorise, on recolle le code. Ensuite, « Connect »
dans l'interface Paperclip.

Pour verifier sans deviner, meme principe :

```bash
docker exec -u node paperclip bash -lc 'd=$(ls -1dt /paperclip/instances/default/ai-local-logins/*/ | head -1); CLAUDE_CONFIG_DIR="${d%/}" claude auth status'
```

`"loggedIn": false` avec `"authMethod": "none"` est exactement ce que Paperclip lit avant
de refuser. Le repertoire existe mais reste **vide** tant que la connexion n'a pas abouti.

## Ce qu'il reste a faire

- **Aucun agent n'est connecte** tant que la procedure ci-dessus n'a pas ete menee a bien.
- **Surveiller la depense.** Le homelab a deja retire un outil d'agents pour cause de bruit
  et de cout. Definir un budget dans Paperclip avant de lancer quoi que ce soit.
- Pas encore de tuile Homepage ni de sonde de disponibilite.

## Exploitation

```bash
cd /mnt/ssd/config/docker
docker compose up -d paperclip-db paperclip   # demarrer
docker compose logs -f paperclip              # journaux
docker compose restart paperclip              # redemarrer
```

Les volumes `paperclip-data` et `paperclip-db` portent l'etat. Les plafonds sont poses :
`mem_limit` 2 Go pour le serveur et 512 Mo pour la base, `pids_limit` 2048 — penny n'a que
7 Go de RAM.
