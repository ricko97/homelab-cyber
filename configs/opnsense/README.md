# Configuration d'OPNsense

## Pourquoi le fichier `config.xml` n'est pas dans ce dépôt

L'export de configuration d'OPNsense (*System > Configuration > Backups*) contient des **hachages de mots de passe**, des **clés privées** (certificats, VPN) et le détail complet de l'infrastructure. Le publier, même dans un dépôt privé, serait une mauvaise pratique : un dépôt peut devenir public par erreur, être cloné ailleurs, ou fuiter avec un compte compromis.

Il est sauvegardé **hors du dépôt**, dans un emplacement chiffré, et il est exclu par le fichier `.gitignore`.

## Ce qui est documenté ici à la place

- les **alias** et les **règles** : [`../../docs/lab-00/matrice-des-flux.md`](../../docs/lab-00/matrice-des-flux.md) ;
- les **captures** des règles appliquées : [`../../preuves/lab-00/`](../../preuves/lab-00/).

## Alias

| Nom | Type | Contenu | Description |
|---|---|---|---|
| `ADMIN_TI` | Host(s) | `10.10.10.5` | Poste d'administration TI |
| `RESEAUX_INTERNES` | Network(s) | `10.10.0.0/16` | Tous les réseaux internes du lab (adresses du pare-feu comprises) |
| `PORTS_WEB` | Port(s) | `80`, `443` | HTTP et HTTPS |
