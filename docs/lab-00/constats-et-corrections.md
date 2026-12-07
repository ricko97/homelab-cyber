# Constats et corrections

Deux écarts ont été trouvés **en testant** la configuration. Ils sont documentés comme dans un registre d'audit : constat, cause, correction, vérification.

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
