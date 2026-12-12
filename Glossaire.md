# Glossaire

Les termes de la disquette et de Greaseweazle Studio, en quelques phrases, regroupés par thème. Chaque entrée dit où le terme apparaît dans l'application et renvoie à la page qui l'explique en détail.

Pour démarrer, consultez plutôt [Premiers pas](Premiers-pas). Pour savoir quelles fonctions acceptent quels formats, voir [Formats et limites](Formats-et-limites).

## L'interface

### Rail et rubriques

Depuis la 12.12, le rail est la colonne de gauche de la fenêtre. Il mène à cinq rubriques : « Accueil », « Bibliothèque », « Disquettes », « Lecteurs » et « Paramètres ». En bas, « Journal » affiche ou masque le journal ; pendant une opération, l'entrée « En cours… » ramène à sa page. Il remplace la rangée d'onglets des versions précédentes. Voir [Se repérer dans la fenêtre](Premiers-pas#se-repérer-dans-la-fenêtre).

### Page, onglet et bande de titre

Une page est ce qu'affiche la fenêtre à droite du rail. Chaque rubrique a sa page d'entrée et parfois d'autres pages, par exemple « Lecture / Dump » dans la rubrique « Disquettes ». La bande de titre, au-dessus de la page, donne son titre et, hors page d'entrée, le lien qui ramène à celle-ci, par exemple « ‹ Disquettes ». L'application et ce wiki gardent le nom d'« onglet » pour deux pages : l'onglet « Écriture », où se règle chaque option d'écriture, et l'onglet « Qualité & alignement », où se mesure une disquette. Voir [Où sont passés les onglets ?](Premiers-pas#où-sont-passés-les-onglets-).

### Page « Écrire »

La page ouverte par « Écrire sur disquette » dans la Bibliothèque, depuis la 12.12 : les lecteurs et la disquette, la façon d'écrire (« Rapide », « Soignée » ou « Sur mesure »), « Ce qui va se passer », puis le suivi de l'écriture étape par étape et l'[écran de fin](#écran-de-fin). Voir [La page « Écrire »](Écriture#la-page--écrire-).

### Écran de fin

L'écran qui termine une écriture lancée de la page « Écrire » : « Écriture réussie », « à vérifier » ou « à refaire », les pistes saines, la qualité de lecture, les pistes réécrites, la durée et la carte des pistes, puis un conseil et les boutons de la suite. Voir [L'écran de fin](Écriture#lécran-de-fin).

### Page « Paramètres »

La page qui réunit, depuis la 12.12, les réglages durables par thème, chacun avec sa description, un lien « modifié » quand il diffère de sa valeur par défaut, et une recherche. Un réglage changé ici l'est aussi dans son onglet, et l'inverse. Voir [Paramètres](Autres-onglets#paramètres).

## Le matériel

### Greaseweazle et gw.exe

Le Greaseweazle est une carte USB, créée par Keir Fraser, qui relie un lecteur de disquette à un PC. `gw.exe` est son programme en ligne de commande : c'est lui qui lit et écrit, et Greaseweazle Studio prépare et lance ses commandes. En haut à droite, la pastille du bandeau affiche « gw.exe prêt » ou « gw.exe introuvable » ; chaque commande apparaît au journal précédée de `>>>`. La carte « Tester le Greaseweazle » de l'Accueil, comme le bouton du même nom de la page « Lecteurs », lance `gw info`, puis dit quelles connexions répondent.

### Lecteur A, B, 0 à 3

Le choix qui indique à gw quel lecteur utiliser et comment il est câblé. A et B désignent un lecteur sur une nappe de PC avec twist (fils croisés), 0 à 3 un lecteur sur une nappe droite, cas typique d'un lecteur Amiga. Depuis la 12.11, on parle de connexion : un lecteur nommé a la sienne. Liste « Lecteur qui écrit les disquettes : » de la page « Lecteurs » ; l'application ne reconnaît pas le lecteur branché, et ne le cherche plus au démarrage : choisissez-le. Chaque lecteur a ses propres courbes de calibration. Voir [Premiers pas](Premiers-pas) et [Courbes par lecteur](Précompensation-et-calibration#courbes-par-lecteur).

### Lecteur nommé (lecteur enregistré)

Un lecteur de disquette auquel vous avez donné un nom et une connexion dans la page ou la fenêtre « Lecteurs », depuis la 12.11. Ses calibrations, son lecteur cible et ses facteurs mesurés sont rangés sous son nom : plusieurs lecteurs peuvent ainsi partager une connexion, chacun avec ses courbes. Les calibrations faites sans nom restent sous le lecteur sans nom de leur connexion, par exemple « A (sans nom) ». Choisissez le lecteur branché dans « Lecteur qui écrit les disquettes : » de la page « Lecteurs ». Voir [Lecteurs](Autres-onglets#lecteurs).

### Lecteur qui écrit

Le lecteur qui écrit la disquette. Il se choisit dans « Lecteur qui écrit les disquettes : » de la page « Lecteurs », ou dans « Lecteur qui écrit : » de la page « Écrire », la même liste ; la pastille du bandeau l'affiche (« Écrit : … »). L'onglet « Écriture » le rappelle en haut à droite du cadre « 2. Disquette et lecteur » (« Lecteur qui écrit : … »), et la ligne « Ce qui va se passer » commence par lui. À distinguer du [lecteur cible](#lecteur-cible), qui relira la disquette.

### Capteur de piste 0

Le détecteur qui signale au lecteur que sa tête est au bord de la disquette, sur le cylindre 0. Le Greaseweazle ramène la tête jusqu'à lui au premier déplacement après une mise sous tension, puis compte les pas à partir de ce cran : mal placé, il fait lire et écrire toutes les pistes un ou plusieurs cylindres à côté. Un capteur qui ne se déclenche pas fait répondre gw par `Track 0 not found`. L'[assistant d'alignement](#assistant-dalignement) aide à le régler.

### Assistant d'alignement

La page de la rubrique « Lecteurs », depuis la 12.14, qui aide à régler un lecteur démonté : contrôle du [capteur de piste 0](#capteur-de-piste-0) et de sa répétabilité, rappel sur l'alignement des têtes, puis contrôle final des cylindres lus par les deux têtes, du bord au centre. Elle lit le numéro de cylindre inscrit dans les en-têtes de secteurs d'une disquette de référence au format standard, AmigaDOS ou PC, et n'écrit jamais. Bouton « Assistant d'alignement… » de la page « Lecteurs ». Voir [Assistant d'alignement](Assistant-d'alignement).

### Port COM

Le port série sous lequel Windows présente le Greaseweazle (COM3, COM5…). Laissez vide le champ « Port COM : » du cadre « Greaseweazle », dans la page « Lecteurs » (texte gris « auto ») : gw trouve la carte seul. Ne le remplissez que si la détection échoue.

### Watchdog (délai de sécurité)

Le délai d'inactivité au bout duquel le firmware du Greaseweazle désélectionne les lecteurs et arrête leur moteur : 10 000 ms, soit 10 s, par défaut. Champ « Watchdog (ms) : » de la page « Délais ». Quand vous arrêtez un nettoyage des têtes, le moteur peut tourner jusqu'à la fin de ce délai : voir [Nettoyer les têtes](Nettoyer-les-têtes).

## La disquette

### Piste

Un anneau de données sur une face de la disquette. gw la note `T<cylindre>.<tête>` (`T0.0` : cylindre 0, tête 0) ; la colonne « Piste » de l'onglet « Qualité & alignement » l'écrit `0.0`, `40.1`…

### Secteur

Un bloc de données d'une piste, de 512 octets sur Amiga, Atari ST et PC, avec un numéro et une somme de contrôle qui permettent à gw de savoir s'il a été bien lu. Une piste Amiga double densité en contient 11, une piste PC 720 Ko 9, une piste PC 1,44 Mo 18. Dans une image secteur, gw remplace un secteur illisible par un bloc rempli de `-=[BAD SECTOR]=-`.

### Cylindre

Les deux pistes situées à la même distance du centre, une par face. Une disquette 3,5" double densité en compte 80, de 0 au bord à 79 vers le centre, où l'écriture est la plus délicate. La fenêtre « Courbe » donne une valeur de précompensation par cylindre.

### Tête (face)

Le lecteur a une tête par face : la tête 0 et la tête 1. La case « Écriture lente » écrit toute la tête 0, puis toute la tête 1.

### Tour (révolution)

Un tour complet de la disquette dans le lecteur, 200 ms à 300 tr/min. Lire plusieurs tours d'une piste augmente les chances de la lire et permet de comparer les tours entre eux. Champ « Tours : », option gw `--revs` ; le contrôle après écriture et la calibration relisent 3 tours, la restauration lit l'original sur 5 tours.

### Index

L'impulsion que le lecteur envoie une fois par tour, à peu près au même point de la rotation. Sur certains lecteurs, elle se décale de quelques transitions d'un tour à l'autre. gw s'en sert pour découper une lecture en tours. Un lecteur sans capteur d'index demande un index simulé : voir [Fake index](#fake-index).

### Densité : DD et HD

Double densité (DD) : 250 kbit/s, cellule de 2 µs, 880 Ko sur Amiga, 720 Ko sur PC. Haute densité (HD) : 500 kbit/s, cellule de 1 µs, 1 760 Ko sur Amiga, 1,44 Mo sur PC. La calibration mesure la double densité et, à 300 tr/min, la haute densité MFM : voir [Calibration haute densité](#calibration-haute-densité). Le contrôle des pistes et l'onglet « Qualité & alignement » restent conçus pour la double densité : voir [Formats et limites](Formats-et-limites).

### Trou de densité

Le second trou carré d'une disquette 3,5" haute densité, dans le coin opposé au volet de protection en écriture. Il signale au lecteur une disquette haute densité ; une disquette double densité n'en a pas. Ne le bouchez pas. Une [calibration haute densité](#calibration-haute-densité) demande une disquette haute densité, avec ce trou, dans un lecteur haute densité.

### Protection en écriture

Le volet qui empêche toute écriture : fenêtre ouverte sur une 3,5", encoche couverte sur une 5,25". Protégez toujours un original avant de le lire. Sur une disquette protégée, gw s'arrête sur une ligne qui se termine par `Disk is Write Protected`.

### Disquette pressée

Une disquette commerciale dupliquée en usine, par exemple un jeu d'origine. Une disquette pressée en bon état sert à évaluer un lecteur ou à régler son alignement : voir [Qualité et alignement](Qualité-et-alignement).

### Disquette sacrifiée

Une disquette sans valeur, vierge ou au contenu inutile, que vous acceptez d'user : la calibration y écrit son motif de test plusieurs fois sur les mêmes pistes. N'utilisez jamais un original : l'application ne le reconnaît pas. Elle ne contrôle que la surface de la disquette, à la première passe, après y avoir écrit le motif ([contrôle de surface](#contrôle-de-surface)). Choisissez-la en bon état et du même type que la disquette à écrire, haute densité pour une calibration haute densité : une disquette usée, ou d'un autre type, ferait surestimer le besoin de précompensation, sans que l'application distingue les deux causes. Ne la confondez pas avec la disquette de destination d'une restauration, qui reçoit la copie. Avant une écriture depuis la « Bibliothèque », la fenêtre « Calibration precomp » propose la case « J'ai inséré une disquette sacrifiée : me redemander la disquette à écrire après la calibration ». Pour la calibration complète de référence du « Test rapide », choisissez-la de la marque de vos disquettes habituelles. Voir [Précompensation et calibration](Précompensation-et-calibration).

### Disquette de nettoyage

Une disquette à tissu, vendue pour nettoyer les têtes du lecteur : pendant que le lecteur tourne, la tête frotte sa saleté contre le tissu. Selon son kit, elle s'emploie sèche ou humidifiée de quelques gouttes d'alcool isopropylique. Elle s'use à chaque nettoyage : comptez ses utilisations sur son étiquette. Ne la confondez pas avec une [disquette sacrifiée](#disquette-sacrifiée) : aucune vraie disquette, même sans valeur, ne sert au nettoyage, car elle risquerait d'être rayée. Carte « Nettoyer les têtes du lecteur » de l'Accueil. Voir [Nettoyer les têtes](Nettoyer-les-têtes).

### Flippy

Une disquette 5,25" utilisée des deux côtés dans un lecteur simple face, en la retournant : la face B défile à l'envers, et gw doit inverser le flux. Case « Face B flippy (--reverse) » de l'onglet « Écriture » et de la page « Lecture / Dump ». Celle de l'onglet « Écriture » vaut aussi pour les relectures de la calibration, du contrôle, de la restauration et de la comparaison.

## Le signal et le codage

### Flux

Ce que le lecteur capte réellement : la suite des durées entre deux inversions magnétiques. Un fichier de flux conserve tout, y compris ce qu'un décodage perdrait, comme une protection. Fichiers `.scp`, case « Flux brut (--raw) », choix « Copie exacte du flux (disquette protégée ou format inconnu) » de la restauration.

### Cellule

L'unité de temps du codage : chaque inversion magnétique tombe sur une frontière de cellule. Elle dure 2 µs en double densité, 1 µs en haute densité, et gw écrit un ADF avec une cellule de 1 973,5 ns. Colonne « Cell ns » de l'onglet « Qualité & alignement ».

### MFM

Le codage des disquettes Amiga, PC et Atari ST : entre deux inversions, il y a toujours 2, 3 ou 4 cellules. Les analyses de l'application sont conçues pour le MFM double densité ; la calibration mesure aussi le MFM haute densité à 300 tr/min.

### FM

Le codage des disquettes simple densité, antérieur au MFM, qui loge deux fois moins de données sur une piste. Quelques formats de gw l'utilisent, comme `thomson.1s160` ou `occ1.sd`. D'autres ne l'emploient que sur leur piste 0, comme `tsc.flex.dsdd` ou `olivetti.m20`. Un format FM n'est pas calibrable, et une image FM est écrite sans précompensation, qui ne vaut que pour le MFM. Le contrôle de toutes les pistes n'est proposé ni pour une image ou un format FM, ni pour un format dont la piste 0 est en FM, car ses critères sont ceux du MFM. Groupe « FM (simple densité) » de la carte « Calibrer le lecteur ».

### GCR

Un autre codage, utilisé par le Commodore 1541, l'Apple II et le Mac, à cellule plus longue et variable selon la zone (3,25 à 4 µs sur un 1541). L'application ne sait pas l'analyser : elle écrit une image GCR sans calibration, sans précompensation ni contrôle des pistes (voir [Formats et limites](Formats-et-limites#codage-de-limage)).

### Long track

Une piste qui contient plus de cellules que la normale, donc des cellules plus courtes, environ 1,89 µs au lieu de 2 µs. Certains formats propriétaires l'utilisent. L'application lui réserve une famille de précompensation distincte, choisie quand la cellule de l'image est sous 1 950 ns (« Long track 1,89 us » dans « Profil précomp. : »).

## Les fichiers images

### Image secteur, image à bits, image flux

Trois façons d'enregistrer une disquette. Une image secteur (ADF, IMG, ST) ne garde que les données décodées : compacte et adaptée à un émulateur, elle perd les protections. Une image à bits (IPF, HFE) décrit chaque piste bit par bit, et une image flux (SCP, RAW) conserve le signal tel que le lecteur l'a lu.

### ADF

L'image secteur des disquettes Amiga. Un ADF double densité fait 901 120 octets (80 cylindres × 2 têtes × 11 secteurs × 512 octets), un ADF haute densité 1 802 240 octets. L'application reconnaît sa densité à sa taille et choisit `amiga.amigados` ou `amiga.amigados_hd`.

### IMG, IMA et ST

Des images secteur brutes, les secteurs bout à bout sans en-tête : IMG et IMA viennent du PC, ST de l'Atari ST. Comme le fichier n'indique pas sa géométrie, gw exige le format, et l'application ouvre sinon la fenêtre « Format requis ». C'est aussi le cas d'un DSK sans signature Amstrad CPC.

### IPF

Le format de préservation de la Software Preservation Society, courant pour les jeux Amiga d'origine : il décrit chaque piste, protections comprises. gw sait l'écrire, pas en créer, et il a besoin de la bibliothèque `CAPSImg_x64.dll` ou `CAPSImg.dll` (sinon `Could not find SPS/CAPS library`). Laissez « Format : » sur `(auto)`. Son bloc INFO, en tête du fichier, dit s'il s'agit d'une publication SPS (numéro et révision) ou d'un IPF utilisateur ; la Bibliothèque l'affiche. Voir [SPS](#sps).

### HFE

Le format de l'émulateur de lecteur HxC : chaque piste est stockée bit par bit, avec un débit déclaré dans l'en-tête. L'application en déduit la densité. La calibration génère elle-même un HFE de test, `precomp-pattern.hfe`.

### SCP

Le format de flux de la SuperCard Pro : plusieurs tours de chaque piste, tels que le lecteur les a lus. C'est le format conseillé pour archiver une disquette, protégée ou non. Écrit tel quel, sans format, un SCP ne reçoit ni précompensation ni vérification gw : la ligne `No tracks verified (Reason: Verify unavailable)` est alors normale.

### RAW (KryoFlux)

Le format de flux de la carte KryoFlux, un fichier par piste. gw exige un nom de la forme `nom00.0.raw`. Type « Kryoflux stream » du bouton « ... » de « Sortie : », dans la page « Lecture / Dump ».

### Format (`--format`)

Le nom que gw donne à un format de disquette (`amiga.amigados`, `ibm.720`, `atarist.720`…) : il dit combien de secteurs attendre par piste et comment les coder. `(auto)` ne transmet aucun format, ce qui convient à un IPF, un SCP ou un HFE. Liste « Format : » de plusieurs onglets.

### Diskdefs

Un fichier texte `.cfg` qui décrit des formats de disquette pour gw. Vous n'en avez besoin que pour un format que gw ne connaît pas. Champ « Diskdefs : », vide par défaut (« vide = formats intégrés à gw »).

## L'écriture

### Effacer avant d'écrire

La case de l'onglet « Écriture », cochée par défaut, qui efface les pistes avant de les écrire, pour qu'il ne reste rien de l'ancien contenu. Elle s'appelait « Pré-effacer chaque piste » avant la version 12.8.2. Sur une disquette double densité, elle commande un [effacement haute fréquence](#effacement-haute-fréquence) des pistes à écrire, puis gw écrit l'image sans pré-effacement. Sur une disquette haute densité, et dans quelques cas où l'effacement haute fréquence n'est pas possible, elle commande le [pré-effacement](#pré-effacement). Voir [L'effacement avant l'écriture](Écriture#leffacement-avant-lécriture).

### Effacement haute fréquence

L'effacement d'une piste par un signal de haute fréquence (`gw erase --hfreq`), au lieu d'un effacement en continu. Avant une écriture double densité, le lecteur qui va écrire efface ainsi exactement les pistes qu'elle recevra. Relue sur un lecteur double densité, la disquette garde plus de [marge de lecture](#marge-de-lecture) qu'avec le [pré-effacement](#pré-effacement). En double densité, les calibrations et les réécritures du contrôle effacent aussi de cette façon, comme le bouton « EFFACER » de la page « Outils ». Voir [L'effacement avant l'écriture](Écriture#leffacement-avant-lécriture).

### Pré-effacement

Effacer chaque piste en continu juste avant de l'écrire, option `--pre-erase` de gw. Sur une disquette double densité, ce pré-effacement fait perdre de la marge de lecture : l'application ne l'emploie plus qu'en haute densité et dans les cas que l'[effacement haute fréquence](#effacement-haute-fréquence) ne couvre pas. Un effacement en continu juste avant l'écriture, avec un aimant par exemple, fait perdre la même marge. Un tel effacement préalable est inutile : l'écriture efface elle-même la disquette.

### Effacer les pistes vides

Effacer les pistes absentes de l'image, qui garderaient sinon leur ancien contenu. gw les efface en continu. Case « Effacer les pistes vides », option `--erase-empty`. Les boutons de la « Bibliothèque » la décochent quand le nombre de faces de l'image est inconnu, pour ne pas effacer la face 1 d'une image simple face.

### Vérification gw

gw relit chaque piste juste après l'avoir écrite et la réécrit si elle est incorrecte, jusqu'au nombre d'essais choisi. Une écriture réussie se termine par `All tracks verified`. La case « Sans vérification » la supprime, ce qui est déconseillé. Depuis la 12.12, l'écriture lente avec contrôle d'une image ADF, ou d'une image IPF sans protection, s'en passe : la [vérification du contenu](#vérification-du-contenu) la remplace.

### Vérification du contenu

Depuis la 12.12, la comparaison, au contrôle après écriture, de chaque piste relue avec le flux que gw tire de l'image. Pour une image ADF, et pour les pistes ordinaires d'une image IPF, elle décide : une piste différente est réécrite, puis déclarée illisible si elle diffère encore après la dernière passe. Ailleurs, c'est une ligne du journal « à l'essai ». La ligne « Ce qui va se passer » l'annonce par « contenu vérifié par l'application ». Voir [Vérification du contenu](Contrôle-après-écriture#vérification-du-contenu).

### Essais (retries)

Le nombre de nouvelles tentatives : réécritures d'une piste mal vérifiée à l'écriture, relectures d'une piste incomplète à la lecture. Champ « Essais : », de 0 à 50, 10 par défaut, option `--retries`.

### Précompensation

À la lecture, deux inversions magnétiques proches se repoussent, et le signal arrive décalé. La précompensation les décale d'avance dans l'autre sens, à l'écriture ; le besoin croît en général vers le centre. Elle s'écrit `cylindre=nanosecondes` : `0=70:40=100:65=140` donne 70 ns aux cylindres 0 à 39, 100 ns de 40 à 64, puis 140 ns. Voir [Précompensation et calibration](Précompensation-et-calibration).

### Décalage de pic

Le nom technique de ce déplacement (« peak shift »), que la calibration mesure. Positif, la précompensation est insuffisante ; négatif, elle est excessive ; nul, elle est juste. Détails dans [Calibration : détails techniques](Calibration-détails-techniques).

### Profil Auto

Le réglage qui choisit la précompensation d'après l'image : profil de la famille standard (2 µs) ou long track (cellule sous 1 950 ns). Il mesure la cellule d'un IPF, d'un HFE ou d'un SCP ; une image secteur reçoit le profil standard. Depuis la 12.14, une piste d'une image IPF qui n'a pas la longueur des autres reçoit la précompensation de sa propre longueur : voir [Précompensation selon la longueur de piste](#précompensation-selon-la-longueur-de-piste). Une image haute densité, ou choisie avec un format haute densité, ne reçoit jamais une courbe double densité : celle-ci peut atteindre 400 ns, voire 470 ns si la borne a été relevée, bien trop pour une cellule de 1 µs. Calibrable, elle reçoit la courbe de la famille « Haute densité 1 us », par tête en écriture lente si ces courbes sont à jour, et sans courbe le profil d'origine `0=70:40=100:65=140`. Non calibrable, elle reçoit le profil d'origine de sa famille double densité. Choix « Auto (selon image) » de « Profil précomp. : ».

### Famille de calibration

Le groupe d'images qui partagent les mêmes courbes de précompensation : « Standard 2 us », les images double densité ordinaires, « Long track 1,89 us », celles dont la cellule est sous 1 950 ns, et « Haute densité 1 us », les images haute densité calibrables, en MFM à 300 tr/min ([calibration haute densité](#calibration-haute-densité)). Pour chaque lecteur, chaque famille peut avoir une courbe commune aux deux têtes et, pour l'écriture lente, une courbe par tête. Depuis la 12.10, ces courbes sont propres au lecteur qui les a mesurées : recalibrer un lecteur, même sur un autre nombre de cylindres, remplace ses courbes, pas celles des autres lecteurs. Colonne « Calibration (famille) » de la carte « Calibrer le lecteur ».

### Précompensation selon la longueur de piste

Depuis la 12.14, pour une image IPF double densité écrite avec le [profil Auto](#profil-auto), une piste qui n'a pas la longueur des autres pistes de l'image reçoit la précompensation de sa propre longueur : une part de l'écart entre les courbes des familles standard et long track, selon l'écart de la piste à la longueur médiane des pistes de l'image. Cas courants : le cylindre 0, de longueur standard, d'une image à longues pistes, ou la longue piste d'une protection dans une image standard. Une piste dont l'écart vaut moins d'un quart de celui qui sépare les deux familles garde la valeur de l'image, et une image dont toutes les pistes sont un peu plus longues ou plus courtes que la normale n'est pas touchée. Il faut les courbes des deux familles ; sinon, le journal dit pourquoi rien n'est adapté. Ces pistes ne comptent ni dans la [mesure sur l'image](#mesure-sur-limage), ni dans le [recalage de la courbe croisée](#recalage-de-la-courbe-croisée). Case « Adapter la précompensation à la longueur de chaque piste (images IPF) » de la page « Paramètres », cochée par défaut. Voir [Écrire une image](Écriture).

### Calibration

La mesure, sur votre lecteur, de la précompensation qui lui convient : l'application écrit un motif de test, le relit et calcule une valeur par cylindre. Elle réécrit les mêmes pistes à chaque passe, ce qui fatigue le support : utilisez de préférence une disquette sacrifiée. Le test standard, un cylindre sur dix, prend quelques minutes ; le test fin, tous les cylindres, environ 25 minutes en double densité, préchauffage non compris. En double densité, chaque passe efface d'abord en [haute fréquence](#effacement-haute-fréquence) les pistes qu'elle écrit. La calibration est enregistrée et resservira ; une restauration ne la refait jamais. La [mesure sur l'image](#mesure-sur-limage) ne la modifie pas : elle n'en ajuste que le niveau, par le [facteur](#facteur-de-précompensation) de chaque tête. Elle commence par l'avertissement « Calibration precomp », qui attend votre réponse ; seule exception, en [écriture sans surveillance](#écriture-sans-surveillance), celui de la disquette à écrire se valide seul au bout de 120 s. Une calibration complète commence ensuite par un [préchauffage](#préchauffage) du lecteur, et sa première passe contrôle la disquette et la vitesse du lecteur ([contrôle de surface](#contrôle-de-surface)). Sur l'Accueil, une zone remplace le titre pendant toute calibration et en montre la progression. Carte « Calibrer le lecteur » de l'Accueil, boutons « Calibrer » et « Effacer les calibrations » de l'onglet « Écriture ». Voir [Précompensation et calibration](Précompensation-et-calibration).

### Calibration haute densité

La calibration des disquettes haute densité MFM à 1 µs par cellule et 300 tr/min : Amiga HD (`amiga.amigados_hd`), PC 1,44 Mo (`ibm.1440`), formats à 1,6 Mo et 1,68 Mo, entre autres. Sa famille, « Haute densité 1 us », a sa courbe commune et ses courbes par tête, distinctes de celles de la double densité, et son propre [calcul de calibration](#calcul-de-calibration). Elle se lance seulement depuis la carte « Calibrer le lecteur » ou le bouton « Calibrer », en calibration complète. L'écriture d'une image haute densité ne calibre jamais automatiquement, et la calibration rapide n'existe pas encore en haute densité. Il faut une disquette haute densité sacrifiée, avec son [trou de densité](#trou-de-densité), et un lecteur haute densité. Ses réglages sont provisoires : ils seront ajustés d'après les premières mesures sur matériel réel. La haute densité à 360 tr/min, la très haute densité (ED), le FM, le GCR et les codages propres ne se calibrent pas. Voir [Calibrer en haute densité](Précompensation-et-calibration#calibrer-en-haute-densité).

### Contrôle de surface

Le contrôle de la disquette de calibration sur la relecture de la première passe d'une calibration complète, où le motif de test est écrit sans précompensation puis relu sur 3 tours. Il repère les trous de signal, les intervalles hors classe, les lectures qui changent d'un tour à l'autre et les pistes illisibles ([Erreurs, trous et stabilité](#erreurs-trous-et-stabilité)). Il mesure aussi la durée d'un tour, donc la vitesse du lecteur, et la densité relue : c'est le contrôle de vitesse et de densité. Le journal en donne toujours le bilan par face. Une disquette très défectueuse, ou un lecteur qui ne tourne pas à la vitesse du type de disquette, ouvre la fenêtre « Contrôle de surface ». Sans compte à rebours, elle propose selon le cas « Changer de disquette », « Continuer » et « Arrêter » ; la fermer équivaut à « Arrêter ». Une disquette douteuse sans défaut grossier donne une réserve « support : … » de la fenêtre de décision ; quelques pistes défectueuses sont seulement notées au journal. Le contrôle ne voit que les pertes de signal et les écarts de vitesse ou de densité : une zone qui enregistre autrement, sans perdre de signal, ne se voit qu'en comparant deux disquettes ([calibration B](#calibration-b)). En test standard, seuls les cylindres de test sont contrôlés. La [calibration rapide](#calibration-rapide) fait le même contrôle sur sa première passe, limité à ses cylindres mesurés ; avant une écriture lente, un défaut grossier ouvre alors la fenêtre « Disquette à écrire défectueuse » ([mesure de la disquette](#mesure-de-la-disquette)). Voir [Le contrôle de surface de la première passe](Précompensation-et-calibration#le-contrôle-de-surface-de-la-première-passe).

### Préchauffage

Des lectures sans écriture de la disquette insérée, avant une calibration complète ou une écriture lente. Elles amènent le lecteur à sa température de fonctionnement, qui modifie nettement le besoin de précompensation. Il dure 5 minutes au plus par défaut ; cette durée se règle de 0, aucun préchauffage, à 30 minutes dans le fichier de configuration ([Régler la durée du préchauffage](Configuration-et-fichiers#régler-la-durée-du-préchauffage)). Si le lecteur a travaillé dans les 5 dernières minutes, le préchauffage est réduit de la durée de cette activité, et sauté s'il en reste moins d'une minute. Une calibration rapide seule n'en a pas ; avant une écriture lente, il précède la mesure du niveau. Une disquette protégée en écriture n'est signalée qu'après lui, au premier effacement ou à la première écriture. Case « Préchauffer le lecteur avant l'écriture lente … » de l'onglet « Écriture », case « Préchauffer le lecteur avant la calibration complète … » de la carte « Calibrer le lecteur », bouton « Passer le préchauffage » de la barre du bas. Voir [Écriture lente](Écriture-lente#le-préchauffage-du-lecteur) et [Précompensation et calibration](Précompensation-et-calibration#le-préchauffage-du-lecteur).

### Calcul de calibration

La méthode qui produit une courbe : motif de test, mesure du décalage de pic, ajustement et vérification. Chaque courbe enregistre la version du calcul de sa famille : 12.10 actuellement pour la double densité et le long track, 12.7 pour la haute densité. Cette version ne change qu'avec la méthode, et une courbe du calcul actuel est reprise par les versions suivantes. Un réglage futur de la haute densité ne touchera donc pas les courbes double densité. Une courbe faite avant l'enregistrement de ce numéro est identifiée par la version de l'application qui l'a faite : celles de la première 12.3 publiée comptent comme calcul 12.3, celles de la 12.2 comme calcul 12.2. Après une mise à jour qui change le calcul, la fenêtre « Calibrations d'un autre calcul » propose « Recalibrer (conseillé) » ou « Conserver ces courbes ». Voir [Précompensation et calibration](Précompensation-et-calibration).

### Motif de test

Ce que la calibration écrit à la place de l'image : des données pseudo-aléatoires codées en MFM, à la densité de l'image. Toutes ses pistes ont la même variété de motifs, ce qui rend la mesure indépendante du contenu de l'image.

### Courbe

Le résultat d'une calibration : une valeur de précompensation par cylindre, tracée avec les mesures qui l'ont produite. En écriture lente, il y a une courbe par tête. Chaque lecteur a ses propres courbes ; une [courbe croisée](#courbe-croisée) sert aux écritures destinées à un autre lecteur. Bouton « Courbe » de l'onglet « Écriture », ou « Afficher la courbe » de la carte « Calibrer le lecteur » ; « NON CONVERGÉE » en rouge dans le titre signale un résultat peu fiable : refaites un test fin ou essayez une autre disquette. Après une calibration douteuse, la fenêtre de décision affiche la courbe sous « La calibration ne donne pas un bon résultat : ». Elle vous laisse la garder, l'abandonner ou, si une réserve peut venir du support, refaire la calibration sur une autre disquette ([calibration B](#calibration-b)).

### Calibration B

La même calibration complète, refaite sur une autre disquette sacrifiée, pour savoir si un résultat douteux vient du lecteur ou du support. Le bouton « Refaire sur une autre disquette » de la fenêtre de décision la propose quand une réserve peut venir du support : courbe non convergée, plafond atteint, précompensation nulle encore excessive, vérifications contradictoires, disquette douteuse au [contrôle de surface](#contrôle-de-surface). Il n'est proposé ni en restauration, ni après une calibration rapide, ni pour une dérive du lecteur, une courbe éloignée des mesures ou une vitesse du lecteur différente de celle du type de disquette, quand ces réserves sont seules. La première courbe, la courbe A, est mise de côté, et la calibration précédente rétablie. La calibration B se fait avec les mêmes réglages, après la confirmation « Calibration sur une autre disquette », dont la case est obligatoire. Une fenêtre compare ensuite A et B face par face : niveau, forme et zones de désaccord. Vous conservez la courbe B, la courbe A, ou aucune des deux ; fermer la fenêtre conserve B. Les mesures des deux disquettes ne sont jamais mélangées, et la comparaison n'est gardée que dans le journal. Pendant la calibration B, la configuration garde la calibration d'avant A : si vous fermez l'application avant sa fin, la courbe A est perdue. Avant une écriture depuis la Bibliothèque, « Refaire sur une autre disquette » annule l'écriture. Voir [Refaire sur une autre disquette](Précompensation-et-calibration#refaire-sur-une-autre-disquette).

### Courbe conseillée

La courbe que recommande la fenêtre de comparaison des calibrations A et B, quand un critère les départage. Sur une zone de désaccord entre A et B, elle conseille la courbe la plus proche de la calibration précédente du même lecteur, sinon celle dont la disquette n'a pas de défaut au contrôle de surface. Sans zone de désaccord, les critères sont, dans l'ordre : la forme la plus proche de la calibration précédente, une disquette sans défaut au contrôle de surface, moins de réserves liées au support, puis moins de cylindres non convergés. La fenêtre dit pourquoi, par exemple « Courbe B conseillée : elle a moins de réserves liées au support. », et met en avant le bouton de cette courbe. Le critère de la calibration précédente suppose qu'elle a été faite sur une disquette saine. Si rien ne permet d'attribuer la zone de désaccord à l'une des deux disquettes, aucune courbe n'est conseillée, et la fenêtre suggère une troisième calibration, sur une autre disquette. Voir [La courbe conseillée](Précompensation-et-calibration#la-courbe-conseillée).

### Changement de sens

Un cylindre où le besoin de précompensation cesse de croître et redescend, avant parfois de remonter. La courbe devient alors « monotone par segments », avec deux changements de sens au plus. Trait vertical en pointillés dans la fenêtre « Courbe ». Les règles sont dans [Calibration : détails techniques](Calibration-détails-techniques).

### Point isolé

Un cylindre dont la mesure s'écarte nettement de ses voisins, alors que ceux-ci s'accordent : probablement un défaut ponctuel de la disquette de calibration. La courbe ne le suit pas, et il ne compte pas pour la convergence. Croix et légende « isolée » dans la fenêtre « Courbe ».

### Écart local

Un ou quelques cylindres voisins restés hors tolérance à la vérification d'une calibration complète, du même côté de la courbe, mais avec un écart trop faible ou trop court pour se distinguer du bruit de mesure de la disquette. Le journal les liste sous `Écarts locaux non retenus : …` : la courbe n'est pas corrigée, et ils ne comptent pas pour la convergence. Un cylindre vérifié sans voisins vérifiés proches, comme en test standard, reste jugé sur sa seule tolérance. Voir [Calibration : détails techniques](Calibration-détails-techniques#vérification).

### Témoin de dérive

Un cylindre que la première vérification d'une calibration complète n'a pas modifié, et que la seconde réécrit à la même valeur pour le relire avec les cylindres corrigés. Sa précompensation n'ayant pas changé, l'écart entre ses deux mesures révèle la dérive du lecteur, due par exemple à la température ou au contact de la tête. La seconde vérification en prend jusqu'à 10 par courbe, répartis sur les cylindres inchangés. S'ils sont assez nombreux, leur écart médian, la dérive, est retiré du jugement des cylindres corrigés. Ne le confondez pas avec le [témoin du plafond](#témoin-du-plafond) de la calibration rapide. Voir [Dérive du lecteur et cylindres non reproductibles](Précompensation-et-calibration#dérive-du-lecteur-et-cylindres-non-reproductibles), et les règles dans [Calibration : détails techniques](Calibration-détails-techniques#dérive-du-lecteur-entre-deux-vérifications).

### Cylindre non reproductible

En calibration complète, un cylindre dont la mesure ne se reproduit pas d'une vérification à l'autre, une fois la dérive du lecteur retirée. Ce tri n'a lieu que si la dérive a pu être mesurée. Après une correction, sa relecture part à l'inverse du changement prévu, ou va bien au-delà ; un [témoin de dérive](#témoin-de-dérive), lui, s'écarte nettement de la dérive des autres. Seuls un cylindre isolé ou deux cylindres voisins sont classés ainsi ; ils ne comptent pas pour la convergence, et le journal les liste à part. Une correction sans effet, ou plus faible que prévu, ne relève pas de ce cas. Ne le confondez pas avec une [zone non reproductible](#zone-non-reproductible), où les deux vérifications se contredisent, ni avec une [piste non reproductible](#piste-non-reproductible) : en restauration, les « cylindres non reproductibles » sont ceux qui portent une telle piste. Voir [Dérive du lecteur et cylindres non reproductibles](Précompensation-et-calibration#dérive-du-lecteur-et-cylindres-non-reproductibles), et les règles dans [Calibration : détails techniques](Calibration-détails-techniques#cylindres-non-reproductibles).

### Zone non reproductible

En calibration complète, un cylindre, ou une suite de cylindres voisins, où les deux vérifications se contredisent. La courbe y a été corrigée après la première vérification, et la seconde demande de revenir vers l'ancienne valeur, au-delà de sa tolérance. Le besoin se situe donc entre les deux valeurs écrites, sans qu'aucune vérification ne le fixe. La courbe y prend la médiane des passes de mesure et des deux vérifications, dans cet intervalle et sans dépasser les cylindres vérifiés voisins. Ces cylindres ne comptent pas pour la convergence ; une correction sans effet, ou plus faible que prévu, reste en revanche une non-convergence. La fenêtre de décision s'ouvre si les deux vérifications s'écartent de plus de 12 ns de précompensation, ou si la dérive du lecteur n'a pas pu être mesurée. Ligne `Zone non reproductible d'une vérification à l'autre aux cylindres …` du journal, mention « zone non reproductible » dans le tableau de la fenêtre « Courbe ». Voir [Dérive du lecteur et cylindres non reproductibles](Précompensation-et-calibration#dérive-du-lecteur-et-cylindres-non-reproductibles).

### Plafond de précompensation

La plus forte valeur que la calibration retient, appelée aussi borne de précompensation : en réglage « Automatique », 400 ns en standard et 470 ns en long track. Depuis la 12.11, elle se choisit dans les options avancées de l'onglet « Écriture », liste « Borne de précompensation : », de 300 à 470 ns ([Configuration et fichiers](Configuration-et-fichiers#régler-la-borne-de-précompensation)). Les passes de mesure s'arrêtent à 300 ns : au-delà, la valeur d'un cylindre est déduite de ses propres mesures, combinées au besoin avec la tendance de la courbe, puis vérifiée sur la disquette ([Besoin au-delà de 300 ns](Précompensation-et-calibration#besoin-au-delà-de-300-ns)). Un cylindre encore sous-compensé au plafond dépasse ce que la calibration peut appliquer, et une nouvelle calibration n'y changera rien ; il n'est pas compté comme non convergé. En haute densité, la borne vaut la moitié de la borne réglée, 200 ns par défaut, et les passes de mesure s'arrêtent à 150 ns. Chaque courbe garde le plafond en vigueur lors de sa calibration ; une courbe conservée d'un calcul antérieur à la 12.4 garde celui de 300 ns. Seule la courbe d'une disquette, adaptée par la calibration rapide ou obtenue par la [mesure complète de cette disquette](#mesure-complète-de-cette-disquette), peut le dépasser, jusqu'au quart de la cellule de la piste écrite, 500 ns au plus, quand le besoin de cette disquette dépasse 400 ns ([La borne de précompensation](Précompensation-et-calibration#la-borne-de-précompensation)). Une borne réglée sous 400 ns n'est jamais relevée. Les règles sont dans [Borne de précompensation](Calibration-détails-techniques#borne-de-précompensation). Carré creux et légende « plafonnée » dans la fenêtre « Courbe ». Que faire : voir [Quand recalibrer](Précompensation-et-calibration#quand-recalibrer).

### Calibration rapide

Une mesure courte, faite sur la disquette qui va recevoir l'image : elle reprend la courbe de la dernière calibration complète (la référence de forme) et mesure son niveau sur cette disquette. En écriture lente, si la disquette n'a pas la forme de la référence, par exemple une disquette d'une autre marque, elle mesure aussi sa forme et adapte la courbe : c'est la [calibration rapide adaptative](#calibration-rapide-adaptative). Elle écrit le motif au plus 3 fois par piste, sur 4 à 9 cylindres par tête, 2 de plus quand la forme est adaptée. Le profil obtenu ne vaut que pour cette disquette. Elle n'existe pas encore en haute densité. Elle sert aussi à la [mesure de la disquette](#mesure-de-la-disquette) avant l'écriture, avec « rapide, au motif », en restauration, ou quand l'image ne se prête pas à la [mesure sur l'image](#mesure-sur-limage). Choix « Test rapide : niveau et forme par disquette » de « Calibration précomp : », ou « Test rapide (niveau et forme de la disquette insérée) » dans la carte « Calibrer le lecteur ». Sans référence utilisable, l'écriture au test rapide est refusée. Voir [Précompensation et calibration](Précompensation-et-calibration).

### Calibration rapide adaptative

La calibration rapide d'une disquette dont la forme diffère de la référence. Après la première passe, une passe de mesure à une autre précompensation, sur les mêmes cylindres, donne la pente propre et le vrai zéro de chaque cylindre. Une forme est alors ajustée (niveau, échelle, pente), puis vérifiée à la troisième passe, y compris sur deux cylindres de contrôle situés entre le cylindre 60 et la fin de la face, hors de l'ajustement. Une forme douteuse est refusée : la courbe de la référence décalée reste alors appliquée. Après une courbe adaptée, toutes les pistes sont contrôlées après l'écriture. Voir [La calibration rapide](Précompensation-et-calibration#la-calibration-rapide).

### Marque de disquette

Un nom libre, marque, année ou lot, que vous donnez dans l'avertissement de la calibration rapide en écriture lente (« Marque de la disquette insérée : »). Une marque mémorisée sert de point de départ à la calibration rapide adaptative : sa forme et son niveau, enregistrés avec la référence actuelle du lecteur. Après une [mesure complète de cette disquette](#mesure-complète-de-cette-disquette), la marque peut retenir la courbe complète de chaque tête, point de départ des disquettes suivantes de cette marque. « (non précisée) » n'utilise aucune mémoire. Voir [La mémoire par marque de disquette](Précompensation-et-calibration#la-mémoire-par-marque-de-disquette).

### Référence de forme

La dernière calibration complète du lecteur pour la famille de l'image, de préférence en test fin, dont la calibration rapide reprend la courbe : telle quelle, décalée du niveau de la disquette, ou adaptée à sa forme. Une nouvelle calibration complète devient la nouvelle référence ; la configuration est sauvegardée avant, dans un fichier `GreaseweazleGUI.json.ref-….bak`. Une courbe antérieure à la 12.3, même conservée au démarrage, ne peut pas servir de référence : sa pente et sa densité ne sont pas enregistrées.

### Niveau (calibration rapide)

Le décalage uniforme, en nanosecondes, que la calibration rapide ajoute à la courbe de référence pour une disquette donnée ; une forme adaptée y ajoute une échelle et une pente. Positif, la disquette demande plus de précompensation que celle de la référence ; négatif, moins. Il est vérifié par une passe écrite ; à défaut, au bout de 3 passes au plus, le niveau estimé est retenu et signalé comme non vérifié. La fenêtre « Courbe » trace la courbe décalée en tirets.

### Témoin du plafond

Le dernier cylindre d'une référence de forme qui finit au plafond de son calcul : 300 ns pour une courbe conservée d'un calcul antérieur à la 12.4, sinon la borne enregistrée avec la courbe, 400 ns par défaut. La calibration rapide le mesure en plus des cylindres de niveau, pour connaître le besoin réel de cette zone sur la disquette, et y porte la courbe jusqu'à la borne actuelle au plus. S'il ne donne pas de valeur fiable, la zone garde la valeur de la référence, relevée du niveau s'il est positif. Voir [Calibration : détails techniques](Calibration-détails-techniques#cylindres-de-mesure).

### Mesure de la disquette

La mesure faite sur la disquette à écrire avant une écriture lente, quand la case « Mesurer la disquette avant l'écriture lente (…) » de l'onglet « Écriture » est cochée, son réglage par défaut. La liste « Mesure : » la choisit. Par défaut, c'est la [mesure sur l'image](#mesure-sur-limage), qui donne le [facteur](#facteur-de-précompensation) de chaque tête. Avec « rapide, au motif », ou quand l'image ne se prête pas à la mesure sur l'image, c'est la [calibration rapide](#calibration-rapide) : elle mesure le [niveau](#niveau-calibration-rapide) de chaque tête sur la forme de la calibration du lecteur, et contrôle la surface des cylindres mesurés. L'image est ensuite écrite avec ce niveau. Une disquette nettement défectueuse ouvre alors la fenêtre « Disquette à écrire défectueuse », sans compte à rebours. Avec « complète, au motif », c'est la [mesure complète de cette disquette](#mesure-complète-de-cette-disquette). La mesure n'a lieu ni en haute densité, ni quand l'image ne recouvrirait pas les cylindres mesurés ; avec la case, elle n'a lieu qu'en écriture lente. Sans calibration utilisable comme référence, l'image est écrite sans mesure. Avec « Test rapide : niveau et forme par disquette », la case est cochée et verrouillée : la disquette est mesurée avant toute écriture, rapide ou lente, et l'écriture est refusée sans référence utilisable. Voir [La mesure de la disquette avant l'écriture](Écriture-lente#la-mesure-de-la-disquette-avant-lécriture). Une image flux n'est jamais mesurée : gw ne lui applique pas la précompensation.

### Mesure complète de cette disquette

La mesure de la précompensation de la disquette à écrire sur tous ses cylindres, une courbe par tête, comme une calibration complète en test fin, avant une écriture lente : 26 à 31 minutes. L'image est écrite avec cette courbe, et la référence du lecteur n'est pas modifiée. Choix « complète, au motif (26 à 31 min) » de la liste « Mesure : » de l'onglet « Écriture », ou bouton « Mesure complète de cette disquette (environ … min) » de la fenêtre de décision de la calibration rapide. Voir [La mesure complète de cette disquette](Précompensation-et-calibration#la-mesure-complète-de-cette-disquette).

### Mesure sur l'image

La mesure de la disquette faite par défaut avant une écriture lente, depuis la version 12.8.1 : choix « sur l'image à écrire (environ 12 min) » de la liste « Mesure : ». 40 cylindres de l'image, répartis sur le disque, sont écrits trois fois avec le contenu même de l'image, à trois niveaux de la courbe du lecteur, et relus ; une quatrième passe, plus haut, s'ajoute si l'optimum d'une tête approche ou dépasse le plus haut niveau. Ces écritures se font sans la vérification de gw. En double densité, avec la case « Effacer avant d'écrire » cochée, chaque passe efface d'abord ses pistes en [haute fréquence](#effacement-haute-fréquence). Depuis la 12.11, l'application en tire, pour chaque tête, le [facteur](#facteur-de-précompensation) où l'[asymétrie](#asymétrie-et-score) relue s'annule, à défaut celui de la meilleure [marge de lecture](#marge-de-lecture), mémorisé pour le lecteur et la marque de la disquette, puis écrit l'image avec ce facteur. Depuis la 12.14, les pistes qui n'ont pas la longueur des autres pistes de l'image n'y comptent pas. Images double densité MFM seulement, hors restauration et hors « Test rapide ». Voir [La mesure sur l'image à écrire](Précompensation-et-calibration#la-mesure-sur-limage-à-écrire).

### Marge de lecture

De combien les intervalles relus d'une piste restent éloignés des limites où le décodage MFM les confondrait, en nanosecondes. La mesure sur l'image retient la marge fixe : avec une horloge fixe sur le tour, la marge que dépassent 99,9 % des intervalles de la piste. Plus elle est grande, mieux la piste se relit. Elle apparaît dans le journal de la mesure, « précomp écrite -> marge fixe ». Depuis la 12.11, elle ne règle plus le facteur qu'à défaut de l'asymétrie : elle varie peu autour de son meilleur niveau. Voir [Calibration : détails techniques](Calibration-détails-techniques#marge-fixe).

### Facteur de précompensation

Le multiplicateur appliqué, tête par tête, à la courbe du lecteur au moment de l'écriture. Il vient de la [mesure sur l'image](#mesure-sur-limage) qui précède l'écriture, sinon du facteur du lecteur pour la marque de la disquette : la médiane de ses trois dernières mesures sur l'image de cette marque, faites avec le calcul de calibration actuel, 1 tant qu'aucune n'est faite ; le facteur d'une autre marque n'est jamais emprunté. Une écriture pour un [lecteur cible](#lecteur-cible) reçoit ce facteur, puis le [facteur par cylindre](#facteur-par-cylindre) de la calibration croisée. Il va de 0 à 4, et la précompensation écrite reste dans la [borne de précompensation](#plafond-de-précompensation). En écriture rapide, les deux têtes reçoivent la moyenne de leurs facteurs. Le journal le donne à chaque écriture ; des mesures de la marque dispersées de plus de 0,15 sont signalées avant l'écriture. Voir [Le facteur du lecteur](Précompensation-et-calibration#le-facteur-du-lecteur).

### Courbe croisée

La courbe mesurée par une calibration croisée : un lecteur, la source, écrit le motif de test sur une disquette sacrifiée, et un autre lecteur, la cible, le relit ; vous déplacez la disquette de l'un à l'autre à chaque demande de l'application. Elle mesure, cylindre par cylindre, le besoin du lecteur cible à la relecture des écritures de la source : c'est la courbe que la source doit écrire pour lui. Notée par exemple « A → 0 », pour les écritures du lecteur A destinées au lecteur 0, elle est enregistrée sous la clé « A>0 », à part des courbes propres des deux lecteurs, qu'elle ne modifie pas. Elle existe en courbe commune ou par tête, en standard ou en long track, jamais en haute densité. Bouton « Calibrer pour … » de la page « Lecteurs », bouton à icône « Calibrer pour un lecteur cible… » de l'onglet « Écriture », ou « Calibration croisée pour un lecteur cible… » de la carte « Calibrer le lecteur ». Une relecture par le lecteur cible peut la [recaler](#recalage-de-la-courbe-croisée), sans la modifier. Voir [Calibration croisée pour un lecteur cible](Précompensation-et-calibration#calibration-croisée-pour-un-lecteur-cible).

### Facteur par cylindre

Le rapport, cylindre par cylindre, de la [courbe croisée](#courbe-croisée) à la courbe propre du lecteur qui écrit. Depuis la 12.11, une écriture pour un [lecteur cible](#lecteur-cible) mesure la disquette avec le lecteur qui écrit, puis reporte sur la courbe croisée l'écart entre la courbe de la disquette et celle du lecteur. Depuis la 12.12, une seule règle vaut, quel que soit le facteur de la disquette : la courbe écrite est la moyenne d'un report en proportion et d'un report en ns, et le facteur de la disquette est appliqué sans arrondi intermédiaire. Depuis la 12.13, quand la courbe de la disquette est celle du lecteur qui écrit multipliée par un seul facteur au-dessus de 1, la hausse au-dessus de la courbe croisée est reportée pour un tiers selon le cylindre et pour deux tiers au même niveau. La 12.11 reportait l'écart en proportion sous un facteur 1 et en ns au-dessus. Voir [Écrire avec le facteur par cylindre](Précompensation-et-calibration#écrire-avec-le-facteur-par-cylindre).

### Recalage de la courbe croisée

Un décalage en ns, une valeur par tête, appris de relectures par le lecteur cible de disquettes écrites pour lui, et ajouté aux écritures suivantes pour ce lecteur cible ; la courbe croisée elle-même n'est pas modifiée. Il retient les trois quarts de l'écart moyen dès la première écriture relue, puis environ 86 %, 90 %, 92 % et 94 % après deux à cinq. Depuis la 12.12, il vaut pour toutes les disquettes, quel que soit leur facteur, va jusqu'à 32 ns depuis la 12.14 (16 ns en 12.12 et 12.13, 8 ns avant), et une relecture est admise jusqu'à 20 ns d'écart médian (12 ns avant). Quand une tête atteint ce plafond, la fenêtre et le journal conseillent de refaire la calibration croisée. Depuis la 12.14 aussi, la fenêtre n'est pas proposée quand le nouveau recalage différerait de moins de 2 ns de celui en vigueur pour chaque tête : une ligne du journal le dit, et rien n'est enregistré. Seules les écritures dont le facteur a été mesuré sur la disquette elle-même l'apprennent. Fenêtre « Recalage de la courbe croisée » après une mesure dans « Qualité & alignement » ; la page et la fenêtre « Lecteurs » le montrent, et « Annuler le recalage… » le retire. Voir [Recaler la courbe croisée](Précompensation-et-calibration#recaler-la-courbe-croisée-sur-une-relecture-par-le-lecteur-cible).

### Lecteur cible

Le lecteur qui relira une disquette, quand ce n'est pas celui qui l'écrit : par exemple le lecteur d'un Amiga, pour une disquette écrite avec un lecteur de PC. Choisi pour le lecteur qui écrit dans « La disquette sera lue par : » de la page « Écrire », « Les disquettes seront lues par : » de la page « Lecteurs » ou la liste « Lecteur cible : » de l'onglet « Écriture », trois vues d'un même choix rappelé dans la pastille du bandeau (« Lu par : … »), il fait écrire la courbe de la disquette, mesurée par le lecteur qui écrit, reportée sur la [courbe croisée](#courbe-croisée) vers ce lecteur avec le [facteur par cylindre](#facteur-par-cylindre) ; sans courbe propre du lecteur qui écrit, la courbe croisée telle quelle ; sans courbe croisée, l'écriture est refusée. Le contrôle après écriture juge alors l'[asymétrie attendue](#asymétrie-attendue). La restauration suit le même choix. « (même lecteur) », le choix par défaut, écrit avec la propre courbe du lecteur qui écrit. Le juge final d'une écriture pour un lecteur cible reste la relecture par ce lecteur. Voir [Écrire pour un lecteur cible](Écriture#écrire-pour-un-lecteur-cible).

### Écriture rapide et écriture lente

Les deux façons d'écrire que la page « Écrire » appelle, depuis la 12.12, « Rapide » et « Soignée » ; jusqu'à la 12.11, deux boutons de la Bibliothèque. Elles règlent l'onglet « Écriture » et écrivent l'image choisie ; dans l'onglet, la case « Écriture lente » garde son nom. L'écriture rapide écrit les deux têtes ensemble, sans contrôle complet. L'écriture lente commence par un [préchauffage](#préchauffage) du lecteur et, si une calibration par tête existe, par la [mesure de la disquette](#mesure-de-la-disquette). Elle écrit ensuite la tête 0 puis la tête 1, chacune avec sa précompensation, puis contrôle toutes les pistes. Voir [Écriture](Écriture) et [Écriture lente](Écriture-lente).

### Ce qui va se passer

La ligne à droite du bouton « ÉCRIRE LA DISQUETTE », depuis la 12.11 : ce que fera le clic avec l'image et les réglages de l'onglet (lecteur qui écrit, effacement, mesure, facteur de la marque dispersé, têtes, contrôle, vérification, lecteur cible, options avancées modifiées), ou, en orange, pourquoi l'écriture serait refusée. Depuis la 12.12, la page « Écrire » la reprend en une ligne par étape, et coche chaque étape pendant l'écriture. Voir [La ligne « Ce qui va se passer »](Écriture#la-ligne--ce-qui-va-se-passer-) et [Étape 3 : ce qui va se passer](Écriture#étape-3--ce-qui-va-se-passer).

### Options avancées

Le cadre de l'onglet « Écriture » qui regroupe, depuis la 12.11, les options rarement changées : profil et champs de précompensation, vérification, essais, passes de réécriture, préchauffages, options de lecteur, borne de précompensation, correction par zones, « Revenir à une calibration précédente… » et « Effacer les calibrations ». Le lien « Options avancées… » l'affiche, comme la case « Mode expert » de la page « Paramètres ». Une option modifiée s'applique même repliée : le lien les compte. Voir [Les trois étapes de l'onglet](Écriture#les-trois-étapes-de-longlet).

### Écriture sans surveillance

Case de l'onglet « Écriture », à droite de « Durée du préchauffage : », qui vaut pour la prochaine écriture : onglet « Écriture », page « Écrire » ou restauration. L'avertissement de calibration de la disquette à écrire se valide alors seul au bout de 120 s sans réponse, et la fenêtre « Mesure de la disquette » ne s'affiche pas. Sans la case, ces fenêtres attendent votre réponse ; une calibration seule n'est jamais concernée. La case se décoche à la fin de l'écriture et n'est pas enregistrée. Voir [Écriture sans surveillance](Écriture#écriture-sans-surveillance).

### Champ Pistes (`--tracks`)

Il limite une opération à certaines pistes : `c=` choisit les cylindres, `h=` les têtes. `c=0-79:h=0-1` désigne tout le disque, `c=24` le seul cylindre 24 ; vide, il vise toutes les pistes du format. Champ « Pistes : ».

## Le contrôle et la qualité

### Contrôle après écriture

Après l'écriture, l'application relit en flux toutes les pistes, évalue chacune et réécrit seulement les pistes faibles, au plus autant de fois que les « Passes de réécriture : » (3 par défaut). Case « Contrôler toutes les pistes ». Voir [Contrôle après écriture](Contrôle-après-écriture).

### Piste faible

Une piste que le contrôle juge À SURVEILLER, CRITIQUE ou illisible, ou qui manque à la relecture : elle est réécrite. Une zone instable relue sur la copie d'une source qui n'en contient pas rend aussi la piste faible. À ne pas confondre avec les bits faibles d'une protection (voir [Bits faibles et zone instable](#bits-faibles-et-zone-instable)).

### État d'une piste

Le verdict sur une piste : SAIN, À SURVEILLER ou CRITIQUE, d'après ses erreurs, ses trous, sa stabilité et son jitter. ILLISIBLE signifie que le flux est inexploitable, ABSENTE que la piste n'a pas été relue, NON JUGÉE que sa zone instable ne peut pas être attribuée. Depuis la 12.14, la mesure d'une disquette affiche SANS SIGNAL pour une piste sans aucune structure MFM reconnaissable : voir [Piste sans signal](#piste-sans-signal). Colonne « État » de l'onglet « Qualité & alignement » ; seuils dans [Qualité et alignement](Qualité-et-alignement).

### Piste sans signal

Depuis la 12.14, une piste que la mesure de « Qualité & alignement » relit sans aucune structure MFM reconnaissable : beaucoup d'intervalles hors classe, un jitter très élevé et des tours qui ne se ressemblent pas. Le plus souvent, une piste jamais formatée, laissée vide par le fabricant ou absente de l'image écrite, et que le logiciel n'utilise pas ; une piste effacée ou abîmée se lit de la même façon, et seul le logiciel lancé sur sa machine dit si elle lui manque. Elle est affichée « SANS SIGNAL » et n'est pas jugée : elle ne compte ni dans l'état du support, ni dans la pire piste, ni dans le score moyen, et l'état du support la cite à la suite (« … ; 1 piste(s) sans signal, non jugée(s) : 79.1 »). Au-delà de 4 pistes sans signal, ou d'un quart des pistes lues, l'état devient « SUPPORT À SURVEILLER » : une face jamais formatée se lit ainsi, une tête encrassée ou un lecteur en panne aussi. Une disquette dont aucune piste n'est reconnue est dite « AUCUNE PISTE FORMATÉE ». Le contrôle après écriture ne fait pas cette distinction : une piste écrite relue sans signal y reste CRITIQUE et réécrite. Voir [Qualité et alignement](Qualité-et-alignement).

### Jitter

L'irrégularité du signal : l'écart type de la durée des intervalles de 2 cellules, en nanosecondes. Plus il est bas, meilleur est le signal ; avec le réglage standard, une piste SAINE est sous 120 ns. Colonne « Jitter ns ».

### Réglage du jitter

Les deux seuils de jitter qui fixent l'état d'une piste : SAIN sous le premier, À SURVEILLER sous le second, CRITIQUE au-delà. Un réglage plus strict fait réécrire davantage de pistes au contrôle, donc davantage d'écritures sur la disquette. Il vaut pour l'onglet « Qualité & alignement », le contrôle après écriture et le contrôle de la copie restaurée ; le jugement de l'original en restauration et le garde-fou du contrôle (plus de la moitié des pistes faibles : aucune réécriture) gardent les seuils standard. Carte « Régler le jitter » de l'Accueil, préréglages « Standard (120 / 250 ns) », « Strict (90 / 180 ns) », « Très strict (70 / 140 ns) » ou « Personnalisé » ; aussi dans la page « Paramètres », thème « Contrôle et qualité ». Voir [Qualité et alignement](Qualité-et-alignement).

### Erreurs, trous et stabilité

Les autres mesures d'une piste. Les erreurs sont les intervalles qui ne correspondent à aucune durée MFM valide, en moyenne par tour. Elles ne comptent pas le premier intervalle de la lecture, coupé par le début de la capture, ni, en double densité, le [raccord d'écriture](#raccord-décriture), ni les intervalles hors classe qui reviennent à la même position dans tous les tours lus (raccord d'une longue piste, protection à intervalles fixes), jusqu'à 6 par tour : au-delà, ils comptent tous (défaut du support, écriture ratée ou protection comme Copylock). Les trous sont les silences de 20 µs ou plus, comptés partout, sauf, depuis la 12.14, à la mesure d'une disquette dans l'onglet « Qualité & alignement », un trou reconnu comme [raccord d'écriture](#raccord-décriture). La stabilité est l'écart du nombre d'inversions d'un tour à l'autre. En double densité et à partir de 3 tours, l'application compare des tours alignés sur les mêmes données : l'[index](#index) de certains lecteurs, qui se décale un peu d'un tour à l'autre, ne la fausse pas. La calibration et son contrôle de surface comptent tous les intervalles. Colonnes « Erreurs », « Trous » et « Stab ». Voir [Analyse d'une piste](Qualité-et-alignement#analyse-dune-piste).

### Raccord d'écriture

L'endroit où la fin de l'écriture d'une piste rejoint son début. gw écrit une piste d'un passage de l'[index](#index) au suivant : le raccord tombe près de l'index, dans l'espace vide entre le dernier et le premier secteur. Relu, il laisse quelques intervalles hors classe, sans gêner la lecture des secteurs. En double densité, l'onglet « Qualité & alignement » et le contrôle après écriture ne les comptent pas comme erreurs, et le journal donne leur nombre (« … intervalle(s) hors classe du raccord d'écriture … »). Un petit défaut du support groupé au même endroit, comme un raccord, n'est donc pas compté non plus. Sur une longue piste, le raccord tombe là où l'image le place, souvent loin de l'index : depuis la 12.10, les intervalles hors classe qui reviennent à la même position dans tous les tours lus ne sont pas comptés non plus, jusqu'à 6 par tour, et le journal en donne le nombre. Depuis la 12.14, la mesure d'une disquette dans l'onglet « Qualité & alignement » reconnaît aussi un raccord qui laisse un trou : un seul silence de 32 µs au plus par tour, près de l'index, là où la piste ne porte pas de données, retrouvé au même endroit, à 50 µs près, dans au moins deux tours. Ce trou n'est pas compté, et le journal le dit ; le contrôle après écriture, la restauration et la calibration comptent toujours tous les trous. Voir [Analyse d'une piste](Qualité-et-alignement#analyse-dune-piste).

### Asymétrie et score

L'asymétrie mesure l'écart des intervalles de 3 et 4 cellules à leur durée théorique. Depuis la 12.11, elle porte un signe : « + » quand ils sont relus trop longs, comme après une écriture au-dessus de la précompensation qui les centre pour ce lecteur, « - » quand ils sont relus trop courts. Elle n'a aucun effet sur l'état de la piste et ne déclenche ni réécriture ni recalibration (voir [Asymétrie et précompensation](Précompensation-et-calibration#asymétrie-et-précompensation)) ; la mesure sur l'image règle le facteur où elle s'annule. Le score résume toutes les mesures : plus il est bas, meilleure est la lecture, mais il ne se compare que sur une même disquette (voir [Asymétrie](Qualité-et-alignement#asymétrie)). Colonnes « Asym. » et « Score ». Depuis la 12.12, le score qu'affichent la carte et l'écran de fin est celui de la pire piste lisible ; le score moyen, affiché à côté, sert aux comparaisons. Depuis la 12.14, la case « Asym. » d'une piste protégée que le lecteur lit garde sa valeur sans couleur d'anomalie, et une piste presque vide montre « - » : voir [Asymétrie non mesurée](#asymétrie-non-mesurée).

### Asymétrie attendue

L'asymétrie qu'une écriture pour un [lecteur cible](#lecteur-cible) fait attendre quand le lecteur qui l'a écrite la relit : la disquette porte exprès plus, ou moins, de précompensation que ce lecteur n'en demande. Le contrôle après écriture juge l'écart entre l'asymétrie mesurée et l'attendue : « conforme », « proche » ou « éloignée de l'attendu ». Depuis la 12.12, une mesure de « Qualité & alignement » peut aussi être jugée pour le lecteur cible (case « Juger pour le lecteur cible »). Colonnes « Attendue » et « Écart » de « Qualité & alignement ». Voir [Contrôle après écriture](Contrôle-après-écriture#écriture-pour-un-lecteur-cible).

### Asymétrie non mesurée

L'asymétrie d'une piste qui ne porte presque aucun intervalle de 3 ou de 4 cellules, par exemple une piste de remplissage : depuis la 12.14, elle n'est plus mesurée. Calculée sur une poignée d'intervalles, elle faisait parfois de cette piste la pire d'une disquette saine. La case « Asym. » montre « - ». L'asymétrie de la piste ne compte alors ni dans son score, ni dans le résumé de l'asymétrie, ni dans la [correction par zones](#correction-par-zones) ou le [recalage de la courbe croisée](#recalage-de-la-courbe-croisée), et une ligne du journal cite ces pistes. Voir [Qualité et alignement](Qualité-et-alignement).

### Correction par zones

Au contrôle d'une écriture pour un [lecteur cible](#lecteur-cible), la réécriture, avec une précompensation décalée, des pistes d'au moins dix cylindres voisins qui s'écartent dans le même sens de l'[asymétrie attendue](#asymétrie-attendue). Case « Corriger les zones écartées de l'attendu (lecteur cible) » des options avancées, cochée par défaut depuis la 12.13 (décochée en 12.12) ; décochée, le contrôle cite les zones au journal sans les corriger. Quand ces zones couvrent au moins 80 % des cylindres écrits d'une tête, le journal conseille de revoir le facteur de la disquette. Voir [Correction par zones](Contrôle-après-écriture#correction-par-zones-dune-écriture-pour-un-lecteur-cible).

## Les protections

### Protection contre la copie

Des pistes volontairement hors norme (secteurs non standard, long tracks, bits faibles) qui font échouer une copie secteur par secteur. Pour les conserver, copiez le flux (« Copie exacte du flux (disquette protégée ou format inconnu) ») ou partez d'un IPF. gw reproduit les bits faibles depuis un IPF, un HFE v3 ou un EDSK, mais les fige depuis un flux : voir [Formats et limites](Formats-et-limites).

### Bits faibles et zone instable

Des bits faibles sont une zone de piste écrite volontairement de façon ambiguë, qui se relit différemment à chaque tour. Une zone instable, repérée en comparant les tours d'une piste lue en flux, peut venir de bits faibles ou d'un défaut localisé du support. L'onglet « Qualité & alignement » ajoute alors « (zone instable) » après l'état. Voir [Formats et limites](Formats-et-limites#protections-à-bits-faibles).

### Piste non reproductible

Une piste à zone instable dans un flux : gw n'en écrit que le premier tour, ce qui fige ses bits faibles, et la protection risque de ne pas fonctionner sur la copie. Le contrôle après écriture ne la réécrit pas et ne la compte pas. Voir [Formats et limites](Formats-et-limites#protections-à-bits-faibles).

### Piste déjà hors norme

Une piste d'un original lu en flux, ou d'une image SCP, qui a déjà trop d'erreurs pour être SAINE, sans être critique ni instable : protection comme Copylock, ou défaut d'origine. Une réécriture ne la rendrait pas plus conforme : le contrôle après écriture ne la réécrit pas et ne la compte pas, et le journal la cite. Une écriture ratée sur cette piste n'est donc pas détectée. Voir [Pistes non reproductibles ou déjà critiques](Contrôle-après-écriture#pistes-non-reproductibles-ou-déjà-critiques).

### Non jugée

L'état d'une piste saine par ses mesures, mais relue avec une zone instable que l'application ne peut pas attribuer, car la source peut contenir des zones faibles (IPF, HFE v3, EDSK, flux non analysé). Elle n'est ni réécrite ni comptée parmi les pistes saines ; si elle dépasse en plus un seuil, elle est faible et réécrite. « NON JUGÉE (zone instable) » dans la colonne « État ». Voir [Contrôle après écriture](Contrôle-après-écriture).

## Les options de lecteur avancées

Ces options ne servent qu'avec un matériel particulier. Elles se trouvent dans les « Options avancées » de l'onglet « Écriture ».

### Densel

Force le signal de choix de densité, sur la broche 2 de l'interface : H pour un niveau haut, L pour un niveau bas. Seuls certains lecteurs l'exploitent ; « (non) » laisse le lecteur décider. Liste « Densel : » de l'onglet « Écriture » et de la page « Lecture / Dump » ; celle de l'onglet « Écriture » vaut aussi pour les relectures de la calibration, du contrôle et de la restauration. `gw erase` ne la règle pas : réglée dans l'onglet « Écriture », elle fait garder le [pré-effacement](#pré-effacement) aux écritures et aux calibrations double densité. Laissez « (non) » sur un lecteur qui ne l'exploite pas.

### Fake index

Une impulsion d'index simulée, pour un lecteur sans capteur d'index : gw la génère à partir d'une vitesse, par exemple `300rpm` ou `200ms`. Champ « Fake index : », qui vaut aussi pour les relectures et pour `gw erase` ; gw refuse de le combiner avec `--hard-sectors`. Avec un index simulé, le contrôle après écriture compte les intervalles proches de l'index comme le reste de la piste : le [raccord d'écriture](#raccord-décriture) y est compté en erreurs.

### Secteurs durs

D'anciennes disquettes dont chaque secteur est marqué par un trou physique. La case « Secteurs durs (--hard-sectors) » désactive la calibration et le contrôle des pistes, et la restauration refuse de démarrer. L'écriture garde alors le [pré-effacement](#pré-effacement) de chaque piste.

### TG43

Un signal que certains lecteurs 8 pouces attendent sur la broche 2, pour savoir que la tête a dépassé la piste 43. gw le bascule à partir du cylindre 43 en écriture, du cylindre 60 en lecture. La case « TG43 lecteur 8 pouces (--gen-tg43) » a les mêmes effets que « Secteurs durs », et gw refuse de la combiner avec `--densel`.

## La bibliothèque

### TOSEC et No-Intro

Deux groupes qui cataloguent les images de logiciels anciens et fixent une convention de nommage : titre, puis entre parenthèses version, langue, disquette (« Disk 1 of 3 »), et entre crochets des mentions comme `[cr]` (déplombée), `[h]` (modifiée), `[!]` (image vérifiée). La Bibliothèque lit ces noms pour grouper les fichiers d'un même jeu, remplir les colonnes et signaler les copies modifiées. Ils publient aussi des [listes de référence](#liste-de-référence-dat).

### SPS

La Software Preservation Society, qui préserve des originaux et publie leurs images au format [IPF](#ipf). Un « IPF de structure SPS » porte un bloc INFO de publication, avec son numéro et sa révision : c'est un indice d'origine, pas une preuve. Seule une liste de référence permet de dire qu'un fichier est officiel.

### Liste de référence (DAT)

Un fichier qui décrit les images d'une collection, avec leur nom, leur taille et leurs empreintes (CRC-32, MD5, SHA-1). La Bibliothèque lit les formats Logiqx XML (TOSEC, No-Intro) et clrmamepro, et dit chaque image officielle, modifiée ou inconnue. Aucune liste n'est fournie avec l'application : choisissez la vôtre par « Liste de référence… ». Voir [La liste de référence](Autres-onglets#la-liste-de-référence).

### Logiqx XML et clrmamepro

Les deux formats de liste de référence que lit la Bibliothèque. Logiqx XML, le plus courant, est un fichier XML ; clrmamepro, plus ancien, est un fichier texte en blocs `game ( … )`. Ils portent tous deux l'extension `.dat`, parfois `.xml`.

## La restauration

### Restauration

La copie d'une disquette d'origine sur une disquette vierge, avec un seul lecteur et les règles les plus strictes : détection du format, lecture vérifiée, écriture tête par tête, contrôle de toutes les pistes, comparaison avec l'original. Elle réutilise la calibration existante du lecteur et ne calibre chaque tête, en test fin, que s'il n'en existe aucune pour ce type de disquette. Page « Restauration », bouton « RESTAURER LA DISQUETTE ». Voir [Restaurer une disquette](Restaurer-une-disquette).

### Détection automatique du format

La reconnaissance du format d'une disquette par l'application, à partir de deux pistes lues en flux puis décodées hors ligne : Amiga, PC ou Atari ST, double ou haute densité. Elle choisit la copie secteur par secteur, la copie exacte du flux pour une disquette probablement protégée ou d'un format inconnu, ou l'arrêt avant toute écriture. Réglage « Détection automatique (conseillée) » de la restauration et « (détection automatique) » de la comparaison. Voir [Détection automatique du format](Restaurer-une-disquette#détection-automatique-du-format).

### Sonde

La relecture de la disquette de destination, avant l'écriture, pour vérifier que ce n'est pas l'original resté dans le lecteur. Avec un format, elle relit le cylindre 0 ; en copie exacte du flux, la piste de l'empreinte. Si elle reconnaît l'original, l'écriture est refusée, et le bouton « Écraser quand même » apparaît : n'y cliquez que si la disquette insérée est réellement une copie à remplacer ou, en copie de flux, pour rafraîchir l'original. Étape « Vérifier la disquette de destination ». Voir [Restaurer une disquette](Restaurer-une-disquette).

### Empreinte d'une piste

Le moyen de reconnaître l'original en copie exacte du flux : l'application prélève huit blocs de 64 intervalles sur une piste stable de l'original, puis les cherche sur la disquette insérée. Si elle en retrouve au moins les trois quarts, la disquette porte les données de l'original, et l'écriture est refusée. « Écraser quand même » permet alors de rafraîchir l'original, sans réécrire les cylindres qui portent une piste non reproductible, déjà critique ou déjà hors norme.
