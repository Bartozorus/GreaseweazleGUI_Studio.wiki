# Premiers pas

## En bref

Cette page vous accompagne de l'ouverture de l'application jusqu'à vos deux premières opérations réelles. Vous vérifiez d'abord que tout est correctement branché, que l'application a trouvé votre lecteur et que la carte répond. Viennent ensuite deux exemples complets : écrire un jeu Amiga sur une disquette (exemple A), puis sauvegarder une disquette dans un fichier (exemple B). Chaque étape indique où cliquer, ce qui s'affiche et ce que cela signifie.

Prévoyez une disquette vierge ou sans valeur pour l'exemple A, si possible une seconde disquette sans valeur pour la calibration du lecteur (la « disquette sacrifiée », voir l'exemple A), et la disquette à sauvegarder pour l'exemple B. Si l'application n'est pas encore installée, commencez par la page [Installation](Installation). Pour tout terme inconnu, consultez le [Glossaire](Glossaire).

![L'onglet Accueil au premier lancement](images/accueil.png)

## Pas à pas : le premier lancement

### 1. Regarder le bandeau

Le bandeau est la bande bleue en haut de la fenêtre. Sa partie droite contient les réglages communs à tous les onglets.

| Élément | Ce que vous devez voir ou choisir |
|---|---|
| « gw.exe prêt », précédé d'un point vert | L'application a trouvé `gw.exe` dans son dossier : tout est en ordre. Survolez cette mention avec la souris pour afficher le chemin complet. Si « gw.exe introuvable » s'affiche en rouge, l'application n'est pas dans le dossier de `gw.exe` : reprenez l'[Installation](Installation). |
| « Lecteur : » | Le lecteur à utiliser. En général, vous n'avez rien à choisir : au démarrage, l'application essaie les lecteurs possibles et sélectionne le premier qui répond (voir l'étape 3). Pour mémoire, « A » ou « B » désignent un lecteur branché sur une nappe de PC avec torsade (twist) ; « 0 », « 1 », « 2 » ou « 3 », un lecteur branché sur une nappe droite, typique d'un lecteur Amiga. Au premier lancement, avant la détection : « A ». Survolez la liste avec la souris pour revoir ce rappel. |
| « COM : » | Laissez ce champ vide : le texte gris « auto » signifie que la carte est détectée automatiquement. N'y saisissez un port, par exemple `COM3`, que si la détection échoue ou si plusieurs cartes sont branchées. |
| « Chrono » | Facultatif. Lorsque la case est cochée, gw affiche à la fin de chaque commande le temps écoulé (option `--time`). |
| « Mode expert » | Décoché lors d'une première installation : seuls les six onglets du quotidien sont affichés. Il est déjà coché après la mise à jour d'une version précédente. Voir plus bas la section « Aide et mode expert ». |
| « Aide » | Ouvre la page de ce wiki qui correspond à l'onglet affiché. La touche F1 a le même effet. |

Les infobulles, ces petites bulles d'explication qui apparaissent au survol de la souris, restent affichées 30 secondes : prenez le temps de les lire. Les champs vides affichent également un texte gris qui indique ce qu'ils attendent.

### 2. Lire le journal de démarrage

Le journal est la grande zone de texte située en bas de la fenêtre. L'application y consigne tout ce qu'elle fait. Au démarrage, il affiche quelques lignes :

| Ligne du journal | Signification |
|---|---|
| `Greaseweazle Studio v...` | La version de l'application. |
| `Répertoire  : C:\greaseweazle-1.23` | Le dossier de l'application, dans lequel elle cherche `gw.exe`. |
| `gw.exe      : trouvé` | `gw.exe` est présent. Dans le cas contraire : `gw.exe      : ABSENT - placez ce script dans le répertoire de gw.exe`. |
| `Config      : aucune, valeurs par défaut` | Premier lancement : aucun réglage enregistré. Aux lancements suivants : `Config      : chargée depuis GreaseweazleGUI.json`. |
| `Extraction  : ...` | Le dossier temporaire de l'application, dans lequel elle extrait par exemple les images contenues dans des archives ZIP. |
| `Index       : ...` | Le dossier de l'index de la Bibliothèque, qui sert à la recherche rapide. |

Une seconde après l'ouverture de la fenêtre, d'autres lignes s'ajoutent : elles donnent le résultat de la recherche du lecteur, décrite à l'étape suivante. Après une mise à jour de l'application, deux lignes peuvent aussi apparaître tout en haut du journal, avant la version : elles signalent que les calibrations de l'ancienne version ont été mises de côté (voir plus bas « Les fois suivantes »).

Sous le journal, la barre de boutons agit sur l'opération en cours, le journal et les réglages :

- « Arrêter » interrompt la commande gw en cours et toutes les étapes prévues ensuite.
- « Masquer journal » replie le journal pour agrandir les onglets.
- « Vider » efface le texte du journal ; « Exporter » l'enregistre dans un fichier texte, ce qui est utile pour une demande d'assistance.
- « Enregistrer » sauvegarde immédiatement les réglages ; ils sont dans tous les cas enregistrés avant chaque commande gw et à la fermeture.
- « Réinitialiser » remet tous les réglages de l'interface à leurs valeurs par défaut, après confirmation.

### 3. Vérifier le lecteur trouvé par l'application

Vous n'avez pas à deviner si votre lecteur est « A », « B » ou « 0 » : une seconde après l'ouverture de la fenêtre, l'application le cherche elle-même. Pour chaque lecteur possible, elle demande à gw de ramener la tête au cylindre 0 (commande `gw seek`) : le moteur ne tourne pas, aucune disquette n'est lue ni écrite, et seul un lecteur alimenté et correctement branché répond. Elle essaie d'abord le lecteur mémorisé (« A » au premier lancement), puis A, B, 0, 1, 2 et 3, et s'arrête au premier qui répond. Pendant ces quelques secondes, les onglets sont grisés ; le journal n'affiche pas chaque essai, seulement le résultat.

**Exemple.** Au premier lancement, avec un lecteur de PC branché après la torsade d'une nappe de PC :

```
Détection des lecteurs : recherche de la piste 0 sur A, B, 0, 1, 2, 3 (gw seek : la tête se déplace, sans rotation ni écriture).
Lecteur A détecté.
```

| Ligne du journal | Signification |
|---|---|
| `Détection des lecteurs : recherche de la piste 0 sur A, B, 0, 1, 2, 3 (...)` | Les lecteurs essayés, dans l'ordre : le lecteur mémorisé d'abord, ici « A », puis les autres. |
| `Lecteur A détecté.` | Le lecteur mémorisé répond : « Lecteur : » ne change pas. |

**Une limite à connaître.** Les lecteurs A et 2 sont commandés par le même fil de la nappe, de même que B et 1 : sans faire tourner le moteur, l'application ne peut pas savoir lequel des deux est branché. Elle retient A (ou B), sauf si « Lecteur : » valait déjà 2 (ou 1) ; et si la lettre ainsi préférée a été essayée sans répondre alors que l'autre de la paire a répondu, c'est celle qui a répondu qui est retenue. Pour un lecteur de PC, gardez ce choix ; pour un lecteur Amiga ou Shugart sur une nappe droite, réglé en DS2 (ou DS1), choisissez vous-même « 2 » (ou « 1 ») dans « Lecteur : » (voir [Installation](Installation)). La carte « Tester le Greaseweazle » le rappelle par une ligne `A et 2 utilisent la même ligne de sélection : ...` (étape suivante).

**Si un autre lecteur répond.** Lorsque le lecteur mémorisé ne répond pas mais qu'un autre répond, « Lecteur : » passe sur ce dernier et le journal l'indique, par exemple `Lecteur 0 sélectionné : le lecteur A ne répond pas.` Si les cadres « 1. Disquette d'origine » et « 2. Disquette de destination » de l'onglet « Restauration » utilisaient tous deux l'ancien lecteur, ils passent aussi sur le nouveau : `Restauration : lecteur A remplacé par 0 (origine et destination).` Si vous changez ensuite « Lecteur : » vous-même, ce choix est enregistré avec vos réglages : au démarrage suivant, ce lecteur est essayé en premier et reste sélectionné s'il répond.

**Si aucun lecteur ne répond.** Le journal affiche :

```
Aucun lecteur détecté : vérifiez l'alimentation du lecteur, la nappe et son sens, puis le type de nappe (A ou B : nappe PC avec twist ; 0 à 3 : nappe droite).
```

« Lecteur : » ne change pas. Vérifiez, dans cet ordre :

1. que le lecteur est alimenté ;
2. que la nappe est enfoncée à fond des deux côtés, et dans le bon sens : le fil de couleur (broche 1) du côté de la broche 1 de la carte et du lecteur (voir [Installation](Installation)) ;
3. que le type de nappe convient au lecteur : nappe de PC à torsade pour un lecteur de PC, nappe droite pour un lecteur Amiga (tableau complet dans l'[Installation](Installation), étape 2).

Cliquez ensuite sur la carte « Tester le Greaseweazle » (étape suivante) : elle essaie de nouveau tous les lecteurs. L'application retient qu'aucun lecteur n'a répondu : au démarrage suivant, pour ne pas vous faire attendre, elle n'essaie que le lecteur mémorisé et l'annonce par la ligne `Détection des lecteurs : aucun lecteur au dernier démarrage, seul le lecteur A est testé (carte « Tester le Greaseweazle » de l'Accueil : tous les lecteurs).` Dès qu'une recherche trouve un lecteur, la recherche complète reprend aux démarrages suivants.

Si la carte n'était pas branchée au démarrage, la recherche s'arrête sur une ligne `Détection des lecteurs interrompue : ...`, suivie de l'erreur renvoyée par gw : branchez la carte, puis cliquez sur « Tester le Greaseweazle ».

### 4. Tester la carte

1. Branchez la carte Greaseweazle sur un port USB. Aucune disquette n'est nécessaire ; pour que la seconde partie du test trouve votre lecteur, celui-ci doit être branché et alimenté.
2. Dans l'onglet « Accueil », cliquez sur la carte « Tester le Greaseweazle ». Sa description le rappelle : « Vérifier que la carte répond (gw info), puis détecter les lecteurs branchés (A, B, 0 à 3). »
3. Consultez le journal. Il affiche la commande envoyée, la réponse de gw et une ligne de fin, puis le résultat de la recherche des lecteurs.

**Exemple.** Avec une carte Greaseweazle V4.1 détectée sur le port COM3 et un lecteur de PC branché après la torsade :

```
>>> gw info
Host Tools: 1.23
Device:
  Port:     COM3
  Model:    Greaseweazle V4.1
  MCU:      ...
  Firmware: ...
  Serial:   ...
  USB:      ...
<<< Terminé (code retour : 0, ...)

Détection des lecteurs : recherche de la piste 0 sur A, B, 0, 1, 2, 3 (gw seek : la tête se déplace, sans rotation ni écriture).
A et 2 utilisent la même ligne de sélection : la détection ne peut pas les distinguer (A ou B : nappe PC avec twist ; 0 à 3 : nappe droite).
Lecteur(s) détecté(s) : A.
Lecteur A détecté.
```

Les valeurs marquées `...` dépendent de votre carte. Détail ligne par ligne :

| Ligne | Signification |
|---|---|
| `>>> gw info` | La commande lancée par l'application. Si un port a été saisi dans « COM : », elle devient `gw info --device=COM3`. Toutes les commandes apparaissent ainsi, précédées de `>>>`. |
| `Host Tools: 1.23` | La version de `gw.exe`. |
| `Device:` | Début de la description de la carte. |
| `Port:` | Le port COM que Windows a attribué à la carte. |
| `Model:` | Le modèle de carte. |
| `MCU:` | Le microcontrôleur de la carte, sa puce principale. |
| `Firmware:` | La version du firmware, le programme interne de la carte. La mention `(Bootloader)` signifie que la carte est en mode mise à jour. |
| `Serial:` | Le numéro de série de la carte. |
| `USB:` | La vitesse de la liaison USB. |
| `<<< Terminé (code retour : 0, ...)` | Ligne écrite par l'application : gw a terminé. Le code retour 0 signifie « sans erreur ». Suivent la durée et le nombre de lignes reçues de gw. |
| `Détection des lecteurs : ...` et les lignes suivantes | La recherche des lecteurs, comme au démarrage (étape 3), à une différence près : tous les lecteurs sont essayés, même après une première réponse. |
| `A et 2 utilisent la même ligne de sélection : ...` | Rappel de la limite décrite à l'étape 3 : la recherche ne distingue pas A de 2, ni B de 1. Il n'apparaît qu'avec ce test, pas au démarrage. |
| `Lecteur(s) détecté(s) : A.` | Les lecteurs qui ont répondu ; avec deux lecteurs sur une nappe de PC, par exemple, `Lecteur(s) détecté(s) : A, B.` Le lecteur mémorisé reste sélectionné s'il en fait partie, sinon le premier de la liste est sélectionné. |
| `Lecteur A détecté.` | Le lecteur sélectionné dans « Lecteur : » à l'issue du test. |

Si la carte n'est pas trouvée, gw affiche `Device:` puis `  Not found`, et rien d'autre. Attention : le code retour vaut tout de même 0 dans ce cas ; seule la ligne `Not found` fait foi. La recherche des lecteurs qui suit s'arrête alors sur une ligne `Détection des lecteurs interrompue : ...`. Voir plus bas la section « En cas de problème ».

gw vérifie également en ligne s'il existe un firmware plus récent. Le cas échéant, il ajoute `*** New firmware version ... is available`, suivi de la marche à suivre (`To perform an Update:`). Cette mise à jour n'est pas nécessaire pour commencer ; elle s'effectue depuis l'onglet « Outils », en mode expert, avec le bouton « Mise à jour firmware ». Sans accès à Internet, cette vérification échoue : gw termine par `** FATAL ERROR:` avec le code retour 1, et l'application n'enchaîne pas la recherche des lecteurs (`Séquence interrompue : gw a retourné une erreur.`). Le lecteur trouvé au démarrage reste alors sélectionné.

## Exemple A : écrire un jeu Amiga avec « Écriture lente »

**Objectif.** Vous disposez d'un jeu Amiga sous forme de fichier ADF, `D:\Amiga\Jeux\Mon jeu.adf`, et souhaitez obtenir une disquette qui fonctionne sur un véritable Amiga. Un ADF est l'image d'une disquette Amiga : 80 cylindres × 2 têtes × 11 secteurs × 512 octets, soit 901 120 octets. Un cylindre est l'un des 80 anneaux de la disquette ; chaque face dispose de sa propre tête de lecture, la tête 0 et la tête 1 ; une piste est un cylindre sur une face, notée `cylindre.tête`, par exemple `40.1`.

**Pourquoi « Écriture lente ».** La Bibliothèque propose deux boutons :

| Bouton | Ce qu'il fait |
|---|---|
| « Écriture rapide » | Écrit les deux faces en une seule passe, avec une précompensation commune aux deux têtes. gw relit chaque piste juste après l'avoir écrite, mais aucun contrôle complet n'a lieu à la fin. |
| « Écriture lente » | Écrit toutes les pistes de la tête 0, puis toutes celles de la tête 1, chacune avec sa propre précompensation. Toutes les pistes sont ensuite relues et mesurées, et les pistes faibles sont réécrites, en 3 passes au plus. L'opération est plus longue, mais c'est le meilleur choix pour une disquette qui doit fonctionner. |

La précompensation est un léger décalage volontaire appliqué aux impulsions magnétiques à l'écriture, pour compenser leur tendance à glisser, plus forte vers le centre de la disquette. La valeur appropriée dépend de votre lecteur : l'application la mesure elle-même lors de la première écriture ; c'est la calibration. Détails : [Précompensation et calibration](Précompensation-et-calibration).

### Préparer

1. Prenez une disquette 3,5 pouces vierge ou sans valeur, de préférence double densité (DD), comme celles de l'Amiga. Tout son contenu sera remplacé. Si vous en avez une seconde, sans aucune valeur, gardez-la à portée de main : elle pourra servir de disquette sacrifiée pour la calibration (voir « La première fois : la calibration »).
2. Vérifiez qu'elle n'est pas protégée en écriture : sur une 3,5 pouces, la petite fenêtre du coin doit être fermée. Lorsque la fenêtre est ouverte, la disquette est protégée.
3. Insérez-la dans le lecteur.
4. Dans le bandeau, vérifiez que « Lecteur : » indique le lecteur trouvé au démarrage (voir « 3. Vérifier le lecteur trouvé par l'application »), par exemple « A ».

### Trouver l'image dans la Bibliothèque

1. Dans l'onglet « Accueil », cliquez sur « Écrire une image sur une disquette ». L'onglet « Bibliothèque » s'ouvre.
2. À droite du champ « Racine : », cliquez sur le bouton dossier (« Choisir le dossier racine ») et sélectionnez `D:\Amiga\Jeux`. L'arborescence de ce dossier s'affiche. En arrière-plan, l'application construit un index pour la recherche : le compteur affiche « indexation : ... fichiers... », puis « Index : ... fichiers ».
3. Dans « Recherche : », saisissez `mon jeu`. Une fois l'index construit, les résultats s'affichent au fil de la frappe. Si vous saisissez plusieurs mots, ils doivent tous figurer dans le chemin du fichier, à partir de la racine : son nom ou celui de ses dossiers.
4. Cliquez sur `Mon jeu.adf`. Le cadre de droite affiche :

```
Image disquette (.adf)
Taille : 880 Ko
D:\Amiga\Jeux\Mon jeu.adf
```

880 Ko correspondent bien à 901 120 octets : un ADF double densité complet. Les boutons « Écriture rapide » et « Écriture lente » deviennent actifs.

Si votre image se trouve dans une archive ZIP, dépliez l'archive dans l'arborescence et sélectionnez l'ADF qu'elle contient : l'application l'extrait dans un dossier temporaire avant de l'écrire.

### Lancer l'écriture

Cliquez sur « Écriture lente ». L'application passe à l'onglet « Écriture » et y effectue tous les réglages :

- « Image : » `D:\Amiga\Jeux\Mon jeu.adf`, « Format : » `amiga.amigados`, « Profil précomp. : » « Auto (selon image) » ;
- « Pré-effacer chaque piste », « Effacer les pistes vides », « Écriture lente » et « Contrôler toutes les pistes » cochés, « Sans vérification » décoché ;
- « Essais : » 10, « Passes de réécriture : » 3.

![L'onglet Écriture avec une image Amiga, écriture lente cochée](images/ecriture.png)

Le journal le confirme :

```
Image sélectionnée : D:\Amiga\Jeux\Mon jeu.adf
Écriture lente : image entière, profil Auto, pré-effacement, effacement des pistes vides, vérification gw, 10 essais, tête 0 puis tête 1, contrôle de toutes les pistes, 3 passes de réécriture.
```

### La première fois : la calibration

Votre lecteur n'ayant encore jamais été calibré, le journal ajoute :

```
Aucune calibration par tête pour la famille Standard 2 us : calibration automatique, puis écriture.
```

« Standard 2 us » est la famille des disquettes double densité ordinaires, dont tous les ADF de 880 Ko font partie. Une fenêtre d'avertissement « Calibration precomp » s'ouvre alors, accompagnée du son d'avertissement de Windows. Elle décrit la calibration, vous prévient qu'elle peut user la disquette et vous laisse choisir la disquette qui la subira :

```
Calibration automatique avant l'écriture : la disquette insérée reçoit d'abord le motif de test, puis l'image.

Calibration de la précompensation sur le lecteur A (test standard, un cylindre sur 10, une courbe par tête (écriture lente)).

Image : Mon jeu.adf, famille Standard 2 us, 80 cylindres d'après l'image.
Motif de test : données pseudo-aléatoires générées à la densité de l'image, son contenu n'est pas écrit.
Cylindres de test : 0,10,20,30,40,50,60,70,79 (2 faces), ÉCRASÉS à chaque passe. Durée estimée : ... min pour 5 passes.

ATTENTION : la calibration écrit le motif de test sur les mêmes pistes à chaque passe (5 passes prévues, jusqu'à 8 si la courbe demande un encadrement ou des mesures complémentaires (30 cylindres au plus)). Ces écritures répétées sollicitent le support magnétique et peuvent le fatiguer.

Pour épargner la disquette à écrire, cochez la case ci-dessous (le compte à rebours s'arrête), remplacez-la par une disquette sacrifiée (sans valeur, jamais l'original), puis cliquez sur « Lancer la calibration » : après la calibration, l'application vous demandera de remettre la disquette à écrire. Sinon, la calibration utilise la disquette insérée.
```

Sous ce texte, la fenêtre affiche :

- la case « J'ai inséré une disquette sacrifiée : me redemander la disquette à écrire après la calibration » ;
- une ligne orange, « Sans réponse, la calibration démarre automatiquement dans 120 s. », dont le nombre diminue chaque seconde ;
- les boutons « Lancer la calibration » et « Annuler ».

![La fenêtre d'avertissement Calibration precomp, avec la case de la disquette sacrifiée et le compte à rebours](images/calibration-avertissement.png)

*La même fenêtre ouverte pendant une restauration (image `Workbench 1.3 - original.adf`, test fin, 5 passes, 19 min) : la restauration impose le test fin, et le texte y parle de « la disquette de destination ». Depuis la Bibliothèque, comme dans cet exemple, la calibration suit le mode choisi dans l'onglet « Écriture », test standard par défaut, et le texte parle de « la disquette à écrire ». Capture faite avec un gw simulé.*

Ce que cela signifie :

- La calibration écrit un motif de test, des données sans signification mais riches en motifs, sur les cylindres de test, puis le relit pour mesurer la façon dont votre lecteur écrit. Par défaut, elle utilise la disquette insérée, celle qui recevra ensuite le jeu.
- « test standard, un cylindre sur 10 » : seuls les cylindres 0, 10, 20... 70 et le dernier, 79, sont mesurés. Comptez quelques minutes ; la fenêtre affiche sa propre estimation.
- « une courbe par tête » : chaque tête est mesurée séparément, car l'écriture lente donne à chaque tête sa propre précompensation.
- « 5 passes prévues, jusqu'à 8 » : trois passes de mesure puis au plus deux passes de vérification ; la seconde vérification, quand elle est nécessaire, ne réécrit que les cylindres corrigés. Une passe d'encadrement peut s'ajouter si certains cylindres demandent une précompensation plus forte que les valeurs essayées. En test standard, deux passes de mesures complémentaires, sur 30 cylindres au plus, peuvent aussi s'ajouter lorsque le besoin chute nettement entre deux cylindres testés voisins, ou qu'une mesure s'écarte nettement de la courbe provisoire : le journal l'annonce par une ligne `Calibration : anomalie de la courbe (...) : mesures complémentaires des cylindres ..., en deux passes, pour distinguer une marche, une rampe ou un point isolé.`
- « ATTENTION » : chaque passe réécrit les mêmes pistes de test. Une disquette ancienne ou fragile peut en sortir fatiguée, c'est-à-dire relue moins facilement par la suite. C'est pourquoi la fenêtre vous propose de faire la calibration sur une disquette sacrifiée : une disquette sans valeur que vous acceptez d'user, et jamais l'original d'une disquette à conserver. L'application ne vérifie pas la disquette sacrifiée : c'est à vous de bien la choisir.

Choisissez l'une des trois réponses :

| Votre choix | Ce que vous faites | Ce qui se passe ensuite |
|---|---|---|
| Calibrer sur la disquette à écrire : le plus simple, pour une disquette vierge en bon état | Cliquez sur « Lancer la calibration », ou appuyez sur Entrée, sans cocher la case. | La calibration utilise la disquette insérée, puis le jeu y est écrit aussitôt, sans autre intervention. |
| Calibrer sur une disquette sacrifiée : recommandé si la disquette à écrire est ancienne ou si vous tenez à la ménager | 1. Cochez la case : le compte à rebours s'arrête. 2. Éjectez la disquette à écrire et insérez la disquette sacrifiée. 3. Cliquez sur « Lancer la calibration ». | Le journal indique `Calibration sur une disquette sacrifiée : la disquette à écrire sera redemandée avant l'écriture.` À la fin de la calibration, l'application vous demande de remettre la disquette à écrire : voir ci-dessous. |
| Renoncer | Cliquez sur « Annuler », appuyez sur Échap ou fermez la fenêtre par sa croix. | Rien n'est écrit et le journal indique `Écriture annulée : la calibration n'a pas été lancée.` |

**Le compte à rebours.** Si vous ne répondez pas dans les 120 secondes, la calibration démarre comme si vous aviez cliqué sur « Lancer la calibration » : elle utilise donc la disquette insérée. Le journal l'indique par la ligne `Calibration : avertissement validé automatiquement après 120 s sans réponse.` Ce délai permet à une écriture lancée puis laissée sans surveillance d'aller jusqu'au bout. Dès que vous cochez la case, le compte à rebours s'arrête définitivement et la ligne orange devient « Compte à rebours arrêté : insérez la disquette sacrifiée, puis cliquez sur « Lancer la calibration ». ». La fenêtre attend alors votre clic, sans limite de temps : prenez le temps de changer de disquette. Si vous décochez ensuite la case, par exemple parce que vous gardez finalement la disquette à écrire, le compte à rebours ne reprend pas et la ligne orange ne change plus : cliquez sur « Lancer la calibration » quand vous êtes prêt, la calibration utilisera alors la disquette insérée.

Pendant la calibration, une barre de progression et une ligne « Calibration : passe ... » s'affichent sous « Calibration précomp : », avec le temps restant estimé. Le journal défile : il affiche les commandes `gw write` et `gw read` sur les cylindres de test. À la fin, il résume le résultat de chaque tête :

```
[tête 0] Calibration terminée : profil Standard 2 us = ...
  [tête 0] Précomp cylindres 0-9 : ... ns
  ...
[tête 1] Calibration terminée : profil Standard 2 us = ...
  [tête 1] Précomp cylindres 0-9 : ... ns
  ...
Profils par tête enregistrés dans la configuration et appliqués par le mode Auto en écriture lente à toute image Standard 2 us.
Calibration terminée : écriture de l'image avec le profil obtenu.
```

Chaque profil est une liste `cylindre=nanosecondes`, avec une entrée à chaque changement de valeur : la précompensation indiquée s'applique à partir de ce cylindre. Les lignes `Précomp cylindres` donnent la valeur retenue pour chaque cylindre, dix cylindres par ligne. À droite du bouton « ÉCRIRE LA DISQUETTE », une ligne rappelle la date de la calibration, le lecteur et la plage de valeurs de chaque tête. Le bouton « Courbe » affiche les deux courbes, tête 0 en bleu et tête 1 en orange. Si cette ligne se termine par « NON CONVERGÉE : voir le journal et la fenêtre Courbe. », la mesure n'a pas entièrement abouti : voir plus bas « Si la calibration n'a pas convergé ». Si elle se termine par « Limite de précompensation atteinte (0 ou 300 ns) : voir le journal. », certains cylindres demanderaient plus que les 300 ns que la calibration peut appliquer, ou moins que 0 ns : la courbe reste à cette limite et une nouvelle calibration n'y changera rien. Au plafond de 300 ns, le message du journal, « Plafond de 300 ns atteint aux cylindres … », se termine par : « Si une disquette en bon état sature aussi, c'est le lecteur ; sinon, c'est le support, probablement fatigué. » Voir [Précompensation et calibration](Précompensation-et-calibration) et le [Dépannage](Dépannage).

**Revoir la courbe plus tard.** La courbe mesurée s'affiche de deux façons :

- dans l'onglet « Écriture », avec le bouton « Courbe » du cadre « Image à écrire », à droite de « Profil précomp. : ». Il est actif dès qu'une courbe existe pour la famille de l'image choisie dans « Image : ». Les courbes par tête s'affichent quand « Écriture lente » est cochée ;
- dans l'onglet « Accueil », avec la carte « Courbe de calibration », sans avoir à choisir d'image : elle ouvre la courbe de la calibration la plus récente.

La lecture de cette fenêtre est expliquée dans [Précompensation et calibration](Précompensation-et-calibration).

**Si la calibration n'a pas convergé.** Juste après la ligne `Profils par tête enregistrés ...`, avant toute écriture, le journal note `Calibration : résultat douteux (...) : courbe affichée, décision demandée.` et une fenêtre « Calibration precomp » s'ouvre, avec le son d'avertissement de Windows. Elle affiche la courbe obtenue sous ce texte :

```
La calibration ne donne pas un bon résultat :
  - [tête 0] non convergée aux cylindres c40 (...), c50 (...)

Écrire l'image : la courbe est conservée et l'image est écrite avec elle.
Arrêter : l'image n'est pas écrite et cette calibration n'est pas conservée (la calibration précédente est rétablie).
```

Les cylindres cités sont des exemples ; entre parenthèses figure l'écart restant, en nanosecondes, ou la mention « non relu ». La même fenêtre s'ouvre pour d'autres résultats douteux, par exemple un plafond de 300 ns atteint. Elle n'a pas de compte à rebours : prenez le temps de regarder la courbe. « Écrire l'image » poursuit l'écriture, et le contrôle après écriture juge ensuite le résultat comme d'habitude. « Arrêter », la touche Échap ou la croix de la fenêtre n'écrit rien : le journal indique `Écriture annulée : résultat de calibration refusé.` et la calibration précédente est rétablie ; pour une première calibration, il n'y en a donc toujours aucune. Pour obtenir une courbe qui converge, refaites la calibration en test fin ou sur une autre disquette sacrifiée, comme le conseille le journal. Le détail est dans « Résultat douteux : la fenêtre de décision » de [Précompensation et calibration](Précompensation-et-calibration).

**Si vous avez coché la case de la disquette sacrifiée.** Juste après la ligne `Profils par tête enregistrés ...`, et après la fenêtre ci-dessus si le résultat était douteux, une nouvelle fenêtre « Calibration precomp » s'ouvre, avec le son d'avertissement de Windows :

```
Calibration terminée.

Retirez la disquette sacrifiée du lecteur A et insérez la disquette à écrire, puis cliquez sur « Écrire l'image ».
Annuler : l'image n'est pas écrite.
```

Une ligne orange, « Sans réponse, l'écriture de l'image démarre automatiquement dans 120 s. », décompte les secondes au-dessus des boutons « Écrire l'image » et « Annuler ». Cette fenêtre n'a pas de case à cocher : seul votre clic arrête le compte à rebours.

Éjectez la disquette sacrifiée, insérez la disquette à écrire, puis cliquez sur « Écrire l'image » ou appuyez sur Entrée : le journal affiche alors `Calibration terminée : écriture de l'image avec le profil obtenu.` et l'écriture démarre. L'application ne vérifie pas quelle disquette est insérée : si vous cliquez sur « Écrire l'image » sans avoir changé de disquette, le jeu est écrit sur la disquette sacrifiée. Sans réponse au bout de 120 secondes, l'écriture démarre de la même façon, sur la disquette qui se trouve dans le lecteur, et le journal l'indique d'abord par la ligne `Calibration : remise de la disquette validée automatiquement après 120 s sans réponse.` Ce délai, le même que celui de l'avertissement, évite qu'une écriture lancée sans surveillance reste bloquée ; mais si vous vous étiez absenté, c'est la disquette sacrifiée qui reçoit le jeu. Restez donc à proximité pendant une calibration sur disquette sacrifiée. Si vous cliquez sur « Annuler », appuyez sur Échap ou fermez la fenêtre, rien n'est écrit et le journal indique `Écriture annulée : la disquette à écrire n'a pas été remise après la calibration.` La calibration, elle, est conservée : insérez la disquette à écrire, revenez à l'onglet « Bibliothèque » et cliquez de nouveau sur « Écriture lente » ; le jeu est écrit sans nouvelle calibration.

### L'écriture, tête par tête

L'écriture démarre aussitôt, ou après votre clic sur « Écrire l'image » si vous avez calibré sur une disquette sacrifiée ou si la calibration n'a pas convergé. Le journal annonce les deux commandes, avec la précompensation de chaque tête, puis les lance l'une après l'autre :

```
Écriture lente : 2 commande(s) gw write, tête 0 puis tête 1 ; precomp tête 0 : 0=58:1=59:... ; tête 1 : ...
>>> gw write --drive=A --pre-erase --erase-empty --retries=10 --format=amiga.amigados --precomp 0=58:1=59:... --tracks=h=0 "D:\Amiga\Jeux\Mon jeu.adf"
```

Les valeurs `0=58:1=59:...` sont données à titre d'exemple : les vôtres proviennent de votre calibration. Détail de la commande :

| Option | Signification |
|---|---|
| `gw write` | Écrire une image sur la disquette. |
| `--drive=A` | Le lecteur choisi dans le bandeau. |
| `--pre-erase` | Effacer chaque piste juste avant de l'écrire, pour ne laisser aucune trace de l'ancien contenu (« Pré-effacer chaque piste »). |
| `--erase-empty` | Effacer les pistes vides de l'image au lieu de les sauter (« Effacer les pistes vides »). |
| `--retries=10` | Si la relecture de contrôle de gw échoue, réécrire la piste, jusqu'à 10 fois (« Essais »). Cette relecture est effectuée par défaut ; seule la case « Sans vérification » la désactive. |
| `--format=amiga.amigados` | Le format de disquette : Amiga double densité, 80 cylindres, 2 faces, 11 secteurs par piste. |
| `--precomp 0=58:1=59:...` | La précompensation de la tête 0, cylindre par cylindre : 58 ns à partir du cylindre 0, 59 ns à partir du cylindre 1, et ainsi de suite. |
| `--tracks=h=0` | N'écrire que la tête 0, sur tous les cylindres. La seconde commande, avec `--tracks=h=1` et la précompensation de la tête 1, écrit l'autre face. |
| `"D:\Amiga\Jeux\Mon jeu.adf"` | L'image à écrire. |

gw répond ligne par ligne :

| Ligne de gw | Signification |
|---|---|
| `Format amiga.amigados` | Le format utilisé. |
| `Writing c=0-79:h=0` | Les pistes qui vont être écrites : cylindres 0 à 79, tête 0. |
| `Precomp MFM, 0-:58ns, 1-:59ns, ...` | La précompensation telle que gw l'a interprétée. MFM est le codage des disquettes Amiga et PC. |
| `T0.0: Erasing Track` | Piste 0.0, cylindre 0 tête 0 : effacement avant écriture. |
| `T0.0: Writing Track (Flux: ...)` | Écriture de la piste, puis relecture de contrôle par gw. |
| `T12.0: Writing Track (Verify Failure: Retry #1)` | Si cette ligne apparaît : la relecture de la piste 12.0 a échoué, gw la réécrit (1er essai sur 10). |
| `All tracks verified` | Toutes les pistes écrites se relisent correctement. C'est la ligne de bilan de gw. |
| `<<< Terminé (code retour : 0, ...)` | La commande a réussi. |

Après chaque commande, juste avant la ligne `<<< Terminé`, l'application ajoute `Écriture : aucune piste n'a nécessité de nouvel essai.`, ou la liste des pistes réécrites, par exemple `Pistes ayant nécessité de nouveaux essais : 12.0 (x1)`. La seconde commande, pour la tête 1, ne démarre que si la première a réussi.

### Le contrôle et le verdict

Une fois les deux faces écrites, l'application relit toute la disquette pour mesurer la qualité de chaque piste :

```
Contrôle après écriture : relecture en flux de 160 piste(s) de l'image (3 tours).
>>> gw read --drive=A --revs=3 --tracks=c=0-79:h=0-1 "...\check-r0-0.scp"
```

Les 160 pistes correspondent aux 80 cylindres des deux faces. « En flux » signifie que le signal magnétique brut est enregistré, ici dans un fichier temporaire, puis analysé ; « 3 tours », que chaque piste est lue sur trois rotations de la disquette. Le journal donne ensuite le bilan :

```
Contrôle complet : 160 piste(s) mesurée(s), 160 saine(s), 0 à surveiller, 0 critique(s) ou illisible(s).
CONTRÔLE APRÈS ÉCRITURE : 160/160 pistes saines
```

L'application passe alors à l'onglet « Qualité & alignement », qui affiche le verdict en gros caractères, sur fond coloré. Juste en dessous, une ligne « Contrôle après écriture : score moyen ... (EXCELLENT) sur 160 piste(s) lisible(s) » donne la note globale, de EXCELLENT à MAUVAIS ; plus le score est bas, meilleure est la lecture. Viennent ensuite un graphique, une barre par cylindre, et un tableau avec une ligne par piste. La colonne « État » y vaut « SAIN », « À SURVEILLER » ou « CRITIQUE » (« ILLISIBLE » pour une piste sans signal exploitable), avec la mention « (réécrite x1) » pour une piste réécrite une fois.

Interprétation du verdict :

| Verdict | Conduite à tenir |
|---|---|
| `CONTRÔLE APRÈS ÉCRITURE : 160/160 pistes saines` | La disquette est prête à l'emploi. |
| `... 160/160 pistes saines, après réécriture de 2 piste(s) en 1 passe(s)` | Deux pistes étaient faibles ; elles ont été réécrites et sont désormais saines. La disquette est en bon état. |
| `... 1 piste(s) encore faible(s) après 3 passe(s) de réécriture : 79.1  ->  support fatigué, réécrire sur une autre disquette` | Une piste reste faible malgré trois réécritures : la disquette est usée. Recommencez avec une autre disquette. |
| `... 90/160 pistes faibles, réécriture automatique non lancée (plus de la moitié des pistes)  ->  vérifier le format, la disquette et le lecteur` | Le nombre de pistes faibles est trop élevé pour un simple défaut de surface : vérifiez la disquette, le lecteur et le format de l'image. |

Les nombres de pistes de ces exemples sont illustratifs. Détails des mesures et des seuils : [Contrôle après écriture](Contrôle-après-écriture) et [Qualité et alignement](Qualité-et-alignement).

### Les fois suivantes

La calibration est enregistrée. Pour votre prochain ADF, et plus généralement pour toute image de la même famille, « Écriture lente » écrit immédiatement, sans fenêtre de calibration.

**Après une mise à jour de l'application.** Une calibration n'est réutilisée que par la version de Greaseweazle Studio qui l'a produite, car la méthode de mesure ou d'ajustement a pu changer entre deux versions. Au premier lancement d'une nouvelle version, les anciennes calibrations sont donc mises de côté, et le journal l'annonce tout en haut, avant la ligne de version. Par exemple, en venant de la version 12.0 :

```
Configuration sauvegardée avant l'abandon des anciennes calibrations : C:\greaseweazle-1.23\GreaseweazleGUI.json.calib-ancienne.bak
Calibrations d'une version précédente de Greaseweazle Studio (antérieure à 12.1) ignorées : courbes et profils calibrés remis aux valeurs d'origine. Le lecteur sera recalibré à la prochaine écriture qui en a besoin.
```

La première « Écriture lente » qui suit refait donc la calibration, avec la fenêtre d'avertissement décrite plus haut : gardez une disquette sacrifiée à portée de main. Le fichier `.bak` est une copie de sécurité de l'ancienne configuration (voir [Configuration et fichiers](Configuration-et-fichiers)).

**Après un changement de lecteur.** L'application ne sait pas identifier un lecteur : si vous en changez, refaites la calibration. Dans l'onglet « Écriture », cochez « Écriture lente », puis cliquez sur « Calibrer ». Vous pouvez aussi cliquer sur « Effacer les calibrations » : la prochaine écriture rapide ou lente déclenchera automatiquement une nouvelle calibration.

Le bouton « Calibrer » ouvre la même fenêtre d'avertissement, mais sans case à cocher, puisqu'aucune écriture ne suit : son dernier paragraphe indique « Insérez de préférence une disquette sacrifiée (vierge ou sans valeur), puis validez. ». Le compte à rebours de 120 secondes s'applique aussi ; faute de case, seule votre réponse l'interrompt. Insérez donc la disquette sacrifiée avant de cliquer sur « Calibrer », puis cliquez sur « Lancer la calibration ».

La [Restauration](Restaurer-une-disquette) va plus loin : dès qu'une calibration existe pour la famille de l'image, elle l'utilise telle quelle et ne la refait jamais, avec les courbes par tête si elles sont à jour, sinon la courbe commune aux deux têtes. Si cette calibration a été mesurée sous une autre lettre de lecteur, sur le contenu d'une image ou sans converger, la restauration se contente de le signaler : une ligne `Remarque sur cette calibration : ...` dans le journal, et l'étape « Calibrer le lecteur si nécessaire » en orange. Après un changement de lecteur, refaites donc la calibration avant de lancer une restauration : dans l'onglet « Écriture », choisissez dans « Image : » une image de la même famille, par exemple n'importe quel ADF de 880 Ko pour une disquette Amiga double densité, cochez « Écriture lente », puis cliquez sur « Calibrer ».

## Exemple B : sauvegarder une disquette en SCP, puis la convertir en ADF

**Objectif.** Vous disposez d'une disquette Amiga d'origine et souhaitez la préserver dans un fichier. Vous allez produire deux fichiers :

- un SCP, la copie du signal magnétique complet de chaque piste, pour l'archivage ;
- un ADF, les seuls secteurs de données, pour un émulateur Amiga ou pour réécrire la disquette ultérieurement.

### Lire la disquette en SCP

1. Protégez l'original en écriture : sur une 3,5 pouces, ouvrez la petite fenêtre du coin. Ainsi, même une erreur de manipulation ne pourra pas l'effacer.
2. Insérez-le dans le lecteur et vérifiez le « Lecteur : » du bandeau.
3. Dans l'onglet « Accueil », cliquez sur « Sauvegarder une disquette ». L'onglet « Lecture / Dump » s'ouvre.
4. Cliquez sur le bouton dossier, à droite du champ « Sortie : ». Dans la fenêtre d'enregistrement, conservez le type « Flux SCP (préservation) » et saisissez le nom `D:\Archives\Ma disquette.scp`.
5. Ensuite seulement, choisissez « Format : » `amiga.amigados`. En effet, le choix du fichier remet le format à `(auto)` pour un SCP. Avec un format, gw vérifie chaque secteur pendant la lecture et relit les pistes incomplètes.
6. Laissez « Tours : » à 5 : chaque piste est lue sur cinq rotations, ce qui est recommandé pour une archive en SCP. Laissez « Essais : » à 10 : une piste à laquelle il manque des secteurs est relue jusqu'à 10 fois. Laissez « Pistes : » vide (« vide = toutes »).
7. Cochez « Flux brut (--raw) ». Sans cette case, gw n'enregistrerait pas le signal lu, mais un flux recréé à partir des seuls secteurs décodés : une protection ou une piste illisible serait perdue. En cas d'oubli, le journal le signale par une ligne qui commence par `Lecture : flux avec un format, sans « Flux brut »`.
8. Cliquez sur « LIRE LA DISQUETTE ».

Le journal affiche :

```
>>> gw read --drive=A --revs=5 --retries=10 --raw --format=amiga.amigados "D:\Archives\Ma disquette.scp"
Reading c=0-79:h=0-1 revs=5
Format amiga.amigados
T0.0: AmigaDOS (11/11 sectors) from Raw Flux (...)
T0.1: AmigaDOS (11/11 sectors) from Raw Flux (...)
...
T79.1: AmigaDOS (11/11 sectors) from Raw Flux (...)
Cyl-> 0         1         2   ...
H. S: 0123456789012345678901234...
0. 0: .........................
...
1.10: .........................
Found 1760 sectors of 1760 (100%)
<<< Terminé (code retour : 0, ...)
```

| Élément | Signification |
|---|---|
| `--revs=5` | « Tours : » 5 rotations lues par piste. |
| `--retries=10` | « Essais : » jusqu'à 10 relectures d'une piste incomplète. |
| `--raw` | « Flux brut (--raw) » : enregistrer le flux réel, le signal tel qu'il sort de la tête. Sans `--raw`, gw enregistrerait un flux reconstitué à partir des secteurs décodés. |
| `--format=amiga.amigados` | Avec `--raw`, le format ne sert qu'à contrôler les secteurs et à relire les pistes incomplètes : le fichier reste un flux complet. |
| `Reading c=0-79:h=0-1 revs=5` | gw lit les cylindres 0 à 79, sur les deux têtes, 5 tours par piste. |
| `T0.0: AmigaDOS (11/11 sectors) from Raw Flux (...)` | Piste 0.0 : les 11 secteurs AmigaDOS ont été trouvés dans le flux lu. |
| Le tableau `Cyl->` / `H. S:` | Une ligne par face et par numéro de secteur (`0. 0:` = tête 0, secteur 0), une colonne par cylindre : `.` = secteur lu, `X` = secteur manquant. |
| `Found 1760 sectors of 1760 (100%)` | Le bilan : 80 cylindres × 2 faces × 11 secteurs = 1 760 secteurs, tous lus. |

Si une piste pose problème, le journal affiche par exemple :

```
T40.1: AmigaDOS (10/11 sectors) from Raw Flux (...)
T40.1: AmigaDOS (10/11 sectors) from Raw Flux (...) (Retry #1.1)
...
T40.1: Giving up: 1 sectors missing
```

gw a relu la piste 40.1 jusqu'à 10 fois sans retrouver un secteur. Le bilan devient `Found 1759 sectors of 1760 (99%)` et le tableau montre un `X` dans la colonne du cylindre 40. Le SCP contient néanmoins tout ce qui a été lu, y compris les relectures, ajoutées après les premiers tours de la piste ; la plupart des logiciels ne lisent que ces premiers tours. Nettoyez les têtes du lecteur et relancez, ou essayez un autre lecteur. Pour une disquette protégée contre la copie, des secteurs « manquants » sur certaines pistes sont normaux : conservez le SCP et, pour en faire une copie, utilisez la [Restauration](Restaurer-une-disquette) en mode « Copie exacte du flux ».

### Convertir le SCP en ADF

La conversion s'effectue dans l'onglet « Conversion », qui n'est visible qu'en mode expert.

1. Cochez « Mode expert » dans le bandeau. Cinq onglets apparaissent : « Conversion », « Comparaison », « Outils », « Délais » et « Commande libre ».
2. Ouvrez l'onglet « Conversion ».
3. Cliquez sur le bouton dossier à droite de « Source : » et sélectionnez `D:\Archives\Ma disquette.scp`.
4. Cliquez sur le bouton dossier à droite de « Destination : », choisissez le type ADF et saisissez `D:\Archives\Ma disquette.adf`. Le « Format : » se remplit automatiquement avec `amiga.amigados`. Si vous saisissez le nom manuellement, choisissez vous-même ce format : il est nécessaire pour passer d'un flux à des secteurs.
5. Laissez « Pistes : » vide et cliquez sur « CONVERTIR ».

```
>>> gw convert --format=amiga.amigados "D:\Archives\Ma disquette.scp" "D:\Archives\Ma disquette.adf"
Format amiga.amigados
Converting c=0-79:h=0-1 -> c=0-79:h=0-1
T0.0: AmigaDOS (11/11 sectors) from Raw Flux (...)
...
Found 1760 sectors of 1760 (100%)
<<< Terminé (code retour : 0, ...)
```

La conversion n'utilise pas le lecteur : la commande ne comporte pas de `--drive`. gw décode les secteurs AmigaDOS de chaque piste du SCP (`Converting c=0-79:h=0-1 -> c=0-79:h=0-1` : cylindres 0 à 79, deux faces, dans le fichier d'entrée comme dans celui de sortie). L'ADF obtenu fait 901 120 octets.

### Pourquoi garder les deux fichiers

| Fichier | Avantages | Limites |
|---|---|---|
| `Ma disquette.scp` | La copie la plus complète : le signal de chaque piste sur plusieurs tours, y compris les pistes hors format et les protections contre la copie. Il peut être reconverti plus tard, ou réécrit sur une disquette. | Plus volumineux, et pas forcément lu par un émulateur. |
| `Ma disquette.adf` | Compact et universel : c'est le format attendu par les émulateurs Amiga, et la Bibliothèque l'écrit avec « Écriture lente », comme dans l'exemple A. | Il ne contient que les 1 760 secteurs standard : une protection contre la copie y est perdue. |

Conservez le SCP comme archive et utilisez l'ADF au quotidien. Si l'ADF présente un problème, vous pourrez toujours en produire un nouveau à partir du SCP, sans relire la disquette d'origine.

Pour gagner du temps lorsqu'aucune archive n'est nécessaire, vous pouvez aussi lire directement en ADF : choisissez le type « ADF (AmigaDOS) » dans « Sortie : », et le format `amiga.amigados` se remplit automatiquement. Voir [Sauvegarder, convertir, comparer](Autres-onglets).

## Régler le jitter et revoir la courbe de calibration

La dernière ligne de cartes de l'onglet « Accueil », visible sur la capture en haut de page, donne accès à deux outils utiles une fois les premières écritures faites.

### La carte « Régler le jitter »

Le jitter mesure la dispersion des intervalles entre les transitions magnétiques d'une piste, en nanosecondes : plus il est faible, plus la piste est nette. Avec les erreurs, les trous et la stabilité, il fixe l'état de chaque piste : SAIN, À SURVEILLER ou CRITIQUE. La carte, « Choisir le jitter maximal d'une piste saine : plus il est strict, plus l'écriture lente réécrit de pistes. », ouvre la fenêtre « Réglage du jitter », qui commence par rappeler ces explications.

![La fenêtre Réglage du jitter](images/reglage-jitter.png)

| Élément | Rôle |
|---|---|
| « Préréglage : » | « Standard (120 / 250 ns) », la valeur d'origine, « Strict (90 / 180 ns) », « Très strict (70 / 140 ns) » ou « Personnalisé ». Un préréglage remplit les deux champs suivants ; des valeurs saisies à la main affichent « Personnalisé ». |
| « SAIN si le jitter est inférieur à : » | Le premier seuil, de 30 à 300 ns. |
| « À SURVEILLER s'il est inférieur à : » | Le second seuil, de 40 à 600 ns. Au-delà, la piste est CRITIQUE. Il doit dépasser le premier d'au moins 10 ns, sinon « Enregistrer » est refusé avec le message « Le seuil À SURVEILLER doit dépasser le seuil SAIN d'au moins 10 ns. ». |
| « Valeurs par défaut » | Revient au préréglage Standard. |
| « Enregistrer » | Applique et enregistre les seuils. Le journal le confirme, par exemple `Réglage du jitter : SAIN sous 90 ns, À SURVEILLER sous 180 ns, CRITIQUE au-delà (prochaines mesures).` |
| « Annuler » | Ferme la fenêtre sans rien changer. |

Les nouveaux seuils valent pour les mesures suivantes : états et couleurs de la colonne « Jitter » de l'onglet « Qualité & alignement », choix des pistes à réécrire après une écriture lente, contrôle de la copie lors d'une restauration. Un réglage plus strict fait réécrire davantage de pistes, donc davantage d'écritures sur la disquette. Deux jugements gardent toujours les seuils Standard : celui de la disquette d'origine pendant une restauration, et le garde-fou qui renonce aux réécritures quand plus de la moitié des pistes sont faibles. Pour débuter, gardez « Standard ». Pendant une opération, la carte est refusée : « Opération en cours : modifiez le réglage du jitter une fois l'opération terminée. »

### La carte « Courbe de calibration »

La carte, « Afficher la courbe de précompensation mesurée par la dernière calibration. », ouvre la fenêtre de la courbe la plus récente, standard ou long track, avec les courbes par tête si elles sont à jour, sans passer par l'onglet « Écriture ». La courbe peut monter puis redescendre, quand le lecteur le demande : un trait vertical en pointillés marque chaque changement de sens (légende « changement de sens »), et un cylindre écarté de la courbe parce qu'il s'éloigne nettement de ses voisins est marqué d'une croix (légende « isolée »). La lecture de cette fenêtre est expliquée dans [Précompensation et calibration](Précompensation-et-calibration).

Tant qu'aucune calibration n'existe, par exemple au premier lancement ou juste après une mise à jour, la carte affiche une fenêtre « Courbe de calibration » : « Aucune calibration enregistrée. », puis « La courbe apparaît après une première calibration : bouton « Calibrer » de l'onglet Écriture, ou première écriture depuis la Bibliothèque. »

## Aide et mode expert

- **Aide.** La touche F1 ou le bouton « Aide » du bandeau ouvrent dans votre navigateur la page de ce wiki qui correspond à l'onglet affiché. Depuis « Accueil », ils ouvrent cette page ; la carte « Guide pas à pas » y mène également.
- **Mode expert.** Lorsqu'il est décoché, l'application n'affiche que les six onglets du quotidien : « Accueil », « Restauration », « Bibliothèque », « Écriture », « Lecture / Dump » et « Qualité & alignement ». Lorsqu'il est coché, elle ajoute « Conversion », « Comparaison », « Outils », « Délais » et « Commande libre ». Le choix est enregistré. Si une fonction a besoin d'un onglet masqué, le mode expert s'active automatiquement.

## En cas de problème

- **Le bandeau affiche « gw.exe introuvable ».** L'application n'est pas dans le même dossier que `gw.exe`. Déplacez-la : voir [Installation](Installation).
- **`gw info` répond `Not found`.** La carte n'est pas détectée. Vérifiez le câble USB, essayez un autre port USB, puis relancez le test. Si plusieurs cartes sont branchées ou si la détection échoue, relevez le numéro du port de la carte dans le Gestionnaire de périphériques de Windows et saisissez-le dans « COM : ».
- **Le journal affiche `Aucun lecteur détecté : ...`.** Aucun lecteur n'a répondu à la recherche du démarrage ou de « Tester le Greaseweazle ». Vérifiez l'alimentation du lecteur, la nappe et son sens, puis le type de nappe, comme indiqué à l'étape 3, puis cliquez sur « Tester le Greaseweazle ». Au démarrage suivant, seul le lecteur mémorisé est essayé, ce que le journal rappelle : c'est voulu, la carte « Tester le Greaseweazle » essaie toujours tous les lecteurs.
- **Le journal affiche `Détection des lecteurs interrompue : ...`.** gw n'a pas pu interroger la carte : elle n'est pas branchée, ou le port saisi dans « COM : » est incorrect ou déjà utilisé. Branchez la carte, videz « COM : », puis cliquez sur « Tester le Greaseweazle ».
- **Le journal affiche par exemple `Lecteur 3 : non pris en charge par cette carte (ligne de sélection absente).`** Votre modèle de carte ne câble pas la ligne de sélection de ce lecteur : la recherche le saute. Aucune action n'est nécessaire.
- **Le lecteur ne tourne pas, ou gw affiche `Command Failed: ...: No Index` ou `Command Failed: ...: Track 0 not found`.** La carte ne détecte pas la rotation de la disquette, ou le lecteur ne répond pas. Vérifiez qu'une disquette est insérée, que le lecteur est alimenté, que la nappe est correctement enfoncée et dans le bon sens, et que le « Lecteur : » correspond à votre nappe : « A » ou « B » avec torsade, « 0 », « 1 », « 2 » ou « 3 » sans. Si l'application a retenu « A » ou « B » alors que votre lecteur est un lecteur Amiga ou Shugart sur nappe droite, réglé en DS2 ou DS1, choisissez vous-même « 2 » ou « 1 » (voir l'étape 3). En mode expert, le bouton « Mesurer la vitesse (rpm) » de l'onglet « Outils » vérifie la rotation : un lecteur 3,5 pouces tourne à 300 tours par minute, et gw affiche une ligne `Rate: ... rpm ; Period: ... ms`.
- **L'écriture s'arrête immédiatement avec `Command Failed: ...: Disk is Write Protected`.** La disquette est protégée en écriture. L'application ajoute une ligne `ERREUR : opération incomplète, ...`. Fermez la fenêtre de protection et relancez l'écriture.
- **gw termine par `** FATAL ERROR:` juste après les lignes de `gw info`.** Si `Port:` et `Model:` sont affichés, la carte fonctionne : l'erreur provient de la recherche en ligne du dernier firmware, par exemple en l'absence de connexion Internet.
- **La fenêtre d'avertissement de calibration s'est validée seule pendant votre absence.** Le journal affiche `Calibration : avertissement validé automatiquement après 120 s sans réponse.` La calibration a utilisé la disquette insérée. Depuis la Bibliothèque, c'est la disquette à écrire : rien n'est perdu, le jeu y est écrit ensuite normalement ; elle a seulement reçu les passes de calibration en plus. En restauration, c'est de même la disquette de destination, qui reçoit ensuite la copie. Après « Calibrer », c'est la disquette qui se trouvait dans le lecteur : ses cylindres de test sont écrasés. Pour l'éviter, restez devant l'écran lorsque vous lancez une écriture sur un lecteur pas encore calibré, cochez la case dès l'ouverture de la fenêtre si vous voulez changer de disquette, et insérez toujours la disquette sacrifiée avant de cliquer sur « Calibrer ».
- **Le journal affiche `Écriture annulée : la disquette à écrire n'a pas été remise après la calibration.`** Vous avez cliqué sur « Annuler », appuyé sur Échap ou fermé la fenêtre « Calibration terminée. » qui suit une calibration sur une disquette sacrifiée. La calibration est enregistrée ; seule l'écriture n'a pas eu lieu. Insérez la disquette à écrire, revenez à l'onglet « Bibliothèque » et cliquez de nouveau sur « Écriture lente » : le jeu est écrit sans nouvelle calibration.
- **Le journal affiche `Calibration : remise de la disquette validée automatiquement après 120 s sans réponse.`** La fenêtre « Calibration terminée. » est restée 120 secondes sans réponse : l'image a été écrite sur la disquette qui se trouvait dans le lecteur. Si c'était encore la disquette sacrifiée, elle contient maintenant le jeu. Insérez la disquette à écrire et cliquez de nouveau sur « Écriture lente » : la calibration est enregistrée, le jeu est écrit sans nouvelle calibration.
- **Le journal affiche `Écriture annulée : résultat de calibration refusé.`** Vous avez répondu « Arrêter » à la fenêtre qui signale une calibration au résultat douteux. Rien n'a été écrit, et la calibration précédente est rétablie : après une première calibration, il n'y en a toujours aucune, et un nouveau clic sur « Écriture lente » recalibre. Pour obtenir une meilleure courbe, refaites d'abord la calibration avec le bouton « Calibrer » de l'onglet « Écriture », en test fin ou sur une autre disquette sacrifiée : voir [Précompensation et calibration](Précompensation-et-calibration).
- **Le journal affiche `Écriture annulée : la calibration n'a pas été lancée.`** Le plus souvent, vous avez cliqué sur « Annuler », appuyé sur Échap ou fermé la fenêtre d'avertissement par sa croix. Rien n'a été écrit sur la disquette : cliquez de nouveau sur « Écriture lente » dans l'onglet « Bibliothèque » quand vous êtes prêt.

D'autres cas sont décrits dans le [Dépannage](Dépannage).

## Détails techniques

- **Carte « Tester le Greaseweazle ».** Lance `gw info`, avec `--device=<port>` si « COM : » est rempli : c'est la même commande que le bouton « Tester la carte (info) » de l'onglet « Outils », qui, lui, s'arrête là. Si `gw info` se termine avec le code 0, la carte enchaîne la détection complète des lecteurs (`Start-DriveDetect 'full'`) : les six lecteurs sont essayés, puis `Lecteur(s) détecté(s) : ...` liste ceux qui ont répondu. Avec gw 1.23, `gw info` sort avec le code 0 quand aucune carte n'est trouvée (`Not found`). Il interroge ensuite l'API GitHub pour connaître le dernier firmware ; sans réseau, l'exception est affichée par gw sous la forme `** FATAL ERROR:` et le code retour vaut 1 : la suite d'étapes s'arrête alors avant la détection.
- **Détection des lecteurs au démarrage.** Lancée une seconde après l'affichage de la fenêtre si `gw.exe` est présent et qu'aucune opération n'est en cours (`Start-DriveDetect 'auto'`). Chaque sonde est `gw seek --drive=<lecteur> [--device=<port>] 0`, sans ligne `>>>` ni sortie de gw dans le journal, et sans enregistrement de la configuration. Ordre : lecteur mémorisé (`global.drive`), puis A, B, 0, 1, 2, 3 ; arrêt au premier qui répond avec le code 0, sans `Command Failed`, `FATAL` ni `Track 0` dans sa sortie. `Invalid unit number` : lecteur sauté avec un message. Toute autre erreur que `Track 0 not found` ou `Track0 signal` interrompt la détection (`Détection des lecteurs interrompue : ...`). A et 2, B et 1 partagent une ligne de sélection : une seule entrée par paire est retenue, la lettre A ou B, sauf si le lecteur mémorisé était 2 ou 1, ou si la lettre préférée a été sondée sans répondre alors que l'autre a répondu ; le message `A et 2 utilisent la même ligne de sélection : ...` n'est écrit que par la détection complète. Si aucun lecteur ne répond, `global.detectNone` est enregistré à `true` : au démarrage suivant, seul le lecteur mémorisé est sondé. « Arrêter » abandonne la détection. Chaque lecteur absent prend environ 2,6 s, le temps que le firmware renonce à trouver la piste 0.
- **Journal.** Chaque commande est précédée de `>>>` et suivie de `<<< Terminé (code retour : N, durée s, nombre ligne(s) reçues)`. « Chrono » ajoute l'option globale `--time` devant l'action ; gw imprime alors `Time elapsed: ... seconds`.
- **« Écriture lente » de la Bibliothèque.** Image entière : `c=` et `h=` sont retirés du champ « Pistes », `step`, `h0.off`, `h1.off` et `hswap` y sont conservés. Profil Auto, pré-effacement, effacement des pistes vides, vérification gw, 10 essais, tête 0 puis tête 1, contrôle de toutes les pistes, 3 passes de réécriture. Pour un ADF, le format est `amiga.amigados`, ou `amiga.amigados_hd` pour un ADF haute densité reconnu à sa taille. Si le nombre de faces de l'image est inconnu, « Effacer les pistes vides » est décoché. Une image secteur brute (IMG, IMA, ST, DSK sans signature CPC) exige d'abord un format choisi dans l'onglet « Écriture ». Voir [Écriture lente](Écriture-lente).
- **Calibration automatique.** En écriture lente, elle est lancée si les courbes par tête de la famille manquent, ont été mesurées sur le contenu d'une image avant le motif de test, ou sont antérieures à la dernière calibration commune. Les courbes produites par une autre version de Greaseweazle Studio, ou par un autre algorithme de calibration, sont abandonnées dès le chargement de la configuration (`Load-Config`) : elles comptent donc comme manquantes. Elle suit le mode choisi dans la liste « Calibration précomp : » de l'onglet « Écriture » : « Test standard : 1 cylindre sur 10 » par défaut, ou « Test fin : tous les cylindres », un quart d'heure environ. Une calibration annulée dans la fenêtre d'avertissement, interrompue ou sans mesure exploitable annule l'écriture : `Écriture annulée : la calibration n'a pas été lancée.`, `Écriture annulée : calibration interrompue.` ou `Écriture annulée : calibration sans mesure exploitable.`. Pas de calibration automatique pour un flux SCP ou RAW, une image haute densité, avec « Secteurs durs » ou « TG43 », ni pour une image dont la densité n'est pas établie : l'écriture se fait avec le profil courant. La restauration, elle, ne refait jamais une calibration existante (fonction `Get-RestoreCalibInfo`) : voir [Restaurer une disquette](Restaurer-une-disquette). Voir [Formats et limites](Formats-et-limites).
- **Avertissement avant calibration.** Toute calibration, qu'elle vienne de « Calibrer », d'« Écriture rapide » ou « Écriture lente » de la Bibliothèque ou d'une restauration, passe par la fenêtre « Calibration precomp » (fonction `Show-CalibConfirm`, appelée par `Start-PrecompCalib`) : description de la calibration, avertissement d'usure avec le nombre de passes prévues, puis, si une écriture suit, la case « J'ai inséré une disquette sacrifiée : me redemander ... après la calibration » (« la disquette à écrire » depuis la Bibliothèque, « la disquette de destination » en restauration). Boutons « Lancer la calibration » (Entrée) et « Annuler » (Échap ou croix). Sans réponse, la calibration est validée au bout de 120 s (journal `Calibration : avertissement validé automatiquement après 120 s sans réponse.`) ; une validation automatique ne coche jamais la case, la calibration utilise donc la disquette insérée. Le premier changement d'état de la case arrête le décompte : le gestionnaire `CheckedChanged` n'agit que tant que le minuteur tourne. La case étant décochée à l'ouverture, ce premier changement est toujours un cochage : la ligne affiche alors « Compte à rebours arrêté : insérez la disquette sacrifiée, puis cliquez sur « Lancer la calibration ». », et le texte prévu pour une case décochée (« Compte à rebours arrêté : cliquez sur « Lancer la calibration » pour calibrer avec la disquette insérée. ») n'apparaît pas en pratique ; décocher ensuite la case ne relance pas le décompte. Case cochée : journal `Calibration sur une disquette sacrifiée : la disquette à écrire sera redemandée avant l'écriture.`, puis, à la fin de la calibration, fenêtre « Calibration precomp » (`Show-TimedConfirm`, boutons « Écrire l'image » et « Annuler ») avec le même compte à rebours de 120 s, sans case ; sans réponse, l'image est écrite sur la disquette insérée (`Calibration : remise de la disquette validée automatiquement après 120 s sans réponse.`) ; « Annuler » : `Écriture annulée : la disquette à écrire n'a pas été remise après la calibration.`, la calibration restant enregistrée. En restauration, l'étape « Changer de disquette » revient à la place de cette fenêtre (`Enter-RestoreSwapBack`) ; sans réponse au bout de 120 s, la restauration reprend seule (`Restauration : reprise automatique après 120 s sans réponse.`), et la destination est de nouveau vérifiée avant l'écriture : l'original reste refusé.
- **Résultat douteux.** Si au moins une unité de calibration (la courbe commune, ou l'une des deux têtes) garde des cylindres non convergés, au plafond de 300 ns, au plancher de 0 ns ou éloignés de la courbe de plus de 15 ns et de trois incertitudes, `Complete-PrecompCalib` ouvre la fenêtre de décision (`Show-CalibReview`) avant la demande de remise de la disquette, que l'écriture suive ou non. Elle n'a pas de délai. Avant une écriture : « Écrire l'image » (`Calibration : résultat accepté malgré les réserves.`) ou « Arrêter » (`Écriture annulée : résultat de calibration refusé.`, calibration précédente rétablie ; en restauration, arrêt avec la raison « résultat de calibration refusé »). Après « Calibrer » : « Conserver la courbe » ou « Abandonner la courbe ». La touche Échap ferme la fenêtre comme la croix : « Arrêter » avant une écriture, « Conserver la courbe » sinon. Les points isolés ne comptent pas.
- **Commandes de l'écriture lente.** Options communes aux deux commandes : `--drive`, `--device` si « COM : » est rempli, `--pre-erase`, `--erase-empty`, `--no-verify` s'il est coché, `--retries`, puis les options de format et de lecteur (`--reverse`, `--hard-sectors`, `--gen-tg43`, `--format`, `--densel`, `--fake-index`, `--diskdefs`). Chaque commande ajoute ensuite `--precomp` avec le profil de sa tête, si le champ de cette tête est rempli, et `--tracks` restreint à cette tête.
- **Écriture incomplète.** Si gw s'arrête avec le code 0 sans imprimer de ligne de bilan (`All tracks verified`, `N tracks verified; ...` ou `No tracks verified ...`), l'application signale une opération incomplète et n'enchaîne aucune étape.
- **Contrôle après écriture.** Relecture `gw read --revs=3` des pistes que gw a réellement écrites, dans des fichiers `check-r<passe>-<n>.scp` du dossier temporaire `%TEMP%\GreaseweazleGUI`. Les pistes à deux faces sont regroupées en `c=...:h=0-1`. Voir [Contrôle après écriture](Contrôle-après-écriture).
- **Lecture / Dump.** « Flux brut (--raw) » reste au choix de l'utilisateur : rien n'est ajouté d'office. Pour une sortie `.scp` ou `.raw` avec un format et sans « Flux brut », le journal avertit que gw enregistre un flux reconstitué à partir des secteurs décodés, sans conserver telles quelles les pistes protégées ou illisibles ; avec « Flux brut », le flux réel est gardé et le format sert au contrôle des secteurs et aux relectures. Pour une image secteur (`.adf`, `.img`, `.ima`, `.st`, `.dsk`), `--raw` est ignoré, car gw le refuse. Choisir un fichier `.adf` avec le bouton dossier remplit le format `amiga.amigados` ; tout autre type remet le format à `(auto)`. Sans format, gw lit les cylindres 0 à 81 (`Reading c=0-81:h=0-1 revs=5`) sans contrôle des secteurs, une ligne `T0.0: Raw Flux (...)` par piste. Avec un format, « Essais » est le nombre de relectures d'une piste incomplète ; l'onglet ne transmet pas `--seek-retries`, gw fait donc une seule série de relectures. Avec `--raw`, le flux de chaque relecture est ajouté à celui de la piste dans le SCP, après les premiers tours ; la plupart des logiciels ne lisent que les premiers tours. Valeurs par défaut : lecteur A, 5 tours, 10 essais.
- **Conversion.** `gw convert [--format=...] [--tracks=...] "source" "destination"`, sans `--drive` ni `--device`. Le format est rempli quand la destination `.adf` est choisie avec le bouton dossier.
- **Mode expert.** Enregistré dans la section `ui` du fichier de configuration. Une configuration d'une version précédente, sans section `ui`, active le mode expert pour ne rien changer aux habitudes ; une première installation démarre sans.
- **Aide en ligne.** Page ouverte par F1 ou « Aide » selon l'onglet : Accueil → Premiers-pas, Restauration → Restaurer-une-disquette, Écriture → Écriture, Qualité & alignement → Qualité-et-alignement, tous les autres onglets → Autres-onglets.
