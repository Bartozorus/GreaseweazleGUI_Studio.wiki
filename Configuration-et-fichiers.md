# Configuration et fichiers

## Fichiers créés à l'exécution

| Emplacement | Contenu |
|---|---|
| `GreaseweazleGUI.json`, à côté du script ou de l'exécutable | Configuration : options des onglets, état de la fenêtre, profils et courbes de précompensation calibrés, référence de l'onglet Qualité |
| `%TEMP%\GreaseweazleGUI\` | Extractions ZIP, images intermédiaires de comparaison, flux de mesure et de contrôle (`.scp`), motif de test de la calibration (`precomp-pattern.hfe`) |
| `%LOCALAPPDATA%\GreaseweazleGUI\index-*.tsv` | Index de la bibliothèque, un fichier par racine indexée |

## Configuration

La configuration est enregistrée automatiquement à chaque lancement de gw, à la fermeture et par le bouton Paramètres. Le bouton Réinitialiser, après confirmation, remet les options de l'interface à leurs valeurs par défaut et supprime le fichier, sans effet sur le Greaseweazle, les images ni l'index de la bibliothèque. Il ne touche pas aux profils et courbes de précompensation calibrés, ni à la référence de l'onglet Qualité : ces données restent en mémoire, le champ `--precomp` reprend le profil standard calibré, et le fichier est recréé avec elles au prochain enregistrement, au plus tard à la fermeture. Pour revenir aux profils d'origine, utiliser le bouton « Effacer les calibrations » de l'onglet Écriture. Pour effacer seulement la référence, utiliser le bouton Réinitialiser de l'onglet Qualité et alignement. Un fichier illisible est ignoré au démarrage : les valeurs par défaut sont conservées et le journal le signale.

Sections de la clé `write` utiles à connaître :

| Clé | Contenu |
|---|---|
| `precompStd`, `precompLong` | Profils communs des familles standard 2 µs et long track |
| `precompCurves` | Courbes calibrées : `std`, `long` (communes), `std_h0`, `std_h1`, `long_h0`, `long_h1` (par tête, [écriture lente](Écriture-lente)) |
| `precomp`, `precomp1` | Contenu des champs `--precomp` de la tête 0, ou commun, et de la tête 1 |
| `slowWrite` | Case Écriture lente |
| `postCheck`, `repairMax` | Contrôle après écriture et nombre de passes de réécriture |
| `calMode` | Test de calibration : 0 standard, 1 fin |

Une courbe enregistrée contient le lecteur, la date, le modèle retenu, le profil, la valeur de chaque cylindre et les mesures avec leur incertitude.
