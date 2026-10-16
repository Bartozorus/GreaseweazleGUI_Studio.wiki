# Configuration et fichiers

## En bref

Aucun enregistrement manuel n'est nécessaire : l'application conserve vos réglages dans un fichier, `GreaseweazleGUI.json`, placé à côté d'elle. Le bouton « Réinitialiser », en bas de la fenêtre, remet l'interface à zéro **sans** toucher aux calibrations du lecteur ; pour effacer celles-ci, utilisez le bouton « Effacer les calibrations » de l'onglet « Écriture ». Les calibrations ne sont réutilisées que par la version de l'application qui les a produites : après une mise à jour, elles sont mises de côté, et une copie de l'ancienne configuration est conservée dans un fichier `.bak`. Chaque restauration enregistre ses fichiers dans `Documents\Greaseweazle Studio\Restaurations` (dossier par défaut) : la lecture de l'original, la relecture de la copie (seulement avec un format) et un rapport. Enfin, l'application place ses fichiers de travail dans `%TEMP%\GreaseweazleGUI` et ne les supprime pas en fin d'opération : vous pouvez les supprimer lorsqu'elle est fermée.

## Pas à pas

### Retrouver vos fichiers

| Élément recherché | Où regarder |
|---|---|
| Vos réglages et vos calibrations | `GreaseweazleGUI.json`, dans le dossier de `GreaseweazleGUI.exe` et de `gw.exe` |
| La copie de la configuration faite avant l'abandon des calibrations d'une version précédente | `GreaseweazleGUI.json.calib-v<version>.bak` ou `GreaseweazleGUI.json.calib-ancienne.bak`, dans le même dossier (voir « Calibrations d'une version précédente » plus bas) |
| Les fichiers d'une restauration | Le dossier du cadre « 3. Sauvegarde de l'original » de l'onglet « Restauration » ; par défaut `Documents\Greaseweazle Studio\Restaurations` |
| Les fichiers de travail (extractions ZIP, mesures, sondes) | `%TEMP%\GreaseweazleGUI` |
| L'index de recherche de la Bibliothèque | `%LOCALAPPDATA%\GreaseweazleGUI` |

Pour ouvrir un dossier qui commence par `%TEMP%` ou `%LOCALAPPDATA%`, collez son chemin tel quel dans la barre d'adresse de l'Explorateur de fichiers, puis appuyez sur Entrée : Windows remplace automatiquement ces noms par le chemin réel. Le journal de démarrage affiche aussi ces deux dossiers, sur les lignes `Extraction  :` et `Index       :`.

### Enregistrer ou remettre à zéro les réglages

1. Les réglages sont enregistrés automatiquement à chaque lancement d'une commande gw et à la fermeture de la fenêtre. Pour forcer un enregistrement, cliquez sur « Enregistrer », dans la barre du bas : le journal affiche `Paramètres enregistrés : ` suivi du chemin du fichier.
2. Pour tout remettre à zéro, cliquez sur « Réinitialiser » puis sur « Oui » dans la fenêtre « Réinitialiser les paramètres ». Les champs reprennent leurs valeurs par défaut et le fichier est supprimé ; le journal affiche `Configuration supprimée, valeurs par défaut restaurées.`
3. Vos calibrations sont conservées lors de cette remise à zéro : elles restent en mémoire et sont réécrites dans un nouveau fichier au prochain enregistrement, au plus tard à la fermeture. Le réglage du jitter de l'onglet « Accueil », en revanche, revient au préréglage Standard (120 / 250 ns).

« Enregistrer » et « Réinitialiser » sont grisés pendant une commande gw et pendant toute une restauration.

### Effacer les calibrations

1. Ouvrez l'onglet « Écriture ».
2. Cliquez sur « Effacer les calibrations », sur la ligne de calibration, et confirmez. Toutes les courbes, communes et par tête, sont supprimées, ainsi que les niveaux mesurés par la calibration rapide, et les profils de précompensation reprennent leurs valeurs d'origine (voir [Précompensation et calibration](Précompensation-et-calibration)).

Le bouton est refusé pendant une calibration ou une écriture. La référence de l'onglet « Qualité & alignement » s'efface séparément, avec le bouton « Réinitialiser » de cet onglet.

Après cet effacement, la prochaine écriture par « Écriture rapide » ou « Écriture lente », dans la Bibliothèque, et la prochaine restauration avec un format double densité commencent en général par une calibration, annoncée par la fenêtre « Calibration precomp ». Gardez une disquette sacrifiée à portée de main : une disquette sans valeur que vous acceptez d'user, jamais un original (voir le [Glossaire](Glossaire)).

### Nettoyer les fichiers de travail

1. Fermez Greaseweazle Studio.
2. Ouvrez `%TEMP%\GreaseweazleGUI` et supprimez les fichiers souhaités : l'application recrée le dossier et ses fichiers si nécessaire.
3. Les fichiers de restauration, en revanche, vous appartiennent : ne supprimez `<nom> - original` que si cette sauvegarde de la disquette d'origine ne vous est plus utile.

### Changer de PC ou de lecteur

- Pour conserver vos réglages sur un autre PC, copiez `GreaseweazleGUI.json` à côté de `GreaseweazleGUI.exe` sur ce PC, application fermée. Ce fichier contient aussi vos calibrations : si ce PC utilise un autre lecteur de disquette, refaites-les (point suivant). Elles ne sont reprises que si les deux PC utilisent la même version de Greaseweazle Studio ; sinon, elles sont mises de côté au premier lancement (voir « Calibrations d'une version précédente »).
- Après un changement de lecteur de disquette, refaites une calibration : une calibration retient la lettre du lecteur (`A`, `B`, `0`, `1`, `2` ou `3`), pas le lecteur physique, car aucun lecteur de disquette ne fournit d'identifiant lisible. L'application ne le fait pas à votre place : la restauration, en particulier, utilise toujours la calibration existante sans jamais la refaire, et signale seulement une calibration mesurée avec une autre lettre de lecteur (voir « En cas de problème »). Si le nouveau lecteur garde la même lettre, rien n'est signalé.

Pour recalibrer chaque tête du nouveau lecteur :

1. Dans le bandeau, choisissez ce lecteur dans « Lecteur : ».
2. Ouvrez l'onglet « Écriture » et choisissez dans « Image : » une image du type que vous écrivez, par exemple un ADF Amiga : elle fixe la famille et le nombre de cylindres de la calibration, mais son contenu n'est pas écrit.
3. Cochez « Écriture lente », pour obtenir une courbe par tête. Dans la liste « Calibration précomp : », choisissez « Test fin : tous les cylindres » : c'est le test qu'utilise la restauration quand elle calibre elle-même.
4. Insérez une disquette sacrifiée, puis cliquez sur « Calibrer ».
5. La fenêtre « Calibration precomp » rappelle que la calibration fatigue le support et affiche « Insérez de préférence une disquette sacrifiée (vierge ou sans valeur), puis validez. ». Cliquez sur « Lancer la calibration ». Sans réponse, elle démarre d'elle-même au bout de 120 s.

Cette calibration par tête ne modifie pas la courbe commune, celle qu'utilise « Écriture rapide ». Pour refaire aussi cette dernière, lancez « Calibrer » avec « Écriture lente » décochée **avant** la calibration par tête : une courbe commune plus récente que les courbes par tête rend celles-ci périmées, et la restauration appliquerait alors la courbe commune aux deux têtes.

Autre solution : « Effacer les calibrations » (voir plus haut). La restauration suivante, avec un format double densité, calibre alors chaque tête elle-même, en test fin, car aucune calibration n'existe plus : sur la disquette de destination, ou sur une disquette sacrifiée si vous cochez la case de la fenêtre « Calibration precomp ».

## Exemple 1 : le dossier d'une restauration

Une disquette Amiga a été restaurée deux fois sous le nom « Workbench 1.3 » (champ « Nom : » du cadre « 3. Sauvegarde de l'original »), avec le format `amiga.amigados` et le dossier par défaut. Le dossier contient :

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
| `... - original.adf` | La lecture de la disquette d'origine : votre sauvegarde. L'extension suit le format : `.adf` pour `amiga.*`, `.st` pour `atarist.*`, `.img` pour `ibm.*`, et `.scp` pour la « Copie exacte du flux ». Un ADF double densité fait 901 120 octets (80 cylindres × 2 têtes × 11 secteurs × 512 octets). |
| `... - copie relue.adf` | La relecture de la copie, utilisée pour la comparaison finale secteur par secteur. Absent en « Copie exacte du flux », qui n'a pas de comparaison par secteur. |
| `... - rapport.txt` | Le compte rendu de la restauration (voir ci-dessous). |
| `(2)` | Ajouté parce qu'une restauration du même nom existait déjà : l'application n'écrase jamais une restauration précédente. Viennent ensuite `(3)`, `(4)`... |

Sans nom, les fichiers sont nommés d'après la date et l'heure, par exemple `disquette 2026-10-15 14h05 - original.adf`. Les caractères interdits dans un nom de fichier Windows sont remplacés par `_`.

Le rapport d'une restauration réussie se présente ainsi (la durée et les chemins dépendent de votre restauration) :

```
Greaseweazle Studio v12.1 - rapport de restauration
Date        : 15/10/2026 14:05, durée ... min
Disquette   : Workbench 1.3
Mode        : secteur par secteur, format amiga.amigados
Lecteurs    : origine A, destination A
Original lu : C:\Users\<utilisateur>\Documents\Greaseweazle Studio\Restaurations\Workbench 1.3 - original.adf
Copie relue : C:\Users\<utilisateur>\Documents\Greaseweazle Studio\Restaurations\Workbench 1.3 - copie relue.adf
Règles      : lecture 5 tours, 10 essais x 3 séries ; écriture tête par tête, calibration existante conservée (calibration par tête en test fin si aucune n'existe), pré-effacement, vérification gw, 20 essais par piste ; contrôle de toutes les pistes, 5 passes de réécriture au plus ; relecture finale sans nouvel essai.

Étapes :
  [OK]    Lire la disquette d'origine : Workbench 1.3 - original.adf
  [OK]    Vérifier la lecture : 1760/1760 secteurs lus
  [OK]    Changer de disquette
  [OK]    Vérifier la disquette de destination : ce n'est pas l'original
  [OK]    Calibrer le lecteur si nécessaire : calibration existante (par tête), pas de recalibration
  [OK]    Écrire la tête 0 puis la tête 1
  [OK]    Contrôler toutes les pistes : 160/160 pistes saines
  [OK]    Comparer la copie à l'original : identique, 1760 secteurs

CONTRÔLE APRÈS ÉCRITURE : 160/160 pistes saines

Verdict     : RESTAURATION RÉUSSIE
```

| Partie | Contenu |
|---|---|
| `Date` | Date et heure de fin, puis durée totale en minutes. |
| `Mode` | `secteur par secteur, format ...` quand un format est choisi, `copie exacte du flux` sinon. |
| `Lecteurs` | Les réglages « Lecteur : » des cadres 1 et 2. Ici le même lecteur : la disquette a été changée à la demande de l'application. |
| `Original lu`, `Copie relue` | Les chemins complets des deux fichiers. |
| `Règles` | Les règles strictes appliquées : 5 tours lus par piste, 10 essais répétés en 3 séries pour l'original ; la calibration existante du lecteur est réutilisée telle quelle, et le lecteur n'est calibré, tête par tête et en test fin, que s'il n'a encore aucune calibration pour ce type d'image ; 20 essais par piste à l'écriture ; 5 passes de réécriture au plus pour les pistes faibles ; relecture finale sans nouvel essai, car une bonne copie doit se relire du premier coup. |
| `Étapes` | Les huit étapes de l'onglet, avec leur état : `[OK]` réussie, `[ECHEC]` en échec, `[-]` non applicable, `[!]` à surveiller, `[ ]` pas atteinte, `[>]` en cours au moment de l'arrêt. Ici, l'étape « Calibrer le lecteur si nécessaire » indique que les courbes par tête déjà enregistrées ont été utilisées, sans nouvelle calibration. 160 pistes = 80 cylindres × 2 têtes ; 1 760 secteurs = 160 pistes × 11 secteurs. |
| `CONTRÔLE APRÈS ÉCRITURE` | Le bilan du contrôle de toutes les pistes, quand il a eu lieu (voir [Contrôle après écriture](Contrôle-après-écriture)). |
| `Verdict` | `RESTAURATION RÉUSSIE`, ou `RESTAURATION ÉCHOUÉE : ` suivi de la raison. |

La ligne de l'étape « Calibrer le lecteur si nécessaire » varie selon les calibrations enregistrées :

```
  [OK]    Calibrer le lecteur si nécessaire : calibration existante (commune aux deux têtes), pas de recalibration
  [!]     Calibrer le lecteur si nécessaire : calibration existante (par tête), pas de recalibration ; mesurée sur le lecteur A
  [OK]    Calibrer le lecteur si nécessaire : faite (aucune calibration existante)
  [OK]    Calibrer le lecteur si nécessaire : faite sur une disquette sacrifiée (aucune calibration existante)
  [OK]    Calibrer le lecteur si nécessaire : calibration existante (par tête), pas de recalibration ; niveau mesuré sur la destination : tête 0 ... ns, tête 1 ... ns (2 passe(s))
```

| Ligne | Signification |
|---|---|
| `commune aux deux têtes` | Il n'existe pas de courbes par tête complètes, ou elles sont plus anciennes que la courbe commune : la courbe commune sert aux deux têtes. |
| `[!]` suivi d'une réserve | La calibration a été utilisée, mais elle mérite d'être refaite : `mesurée sur le lecteur A` (autre lettre que celle de la destination), `non convergée` ou `mesurée sur le contenu d'une image, avant le motif de test` ; plusieurs réserves sont séparées par ` ; `. La restauration peut réussir malgré tout ; pour refaire la calibration, voir « Changer de PC ou de lecteur ». Autre cas en `[!]` : `faite, non convergée sur une tête : voir le journal`. |
| `faite (...)` | Aucune calibration n'existait : la restauration a calibré chaque tête, en test fin, sur la disquette insérée, c'est-à-dire la disquette de destination. |
| `faite sur une disquette sacrifiée (...)` | Même cas, mais vous aviez coché la case « J'ai inséré une disquette sacrifiée : me redemander la disquette de destination après la calibration » : la calibration a usé la disquette sacrifiée, puis la destination a été remise et de nouveau vérifiée. |
| `niveau mesuré sur la destination : ...` | « Test rapide : niveau par disquette » était choisi dans l'onglet « Écriture » au lancement : la calibration n'a pas été refaite, mais le niveau de sa courbe a été mesuré sur la disquette de destination, pour chaque tête. Le rapport le reprend sur une ligne `Niveau      : ...`. Suivi de ` ; forme approximative` si la forme est approximative, puis, si la fenêtre de décision s'est ouverte, des réserves qu'elle affichait, par exemple ` ; [tête 0] forme non conforme à la référence : ...` ou ` ; [tête 1] niveau non vérifié par une écriture du motif (3 passe(s))`. `[!]` si la fenêtre de décision s'est ouverte, si la calibration existante porte une réserve (` ; non convergée`, placée avant `niveau mesuré`), ou si la calibration faite sur une disquette sacrifiée pendant cette restauration n'a pas convergé (`faite, non convergée sur une tête : voir le journal ; niveau mesuré sur la destination : ...`). La ligne `Niveau` du rapport ne reprend que la partie `niveau mesuré sur la destination : ...` et ce qui la suit. Une réserve `niveau non mesuré : ...` signale au contraire que la calibration ne pouvait pas servir de référence ; après une calibration sur une disquette sacrifiée, elle s'ajoute au détail de cette calibration (`faite sur une disquette sacrifiée (...) ; niveau non mesuré : ...`). |

Le déroulement complet d'une restauration est décrit dans [Restaurer une disquette](Restaurer-une-disquette).

## Exemple 2 : les réglages du bandeau et de la restauration dans le fichier

Après la restauration ci-dessus, avec « Mode expert » décoché, `GreaseweazleGUI.json` contient notamment ces sections (extrait, mise en forme simplifiée ; l'ordre des clés peut varier) :

```json
"global": {
    "drive": "A",
    "device": "",
    "time": false,
    "detectNone": false
},
"ui": {
    "expert": false
},
"quality": {
    "jitterOk": 120,
    "jitterWatch": 250
},
"restore": {
    "source": "A",
    "target": "A",
    "format": "amiga.amigados",
    "folder": "C:\\Users\\<utilisateur>\\Documents\\Greaseweazle Studio\\Restaurations"
}
```

| Clé | Signification |
|---|---|
| `global.drive` | Le réglage « Lecteur : » du bandeau. C'est le lecteur mémorisé, essayé en premier par la recherche du lecteur au démarrage. |
| `global.device` | Le champ « COM : » ; vide = détection automatique de la carte. |
| `global.time` | La case « Chrono ». |
| `global.detectNone` | `true` si aucun lecteur n'a répondu à la dernière recherche : au démarrage suivant, seul le lecteur de `global.drive` est essayé. Repasse à `false` dès qu'une recherche trouve un lecteur. |
| `ui.expert` | La case « Mode expert » : `false` = six onglets, `true` = tous les onglets. |
| `quality.jitterOk`, `quality.jitterWatch` | Le réglage du jitter (carte « Régler le jitter » de l'onglet « Accueil »), en nanosecondes : une piste peut être SAINE sous `jitterOk`, elle est au plus À SURVEILLER sous `jitterWatch`, CRITIQUE au-delà. Ici le préréglage Standard. |
| `restore.source` | Le lecteur du cadre « 1. Disquette d'origine ». |
| `restore.target` | Le lecteur du cadre « 2. Disquette de destination ». |
| `restore.format` | Le format du cadre 1 : `flux` pour « Copie exacte du flux (disquette protégée ou format inconnu) », sinon le nom du format, par exemple `amiga.amigados`. |
| `restore.folder` | Le dossier du cadre 3. Vide = dossier par défaut ; après une restauration, le champ contient le chemin complet du dossier utilisé, et c'est lui qui est enregistré. |

Le champ « Nom : » n'est pas enregistré : chaque restauration reçoit le sien, ou la date et l'heure.

## En cas de problème

| Ce qui se passe | Cause et solution |
|---|---|
| Le journal affiche `ERREUR sauvegarde configuration : ...` | Le dossier de l'application n'est pas accessible en écriture (`C:\Program Files`, partage réseau en lecture seule...). Déplacez `gw.exe`, ses fichiers et `GreaseweazleGUI.exe` dans un dossier accessible en écriture, par exemple `C:\greaseweazle-1.23\`. |
| Le journal affiche `Configuration illisible, valeurs par défaut conservées : ...` | Le fichier est endommagé, souvent après une modification manuelle. L'application démarre avec les valeurs par défaut, et le fichier sera **remplacé** au prochain enregistrement, au plus tard à la fermeture, calibrations comprises. Pour tenter de le réparer, copiez-le ailleurs avant de lancer une commande gw ou de fermer la fenêtre. |
| « Mode expert » s'est coché automatiquement | Une action nécessitait un onglet masqué : l'application l'a coché pour afficher cet onglet. Autre cause possible : votre fichier de réglages provient d'une version précédente, sans section `ui` ; tous les onglets restent alors affichés, comme auparavant. Vous pouvez le décocher si vous le souhaitez. |
| Le dossier `%TEMP%\GreaseweazleGUI` occupe de plus en plus d'espace | Rien n'y est supprimé en fin d'opération. Videz-le, application fermée. |
| Après une mise à jour, le journal affiche `Calibrations d'une version précédente de Greaseweazle Studio (...) ignorées : ...` et la prochaine écriture refait la calibration | Comportement normal : les calibrations ne sont reprises que par la version qui les a produites (voir « Calibrations d'une version précédente »). Prévoyez une disquette sacrifiée pour cette première écriture, ou recalibrez tout de suite avec « Calibrer » dans l'onglet « Écriture ». |
| Un fichier `GreaseweazleGUI.json.calib-ancienne.bak` ou `GreaseweazleGUI.json.calib-v<version>.bak` est apparu à côté de l'application | Copie de sécurité de la configuration, faite une seule fois avant l'abandon des anciennes calibrations. L'application ne la relit jamais. Vous pouvez la supprimer si vous ne comptez pas revenir à l'ancienne version. |
| Au démarrage, seul le lecteur mémorisé est essayé (`Détection des lecteurs : aucun lecteur au dernier démarrage, seul le lecteur A est testé ...`) | `global.detectNone` vaut `true` : aucun lecteur n'avait répondu au démarrage précédent. Cliquez sur la carte « Tester le Greaseweazle » de l'onglet « Accueil » : elle essaie tous les lecteurs et, dès qu'un lecteur répond, la recherche complète reprend aux démarrages suivants. |
| Dans l'onglet « Restauration », l'étape « Calibrer le lecteur si nécessaire » est en orange, marquée « ! », avec un détail comme « calibration existante (par tête), pas de recalibration ; mesurée sur le lecteur A » (ligne `[!]` dans le rapport) | La calibration enregistrée a été mesurée avec une autre lettre de lecteur (ici `A`, alors que la destination est un autre lecteur), sur le contenu d'une image, ou n'a pas convergé. La restauration l'a utilisée sans la refaire, et le journal affiche `Remarque sur cette calibration : ...`, suivi de la façon de la refaire. Si vous avez changé de lecteur ou copié `GreaseweazleGUI.json` depuis un autre PC, recalibrez avant la prochaine restauration (voir « Changer de PC ou de lecteur »). |
| La restauration refuse de démarrer : `Dossier de sauvegarde inaccessible : ...` | Le dossier du cadre « 3. Sauvegarde de l'original » ne peut pas être créé : chemin invalide, lecteur absent ou droits insuffisants. Choisissez-en un autre avec le bouton situé à droite du champ, ou videz le champ pour revenir au dossier par défaut. |

Les autres problèmes sont classés par situation dans la page [Dépannage](Dépannage).

## Détails techniques

### Fichiers créés par l'application

| Emplacement | Contenu |
|---|---|
| `GreaseweazleGUI.json`, à côté du script ou de l'exécutable | Configuration : options des onglets, état de la fenêtre, profils et courbes de précompensation calibrés, référence de l'onglet « Qualité & alignement », mode expert, réglage du jitter, résultat de la dernière recherche de lecteur, réglages de la restauration. Créé et mis à jour automatiquement. Le supprimer, application fermée, efface ces calibrations et cette référence. |
| `GreaseweazleGUI.json.calib-v<version>.bak` ou `GreaseweazleGUI.json.calib-ancienne.bak`, à côté de `GreaseweazleGUI.json` | Copie de la configuration faite au chargement, avant l'abandon de calibrations produites par une autre version (voir « Calibrations d'une version précédente »). Créée une seule fois par nom : jamais remplacée, jamais relue. |
| `%TEMP%\GreaseweazleGUI\` | Fichiers de travail, jamais supprimés en fin d'opération : images extraites des archives ZIP (sous leur propre nom) ; images intermédiaires de comparaison `cmp-AAAAMMJJ-HHMMSS-reference.<ext>` et `cmp-AAAAMMJJ-HHMMSS-disquette.<ext>` ; flux de mesure `align.scp` (« Qualité & alignement ») ; motif de test `precomp-pattern.hfe` et relecture `precomp-calib.scp` (calibration) ; flux `check-r<passe>-<n>.scp` (contrôle après écriture) ; sondes `restore-probe-AAAAMMJJ-HHMMSS.<ext>` (restauration). |
| `%LOCALAPPDATA%\GreaseweazleGUI\index-*.tsv` | Index de la bibliothèque, un fichier par racine indexée. |

Les fichiers à nom fixe (`align.scp`, `precomp-*`, `check-*`) sont remplacés à chaque usage ; ceux qui portent la date et l'heure (`cmp-*`, `restore-probe-*`) s'accumulent.

### Fichiers créés à votre demande

| Fichier | Origine |
|---|---|
| `<nom> - original.<ext>` | Restauration : lecture de la disquette d'origine. Mode secteur (format choisi) : image secteur lue avec `--format=<format> --revs=5 --retries=10 --seek-retries=2` ; extension `.adf` (`amiga.*`), `.st` (`atarist.*`) ou `.img` (`ibm.*`). « Copie exacte du flux » : flux `.scp` lu avec `--revs=5`. |
| `<nom> - copie relue.<ext>` | Restauration, mode secteur seulement : relecture de la copie avec `--retries=0`, comparée secteur par secteur à l'original. |
| `<nom> - rapport.txt` | Restauration : date, durée, mode, lecteurs, fichiers, règles, état des huit étapes (`[OK]`, `[ECHEC]`, `[-]`, `[!]`), bilan du contrôle de toutes les pistes et verdict. Écrit en UTF-8 avec BOM, y compris quand la restauration échoue ou est interrompue. |
| `restore-probe-AAAAMMJJ-HHMMSS.<ext>`, dans `%TEMP%\GreaseweazleGUI\` | Restauration, mode secteur : lecture du seul cylindre 0 de la disquette de destination, comparée au cylindre 0 de l'original pour détecter que la disquette insérée est encore l'original. En copie de flux, `restore-probe-AAAAMMJJ-HHMMSS.scp` contient la piste de l'empreinte relue sur la disquette insérée. |
| `gw-log-AAAAMMJJ-HHMMSS.txt` | Bouton « Exporter » de la barre du bas : contenu du journal, en UTF-8. La fenêtre d'enregistrement s'ouvre dans le dossier de l'application. |

Dossier des restaurations : vide = `Documents\Greaseweazle Studio\Restaurations` (`Restorations` en anglais), sous le dossier Documents de Windows renvoyé par `[Environment]::GetFolderPath('MyDocuments')`, éventuellement redirigé par OneDrive. Un chemin relatif est pris par rapport au dossier de l'application. Le dossier est créé s'il n'existe pas. Nom vide = `disquette AAAA-MM-JJ HHhMM` (`disk ...` en anglais). Pas d'écrasement : tant que `<nom> - original.<ext>` existe déjà, le nom reçoit le suffixe ` (2)`, ` (3)`...

### Enregistrement de la configuration

La configuration est enregistrée à chaque lancement d'une commande gw, sauf pendant une restauration (ses réglages temporaires de l'onglet « Écriture » ne doivent pas être retenus) et pendant la recherche du lecteur, à la fin d'une calibration menée à terme, à la validation de la fenêtre « Réglage du jitter », à la fermeture, et par le bouton « Enregistrer ». Pendant une restauration, rien n'est enregistré, pas même à la fin d'une calibration complète ou d'une calibration rapide : la configuration est enregistrée à la fin de la restauration, réussie ou non (`Close-Restore`), une fois l'onglet « Écriture » remis dans son état d'avant, avec les calibrations et les niveaux obtenus. Si la fenêtre est fermée pendant une restauration, après confirmation, l'onglet « Écriture » et le lecteur du bandeau sont remis dans leur état d'avant la restauration avant l'enregistrement.

Le bouton « Réinitialiser », après confirmation, remet les options de l'interface à leurs valeurs par défaut et supprime le fichier, sans effet sur le Greaseweazle, les images ni l'index de la bibliothèque. Il ne touche pas aux profils et courbes de précompensation calibrés, ni à la référence de l'onglet « Qualité & alignement », ni à la case « Mode expert », ni à l'indicateur `detectNone` : ces données restent en mémoire, le champ `--precomp` reprend le profil standard calibré, et le fichier est recréé avec elles au prochain enregistrement, au plus tard à la fermeture. Il remet en revanche « Lecteur : » sur `A` et le réglage du jitter sur le préréglage Standard (120 / 250 ns). Pour revenir aux profils d'origine, utilisez « Effacer les calibrations » dans l'onglet « Écriture ». Pour effacer seulement la référence, utilisez « Réinitialiser » dans l'onglet « Qualité & alignement ».

Un fichier illisible est ignoré au démarrage : les valeurs par défaut sont conservées et le journal le signale. Une valeur absente prend sa valeur par défaut, ce qui permet de lire le fichier d'une version précédente.

### Sections du fichier

| Section | Clés |
|---|---|
| `_comment`, `_saved` | Commentaire fixe et date du dernier enregistrement. |
| `window` | `width`, `height`, `split` (position du séparateur onglets / journal), `maximized`, `logVisible`. |
| `global` | `drive` (« Lecteur : », lecteur mémorisé pour la recherche du démarrage), `device` (« COM : »), `time` (« Chrono »), `detectNone` (`true` : aucun lecteur n'a répondu à la dernière recherche, seul `drive` sera sondé au prochain démarrage ; `false` par défaut). |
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
| `quality` | `jitterOk` et `jitterWatch`, en nanosecondes : seuils de jitter des états SAIN et À SURVEILLER (carte « Régler le jitter » de l'onglet « Accueil »). Valeurs par défaut, aussi utilisées quand la section manque : 120 et 250. Au chargement, `jitterOk` est ramené entre 30 et 300, `jitterWatch` entre `jitterOk` + 10 et 600. |
| `restore` | `source`, `target` (lecteurs des cadres 1 et 2), `format` (`flux` pour la copie exacte du flux, sinon le nom du format), `folder` (dossier du cadre 3). Valeurs par défaut : `A`, `A`, `amiga.amigados`, dossier vide. |

Clés de la section `write` utiles à connaître :

| Clé | Contenu |
|---|---|
| `precompStd`, `precompLong` | Profils communs des familles standard 2 µs et long track. Valeurs d'origine : `0=70:40=100:65=140` et `0=85:20=110:40=120:65=140`. |
| `precompThresholdNs` | Seuil de cellule, 1 950 ns par défaut : une image dont la cellule est plus courte relève de la famille long track. |
| `calibVersion` | Version de Greaseweazle Studio qui a produit les calibrations du fichier, par exemple `12.3`. Écrite à chaque enregistrement. |
| `calibAlgo` | Révision de la mesure et de l'ajustement de la calibration, `seg1` depuis la version 12.1 (courbe monotone par segments). Écrite à chaque enregistrement. |
| `precompCurves` | Courbes calibrées : `std`, `long` (communes), `std_h0`, `std_h1`, `long_h0`, `long_h1` (par tête, [écriture lente](Écriture-lente)). Chacune porte aussi les champs `version`, `algo`, `breaks`, `slope`, `bits` et `test` (voir ci-dessous). |
| `levelAlgo` | Révision de la calibration rapide, `lvl1` en version 12.3. Si elle diffère de celle de l'application, `levelShifts` est ignoré au chargement. |
| `levelShifts` | Résultats de la calibration rapide : un enregistrement par courbe de référence et par tête, avec le dernier niveau mesuré et l'historique de la référence (voir ci-dessous). |
| `precomp`, `precomp1` | Contenu des champs `--precomp` de la tête 0, ou commun, et de la tête 1. |
| `precompOn`, `precompProfile` | Case « Précompensation (--precomp) : » et profil choisi : « Auto (selon image) », « Standard 2 us », « Long track 1,89 us » ou « Manuel ». |
| `slowWrite` | Case « Écriture lente ». |
| `postCheck`, `repairMax` | « Contrôler toutes les pistes » et nombre de passes de réécriture, ramené entre 0 et 10 au chargement. |
| `calMode` | Test de calibration : 0 « Test standard : 1 cylindre sur 10 », 1 « Test fin : tous les cylindres », 2 « Test rapide : niveau par disquette ». |
| `preErase`, `eraseEmpty`, `noVerify`, `reverse`, `hardSectors`, `genTg43`, `retries`, `tracks`, `densel`, `fakeIndex`, `diskdefs`, `file`, `format` | Les autres options de l'onglet « Écriture ». |

Une courbe enregistrée contient la famille, la tête (par tête seulement), le lecteur (sa lettre), la date, le modèle d'ajustement retenu (`model` : `lin`, `inv`, `inv2`, `iso`, ou `seg` pour la courbe « monotone par segments », suivi de `+c` après des corrections locales), le profil `--precomp` obtenu, la méthode de mesure (`motif` pour le motif de test ; une courbe plus ancienne, mesurée sur le contenu d'une image, est refaite par « Écriture rapide » et « Écriture lente », mais conservée par la restauration), la valeur de chaque cylindre, les mesures avec leur incertitude et, pour les courbes récentes, la nature de chaque mesure (`outlier` pour un point isolé), le résidu de vérification et l'indicateur de convergence. Depuis la version 12.1, elle porte aussi :

| Champ | Contenu |
|---|---|
| `version` | Version de Greaseweazle Studio qui a produit la courbe. |
| `algo` | Révision de l'algorithme de calibration (`seg1`). |
| `breaks` | Cylindres où le besoin change de sens : le pic, puis le creux s'il y a une remontée. Liste vide pour une courbe qui ne fait que croître. Ce sont les traits en pointillés de la fenêtre « Courbe ». |

Depuis la version 12.3, une courbe porte aussi ce dont la calibration rapide a besoin pour s'en servir comme référence :

| Champ | Contenu |
|---|---|
| `slope` | Pente moyenne mesurée : nanosecondes de décalage par nanoseconde de précompensation, négative, arrondie à trois décimales. C'est la « Pente moyenne » du journal de calibration. |
| `bits` | Nombre de cellules par piste du motif de test, qui traduit la densité de l'image : 101 344 pour un ADF. La calibration rapide refuse une image dont la densité diffère de plus de 5 %. |
| `test` | Type de test de la calibration : `std` (test standard) ou `fine` (test fin). |

Une courbe sans `slope` ou sans `bits` ne peut pas servir de référence à la calibration rapide.

Chaque enregistrement de `levelShifts` décrit la dernière calibration rapide faite avec une courbe de référence, pour une tête :

| Champ | Contenu |
|---|---|
| `refKey`, `tag`, `head` | Courbe de référence (`std`, `long`, `std_h0`...), puis `c` pour une courbe commune appliquée aux deux têtes ensemble, `0` ou `1` pour une tête, y compris une courbe commune dont le niveau est mesuré séparément pour chaque tête pendant une restauration ; `head` vaut `null` seulement avec le tag `c`. |
| `drive`, `date`, `refDate`, `refTest` | Lecteur et date de la mesure, date et type de test de la référence. |
| `delta`, `est`, `se`, `tau` | Niveau retenu en ns, niveau estimé, son incertitude et l'écart de forme. |
| `verdict`, `shape`, `reasons` | Verdict : `ok` (conforme), `approx` (approximative), `mismatch` (non conforme), `sat` (plafond atteint), `low` (plancher atteint) ou `few` (moins de 3 cylindres de niveau mesurés, sans majorité au plafond ni au plancher) ; `shape` : verdict de forme seul (`ok`, `approx` ou `mismatch`), conservé quand `verdict` vaut `sat`, `low` ou `few` ; motifs d'une forme non conforme. |
| `conv`, `passes` | Niveau vérifié par une passe écrite (`true`) ou seulement estimé, et nombre de passes. |
| `cyls`, `zs`, `ds`, `sigs`, `kinds` | Mesures : cylindre, zéro mesuré, écart à la référence, incertitude et nature (`interp`, `extrap`, `cap`, `outlier`, `witness` pour un témoin de marche, `probe` pour le témoin du plafond). |
| `values`, `spec` | Courbe appliquée, une valeur par cylindre, et profil `--precomp` correspondant. |
| `sat`, `floor` | Cylindres où la référence décalée dépasse 300 ns, ou descend sous 0 ns. |
| `hist` | Historique des niveaux vérifiés avec cette référence, 10 au plus : `date` et `delta`. |
| `version`, `algo`, `levelAlgo` | Version de Greaseweazle Studio, algorithme de calibration et algorithme de niveau qui ont produit l'enregistrement. |

Au chargement, un enregistrement n'est repris que si sa courbe de référence existe encore avec la même date et le même lecteur, et si `version`, `algo` et `levelAlgo` sont ceux de l'application. Une nouvelle calibration complète abandonne les enregistrements de la courbe qu'elle remplace ; « Effacer les calibrations » les efface tous. Ces données servent à l'affichage du niveau dans la fenêtre « Courbe », au niveau de départ de la mesure suivante et aux messages de l'historique : voir « Calibration rapide : niveau par disquette » dans [Précompensation et calibration](Précompensation-et-calibration).

Les calibrations ne sont pas liées à un lecteur physique : après un changement de lecteur, relancez une calibration depuis l'onglet « Écriture », avec « Écriture lente » cochée pour recalibrer chaque tête.

### Calibrations d'une version précédente

Une courbe ou un profil calibré n'est utilisé que s'il a été produit par la même version de Greaseweazle Studio et par le même algorithme de calibration : la méthode de mesure ou d'ajustement a pu changer d'une version à l'autre, et une courbe d'une autre version pourrait être fausse. Au chargement (`Load-Config`) :

1. Si `write.calibVersion` ou `write.calibAlgo` diffèrent de la version et de l'algorithme de l'application, toutes les courbes de `precompCurves` et tous les niveaux de `levelShifts` sont abandonnés, et `precompStd` et `precompLong` reprennent leurs valeurs d'origine (`0=70:40=100:65=140` et `0=85:20=110:40=120:65=140`). C'est le cas au premier lancement de la version 12.3 avec une configuration de la version 12.2.
2. Si le fichier contenait des calibrations (une courbe, ou un profil commun différent de sa valeur d'origine), il est d'abord copié dans `GreaseweazleGUI.json.calib-v<ancienne version>.bak`, par exemple `GreaseweazleGUI.json.calib-v12.2.bak`, ou `GreaseweazleGUI.json.calib-ancienne.bak` si `calibVersion` est absent, comme dans une configuration de la version 12.0. Cette copie n'est faite que si le fichier `.bak` n'existe pas encore, et le journal l'annonce par `Configuration sauvegardée avant l'abandon des anciennes calibrations : ...`. Le journal affiche ensuite `Calibrations d'une version précédente de Greaseweazle Studio (...) ignorées : courbes et profils calibrés remis aux valeurs d'origine. Le lecteur sera recalibré à la prochaine écriture qui en a besoin.`, avec entre parenthèses l'ancienne version, par exemple `v12.1`, ou `antérieure à 12.1`. Ces lignes apparaissent avant la ligne de version, en tête du journal. Les champs `precomp` et `precomp1` reprennent alors le profil standard d'origine, sauf si le profil choisi est « Manuel ».
3. Si les deux valeurs correspondent, chaque courbe est encore vérifiée individuellement : une courbe dont `version` ou `algo` diffère est ignorée, sans copie ni message, et les champs `precomp` et `precomp1` reprennent le profil standard d'origine, sauf profil « Manuel ». Dans tous les cas, un profil commun sans courbe valide reprend sa valeur d'origine.

Le fichier n'est réécrit qu'au prochain enregistrement, avec la version courante dans `calibVersion`. Conséquence pratique : après une mise à jour, la première écriture qui a besoin d'une calibration la refait (« Écriture rapide » ou « Écriture lente » de la Bibliothèque, restauration avec un format double densité) ; prévoyez une disquette sacrifiée. La copie `.bak` n'est jamais relue : elle conserve l'ancienne configuration telle que l'ancienne version l'avait écrite.

La restauration ne refait jamais une calibration existante (fonction `Get-RestoreCalibInfo`) : elle applique les courbes par tête de la famille si elles sont à jour, c'est-à-dire complètes et au moins aussi récentes que la courbe commune, sinon la courbe commune aux deux têtes, comme l'écriture lente. Elle ne calibre chaque tête, en test fin, que si la famille n'a ni courbes par tête complètes ni courbe commune. Une courbe mesurée sur le contenu d'une image, avec une autre lettre que celle du lecteur de destination, ou non convergée, est utilisée quand même : la réserve est inscrite au journal (`Remarque sur cette calibration : ...`), dans le détail de l'étape « Calibrer le lecteur si nécessaire », en orange, et dans le rapport (`[!]`).

Le délai de l'avertissement « Calibration precomp » (120 s avant la validation automatique) est fixé dans le code ; il sert aussi à la demande de remise de la disquette après une calibration sur disquette sacrifiée, « Écrire l'image » ou « Mesurer le niveau et écrire », et, en restauration, à la reprise automatique qui suit cette calibration. La fenêtre de décision qui suit une calibration au résultat douteux n'a pas de délai. La case « J'ai inséré une disquette sacrifiée ... » est décochée à chaque ouverture de la fenêtre. Ni ce délai ni cette case ne sont enregistrés dans `GreaseweazleGUI.json`.
