# Matrice des flux : pare-feu `fw-nordel`

Les règles sont listées **dans l'ordre d'évaluation** : OPNsense applique la **première règle qui correspond**. Toutes les règles sont en direction `in`, sur l'interface par laquelle le trafic entre dans le pare-feu.

| # | Interface | Source | Destination | Port / protocole | Action | Journal | Justification métier |
|---|---|---|---|---|---|---|---|
| L1 | LAN | ADMIN_TI | SERVEURS net | tous | Autoriser | Oui | Administration des serveurs par l'équipe TI uniquement |
| L2 | LAN | LAN net | LAN address | 53 TCP/UDP | Autoriser | Non | Résolution DNS par le pare-feu |
| L2b | LAN | LAN net | LAN address | ICMP echo request | Autoriser | Non | Diagnostic : ping de la passerelle |
| L3 | LAN | LAN net | SERVEURS net | 443 TCP | Autoriser | Non | Accès des employés aux applications web internes |
| L4 | LAN | LAN net | RESEAUX_INTERNES | tous | **Bloquer** | Oui | Les postes n'accèdent à rien d'autre en interne |
| L5 | LAN | LAN net | any | tous | Autoriser | Non | Navigation Internet |
| S1 | SERVEURS | SERVEURS net | SERVEURS address | 53 TCP/UDP | Autoriser | Non | Résolution DNS |
| S1b | SERVEURS | SERVEURS net | SERVEURS address | ICMP echo request | Autoriser | Non | Diagnostic : ping de la passerelle |
| S2 | SERVEURS | SERVEURS net | RESEAUX_INTERNES | tous | **Bloquer** | Oui | Un serveur compromis ne doit atteindre ni les postes ni le LABO |
| S3 | SERVEURS | SERVEURS net | any | 80, 443 TCP (PORTS_WEB) | Autoriser | Non | Mises à jour et images Docker |
| S4 | SERVEURS | SERVEURS net | any | 123 UDP | Autoriser | Non | Synchronisation de l'heure (NTP) |
| S5 | SERVEURS | SERVEURS net | any | ICMP | Autoriser | Non | Diagnostic (ping vers Internet) |
| B1 | LABO | LABO net | LABO address | 53 TCP/UDP | Autoriser | Non | Résolution DNS |
| B1b | LABO | LABO net | LABO address | ICMP echo request | Autoriser | Non | Diagnostic : ping de la passerelle |
| B2 | LABO | LABO net | RESEAUX_INTERNES | tous | **Bloquer** | Oui | La zone d'attaque est isolée (ouverture ponctuelle pendant les exercices) |
| B3 | LABO | LABO net | any | tous | Autoriser | Non | Mises à jour de Kali et téléchargement d'outils |

## Structure type de chaque interface

1. les **autorisations internes précises** (administration, DNS, ping de la passerelle, HTTPS) ;
2. un **blocage de tout le reste en interne** (destination `RESEAUX_INTERNES`, journalisé) ;
3. l'**accès à Internet**, limité aux services nécessaires pour les serveurs.

Sans l'étape 2, la destination `any` de l'étape 3 inclurait aussi les réseaux internes.

## Règles par défaut d'OPNsense

- **Anti-Lockout Rule** (LAN) : conservée, elle garantit l'accès à l'interface web depuis le LAN.
- **Default allow LAN to any** (IPv4 et IPv6) : **désactivées**. Laissées actives au-dessus de la politique, elles autorisaient tout le trafic du LAN (voir le constat [C-01](constats-et-corrections.md)).

## Revue

Chaque règle est revue au moins une fois par an. Le suivi (demandeur, approbation, date de revue, date et résultat du test) est tenu dans le classeur `Matrice-des-flux.xlsx`.
