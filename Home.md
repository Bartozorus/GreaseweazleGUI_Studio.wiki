# Greaseweazle Studio

Interface graphique Windows pour les [Greaseweazle host tools](https://github.com/keirf/greaseweazle) de Keir Fraser. Elle pilote `gw.exe` pour lire, écrire, convertir et contrôler des disquettes, avec un accent sur la préservation de disquettes Amiga. L'application tient dans un seul script PowerShell / WinForms, `GreaseweazleGUI.ps1`, également livré compilé en `GreaseweazleGUI.exe`.

![Onglet Écriture](images/ecriture.png)

## Téléchargement

Dernière version : page [Releases](https://github.com/Bartozorus/GreaseweazleGUI_Studio/releases). Chaque release contient l'exécutable et le script `.ps1`, fonctionnellement identiques. L'exécutable de la dernière release est signé avec le certificat auto-signé du projet ; certaines releases antérieures contiennent un exécutable non signé. Historique des versions : [CHANGELOG](https://github.com/Bartozorus/GreaseweazleGUI_Studio/blob/main/CHANGELOG.md).

## Pages

| Page | Contenu |
|---|---|
| [Installation](Installation) | Prérequis, mise en place à côté de `gw.exe`, langue, SmartScreen |
| [Écriture](Écriture) | Onglet Écriture : image, format, profil de précompensation, options |
| [Précompensation et calibration](Précompensation-et-calibration) | Principe, calibration automatique, courbe par cylindre |
| [Écriture lente](Écriture-lente) | Tête 0 puis tête 1, précompensation et calibration par tête |
| [Contrôle après écriture](Contrôle-après-écriture) | Relecture de toutes les pistes, réécriture des pistes faibles |
| [Qualité et alignement](Qualité-et-alignement) | Mesure de qualité de lecture, réglage d'un lecteur |
| [Autres onglets](Autres-onglets) | Bibliothèque, Lecture, Conversion, Comparaison, Outils, Délais, Commande libre |
| [Configuration et fichiers](Configuration-et-fichiers) | Fichier de configuration, fichiers temporaires, index |
| [Dépannage](Dépannage) | Messages fréquents et leurs causes |
| [Compilation et publication](Compilation-et-publication) | Build-Exe, signature, workflow de release |

## En bref

- Les 13 actions de `gw` : `info`, `read`, `write`, `convert`, `erase`, `clean`, `seek`, `delays`, `update`, `pin`, `reset`, `bandwidth`, `rpm`.
- Profil de précompensation déduit de l'image : IPF par les bits par piste, SCP par le flux, HFE par les bits par piste de sa table des pistes (HFE v3 : par le débit).
- Calibration automatique de la précompensation pour le lecteur d'écriture, avec une valeur par cylindre, commune aux deux têtes ou propre à chaque tête.
- Contrôle de toutes les pistes après écriture et réécriture automatique des seules pistes faibles.
- Bibliothèque d'images avec index persistant et recherche instantanée, archives ZIP lues à la volée, boutons Écriture rapide et Écriture lente avec calibration automatique.
- Interface en français ou en anglais, choisie d'après la langue de Windows.

## Licence

Code sous licence MIT. Greaseweazle est un projet de Keir Fraser, dont les host tools sont dans le domaine public (Unlicense). Ce projet n'est pas affilié à Greaseweazle.
