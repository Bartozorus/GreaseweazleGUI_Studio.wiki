# Configuration et fichiers

## En bref

Tu n'as rien à enregistrer toi-même : l'application retient tes réglages dans un fichier, `GreaseweazleGUI.json`, placé à côté d'elle. Le bouton « Réinitialiser » du bas de la fenêtre remet l'interface à zéro **sans** toucher aux calibrations du lecteur ; pour effacer celles-ci, il y a le bouton « Effacer les calibrations » de l'onglet « Écriture ». Chaque restauration laisse ses fichiers dans `Documents\Greaseweazle Studio\Restaurations` (dossier par défaut) : la lecture de l'original, la relecture de la copie (seulement avec un format) et un rapport. Enfin, l'application range ses fichiers de travail dans `%TEMP%\GreaseweazleGUI` et ne les supprime pas en fin d'opération : tu peux faire le ménage quand elle est fermée.

## Pas à pas

### Retrouver tes fichiers

| Tu cherches | Où regarder |
|---|---|
| Tes réglages et tes calibrations | `GreaseweazleGUI.json`, dans le dossier de `GreaseweazleGUI.exe` et de `gw.exe` |
| Les fichiers d'une restauration | Le dossier du cadre « 3. Sauvegarde de l'original » de l'onglet « Restauration » ; par défaut `Documents\Greaseweazle Studio\Restaurations` |
| Les fichiers de travail (extractions ZIP, mesures, sondes) | `%TEMP%\GreaseweazleGUI` |
| L'index de recherche de la Bibliothèque | `%LOCALAPPDATA%\GreaseweazleGUI` |

Pour ouvrir un dossier qui commence par `%TEMP%` ou `%LOCALAPPDATA%`, colle son chemin tel quel dans la barre d'adresse de l'Explorateur de fichiers, puis appuie sur Entrée : Windows remplace lui-même ces noms par le vrai chemin. Le journal de démarrage affiche aussi ces deux dossiers, sur les lignes `Extraction  :` et `Index       :`.

### Enregistrer ou remettre à zéro les réglages

1. Les réglages s'enregistrent seuls à chaque lancement d'une commande gw et à la fermeture de la fenêtre. Pour forcer un enregistrement, clique sur « Enregistrer », dans la barre du bas : le journal affiche `Paramètres enregistrés : ` suivi du chemin du fichier.
2. Pour tout remettre à zéro, clique sur « Réinitialiser » puis sur « Oui » dans la fenêtre « Réinitialiser les paramètres ». Les champs reprennent leurs valeurs par défaut et le fichier est supprimé ; le journal affiche `Configuration supprimée, valeurs par défaut restaurées.`
3. Tes calibrations survivent à cette remise à zéro : elles restent en mémoire et sont réécrites dans un nouveau fichier au prochain enregistrement, au plus tard à la fermeture.

« Enregistrer » et « Réinitialiser » sont grisés pendant une commande gw et pendant toute une restauration.

### Effacer les calibrations

1. Ouvre l'onglet « Écriture ».
2. Clique sur « Effacer les calibrations », sur la ligne de calibration, et confirme. Toutes les courbes, communes et par tête, sont supprimées, et les profils de précompensation reprennent leurs valeurs d'origine (voir [Précompensation et calibration](Précompensation-et-calibration)).

Le bouton est refusé pendant une calibration ou une écriture. La référence de l'onglet « Qualité & alignement » s'efface à part, avec le bouton « Réinitialiser » de cet onglet.

### Faire le ménage

1. Ferme Greaseweazle Studio.
2. Ouvre `%TEMP%\GreaseweazleGUI` et supprime ce que tu veux : l'application recrée le dossier et ses fichiers au besoin.
3. Les fichiers de restauration, eux, sont les tiens : ne supprime `<nom> - original` que si tu n'as plus besoin de cette sauvegarde de la disquette d'origine.

### Changer de PC ou de lecteur

- Pour garder tes réglages sur un autre PC, copie `GreaseweazleGUI.json` à côté de `GreaseweazleGUI.exe` sur ce PC, application fermée.
- Après un changement de lecteur de disquette, refais une calibration : une calibration retient la lettre du lecteur (`A`, `B`, `0`, `1` ou `2`), pas le lecteur physique, car aucun lecteur de disquette ne donne d'identifiant lisible.

## Exemple 1 : le dossier d'une restauration

Tu as restauré deux fois une disquette Amiga en lui donnant le nom « Workbench 1.3 » (champ « Nom : » du cadre « 3. Sauvegarde de l'original »), avec le format `amiga.amigados` et le dossier par défaut. Le dossier contient :

```
Documents\Greaseweazle Studio\Restaurations\
  Workbench 1.3 - original.adf
  Workbench 1.3 - copie relue.adf
  Workbench 1.3 - rapport.txt
  Workbench 1.3 (2) - original.adf
  Workbench 1.3 (2) - copie relue.adf
  Workbench 1.3 (2) - rapport.txt
```

| Fichier | Contenu |
|---|---|
| `... - original.adf` | La lecture de la disquette d'origine : ta sauvegarde. L'extension suit le format : `.adf` pour `amiga.*`, `.st` pour `atarist.*`, `.img` pour `ibm.*`, et `.scp` pour la « Copie exacte du flux ». Un ADF double densité fait 901 120 octets (80 cylindres × 2 têtes × 11 secteurs × 512 octets). |
| `... - copie relue.adf` | La relecture de la copie, utilisée pour la comparaison finale secteur par secteur. Absent en « Copie exacte du flux », qui n'a pas de comparaison par secteur. |
| `... - rapport.txt` | Le compte rendu de la restauration (voir ci-dessous). |
| `(2)` | Ajouté parce qu'une restauration du même nom existait déjà : l'application n'écrase jamais une restauration précédente. Viennent ensuite `(3)`, `(4)`... |

Sans nom, les fichiers s'appellent d'après la date et l'heure, par exemple `disquette 2026-10-15 14h05 - original.adf`. Les caractères interdits dans un nom de fichier Windows sont remplacés par `_`.

Le rapport d'une restauration réussie ressemble à ceci (la durée et les chemins dépendent de ta restauration) :

```
Greaseweazle Studio v12.0 - rapport de restauration
Date        : 15/10/2026 14:05, durée ... min
Disquette   : Workbench 1.3
Mode        : secteur par secteur, format amiga.amigados
Lecteurs    : origine A, destination A
Original lu : C:\Users\<ton nom>\Documents\Greaseweazle Studio\Restaurations\Workbench 1.3 - original.adf
Copie relue : C:\Users\<ton nom>\Documents\Greaseweazle Studio\Restaurations\Workbench 1.3 - copie relue.adf
Règles      : lecture 5 tours, 10 essais x 3 séries ; écriture tête par tête, calibration par tête en test fin si besoin, pré-effacement, vérification gw, 20 essais par piste ; contrôle de toutes les pistes, 5 passes de réécriture au plus ; relecture finale sans nouvel essai.

Étapes :
  [OK]    Lire la disquette d'origine : Workbench 1.3 - original.adf
  [OK]    Vérifier la lecture : 1760/1760 secteurs lus
  [OK]    Changer de disquette
  [OK]    Vérifier la disquette de destination : ce n'est pas l'original
  [OK]    Calibrer le lecteur, tête par tête : calibration existante, à jour
  [OK]    Écrire la tête 0 puis la tête 1
  [OK]    Contrôler toutes les pistes : 160/160 pistes saines
  [OK]    Comparer la copie à l'original : identique, 1760 secteurs

CONTRÔLE APRÈS ÉCRITURE : 160/160 pistes saines

Verdict     : RESTAURATION RÉUSSIE
```

| Partie | Ce qu'elle dit |
|---|---|
| `Date` | Date et heure de fin, puis durée totale en minutes. |
| `Mode` | `secteur par secteur, format ...` quand un format est choisi, `copie exacte du flux` sinon. |
| `Lecteurs` | Les réglages « Lecteur : » des cadres 1 et 2. Ici le même lecteur : tu as changé de disquette quand l'application te l'a demandé. |
| `Original lu`, `Copie relue` | Les chemins complets des deux fichiers. |
| `Règles` | Les règles strictes appliquées : 5 tours lus par piste, 10 essais répétés en 3 séries pour l'original ; 20 essais par piste à l'écriture ; 5 passes de réécriture au plus pour les pistes faibles ; relecture finale sans nouvel essai, car une bonne copie doit se relire du premier coup. |
| `Étapes` | Les huit étapes de l'onglet, avec leur état : `[OK]` réussie, `[ECHEC]` en échec, `[-]` non applicable, `[!]` à surveiller, `[ ]` pas atteinte, `[>]` en cours au moment de l'arrêt. 160 pistes = 80 cylindres × 2 têtes ; 1 760 secteurs = 160 pistes × 11 secteurs. |
| `CONTRÔLE APRÈS ÉCRITURE` | Le bilan du contrôle de toutes les pistes, quand il a eu lieu (voir [Contrôle après écriture](Contrôle-après-écriture)). |
| `Verdict` | `RESTAURATION RÉUSSIE`, ou `RESTAURATION ÉCHOUÉE : ` suivi de la raison. |

Le déroulement complet d'une restauration est décrit dans [Restaurer une disquette](Restaurer-une-disquette).

## Exemple 2 : les réglages du bandeau et de la restauration dans le fichier

Après la restauration ci-dessus, avec « Mode expert » décoché, `GreaseweazleGUI.json` contient notamment ces sections (extrait, mise en forme simplifiée ; l'ordre des clés peut varier) :

```json
"global": {
    "drive": "A",
    "device": "",
    "time": false
},
"ui": {
    "expert": false
},
"restore": {
    "source": "A",
    "target": "A",
    "format": "amiga.amigados",
    "folder": "C:\\Users\\<ton nom>\\Documents\\Greaseweazle Studio\\Restaurations"
}
```

| Clé | Signification |
|---|---|
| `global.drive` | Le réglage « Lecteur : » du bandeau. |
| `global.device` | Le champ « COM : » ; vide = détection automatique de la carte. |
| `global.time` | La case « Chrono ». |
| `ui.expert` | La case « Mode expert » : `false` = six onglets, `true` = tous les onglets. |
| `restore.source` | Le lecteur du cadre « 1. Disquette d'origine ». |
| `restore.target` | Le lecteur du cadre « 2. Disquette de destination ». |
| `restore.format` | Le format du cadre 1 : `flux` pour « Copie exacte du flux (disquette protégée ou format inconnu) », sinon le nom du format, par exemple `amiga.amigados`. |
| `restore.folder` | Le dossier du cadre 3. Vide = dossier par défaut ; après une restauration, le champ contient le chemin complet du dossier utilisé, et c'est lui qui est enregistré. |

Le champ « Nom : » n'est pas enregistré : chaque restauration reçoit le sien, ou la date et l'heure.

## Si ça ne marche pas

| Ce qui se passe | Cause et solution |
|---|---|
| Le journal affiche `ERREUR sauvegarde configuration : ...` | Le dossier de l'application n'est pas accessible en écriture (`C:\Program Files`, partage réseau en lecture seule...). Déplace `gw.exe`, ses fichiers et `GreaseweazleGUI.exe` dans un dossier à toi, par exemple `C:\greaseweazle-1.23\`. |
| Le journal affiche `Configuration illisible, valeurs par défaut conservées : ...` | Le fichier est abîmé, souvent après une modification à la main. L'application démarre avec les valeurs par défaut, et le fichier sera **remplacé** au prochain enregistrement, au plus tard à la fermeture, calibrations comprises. Si tu veux tenter de le réparer, copie-le ailleurs avant de lancer une commande gw ou de fermer la fenêtre. |
| « Mode expert » s'est coché tout seul | Une action avait besoin d'un onglet masqué : l'application l'a coché pour afficher cet onglet. Ou ton fichier de réglages vient d'une version précédente, sans section `ui` : tous les onglets restent affichés, comme avant. Décoche-le si tu veux. |
| Le dossier `%TEMP%\GreaseweazleGUI` grossit | Rien n'y est supprimé en fin d'opération. Vide-le, application fermée. |
| La restauration refuse de démarrer : `Dossier de sauvegarde inaccessible : ...` | Le dossier du cadre « 3. Sauvegarde de l'original » ne peut pas être créé : chemin invalide, lecteur absent ou droits insuffisants. Choisis-en un autre avec le bouton à droite du champ, ou vide le champ pour revenir au dossier par défaut. |

Les autres problèmes sont rangés par situation dans la page [Dépannage](Dépannage).

## Détails techniques

### Fichiers créés par l'application

| Emplacement | Contenu |
|---|---|
| `GreaseweazleGUI.json`, à côté du script ou de l'exécutable | Configuration : options des onglets, état de la fenêtre, profils et courbes de précompensation calibrés, référence de l'onglet « Qualité & alignement », mode expert, réglages de la restauration. Créé et mis à jour automatiquement. Le supprimer, application fermée, efface ces calibrations et cette référence. |
| `%TEMP%\GreaseweazleGUI\` | Fichiers de travail, jamais supprimés en fin d'opération : images extraites des archives ZIP (sous leur propre nom) ; images intermédiaires de comparaison `cmp-AAAAMMJJ-HHMMSS-reference.<ext>` et `cmp-AAAAMMJJ-HHMMSS-disquette.<ext>` ; flux de mesure `align.scp` (« Qualité & alignement ») ; motif de test `precomp-pattern.hfe` et relecture `precomp-calib.scp` (calibration) ; flux `check-r<passe>-<n>.scp` (contrôle après écriture) ; sondes `restore-probe-AAAAMMJJ-HHMMSS.<ext>` (restauration). |
| `%LOCALAPPDATA%\GreaseweazleGUI\index-*.tsv` | Index de la bibliothèque, un fichier par racine indexée. |

Les fichiers à nom fixe (`align.scp`, `precomp-*`, `check-*`) sont remplacés à chaque usage ; ceux qui portent la date et l'heure (`cmp-*`, `restore-probe-*`) s'accumulent.

### Fichiers créés à ta demande

| Fichier | Origine |
|---|---|
| `<nom> - original.<ext>` | Restauration : lecture de la disquette d'origine. Mode secteur (format choisi) : image secteur lue avec `--format=<format> --revs=5 --retries=10 --seek-retries=2` ; extension `.adf` (`amiga.*`), `.st` (`atarist.*`) ou `.img` (`ibm.*`). « Copie exacte du flux » : flux `.scp` lu avec `--revs=5`. |
| `<nom> - copie relue.<ext>` | Restauration, mode secteur seulement : relecture de la copie avec `--retries=0`, comparée secteur par secteur à l'original. |
| `<nom> - rapport.txt` | Restauration : date, durée, mode, lecteurs, fichiers, règles, état des huit étapes (`[OK]`, `[ECHEC]`, `[-]`, `[!]`), bilan du contrôle de toutes les pistes et verdict. Écrit en UTF-8 avec BOM, y compris quand la restauration échoue ou est interrompue. |
| `restore-probe-AAAAMMJJ-HHMMSS.<ext>`, dans `%TEMP%\GreaseweazleGUI\` | Restauration, mode secteur : lecture du seul cylindre 0 de la disquette de destination, comparée au cylindre 0 de l'original pour détecter que la disquette insérée est encore l'original. |
| `gw-log-AAAAMMJJ-HHMMSS.txt` | Bouton « Exporter » de la barre du bas : contenu du journal, en UTF-8. La fenêtre d'enregistrement s'ouvre dans le dossier de l'application. |

Dossier des restaurations : vide = `Documents\Greaseweazle Studio\Restaurations` (`Restorations` en anglais), sous le dossier Documents de Windows renvoyé par `[Environment]::GetFolderPath('MyDocuments')`, éventuellement redirigé par OneDrive. Un chemin relatif est pris par rapport au dossier de l'application. Le dossier est créé s'il n'existe pas. Nom vide = `disquette AAAA-MM-JJ HHhMM` (`disk ...` en anglais). Pas d'écrasement : tant que `<nom> - original.<ext>` existe déjà, le nom reçoit le suffixe ` (2)`, ` (3)`...

### Enregistrement de la configuration

La configuration est enregistrée à chaque lancement d'une commande gw, sauf pendant une restauration (ses réglages temporaires de l'onglet « Écriture » ne doivent pas être retenus), à la fermeture, et par le bouton « Enregistrer ». Si la fenêtre est fermée pendant une restauration, après confirmation, l'onglet « Écriture » et le lecteur du bandeau sont remis dans leur état d'avant la restauration avant l'enregistrement.

Le bouton « Réinitialiser », après confirmation, remet les options de l'interface à leurs valeurs par défaut et supprime le fichier, sans effet sur le Greaseweazle, les images ni l'index de la bibliothèque. Il ne touche pas aux profils et courbes de précompensation calibrés, ni à la référence de l'onglet « Qualité & alignement », ni à la case « Mode expert » : ces données restent en mémoire, le champ `--precomp` reprend le profil standard calibré, et le fichier est recréé avec elles au prochain enregistrement, au plus tard à la fermeture. Pour revenir aux profils d'origine, utilise « Effacer les calibrations » dans l'onglet « Écriture ». Pour effacer seulement la référence, utilise « Réinitialiser » dans l'onglet « Qualité & alignement ».

Un fichier illisible est ignoré au démarrage : les valeurs par défaut sont conservées et le journal le signale. Une valeur absente prend sa valeur par défaut, ce qui permet de lire le fichier d'une version précédente.

### Sections du fichier

| Section | Clés |
|---|---|
| `_comment`, `_saved` | Commentaire fixe et date du dernier enregistrement. |
| `window` | `width`, `height`, `split` (position du séparateur onglets / journal), `maximized`, `logVisible`. |
| `global` | `drive` (« Lecteur : »), `device` (« COM : »), `time` (« Chrono »). |
| `library` | `root` (dossier racine), `imagesOnly`. |
| `write` | Onglet « Écriture » et calibrations (tableau suivant). |
| `read` | Onglet « Lecture / Dump » : `file`, `format`, `revs` (« Tours »), `retries` (« Essais »), `tracks`, `raw`, `reverse`, `densel`, `diskdefs`. |
| `convert` | `input`, `output`, `format`, `tracks`. |
| `compare` | `reference`, `format`, `retries`. |
| `align` | `head`, `cyls`, `revs`, `loop`, `pause`, `preset`, `guide`, `reference` (score par piste de la référence), `referenceLabel`. |
| `tools` | `seek`, `eraseTracks`, `passes`, `linger`, `pin`, `pinLevel`. |
| `delays` | Une entrée par délai de l'onglet « Délais », avec `on` (case cochée) et `val`. |
| `free` | `command` (« Commande libre »), `helpAction`. |
| `ui` | `expert` : case « Mode expert ». Absente d'une configuration d'une version précédente : le mode expert est alors activé, pour ne rien changer aux habitudes ; une première installation, sans fichier, démarre sans. |
| `restore` | `source`, `target` (lecteurs des cadres 1 et 2), `format` (`flux` pour la copie exacte du flux, sinon le nom du format), `folder` (dossier du cadre 3). Valeurs par défaut : `A`, `A`, `amiga.amigados`, dossier vide. |

Clés de la section `write` utiles à connaître :

| Clé | Contenu |
|---|---|
| `precompStd`, `precompLong` | Profils communs des familles standard 2 µs et long track. Valeurs d'origine : `0=70:40=100:65=140` et `0=85:20=110:40=120:65=140`. |
| `precompThresholdNs` | Seuil de cellule, 1 950 ns par défaut : une image dont la cellule est plus courte relève de la famille long track. |
| `precompCurves` | Courbes calibrées : `std`, `long` (communes), `std_h0`, `std_h1`, `long_h0`, `long_h1` (par tête, [écriture lente](Écriture-lente)). |
| `precomp`, `precomp1` | Contenu des champs `--precomp` de la tête 0, ou commun, et de la tête 1. |
| `precompOn`, `precompProfile` | Case « Précompensation (--precomp) : » et profil choisi : « Auto (selon image) », « Standard 2 us », « Long track 1,89 us » ou « Manuel ». |
| `slowWrite` | Case « Écriture lente ». |
| `postCheck`, `repairMax` | « Contrôler toutes les pistes » et nombre de passes de réécriture, ramené entre 0 et 10 au chargement. |
| `calMode` | Test de calibration : 0 « Test standard : 1 cylindre sur 10 », 1 « Test fin : tous les cylindres ». |
| `preErase`, `eraseEmpty`, `noVerify`, `reverse`, `hardSectors`, `genTg43`, `retries`, `tracks`, `densel`, `fakeIndex`, `diskdefs`, `file`, `format` | Les autres options de l'onglet « Écriture ». |

Une courbe enregistrée contient la famille, la tête (par tête seulement), le lecteur (sa lettre), la date, le modèle d'ajustement retenu, le profil `--precomp` obtenu, la méthode de mesure (`motif` pour le motif de test ; une courbe plus ancienne, mesurée sur le contenu d'une image, est refaite), la valeur de chaque cylindre, les mesures avec leur incertitude et, pour les courbes récentes, la nature de chaque mesure, le résidu de vérification et l'indicateur de convergence. Les calibrations ne sont pas liées à un lecteur physique : après un changement de lecteur, relance une calibration depuis l'onglet « Écriture », avec « Écriture lente » cochée pour recalibrer chaque tête. La restauration recalibre elle-même, en test fin, quand les courbes par tête manquent, ont été mesurées sur le contenu d'une image, sont antérieures à la calibration commune, ont été mesurées avec une autre lettre de lecteur ou n'ont pas convergé.
