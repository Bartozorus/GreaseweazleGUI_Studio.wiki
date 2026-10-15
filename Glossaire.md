# Glossaire

Les mots de la disquette et de Greaseweazle Studio, expliqués simplement. Chaque entrée dit d'abord ce que c'est, puis où tu le croises dans l'application. Les termes sont regroupés par thème, du matériel jusqu'à la restauration.

Pour démarrer, lis plutôt [Premiers pas](Premiers-pas). Pour savoir quelles fonctions acceptent quels formats, voir [Formats et limites](Formats-et-limites).

## Le matériel

### Greaseweazle et gw.exe

Le Greaseweazle est une petite carte USB, créée par Keir Fraser, qui relie un lecteur de disquette à un PC. `gw.exe` est son programme en ligne de commande, les « host tools » : c'est lui qui lit et écrit les disquettes. Greaseweazle Studio prépare les commandes `gw`, les lance et lit leurs réponses.

**Où tu le vois dans l'appli :** en haut à droite, « gw.exe prêt » ou « gw.exe introuvable ». Chaque commande lancée apparaît dans le journal, précédée de `>>>`, par exemple `>>> gw info`, et se termine par une ligne `<<< Terminé (code retour : 0, ...)`. La carte « Tester le Greaseweazle » de l'onglet « Accueil » lance `gw info`.

### Lecteur A, B, 0, 1 et 2

Ce choix dit à gw quel lecteur utiliser et comment il est câblé. A et B : lecteur branché sur une nappe de PC avec twist, des fils croisés (bus IBM-PC). 0, 1 et 2 : nappe droite (bus Shugart), le cas typique d'un lecteur Amiga.

**Où tu le vois dans l'appli :** liste « Lecteur : » du bandeau, transmise à gw sous la forme `--drive=A`. L'onglet « Restauration » a sa propre liste « Lecteur : » dans « 1. Disquette d'origine » et dans « 2. Disquette de destination ».

### Port COM

Windows voit le Greaseweazle comme un port série, nommé COM3, COM5, etc. Laisse le champ vide : gw trouve la carte tout seul. Ne l'indique que si la détection échoue.

**Où tu le vois dans l'appli :** champ « COM : » du bandeau, avec le texte gris « auto » quand il est vide. Rempli, il est transmis sous la forme `--device=COM5`. `gw info` affiche le port trouvé sur sa ligne `Port:`.

## La disquette

### Piste

Un anneau de données sur une face de la disquette. gw la note `T<cylindre>.<tête>` : `T0.0` est la piste du cylindre 0, tête 0.

**Où tu le vois dans l'appli :** dans le journal, par exemple `T0.0: Writing Track (...)`. Dans la colonne « Piste » de l'onglet « Qualité & alignement », elle s'écrit `0.0`, `40.1`, etc. Les listes de pistes faibles du contrôle utilisent la même notation.

### Secteur

Un bloc de données d'une piste, de 512 octets sur Amiga, Atari ST et PC. Une piste Amiga double densité en contient 11, une piste PC 720 Ko en contient 9, une piste PC 1,44 Mo en contient 18. Chaque secteur porte un numéro et une somme de contrôle : gw sait donc dire si un secteur a été lu correctement ou non.

**Où tu le vois dans l'appli :** dans le journal d'une lecture avec un format, par exemple `T0.0: AmigaDOS (11/11 sectors) from ...` (11 secteurs lus sur 11) et `Found 1760 sectors of 1760 (100%)` à la fin. Dans la grille `Cyl->` / `H. S:`, un point est un secteur lu, un `X` un secteur manquant. Dans une image secteur (`.adf`, `.img`...), gw remplace un secteur manquant par un bloc rempli du texte `-=[BAD SECTOR]=-`. La restauration compare l'original et la copie secteur par secteur : « N secteur(s) différent(s) sur 1760 ».

### Cylindre

Les deux pistes situées à la même distance du centre, une sur chaque face. Une disquette 3,5" double densité en compte 80, numérotés de 0, au bord, à 79, vers le centre. Les cylindres intérieurs sont les plus serrés : c'est là que l'écriture est la plus délicate.

**Où tu le vois dans l'appli :** `c=0-79` dans le champ « Pistes : », champ « Cylindres : » de l'onglet « Qualité & alignement », fenêtre « Courbe », qui donne une valeur de précompensation par cylindre.

### Tête (face)

Le lecteur a une tête par face, la tête 0 et la tête 1. Une disquette double face est écrite par les deux.

**Où tu le vois dans l'appli :** `h=0`, `h=1` ou `h=0-1` dans le champ « Pistes : », case « Écriture lente », qui écrit la tête 0 puis la tête 1, liste « Têtes : » de l'onglet « Qualité & alignement », étape « Écrire la tête 0 puis la tête 1 » de la restauration.

### Tour (révolution)

Un tour complet de la disquette dans le lecteur, soit 200 ms à 300 tr/min. Lire plusieurs tours d'une même piste donne plusieurs chances de bien la lire, et permet de comparer les tours entre eux.

**Où tu le vois dans l'appli :** champ « Tours : » des onglets « Lecture / Dump », 5 par défaut, et « Qualité & alignement », 3 par défaut. Option gw `--revs`. Le contrôle après écriture et la calibration relisent 3 tours, la restauration lit l'original sur 5 tours.

### Densité : DD et HD

Double densité (DD) : 250 kbit/s, une cellule de 2 µs, 880 Ko sur Amiga et 720 Ko sur PC. Haute densité (HD) : 500 kbit/s, une cellule de 1 µs, 1 760 Ko sur Amiga et 1,44 Mo sur PC.

**Où tu le vois dans l'appli :** formats `amiga.amigados` (DD) et `amiga.amigados_hd` (HD) de la liste « Format : ». La calibration, le contrôle des pistes et l'onglet « Qualité & alignement » sont faits pour la double densité : voir [Formats et limites](Formats-et-limites).

### Protection en écriture

Un petit volet qui empêche toute écriture. Disquette 3,5" : fenêtre ouverte, disquette protégée. 5,25" : encoche couverte, disquette protégée. Protège toujours un original avant de le lire.

**Où tu le vois dans l'appli :** « Conseil : protège-la en écriture avant de commencer. » dans l'onglet « Restauration ». Si tu écris sur une disquette protégée, gw s'arrête sur une ligne `Command Failed: ...` qui se termine par `Disk is Write Protected`, et l'application signale une opération incomplète.

### Disquette pressée

Une disquette commerciale dupliquée en usine, par exemple un jeu d'origine.

**Où tu le vois dans l'appli :** nulle part dans l'interface. La page [Qualité et alignement](Qualité-et-alignement) conseille d'en mesurer une, en bon état, pour évaluer un lecteur ou régler son alignement.

### Flippy

Une disquette 5,25" utilisée des deux côtés dans un lecteur simple face, en la retournant. La face B défile alors à l'envers : gw doit inverser le flux pour la lire ou l'écrire.

**Où tu le vois dans l'appli :** case « Flippy (--reverse) » des « Options avancées » de l'onglet « Écriture », case « Face B flippy (--reverse) » de l'onglet « Lecture / Dump ». La case de l'onglet « Écriture » vaut aussi pour les relectures de la calibration, du contrôle et de la restauration.

## Le signal et le codage

### Flux

Ce que le lecteur capte vraiment : la suite des durées qui séparent deux inversions magnétiques. Le Greaseweazle mesure ces durées, puis gw les décode en octets. Un fichier de flux garde tout, y compris ce qu'un décodage perdrait.

**Où tu le vois dans l'appli :** case « Flux brut (--raw) » de l'onglet « Lecture / Dump », fichiers `.scp`, choix « Copie exacte du flux (disquette protégée ou format inconnu) » de la restauration. Le contrôle après écriture et l'onglet « Qualité & alignement » relisent les pistes en flux.

### Cellule

L'unité de temps du codage : chaque inversion magnétique tombe sur une frontière de cellule. Elle dure 2 µs en double densité et 1 µs en haute densité. gw écrit un ADF avec une cellule de 1 973,5 ns.

**Où tu le vois dans l'appli :** colonne « Cell ns » de l'onglet « Qualité & alignement ». Pour un IPF ou un HFE, le texte gris à droite du bouton « ÉCRIRE LA DISQUETTE » donne la cellule mesurée, sous la forme « cellule ... ns, ... bits/piste ».

### MFM

Le codage des disquettes Amiga, PC et Atari ST. Entre deux inversions, il y a toujours 2, 3 ou 4 cellules. Les analyses de l'application sont faites pour le MFM double densité.

**Où tu le vois dans l'appli :** colonne « Erreurs » de l'onglet « Qualité & alignement » : elle compte les intervalles qui ne valent ni 2, 3 ou 4 cellules, ni un marqueur de 5 cellules.

### GCR

Un autre codage, utilisé par le Commodore 1541 du C64, l'Apple II et le Mac. Sa cellule est plus longue et change selon la zone de la disquette : de 3,25 à 4 µs sur un 1541. L'application ne sait pas l'analyser.

**Où tu le vois dans l'appli :** formats `commodore.1541` et `mac.800` de la liste « Format : ». Avec une image ou un format GCR, le journal annonce par exemple « Contrôle de toutes les pistes non applicable (format GCR commodore.1541) : l'analyse de flux est calibrée pour le MFM double densité. Écriture sans contrôle. »

### Long track

Une piste qui contient plus de cellules que la normale. Pour tenir en un tour, chaque cellule est plus courte, environ 1,89 µs au lieu de 2 µs. Certains formats propriétaires s'en servent. L'application lui réserve une famille de précompensation à part, choisie quand la cellule de l'image est sous 1 950 ns.

**Où tu le vois dans l'appli :** choix « Long track 1,89 us » de « Profil précomp. : », et mention « LONG TRACK » dans le texte du profil Auto.

## Les fichiers images

### Image secteur, image à bits, image flux

Trois façons d'enregistrer une disquette. Une image secteur (ADF, IMG, ST) ne garde que les données décodées, secteur par secteur : petite et parfaite pour un émulateur, mais aveugle aux protections. Une image flux (SCP, RAW) garde le signal tel que le lecteur l'a lu, protections comprises ; entre les deux, une image à bits (IPF, HFE) décrit chaque piste bit par bit.

**Où tu le vois dans l'appli :** dans l'onglet « Lecture / Dump », le bouton « ... » de « Sortie : » propose « Flux SCP (préservation) », « ADF (AmigaDOS) », « Kryoflux stream » et « HFE ». Le champ vide affiche « Fichier à créer : .scp pour archiver, .adf pour un émulateur ».

### ADF

L'image secteur des disquettes Amiga. Un ADF double densité fait 901 120 octets : 80 cylindres × 2 têtes × 11 secteurs × 512 octets. Un ADF haute densité en fait le double, 1 802 240 octets, avec 22 secteurs par piste.

**Où tu le vois dans l'appli :** l'application reconnaît un ADF haute densité à sa taille et choisit seule le format `amiga.amigados_hd`, sinon `amiga.amigados`. Dans la « Bibliothèque », le cadre de droite affiche « Taille : 880 Ko » pour un ADF double densité.

### IMG, IMA et ST

Des images secteur « brutes » : les secteurs bout à bout, sans en-tête. IMG et IMA viennent du PC, ST de l'Atari ST. Le fichier ne dit pas sa géométrie, donc gw exige le format ; c'est aussi le cas d'un DSK sans signature Amstrad CPC.

**Où tu le vois dans l'appli :** sans format choisi, « Écriture rapide » et « Écriture lente » ouvrent la fenêtre « Format requis ». Choisis alors le format dans « Format : » de l'onglet « Écriture », `ibm.720` ou `atarist.720` par exemple, puis relance.

### IPF

Le format de préservation de la Software Preservation Society, très répandu pour les jeux Amiga d'origine : il décrit chaque piste, protections comprises. gw sait l'écrire sur une disquette mais pas en créer. Il a besoin pour cela de la bibliothèque SPS, `CAPSImg_x64.dll` ou `CAPSImg.dll`, sinon il répond `Could not find SPS/CAPS library`.

**Où tu le vois dans l'appli :** laisse « Format : » sur `(auto)` pour un IPF. Le profil Auto lit dans l'IPF le nombre de bits par piste pour choisir la famille standard ou long track.

### HFE

Le format de l'émulateur de lecteur HxC : chaque piste est stockée bit par bit, avec un débit déclaré dans l'en-tête. L'application lit sa table des pistes, ou ce débit pour un HFE v3, pour connaître sa densité.

**Où tu le vois dans l'appli :** laisse « Format : » sur `(auto)`. La calibration génère elle-même un HFE de test, `precomp-pattern.hfe`, dans `%TEMP%\GreaseweazleGUI\`.

### SCP

Le format de flux de la SuperCard Pro : plusieurs tours de chaque piste, tels que le lecteur les a lus. C'est le format conseillé pour archiver une disquette, protégée ou non. Écrit tel quel, sans format, un SCP ne reçoit ni précompensation ni vérification de gw.

**Où tu le vois dans l'appli :** « Sortie : » en `.scp` dans l'onglet « Lecture / Dump », fichier `<nom> - original.scp` d'une restauration en copie exacte du flux. En fin d'écriture d'un SCP, gw affiche `No tracks verified (Reason: Verify unavailable)`.

### RAW (KryoFlux)

Le format de flux de la carte KryoFlux : un fichier par piste. gw exige un nom de la forme `nom00.0.raw`, puis crée `nom00.0.raw`, `nom00.1.raw`, `nom01.0.raw`, etc.

**Où tu le vois dans l'appli :** type « Kryoflux stream » du bouton « ... » de « Sortie : », dans l'onglet « Lecture / Dump ». Comme pour un SCP, si tu lis un `.raw` avec un format, coche « Flux brut (--raw) » : sans cette case, gw enregistre un flux reconstitué à partir des secteurs décodés, et le journal t'en avertit.

### Format (`--format`)

Le nom que gw donne à un format de disquette : `amiga.amigados`, `ibm.720`, `atarist.720`... Il dit à gw combien de secteurs attendre sur chaque piste et comment les coder. `(auto)` ne transmet aucun format : c'est le bon choix pour un IPF, un SCP ou un HFE, qui décrivent déjà leurs pistes.

**Où tu le vois dans l'appli :** liste « Format : » des onglets « Écriture », « Lecture / Dump », « Conversion », « Comparaison » et « Restauration ». Dans l'onglet « Écriture », tu peux aussi taper un nom de format.

### Diskdefs

Un fichier texte, en `.cfg`, qui décrit des formats de disquette pour gw. gw a les siens, intégrés : tu n'en as besoin que pour un format qu'il ne connaît pas.

**Où tu le vois dans l'appli :** champ « Diskdefs : » des « Options avancées » de l'onglet « Écriture » et de l'onglet « Lecture / Dump », avec le texte gris « vide = formats intégrés à gw ». Option gw `--diskdefs`.

## L'écriture

### Pré-effacement

Effacer chaque piste juste avant de l'écrire, pour qu'il ne reste rien de l'ancien contenu. C'est recommandé sur une disquette déjà utilisée.

**Où tu le vois dans l'appli :** case « Pré-effacer chaque piste » de l'onglet « Écriture », option `--pre-erase`. Le journal affiche alors `T0.0: Erasing Track` avant chaque piste. « Écriture rapide », « Écriture lente » et la restauration la cochent.

### Effacer les pistes vides

Une image peut ne pas contenir certaines pistes. Sans cette option, gw les saute et l'ancien contenu y reste ; avec elle, il les efface.

**Où tu le vois dans l'appli :** case « Effacer les pistes vides », option `--erase-empty`. Les boutons de la « Bibliothèque » la décochent quand le nombre de faces de l'image est inconnu (IMG, ST, IMD, D64, SCP...), pour ne pas effacer la face 1 d'une image simple face.

### Vérification gw

Après chaque piste écrite, gw la relit et vérifie qu'elle est correcte. En cas d'échec, il la réécrit, jusqu'au nombre d'essais choisi. Pour un flux écrit tel quel, cette vérification n'existe pas.

**Où tu le vois dans l'appli :** une réécriture apparaît dans le journal sous la forme `T12.1: Writing Track (Verify Failure: Retry #1)`, et une écriture réussie se termine par `All tracks verified`. La case « Sans vérification », option `--no-verify`, la supprime : c'est déconseillé.

### Essais (retries)

Le nombre de nouvelles tentatives. À l'écriture, ce sont les réécritures d'une piste dont la vérification échoue. À la lecture avec un format, ce sont les relectures d'une piste à laquelle il manque des secteurs.

**Où tu le vois dans l'appli :** champ « Essais : » des onglets « Écriture », « Lecture / Dump » et « Comparaison », de 0 à 50, 10 par défaut. Option gw `--retries`. En fin d'écriture, le journal liste les « Pistes ayant nécessité des retries ».

### Précompensation

À la lecture, deux inversions magnétiques proches se repoussent légèrement, et le signal arrive décalé. La précompensation les décale d'avance, dans l'autre sens, au moment d'écrire ; le besoin augmente vers les cylindres intérieurs. Elle s'écrit `cylindre=nanosecondes` : `0=70:40=100:65=140` donne 70 ns aux cylindres 0 à 39, 100 ns de 40 à 64, puis 140 ns.

**Où tu le vois dans l'appli :** case « Précompensation (--precomp) : » et son champ, dans l'onglet « Écriture ». Voir [Précompensation et calibration](Précompensation-et-calibration).

### Décalage de pic

Le nom technique de ce déplacement à la lecture (« peak shift ») : un intervalle court encadré par deux longs est lu trop long, un intervalle de 3 cellules encadré par deux courts est lu trop court. La calibration le mesure : positif, la précompensation est insuffisante ; négatif, elle est excessive ; nul, elle est idéale.

**Où tu le vois dans l'appli :** lignes « décalage résiduel moyen » du journal de la calibration, et fenêtre « Courbe ».

### Profil Auto

Le réglage qui choisit seul la précompensation d'après l'image. Il mesure la cellule d'un IPF, d'un HFE ou d'un SCP, puis applique le profil de la famille standard (2 µs) ou long track (cellule sous 1 950 ns). Une image secteur (ADF, IMG, ST...) reçoit d'office le profil standard.

**Où tu le vois dans l'appli :** choix « Auto (selon image) » de « Profil précomp. : ». Le texte gris à droite du bouton « ÉCRIRE LA DISQUETTE » explique le choix, par exemple « Auto : image secteur (.adf) -> standard 2 us (0=70:40=100:65=140) ».

### Calibration

La mesure, sur ton lecteur, de la précompensation qui lui convient. L'application écrit un motif de test sur une disquette sans valeur, le relit et calcule une valeur par cylindre. Le test standard, un cylindre sur dix, prend quelques minutes ; le test fin, tous les cylindres, un quart d'heure environ.

**Où tu le vois dans l'appli :** ligne « Calibration précomp : » de l'onglet « Écriture », avec les boutons « Calibrer » et « Effacer les calibrations », puis fenêtre de confirmation « Calibration precomp ». « Écriture rapide » et « Écriture lente » la lancent seules quand elle manque.

### Motif de test

Ce que la calibration écrit à la place de l'image : des données pseudo-aléatoires codées en MFM, à la densité de l'image. Toutes ses pistes ont la même richesse de motifs, ce qui rend la mesure indépendante du contenu de l'image.

**Où tu le vois dans l'appli :** fenêtre de confirmation « Calibration precomp » et ligne « Motif de test : HFE de données pseudo-aléatoires généré, ... » du journal. Le fichier s'appelle `precomp-pattern.hfe`.

### Courbe

Le résultat d'une calibration : une valeur de précompensation pour chaque cylindre, croissante vers le centre, dessinée avec les mesures qui l'ont produite. En écriture lente, il y a une courbe par tête.

**Où tu le vois dans l'appli :** bouton « Courbe » de l'onglet « Écriture ». « NON CONVERGÉE » en rouge dans le titre signale un résultat peu sûr : refais un test fin, ou essaie une autre disquette.

### Écriture rapide et écriture lente

Deux boutons de la « Bibliothèque » qui règlent tout et écrivent l'image choisie. « Écriture rapide » écrit les deux têtes ensemble, sans contrôle complet. « Écriture lente » écrit toute la tête 0, puis toute la tête 1, chacune avec sa propre précompensation, puis contrôle toutes les pistes.

**Où tu le vois dans l'appli :** boutons « Écriture rapide » et « Écriture lente » de l'onglet « Bibliothèque », case « Écriture lente » de l'onglet « Écriture ». Voir [Écriture lente](Écriture-lente).

### Champ Pistes (`--tracks`)

Il limite une opération à certaines pistes : `c=` choisit les cylindres, `h=` les têtes. `c=0-79:h=0-1` désigne tout le disque, `c=24` le seul cylindre 24, `c=0:h=0` la seule piste 0 de la face 0. Vide, il vise toutes les pistes du format.

**Où tu le vois dans l'appli :** champ « Pistes : » des « Options avancées » de l'onglet « Écriture », et des onglets « Lecture / Dump » et « Conversion ».

## Le contrôle et la qualité

### Contrôle après écriture

Après l'écriture, l'application relit en flux toutes les pistes écrites, juge chaque piste, puis réécrit seulement les pistes faibles. Elle recommence au plus autant de fois que le nombre de « Passes de réécriture », 3 par défaut.

**Où tu le vois dans l'appli :** case « Contrôler toutes les pistes » et champ « Passes de réécriture : » de l'onglet « Écriture ». Le résultat s'affiche dans l'onglet « Qualité & alignement », par exemple « CONTRÔLE APRÈS ÉCRITURE : 160/160 pistes saines ». Voir [Contrôle après écriture](Contrôle-après-écriture).

### Piste faible

Une piste que le contrôle juge À SURVEILLER, CRITIQUE, illisible, ou qui manque à la relecture : elle est réécrite. À ne pas confondre avec les « bits faibles » d'une protection, volontairement instables.

**Où tu le vois dans l'appli :** journal du contrôle, par exemple « Réécriture des pistes faibles, passe 1/3 : ... » suivi de la liste des pistes.

### État d'une piste

Le verdict sur une piste : SAIN, À SURVEILLER ou CRITIQUE, d'après ses erreurs, ses trous, sa stabilité et son jitter. ILLISIBLE veut dire que le flux est inexploitable, ABSENTE que la piste n'a pas été relue.

**Où tu le vois dans l'appli :** colonne « État » de l'onglet « Qualité & alignement ». Les seuils sont dans [Qualité et alignement](Qualité-et-alignement).

### Jitter

L'irrégularité du signal : l'écart type de la durée des intervalles de 2 cellules, en nanosecondes. Plus il est bas, mieux c'est ; une piste SAINE a un jitter inférieur à 120 ns.

**Où tu le vois dans l'appli :** colonne « Jitter ns » de l'onglet « Qualité & alignement ».

### Erreurs, trous et stabilité

Les autres mesures d'une piste. Les erreurs sont les intervalles qui ne correspondent à aucune durée MFM valide, en moyenne par tour ; les trous, les silences de 20 µs ou plus sans aucune inversion. La stabilité est l'écart entre le plus grand et le plus petit nombre d'inversions des tours lus.

**Où tu le vois dans l'appli :** colonnes « Erreurs », « Trous » et « Stab » de l'onglet « Qualité & alignement ».

### Asymétrie et score

L'asymétrie mesure l'écart des intervalles de 3 et 4 cellules à leur durée théorique. Le score résume jitter, asymétrie, erreurs, trous et stabilité : plus il est bas, meilleure est la lecture. Il dépend du contenu de la disquette et ne se compare que sur une même disquette.

**Où tu le vois dans l'appli :** colonnes « Asym. » et « Score », barres de score par cylindre et bandeau « Qualité de lecture » de l'onglet « Qualité & alignement ».

## Les protections

### Protection contre la copie

Des pistes volontairement hors norme, comme des secteurs non standard, des long tracks ou des bits faibles qui se lisent différemment à chaque passage. Elles empêchent une copie secteur par secteur de fonctionner. Pour les garder, il faut copier le flux (SCP) ou partir d'une image IPF.

**Où tu le vois dans l'appli :** choix « Copie exacte du flux (disquette protégée ou format inconnu) » de l'onglet « Restauration ». Dans l'onglet « Comparaison », une piste dont tous les secteurs diffèrent est « probablement illisible ou non-AmigaDOS (protection) ».

## Les options de lecteur avancées

Ces options ne servent qu'avec un matériel particulier. Elles sont dans les « Options avancées » de l'onglet « Écriture ».

### Densel

Force le signal de choix de densité, sur la broche 2 de l'interface du lecteur : H pour un niveau haut, L pour un niveau bas. Seuls certains lecteurs l'exploitent ; « (non) » laisse le lecteur décider.

**Où tu le vois dans l'appli :** liste « Densel : » des onglets « Écriture » et « Lecture / Dump », option `--densel=H` ou `--densel=L`. Celle de l'onglet « Écriture » vaut aussi pour les relectures de la calibration, du contrôle et de la restauration.

### Fake index

Le lecteur envoie une impulsion d'index à chaque tour : c'est le repère du début de piste. Pour un lecteur sans capteur d'index, gw peut la simuler à partir d'une vitesse, par exemple `300rpm` ou `200ms`.

**Où tu le vois dans l'appli :** champ « Fake index : », avec le texte gris « vide = lecteur normal », option `--fake-index`. Il vaut aussi pour les relectures, et gw refuse de le combiner avec `--hard-sectors`.

### Secteurs durs

D'anciennes disquettes dont chaque secteur est marqué par un trou physique. gw compte ces trous et l'annonce sur une ligne `Drive reports N hard sectors`.

**Où tu le vois dans l'appli :** case « Secteurs durs (--hard-sectors) ». Cochée, elle désactive la calibration et le contrôle des pistes, et la restauration refuse de démarrer.

### TG43

Un signal que certains lecteurs 8 pouces attendent sur la broche 2, pour savoir que la tête a dépassé la piste 43. gw le bascule selon le cylindre : à partir du cylindre 43 en écriture, du cylindre 60 en lecture.

**Où tu le vois dans l'appli :** case « TG43 lecteur 8 pouces (--gen-tg43) ». Comme « Secteurs durs », elle désactive la calibration et le contrôle, et la restauration refuse de démarrer. gw refuse de la combiner avec `--densel`.

## La restauration

### Restauration

Copier une disquette d'origine sur une disquette vierge, avec les règles les plus strictes : lecture vérifiée, calibration par tête, écriture lente, contrôle de toutes les pistes, puis comparaison avec l'original. L'assistant enchaîne huit étapes, de « Lire la disquette d'origine » à « Comparer la copie à l'original ».

**Où tu le vois dans l'appli :** onglet « Restauration » et bouton « RESTAURER LA DISQUETTE ». Voir [Restaurer une disquette](Restaurer-une-disquette).

### Sonde

Avant d'écrire, la restauration relit le seul cylindre 0 de la disquette de destination. Si tous les secteurs qu'elle arrive à relire sont identiques à ceux de l'original, c'est sans doute l'original resté dans le lecteur : l'écriture est refusée. La sonde n'a lieu qu'avec un format ; en copie exacte du flux avec un seul lecteur, l'application te demande à la place de confirmer que tu as bien changé de disquette.

**Où tu le vois dans l'appli :** étape « Vérifier la disquette de destination ». Quand la sonde reconnaît l'original, le bouton « Écraser quand même » apparaît dans l'encadré jaune : clique-le seulement si la disquette insérée est vraiment une copie à remplacer.
