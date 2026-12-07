# Tests de validation

Une règle n'est pas prouvée tant qu'elle n'est pas **testée**. Les tests vérifient autant ce qui doit **réussir** que ce qui doit **échouer**.

| Test | Description | Depuis | Commande | Attendu | Règle | Résultat | Preuve (7 décembre 2026) |
|---|---|---|---|---|---|---|---|
| T0 | Ping de la passerelle | srv-services | `ping -c 3 10.10.20.1` | Réponse, TTL 64 | S1b | ✅ | [Preuve 1](../../preuves/lab-00/README.md#1-tests-de-ping-depuis-srv-services-t0-t4-t5) |
| T1 | Accès admin au service web | ADMIN_TI | `http://10.10.20.10:8080` | Page affichée | L1 | ✅ | [Preuve 2](../../preuves/lab-00/README.md#2-accès-dadministration-au-service-web-t1) |
| T2 | SSH d'administration par clé | ADMIN_TI | `ssh <utilisateur>@10.10.20.10` | Connexion par clé ; mot de passe refusé | L1 | ✅ | [Preuve 3](../../preuves/lab-00/README.md#3-connexion-ssh-par-mot-de-passe-refusée-t2) |
| T3 | Serveur vers Internet | srv-services | `curl -I https://ubuntu.com` | Réponse HTTP | S3 | ✅ | [Preuve 12](../../preuves/lab-00/README.md#12-serveur-vers-internet-t3) |
| T4 | Serveur vers poste admin | srv-services | `ping -c 2 -W 2 10.10.10.5` | **Aucune réponse** | S2 | ✅ (bloqué) | [Preuves 1 et 4](../../preuves/lab-00/README.md#4-serveur-vers-poste-dadministration--bloqué-t4) |
| T5 | Serveur vers LABO | srv-services | `ping -c 2 -W 2 10.10.99.1` | **Aucune réponse** | S2 | ✅ (bloqué) | [Preuve 1](../../preuves/lab-00/README.md#1-tests-de-ping-depuis-srv-services-t0-t4-t5) |
| T6 | Blocages journalisés | OPNsense | Firewall > Log Files > Live View | Lignes rouges « S2 » | Journal | ✅ | [Preuve 5](../../preuves/lab-00/README.md#5-journal-du-pare-feu--blocages-par-s2-t6) |
| T7 | Synchronisation de l'heure | srv-services | `timedatectl` | `System clock synchronized: yes` | S4 | ✅ (après correction de C-03) | [Preuve 10](../../preuves/lab-00/README.md#10-synchronisation-de-lheure-du-serveur-t7) |

**Le test le plus important est T4.** Il prouve qu'un serveur compromis ne peut pas attaquer les postes. C'est ce qu'un auditeur ou un client veut voir : une preuve testée, pas une déclaration.

Les tests ont été refaits **après** la correction du constat C-01 : les résultats obtenus avant cette correction mesuraient les règles par défaut, et non la politique.
