# homelab-cyber : programme de cybersécurité d'une PME, de l'infrastructure à la gouvernance

🇫🇷 Français  ·  [🇬🇧 English](README.en.md)

Laboratoire personnel construit pendant ma maîtrise en cybersécurité. Ma formation est généraliste et couvre tous les domaines ; je m'intéresse tout particulièrement à la **gestion des identités et des accès (IAM), à la gouvernance et à la conformité**, vers lesquelles j'aspire à me spécialiser. J'y bâtis, labo après labo, le programme de sécurité complet d'une entreprise fictive mais réaliste, avec des outils libres et des cadres reconnus (NIST CSF 2.0, ISO/IEC 27001:2022, SOC 2, Loi 25).

> **Nordel Conseil inc.** (fictive) : PME québécoise de 45 employés qui édite **PaieNord**, un logiciel de paie infonuagique hébergé sur AWS (région ca-central-1). Elle traite les données de paie d'environ 38 000 personnes pour 620 clients, dont la Banque Boréale, soumise à la ligne directrice B-10 du BSIF. Toutes les données de ce dépôt sont fictives.

## Ce que ce dépôt démontre

- **Concevoir** une architecture segmentée et une politique de filtrage justifiée ligne par ligne.
- **Valider** plutôt que supposer : chaque contrôle est testé, y compris ce qui doit échouer, et les écarts trouvés sont documentés comme dans un registre d'audit.
- **Relier la technique à la conformité** : chaque réalisation est rattachée aux exigences du NIST CSF 2.0, des CIS Controls, de SOC 2 ou de la Loi 25.
- **Communiquer** : comptes rendus clairs, en français et en anglais, pour un public technique comme pour une direction.

## Architecture

Trois zones de confiance séparées par un pare-feu OPNsense, en refus par défaut. Détails et schéma : [`docs/architecture.md`](docs/architecture.md).

![Architecture du laboratoire : trois zones derrière le pare-feu OPNsense](schemas/lab00-architecture.png)

| Zone | Réseau | Contenu |
|---|---|---|
| LAN | 10.10.10.0/24 | Postes des employés, poste d'administration |
| SERVEURS | 10.10.20.0/24 | `srv-services` (Ubuntu Server 24.04 LTS, Docker) : SSO, SIEM, GRC… |
| LABO | 10.10.99.0/24 | Machines d'attaque et cibles vulnérables, isolées |

**Environnement :** VMware Workstation Pro sur un portable Windows 11 (Intel Core Ultra 7, 16 Go de RAM). La contrainte de mémoire est gérée comme un budget : le socle plus une seule autre VM à la fois.

## Feuille de route

| Lab | Sujet | Domaine | Statut |
|---|---|---|---|
| 00 | [Infrastructure du laboratoire : segmentation, pare-feu, SSH par clé](docs/lab-00/README.md) | Réseau, durcissement | ✅ Terminé |
| 01 | Gouvernance : charte du programme, rôles (RACI), premières politiques | Gouvernance | ⏳ En cours |
| 02 | Évaluation et traitement des risques | Risques | ⬜ À venir |
| 03 | SSO, MFA et RBAC avec Keycloak | **IAM** | ⬜ |
| 04 | Active Directory : déployer, durcir, auditer | **IAM** | ⬜ |
| 05 | Gouvernance des identités et revue des accès (midPoint) | **IAM / IGA** | ⬜ |
| 06 | Accès privilégiés et gestion des secrets | **IAM / PAM** | ⬜ |
| 07 | Cryptographie appliquée et PKI | Cryptographie | ⬜ |
| 08 | Loi 25 : incident de confidentialité, registre, EFVP | Vie privée | ⬜ |
| 09 | Durcissement et conformité technique (CIS) | Durcissement | ⬜ |
| 10 | Journalisation centralisée et SIEM (Wazuh) | Détection | ⬜ |
| 11 | Gestion des vulnérabilités | Vulnérabilités | ⬜ |
| 12 | Sécurité réseau et détection d'intrusion | Réseau | ⬜ |
| 13 | Sécurité applicative et DevSecOps | Applications | ⬜ |
| 14 | Réponse aux incidents : plan, outillage, gestion de crise | Incidents | ⬜ |
| 15 | Investigation numérique | Forensique | ⬜ |
| 16 | Rançongiciel : détection et exercice sur table | Incidents | ⬜ |
| 17 | Continuité des activités et sauvegardes immuables | Résilience | ⬜ |
| 18 | Gestion des risques liés aux tiers | Tiers | ⬜ |
| 19 | Sécurité infonuagique et des conteneurs (Kubernetes) | Infonuagique | ⬜ |
| 20 | Analyse d'écarts NIST CSF 2.0 et feuille de route | Conformité | ⬜ |
| 21 | Préparer et vivre un audit SOC 2 | Audit | ⬜ |
| 22 | Sensibilisation et hameçonnage simulé | Facteur humain | ⬜ |
| 23 | Émulation d'adversaire et ingénierie de détection | Détection | ⬜ |
| 24 | Projet final de synthèse | Synthèse | ⬜ |

## Faits marquants

**Lab 00 : trois écarts trouvés en testant ma propre configuration et en relisant mes preuves**
- Une politique de filtrage **annulée** par des règles par défaut restées actives au-dessus d'elle. Je l'ai détectée parce qu'un test censé échouer réussissait, et confirmée grâce au TTL de la réponse.
- Un blocage légitime corrigé par une **exception précise** plutôt qu'en élargissant une règle, ce qui aurait permis à un serveur compromis de cartographier le réseau.
- Une règle NTP en TCP au lieu d'UDP, repérée en relisant mes captures : le serveur ne synchronisait pas son heure, ce qui aurait faussé l'horodatage des journaux.

→ [Dossier de preuves : 14 captures commentées](preuves/lab-00/README.md)

→ [Constats et corrections](docs/lab-00/constats-et-corrections.md)

## Structure du dépôt

```text
homelab-cyber/
├── README.md                 ce fichier (français)
├── README.en.md              version anglaise
├── docs/
│   ├── architecture.md       zones, machines, principes de conception, schéma
│   └── lab-00/               compte rendu, matrice des flux, tests, constats
├── configs/
│   ├── ssh/                  durcissement SSH (sshd_config.d)
│   └── opnsense/             alias ; pourquoi config.xml n'est pas publié
├── preuves/
│   └── lab-00/               captures d'écran des tests (convention de nommage)
└── schemas/                  schémas draw.io (PDF et PNG)
```

## Règles de sécurité de ce dépôt

- **Aucun secret** : pas de mot de passe, de clé privée, de jeton ni d'export de configuration brut (voir [`.gitignore`](.gitignore)).
- **Données fictives** : l'entreprise, les personnes et les clients sont inventés.
- **Captures vérifiées** avant publication (liste de contrôle dans [`preuves/lab-00/`](preuves/lab-00/README.md)).

## Outils

**Déjà utilisés (Lab 00) :** VMware Workstation Pro · OPNsense · Ubuntu Server 24.04 LTS · Docker et Docker Compose · OpenSSH · draw.io

**Prévus dans les prochains labs :**

| Domaine | Outils | Labs |
|---|---|---|
| Plateformes du laboratoire | Windows Server 2022 · Windows 11 · Kali Linux · PostgreSQL · KeePassXC | 04 à 24 |
| Gestion des risques et gouvernance | NIST SP 800-30 · ISO/IEC 27005 · CISO Assistant | 02, 20 |
| SSO, MFA et RBAC | Keycloak · oauth2-proxy · Grafana | 03 |
| Active Directory | PowerShell · PingCastle · BloodHound CE | 04 |
| Gouvernance des identités (IGA) | midPoint | 05 |
| Accès privilégiés et secrets (PAM) | Teleport · OpenBao | 06 |
| Cryptographie et PKI | OpenSSL · Nginx | 07 |
| Durcissement et conformité technique | Lynis · Ubuntu Security Guide (USG) · OpenSCAP · HardeningKitty · Ansible | 09 |
| Journalisation et SIEM | Wazuh · Sysmon | 10, 23 |
| Gestion des vulnérabilités | Greenbone (OpenVAS) · Trivy · EPSS · catalogue KEV de la CISA | 11, 13, 19 |
| Sécurité réseau et détection d'intrusion | Suricata · Zeek · Wireshark · tcpdump · Nmap | 12 |
| Sécurité applicative et DevSecOps | OWASP Juice Shop · OWASP ZAP · Semgrep · Gitleaks · GitHub Actions | 13 |
| Réponse aux incidents | DFIR-IRIS | 14 |
| Investigation numérique | Volatility 3 · Hayabusa · Chainsaw · Velociraptor · ExifTool | 15 |
| Sauvegarde et reprise | restic · rest-server | 17 |
| Infonuagique et conteneurs | kind (Kubernetes) · kubectl · kube-bench · Falco | 19 |
| Hameçonnage simulé | GoPhish · Mailpit | 22 |
| Émulation d'adversaire et ingénierie de détection | Atomic Red Team · règles Sigma · MITRE ATT&CK Navigator | 23 |

## Auteur

**Rick Lionel ONANA** · Étudiant à la maîtrise en cybersécurité (Québec, Canada) · Intérêt marqué pour l'IAM, la gouvernance et la conformité
[LinkedIn](https://www.linkedin.com/in/rlo/)
