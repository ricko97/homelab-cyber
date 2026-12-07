# Constats et corrections

Les écarts ont été trouvés **en testant** la configuration (C-01, C-02) puis **en relisant les preuves** (C-03 et les observations). Ils sont documentés comme dans un registre d'audit : constat, cause, correction, vérification.

## C-01 : la politique de filtrage du LAN n'était pas appliquée

| Élément | Détail |
|---|---|
| Constat | Un ping de 10.10.10.5 vers la passerelle 10.10.10.1 **réussissait**, alors que la règle L4 devait le bloquer. |
| Diagnostic | Vérification du **TTL** de la réponse (64 : c'est bien OPNsense qui répond, pas Windows qui se répond à lui-même), puis revue de l'ordre des règles de l'interface LAN. |
| Cause | Les règles par défaut « Default allow LAN to any » (IPv4 et IPv6) étaient encore actives, **au-dessus** des règles L1 à L5. La première règle qui correspond l'emportant, elles autorisaient tout le trafic du LAN. |
| Impact | Tant que ces règles étaient actives, les postes pouvaient atteindre les serveurs sur **tous les ports** et la zone LABO. |
| Correction | Désactivation des deux règles par défaut. |
| Vérification | Le ping est désormais bloqué par L4 (ligne rouge dans le Live View). Tous les tests T0 à T6 ont été refaits. |
| Leçon | Une règle n'a aucun effet si une règle plus permissive passe avant elle. **Un test qui réussit alors qu'il devrait échouer est un constat à investiguer.** |

## C-02 : le ping de la passerelle était bloqué depuis les serveurs

| Élément | Détail |
|---|---|
| Constat | `ping 10.10.20.1` depuis srv-services ne recevait aucune réponse ; le Live View montrait un blocage par S2. |
| Cause | L'adresse du pare-feu dans chaque zone (10.10.10.1, 10.10.20.1, 10.10.99.1) fait partie de l'alias `RESEAUX_INTERNES` (10.10.0.0/16). S2 la bloquait avant que la règle ICMP S5 soit lue. |
| Correction écartée | Remonter S5 au-dessus de S2. S5 a pour destination `any` : elle aurait autorisé le ping des serveurs vers les postes et le LABO (le test T4 aurait réussi, ce qui aurait permis à un attaquant de cartographier le réseau). |
| Correction retenue | Ajout d'une exception **précise**, placée avant le blocage : S1b (source SERVEURS net, destination SERVEURS address, ICMP *echo request* seulement). Même principe pour le LAN (L2b) et le LABO (B1b). |
| Vérification | Le ping de la passerelle répond (TTL 64) ; T4 et T5 restent bloqués. |
| Leçon | Quand un blocage gêne un besoin légitime, on n'élargit pas une règle existante : on ajoute une exception précise, juste avant le blocage. C'est le **moindre privilège** en pratique. |

## C-03 : la règle S4 (NTP) utilisait le mauvais protocole

**Statut : corrigé le 7 décembre 2026**

| Élément | Détail |
|---|---|
| Constat | La capture des règles SERVEURS ([preuve 8](../../preuves/lab-00/README.md#8-règles-de-linterface-serveurs)) montrait que **S4** autorisait le protocole **TCP** sur le port `ntp` (123). Or NTP fonctionne en **UDP**. |
| Comment il a été trouvé | En relisant les captures d'écran préparées comme preuves, et non par un test : aucun des tests T0 à T6 ne vérifiait la synchronisation de l'heure. |
| Impact | Les serveurs ne pouvaient pas synchroniser leur heure par Internet (le trafic UDP 123 tombait dans le refus par défaut, qui n'est pas journalisé). Une horloge qui dérive fausse l'horodatage des journaux, ce qui pose problème pour le SIEM (Lab 10) et pour l'investigation numérique (Lab 15). |
| Correction | S4 modifiée : **Protocol : UDP**, port de destination `ntp` (123) ([preuve 11](../../preuves/lab-00/README.md#11-règles-serveurs-après-correction-de-c-03)). |
| Vérification | Sur srv-services, `timedatectl` affiche `System clock synchronized: yes` et `NTP service: active` ([preuve 10](../../preuves/lab-00/README.md#10-synchronisation-de-lheure-du-serveur-t7)). Le test **T7** a été ajouté à la liste des tests. |
| Leçon | Relire ses propres preuves fait partie de la vérification. Et chaque règle de la matrice mérite un test, y compris celles qui paraissent secondaires. |

## Observations mineures

| ID | Observation | Recommandation |
|---|---|---|
| O-01 | Le serveur était réglé en **UTC** et le pare-feu à l'**heure de l'Est** : leurs journaux différaient de 5 heures ([preuve 5](../../preuves/lab-00/README.md#5-journal-du-pare-feu--blocages-par-s2-t6)). | **Réglé** : le serveur est passé au fuseau `America/Toronto`, comme le pare-feu ([preuve 10](../../preuves/lab-00/README.md#10-synchronisation-de-lheure-du-serveur-t7)). Les horloges matérielles restent en UTC. Choix à reprendre au Lab 10, où le SIEM normalisera les heures. |
| O-02 | Deux descriptions de règles s'écartaient de la matrice : la règle de blocage du LAN ne portait pas son numéro **L4**, et B1 indiquait « DDNS » au lieu de « DNS ». | **Partiellement réglé** : B1 est corrigée ([preuve 14](../../preuves/lab-00/README.md#14-règles-labo-après-lobservation-o-02)) ; la règle du LAN s'appelle désormais « LAN vers RESEAUX_INTERNES », mais il lui manque encore le préfixe « L4 - » ([preuve 13](../../preuves/lab-00/README.md#13-règles-lan-après-lobservation-o-02)). La numérotation relie chaque règle à sa justification (traçabilité). |
