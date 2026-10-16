# Glossaire

Les termes de la disquette et de Greaseweazle Studio, expliqués simplement. Chaque entrée donne d'abord la définition, puis l'endroit où le terme apparaît dans l'application. Les entrées sont regroupées par thème, du matériel jusqu'à la restauration.

Pour démarrer, consultez plutôt [Premiers pas](Premiers-pas). Pour savoir quelles fonctions acceptent quels formats, voir [Formats et limites](Formats-et-limites).

## Le matériel

### Greaseweazle et gw.exe

Le Greaseweazle est une petite carte USB, créée par Keir Fraser, qui relie un lecteur de disquette à un PC. `gw.exe` est son programme en ligne de commande, les « host tools » : c'est lui qui lit et écrit les disquettes. Greaseweazle Studio prépare les commandes `gw`, les lance et lit leurs réponses.

**Dans l'application :** en haut à droite, « gw.exe prêt » ou « gw.exe introuvable ». Chaque commande lancée apparaît dans le journal, précédée de `>>>`, par exemple `>>> gw info`, et se termine par une ligne `<<< Terminé (code retour : 0, ...)`. La carte « Tester le Greaseweazle » de l'onglet « Accueil » (« Vérifier que la carte répond (gw info), puis détecter les lecteurs branchés (A, B, 0 à 3). ») lance `gw info`, puis cherche les lecteurs branchés.

### Lecteur A, B, 0 à 3

Ce choix indique à gw quel lecteur utiliser et comment il est câblé. A et B : lecteur branché sur une nappe de PC avec twist, c'est-à-dire des fils croisés (bus IBM-PC). 0 à 3 : nappe droite (bus Shugart), le cas typique d'un lecteur Amiga. Au démarrage, l'application cherche le lecteur branché : elle ramène la tête au cylindre 0 avec `gw seek`, sans faire tourner le moteur ni écrire, en commençant par le lecteur mémorisé, et retient le premier qui répond.

**Dans l'application :** liste « Lecteur : » du bandeau, transmise à gw sous la forme `--drive=A`. L'onglet « Restauration » a sa propre liste « Lecteur : » dans « 1. Disquette d'origine » et dans « 2. Disquette de destination ». La détection est notée dans le journal, par exemple « Lecteur … détecté. », ou « Lecteur … sélectionné : le lecteur … ne répond pas. » quand elle change le choix du bandeau. Si aucun lecteur ne répond : « Aucun lecteur détecté : vérifiez l'alimentation du lecteur, la nappe et son sens, puis le type de nappe (A ou B : nappe PC avec twist ; 0 à 3 : nappe droite). » La carte « Tester le Greaseweazle » de l'Accueil teste tous les lecteurs.

### Port COM

Windows présente le Greaseweazle comme un port série, nommé COM3, COM5, etc. Laissez le champ vide : gw trouve la carte automatiquement. Ne l'indiquez que si la détection échoue.

**Dans l'application :** champ « COM : » du bandeau, avec le texte gris « auto » quand il est vide. Lorsqu'il est rempli, il est transmis sous la forme `--device=COM5`. `gw info` affiche le port trouvé sur sa ligne `Port:`.

## La disquette

### Piste

Un anneau de données sur une face de la disquette. gw la note `T<cylindre>.<tête>` : `T0.0` est la piste du cylindre 0, tête 0.

**Dans l'application :** dans le journal, par exemple `T0.0: Writing Track (...)`. Dans la colonne « Piste » de l'onglet « Qualité & alignement », elle s'écrit `0.0`, `40.1`, etc. Les listes de pistes faibles du contrôle utilisent la même notation.

### Secteur

Un bloc de données d'une piste, de 512 octets sur Amiga, Atari ST et PC. Une piste Amiga double densité en contient 11, une piste PC 720 Ko en contient 9, une piste PC 1,44 Mo en contient 18. Chaque secteur porte un numéro et une somme de contrôle : gw peut donc déterminer si un secteur a été lu correctement ou non.

**Dans l'application :** dans le journal d'une lecture avec un format, par exemple `T0.0: AmigaDOS (11/11 sectors) from ...` (11 secteurs lus sur 11) et `Found 1760 sectors of 1760 (100%)` à la fin. Dans la grille `Cyl->` / `H. S:`, un point est un secteur lu, un `X` un secteur manquant. Dans une image secteur (`.adf`, `.img`...), gw remplace un secteur manquant par un bloc rempli du texte `-=[BAD SECTOR]=-`. La restauration compare l'original et la copie secteur par secteur : « N secteur(s) différent(s) sur 1760 ».

### Cylindre

Les deux pistes situées à la même distance du centre, une sur chaque face. Une disquette 3,5" double densité en compte 80, numérotés de 0, au bord, à 79, vers le centre. Les cylindres intérieurs sont les plus serrés : c'est là que l'écriture est la plus délicate.

**Dans l'application :** `c=0-79` dans le champ « Pistes : », champ « Cylindres : » de l'onglet « Qualité & alignement », fenêtre « Courbe », qui donne une valeur de précompensation par cylindre.

### Tête (face)

Le lecteur a une tête par face, la tête 0 et la tête 1. Une disquette double face est écrite par les deux.

**Dans l'application :** `h=0`, `h=1` ou `h=0-1` dans le champ « Pistes : », case « Écriture lente », qui écrit la tête 0 puis la tête 1, liste « Têtes : » de l'onglet « Qualité & alignement », étape « Écrire la tête 0 puis la tête 1 » de la restauration.

### Tour (révolution)

Un tour complet de la disquette dans le lecteur, soit 200 ms à 300 tr/min. Lire plusieurs tours d'une même piste multiplie les chances de bien la lire, et permet de comparer les tours entre eux.

**Dans l'application :** champ « Tours : » des onglets « Lecture / Dump », 5 par défaut, et « Qualité & alignement », 3 par défaut. Option gw `--revs`. Le contrôle après écriture et la calibration relisent 3 tours, la restauration lit l'original sur 5 tours.

### Densité : DD et HD

Double densité (DD) : 250 kbit/s, une cellule de 2 µs, 880 Ko sur Amiga et 720 Ko sur PC. Haute densité (HD) : 500 kbit/s, une cellule de 1 µs, 1 760 Ko sur Amiga et 1,44 Mo sur PC.

**Dans l'application :** formats `amiga.amigados` (DD) et `amiga.amigados_hd` (HD) de la liste « Format : ». La calibration, le contrôle des pistes et l'onglet « Qualité & alignement » sont conçus pour la double densité : voir [Formats et limites](Formats-et-limites).

### Protection en écriture

Un petit volet qui empêche toute écriture. Disquette 3,5" : fenêtre ouverte, disquette protégée. 5,25" : encoche couverte, disquette protégée. Protégez toujours un original avant de le lire.

**Dans l'application :** « Conseil : protégez-la en écriture avant de commencer. » dans l'onglet « Restauration ». Si vous écrivez sur une disquette protégée, gw s'arrête sur une ligne `Command Failed: ...` qui se termine par `Disk is Write Protected`, et l'application signale une opération incomplète.

### Disquette pressée

Une disquette commerciale dupliquée en usine, par exemple un jeu d'origine.

**Dans l'application :** ce terme n'apparaît pas dans l'interface. La page [Qualité et alignement](Qualité-et-alignement) recommande d'en mesurer une, en bon état, pour évaluer un lecteur ou régler son alignement.

### Disquette sacrifiée

Une disquette sans valeur, vierge ou au contenu inutile, que vous acceptez d'user. La calibration écrit son motif de test plusieurs fois de suite sur les mêmes pistes, et ces écritures répétées fatiguent le support magnétique : mieux vaut les faire subir à une disquette sacrifiée qu'à la disquette sur laquelle vous allez écrire. N'utilisez jamais un original : l'application ne vérifie pas la disquette insérée avant la calibration. Choisissez-la en bon état et du même type que la disquette à écrire : un support fatigué demande davantage de précompensation, et la courbe surestimerait alors le besoin de la disquette à écrire. À ne pas confondre avec la disquette de destination d'une restauration, « Vierge ou à sacrifier », qui reçoit la copie.

**Dans l'application :** fenêtre d'avertissement « Calibration precomp », qui s'ouvre avant chaque calibration. Après un clic sur « Calibrer », elle conseille : « Insérez de préférence une disquette sacrifiée (vierge ou sans valeur), puis validez. » Avant une écriture depuis la « Bibliothèque », elle propose la case « J'ai inséré une disquette sacrifiée : me redemander la disquette à écrire après la calibration » ; pendant une restauration, la case devient « J'ai inséré une disquette sacrifiée : me redemander la disquette de destination après la calibration ». Cochez-la : le compte à rebours s'arrête, et vous avez le temps de remplacer votre disquette par la disquette sacrifiée. Cliquez ensuite sur « Lancer la calibration ». Le journal note par exemple « Calibration sur une disquette sacrifiée : la disquette à écrire sera redemandée avant l'écriture. » À la fin de la calibration, l'application vous redemande votre disquette. Depuis la « Bibliothèque », remettez-la, puis cliquez sur « Écrire l'image ». En restauration, remettez la disquette de destination, puis cliquez sur « Continuer » : elle est de nouveau vérifiée avant l'écriture. Cette demande a elle aussi un compte à rebours de 120 secondes : sans réponse, l'application poursuit avec la disquette insérée, qui peut encore être la disquette sacrifiée.

### Flippy

Une disquette 5,25" utilisée des deux côtés dans un lecteur simple face, en la retournant. La face B défile alors à l'envers : gw doit inverser le flux pour la lire ou l'écrire.

**Dans l'application :** case « Flippy (--reverse) » des « Options avancées » de l'onglet « Écriture », case « Face B flippy (--reverse) » de l'onglet « Lecture / Dump ». La case de l'onglet « Écriture » vaut aussi pour les relectures de la calibration, du contrôle et de la restauration.

## Le signal et le codage

### Flux

Ce que le lecteur capte réellement : la suite des durées qui séparent deux inversions magnétiques. Le Greaseweazle mesure ces durées, puis gw les décode en octets. Un fichier de flux conserve tout, y compris ce qu'un décodage perdrait.

**Dans l'application :** case « Flux brut (--raw) » de l'onglet « Lecture / Dump », fichiers `.scp`, choix « Copie exacte du flux (disquette protégée ou format inconnu) » de la restauration. Le contrôle après écriture et l'onglet « Qualité & alignement » relisent les pistes en flux.

### Cellule

L'unité de temps du codage : chaque inversion magnétique tombe sur une frontière de cellule. Elle dure 2 µs en double densité et 1 µs en haute densité. gw écrit un ADF avec une cellule de 1 973,5 ns.

**Dans l'application :** colonne « Cell ns » de l'onglet « Qualité & alignement ». Pour un IPF ou un HFE, le texte gris à droite du bouton « ÉCRIRE LA DISQUETTE » donne la cellule mesurée, sous la forme « cellule ... ns, ... bits/piste ».

### MFM

Le codage des disquettes Amiga, PC et Atari ST. Entre deux inversions, il y a toujours 2, 3 ou 4 cellules. Les analyses de l'application sont conçues pour le MFM double densité.

**Dans l'application :** colonne « Erreurs » de l'onglet « Qualité & alignement » : elle compte les intervalles qui ne valent ni 2, 3 ou 4 cellules, ni un marqueur de 5 cellules.

### GCR

Un autre codage, utilisé par le Commodore 1541 du C64, l'Apple II et le Mac. Sa cellule est plus longue et varie selon la zone de la disquette : de 3,25 à 4 µs sur un 1541. L'application ne sait pas l'analyser.

**Dans l'application :** formats `commodore.1541` et `mac.800` de la liste « Format : ». Avec une image ou un format GCR, le journal annonce par exemple « Contrôle de toutes les pistes non applicable (format GCR commodore.1541) : l'analyse de flux est calibrée pour le MFM double densité. Écriture sans contrôle. »

### Long track

Une piste qui contient plus de cellules que la normale. Pour tenir en un tour, chaque cellule est plus courte, environ 1,89 µs au lieu de 2 µs. Certains formats propriétaires l'utilisent. L'application lui réserve une famille de précompensation distincte, choisie quand la cellule de l'image est sous 1 950 ns.

**Dans l'application :** choix « Long track 1,89 us » de « Profil précomp. : », et mention « LONG TRACK » dans le texte du profil Auto.

## Les fichiers images

### Image secteur, image à bits, image flux

Trois façons d'enregistrer une disquette. Une image secteur (ADF, IMG, ST) ne conserve que les données décodées, secteur par secteur : compacte et adaptée à un émulateur, elle ne garde en revanche aucune trace des protections. Une image flux (SCP, RAW) conserve le signal tel que le lecteur l'a lu, protections comprises ; entre les deux, une image à bits (IPF, HFE) décrit chaque piste bit par bit.

**Dans l'application :** dans l'onglet « Lecture / Dump », le bouton « ... » de « Sortie : » propose « Flux SCP (préservation) », « ADF (AmigaDOS) », « Kryoflux stream » et « HFE ». Le champ vide affiche « Fichier à créer : .scp pour archiver, .adf pour un émulateur ».

### ADF

L'image secteur des disquettes Amiga. Un ADF double densité fait 901 120 octets : 80 cylindres × 2 têtes × 11 secteurs × 512 octets. Un ADF haute densité en fait le double, 1 802 240 octets, avec 22 secteurs par piste.

**Dans l'application :** un ADF haute densité est reconnu à sa taille, et le format choisi automatiquement est alors `amiga.amigados_hd`, sinon `amiga.amigados`. Dans la « Bibliothèque », le cadre de droite affiche « Taille : 880 Ko » pour un ADF double densité.

### IMG, IMA et ST

Des images secteur « brutes » : les secteurs bout à bout, sans en-tête. IMG et IMA viennent du PC, ST de l'Atari ST. Le fichier n'indique pas sa géométrie, donc gw exige le format ; c'est aussi le cas d'un DSK sans signature Amstrad CPC.

**Dans l'application :** sans format choisi, « Écriture rapide » et « Écriture lente » ouvrent la fenêtre « Format requis ». Choisissez alors le format dans « Format : » de l'onglet « Écriture », `ibm.720` ou `atarist.720` par exemple, puis relancez l'écriture.

### IPF

Le format de préservation de la Software Preservation Society, très répandu pour les jeux Amiga d'origine : il décrit chaque piste, protections comprises. gw peut l'écrire sur une disquette, mais pas en créer. Il a besoin pour cela de la bibliothèque SPS, `CAPSImg_x64.dll` ou `CAPSImg.dll`, sinon il répond `Could not find SPS/CAPS library`.

**Dans l'application :** laissez « Format : » sur `(auto)` pour un IPF. Le profil Auto lit dans l'IPF le nombre de bits par piste pour choisir la famille standard ou long track.

### HFE

Le format de l'émulateur de lecteur HxC : chaque piste est stockée bit par bit, avec un débit déclaré dans l'en-tête. L'application lit sa table des pistes, ou ce débit pour un HFE v3, pour déterminer sa densité.

**Dans l'application :** laissez « Format : » sur `(auto)`. La calibration génère elle-même un HFE de test, `precomp-pattern.hfe`, dans `%TEMP%\GreaseweazleGUI\`.

### SCP

Le format de flux de la SuperCard Pro : plusieurs tours de chaque piste, tels que le lecteur les a lus. C'est le format recommandé pour archiver une disquette, protégée ou non. Écrit tel quel, sans format, un SCP ne reçoit ni précompensation ni vérification de gw.

**Dans l'application :** « Sortie : » en `.scp` dans l'onglet « Lecture / Dump », fichier `<nom> - original.scp` d'une restauration en copie exacte du flux. En fin d'écriture d'un SCP, gw affiche `No tracks verified (Reason: Verify unavailable)`.

### RAW (KryoFlux)

Le format de flux de la carte KryoFlux : un fichier par piste. gw exige un nom de la forme `nom00.0.raw`, puis crée `nom00.0.raw`, `nom00.1.raw`, `nom01.0.raw`, etc.

**Dans l'application :** type « Kryoflux stream » du bouton « ... » de « Sortie : », dans l'onglet « Lecture / Dump ». Comme pour un SCP, si vous lisez un `.raw` avec un format, cochez « Flux brut (--raw) » : sans cette case, gw enregistre un flux reconstitué à partir des secteurs décodés, et le journal vous en avertit.

### Format (`--format`)

Le nom que gw donne à un format de disquette : `amiga.amigados`, `ibm.720`, `atarist.720`... Il indique à gw combien de secteurs attendre sur chaque piste et comment les coder. `(auto)` ne transmet aucun format : c'est le choix approprié pour un IPF, un SCP ou un HFE, qui décrivent déjà leurs pistes.

**Dans l'application :** liste « Format : » des onglets « Écriture », « Lecture / Dump », « Conversion », « Comparaison » et « Restauration ». Dans l'onglet « Écriture », vous pouvez aussi saisir un nom de format.

### Diskdefs

Un fichier texte, en `.cfg`, qui décrit des formats de disquette pour gw. gw intègre les siens : vous n'en avez besoin que pour un format qu'il ne connaît pas.

**Dans l'application :** champ « Diskdefs : » des « Options avancées » de l'onglet « Écriture » et de l'onglet « Lecture / Dump », avec le texte gris « vide = formats intégrés à gw ». Option gw `--diskdefs`.

## L'écriture

### Pré-effacement

Effacer chaque piste juste avant de l'écrire, pour qu'il ne reste rien de l'ancien contenu. C'est recommandé sur une disquette déjà utilisée.

**Dans l'application :** case « Pré-effacer chaque piste » de l'onglet « Écriture », option `--pre-erase`. Le journal affiche alors `T0.0: Erasing Track` avant chaque piste. « Écriture rapide », « Écriture lente » et la restauration la cochent.

### Effacer les pistes vides

Une image peut ne pas contenir certaines pistes. Sans cette option, gw les ignore et l'ancien contenu y reste ; avec elle, il les efface.

**Dans l'application :** case « Effacer les pistes vides », option `--erase-empty`. Les boutons de la « Bibliothèque » la décochent quand le nombre de faces de l'image est inconnu (IMG, ST, IMD, D64, SCP...), pour ne pas effacer la face 1 d'une image simple face.

### Vérification gw

Après chaque piste écrite, gw la relit et vérifie qu'elle est correcte. En cas d'échec, il la réécrit, jusqu'au nombre d'essais choisi. Pour un flux écrit tel quel, cette vérification n'existe pas.

**Dans l'application :** une réécriture apparaît dans le journal sous la forme `T12.1: Writing Track (Verify Failure: Retry #1)`, et une écriture réussie se termine par `All tracks verified`. La case « Sans vérification », option `--no-verify`, la supprime : c'est déconseillé.

### Essais (retries)

Le nombre de nouvelles tentatives. À l'écriture, ce sont les réécritures d'une piste dont la vérification échoue. À la lecture avec un format, ce sont les relectures d'une piste à laquelle il manque des secteurs.

**Dans l'application :** champ « Essais : » des onglets « Écriture », « Lecture / Dump » et « Comparaison », de 0 à 50, 10 par défaut. Option gw `--retries`. En fin d'écriture, le journal liste les « Pistes ayant nécessité de nouveaux essais ».

### Précompensation

À la lecture, deux inversions magnétiques proches se repoussent légèrement, et le signal arrive décalé. La précompensation les décale par anticipation, dans l'autre sens, au moment d'écrire ; le besoin augmente en général vers les cylindres intérieurs. Elle s'écrit `cylindre=nanosecondes` : `0=70:40=100:65=140` donne 70 ns aux cylindres 0 à 39, 100 ns de 40 à 64, puis 140 ns.

**Dans l'application :** case « Précompensation (--precomp) : » et son champ, dans l'onglet « Écriture ». Voir [Précompensation et calibration](Précompensation-et-calibration).

### Décalage de pic

Le nom technique de ce déplacement à la lecture (« peak shift ») : un intervalle court encadré par deux longs est lu trop long, un intervalle de 3 cellules encadré par deux courts est lu trop court. La calibration le mesure : positif, la précompensation est insuffisante ; négatif, elle est excessive ; nul, elle est idéale.

**Dans l'application :** lignes « décalage résiduel moyen » du journal de la calibration, et fenêtre « Courbe ».

### Profil Auto

Le réglage qui choisit automatiquement la précompensation d'après l'image. Il mesure la cellule d'un IPF, d'un HFE ou d'un SCP, puis applique le profil de la famille standard (2 µs) ou long track (cellule sous 1 950 ns). Une image secteur (ADF, IMG, ST...) reçoit d'office le profil standard.

**Dans l'application :** choix « Auto (selon image) » de « Profil précomp. : ». Le texte gris à droite du bouton « ÉCRIRE LA DISQUETTE » explique le choix, par exemple « Auto : image secteur (.adf) -> standard 2 us (0=70:40=100:65=140) ».

### Calibration

La mesure, sur votre lecteur, de la précompensation qui lui convient. L'application écrit un motif de test, le relit et calcule une valeur par cylindre ; elle recommence sur les mêmes pistes à chaque passe, ce qui fatigue le support : utilisez de préférence une disquette sacrifiée (voir cette entrée). Le test standard, un cylindre sur dix, prend quelques minutes ; le test fin, tous les cylindres, un quart d'heure environ. Une calibration est enregistrée et resservira : une restauration ne la refait jamais. Elle ne vaut toutefois que pour la version de Greaseweazle Studio qui l'a produite : après une mise à jour, elle est abandonnée, et la première écriture qui en a besoin la refait.

**Dans l'application :** ligne « Calibration précomp : » de l'onglet « Écriture », avec les boutons « Calibrer » et « Effacer les calibrations ». Chaque calibration commence par la fenêtre d'avertissement « Calibration precomp », avec les boutons « Lancer la calibration » (touche Entrée) et « Annuler » (touche Échap ou croix de la fenêtre), qui n'écrit rien. Sa ligne orange « Sans réponse, la calibration démarre automatiquement dans 120 s. » décompte les secondes : à zéro, la calibration démarre avec la disquette insérée, comme si vous aviez cliqué sur « Lancer la calibration ». La liste propose aussi « Test rapide : niveau par disquette » (voir « Calibration rapide »). « Écriture rapide » et « Écriture lente » lancent la calibration automatiquement quand elle manque ; la restauration, seulement s'il n'en existe aucune pour ce type de disquette, car elle conserve une calibration existante, même mesurée sur un autre lecteur (étape « Calibrer le lecteur si nécessaire »). Après une mise à jour, le journal annonce l'abandon des anciennes calibrations : « Calibrations d'une version précédente de Greaseweazle Studio (…) ignorées : courbes et profils calibrés remis aux valeurs d'origine. Le lecteur sera recalibré à la prochaine écriture qui en a besoin. » Voir [Précompensation et calibration](Précompensation-et-calibration).

### Motif de test

Ce que la calibration écrit à la place de l'image : des données pseudo-aléatoires codées en MFM, à la densité de l'image. Toutes ses pistes présentent la même variété de motifs, ce qui rend la mesure indépendante du contenu de l'image.

**Dans l'application :** fenêtre d'avertissement « Calibration precomp », qui précise par exemple, en test standard : « ATTENTION : la calibration écrit le motif de test sur les mêmes pistes à chaque passe (5 passes prévues, jusqu'à 8 si la courbe demande un encadrement ou des mesures complémentaires (30 cylindres au plus)). Ces écritures répétées sollicitent le support magnétique et peuvent le fatiguer. » Ligne « Motif de test : HFE de données pseudo-aléatoires généré, ... » du journal. Le fichier s'appelle `precomp-pattern.hfe`.

### Courbe

Le résultat d'une calibration : une valeur de précompensation pour chaque cylindre, tracée avec les mesures qui l'ont produite. Elle est en général croissante vers le centre ; quand le besoin du lecteur redescend, elle devient « monotone par segments » (voir « Changement de sens »). En écriture lente, il y a une courbe par tête.

**Dans l'application :** bouton « Courbe » de l'onglet « Écriture », pour le type de l'image choisie, et carte « Courbe de calibration » de l'onglet « Accueil », pour la dernière calibration. « NON CONVERGÉE » en rouge dans le titre signale un résultat peu fiable : refaites un test fin ou essayez une autre disquette. À la fin d'une calibration au résultat douteux, la fenêtre de décision affiche la courbe sous « La calibration ne donne pas un bon résultat : » et vous laisse la conserver ou l'abandonner, sans compte à rebours. Une restauration ne refait pas une courbe non convergée déjà enregistrée : elle l'utilise telle quelle et le signale par un « ! » orange devant l'étape « Calibrer le lecteur si nécessaire ». Pour refaire la courbe, cliquez sur « Calibrer » dans l'onglet « Écriture », « Écriture lente » cochée, avant la restauration.

### Changement de sens

Un endroit où le besoin de précompensation cesse de croître et redescend, avant éventuellement de remonter. La règle générale veut que le besoin augmente vers le centre, mais certains lecteurs font exception. La courbe devient alors « monotone par segments » : une montée, une descente, puis une remontée, soit deux changements de sens au plus. Un changement de sens n'est retenu que si la baisse est nette et s'appuie sur des mesures encadrées ; sinon, la courbe reste croissante. En test standard, une chute du besoin entre deux cylindres testés déclenche d'abord des mesures complémentaires sur les cylindres intermédiaires.

**Dans l'application :** fenêtre « Courbe » : trait vertical en pointillés et légende « changement de sens », type de courbe « monotone par segments ». Journal : « Le besoin redescend à partir de c… : courbe monotone par segments. La même signature sur une autre disquette désigne le lecteur, sinon le support. », ou « Changement de sens du besoin entre c… et c… : … » si le besoin remonte ensuite. Les mesures complémentaires sont annoncées par « Calibration : anomalie de la courbe (…) : mesures complémentaires des cylindres …, en deux passes, pour distinguer une marche, une rampe ou un point isolé. » Voir l'exemple 4 de [Précompensation et calibration](Précompensation-et-calibration).

### Point isolé

Un cylindre dont la mesure s'écarte nettement de ses voisins, alors que les voisins de part et d'autre s'accordent entre eux. C'est probablement un défaut ponctuel de la disquette de calibration, pas un besoin du lecteur : la courbe ne le suit pas, et il ne compte pas pour la convergence. Seules des mesures denses, en test fin ou après des mesures complémentaires, permettent de le reconnaître. Au plus 10 % des points, et 4, sont écartés.

**Dans l'application :** fenêtre « Courbe » : croix et légende « isolée », origine « isolée » dans le tableau. Journal : « Point(s) isolé(s) écarté(s) de la courbe : c… : écart avec les cylindres voisins, défaut ponctuel probable de la disquette de calibration, non suivi. », et mention « (isolée) » après son résidu sur la ligne « Résidu après vérification ».

### Plafond de précompensation

La plus forte valeur que la calibration retient : 300 ns. Une estimation hors de 0 à 300 ns est ramenée dans cette plage et dite « plafonnée ». Quand un cylindre reste sous-compensé alors que la courbe y vaut déjà 300 ns, le besoin dépasse ce que la calibration peut appliquer : une nouvelle calibration n'y changera rien, et ce cylindre n'est pas compté comme non convergé.

**Dans l'application :** carré creux et légende « plafonnée » dans la fenêtre « Courbe ». Journal : « Plafond de 300 ns atteint aux cylindres … : le besoin dépasse la précompensation maximale, la courbe reste au plafond et une nouvelle calibration n'y changera rien. Si une disquette en bon état sature aussi, c'est le lecteur ; sinon, c'est le support, probablement fatigué. » ; « Limite de précompensation atteinte (0 ou 300 ns) : voir le journal. » à la fin de la ligne de calibration de l'onglet « Écriture ». Si la calibration précédente du même lecteur n'atteignait pas le plafond, le journal ajoute « Plafond atteint alors que la calibration précédente du même lecteur ne l'atteignait pas : support de calibration probablement fatigué (sinon têtes à nettoyer, ou autre lecteur sous la même lettre). » ; sur une disquette sacrifiée, « Calibration faite sur une disquette sacrifiée qui atteint le plafond : si elle est fatiguée, la courbe surestime le besoin de la disquette à écrire. Préférez une disquette sacrifiée en bon état. » Le cas inverse, une courbe déjà à 0 ns qui reste trop forte, est signalé par « Précompensation nulle encore excessive aux cylindres … : la courbe reste à 0 ns et une nouvelle calibration n'y changera rien. La même mesure sur une autre disquette désigne le lecteur, sinon le support. »

### Calibration rapide

Une mesure courte, faite sur la disquette qui va recevoir l'image : elle reprend la courbe de la dernière calibration complète du lecteur, la référence de forme, et ne mesure que son niveau. Elle écrit le motif de test au plus 3 fois par piste, sur 4 à 9 cylindres par tête. Le profil obtenu ne vaut que pour cette disquette. Elle repose sur une observation faite sur un seul lecteur : la forme de la courbe tient au lecteur, son niveau au support.

**Dans l'application :** choix « Test rapide : niveau par disquette » de la liste « Calibration précomp : » de l'onglet « Écriture ». Il agit sur « Écriture rapide » et « Écriture lente » de la Bibliothèque, sur « Calibrer » et sur une restauration lancée avec ce choix. Journal : « === Calibration rapide : lecteur …, image … (…) === », puis « Calibration rapide terminée en … : … passe(s), … écritures de piste sur … cylindres (2 faces), aucune ailleurs. » Voir [Précompensation et calibration](Précompensation-et-calibration).

### Référence de forme

La calibration complète, en test standard ou de préférence en test fin, dont la calibration rapide reprend la courbe telle quelle. C'est la dernière calibration complète du lecteur pour la famille de l'image, commune ou par tête selon l'écriture. Une nouvelle calibration complète devient la nouvelle référence.

**Dans l'application :** journal « Référence de forme : calibration complète (…) du …, lecteur … ; cylindres de niveau : …. » au début d'une calibration rapide ; « Nouvelle référence de forme (…) : les niveaux mesurés avec la précédente sont abandonnés. » après une calibration complète. Sans référence utilisable : « Calibration rapide impossible : … ».

### Niveau (calibration rapide)

Le décalage uniforme, en nanosecondes, que la calibration rapide ajoute à toute la courbe de la référence pour une disquette donnée. Positif, la disquette demande plus de précompensation que celle de la référence ; négatif, moins. Il est retenu quand une passe écrite à ce niveau se relit dans la tolérance ; sinon, au bout de 3 passes, ou plus tôt dans certains cas (niveau qui ne change plus d'une passe à l'autre, trop peu de cylindres de niveau mesurés), le niveau estimé est retenu et signalé comme non vérifié.

**Dans l'application :** journal « Niveau retenu : …. » ; ligne de calibration « Calibration rapide terminée en … : niveau …, forme …. » ; fenêtre « Courbe » : courbe décalée en tirets, mesures du niveau en losanges, légende « niveau de la dernière disquette : … ». En restauration, ligne `Niveau` du rapport.

### Écriture rapide et écriture lente

Deux boutons de la « Bibliothèque » qui configurent l'ensemble des réglages et écrivent l'image choisie. « Écriture rapide » écrit les deux têtes ensemble, sans contrôle complet. « Écriture lente » écrit toute la tête 0, puis toute la tête 1, chacune avec sa propre précompensation, puis contrôle toutes les pistes.

**Dans l'application :** boutons « Écriture rapide » et « Écriture lente » de l'onglet « Bibliothèque », case « Écriture lente » de l'onglet « Écriture ». Voir [Écriture lente](Écriture-lente).

### Champ Pistes (`--tracks`)

Il limite une opération à certaines pistes : `c=` choisit les cylindres, `h=` les têtes. `c=0-79:h=0-1` désigne tout le disque, `c=24` le seul cylindre 24, `c=0:h=0` la seule piste 0 de la face 0. Vide, il vise toutes les pistes du format.

**Dans l'application :** champ « Pistes : » des « Options avancées » de l'onglet « Écriture », et des onglets « Lecture / Dump » et « Conversion ».

## Le contrôle et la qualité

### Contrôle après écriture

Après l'écriture, l'application relit en flux toutes les pistes écrites, évalue chaque piste, puis réécrit uniquement les pistes faibles. Elle recommence au plus autant de fois que le nombre de « Passes de réécriture », 3 par défaut.

**Dans l'application :** case « Contrôler toutes les pistes » et champ « Passes de réécriture : » de l'onglet « Écriture ». Le résultat s'affiche dans l'onglet « Qualité & alignement », par exemple « CONTRÔLE APRÈS ÉCRITURE : 160/160 pistes saines ». Voir [Contrôle après écriture](Contrôle-après-écriture).

### Piste faible

Une piste que le contrôle juge À SURVEILLER, CRITIQUE, illisible, ou qui manque à la relecture : elle est réécrite. Une zone instable relue sur la copie d'une source qui n'en contient pas rend aussi la piste faible. À ne pas confondre avec les « bits faibles » d'une protection, volontairement instables (voir « Bits faibles et zone instable »).

**Dans l'application :** journal du contrôle, par exemple « Réécriture des pistes faibles, passe 1/3 : ... » suivi de la liste des pistes.

### État d'une piste

Le verdict sur une piste : SAIN, À SURVEILLER ou CRITIQUE, d'après ses erreurs, ses trous, sa stabilité et son jitter. Une zone instable rend la piste au moins À SURVEILLER dans la mesure de l'onglet « Qualité & alignement » ; au contrôle après écriture, elle est jugée d'après la source. ILLISIBLE signifie que le flux est inexploitable, ABSENTE que la piste n'a pas été relue, NON JUGÉE que la zone instable d'une piste saine par ailleurs ne peut pas être jugée (voir « Non jugée »).

**Dans l'application :** colonne « État » de l'onglet « Qualité & alignement ». La mention « (zone instable) » après l'état signale une zone qui change d'un tour à l'autre : bits faibles d'une protection ou défaut du support (voir « Bits faibles et zone instable »). Les seuils sont détaillés dans [Qualité et alignement](Qualité-et-alignement).

### Jitter

L'irrégularité du signal : l'écart type de la durée des intervalles de 2 cellules, en nanosecondes. Plus il est bas, meilleur est le signal. Avec le réglage standard, une piste SAINE a un jitter inférieur à 120 ns ; ce seuil se règle (voir « Réglage du jitter »).

**Dans l'application :** colonne « Jitter ns » de l'onglet « Qualité & alignement ». Ses couleurs suivent les seuils en vigueur, rappelés par l'infobulle du tableau.

### Réglage du jitter

Les deux seuils de jitter qui fixent l'état d'une piste : SAIN sous le premier, À SURVEILLER sous le second, CRITIQUE au-delà. Une piste n'est SAINE que si ses erreurs, ses trous et sa stabilité sont bons aussi. Un réglage plus strict fait réécrire davantage de pistes par le contrôle après écriture, donc davantage d'écritures sur la disquette. Il s'applique à l'onglet « Qualité & alignement », au contrôle après écriture et au contrôle de la copie restaurée. Le jugement de la disquette d'origine en restauration et le garde-fou du contrôle (plus de la moitié des pistes faibles : aucune réécriture) gardent les seuils standard, 120 et 250 ns.

**Dans l'application :** carte « Régler le jitter » de l'onglet « Accueil » (« Choisir le jitter maximal d'une piste saine : plus il est strict, plus l'écriture lente réécrit de pistes. »). La fenêtre « Réglage du jitter » propose les préréglages « Standard (120 / 250 ns) », « Strict (90 / 180 ns) » et « Très strict (70 / 140 ns) », ou « Personnalisé » avec les champs « SAIN si le jitter est inférieur à : » et « À SURVEILLER s'il est inférieur à : ». Le second seuil doit dépasser le premier d'au moins 10 ns. Le réglage est refusé pendant une opération, et vaut pour les prochaines mesures. Le journal le confirme, par exemple « Réglage du jitter : SAIN sous 90 ns, À SURVEILLER sous 180 ns, CRITIQUE au-delà (prochaines mesures). »

### Erreurs, trous et stabilité

Les autres mesures d'une piste. Les erreurs sont les intervalles qui ne correspondent à aucune durée MFM valide, en moyenne par tour ; les trous, les silences de 20 µs ou plus sans aucune inversion. La stabilité est l'écart entre le plus grand et le plus petit nombre d'inversions des tours lus.

**Dans l'application :** colonnes « Erreurs », « Trous » et « Stab » de l'onglet « Qualité & alignement ».

### Asymétrie et score

L'asymétrie mesure l'écart des intervalles de 3 et 4 cellules à leur durée théorique. Elle n'a pas de signe et dépend du contenu de la piste et du lecteur qui relit : elle n'a aucun effet sur l'état de la piste, et ne déclenche ni réécriture ni recalibration. Le score résume jitter, asymétrie, erreurs, trous et stabilité : plus il est bas, meilleure est la lecture. Il dépend du contenu de la disquette et ne se compare que sur une même disquette.

**Dans l'application :** colonnes « Asym. » et « Score », barres de score par cylindre et bandeau « Qualité de lecture » de l'onglet « Qualité & alignement ». L'infobulle du tableau précise : « Asymétrie : <0,02 / <0,05 / <0,10 (couleur et score seulement, sans effet sur l'état). » Pourquoi une asymétrie moyenne ne justifie pas de recalibrer : voir « Asymétrie et précompensation » dans [Précompensation et calibration](Précompensation-et-calibration).

## Les protections

### Protection contre la copie

Des pistes volontairement hors norme, comme des secteurs non standard, des long tracks ou des bits faibles qui se lisent différemment à chaque passage. Elles empêchent une copie secteur par secteur de fonctionner. Pour les conserver, il faut copier le flux (SCP) ou partir d'une image IPF. À l'écriture, les bits faibles ne sont pas traités de la même façon : gw les reproduit depuis un IPF, un HFE v3 ou un EDSK, mais les fige depuis un flux (voir l'entrée suivante).

**Dans l'application :** choix « Copie exacte du flux (disquette protégée ou format inconnu) » de l'onglet « Restauration ». Dans l'onglet « Comparaison », une piste dont tous les secteurs diffèrent est « probablement illisible ou non-AmigaDOS (protection) ». Les pistes à bits faibles sont repérées dans les lectures en flux : voir l'entrée suivante.

### Bits faibles et zone instable

Certaines protections contre la copie reposent sur des bits faibles : une zone de la piste, écrite volontairement de façon ambiguë, se relit différemment à chaque tour. Une zone instable peut aussi venir d'un défaut localisé du support, rayure ou usure. Pour la repérer, l'application compare les tours d'une piste double densité lue en flux, par blocs de 32 intervalles : un bloc est instable s'il manque dans au moins deux autres tours. Une suite d'au moins trois blocs instables, sur au plus le quart de la piste, forme une zone instable : bits faibles d'une protection, ou défaut du support.

Ce que gw écrit dépend de l'image. D'un flux (SCP ou KryoFlux), gw n'écrit que le premier tour : les bits faibles y sont figés, la copie ne reproduit pas la protection, et la piste est dite non reproductible. D'un IPF, d'un HFE v3 ou d'un EDSK, qui décrivent leurs zones faibles, gw écrit chaque zone faible comme une zone sans flux, avec une transition toutes les 32 cellules, que le lecteur relit différemment à chaque tour : la protection est reproduite volontairement.

**Dans l'application :** onglet « Qualité & alignement » : une piste à zone instable est au moins À SURVEILLER, avec la mention « (zone instable) » après l'état, et le bandeau « Zone instable d'un tour à l'autre (protection contre la copie ou défaut du support) : … ». Quand au moins trois cylindres consécutifs d'une même face sont touchés, il se poursuit par « ; cylindres voisins … : défaut du support probable » : une protection tient en général sur une piste isolée, une rayure ou une usure touche des pistes voisines. Avant d'écrire une image SCP qui en contient, une fenêtre « Protection contre la copie » demande confirmation, « Non » par défaut. Au contrôle après écriture, une zone instable relue sur la copie est jugée d'après la source : quand la source n'en contient pas (ADF, IMG, ST, HFE v1 ou v2, piste stable d'une image SCP analysée), c'est un défaut de la copie, et la piste est réécrite (« Zone instable sur la copie, défaut probable du support (la source n'en contient pas) : … ») ; une piste instable dans l'image SCP n'est ni réécrite ni comptée parmi les pistes saines ; quand la source peut en contenir sans que l'application puisse le vérifier, la piste est non jugée (voir l'entrée suivante). En restauration en flux, l'avertissement apparaît dans l'attente, le journal et le rapport (ligne « Instables »), et le verdict porte la mention « (avec réserve : protection non reproductible) ».

### Non jugée

Un état propre au contrôle après écriture : la piste est saine d'après ses mesures, mais elle se relit avec une zone instable que l'application ne peut pas attribuer, car la source écrite peut contenir des zones faibles sans qu'elle puisse le vérifier. C'est le cas d'un IPF, d'un HFE v3, d'un EDSK, d'un flux .raw, .kf, .a2r ou .ctr, d'une image SCP non analysable (un seul tour par piste, analyse en échec), et des pistes que la source porte avec une courte zone instable ou dont la stabilité n'a pas pu être mesurée. Une piste non jugée n'est ni réécrite ni comptée parmi les pistes saines. Si elle dépasse en plus un seuil (erreurs, trous, stabilité, jitter), elle est faible et réécrite comme les autres.

**Dans l'application :** « NON JUGÉE (zone instable) » dans la colonne « État » de l'onglet « Qualité & alignement », sur fond vert-jaune ; partie « Zone instable non jugée (la source peut contenir une protection) : … » du bandeau orange ; journal « Contrôle : zone instable sur … piste(s) non jugée(s) (…) : la source peut en contenir (protection) sans que l'application puisse le vérifier. Ni réécrites ni comptées comme saines. » ; fin du verdict « …, … piste(s) à zone instable non jugée(s) : … ». Voir « Zones instables sur la copie » dans [Contrôle après écriture](Contrôle-après-écriture).

## Les options de lecteur avancées

Ces options ne servent qu'avec un matériel particulier. Elles se trouvent dans les « Options avancées » de l'onglet « Écriture ».

### Densel

Force le signal de choix de densité, sur la broche 2 de l'interface du lecteur : H pour un niveau haut, L pour un niveau bas. Seuls certains lecteurs l'exploitent ; « (non) » laisse le lecteur décider.

**Dans l'application :** liste « Densel : » des onglets « Écriture » et « Lecture / Dump », option `--densel=H` ou `--densel=L`. Celle de l'onglet « Écriture » vaut aussi pour les relectures de la calibration, du contrôle et de la restauration.

### Fake index

Le lecteur envoie une impulsion d'index à chaque tour : c'est le repère du début de piste. Pour un lecteur sans capteur d'index, gw peut la simuler à partir d'une vitesse, par exemple `300rpm` ou `200ms`.

**Dans l'application :** champ « Fake index : », avec le texte gris « vide = lecteur normal », option `--fake-index`. Il vaut aussi pour les relectures, et gw refuse de le combiner avec `--hard-sectors`.

### Secteurs durs

D'anciennes disquettes dont chaque secteur est marqué par un trou physique. gw compte ces trous et l'annonce sur une ligne `Drive reports N hard sectors`.

**Dans l'application :** case « Secteurs durs (--hard-sectors) ». Lorsqu'elle est cochée, elle désactive la calibration et le contrôle des pistes, et la restauration refuse de démarrer.

### TG43

Un signal que certains lecteurs 8 pouces attendent sur la broche 2, pour savoir que la tête a dépassé la piste 43. gw le bascule selon le cylindre : à partir du cylindre 43 en écriture, du cylindre 60 en lecture.

**Dans l'application :** case « TG43 lecteur 8 pouces (--gen-tg43) ». Comme « Secteurs durs », elle désactive la calibration et le contrôle, et la restauration refuse de démarrer. gw refuse de la combiner avec `--densel`.

## La restauration

### Restauration

Copier une disquette d'origine sur une disquette vierge, avec les règles les plus strictes : lecture vérifiée, écriture lente avec la calibration existante du lecteur (une calibration par tête, en test fin, n'est faite que s'il n'en existe aucune pour ce type de disquette), contrôle de toutes les pistes, puis comparaison avec l'original. L'assistant enchaîne huit étapes, de « Lire la disquette d'origine » à « Comparer la copie à l'original », en passant par « Calibrer le lecteur si nécessaire ».

**Dans l'application :** onglet « Restauration » et bouton « RESTAURER LA DISQUETTE ». Voir [Restaurer une disquette](Restaurer-une-disquette).

### Sonde

Avant d'écrire, la restauration relit la disquette de destination pour s'assurer que ce n'est pas l'original. Avec un format, elle ne relit que le cylindre 0. Si tous les secteurs qu'elle parvient à relire sont identiques à ceux de l'original, il s'agit probablement de l'original resté dans le lecteur : l'écriture est refusée. En copie exacte du flux, il n'y a pas de secteurs à comparer : la sonde relit la piste de l'empreinte de l'original (voir « Empreinte d'une piste »). Si l'original n'a fourni aucune empreinte exploitable et qu'un seul lecteur sert à la lecture et à l'écriture, l'application vous demande à la place de confirmer que vous avez bien changé de disquette. Après une calibration sur une disquette sacrifiée, la sonde est refaite quand vous remettez la disquette de destination et cliquez sur « Continuer », ou au bout de 120 secondes sans réponse ; la disquette sacrifiée, elle, n'est jamais sondée avant la calibration.

**Dans l'application :** étape « Vérifier la disquette de destination ». Quand la sonde reconnaît l'original, le bouton « Écraser quand même » apparaît dans l'encadré jaune : cliquez dessus uniquement si la disquette insérée est réellement une copie à remplacer, en mode secteur, ou, en copie de flux, pour rafraîchir l'original. Une confirmation est alors demandée. En copie de flux, une ancienne copie à remplacer entièrement doit d'abord être effacée : « Annuler », puis bouton « EFFACER » de l'onglet « Outils » (case « Mode expert »), puis nouvelle restauration.

### Empreinte d'une piste

Le moyen de reconnaître l'original en copie exacte du flux. Après la lecture, l'application choisit une piste stable de l'original et y prélève huit blocs de 64 intervalles, riches et uniques sur la piste. Avant d'écrire, elle relit cette piste sur la disquette insérée et y cherche ces blocs : si elle en retrouve au moins les trois quarts, la disquette porte les mêmes données que l'original, et l'écriture est refusée. « Écraser quand même » permet alors de rafraîchir l'original, mais ne réécrit jamais les cylindres qui portent une piste non reproductible ou déjà critique sur l'original : ils sont conservés tels quels.

**Dans l'application :** journal de la restauration : « Restauration : empreinte de l'original prise sur la piste … (… blocs de référence) : la disquette de destination y sera comparée. », puis « Restauration : empreinte de la piste … retrouvée … fois sur … sur la disquette insérée. ». Sans piste exploitable : « Restauration : aucune piste de l'original ne permet une empreinte fiable : la disquette de destination ne pourra pas être comparée à l'original. » Le rapport liste les cylindres conservés sur la ligne « Préservés ».
