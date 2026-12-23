# Lab 15 — Ports et connexions TCP : remonter d'une connexion au processus

> Date : 15/12/2026 · Poste : VM Windows11-Labo (VirtualBox, NAT)
> Thème : couche transport · netstat, tasklist, Get-NetTCPConnection, Test-NetConnection · scénario SOC

## Objectif

1. **Lister les connexions** d'un poste et retrouver le programme responsable de chacune.
2. **Repérer les ports en écoute.**
3. **Tester un port distant** et distinguer « la machine répond » de « le service répond ».
4. **Dérouler un scénario SOC** : une connexion sur le port 4444, du constat à l'escalade.

## Partie 1 — Qui parle à qui ?

`netstat -ano | findstr ESTABLISHED`

![Connexions établies](captures/01-netstat-established.png)

Colonnes : protocole, adresse locale et port, adresse distante et port, état, **PID** (numéro du processus). Côté local, les ports sont **éphémères** (49152 à 65535 sous Windows) ; côté distant, on lit le service : 443 pour HTTPS, 80 pour HTTP.

Le PID mène au programme : `tasklist /FI "PID eq 4004"`

![Du PID au processus](captures/02-tasklist-pid.png)

| PID | Processus | Interprétation |
|---|---|---|
| 4004 | msedge.exe | navigateur |
| 4684, 7500 | svchost.exe | services Windows |
| 8172 | MicrosoftEdgeUpdate.exe | mise à jour d'Edge |
| 1736 | aucun résultat | processus terminé entre les deux commandes |

**Observation :** le PID 1736 avait disparu au moment du `tasklist`. Un processus peut être très court : en enquête, on relève le PID et le nom **tout de suite**.

## Partie 2 — Les ports en écoute

`Get-NetTCPConnection -State Listen | Sort-Object LocalPort | Select-Object LocalAddress,LocalPort,OwningProcess`

![Ports en écoute](captures/03-ports-listen.png)

- **135** (RPC), **139** et **445** (partage de fichiers Windows) : présents par défaut.
- **7680**, PID 7500 : Optimisation de la distribution, le partage des mises à jour Windows.
- **3389** (RDP) absent : le bureau à distance est désactivé.
- `0.0.0.0` et `::` = écoute sur toutes les interfaces. `::1` = écoute uniquement pour le poste lui-même.

## Partie 3 — Tester un port distant

```
Test-NetConnection google.com -Port 443
Test-NetConnection google.com -Port 23
```

![443 ouvert, 23 injoignable](captures/04-test-443-true-23-false.png)

Port 443 : `TcpTestSucceeded : True`. Port 23 (Telnet) : `False`, alors que `PingSucceeded` vaut `True`.

**Observation :** un ping réussi ne prouve pas que le service fonctionne. Le ping utilise ICMP (couche 3) et ne teste aucun port ; le service se vérifie en TCP (couche 4).

## Partie 4 — Scénario SOC : une connexion sur le port 4444

Le port **4444** est le port par défaut de Metasploit, un outil de test d'intrusion : le voir sur un poste de bureautique mérite une vérification. Simulation sans danger, limitée à la VM (`127.0.0.1`), dans PowerShell :

```powershell
$l = [System.Net.Sockets.TcpListener]::new([ipaddress]::Loopback, 4444); $l.Start()
$c = New-Object System.Net.Sockets.TcpClient('127.0.0.1', 4444)
netstat -ano | findstr 4444
```

![Connexion sur le port 4444](captures/05-netstat-4444.png)

Une ligne `LISTENING` et deux lignes `ESTABLISHED`, car les deux bouts de la connexion sont sur la même machine. Toutes portent le PID **8136** :

![Le PID 8136 est powershell.exe](captures/06-tasklist-4444.png)

C'est `powershell.exe`. Dans un cas réel, PowerShell connecté à une adresse inconnue sur le port 4444 serait une alerte sérieuse.

Après fermeture de la connexion et de l'écoute, plus rien sur ce port :

![Port 4444 refermé](captures/07-4444-ferme.png)

**Conduite à tenir dans un cas réel (N1) :**
1. Relever l'adresse distante, le port, le PID, le processus, l'utilisateur et l'heure.
2. Vérifier la réputation de l'adresse et si un test d'intrusion est prévu.
3. **Isoler** le poste du réseau **sans l'éteindre**, pour garder les preuves en mémoire.
4. Ouvrir un **ticket** avec les captures et **escalader** au N2.

## Ce que j'en retiens

- Le réflexe : **connexion → PID → processus → est-ce normal sur ce poste ?**
- **Un port seul ne prouve rien.** 4444 peut être légitime, et un attaquant peut passer par le 443. C'est l'ensemble port, processus et destination qui alerte.
- **Ping OK ne veut pas dire service OK.**
- **À améliorer :** j'ai travaillé dans un PowerShell administrateur alors que ces commandes n'en ont pas besoin. Moindre privilège : une fenêtre normale suffit.
- Commandes utilisées : `netstat -ano` · `tasklist /FI` · `Get-NetTCPConnection` · `Test-NetConnection`.
