# Lab 00 : Infrastructure du laboratoire

**Statut :** ✅ terminé (décembre 2026)  ·  **Durée réelle :** plusieurs séances  ·  **Cadres :** NIST CSF 2.0, CIS Controls v8, SOC 2

## Contexte

Nordel Conseil inc. (entreprise fictive) est une PME québécoise de 45 employés qui édite PaieNord, un logiciel de paie infonuagique. Son réseau a grandi sans plan : serveurs et portables des stagiaires partagent le même réseau. Mandat : concevoir et déployer une architecture segmentée, et prouver qu'elle fonctionne.

## Ce que j'ai réalisé

- **Virtualisation** : VMware Workstation Pro, trois réseaux privés (VMnet2, VMnet3 et VMnet4), sans DHCP de VMware ; l'hôte Windows est relié **seulement** au LAN, pour passer par le pare-feu comme un vrai poste.
- **Pare-feu OPNsense** : trois zones internes (LAN, SERVEURS, LABO), DHCP du LAN, résolution DNS, alias (`ADMIN_TI`, `RESEAUX_INTERNES`, `PORTS_WEB`).
- **Politique de filtrage** : une [matrice des flux](matrice-des-flux.md) de 16 règles, rédigée avant d'être implémentée, en refus par défaut et moindre privilège ; blocages journalisés.
- **Serveur `srv-services`** (Ubuntu Server 24.04 LTS) : adresse fixe, disque agrandi (LVM), outils invités `open-vm-tools`.
- **Administration sécurisée** : SSH par **clé Ed25519 uniquement**, connexion root interdite, nombre d'essais limité ([configuration](../../configs/ssh/10-durcissement.conf)).
- **Correctifs automatiques** : `unattended-upgrades` pour les mises à jour de sécurité d'Ubuntu.
- **Docker** : installation depuis le dépôt officiel, service de test `traefik/whoami` publié sur le port 8080.
- **Validation** : [8 tests](tests-de-validation.md), dont ceux qui doivent **échouer** (un serveur ne doit pas atteindre les postes).
- **Résilience** : instantanés des VM et export de la configuration d'OPNsense (conservé hors du dépôt, [voir pourquoi](../../configs/opnsense/README.md)).

## Difficultés rencontrées

L'installation des machines a été plutôt simple en suivant la démarche. **La principale difficulté a été la logique des règles du pare-feu**, et il m'a fallu du temps pour la maîtriser :

- **La direction `in` et `out`.** Elle se juge du point de vue du **pare-feu**, et non du réseau. Tout paquet qui traverse le pare-feu entre par une interface et sort par une autre ; on le filtre normalement **à l'entrée** (`in`), sur l'interface de sa source. La direction `out` sert surtout aux règles flottantes (par exemple, bloquer le port 25 vers Internet pour toutes les zones en une seule règle).
- **L'ordre des règles.** La première règle qui correspond l'emporte : un blocage doit précéder la règle « any » qui donne accès à Internet, et une exception doit précéder le blocage qu'elle assouplit.
- **Le fonctionnement des blocages.** Le pare-feu à états laisse revenir les réponses automatiquement : il suffit d'autoriser le sens qui **initie** la connexion. Et deux postes d'un même réseau se parlent directement, sans passer par le pare-feu : le mouvement latéral à l'intérieur d'une zone se traite autrement (pare-feu des postes, isolement au niveau du commutateur, détection).

Ces difficultés m'ont fait trouver et corriger **deux écarts réels** dans ma configuration, documentés dans [constats et corrections](constats-et-corrections.md) :

1. **C-01** : les règles par défaut d'OPNsense, restées actives au-dessus de ma politique, l'annulaient. Je l'ai découvert parce qu'un test censé échouer réussissait, et je l'ai confirmé grâce au TTL de la réponse.
2. **C-02** : le ping de la passerelle était bloqué, parce que l'adresse du pare-feu fait partie de `RESEAUX_INTERNES`. J'ai écarté la solution facile (remonter la règle ICMP, qui aurait ouvert le ping vers toutes les zones) au profit d'une exception précise.

En relisant mes captures d'écran pour constituer le [dossier de preuves](../../preuves/lab-00/README.md), j'ai relevé un troisième écart, **C-03** : la règle S4 autorisait NTP en TCP au lieu d'UDP, ce qui empêchait le serveur de synchroniser son heure. Corrigé et vérifié (test T7).

## Lien avec les cadres

| Référentiel | Exigence | Mise en œuvre et preuve |
|---|---|---|
| NIST CSF 2.0, ID.AM-01/02 | Inventorier le matériel et les logiciels | Inventaire des actifs |
| NIST CSF 2.0, ID.AM-03 | Représenter les flux de communication | Schéma d'architecture et matrice des flux |
| NIST CSF 2.0, PR.IR-01 | Protéger les réseaux contre les accès non autorisés | Segmentation, refus par défaut, tests T4 et T5 |
| NIST CSF 2.0, PR.PS-02 | Maintenir les logiciels à jour | Mises à jour d'OPNsense, `unattended-upgrades` |
| CIS Controls v8, 4.4 / 4.5 et 12.2 | Pare-feu ; architecture réseau sécurisée | Pare-feu central, trois zones |
| SOC 2, CC6.1 / CC6.6 | Restreindre les accès logiques ; se protéger des menaces externes | Règles de filtrage, SSH par clé |

## Questions de compréhension

**1. Pourquoi la segmentation réduit-elle le risque de rançongiciel ? (explication pour une gestionnaire non technique)**
Un rançongiciel entre presque toujours par un poste, souvent par un courriel piégé, puis se propage aux autres machines. La segmentation, c'est comme des portes coupe-feu dans un immeuble : un poste infecté ne peut pas atteindre directement les serveurs qui contiennent les données de paie. L'incident reste limité à une zone, au lieu de paralyser toute l'entreprise.

**2. Pourquoi L4 (blocage) doit-elle précéder L5 (accès Internet) ?**
Parce que la première règle qui correspond l'emporte, et que la destination `any` de L5 inclut aussi les réseaux internes. Dans l'ordre inverse, L5 autoriserait tout le trafic interne des postes (vers les serveurs sur tous les ports, et vers le LABO) avant que L4 soit lue.

**3. Le serveur répond à ma session SSH sans règle « SERVEURS vers LAN ». Pourquoi ?**
OPNsense est un pare-feu **à états** : quand L1 autorise ma connexion, il mémorise la session et laisse passer automatiquement les réponses. Le serveur peut **répondre**, mais il ne peut pas **initier** une connexion vers le LAN : S2 l'en empêche.

**4. Clé SSH publique ou privée : laquelle peut-on partager ?**
La clé **publique** se partage : on la dépose sur les serveurs, dans `authorized_keys`. La clé **privée** ne quitte jamais mon poste ; elle prouve mon identité, et quiconque la possède peut se faire passer pour moi.

**5. Pourquoi l'appartenance au groupe `docker` est-elle un accès privilégié ?**
Le démon Docker tourne en root. Un membre du groupe `docker` peut lancer un conteneur qui monte le disque de l'hôte (`-v /:/hote`) et en modifier n'importe quel fichier : c'est équivalent à un accès root. Il faut donc le traiter comme un compte privilégié, et réviser ces appartenances.

**6. Un développeur demande « juste un accès SSH à tous les serveurs, c'est plus simple ». Que réponds-tu ?**
Je refuse la demande telle quelle, mais je propose un processus : une demande écrite, avec le besoin d'affaires et les serveurs visés, approuvée par son gestionnaire et par le propriétaire des systèmes ; un accès limité aux seuls serveurs nécessaires, si possible temporaire et passant par un bastion qui enregistre les sessions ; un compte nominatif avec authentification par clé ; et une revue périodique des accès. C'est le moindre privilège, et c'est ce qu'un auditeur SOC 2 vérifiera (CC6.1 à CC6.3).

**7. Trois sous-catégories du NIST CSF 2.0 couvertes, et la preuve pour un auditeur**
- **PR.IR-01** (réseaux protégés contre les accès non autorisés) : la matrice des flux approuvée, la capture des règles appliquées et les résultats des tests T4 et T5 ;
- **PR.AA-03** (utilisateurs et services authentifiés) : le fichier de durcissement SSH, la sortie de `sshd -T` et la capture d'une connexion par mot de passe refusée ;
- **PR.PS-02** (logiciels maintenus à jour) : la configuration de `unattended-upgrades` et l'historique des mises à jour (`/var/log/unattended-upgrades/`).

## Livrables

| Livrable | Emplacement |
|---|---|
| Schéma d'architecture réseau (draw.io, PDF et PNG) | [`schemas/`](../../schemas/) |
| Inventaire des actifs | `Inventaire-des-actifs.xlsx` (hors du dépôt) et [architecture](../architecture.md) |
| Matrice des flux | [`matrice-des-flux.md`](matrice-des-flux.md) et `Matrice-des-flux.xlsx` |
| Dossier de preuves (14 captures commentées) | [`preuves/lab-00/`](../../preuves/lab-00/README.md) |
| Ce compte rendu | Ce fichier |
