# Lab 14 — NAT et redirection de ports : voir la traduction d'adresses et ouvrir un accès à une VM

> Date : 10/12/2026 · Postes : PC hôte (Windows 11) et VM Windows11-Labo (VirtualBox, NAT)
> Thème : NAT / PAT · redirection de ports · RDP · Test-NetConnection, Get-NetTCPConnection

## Objectif

1. **Voir le NAT à l'œuvre** : pourquoi la VM et le PC hôte sortent sur Internet avec la même adresse.
2. **Créer une redirection de ports** vers le bureau à distance (RDP) de la VM, et prouver son effet par un test avant / après.
3. **Remettre en état** et vérifier que l'accès est bien refermé.

## Rappel : NAT, PAT et redirection de ports

- **NAT** (Network Address Translation) : le routeur remplace l'adresse IP privée source par la sienne quand un paquet sort.
- **PAT** (Port Address Translation) : plusieurs appareils partagent la même IP. Le routeur les distingue grâce au **port source** et note chaque correspondance dans sa table NAT.
- **Redirection de ports** : règle qui dit « ce qui arrive sur tel port part vers telle machine interne, tel port ». Sans elle, une connexion entrante non demandée n'aboutit pas.

## Partie 1 — Un double NAT

Sur le PC hôte : `ipconfig`

![ipconfig du PC hôte](captures/01-ipconfig-hote.png)

Puis l'adresse vue depuis Internet : `curl.exe -4 -s https://ifconfig.me/ip`

![IP publique vue depuis l'hôte](captures/02-ip-publique-hote.png)

La première commande, sans `-4`, avait renvoyé mon adresse **IPv6** publique. L'option `-4` force l'IPv4, la seule concernée par ce NAT.

Dans la VM : `ipconfig`, puis la même requête.

![ipconfig et IP publique depuis la VM](captures/03-vm-ipconfig-ip-publique.png)

| Poste | IPv4 | Passerelle | IPv4 publique |
|---|---|---|---|
| PC hôte | 192.168.1.20 | 192.168.1.1 (box) | masquée |
| VM | 10.0.2.15 | 10.0.2.2 (NAT VirtualBox) | la même que l'hôte |

**Observation :** le paquet de la VM est traduit **deux fois**, d'abord par le NAT de VirtualBox, puis par la box. Vus d'Internet, les deux postes ont la même adresse.

> Les adresses publiques et les adresses IPv6 sont masquées sur les captures.

## Partie 2 — Rediriger un port vers le bureau à distance de la VM

**1. Le service écoute-t-il ?** Bureau à distance activé dans la VM, puis :
`Get-NetTCPConnection -LocalPort 3389 -State Listen`

![RDP en écoute dans la VM](captures/04-vm-rdp-listen.png)

La VM attend des connexions sur le port 3389, en IPv4 (`0.0.0.0`) et en IPv6 (`::`).

**2. Test avant la règle**, depuis l'hôte : `Test-NetConnection 127.0.0.1 -Port 13389`

![Test avant la règle : False](captures/05-test-avant-regle-false.png)

`TcpTestSucceeded : False` : le service tourne dans la VM, mais rien n'y conduit depuis l'hôte.

**3. Création de la règle** dans VirtualBox (Configuration > Réseau > Redirection de ports) :

![Règle de redirection](captures/06-regle-redirection.png)

L'IP hôte est `127.0.0.1` (loopback, le PC lui-même) : seul mon PC peut utiliser cet accès. En laissant ce champ vide, d'autres appareils du réseau local pourraient l'atteindre.

**4. Même test après la règle :**

![Test après la règle : True](captures/07-test-apres-regle-true.png)

`TcpTestSucceeded : True`. Avec `mstsc` vers `127.0.0.1:13389`, la demande d'identifiants s'affiche :

![Demande d'identifiants RDP](captures/08-mstsc-connexion.png)

## Partie 3 — Remise en état

Règle supprimée, bureau à distance désactivé, puis même test :

![Test après remise en état : False](captures/09-test-remise-en-etat-false.png)

Retour à `False` : l'accès est refermé, et c'est vérifié.

## Ce que j'en retiens

- **Un service qui écoute n'est pas forcément joignable** : il faut aussi un chemin jusqu'à lui (redirection, pare-feu, VPN).
- **Tester avant et après** un changement prouve que c'est bien lui qui a produit l'effet.
- `PingSucceeded : True` avec `TcpTestSucceeded : False` : la machine répond, mais pas le service sur ce port.
- **Angle sécurité :** rediriger le port 3389 d'une box vers un poste l'expose aux scans et à la force brute, une porte d'entrée connue des rançongiciels. Le bon choix est un accès par **VPN avec MFA**. Changer le numéro de port ne protège pas.
- **Côté SOC :** derrière un NAT, l'IP publique ne suffit pas à identifier un poste. Il faut les journaux NAT avec l'**heure exacte** et le **port source**.
- Commandes utilisées : `ipconfig` · `curl.exe -4` · `Get-NetTCPConnection` · `Test-NetConnection` · `mstsc`.
