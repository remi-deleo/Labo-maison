# Labo maison – Rémi DE LEO

Comptes rendus de mes travaux pratiques, réalisés dans le cadre de ma reconversion vers le **support informatique**, puis la **cybersécurité** (objectif : analyste SOC).

Chaque lab suit la même structure : contexte, environnement, démarche, commandes, résultat et ce que j'en retiens.

## Environnement

- Poste Windows, 16 Go de RAM
- VirtualBox, avec des machines virtuelles Ubuntu et Windows 11

## Labs

| N° | Lab | Thème | Date |
|---|---|---|---|
| 01 | [Vérifier l'intégrité d'une ISO](01-verification-iso/) | Sécurité · PowerShell | 02/11/2026 |
| 02 | [Sécuriser ses comptes : MFA et gestionnaire de mots de passe](02-securiser-comptes-mfa/) | Sécurité · IAM (Identity and Access Management) | 02/11/2026 |
| 03 | [Installer une VM Ubuntu et réinitialiser un mot de passe perdu](03-vm-ubuntu/) | Virtualisation · Linux · dépannage | 02/11/2026 |
| 04 | [Installer une VM Windows 11 sous VirtualBox](04-vm-windows-11/) | Virtualisation · dépannage d'affichage | 03/11/2026 |
| 05 | [Binaire, encodage et hash : les bases vues par un analyste](05-binaire-encodage-hash/) | Fondamentaux · Base64 · SHA-256 | 09/11/2026 |
| 06 | [La carte d'identité d'un poste : VM et PC hôte](06-carte-identite-poste/) | Support · inventaire · comptes locaux | 10/11/2026 |
| 07 | [« Mon PC est lent » : lire les ressources d'un poste Windows](07-ressources-windows/) | Support · diagnostic de performances · processus | 13/11/2026 |
| 08 | [Diagnostiquer une panne de démarrage (UEFI, disque absent)](08-panne-demarrage-uefi/) | Support · BIOS/UEFI · chaîne de démarrage | 16/11/2026 |
| 09 | [Panne réseau simulée, traitée comme un ticket](09-panne-réseau/) | Ticket - diagnostic, causes et résolutions | 18/11/2026 |
| 10 | [Lire le réseau couche par couche (OSI / TCP-IP)](10-lire-le-reseau-osi-tcpip/) | Réseau · modèle OSI · ipconfig, arp, nslookup, netstat | 23/11/2026 |
| 11 | [Pannes DNS et DHCP : lire les symptômes couche par couche](11-dns-dhcp-pannes/) | DNS · DHCP · APIPA · ipconfig, ping, nslookup | 24/11/2026 |
| 12 | [Windows et Ubuntu côte à côte : processus, mémoire et système de fichiers](12-os-windows-vs-ubuntu/) | Système d'exploitation · RAM et swap · NTFS / ext4 · PowerShell, Bash | 26/11/2026 |
| 13 | [Suivre le chemin d'un paquet : tracert, nslookup et fichier hosts](13-tracert-nslookup-hosts/) | Réseau · TTL · DNS · fichier hosts · tracert, nslookup | 07/12/2026 |
| 14 | [NAT et redirection de ports : ouvrir un accès à une VM](14-nat-redirection-ports/) | Réseau · NAT / PAT · RDP · Test-NetConnection | 10/12/2026 |
| 15 | [Ports et connexions TCP : remonter d'une connexion au processus](15-ports-connexions-tcp/) | Couche transport · netstat, tasklist · scénario SOC | 15/12/2026 |
| 16 | [Comptes, droits et logiciels : administrer un poste au moindre privilège](16-comptes-droits-logiciels/) | Windows · UAC · permissions NTFS · icacls, winget | 17 et 18/12/2026 |

## Autres projets

- [diagnostic-pc](https://github.com/remi-deleo/diagnostic-pc) : script PowerShell de diagnostic d'un poste
- [carto-reseau](https://github.com/remi-deleo/carto-reseau) : cartographie du réseau maison avec nmap

## Comment ce dépôt est réalisé

Tous les labs sont faits par moi, sur mes propres machines virtuelles
(VirtualBox, Windows 11 et Ubuntu) : installation, commandes, captures
d'écran et dépannage.

Je me fais aider par un assistant IA (Claude) pour structurer et relire
les comptes rendus, comme on le ferait avec un collègue. Chaque commit
est relu et validé par moi.

Chaque commande publiée ici, je sais l'expliquer et la refaire.
