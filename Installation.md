# Installation

## Prérequis

- Windows 10 ou 11.
- Windows PowerShell 5.1, inclus dans Windows, ou PowerShell 7 pour le script. L'exécutable s'appuie sur Windows PowerShell 5.1.
- .NET Framework 4.x, inclus dans Windows : WinForms et compilation à la volée des helpers C# (comparaison rapide, analyse de flux SCP, index de la bibliothèque). Si cette compilation échoue, la comparaison et la recherche de la bibliothèque basculent sur des chemins PowerShell plus lents. L'analyse de flux n'a pas de repli : la mesure de l'onglet Qualité et alignement, la calibration et le contrôle après écriture sont alors indisponibles, et le profil Auto traite une image SCP comme une image secteur, en standard 2 µs. Les boutons Écriture rapide et Écriture lente écrivent alors sans calibration automatique.
- Greaseweazle host tools : `gw.exe`, extrait de l'archive Windows d'une [release Greaseweazle](https://github.com/keirf/greaseweazle/releases). Développé et testé avec la version 1.23.

## Mise en place

1. Extraire les Greaseweazle host tools, par exemple dans `C:\greaseweazle-1.23\`.
2. Copier dans ce même répertoire `GreaseweazleGUI.exe`, depuis les [Releases](https://github.com/Bartozorus/GreaseweazleGUI_Studio/releases), ou `GreaseweazleGUI.ps1`.
3. Lancer l'exécutable par double-clic, ou le script :

```powershell
powershell -ExecutionPolicy Bypass -File .\GreaseweazleGUI.ps1
```

`gw.exe` est cherché dans le répertoire de l'exécutable ou du script, y compris depuis un partage réseau (chemin UNC). S'il est absent, le bandeau affiche « gw.exe introuvable » et le journal le signale au démarrage.

## Langue

La langue suit la langue d'affichage de Windows : français si elle est française, anglais sinon. Pour forcer :

```powershell
.\GreaseweazleGUI.exe -Language en
```

Le paramètre `-Language fr` ou `-Language en` fonctionne aussi avec le script.

## SmartScreen et antivirus

L'exécutable est produit par PS2EXE, qui embarque le script dans un hôte .NET. Ce type de binaire déclenche souvent SmartScreen et des faux positifs antivirus. L'exécutable de la dernière release est signé avec un certificat auto-signé du projet, qui garantit l'intégrité du fichier mais n'est pas reconnu par Windows sur un poste tiers. Certaines releases antérieures contiennent un exécutable non signé. En cas de doute, utilisez le script `.ps1`, lisible et fonctionnellement identique.
