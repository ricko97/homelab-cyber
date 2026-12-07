# Preuves du Lab 00

Captures prises le **7 décembre 2026**. Elles montrent que la politique de filtrage est **appliquée et testée** : ce qui doit passer passe, et ce qui doit être bloqué l'est, avec une trace dans le journal du pare-feu.

| # | Preuve | Test ou élément | Résultat |
|---|---|---|---|
| 1 | [Tests de ping depuis srv-services](#1-tests-de-ping-depuis-srv-services-t0-t4-t5) | T0, T4, T5 | ✅ |
| 2 | [Accès d'administration au service web](#2-accès-dadministration-au-service-web-t1) | T1 | ✅ |
| 3 | [Connexion SSH par mot de passe refusée](#3-connexion-ssh-par-mot-de-passe-refusée-t2) | T2 | ✅ |
| 4 | [Serveur vers poste d'administration : bloqué](#4-serveur-vers-poste-dadministration--bloqué-t4) | T4 | ✅ |
| 5 | [Journal du pare-feu : blocages par S2](#5-journal-du-pare-feu--blocages-par-s2-t6) | T6 | ✅ |
| 6 | [Interfaces d'OPNsense](#6-interfaces-dopnsense) | Configuration | ✅ |
| 7 | [Règles de l'interface LAN](#7-règles-de-linterface-lan) | Configuration | ✅ (une remarque) |
| 8 | [Règles de l'interface SERVEURS](#8-règles-de-linterface-serveurs) | Configuration | ✅ constat C-03 corrigé depuis |
| 9 | [Règles de l'interface LABO](#9-règles-de-linterface-labo) | Configuration | ✅ (une remarque) |
| 10 | [Synchronisation de l'heure du serveur](#10-synchronisation-de-lheure-du-serveur-t7) | T7, correction de C-03 | ✅ |
| 11 | [Règles SERVEURS après correction de C-03](#11-règles-serveurs-après-correction-de-c-03) | Configuration | ✅ |
| 12 | [Serveur vers Internet](#12-serveur-vers-internet-t3) | T3 | ✅ |
| 13 | [Règles LAN après l'observation O-02](#13-règles-lan-après-lobservation-o-02) | Configuration | ✅ (numéro L4 à ajouter) |
| 14 | [Règles LABO après l'observation O-02](#14-règles-labo-après-lobservation-o-02) | Configuration | ✅ |

---

## 1. Tests de ping depuis srv-services (T0, T4, T5)

![Tests T0, T4 et T5 depuis srv-services](LAB00-T0-T4-T5-tests-ping-srv-services.png)

Depuis `nordel-adm@srv-services`, dans l'ordre :
- **T5** : `ping -c 2 -W 2 10.10.99.1` (zone LABO) : `100% packet loss`, bloqué par **S2** comme prévu. La première tentative, mal saisie (adresse sur une autre ligne), est restée visible : la capture n'a pas été retouchée.
- **T4** : `ping -c 2 -W 2 10.10.10.5` (poste d'administration) : `100% packet loss`, bloqué par **S2**.
- **T0** : `ping -c 3 10.10.20.1` (passerelle) : 3 réponses avec **`ttl=64`** (c'est bien OPNsense qui répond), autorisé par **S1b**.
- `date` horodate la série : 7 décembre 2026, 08 h 58 UTC.

## 2. Accès d'administration au service web (T1)

![Page whoami servie par srv-services](LAB00-T1-acces-admin-web.png)

Le navigateur du poste d'administration affiche `http://10.10.20.10:8080`, servi par le conteneur `traefik/whoami`. La ligne **`RemoteAddr: 10.10.10.5`** prouve que la requête vient bien du poste ADMIN_TI, autorisé par **L1**.

## 3. Connexion SSH par mot de passe refusée (T2)

![Tentative de connexion SSH par mot de passe refusée](LAB00-T2-ssh-mot-de-passe-refuse.png)

- En haut : fin d'une session SSH ouverte **par clé** (`logout`, `Connection to 10.10.20.10 closed`).
- Ensuite, une tentative qui force l'authentification par mot de passe (`-o PubkeyAuthentication=no -o PreferredAuthentications=password`) est rejetée : **`Permission denied (publickey)`**. Le serveur n'accepte que les clés.

## 4. Serveur vers poste d'administration : bloqué (T4)

![Ping du serveur vers 10.10.10.5 sans réponse](LAB00-T4-blocage-srv-vers-lan.png)

Le test le plus important du lab, refait juste avant la capture du journal (preuve 5) : un serveur compromis **ne peut pas atteindre les postes**.

## 5. Journal du pare-feu : blocages par S2 (T6)

![Live View d'OPNsense : lignes rouges S2](LAB00-T6-journal-blocages-S2.png)

*Firewall > Log Files > Live View*. Les deux lignes rouges montrent les paquets ICMP de **10.10.20.10 vers 10.10.10.5**, entrés par l'interface SERVEURS et **bloqués par la règle « S2 - SERVEURS vers RESEAUX_INTERNES »**. Ce sont les deux paquets du test T4 (preuve 4). Les autres lignes sont du trafic normal : les connexions de l'interface web (*anti-lockout rule*) et la synchronisation de l'heure du pare-feu lui-même (WAN, direction `out`).

> Au moment de ces captures, l'heure du journal (04 h 03, heure de l'Est) et celle du serveur (UTC) différaient de 5 heures : les deux machines n'avaient pas le même fuseau horaire. Le serveur a depuis été réglé à l'heure de l'Est (observation O-01, [preuve 10](#10-synchronisation-de-lheure-du-serveur-t7)).

## 6. Interfaces d'OPNsense

![Interfaces : Overview](LAB00-INTERFACES.png)

Les quatre interfaces et leurs adresses : **WAN** (em0, DHCP par le NAT de VMware), **LAN** 10.10.10.1/24 (em1), **SERVEURS** 10.10.20.1/24 (em2), **LABO** 10.10.99.1/24 (em3).

## 7. Règles de l'interface LAN

![Règles de l'interface LAN](LAB00-REGLES-LAN.png)

L1 à L5, avec L2b, **dans l'ordre de la matrice des flux** : les autorisations précises (L1, L2, L2b, L3), puis le blocage vers `RESEAUX_INTERNES` (croix rouge), puis l'accès à Internet (L5).

**Remarque :** la description de la règle de blocage (« LAN vers Autres en Interne ») ne commence pas par son numéro **L4**, contrairement aux autres. Voir l'observation O-02 et la [preuve 13](#13-règles-lan-après-lobservation-o-02).

## 8. Règles de l'interface SERVEURS

![Règles de l'interface SERVEURS](LAB00-REGLES-SERVEURS.png)

S1, S1b, S2 (blocage), S3 (`PORTS_WEB`), S4 et S5, dans l'ordre.

**Constat C-03 :** sur cette capture, la règle **S4** (synchronisation de l'heure) utilise le protocole **TCP**, alors que NTP fonctionne en **UDP** (port 123). Elle a été corrigée depuis : voir les preuves [10](#10-synchronisation-de-lheure-du-serveur-t7) et [11](#11-règles-serveurs-après-correction-de-c-03) et [constats et corrections](../../docs/lab-00/constats-et-corrections.md).

## 9. Règles de l'interface LABO

![Règles de l'interface LABO](LAB00-REGLES-LABO.png)

B1, B1b, B2 (blocage) et B3, dans l'ordre. **Remarque :** la description de B1 indique « DDNS » au lieu de « DNS » (observation O-02, corrigée depuis : [preuve 14](#14-règles-labo-après-lobservation-o-02)).

## 10. Synchronisation de l'heure du serveur (T7)

![timedatectl sur srv-services](LAB00-T7-synchronisation-heure.png)

Après correction de la règle **S4** (NTP en UDP) :
- **`System clock synchronized: yes`** et **`NTP service: active`** : l'horloge du serveur est recalée sur un serveur de temps par Internet. Le constat **C-03** est corrigé.
- **`Time zone: America/Toronto (EST, -0500)`** : le serveur est désormais à l'heure de l'Est, comme le pare-feu (observation **O-01**). L'heure universelle reste visible (`Universal time`), et l'horloge matérielle reste en UTC (`RTC in local TZ: no`), ce qui est la configuration recommandée.

## 11. Règles SERVEURS après correction de C-03

![Règles de l'interface SERVEURS après correction](LAB00-REGLES-SERVEURS-apres-C03.png)

La règle **S4 - SERVEURS vers NTP** utilise désormais le protocole **UDP** sur le port `ntp` (123). Les autres règles sont inchangées et toujours dans l'ordre de la matrice des flux (S1, S1b, S2, S3, S4, S5). Avec la [preuve 10](#10-synchronisation-de-lheure-du-serveur-t7), elle montre la correction **et** son effet.

## 12. Serveur vers Internet (T3)

![curl -I https://ubuntu.com depuis srv-services](LAB00-T3-serveur-vers-internet.png)

Depuis `nordel-adm@srv-services`, `curl -I https://ubuntu.com` reçoit **`HTTP/2 200`** : le serveur atteint Internet en HTTPS, ce qu'autorise la règle **S3** (`PORTS_WEB`). La réponse prouve aussi que la résolution DNS fonctionne (règle S1). L'option `-I` ne demande que les en-têtes de la réponse. Les longues lignes au milieu sont la politique de sécurité du contenu (`content-security-policy`) du site d'Ubuntu, sans lien avec le test.

## 13. Règles LAN après l'observation O-02

![Règles de l'interface LAN après correction](LAB00-REGLES-LAN-apres-O02.png)

La règle de blocage s'appelle désormais « LAN vers RESEAUX_INTERNES ». Elle décrit mieux ce qu'elle fait, mais il lui manque encore son numéro **L4** en tête (« L4 - LAN vers RESEAUX_INTERNES ») pour être reliée à la matrice des flux comme les autres règles.

## 14. Règles LABO après l'observation O-02

![Règles de l'interface LABO après correction](LAB00-REGLES-LABO-apres-O02.png)

La description de B1 indique désormais « B1 - Résolution DNS ». Les quatre règles du LABO portent leur numéro et sont dans l'ordre de la matrice des flux.

---

## Convention de nommage

`LAB00-<test ou élément>-<description-courte>.png`. Une capture par test quand c'est possible, avec l'invite de commande (machine et utilisateur) et la date visibles.

## Avant de publier une capture

- [ ] Aucun mot de passe, jeton, clé privée ou code MFA visible.
- [ ] Aucune information personnelle (photo de profil, courriel, réseau Wi-Fi personnel).
- [ ] Le nom du fichier respecte la convention.
