# Lab 13 — Suivre le chemin d'un paquet : tracert, nslookup et fichier hosts

> Date : 07/12/2026 · Postes : VM Windows11-Labo (VirtualBox, NAT) et PC hôte (Windows 11)
> Thème : routage · TTL · DNS · fichier hosts · tracert, nslookup, ping

## Objectif

Aller plus loin que le lab 11 (pannes DNS et DHCP) :

1. **Voir le trajet** d'un paquet jusqu'à un serveur sur Internet avec `tracert`, et comprendre pourquoi certains sauts restent muets.
2. **Comparer** ce trajet vu depuis la VM et depuis le PC hôte.
3. **Comprendre l'ordre de résolution des noms** sous Windows : fichier `hosts` d'abord, DNS ensuite, et pourquoi `ping` et `nslookup` peuvent donner deux réponses différentes.

## Rappel : comment marche tracert

Chaque paquet IP porte un **TTL** (Time To Live), un compteur que chaque routeur diminue de 1. Quand il tombe à 0, le routeur jette le paquet et renvoie un message ICMP « délai dépassé » à l'expéditeur.
`tracert` envoie des paquets avec un TTL de 1, puis 2, puis 3… et note qui répond à chaque fois : on obtient la liste des routeurs (sauts) jusqu'à la destination. L'option `-d` évite de traduire chaque adresse en nom, ce qui accélère la commande.

## Partie 1 — tracert depuis la VM (mode NAT)

Commande, dans PowerShell : `tracert -d 1.1.1.1`

![tracert depuis la VM](captures/01-tracert-vm-nat.png)

| Saut | Réponse | Interprétation |
|---|---|---|
| 1 | 10.0.2.2, < 1 ms | passerelle NAT de VirtualBox |
| 2 à 9 | `* * *` | sauts invisibles depuis la VM |
| 10 | 1.1.1.1, 6 à 17 ms | destination atteinte |

**Observation :** la destination répond, donc le réseau fonctionne. Mais les routeurs intermédiaires restent muets. Le NAT de VirtualBox ne renvoie pas à la VM les messages ICMP « délai dépassé » des routeurs. Ce n'est pas une panne : c'est une limite de l'environnement.

## Partie 2 — tracert depuis le PC hôte

Même commande sur le PC hôte : `tracert -d 1.1.1.1`

![tracert depuis le PC hôte](captures/02-tracert-pc-hote.png)

| Saut | Adresse | Interprétation |
|---|---|---|
| 1 | 192.168.1.1 | box Internet (passerelle du réseau maison) |
| 2 à 4 | 80.10.x, 193.251.x | réseau du fournisseur d'accès |
| 5 | `* * *` | routeur qui ne répond pas à l'ICMP (filtrage volontaire) |
| 6 à 8 | 193.251.x, 162.158.x | sortie du FAI, puis réseau de Cloudflare |
| 9 | 1.1.1.1 | destination atteinte, 4 à 6 ms |

**Observations :**
- La VM compte **un saut de plus** (10 au lieu de 9) : la passerelle NAT de VirtualBox s'ajoute devant la box.
- Un seul saut en `* * *` au milieu d'un trajet qui aboutit = un routeur qui **filtre l'ICMP**, pas une coupure. Si **tous** les sauts suivants étaient en `* * *` et que la destination ne répondait pas, la coupure serait à cet endroit.

## Partie 3 — nslookup et ping vers un même nom

```
nslookup example.com
ping example.com
```

![nslookup et ping example.com](captures/03-nslookup-ping-example.png)

- `nslookup` interroge le serveur DNS configuré (`lan.home`, 192.168.1.1, la box) et renvoie **quatre adresses** : deux IPv6 et deux IPv4. Un même nom peut pointer vers plusieurs serveurs (répartition de charge).
- « Réponse ne faisant pas autorité » : la box a répondu depuis son cache, ce n'est pas le serveur DNS officiel du domaine.
- `ping` en a choisi une (104.20.23.154) : 4 réponses sur 4, 0 % de perte, TTL = 57.

## Partie 4 — Le fichier hosts court-circuite le DNS

Le fichier `C:\Windows\System32\drivers\etc\hosts` est consulté **avant** le DNS. Une ligne qu'on y ajoute l'emporte sur la réponse du serveur DNS.

![fichier hosts d'origine](captures/04-fichier-hosts.png)

**Manipulation** (sur le PC hôte, Bloc-notes lancé en administrateur, filtre « Tous les fichiers ») :
1. Ajout à la fin du fichier `hosts` d'une ligne qui associe `example.com` à une autre adresse IP que la vraie.
2. `ping example.com` : le ping part vers l'adresse écrite dans le fichier `hosts`.
3. `nslookup example.com` : la réponse reste la vraie adresse, donnée par le serveur DNS de la box.
4. Suppression de la ligne, `ipconfig /flushdns`, nouveau `ping` : retour à l'adresse normale.

**Observation :** `ping` passe par le système de résolution de Windows, qui lit le fichier `hosts` en premier. `nslookup`, lui, interroge **directement** le serveur DNS et ignore le fichier `hosts`. Quand les deux commandes ne donnent pas la même adresse, il faut regarder le fichier `hosts`.

> Limite : je n'ai pas fait de capture du résultat de cette simulation, seulement du fichier `hosts` d'origine.

## Ce que j'en retiens

- **`* * *` sur un saut isolé** = routeur qui filtre l'ICMP ; **`* * *` jusqu'au bout** = coupure à cet endroit.
- `tracert` depuis une VM en NAT ne montre pas les routeurs intermédiaires : pour diagnostiquer, je teste aussi depuis le poste physique.
- **`ping` et `nslookup` en désaccord sur une adresse** → je vérifie le fichier `hosts`.
- **Angle sécurité :** un malware peut modifier le fichier `hosts` pour envoyer l'utilisateur vers un faux site (banque, messagerie) alors que le DNS de l'entreprise est sain. C'est une modification **locale au poste**, à ne pas confondre avec un serveur DNS détourné, qui touche tout le réseau. En SOC, une modification du fichier `hosts` est un indicateur à surveiller.
- Commandes utilisées : `tracert -d` · `nslookup` · `ping` · `ipconfig /flushdns`.
