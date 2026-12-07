# Preuves du Lab 00

Dépose ici les captures d'écran qui prouvent que la politique est appliquée **et testée**.

## Convention de nommage

`LAB00-<test>-<description-courte>.png`, par exemple :

| Fichier | Contenu |
|---|---|
| `LAB00-REGLES-LAN.png` | Firewall > Rules > LAN (règles L1 à L5, avec L2b) |
| `LAB00-REGLES-SERVEURS.png` | Firewall > Rules > SERVEURS (S1 à S5, avec S1b) |
| `LAB00-REGLES-LABO.png` | Firewall > Rules > LABO (B1 à B3, avec B1b) |
| `LAB00-T0-ping-passerelle.png` | `ping -c 3 10.10.20.1` qui répond (TTL 64) |
| `LAB00-T1-acces-admin-web.png` | `http://10.10.20.10:8080` affiché depuis ADMIN_TI |
| `LAB00-T2-ssh-par-cle.png` | Connexion SSH par clé ; connexion par mot de passe refusée |
| `LAB00-T3-serveur-vers-internet.png` | `curl -I https://ubuntu.com` |
| `LAB00-T4-blocage-srv-vers-lan.png` | `ping 10.10.10.5` sans réponse depuis srv-services |
| `LAB00-T5-blocage-srv-vers-labo.png` | `ping 10.10.99.1` sans réponse |
| `LAB00-T6-journal-blocages.png` | Live View : lignes rouges « S2 » |
| `LAB00-C01-avant.png` / `LAB00-C01-apres.png` | Constat C-01 : règles par défaut actives, puis désactivées |

## Avant de publier une capture

- [ ] Aucun mot de passe, jeton, clé privée ou code MFA visible.
- [ ] Aucune information personnelle (courriel, nom complet d'un tiers, adresse IP publique de ton domicile).
- [ ] Le nom du fichier respecte la convention.
