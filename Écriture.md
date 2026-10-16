# Onglet Écriture

![Onglet Écriture](images/ecriture.png)

*L'onglet Écriture avec l'image `Workbench 1.3.adf`, « Écriture lente » cochée, après une écriture contrôlée. Capture faite avec un gw simulé : les profils de précompensation par tête affichés ne sont pas des mesures réelles.*

## En bref

L'onglet Écriture copie un fichier image (ADF, IPF, SCP, HFE...) sur une disquette physique. Tout le contenu de la disquette est remplacé.

La méthode la plus simple consiste à passer par l'onglet « Bibliothèque » : ses boutons « Écriture rapide » et « Écriture lente » règlent automatiquement cet onglet, calibrent le lecteur si nécessaire, puis écrivent. Le bouton « ÉCRIRE LA DISQUETTE » de l'onglet Écriture sert lorsque vous souhaitez choisir vous-même chaque option.

Pour voir la courbe de précompensation mesurée pour votre lecteur, utilisez le bouton « Courbe », à droite de « Profil précomp. : », ou la carte « Courbe de calibration » de l'onglet « Accueil » : voir « Afficher la courbe de calibration » ci-dessous.

Les termes techniques sont expliqués au fil du texte ; voir aussi le [Glossaire](Glossaire).

## Pas à pas

### Avant de commencer

1. Vérifiez le bandeau en haut à droite : « gw.exe prêt » doit s'afficher.
2. Vérifiez le « Lecteur : ». A ou B pour un lecteur branché sur une nappe PC avec twist (bus IBM-PC) ; 0 à 3 pour une nappe droite (bus Shugart), le cas typique d'un lecteur Amiga. Au démarrage, l'application cherche le lecteur branché et sélectionne le premier qui répond ; le journal l'indique, par exemple « Lecteur 0 sélectionné : le lecteur A ne répond pas. ». La carte « Tester le Greaseweazle » de l'onglet « Accueil » refait cette recherche sur tous les lecteurs : voir [Autres onglets](Autres-onglets), section « Accueil ». Laissez « COM : » vide : le Greaseweazle est détecté automatiquement.
3. Préparez une disquette dont le contenu peut être écrasé, et vérifiez qu'elle n'est pas protégée en écriture. Sur une 3,5", la fenêtre de protection doit être fermée (fenêtre ouverte = protégée). Sur une 5,25", l'encoche doit être découverte (encoche couverte = protégée).

### Méthode simple : depuis la Bibliothèque

1. Ouvrez l'onglet « Bibliothèque ». La carte « Écrire une image sur une disquette » de l'onglet « Accueil » y donne également accès.
2. Dans « Racine : », choisissez le dossier qui contient vos images (bouton dossier à droite du champ). Saisissez un mot dans « Recherche : », puis appuyez sur Entrée ou cliquez sur la loupe.
3. Cliquez sur l'image dans l'arborescence. Une image rangée dans une archive ZIP convient également : elle est extraite dans un dossier temporaire avant l'écriture.
4. Cliquez sur « Écriture lente » (le plus sûr) ou sur « Écriture rapide ». Pour choisir, voir [Écriture lente](Écriture-lente), qui contient un tableau de décision.
5. Si le lecteur n'a pas encore été calibré pour ce type d'image, la fenêtre d'avertissement « Calibration precomp » s'ouvre avant toute écriture. La calibration suit le test choisi dans « Calibration précomp : » de l'onglet Écriture : quelques minutes en « Test standard : 1 cylindre sur 10 », le choix par défaut. Elle écrit un motif de test plusieurs fois sur les mêmes pistes, ce qui sollicite le support. Deux choix :
   - **calibrer sur la disquette à écrire** : cliquez sur « Lancer la calibration ». La disquette reçoit d'abord le motif de test, puis l'image ;
   - **l'épargner** : cochez « J'ai inséré une disquette sacrifiée : me redemander la disquette à écrire après la calibration », remplacez-la par une disquette sacrifiée, sans valeur pour vous (jamais l'original), puis cliquez sur « Lancer la calibration ». À la fin, une fenêtre vous demande de remettre la disquette à écrire : faites-le, puis cliquez sur « Écrire l'image ». Cette fenêtre a elle aussi un compte à rebours de 120 secondes : sans réponse, l'image est écrite sur la disquette présente dans le lecteur.

   Sans réponse au bout de 120 secondes, la calibration démarre d'elle-même sur la disquette insérée ; cocher la case arrête ce compte à rebours. En cas d'annulation, rien n'est écrit. Si le résultat de la calibration est douteux, par exemple non convergé sur certains cylindres, une fenêtre de décision affiche la courbe et vous demande d'écrire l'image ou d'arrêter, sans compte à rebours. Le détail est dans [Autres onglets](Autres-onglets) (section « Bibliothèque ») et [Précompensation et calibration](Précompensation-et-calibration).

   Avec « Test rapide : niveau par disquette » choisi dans « Calibration précomp : », les deux boutons ne refont pas la calibration du lecteur : ils mesurent avant chaque écriture le niveau de sa courbe sur la disquette à écrire, sur 4 à 9 cylindres par tête, avec au plus 3 écritures du motif par piste. Insérez donc la disquette à écrire, jamais une disquette sacrifiée. Voir « Calibration rapide : niveau par disquette » dans [Précompensation et calibration](Précompensation-et-calibration).

   Après une mise à jour de Greaseweazle Studio, les calibrations faites par la version précédente ne sont plus utilisées : la première écriture qui a besoin d'une calibration, depuis la Bibliothèque ou une restauration, la refait (voir « Détails techniques »). Prévoyez une disquette sacrifiée.
6. L'onglet Écriture s'affiche et montre la progression. Après une écriture lente, l'onglet « Qualité & alignement » s'ouvre à la fin avec le verdict du contrôle.

### Méthode manuelle : le bouton « ÉCRIRE LA DISQUETTE »

1. Dans « Image : », choisissez le fichier avec le bouton dossier à droite du champ. Pour un ADF, « Format : » se remplit automatiquement avec `amiga.amigados`.
2. Lisez le texte gris à droite du bouton « ÉCRIRE LA DISQUETTE » : il indique quel profil de précompensation a été retenu et pourquoi.
3. Vérifiez les options à l'aide du tableau « Réglages recommandés » ci-dessous.
4. Cliquez sur « ÉCRIRE LA DISQUETTE ». Si la fenêtre manque de hauteur, faites défiler l'onglet vers le bas pour afficher le bouton.

Ce bouton écrit avec exactement les réglages de l'onglet. Il ne lance **jamais** de calibration automatique : il utilise le profil de précompensation présent dans le champ. Pour calibrer, utilisez la ligne « Calibration précomp » ou les boutons de la Bibliothèque. Avec « Test rapide : niveau par disquette », cliquez d'abord sur « Calibrer », la disquette à écrire dans le lecteur : le niveau mesuré est placé dans les champs `--precomp`, et « ÉCRIRE LA DISQUETTE » écrit ensuite avec ce profil, valable pour cette seule disquette.

### Afficher la courbe de calibration

La courbe de calibration montre, cylindre par cylindre, la précompensation que l'application applique à votre lecteur. Deux moyens de l'afficher :

- **Le bouton « Courbe » de l'onglet Écriture.** Il se trouve dans le cadre « Image à écrire », à droite de la liste « Profil précomp. : ». Choisissez d'abord l'image dans « Image : » : le bouton affiche la courbe de la famille de cette image, standard ou long track, et devient actif dès qu'une courbe existe pour cette famille. Avec « Écriture lente » cochée, il affiche les deux courbes par tête si elles sont à jour, sinon la courbe commune ; décochée, seulement la courbe commune aux deux têtes. Si vous n'avez fait que des écritures lentes, cochez donc « Écriture lente » pour activer le bouton.
- **La carte « Courbe de calibration » de l'onglet « Accueil ».** Sans choisir d'image, elle affiche la courbe de la dernière calibration, quelle que soit sa famille. Si aucune calibration n'est enregistrée, elle l'indique : « Aucune calibration enregistrée. La courbe apparaît après une première calibration : bouton « Calibrer » de l'onglet Écriture, ou première écriture depuis la Bibliothèque. ».

La fenêtre s'ouvre aussi d'elle-même à la fin d'une calibration lancée par « Calibrer ». Elle s'intitule « Courbe de précompensation - Standard 2 us » (ou « Long track 1,89 us »), suivi de « , une courbe par tête » pour des courbes par tête. En haut, le graphique : en abscisse le cylindre, en ordonnée la précompensation en nanosecondes, avec les mesures et leur incertitude ; « NON CONVERGÉE » s'affiche en rouge à côté du titre si la calibration n'a pas convergé. En bas, le tableau des valeurs retenues pour chaque cylindre, le profil `--precomp` et le détail des mesures.

![Fenêtre Courbe : courbe monotone par segments, changement de sens en pointillés](images/courbe-segments.png)

*Une courbe monotone par segments : le trait vertical en pointillés marque le cylindre où le besoin de précompensation change de sens.*

Deux marques n'apparaissent que si la calibration les a produites, avec leur légende :
- un trait vertical en pointillés, légende « changement de sens » : le besoin de précompensation cesse de croître vers le centre du disque, puis redescend (ou remonte) à partir de ce cylindre. La courbe est alors « monotone par segments » ;
- une croix, légende « isolée » : une mesure qui s'écarte nettement de ses voisines, écartée de la courbe car elle reflète probablement un défaut ponctuel de la disquette de calibration.

Après une calibration rapide, la fenêtre superpose aussi à la courbe la courbe décalée de la dernière disquette mesurée, en tirets, et ses mesures du niveau, en losanges, avec une troisième ligne de légende ; « FORME NON CONFORME » s'affiche en rouge à côté du titre si la forme de cette disquette ne correspond pas à la courbe du lecteur.

Pour juger une courbe, voir [Précompensation et calibration](Précompensation-et-calibration), qui explique chaque élément de la fenêtre.

### Les deux boutons de la Bibliothèque

| | « Écriture rapide » | « Écriture lente » |
|---|---|---|
| Écriture | Une seule commande gw, les deux têtes ensemble | Toute la tête 0, puis toute la tête 1, chacune avec sa précompensation |
| Contrôle | Vérification de chaque piste par gw | Vérification gw, puis relecture de toutes les pistes et réécriture des pistes faibles, 3 passes au plus |
| Calibration lancée si elle manque | Commune aux deux têtes | Une par tête |
| Avec « Test rapide : niveau par disquette » | Niveau de la courbe commune mesuré sur la disquette, avant chaque écriture | Niveau de chaque courbe par tête mesuré sur la disquette, avant chaque écriture |
| Durée | Un passage sur le disque | Deux passages, puis une relecture complète : plus long |

Les deux boutons appliquent également : image entière, profil « Auto (selon image) », pré-effacement, effacement des pistes vides, vérification gw et 10 essais par piste.

### Réglages recommandés

Ce sont les valeurs par défaut de l'onglet et, pour l'essentiel, celles que posent les boutons de la Bibliothèque.

| Réglage | Valeur conseillée | Pourquoi |
|---|---|---|
| « Profil précomp. : » | « Auto (selon image) » | L'application choisit le bon profil selon l'image et applique vos calibrations. |
| « Pré-effacer chaque piste » | Coché | Efface l'ancien contenu juste avant d'écrire : indispensable sur une disquette déjà utilisée. |
| « Effacer les pistes vides » | Coché | Une piste absente de l'image est effacée au lieu de garder l'ancien contenu. Les boutons de la Bibliothèque le décochent quand le nombre de faces de l'image est inconnu. |
| « Sans vérification » | Décoché | Si la case est cochée, gw ne relit plus chaque piste après l'avoir écrite. |
| « Essais : » | 10 | Nombre de réécritures d'une piste dont la vérification échoue. |
| « Précompensation (--precomp) : » | Coché | Coché automatiquement quand un profil est appliqué. |
| « Écriture lente » | Selon le cas | Voir [Écriture lente](Écriture-lente). |
| « Contrôler toutes les pistes » | Coché | Relit tout le disque après l'écriture et réécrit les pistes faibles. |
| « Passes de réécriture : » | 3 | Nombre maximal de tours de réécriture des pistes faibles. |
| « Options avancées » | Vides et décochées | Elles ne servent que pour un matériel particulier (voir Détails techniques). |

Le bouton « Réinitialiser » de la barre inférieure rétablit ces valeurs, mais aussi **tous** les autres paramètres de l'interface, après confirmation.

## Exemple

### Écrire `Workbench 1.3.adf` avec « ÉCRIRE LA DISQUETTE »

Situation : lecteur A, « COM : » vide, image `D:\Amiga\Workbench 1.3.adf`, réglages recommandés, « Écriture lente » décochée, aucune calibration encore faite.

**Ce qui s'affiche avant le clic.** « Format : » affiche `amiga.amigados`. À droite du bouton, le texte gris indique :

```
Auto : image secteur (.adf) -> standard 2 us (0=70:40=100:65=140)
```

Un ADF est une image secteur : le profil Auto le range d'office dans la famille standard, celle des disquettes double densité dont la cellule, la durée d'un bit, est d'environ 2 µs. `0=70:40=100:65=140` est le profil d'origine, car aucune calibration n'a encore été faite.

**Ce que montre le journal.** Après le clic :

```
>>> gw write --drive=A --pre-erase --erase-empty --retries=10 --precomp 0=70:40=100:65=140 --format=amiga.amigados "D:\Amiga\Workbench 1.3.adf"
Format amiga.amigados
Writing c=0-79:h=0-1
Precomp MFM, 0-:70ns, 40-:100ns, 65-:140ns
T0.0: Erasing Track
T0.0: Writing Track (Flux: …)
T0.1: Erasing Track
T0.1: Writing Track (Flux: …)
…
T79.1: Writing Track (Flux: …)
All tracks verified
Écriture : aucune piste n'a nécessité de nouvel essai.
<<< Terminé (code retour : 0, … s, … ligne(s) reçues)
```

La première ligne est la commande envoyée à gw. Chaque option vient d'un réglage de l'onglet :

| Élément | D'où il vient | Ce qu'il fait |
|---|---|---|
| `gw write` | Bouton « ÉCRIRE LA DISQUETTE » | Commande d'écriture de gw. |
| `--drive=A` | « Lecteur : » du bandeau | Lecteur utilisé. Un port saisi dans « COM : » ajouterait `--device=...`. |
| `--pre-erase` | « Pré-effacer chaque piste » | Efface chaque piste juste avant de l'écrire. |
| `--erase-empty` | « Effacer les pistes vides » | Efface les pistes absentes de l'image au lieu de les sauter. |
| `--retries=10` | « Essais : » | Jusqu'à 10 réécritures d'une piste dont la vérification échoue. |
| `--precomp 0=70:40=100:65=140` | Champ « Précompensation (--precomp) : » | 70 ns de précompensation du cylindre 0 au 39, 100 ns du 40 au 64, 140 ns à partir du 65. |
| `--format=amiga.amigados` | « Format : » | Format AmigaDOS double densité : 80 cylindres, 2 faces, 11 secteurs de 512 octets par piste. |
| `"D:\Amiga\Workbench 1.3.adf"` | « Image : » | Fichier à écrire. |

`--no-verify` est absent, puisque « Sans vérification » est décoché : gw relit chaque piste après l'avoir écrite. Le champ « Pistes » est vide, donc pas de `--tracks` : gw écrit toutes les pistes du format.

Les lignes suivantes proviennent de gw :

- `Format amiga.amigados` : le format utilisé.
- `Writing c=0-79:h=0-1` : les pistes à écrire, cylindres 0 à 79 (`c=`), têtes 0 et 1 (`h=`). Un cylindre est une position de la tête de lecture, du bord du disque (0) vers le centre ; chaque tête lit une face.
- `Precomp MFM, 0-:70ns, 40-:100ns, 65-:140ns` : la précompensation comprise par gw, palier par palier. La précompensation est une petite correction de synchronisation, en nanosecondes, qui augmente vers le centre du disque, où les bits sont plus serrés. Voir [Précompensation et calibration](Précompensation-et-calibration).
- `T0.0: Erasing Track` puis `T0.0: Writing Track (Flux: …)` : la piste du cylindre 0, tête 0, est effacée puis écrite. Entre parenthèses, gw résume le signal écrit : durée d'un tour, durée totale, mode d'écriture. `T0.1` est le cylindre 0, tête 1, et ainsi de suite jusqu'à `T79.1`.
- `All tracks verified` : chaque piste a été relue et reconnue par gw. C'est le bilan d'une écriture réussie.

Viennent ensuite les lignes de l'application : aucune piste n'a nécessité de nouvel essai, et `code retour : 0` signifie que gw s'est terminé sans erreur.

« Contrôler toutes les pistes » étant coché, l'application enchaîne automatiquement une relecture complète du disque :

```
Contrôle après écriture : relecture en flux de 160 piste(s) de l'image (3 tours).
>>> gw read --drive=A --revs=3 --tracks=c=0-79:h=0-1 "…\GreaseweazleGUI\check-r0-0.scp"
…
Contrôle complet : 160 piste(s) mesurée(s), 160 saine(s), 0 à surveiller, 0 critique(s) ou illisible(s).
CONTRÔLE APRÈS ÉCRITURE : 160/160 pistes saines
```

Les 160 pistes (80 cylindres × 2 têtes) sont relues trois tours chacune (`--revs=3`) dans un fichier temporaire de `%TEMP%\GreaseweazleGUI`, puis classées. Le verdict s'affiche aussi sous la ligne de calibration, comme sur la capture, et l'onglet « Qualité & alignement » s'ouvre avec le détail de chaque piste. Voir [Contrôle après écriture](Contrôle-après-écriture).

### Échec de vérification d'une piste

Si la vérification d'une piste échoue, par exemple sur la piste 12.0, gw l'efface et la réécrit :

```
T12.0: Erasing Track
T12.0: Writing Track (Flux: …)
T12.0: Erasing Track
T12.0: Writing Track (Verify Failure: Retry #1)
```

`Verify Failure: Retry #1` signifie que la relecture a échoué et que gw procède à un premier nouvel essai. Pendant ce temps, la barre d'état, en bas de la fenêtre, indique la piste en cours, la progression et `essai 1`. À la fin, l'application liste les pistes concernées, ici `Pistes ayant nécessité de nouveaux essais : 12.0 (x1)`. Quelques nouveaux essais isolés sont sans gravité. Si les 10 essais échouent, gw s'arrête sur `** FATAL ERROR:` suivi de `Failed to verify Track 12.0`, avec le code retour 1.

### Réécrire un seul cylindre

Pour réécrire seulement le cylindre 24 sur les deux faces, saisissez `c=24` dans « Pistes : » (« Options avancées »), puis cliquez sur « ÉCRIRE LA DISQUETTE ». La commande reçoit `--tracks=c=24` et gw annonce `Writing c=24:h=0-1`. Avec « Contrôler toutes les pistes », seules ces pistes sont relues. Pensez à vider le champ ensuite.

## En cas de problème

- **`Command Failed: …: Disk is Write Protected`**, puis `ERREUR : opération incomplète, gw s'est arrêté après …` : la disquette est protégée en écriture. Retirez la protection et relancez l'écriture.
- **« Fichier image introuvable. »** : le chemin du champ « Image : » ne mène à aucun fichier. Choisissez l'image avec le bouton dossier à droite du champ.
- **`Sector image requires a disk format to be specified`** (après `** FATAL ERROR:`), ou fenêtre « Format requis » depuis la Bibliothèque : une image IMG, IMA, ST ou DSK (sans signature CPC) ne contient pas sa géométrie. Choisissez son format dans « Format : », par exemple `ibm.720` ou `atarist.720`, puis relancez.
- **`Failed to verify Track …`** ou nombreux nouveaux essais : disquette usée, têtes encrassées ou précompensation inadaptée. Essayez une autre disquette, nettoyez les têtes (bouton « NETTOYER » de l'onglet « Outils », visible en « Mode expert »), passez à l'[Écriture lente](Écriture-lente) ou lancez une calibration.
- **Le bouton « Courbe » reste grisé** : aucune calibration n'existe pour la famille de l'image choisie, ou l'image est un flux (SCP, RAW...). Autres causes : seules des courbes par tête existent et « Écriture lente » est décochée (cochez-la, ou utilisez la carte « Courbe de calibration » de l'onglet « Accueil ») ; ou l'application vient d'être mise à jour et a abandonné les calibrations de la version précédente (voir « Détails techniques »).
- **Fenêtre « Protection contre la copie »** avant l'écriture d'une image SCP : l'image contient des pistes que gw ne peut pas reproduire. Voir « Image SCP à pistes non reproductibles » dans les détails techniques. N'écrivez jamais une telle image sur une disquette d'origine.
- **`Écriture annulée : image protégée non écrite.`** : vous avez répondu « Non » à la fenêtre « Protection contre la copie ». Rien n'a été écrit.
- **`Écriture annulée : la calibration n'a pas été lancée.`** : vous avez cliqué sur « Annuler », appuyé sur Échap ou fermé la fenêtre d'avertissement de la calibration. Rien n'a été écrit. Relancez l'écriture depuis la Bibliothèque, ou la restauration, puis cliquez sur « Lancer la calibration ».
- **`Écriture annulée : la disquette à écrire n'a pas été remise après la calibration.`** : après une calibration sur une disquette sacrifiée, vous avez cliqué sur « Annuler » au lieu de « Écrire l'image ». L'image n'a pas été écrite, mais la calibration est enregistrée : insérez la disquette à écrire et relancez l'écriture avec le même bouton de la Bibliothèque. Elle démarre sans nouvelle calibration.
- **`Calibration : remise de la disquette validée automatiquement après 120 s sans réponse.`** : personne n'a répondu à la fenêtre qui redemande la disquette à écrire. L'image a été écrite sur la disquette présente dans le lecteur, qui était peut-être encore la disquette sacrifiée : dans ce cas, insérez la disquette à écrire et relancez l'écriture ; la calibration n'est pas refaite.
- **`Écriture annulée : résultat de calibration refusé.`** : la calibration a donné un résultat douteux, par exemple non convergé sur certains cylindres, et vous avez cliqué sur « Arrêter » dans la fenêtre de décision, appuyé sur Échap ou fermé cette fenêtre. Rien n'a été écrit, et la calibration précédente est rétablie. Refaites la calibration avec « Calibrer », en test fin ou sur une autre disquette sacrifiée : voir « Résultat douteux : la fenêtre de décision » dans [Précompensation et calibration](Précompensation-et-calibration).
- **`Écriture annulée : la calibration rapide n'a pas été lancée.`** ou **`Écriture annulée : calibration rapide sans mesure exploitable.`** : avec « Test rapide », vous avez annulé la fenêtre d'avertissement de la calibration rapide, ou les cylindres mesurés n'ont pas pu être relus. L'image n'a pas été écrite ; dans le second cas, seuls les cylindres mesurés ont reçu le motif de test. Voir « Calibration rapide : niveau par disquette » dans [Précompensation et calibration](Précompensation-et-calibration).
- **`Écriture annulée : une face ne réagit pas à la précompensation.`** : avec « Test rapide » en écriture lente, à partir de la deuxième passe, le décalage relu sur une tête ne varie pas avec la précompensation écrite. La ligne de calibration affiche « Calibration rapide : une face ne réagit pas à la précompensation (voir le journal). », et le journal, précédé de la tête en cause, « Calibration : le décalage ne varie pas avec la précompensation écrite, cette face n'a pas été écrite (tête ou circuit d'écriture défaillant ?). ». L'image n'a pas été écrite : essayez une autre disquette, puis faites contrôler la tête et le lecteur.
- **`Calibration : avertissement validé automatiquement après 120 s sans réponse.`** : personne n'a répondu à la fenêtre d'avertissement, par exemple pendant votre absence. La calibration, puis l'écriture, ont eu lieu sur la disquette insérée, c'est-à-dire la disquette à écrire (la disquette de destination pendant une restauration). Après un clic sur « Calibrer », seule la calibration a eu lieu, sur la disquette insérée. Pour l'épargner la prochaine fois, restez devant l'écran au lancement de l'écriture pour cocher la case, ou calibrez d'abord avec « Calibrer » sur une disquette sacrifiée.

Pour les autres cas, voir [Dépannage](Dépannage).

## Détails techniques

### Image à écrire

- **« Image : »** : IPF, ADF, SCP, HFE, IMG, ST, DSK, RAW, D64, IMD... Choisi avec le bouton du champ, un ADF reçoit le format `amiga.amigados`, ou `amiga.amigados_hd` pour un ADF haute densité, reconnu à sa taille (1 802 240 octets pour 80 cylindres, contre 901 120 en double densité). Les autres images remettent le format à `(auto)`.
- **« Format : »** : `(auto)` ne transmet aucun `--format`, ce qui est obligatoire pour IPF, SCP et HFE. Liste : `amiga.amigados`, `amiga.amigados_hd`, `atarist.720`, `atarist.800`, `atarist.880`, `ibm.360`, `ibm.720`, `ibm.1440`, `ibm.scan`, `commodore.1541`, `mac.800`, `raw.250`, `raw.500`. Saisie libre possible.
- **« Profil précomp. : »** :
  - « Auto (selon image) » : la cellule de l'image, durée d'un bit, est mesurée. IPF et HFE : bits par piste ; HFE v3 : débit ; SCP : flux. Une cellule courte, sous 1 950 ns, désigne une image long track, sinon le profil standard 2 µs s'applique. Les images secteur, ADF, IMG, ST, sont standard par définition.
  - « Standard 2 us » ou « Long track 1,89 us » : profil forcé.
  - « Manuel » : le champ `--precomp` n'est jamais modifié.
  - Profils d'origine, sans calibration : standard `0=70:40=100:65=140`, long track `0=85:20=110:40=120:65=140`. Une calibration les remplace.
  - Calibrations d'une autre version : une courbe ou un profil calibré n'est utilisé que s'il a été produit par la même version de Greaseweazle Studio et par la même méthode de calibration. Au premier lancement d'une nouvelle version, les anciennes courbes sont abandonnées, les profils standard et long track reviennent aux valeurs d'origine, et les champs `--precomp` reviennent au profil d'origine, sauf avec le profil « Manuel ». Le journal l'indique, par exemple après une mise à jour depuis la version 12.0 : « Calibrations d'une version précédente de Greaseweazle Studio (antérieure à 12.1) ignorées : courbes et profils calibrés remis aux valeurs d'origine. Le lecteur sera recalibré à la prochaine écriture qui en a besoin. ». Auparavant, la configuration est copiée une seule fois à côté d'elle-même, sous le nom `GreaseweazleGUI.json.calib-v<ancienne version>.bak` (`GreaseweazleGUI.json.calib-ancienne.bak` pour une version antérieure à 12.1), et le journal donne son chemin : « Configuration sauvegardée avant l'abandon des anciennes calibrations : ... ». Voir [Précompensation et calibration](Précompensation-et-calibration).
- **« Courbe »** : affiche la courbe de précompensation calibrée pour la famille de l'image, standard ou long track ; avec « Écriture lente » cochée, les courbes par tête si elles sont à jour. Actif seulement si une courbe existe pour cette famille ; inactif pour un flux. Voir « Afficher la courbe de calibration » ci-dessus et [Précompensation et calibration](Précompensation-et-calibration).
- Le texte gris à droite de « ÉCRIRE LA DISQUETTE » détaille le profil retenu, par exemple `cellule … ns, … bits/piste` pour un IPF, ou la date et le lecteur d'une calibration.

### Options d'écriture

| Option | Effet |
|---|---|
| « Pré-effacer chaque piste » | `--pre-erase` : efface la piste juste avant de l'écrire, et avant chaque nouvel essai. Recommandé sur une disquette déjà utilisée. |
| « Effacer les pistes vides » | `--erase-empty` : efface les pistes vides de l'image au lieu de les sauter (ligne gw `Erasing Track` sans `Writing Track`). |
| « Sans vérification » | `--no-verify` : déconseillé, supprime la relecture de contrôle de gw. Bilan gw : `No tracks verified (Reason: Verify disabled)`. |
| « Essais : » | `--retries`, de 0 à 50 : réécritures d'une piste dont la vérification gw échoue. gw en fait 3 si l'option est absente ; l'application envoie toujours la valeur du champ. |
| « Écriture lente » | Tête 0 puis tête 1, une précompensation par tête, voir [Écriture lente](Écriture-lente). La case « Précompensation (--precomp) : » devient « Précomp. tête 0 (--precomp) : » et « Précomp. tête 1 (--precomp) : » s'active. |
| « Précompensation (--precomp) : » | Transmet le profil `cylindre=ns:cylindre=ns...` : chaque valeur s'applique à partir de son cylindre. Coché automatiquement quand un profil est appliqué. |
| « Contrôler toutes les pistes » | Relecture complète après écriture, voir [Contrôle après écriture](Contrôle-après-écriture). Une zone qui se relit différemment d'un tour à l'autre sur la disquette écrite est jugée selon l'image : défaut de la copie, réécrit comme une piste faible, si l'image n'en contient pas (image secteur, HFE v1 ou v2, piste stable d'une image SCP) ; « NON JUGÉE (zone instable) » si l'image peut en contenir (IPF, HFE v3, EDSK, flux RAW, KF, A2R ou CTR). Détail dans « Protections à bits faibles » de [Formats et limites](Formats-et-limites). |
| « Passes de réécriture : » | Nombre maximal de passes de réécriture des pistes faibles, de 0 à 10, 3 par défaut. 0 : contrôle seul. |
| « Calibration précomp : » | « Test standard : 1 cylindre sur 10 » (quelques minutes) ou « Test fin : tous les cylindres » (un quart d'heure environ), puis « Calibrer » : calibration complète du lecteur. Troisième choix, « Test rapide : niveau par disquette » : la forme de la courbe vient de la dernière calibration complète du lecteur, et seul son niveau est mesuré sur la disquette insérée, avant chaque écriture depuis la Bibliothèque ou une restauration, ou par « Calibrer » ; le profil obtenu est placé dans les champs `--precomp`, pour cette disquette seulement : après une écriture depuis la Bibliothèque, il est remplacé par le profil de la référence dès la fin de l'écriture ; après « Calibrer », il reste pour « ÉCRIRE LA DISQUETTE ». Avant chaque calibration, une fenêtre d'avertissement rappelle l'usure du support et se valide d'elle-même au bout de 120 s ; un résultat douteux ouvre ensuite une fenêtre de décision, sans délai. « Effacer les calibrations » supprime, après confirmation, toutes les courbes et les niveaux mesurés, et remet les profils d'origine : opération irréversible. Voir [Précompensation et calibration](Précompensation-et-calibration). |

gw ne vérifie pas un flux écrit tel quel (SCP ou RAW sans format) : son bilan est alors `No tracks verified (Reason: Verify unavailable)`. gw n'applique pas non plus `--precomp` à un flux.

### Image SCP à pistes non reproductibles

Certaines protections contre la copie reposent sur des « bits faibles » : une zone de la piste se relit différemment à chaque tour. Une image SCP enregistre plusieurs tours de chaque piste et conserve donc ces variations, mais gw n'écrit que le premier tour d'un flux : sur la disquette écrite, ces bits sont figés, et la protection risque de ne pas fonctionner. Les images IPF, HFE v3 et EDSK, elles, décrivent leurs zones faibles, que gw reproduit : voir « Protections à bits faibles » dans [Formats et limites](Formats-et-limites). Voir aussi « Protection contre la copie » dans le [Glossaire](Glossaire).

Avant d'écrire une image SCP, depuis « ÉCRIRE LA DISQUETTE » comme depuis la Bibliothèque, l'application analyse le flux de chaque piste. La barre d'état affiche « Analyse de l'image flux... » pendant l'analyse, faite une seule fois tant que le fichier ne change pas. Seules les pistes double densité (cellule de 1 700 à 2 300 ns) enregistrées sur plusieurs tours sont analysées. Un tour de référence est découpé en blocs de 32 intervalles entre transitions, et chaque bloc est recherché dans les autres tours ; une piste est jugée instable lorsqu'au moins trois blocs consécutifs manquent dans au moins deux autres tours (dans l'autre tour pour une image à deux tours), sans que les blocs instables dépassent le quart de la piste.

Si l'image contient de telles pistes, le journal l'indique (« Image flux : <n> piste(s) changent d'un tour à l'autre (<pistes>) : bits faibles d'une protection contre la copie probable. gw n'en écrit que le premier tour : la protection risque de ne pas fonctionner sur la disquette écrite. Ces pistes ne sont pas réécrites par le contrôle. »), puis la fenêtre « Protection contre la copie » demande confirmation :

```
L'image <image> contient <n> piste(s) dont le contenu change d'un tour à l'autre (<pistes>) : bits faibles d'une protection contre la copie probable.

gw n'écrit que le premier tour de chaque piste : ces bits seront figés et la protection risque de ne pas fonctionner sur la disquette écrite.

N'écrivez jamais cette image sur une disquette d'origine. Écrire quand même ?
```

« Non », le bouton par défaut, n'écrit rien : « Écriture annulée : image protégée non écrite. ». « Oui » écrit l'image.

Effets sur le [contrôle après écriture](Contrôle-après-écriture) :
- ces pistes, ainsi que celles déjà critiques ou illisibles dans l'image (journal : « Image flux : <n> piste(s) déjà critique(s) ou illisible(s) dans l'image (<pistes>) : piste non formatée, protection ou défaut de l'original. gw en écrit le premier tour tel quel : ces pistes ne sont ni réécrites ni comptées par le contrôle. »), ne sont jamais réécrites : une réécriture ne les rendrait pas plus fidèles ;
- si elles se relisent À SURVEILLER ou CRITIQUE, ou avec une zone instable, elles ne comptent ni parmi les pistes saines ni parmi les pistes faibles. Le journal cite celles qui sont À SURVEILLER ou CRITIQUE (« Contrôle : <n> piste(s) non reproductible(s) ou déjà critique(s) dans la source, non comptée(s) : <pistes> »), et le verdict les signale toutes à part : « CONTRÔLE APRÈS ÉCRITURE : <saines>/<total> pistes saines, <n> piste(s) non reproductible(s) ou déjà critique(s) non comptée(s) : <pistes> » ;
- une piste stable dans l'image qui se relit avec une zone instable est un défaut de la copie : elle est réécrite comme une piste faible (« Contrôle : zone instable d'un tour à l'autre sur la copie, piste(s) <pistes> : la source n'en contient pas, défaut probable du support. Ces pistes sont traitées comme faibles. ») ;
- une piste que l'image porte avec une courte zone instable, ou dont la stabilité n'a pas pu être mesurée (image d'un seul tour, par exemple), n'est pas jugée si elle se relit instable : « NON JUGÉE (zone instable) » dans le tableau, ni réécrite ni comptée parmi les pistes saines. Il en va de même de toutes les pistes si l'analyse de l'image a échoué.

L'état des pistes de l'image est jugé avec les seuils de jitter Standard (120 / 250 ns), quel que soit le réglage de l'onglet « Accueil ». L'analyse demande le module d'analyse SCP de l'application ; elle n'a pas lieu pendant une restauration, qui traite elle-même les pistes non reproductibles de l'original (voir [Restaurer une disquette](Restaurer-une-disquette)).

### Options avancées

| Option | Effet |
|---|---|
| « Pistes : » | `--tracks`, vide = toutes les pistes du format (`c=0-81:h=0-1` sans format). Syntaxe ci-dessous. |
| « Densel : » | `--densel=H` ou `--densel=L` : force le signal density select, broche 2, sur les lecteurs qui l'exploitent. « (non) » : rien n'est transmis. |
| « Fake index : » | `--fake-index`, par exemple `300rpm` ou `200ms`, pour un lecteur sans capteur d'index. |
| « Diskdefs : » | `--diskdefs` : fichier de définitions de formats personnalisé (`.cfg`). Vide = formats intégrés à gw. |
| « Flippy (--reverse) » | `--reverse`, pour la face B d'une disquette flippy. |
| « Secteurs durs (--hard-sectors) » | `--hard-sectors`. |
| « TG43 lecteur 8 pouces (--gen-tg43) » | `--gen-tg43`, pour les lecteurs 8 pouces. |

gw refuse de combiner « Fake index » et « Secteurs durs », ainsi que « Densel » et « TG43 ».

Syntaxe du champ « Pistes : », éléments séparés par `:` :

| Élément | Sens | Exemple |
|---|---|---|
| `c=` | Cylindres : liste de nombres et de plages séparés par des virgules, plage avec pas possible | `c=0-79`, `c=24`, `c=0-7,9-12`, `c=0-79/2` |
| `h=` | Têtes, 0 et/ou 1 | `h=0`, `h=0-1` |
| `step=` | Pas physiques de la tête entre deux cylindres | `step=2` : disquette 40 pistes dans un lecteur 80 pistes |
| `h0.off=`, `h1.off=` | Décalage de cylindre physique d'une tête | `h1.off=-1` |
| `hswap` | Inverse les têtes physiques | `hswap` |

Exemples : `c=0-79:h=0-1` ; `c=0:h=0` pour la seule piste 0 face 0. Un élément absent garde la valeur du format : `h=1` seul écrit tous les cylindres du format sur la tête 1.

### Pendant l'écriture

- La commande exacte apparaît dans le journal, précédée de `>>>`, avant chaque lancement. La ligne `<<< Terminé` donne le code retour, la durée et le nombre de lignes reçues de gw.
- La barre d'état indique `Écriture en cours...`, la piste en cours, la progression (`piste 12.0  (25/160, 16 %)` par exemple) et, s'il y en a, le numéro d'essai. Les pistes ayant nécessité de nouveaux essais sont listées en fin d'écriture.
- Le bouton « Arrêter » interrompt gw et toute séquence en cours, y compris entre deux commandes : `*** Interrompu par l'utilisateur ***`.
- Pendant une opération, les onglets sont verrouillés.
- Si gw s'arrête avec le code 0 sans imprimer sa ligne de bilan (`All tracks verified`, `No tracks verified...` ou `... tracks verified...`), l'application signale une opération incomplète (`ERREUR : opération incomplète...`) et n'enchaîne aucune étape. C'est notamment le cas d'une disquette protégée en écriture : gw affiche `Command Failed:` suivi de la commande refusée et de `Disk is Write Protected`.
- Une erreur gw (code retour différent de 0) arrête la séquence : `Séquence interrompue : gw a retourné une erreur.`
- « Chrono » (bandeau) ajoute `--time` : gw termine par `Time elapsed: … seconds`.

### Écriture pendant une restauration

L'onglet [Restauration](Restaurer-une-disquette) écrit par cet onglet. Pendant la restauration, il y impose des règles plus strictes : écriture lente, 20 essais, 5 passes de réécriture, contrôle de toutes les pistes. La calibration existante du lecteur est conservée et n'est jamais refaite : courbes par tête si elles sont à jour, sinon courbe commune. Une calibration par tête en test fin n'a lieu que si aucune n'existe pour ce type d'image. Si « Test rapide : niveau par disquette » était choisi avant la restauration, le niveau de la courbe est en plus mesuré sur la disquette de destination, tête par tête, sans recalibrer. La fenêtre d'avertissement d'une calibration complète permet de la faire sur une disquette sacrifiée : la disquette de destination est ensuite redemandée, puis de nouveau vérifiée avant l'écriture ; sans réponse au bout de 120 s, la restauration reprend seule, toujours avec cette vérification. À la fin, l'état d'origine de l'onglet Écriture et le lecteur du bandeau sont rétablis. Les options « Flippy (--reverse) », « Densel » et « Fake index » de l'onglet s'appliquent aux lectures et écritures de la restauration ; « Secteurs durs » ou « TG43 » cochés empêchent de la lancer.

### Formats exclus de la calibration ou du contrôle

Images haute densité, formats GCR (Commodore, Apple II, Mac), flux, secteurs durs et TG43 ne sont pas traités de la même façon par la calibration automatique et le contrôle après écriture. La liste de référence est dans [Formats et limites](Formats-et-limites).
