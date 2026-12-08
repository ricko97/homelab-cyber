# Architecture du laboratoire

## Vue d'ensemble

![Architecture du laboratoire : trois zones derrière le pare-feu OPNsense](../schemas/lab00-architecture.png)

Source modifiable : [`lab00-architecture.drawio`](../schemas/lab00-architecture.drawio) (à ouvrir dans [draw.io](https://app.diagrams.net)) · version [PDF](../schemas/lab00-architecture.pdf).

### Version texte (Mermaid)

```mermaid
flowchart TB
    INTERNET((Internet))
    subgraph HOTE["Poste hôte : Windows 11, VMware Workstation Pro"]
        FW["fw-nordel<br/>OPNsense<br/>pare-feu à états, refus par défaut"]
        subgraph LAN["LAN : 10.10.10.0/24 (VMnet2)<br/>confiance moyenne"]
            ADMIN["Poste ADMIN_TI<br/>10.10.10.5"]
        end
        subgraph SRV["SERVEURS : 10.10.20.0/24 (VMnet3)<br/>sensibilité élevée"]
            SVC["srv-services<br/>Ubuntu Server 24.04 LTS<br/>10.10.20.10 · Docker"]
        end
        subgraph LABO["LABO : 10.10.99.0/24 (VMnet4)<br/>zone hostile, isolée"]
            KALI["Machines d'attaque et cibles<br/>(labs suivants)"]
        end
    end
    INTERNET <-->|"WAN (NAT VMware, VMnet8)"| FW
    FW --- LAN
    FW --- SRV
    FW --- LABO
    ADMIN -->|"L1 : administration (SSH, web)"| SVC
    SVC -.->|"S2 : bloqué et journalisé"| ADMIN
    KALI -.->|"B2 : bloqué et journalisé"| SVC
```

## Les zones

| Zone | Réseau | Rôle | Niveau de confiance | Passerelle |
|---|---|---|---|---|
| LAN | 10.10.10.0/24 | Postes des employés et poste d'administration | Moyen : les postes naviguent et reçoivent des courriels | 10.10.10.1 |
| SERVEURS | 10.10.20.0/24 | Applications internes : SSO, annuaire, SIEM, GRC… | Élevé : données et « clés du royaume » | 10.10.20.1 |
| LABO | 10.10.99.0/24 | Machines d'attaque et cibles volontairement vulnérables | Nul : tout y est considéré comme hostile | 10.10.99.1 |

## Les machines

| Machine | Rôle | RAM | vCPU | Adresse |
|---|---|---|---|---|
| Windows 11 (hôte) | Poste d'administration (ADMIN_TI) | ≈ 5 Go | – | 10.10.10.5 (carte VMnet2) |
| `fw-nordel` (OPNsense) | Pare-feu, routage entre zones, DNS, DHCP du LAN | 1,5 Go | 1 | .1 dans chaque zone |
| `srv-services` (Ubuntu Server 24.04 LTS) | Hôte Docker des outils des labs | 6 Go | 4 | 10.10.20.10 |

Le poste hôte a 16 Go de RAM soudés : la règle d'or est **le socle (pare-feu et serveur) plus une seule autre VM à la fois**.

## Principes de conception

1. **Segmentation** : trois zones selon le niveau de confiance ; tout passage d'une zone à l'autre traverse le pare-feu.
2. **Refus par défaut** : ce qui n'est pas explicitement autorisé est bloqué.
3. **Moindre privilège** : chaque règle autorise une source, une destination et un service précis, avec une justification.
4. **Journalisation des blocages** : un blocage est un signal de sécurité (envoyé au SIEM Wazuh au Lab 10).
5. **Administration contrôlée** : seul le poste ADMIN_TI administre les serveurs, en SSH par clé uniquement.

> Le schéma draw.io, avec ses versions PNG et PDF, se trouve dans [`../schemas/`](../schemas/).
