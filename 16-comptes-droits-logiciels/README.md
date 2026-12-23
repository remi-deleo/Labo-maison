# Lab 16 — Comptes, droits et logiciels : administrer un poste Windows au moindre privilège

> Dates : 17 et 18/12/2026 · Poste : VM Windows11-Labo (VirtualBox)
> Thème : comptes locaux · UAC · permissions NTFS · winget · net user, icacls, whoami

## Objectif

1. **Savoir qui est administrateur** du poste, et ce que l'UAC change.
2. **Créer un compte standard** et lui donner, puis lui retirer, un droit sur un dossier.
3. **Installer, vérifier et désinstaller un logiciel** en ligne de commande avec `winget`.
4. **Remettre le poste en état.**

## Partie 1 — Qui a quels droits ?

`whoami /groups`, dans une fenêtre PowerShell normale :

![Groupes du compte courant](captures/01-whoami-groupes.png)

Mon compte est membre des Administrateurs, mais ce groupe est marqué « utilisé pour les refus uniquement » et le niveau obligatoire est **moyen**. C'est l'effet de l'**UAC** (User Account Control) : même un administrateur travaille avec des droits limités tant qu'il n'a pas accepté une élévation.

`net user`, puis `net localgroup Administrateurs` :

![Comptes locaux et administrateurs](captures/02-comptes-et-administrateurs.png)

**Problème rencontré :** `net localgroup Administrators` échoue avec l'erreur 1376. Le nom du groupe dépend de la langue de Windows : ici, `Administrateurs`.

`net user invité` confirme que le compte Invité est désactivé (`Compte : actif — Non`) :

![Compte Invité inactif](captures/03-compte-invite.png)

## Partie 2 — Créer un compte et gérer ses droits

Dans un PowerShell administrateur, création d'un compte de test (mot de passe masqué, compte supprimé en fin de lab) :

![Création du compte sophie](captures/04-creation-sophie.png)

`sophie` appartient seulement au groupe **Utilisateurs** : c'est un compte standard.

Je lui donne ensuite le droit de modification sur `C:\Partage-Compta`. **Problème rencontré :**

![Erreur PowerShell sur les parenthèses](captures/05-icacls-erreur-parentheses.png)

PowerShell interprète les parenthèses comme du code. Il faut mettre l'argument entre apostrophes :

```powershell
icacls C:\Partage-Compta /grant 'sophie:(OI)(CI)M'
icacls C:\Partage-Compta
```

![Droit ajouté](captures/06-icacls-ajout-droit.png)

| Code | Signification |
|---|---|
| `F` / `M` / `RX` | contrôle total / modification / lecture et exécution |
| `(OI)(CI)` | s'applique aussi aux fichiers et aux sous-dossiers |
| `(I)` | droit hérité du dossier parent |

Retrait du droit : `icacls C:\Partage-Compta /remove sophie`

![Droit retiré](captures/07-icacls-retrait-droit.png)

**Observation importante :** la ligne `sophie` a disparu, mais **Utilisateurs authentifiés** garde un droit de modification hérité de `C:\`. Sophie peut donc encore modifier ce dossier. Retirer une ligne ne suffit pas : il faut lire **toute** la liste. Pour un vrai dossier de comptabilité, il faudrait couper l'héritage et n'autoriser que le groupe concerné.

Remise en état, dossier et compte supprimés :

![Remise en état](captures/08-remise-en-etat.png)

## Partie 3 — Installer un logiciel avec winget

`winget search 7zip`

![Recherche](captures/09-winget-search.png)

Plusieurs paquets ont un nom proche. Je vérifie l'éditeur et le site officiel avant d'installer : `winget show --id 7zip.7zip`

![Fiche du paquet](captures/10-winget-show.png)

Installation par identifiant exact : `winget install --id 7zip.7zip -e`. L'UAC demande l'élévation :

![UAC à l'installation](captures/11-uac-installation.png)

**Éditeur : Inconnu** signifie que le fichier n'a pas de signature numérique reconnue. Ce n'est pas la preuve d'un fichier malveillant, mais on vérifie sa provenance avant de cliquer sur Oui.

### Vérifier l'installation

![Vérification](captures/12-verification-installation.png)

- `winget list 7zip` : présent, version 26.06.
- `Test-Path "C:\Program Files\7-Zip"` : `True`.
- Clés de registre `Uninstall` : **aucun résultat**, dans les trois emplacements interrogés.

> Limite : je n'ai pas trouvé pourquoi 7-Zip n'apparaît pas dans ces clés. Je retiens qu'un inventaire doit croiser plusieurs sources.

### Mises à jour et désinstallation

`winget upgrade` liste les logiciels en retard de version, ici 3 :

![Mises à jour disponibles](captures/13-winget-upgrade.png)

`winget uninstall --id 7zip.7zip -e` : nouvelle demande de l'UAC, puis contrôle avec `winget list`.

![UAC à la désinstallation](captures/14-uac-desinstallation.png)

![Désinstallation vérifiée](captures/15-desinstallation.png)

## Ce que j'en retiens

- **Moindre privilège :** un compte standard au quotidien, l'élévation seulement quand elle est nécessaire. Un utilisateur standard doit saisir des identifiants administrateur, et on ne les lui communique jamais.
- **Droits NTFS :** lire toute la liste, héritage compris, avant de conclure.
- **winget :** installer avec `--id` et `-e` pour ne pas prendre un paquet au nom ressemblant.
- **Angle SOC :** un compte administrateur inconnu peut être une **persistance**, et un outil de prise en main à distance que personne n'a demandé est suspect. Je ne supprime rien : j'isole le poste sans l'éteindre, je garde les preuves, j'ouvre un ticket et j'escalade au N2.
- Commandes utilisées : `whoami /groups` · `net user` · `net localgroup` · `icacls` · `winget` · `Test-Path`.
