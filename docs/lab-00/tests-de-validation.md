# Tests de validation

Une règle n'est pas prouvée tant qu'elle n'est pas **testée**. Les tests vérifient autant ce qui doit **réussir** que ce qui doit **échouer**.

| Test | Description | Depuis | Commande | Attendu | Règle | Résultat | Preuve |
|---|---|---|---|---|---|---|---|
| T0 | Ping de la passerelle | srv-services | `ping -c 3 10.10.20.1` | Réponse, TTL 64 | S1b | ✅ | `LAB00-T0-ping-passerelle.png` |
| T1 | Accès admin au service web | ADMIN_TI | `http://10.10.20.10:8080` | Page affichée | L1 | ✅ | `LAB00-T1-acces-admin-web.png` |
| T2 | SSH d'administration par clé | ADMIN_TI | `ssh <utilisateur>@10.10.20.10` | Connexion par clé ; mot de passe refusé | L1 | ✅ | `LAB00-T2-ssh-par-cle.png` |
| T3 | Serveur vers Internet | srv-services | `curl -I https://ubuntu.com` | Réponse HTTP | S3 | ✅ | `LAB00-T3-serveur-vers-internet.png` |
| T4 | Serveur vers poste admin | srv-services | `ping -c 2 -W 2 10.10.10.5` | **Aucune réponse** | S2 | ✅ (bloqué) | `LAB00-T4-blocage-srv-vers-lan.png` |
| T5 | Serveur vers LABO | srv-services | `ping -c 2 -W 2 10.10.99.1` | **Aucune réponse** | S2 | ✅ (bloqué) | `LAB00-T5-blocage-srv-vers-labo.png` |
| T6 | Blocages journalisés | OPNsense | Firewall > Log Files > Live View | Lignes rouges « S2 » | Journal | ✅ | `LAB00-T6-journal-blocages.png` |

**Le test le plus important est T4.** Il prouve qu'un serveur compromis ne peut pas attaquer les postes. C'est ce qu'un auditeur ou un client veut voir : une preuve testée, pas une déclaration.

Les tests ont été refaits **après** la correction du constat C-01 : les résultats obtenus avant cette correction mesuraient les règles par défaut, et non la politique.
