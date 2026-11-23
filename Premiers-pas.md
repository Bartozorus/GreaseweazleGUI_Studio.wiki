# Premiers pas

Cette page vous guide pour le premier lancement de Greaseweazle Studio, puis pour deux opérations complètes. Vous vérifiez d'abord que l'application trouve `gw.exe` et la carte, et vous choisissez votre lecteur. L'exemple A écrit un jeu Amiga sur une disquette, l'exemple B sauvegarde une disquette dans un fichier. La première écriture commence par une calibration du lecteur, qui réécrit plusieurs fois des pistes de test : lisez l'exemple A avant de choisir la disquette.

## Avant de commencer

- L'application installée dans le dossier de `gw.exe` : voir [Installation](Installation).
- La carte Greaseweazle branchée en USB, le lecteur relié par sa nappe et alimenté.
- Pour l'exemple A : une disquette vierge ou sans valeur et, si possible, une seconde disquette sans aucune valeur pour la calibration, la [disquette sacrifiée](Glossaire).
- Pour l'exemple B : la disquette à sauvegarder.

Les termes techniques (piste, cylindre, flux, précompensation) sont définis dans le [Glossaire](Glossaire).

![L'onglet Accueil au premier lancement](images/accueil.png)

*L'onglet « Accueil » et ses dix cartes, « Lecteur : » sur `A`. Le journal, affiché en bas de la fenêtre au premier lancement, est masqué sur cette capture.*

## Pas à pas : le premier lancement

### 1. Vérifier le bandeau

Le bandeau est la bande bleue en haut de la fenêtre. Sa partie droite regroupe les réglages communs à tous les onglets.

| Élément | Ce qu'il faut savoir |
|---|---|
| « gw.exe prêt », précédé d'un point vert | L'application a trouvé `gw.exe`. Le survol de la mention affiche son chemin. « gw.exe introuvable », en rouge : l'application n'est pas dans le dossier de `gw.exe`, reprenez l'[Installation](Installation). |
| « Lecteur : » | « A » ou « B » sur une nappe de PC avec torsade (twist), « 0 » à « 3 » sur une nappe droite, typique d'un lecteur Amiga, ou le nom d'un lecteur enregistré. Choisissez-le vous-même : l'application ne reconnaît pas le lecteur branché (étape 3). |
| « Lecteurs… » | Ouvre la fenêtre « Lecteurs », où vous nommez vos lecteurs et indiquez leur connexion : voir [Lecteurs](Autres-onglets#lecteurs). |
| « COM : » | Laissez-le vide (texte gris « auto ») : la carte est détectée automatiquement. Saisissez un port, par exemple `COM3`, seulement si la détection échoue ou si plusieurs cartes sont branchées. |
| « Chrono » | Facultatif : gw affiche le temps écoulé à la fin de chaque commande (option `--time`). |
| « Mode expert » | Décoché à la première installation : seuls six onglets sont affichés (voir [Aide et mode expert](#aide-et-mode-expert)). |
| « Aide » | Ouvre la page de ce wiki qui correspond à l'onglet affiché, comme la touche F1. |

Les infobulles restent affichées 30 secondes, et les champs vides indiquent en gris ce qu'ils attendent.

### 2. Lire le journal

Le journal est la grande zone de texte en bas de la fenêtre : l'application y note tout ce qu'elle fait. Au premier lancement, il commence ainsi :

```
Greaseweazle Studio v...
Répertoire  : C:\greaseweazle-1.23
gw.exe      : trouvé
Config      : aucune, valeurs par défaut
Extraction  : ...
Index       : ...
```

Si `gw.exe` manque, la troisième ligne devient `gw.exe      : ABSENT - placez ce script dans le répertoire de gw.exe`. Aux lancements suivants, la quatrième indique `Config      : chargée depuis GreaseweazleGUI.json`. « Extraction » est le dossier temporaire de l'application, où elle extrait par exemple les images des archives ZIP. « Index » est le dossier de l'index de la Bibliothèque. Après une mise à jour, des lignes sur vos réglages et vos calibrations peuvent précéder la version, par exemple quand le calcul de calibration change (voir [Les fois suivantes](#les-fois-suivantes)). Une borne de précompensation réglée à une autre valeur que 400 ns, ou une valeur invalide du fichier de configuration, y est aussi signalée : voir [Configuration et fichiers](Configuration-et-fichiers#régler-la-borne-de-précompensation).

Sous le journal, une barre de boutons agit sur l'opération en cours et les réglages :

- « Arrêter » interrompt la commande gw en cours et les étapes prévues ensuite.
- « Passer le préchauffage » n'apparaît que pendant un préchauffage du lecteur, à la place de « Enregistrer » et « Réinitialiser ». Il termine le préchauffage après la lecture en cours, et l'opération continue (voir [La première fois : la calibration](#la-première-fois--la-calibration)).
- « Masquer journal » replie le journal, « Vider » l'efface, « Exporter » l'enregistre dans un fichier texte, utile pour une demande d'assistance. Depuis la 12.11, le fichier exporté commence par deux lignes : la version, la date et les calculs, puis le lecteur du bandeau et son lecteur cible. Le journal garde 400 000 caractères au plus ; quand son début est retiré, sa première ligne le dit, en orange.
- « Enregistrer » sauvegarde aussitôt les réglages. Ils sont de toute façon enregistrés avant chaque commande gw et à la fermeture.
- « Réinitialiser » remet les réglages de l'interface à leurs valeurs par défaut, après confirmation, sans toucher à vos lecteurs ni à leurs calibrations.

### 3. Choisir le lecteur

Depuis la 12.11, l'application ne cherche plus le lecteur au démarrage : elle reprend celui que vous avez choisi la fois précédente, « A » au premier lancement ; sur une connexion qui porte des lecteurs nommés, le dernier lecteur nommé choisi sur elle, à défaut le premier enregistré. Elle ne peut pas reconnaître le lecteur branché. Choisissez-le vous-même dans la liste « Lecteur : » du bandeau :

- **« A » ou « B »** pour un lecteur de PC sur une nappe avec torsade, « A » après la torsade ;
- **« 0 » à « 3 »** pour un lecteur sur une nappe droite, typique d'un lecteur Amiga.

**Les paires A et 2, B et 1** utilisent le même fil de la nappe. Pour un lecteur de PC, gardez « A » (ou « B »). Pour un lecteur Amiga ou Shugart réglé en DS2 (ou DS1) sur une nappe droite, choisissez « 2 » (ou « 1 ») : voir [Installation](Installation).

**Plusieurs lecteurs.** Si vous branchez tour à tour plusieurs lecteurs sur la même connexion, donnez un nom à chacun avec le bouton « Lecteurs… » du bandeau : chacun garde ses calibrations, et la liste « Lecteur : » propose leurs noms. Voir [Lecteurs](Autres-onglets#lecteurs).

Pour savoir quelles connexions répondent, cliquez sur la carte « Tester le Greaseweazle » (étape 4).

### 4. Tester la carte

1. Branchez la carte sur un port USB. Aucune disquette n'est nécessaire, mais le lecteur doit être branché et alimenté.
2. Dans l'onglet « Accueil », cliquez sur la carte « Tester le Greaseweazle ».
3. Lisez le journal : la réponse de `gw info`, puis les connexions qui répondent. La carte demande à chaque connexion de ramener la tête du lecteur au cylindre 0 (`gw seek`), sans faire tourner le moteur ni rien écrire : une disquette insérée ne risque rien.

Exemple avec une carte V4.1 sur le port COM3 et un lecteur de PC branché après la torsade :

```
>>> gw info
Host Tools: 1.23
Device:
  Port:     COM3
  Model:    Greaseweazle V4.1
  Firmware: ...
  ...
<<< Terminé (code retour : 0, ...)

Détection des lecteurs : recherche de la piste 0 sur A, B, 0, 1, 2, 3 (gw seek : la tête se déplace, sans rotation ni écriture).
A et 2 utilisent la même ligne de sélection : la détection ne peut pas les distinguer (A ou B : nappe PC avec twist ; 0 à 3 : nappe droite).
Connexions qui répondent : A.
```

Chaque commande lancée apparaît ainsi après `>>>`. Avec un port saisi dans « COM : », celle-ci devient `gw info --device=COM3`. `Port:`, `Model:` et `Firmware:` donnent le port attribué par Windows, le modèle de carte et la version de son firmware. La mention `(Bootloader)` signale une carte en mode mise à jour. Le code retour 0 signifie « sans erreur ». `Connexions qui répondent : A.` liste les connexions où un lecteur a répondu. Le test ne change pas le lecteur du bandeau : si la connexion de ce lecteur ne répond pas, une ligne le dit, « La connexion … du lecteur du bandeau ne répond pas. … », et c'est à vous de choisir le bon lecteur dans « Lecteur : ».

- **Aucun lecteur ne répond.** Le journal affiche `Aucun lecteur détecté : vérifiez l'alimentation du lecteur, la nappe et son sens, puis le type de nappe (A ou B : nappe PC avec twist ; 0 à 3 : nappe droite).` Vérifiez ces points dans cet ordre : le fil de couleur de la nappe va du côté de la broche 1, sur la carte comme sur le lecteur (voir [Installation](Installation)), puis relancez le test.
- **La carte ne répond pas.** Si la carte n'est pas trouvée, gw affiche `Device:` puis `  Not found`. Le code retour vaut quand même 0 : seule la ligne `Not found` fait foi. La recherche des connexions s'arrête alors sur `Détection des lecteurs interrompue : …`.

gw vérifie aussi en ligne si un firmware plus récent existe, et l'annonce par `*** New firmware version ... is available`. Cette mise à jour n'est pas nécessaire pour commencer. Elle se fait en mode expert, avec le bouton « Mise à jour firmware » de l'onglet « Outils ». Sans accès à Internet, gw termine par `** FATAL ERROR:` avec le code 1. L'application n'enchaîne alors pas la recherche des connexions (`Séquence interrompue : gw a retourné une erreur.`) : vérifiez « Lecteur : » vous-même.

## Exemple A : écrire un jeu Amiga avec « Écriture lente »

Vous avez un jeu Amiga sous forme de fichier ADF, `D:\Amiga\Jeux\Mon jeu.adf`, et voulez une disquette qui fonctionne sur un véritable Amiga. Un ADF contient les secteurs d'une disquette Amiga double densité : 80 cylindres, 2 faces, 11 secteurs de 512 octets par piste, soit 901 120 octets. Une piste se note `cylindre.tête`, par exemple `40.1`.

La Bibliothèque propose deux boutons d'écriture :

| Bouton | Ce qu'il fait |
|---|---|
| « Écriture rapide » | Écrit les deux faces en une passe, avec une précompensation commune aux deux têtes. gw relit chaque piste juste après l'avoir écrite, sans contrôle complet à la fin. |
| « Écriture lente » | Écrit la tête 0, puis la tête 1, chacune avec sa propre précompensation. Toutes les pistes sont ensuite relues et mesurées, et les pistes faibles réécrites, en 3 passes au plus. C'est le meilleur choix pour une disquette qui doit fonctionner. |

La précompensation est un léger décalage volontaire des impulsions écrites, qui compense leur tendance à glisser, plus forte vers le centre du disque. Sa bonne valeur dépend du lecteur : l'application la mesure lors de la première écriture, c'est la calibration. Voir [Précompensation et calibration](Précompensation-et-calibration) et [Écriture lente](Écriture-lente).

### Préparer la disquette

1. Prenez une disquette 3,5 pouces vierge ou sans valeur, de préférence double densité (DD). Tout son contenu sera remplacé.
2. Vérifiez qu'elle n'est pas protégée en écriture : la petite fenêtre du coin doit être fermée.
3. Insérez-la, puis vérifiez que « Lecteur : » indique le lecteur branché.
4. Gardez à portée de main la disquette sacrifiée, si vous en avez une.

### Choisir l'image dans la Bibliothèque

1. Dans l'onglet « Accueil », cliquez sur « Écrire une image sur une disquette » : l'onglet « Bibliothèque » s'ouvre.
2. Cliquez sur le bouton dossier à droite de « Racine : » (« Choisir le dossier racine ») et choisissez `D:\Amiga\Jeux`. L'arborescence s'affiche, et l'application construit en arrière-plan un index pour la recherche.
3. Dans « Recherche : », saisissez `mon jeu`. Une fois l'index construit, les résultats s'affichent au fil de la frappe, groupés par jeu. Plusieurs mots doivent tous figurer dans le nom du fichier ; cochez « Aussi dans les dossiers » s'ils sont dans le nom d'un dossier.
4. Cliquez sur `Mon jeu.adf`. Le panneau de droite décrit l'image : son titre, une ligne « ADF : AmigaDOS … », son format et sa taille, 880 Ko pour un ADF complet. Les boutons « Écriture rapide » et « Écriture lente » deviennent actifs.

Une image contenue dans une archive ZIP se choisit de la même façon : cliquez sur l'archive, puis sur l'image parmi ses entrées, dans le panneau de droite. L'application l'extrait dans un dossier temporaire avant de l'écrire. La liste des résultats, ses filtres et le panneau sont décrits dans [Autres onglets](Autres-onglets#bibliothèque).

### Lancer l'écriture

Cliquez sur « Écriture lente ». L'application passe à l'onglet « Écriture » et règle elle-même ses options, ce que le journal confirme :

```
Image sélectionnée : D:\Amiga\Jeux\Mon jeu.adf
Écriture lente : image entière, profil Auto, effacement avant l'écriture (haute fréquence en double densité, pré-effacement en haute densité), effacement des pistes vides, vérification gw, 10 essais, tête 0 puis tête 1, contrôle de toutes les pistes, 3 passes de réécriture.
```

![L'onglet Écriture avec une image Amiga, écriture lente cochée](images/ecriture.png)

*L'onglet « Écriture » avec les options que règle le bouton « Écriture lente », ici après l'écriture contrôlée d'une autre image, `Workbench 1.3.adf` (rôle de chaque option : [Écriture](Écriture)).*

### La première fois : la calibration

Votre lecteur n'a encore jamais été calibré. Le journal ajoute donc :

```
Aucune calibration par tête pour la famille Standard 2 us : calibration automatique, puis écriture.
```

« Standard 2 us » est la famille des disquettes double densité ordinaires, dont tous les ADF de 880 Ko. Une fenêtre « Calibration precomp » s'ouvre, avec le son d'avertissement de Windows. Elle indique le mode, ici « test standard, un cylindre sur 10, une courbe par tête (écriture lente) », qui se choisit dans l'onglet « Écriture ». Elle donne aussi les cylindres de test et la durée estimée, préchauffage et [conditionnement](Précompensation-et-calibration#le-conditionnement-avant-la-première-passe) du lecteur compris. Elle prévient surtout que chaque passe réécrit le motif de test sur les mêmes pistes, 5 passes prévues et une écriture de conditionnement du lecteur, jusqu'à 10 écritures par piste en test standard, ce qui peut fatiguer la disquette. Elle annonce aussi la durée qu'un nouvel essai des cylindres non convergés peut ajouter. En bas figurent la case « J'ai inséré une disquette sacrifiée : me redemander la disquette à écrire après la calibration » et les boutons « Lancer la calibration » et « Annuler ».

![La fenêtre d'avertissement Calibration precomp pendant une restauration, avec la case de la disquette sacrifiée](images/calibration-avertissement.png)

*La même fenêtre pendant une restauration, qui impose le test fin et parle de « la disquette de destination ». Elle annonce 31 min pour 5 passes, préchauffage et conditionnement du lecteur compris (capture faite avec un gw simulé). La ligne orange du compte à rebours n'apparaît qu'en écriture sans surveillance.*

| Votre choix | Ce que vous faites | Ce qui se passe |
|---|---|---|
| Calibrer sur la disquette à écrire, le plus simple pour une disquette vierge en bon état | Cliquez sur « Lancer la calibration », sans cocher la case. La touche Entrée ne lance rien. | La calibration utilise la disquette insérée, puis le jeu y est écrit sans autre intervention. |
| Calibrer sur une disquette sacrifiée, pour ménager la disquette à écrire | Cochez la case, remplacez la disquette à écrire par la disquette sacrifiée, puis cliquez sur « Lancer la calibration ». | À la fin de la calibration, l'application vous redemande la disquette à écrire (voir plus bas). |
| Renoncer | « Annuler », Échap ou la croix de la fenêtre. | Rien n'est écrit : `Écriture annulée : la calibration n'a pas été lancée.` |

La disquette sacrifiée est une disquette sans valeur que vous acceptez d'user, jamais un original. L'application ne vérifie pas quelle disquette est insérée.

**Le compte à rebours.** Par défaut, il n'y en a pas : la fenêtre attend votre clic aussi longtemps qu'il le faut, et rien n'est écrit d'ici là. Pour qu'une écriture laissée sans surveillance aille jusqu'au bout, cochez avant de la lancer la case « Écriture sans surveillance » de l'onglet « Écriture ». La ligne orange « Sans réponse, la calibration démarre automatiquement dans 120 s. » décompte alors les secondes. Sans réponse, la calibration démarre sur la disquette insérée, et le journal note `Calibration : avertissement validé automatiquement après 120 s sans réponse.` Cocher la case de la disquette sacrifiée arrête définitivement le décompte : si vous la décochez ensuite, il ne reprend pas, et la calibration utilisera la disquette insérée. Voir [Écriture sans surveillance](Écriture#écriture-sans-surveillance).

**Le préchauffage.** La calibration commence par préchauffer le lecteur : l'application relit la disquette insérée, sans rien y écrire, pendant 5 minutes au plus. Le lecteur atteint ainsi sa température de fonctionnement, qui modifie le besoin de précompensation. Le préchauffage est réduit, ou sauté, si le lecteur vient de travailler. La ligne « Préchauffage avant la calibration : … %, reste environ … » indique son avancement. Pour commencer sans attendre, cliquez sur « Passer le préchauffage » dans la barre du bas : la calibration démarre après la lecture en cours, sur un lecteur qui n'a pas encore atteint sa température.

**Pendant la calibration**, une barre de progression et une ligne « Calibration : … %, reste environ … (passe …) » indiquent l'avancement et le temps restant. Le journal affiche les commandes `gw read` du préchauffage, puis `gw erase`, `gw write` et `gw read` sur les cylindres de test, et enfin le résultat. Sur une disquette double densité, chaque passe efface d'abord en haute fréquence les pistes qu'elle va écrire, comme l'écriture de l'image :

```
Préchauffage du lecteur A : 5 min 00 s de lecture sans écriture avant la calibration, pour stabiliser sa température.
Préchauffage du lecteur A terminé : … lecture(s) en … min … s.
...
Calibration : disquette double densité, chaque passe efface d'abord en haute fréquence les pistes qu'elle écrit (gw erase --hfreq), puis écrit le motif sans pré-effacement.
...
Contrôle de surface (passe 1, motif écrit sans précompensation) : face 0 : 9 cylindres, 0 défectueux, … ; face 1 : 9 cylindres, 0 défectueux, … ; contrôle partiel en test standard, cylindres de test seulement.
Contrôle de vitesse et de densité (passe 1) : face 0 : tour de … ms en médiane (200 ms attendues), flux à … % du motif ; face 1 : ….
...
[tête 0] Calibration terminée : profil Standard 2 us = ...
  [tête 0] Précomp cylindres 0-9 : ... ns
  ...
[tête 1] Calibration terminée : profil Standard 2 us = ...
  ...
Courbe obtenue avec le calcul de calibration v12.10.
Profils par tête enregistrés dans la configuration et appliqués par le mode Auto en écriture lente à toute image Standard 2 us.
Calibration terminée : écriture de l'image avec le profil obtenu.
```

Chaque profil est une liste `cylindre=nanosecondes`, avec une entrée à chaque changement de valeur. La version du calcul de calibration, enregistrée avec la courbe, décide de sa reprise après une mise à jour. À droite du bouton « ÉCRIRE LA DISQUETTE », une ligne rappelle la date, le lecteur et la plage de valeurs de chaque tête. Le bouton « Courbe » affiche les deux courbes, tête 0 en bleu et tête 1 en orange.

**Le contrôle de la disquette.** La première passe écrit le motif de test sans précompensation, puis le relit sur 3 tours. L'application y cherche les pertes de signal, les durées anormales et les lectures qui changent d'un tour à l'autre. Elle mesure aussi la durée d'un tour, donc la vitesse du lecteur, et la densité relue. Les deux lignes `Contrôle de surface (passe 1, …)` et `Contrôle de vitesse et de densité (passe 1) : …` en donnent toujours le bilan. Si la disquette paraît très défectueuse, ou si le lecteur ne tourne pas à la vitesse du type de disquette, la fenêtre « Contrôle de surface » s'ouvre. Elle n'a pas de compte à rebours : la calibration attend votre réponse.

- « Changer de disquette » : insérez une autre disquette, cochez « J'ai inséré une autre disquette », puis cliquez sur le bouton, actif seulement une fois la case cochée. Si la calibration se faisait sur la disquette à écrire, une seconde case vous permet de déclarer une disquette sacrifiée : la disquette à écrire vous sera alors redemandée à la fin. La calibration reprend à la première passe, avec les mêmes réglages et sans nouvel avertissement.
- « Continuer » poursuit la calibration sur cette disquette. Le jeu est ensuite écrit sur cette même disquette si c'est celle à écrire ; si vous calibrez sur une disquette sacrifiée, la disquette à écrire vous est redemandée. Le journal rappelle le défaut à la fin de la calibration.
- « Arrêter », Échap ou la croix arrêtent la calibration, et le jeu n'est pas écrit (`Écriture annulée : calibration interrompue.`).

Si seule la vitesse du lecteur est en cause, la fenêtre commence par « Le lecteur ne tourne pas à la vitesse de ce type de disquette. » et ne propose pas de changer de disquette. Une disquette moins défectueuse n'ouvre pas cette fenêtre : elle donne une réserve « support : … » dans la fenêtre de décision décrite ci-dessous, ou, pour quelques pistes seulement, une simple ligne de journal. Détails : [Le contrôle de surface de la première passe](Précompensation-et-calibration#le-contrôle-de-surface-de-la-première-passe).

**Si le résultat est douteux**, par exemple une courbe non convergée, bloquée à 0 ns ou au [plafond](Glossaire#plafond-de-précompensation), éloignée des mesures, une disquette de calibration douteuse, ou un lecteur qui dérive fortement d'une vérification à l'autre, l'image n'est pas encore écrite. Le journal note `Calibration : résultat douteux (…) : courbe affichée, décision demandée.` Une fenêtre montre la courbe sous le texte « La calibration ne donne pas un bon résultat : ». Elle n'a pas de compte à rebours.

- « Écrire l'image » conserve la courbe et écrit le jeu. Le contrôle après écriture juge ensuite le résultat.
- « Arrêter », Échap ou la croix n'écrivent rien (`Écriture annulée : résultat de calibration refusé.`). La calibration précédente est rétablie : après une première calibration, il n'y en a donc toujours aucune.
- « Refaire sur une autre disquette » n'apparaît que si une réserve peut venir du support, par exemple une courbe non convergée ou une disquette douteuse. L'écriture est annulée et la courbe mise de côté. Après une confirmation sans compte à rebours, la même calibration est refaite sur une autre disquette sacrifiée. Une fenêtre compare ensuite les deux courbes, et vous choisissez celle à conserver. Relancez enfin « Écriture lente » : voir [Refaire sur une autre disquette](Précompensation-et-calibration#refaire-sur-une-autre-disquette).

Pour obtenir une meilleure courbe, refaites la calibration avec le bouton « Calibrer » de l'onglet « Écriture », en test fin ou sur une autre disquette sacrifiée : voir [Précompensation et calibration](Précompensation-et-calibration).

**Si vous avez coché la case de la disquette sacrifiée**, la fenêtre « Insérez la disquette à écrire » s'ouvre à la fin de la calibration, après la fenêtre de décision s'il y en a une. Elle demande : « Retirez la disquette sacrifiée du lecteur A et insérez la disquette à écrire, puis cliquez sur « Écrire l'image ». ». Changez de disquette, puis cliquez sur « Écrire l'image ».

- Cette fenêtre n'a pas de compte à rebours : elle attend votre clic, et rien n'est écrit d'ici là. La touche Entrée ne lance rien.
- « Annuler », Échap ou la croix n'écrivent rien (`Écriture annulée : la disquette à écrire n'a pas été remise après la calibration.`). La calibration est conservée : un nouveau clic sur « Écriture lente » écrit le jeu sans recalibrer.

### L'écriture, tête par tête

L'écriture démarre après la calibration. Le journal annonce l'effacement des pistes, puis les deux commandes d'écriture. L'écriture lente a son propre préchauffage, en général sauté ici, car la calibration vient de faire travailler le lecteur. L'application efface ensuite toutes les pistes de l'image, puis écrit la tête 0 et la tête 1 :

```
Effacement haute fréquence avant l'écriture (disquette double densité, lecteur A) : pistes c=0-79:h=0-1, puis écriture sans pré-effacement.
Écriture lente : 2 commande(s) gw write, tête 0 puis tête 1 ; precomp tête 0 : 0=58:1=59:... ; tête 1 : ...
Préchauffage du lecteur A sauté : lecteur déjà en activité pendant … (dernière commande terminée il y a …).
>>> gw erase --drive=A --hfreq --tracks=c=0-79:h=0-1
...
>>> gw write --drive=A --erase-empty --retries=10 --format=amiga.amigados --precomp 0=58:1=59:... --tracks=h=0 "D:\Amiga\Jeux\Mon jeu.adf"
```

| Option | Signification |
|---|---|
| `gw erase --hfreq` | [Effacer en haute fréquence](Glossaire#effacement-haute-fréquence), avant l'écriture, les pistes que l'image va recevoir (« Effacer avant d'écrire »). Cet effacement laisse une meilleure marge de lecture que le pré-effacement en continu, surtout pour un lecteur double densité comme celui d'un Amiga. Une disquette haute densité garde le pré-effacement de chaque piste (`--pre-erase`). |
| `--erase-empty` | Effacer les pistes vides de l'image au lieu de les sauter (« Effacer les pistes vides »). |
| `--retries=10` | Réécrire jusqu'à 10 fois une piste dont la relecture de contrôle échoue (« Essais »). Seule la case « Sans vérification » supprime cette relecture. |
| `--precomp 0=58:1=59:...` | La précompensation de la tête 0, issue de votre calibration : 58 ns à partir du cylindre 0, 59 ns à partir du cylindre 1, etc. |
| `--tracks=h=0` | N'écrire que la tête 0. La seconde commande écrit la tête 1 avec `--tracks=h=1` et sa propre précompensation. |

gw répond piste par piste. Une ligne comme `T12.0: Writing Track (Verify Failure: Retry #1)` signale qu'une relecture a échoué et que gw réécrit la piste. Le bilan `All tracks verified` indique que toutes les pistes se relisent. L'application ajoute `Écriture : aucune piste n'a nécessité de nouvel essai.`, ou la liste des pistes réécrites, par exemple `Pistes ayant nécessité de nouveaux essais : 12.0 (x1)`. La tête 1 n'est écrite que si la commande de la tête 0 a réussi.

### Le contrôle et le verdict

Une fois les deux faces écrites, l'application relit toute la disquette, en flux et sur trois tours par piste, pour mesurer chaque piste :

```
Contrôle après écriture : relecture en flux de 160 piste(s) de l'image (3 tours).
>>> gw read --drive=A --revs=3 --tracks=c=0-79:h=0-1 "...\check-r0-0.scp"
...
Contrôle après écriture : … intervalle(s) hors classe du raccord d'écriture de gw, dans la zone de ± 1 ms autour de l'index (jusqu'à … ms), non compté(s), sur … piste(s) relue(s) en 3 tours.
Contrôle complet : 160 piste(s) mesurée(s), 160 saine(s), 0 à surveiller, 0 critique(s) ou illisible(s).
CONTRÔLE APRÈS ÉCRITURE : 160/160 pistes saines
```

La ligne sur le raccord d'écriture est normale. gw laisse près de l'index un [raccord](Glossaire#raccord-décriture), la courte jonction entre la fin et le début de chaque piste écrite. Ce n'est pas un défaut de la disquette, et le contrôle ne le compte pas.

Pendant la relecture du contrôle, l'application affiche l'onglet « Qualité & alignement », puis revient à l'onglet « Écriture » à la fin. Dans « Qualité & alignement », la carte de résultat affiche le verdict avec son icône, « COPIE SAINE » ici, et une note globale, de EXCELLENT à MAUVAIS, tirée d'un score moyen : plus le score est bas, meilleure est la lecture. Suit un tableau d'une ligne par piste, dont la colonne « État » vaut « SAIN », « À SURVEILLER », « CRITIQUE » ou « ILLISIBLE », précédée d'une icône, avec « (réécrite x1) » pour une piste réécrite une fois. Dans l'onglet « Écriture », le verdict reste affiché avec son icône.

| Verdict | Que faire |
|---|---|
| `CONTRÔLE APRÈS ÉCRITURE : 160/160 pistes saines` | La disquette est prête. |
| `… 160/160 pistes saines, après réécriture de 2 piste(s) en 1 passe(s)` | Deux pistes faibles ont été réécrites avec succès : la disquette est bonne. |
| `… 1 piste(s) encore faible(s) après 3 passe(s) de réécriture : 79.1  ->  autre type de disquette ou usure, non distingués ; essayez une autre disquette` | Une piste reste faible : disquette usée à cet endroit, ou d'un autre type que celle de la calibration. Recommencez avec une autre disquette. |
| `… 90/160 pistes faibles, réécriture automatique non lancée (plus de la moitié des pistes)  ->  vérifier le format, la disquette et le lecteur` | Trop de pistes faibles pour un défaut de surface : vérifiez la disquette, le lecteur et le format de l'image. |

Les nombres sont des exemples. Mesures et seuils : [Contrôle après écriture](Contrôle-après-écriture) et [Qualité et alignement](Qualité-et-alignement).

### Les fois suivantes

La calibration est enregistrée : pour toute image de la même famille, « Écriture lente » ne recalibre pas le lecteur. Elle mesure seulement la disquette à écrire, avec la case « Mesurer la disquette avant l'écriture lente : précompensation mesurée sur l'image (environ 12 min) » de l'onglet « Écriture », cochée par défaut. Pour un ADF, un IPF ou un HFE double densité, la mesure se fait sur le contenu même de l'image : la fenêtre « Mesure de la disquette » annonce sa durée, effacement des pistes compris, et propose « Mesurer puis écrire » ou « Écrire sans mesure ». Elle n'a ni case ni compte à rebours : laissez la disquette à écrire dans le lecteur et cliquez sur « Mesurer puis écrire ». L'image est ensuite écrite avec le facteur mesuré pour chaque tête, réglé depuis la 12.11 sur l'asymétrie relue (voir [La mesure de la disquette avant l'écriture](Écriture-lente#la-mesure-de-la-disquette-avant-lécriture)). Avec « rapide, au motif » dans la liste « Mesure : », c'est la calibration rapide : sa fenêtre « Calibration precomp » propose le champ « Marque de la disquette insérée : » et attend votre clic (voir [La mémoire par marque de disquette](Précompensation-et-calibration#la-mémoire-par-marque-de-disquette)). Le préchauffage du lecteur, 5 minutes au plus, précède la mesure, sauf si le lecteur vient de travailler. Pour écrire tout de suite, cliquez sur « Passer le préchauffage » pendant l'attente. Vous pouvez aussi décocher la case « Préchauffer le lecteur avant l'écriture lente … », dans les options avancées de l'onglet « Écriture » (lien « Options avancées… » sous le bouton « ÉCRIRE LA DISQUETTE »). Elle est active quand « Écriture lente » est cochée, et le choix est enregistré.

Le bouton « Courbe » de l'onglet « Écriture » affiche la courbe. Depuis l'Accueil, la carte « Calibrer le lecteur » l'affiche aussi, avec son bouton « Afficher la courbe ».

**Après une mise à jour de l'application.** Chaque courbe garde la version du calcul de calibration qui l'a produite. Tant que ce calcul ne change pas, la calibration est reprise sans question. S'il change, l'ancienne calibration est mise de côté. Le journal l'annonce avant la ligne de version, et l'ancienne configuration est copiée dans un fichier `.bak`. Dès l'affichage de la fenêtre, « Calibrations d'un autre calcul » vous demande quoi en faire :

- « Recalibrer (conseillé) », le bouton mis en avant, abandonne l'ancienne calibration : les profils d'origine s'appliquent. La prochaine restauration secteur par secteur en double densité calibre d'abord chaque tête. Avec « Test standard » ou « Test fin », la prochaine « Écriture rapide » ou « Écriture lente » de la Bibliothèque calibre aussi d'abord le lecteur, et « ÉCRIRE LA DISQUETTE » écrit sans calibrer. Avec « Test rapide », l'écriture est refusée sans nouvelle calibration complète du lecteur, à faire depuis la carte « Calibrer le lecteur » de l'Accueil. Gardez une disquette sacrifiée à portée de main.
- « Conserver ces courbes » garde l'ancienne calibration telle quelle. La question ne revient pas tant que le calcul ne change pas, et le journal de chaque « Écriture rapide » ou « Écriture lente » de la Bibliothèque le rappelle.
- « Fermer », la croix ou Échap remettent la question au prochain démarrage. D'ici là, l'ancienne calibration ne sert pas, et les écritures se comportent comme après « Recalibrer (conseillé) ».

Les mises à jour vers la 12.8.2, la 12.9 et la 12.10 ont changé ce calcul pour la double densité, long track compris ; la 12.11 ne le change pas, mais les facteurs mesurés sur l'image avant elle sont à refaire : ce qu'elles demandent en plus est décrit dans [Installation](Installation#les-calibrations-après-une-mise-à-jour) et dans [Calibrations d'un autre calcul](Précompensation-et-calibration#calibrations-dun-autre-calcul). Détails : [Précompensation et calibration](Précompensation-et-calibration) et [Configuration et fichiers](Configuration-et-fichiers).

**Après un changement de lecteur.** L'application ne reconnaît pas le lecteur branché : elle range les courbes sous le lecteur choisi dans « Lecteur : ». Depuis la 12.10, chaque lecteur a ses propres courbes : un lecteur branché sous une nouvelle lettre écrit avec les profils d'origine jusqu'à sa calibration, et un lecteur qui en remplace un autre sous la même lettre reprend les courbes de l'ancien (voir [Courbes par lecteur](Précompensation-et-calibration#courbes-par-lecteur)). Depuis la 12.11, si vous gardez l'ancien lecteur, donnez un nom à chacun dans la fenêtre « Lecteurs » : chacun garde ses courbes, et vous choisissez le lecteur branché dans la liste (voir [Lecteurs](Autres-onglets#lecteurs)). Pour calibrer le nouveau lecteur :

1. Choisissez le nouveau lecteur dans « Lecteur : », puis insérez-y une disquette sacrifiée.
2. Dans l'Accueil, cliquez sur la carte « Calibrer le lecteur ».
3. Choisissez le type de vos disquettes, par exemple `amiga.amigados` dans le groupe « Amiga double densité ». Laissez cochée « Une courbe par tête (écriture lente et restauration) ».
4. Choisissez une calibration complète, de préférence « Test fin (calibration complète, tous les cylindres) : environ … min ; référence du test rapide », puis cliquez sur « Calibrer ».
5. La fenêtre d'avertissement s'ouvre sans case à cocher, puisqu'aucune écriture ne suit, et sans compte à rebours : elle attend votre clic. Cliquez sur « Lancer la calibration ».
6. Suivez la calibration en haut de l'Accueil : une zone y remplace le titre, avec une barre de progression. À la fin, elle affiche le bilan, avec les liens « Afficher la courbe » et « Fermer » (voir [Progression d'une calibration](Autres-onglets#progression-dune-calibration)).

Vous pouvez aussi utiliser le bouton « Calibrer » de l'onglet « Écriture », avec une image de la même famille dans « Image : » et « Écriture lente » cochée. Autre possibilité : « Effacer les calibrations », dans les options avancées, supprime toutes les calibrations, de tous les lecteurs, après confirmation ; vos lecteurs nommés restent. La copie de la configuration faite juste avant permet de revenir en arrière avec « Revenir à une calibration précédente… ». Ensuite, avec « Test standard » ou « Test fin », la prochaine « Écriture rapide » ou « Écriture lente » de la Bibliothèque recalibre le lecteur. Avec « Test rapide », l'écriture est refusée sans nouvelle calibration complète du lecteur, à faire depuis la carte, sur une disquette sacrifiée (voir [Effacer les calibrations](Précompensation-et-calibration#effacer-les-calibrations)).

La restauration ne refait jamais une calibration existante. Avec un lecteur remplacé sous la même lettre, elle réutilise sans rien signaler les courbes de l'ancien. Après un changement de lecteur, recalibrez donc avant de restaurer : voir [Restaurer une disquette](Restaurer-une-disquette).

## Exemple B : sauvegarder une disquette en SCP, puis la convertir en ADF

Vous voulez préserver une disquette Amiga d'origine dans deux fichiers : un SCP, copie du signal magnétique complet de chaque piste, pour l'archivage, et un ADF, les seuls secteurs de données, pour un émulateur ou une réécriture ultérieure.

### Lire la disquette en SCP

1. Protégez l'original en écriture : ouvrez la petite fenêtre du coin. Une erreur de manipulation ne pourra plus l'effacer.
2. Insérez-le et vérifiez « Lecteur : ».
3. Dans l'onglet « Accueil », cliquez sur « Sauvegarder une disquette » : l'onglet « Lecture / Dump » s'ouvre.
4. Cliquez sur le bouton dossier à droite de « Sortie : », gardez le type « Flux SCP (préservation) » et saisissez `D:\Archives\Ma disquette.scp`.
5. Choisissez ensuite « Format : » `amiga.amigados`, car le choix d'un fichier SCP remet le format à `(auto)`. Avec un format, gw contrôle chaque secteur et relit les pistes incomplètes.
6. Laissez « Tours : » à 5, la valeur recommandée pour une archive SCP, « Essais : » à 10 et « Pistes : » vide pour lire toutes les pistes.
7. Cochez « Flux brut (--raw) ». Sans cette case, gw enregistrerait un flux recréé à partir des seuls secteurs décodés, et une protection ou une piste illisible serait perdue. En cas d'oubli, une ligne du journal commence par `Lecture : flux avec un format, sans « Flux brut »`.
8. Cliquez sur « LIRE LA DISQUETTE ».

```
>>> gw read --drive=A --revs=5 --retries=10 --raw --format=amiga.amigados "D:\Archives\Ma disquette.scp"
Reading c=0-79:h=0-1 revs=5
Format amiga.amigados
T0.0: AmigaDOS (11/11 sectors) from Raw Flux (...)
...
Found 1760 sectors of 1760 (100%)
<<< Terminé (code retour : 0, ...)
```

Chaque ligne `T…` donne le nombre de secteurs trouvés sur une piste, sur 11. Un tableau suit, une colonne par cylindre, où `.` marque un secteur lu et `X` un secteur manquant. Le bilan compte 80 cylindres × 2 faces × 11 secteurs, soit 1 760 secteurs. Avec `--raw`, le format sert seulement au contrôle des secteurs : le fichier reste un flux complet.

Si une piste pose problème, le journal affiche par exemple :

```
T40.1: AmigaDOS (10/11 sectors) from Raw Flux (...)
T40.1: AmigaDOS (10/11 sectors) from Raw Flux (...) (Retry #1.1)
...
T40.1: Giving up: 1 sectors missing
```

gw a relu la piste 40.1 jusqu'à 10 fois sans retrouver un secteur, et le bilan devient `Found 1759 sectors of 1760 (99%)`. Le SCP garde tout ce qui a été lu, relectures comprises. Celles-ci sont ajoutées après les premiers tours de la piste, les seuls que lisent la plupart des logiciels. Nettoyez les têtes et relancez, ou essayez un autre lecteur. Sur une disquette protégée contre la copie, des secteurs « manquants » sont normaux : gardez le SCP et, pour une copie, utilisez la [Restauration](Restaurer-une-disquette) avec « Copie exacte du flux (disquette protégée ou format inconnu) ».

### Convertir le SCP en ADF

1. Cochez « Mode expert » dans le bandeau, puis ouvrez l'onglet « Conversion ».
2. Cliquez sur le bouton dossier à droite de « Source : » et choisissez `D:\Archives\Ma disquette.scp`.
3. Cliquez sur le bouton dossier à droite de « Destination : », choisissez le type ADF et saisissez `D:\Archives\Ma disquette.adf`. « Format : » prend la valeur `amiga.amigados` ; si vous tapez le nom à la main, choisissez ce format vous-même, car il est nécessaire pour passer d'un flux à des secteurs.
4. Laissez « Pistes : » vide et cliquez sur « CONVERTIR ».

```
>>> gw convert --format=amiga.amigados "D:\Archives\Ma disquette.scp" "D:\Archives\Ma disquette.adf"
Format amiga.amigados
Converting c=0-79:h=0-1 -> c=0-79:h=0-1
...
Found 1760 sectors of 1760 (100%)
<<< Terminé (code retour : 0, ...)
```

La conversion n'utilise pas le lecteur : gw décode les secteurs de chaque piste du SCP, et l'ADF obtenu fait 901 120 octets.

| Fichier | Avantages | Limites |
|---|---|---|
| `Ma disquette.scp` | La copie la plus complète, pistes hors format et protections comprises. Il peut être reconverti ou réécrit plus tard. | Volumineux, pas toujours lu par les émulateurs. |
| `Ma disquette.adf` | Compact, attendu par les émulateurs Amiga, écrit par la Bibliothèque comme dans l'exemple A. | Seulement les 1 760 secteurs standard : une protection contre la copie est perdue. |

Gardez le SCP comme archive et utilisez l'ADF au quotidien : un nouvel ADF peut toujours être tiré du SCP, sans relire l'original. Sans besoin d'archive, vous pouvez aussi lire directement en ADF : choisissez le type « ADF (AmigaDOS) » dans « Sortie : », et le format se remplit seul. Voir [Autres onglets](Autres-onglets).

## Les cartes de l'Accueil

| Carte | Effet |
|---|---|
| « Restaurer une disquette » | Ouvre l'onglet « Restauration » : [Restaurer une disquette](Restaurer-une-disquette). |
| « Écrire une image sur une disquette » | Ouvre l'onglet « Bibliothèque » (exemple A). |
| « Sauvegarder une disquette » | Ouvre l'onglet « Lecture / Dump » (exemple B). |
| « Vérifier une disquette ou un lecteur » | Ouvre l'onglet « Qualité & alignement » : [Qualité et alignement](Qualité-et-alignement). |
| « Calibrer le lecteur » | Ouvre la fenêtre « Calibrer le lecteur » : courbe et calibration d'un type de disquette, sans image. |
| « Nettoyer les têtes du lecteur » | Ouvre la fenêtre « Nettoyage des têtes » : [Nettoyer les têtes](Nettoyer-les-têtes). |
| « Tester le Greaseweazle » | Lance `gw info`, puis dit quelles connexions répondent (étape 4). |
| « Guide pas à pas » | Ouvre cette page dans votre navigateur. |
| « Régler le jitter » | Ouvre la fenêtre « Réglage du jitter ». |
| « Lecteurs » | Ouvre la fenêtre « Lecteurs » : nom et connexion de chaque lecteur, ses calibrations. Voir [Lecteurs](Autres-onglets#lecteurs). |

**Régler le jitter.** Le jitter mesure, en nanosecondes, la dispersion des intervalles entre les transitions magnétiques d'une piste : plus il est faible, plus la piste est nette. Avec les erreurs, les trous de signal et la stabilité, il fixe l'état de chaque piste. La liste « Préréglage : » propose « Standard (120 / 250 ns) », la valeur d'origine, « Strict (90 / 180 ns) » et « Très strict (70 / 140 ns) ». Le premier nombre est le seuil d'une piste SAINE, le second celui d'une piste À SURVEILLER. Au-delà, la piste est CRITIQUE. Les seuils enregistrés valent pour les mesures suivantes, dont le choix des pistes que l'écriture lente réécrit. Un réglage plus strict fait donc réécrire davantage de pistes, et use davantage la disquette. Pour débuter, gardez Standard. Détails : [Qualité et alignement](Qualité-et-alignement).

![La fenêtre Réglage du jitter](images/reglage-jitter.png)

*La fenêtre « Réglage du jitter », ouverte par la carte du même nom.*

**Calibrer le lecteur.** La fenêtre liste par groupe tous les types de disquette connus de gw 1.23, et indique pour chacun sa famille de calibration, ou pourquoi il n'est pas calibrable. Pour le type choisi, elle affiche l'état des courbes, et « Afficher la courbe » ouvre la fenêtre « Courbe ». Elle propose une calibration complète, en test standard ou en test fin, et une calibration rapide si une calibration complète de référence convient. Aucune image n'est nécessaire : l'application écrit un motif de test à la densité du type. Une calibration complète l'écrit sur une [disquette sacrifiée](Glossaire#disquette-sacrifiée), une calibration rapide sur la disquette que vous allez écrire. Les types MFM haute densité à 1 µs par cellule et 300 tr/min des groupes « Amiga haute densité » et « Haute densité : PC et autres », comme `amiga.amigados_hd` ou `ibm.1440`, se calibrent aussi, en calibration complète seulement. Les autres types de ces groupes, à 360 tr/min, en très haute densité ou à codage propre, ne se calibrent pas. Il faut alors une disquette haute densité sacrifiée, avec son trou de densité, dans un lecteur haute densité. « Calibrer » ouvre ensuite la fenêtre d'avertissement habituelle. Pendant la calibration, une zone remplace le titre de l'Accueil, avec la barre de progression, puis affiche le bilan. La carte reprend aussi la progression, puis le bilan. Le bouton « Calibration croisée pour un lecteur cible… » de la même fenêtre prépare une disquette destinée à un autre lecteur : voir [Calibration croisée pour un lecteur cible](Précompensation-et-calibration#calibration-croisée-pour-un-lecteur-cible). Pas à pas : [Calibrer depuis l'Accueil](Précompensation-et-calibration#pas-à-pas--calibrer-depuis-laccueil) ; lecture de la courbe : [Afficher la courbe de calibration](Précompensation-et-calibration#afficher-la-courbe-de-calibration).

**Nettoyer les têtes du lecteur.** La fenêtre présente la procédure en cinq vignettes, avec une disquette de nettoyage. Un bandeau rouge rappelle de ne jamais lancer le nettoyage avec une vraie disquette, qui risquerait d'être rayée et de perdre ses données. Voir [Nettoyer les têtes](Nettoyer-les-têtes).

## Aide et mode expert

- **Aide.** La touche F1 ou le bouton « Aide » ouvrent dans votre navigateur la page de ce wiki qui correspond à l'onglet affiché. Depuis l'Accueil, ils ouvrent cette page, comme la carte « Guide pas à pas ».
- **Mode expert.** Décoché, l'application n'affiche que « Accueil », « Restauration », « Bibliothèque », « Écriture », « Lecture / Dump » et « Qualité & alignement ». Coché, elle ajoute « Conversion », « Comparaison », « Outils », « Délais » et « Commande libre », sur deux rangées à la taille par défaut de la fenêtre, et affiche les options avancées de l'onglet « Écriture ». Le lien « Options avancées… » de cet onglet coche ou décoche la même case. Le choix est enregistré, et une fonction qui a besoin d'un onglet masqué active le mode expert d'elle-même.

## En cas de problème

| Situation | Que faire |
|---|---|
| Le bandeau affiche « gw.exe introuvable ». | Placez l'application dans le dossier de `gw.exe` : [Installation](Installation). |
| `gw info` répond `Not found`. | Vérifiez le câble USB, essayez un autre port, relancez le test. Avec plusieurs cartes, saisissez dans « COM : » le port relevé dans le Gestionnaire de périphériques. |
| `Aucun lecteur détecté : …` | Vérifiez l'alimentation, la nappe, son sens et son type (étapes 3 et 4), puis cliquez de nouveau sur « Tester le Greaseweazle ». |
| `La connexion … du lecteur du bandeau ne répond pas. …` | Le lecteur choisi dans le bandeau n'est pas celui qui est branché, ou il ne répond pas : choisissez le bon lecteur dans « Lecteur : » (étape 3). |
| `Détection des lecteurs interrompue : …` | Carte non branchée, ou port de « COM : » faux ou occupé : branchez la carte, videz « COM : », relancez le test. |
| Le lecteur ne tourne pas, ou gw affiche `Command Failed: …: No Index` ou `… Track 0 not found`. | Vérifiez la disquette, l'alimentation, la nappe et « Lecteur : » (« 2 » ou « 1 » pour un lecteur Amiga réglé en DS2 ou DS1). En mode expert, « Mesurer la vitesse (rpm) » de l'onglet « Outils » vérifie la rotation : 300 tours par minute en 3,5 pouces. |
| `Command Failed: …: Disk is Write Protected` | Fermez la fenêtre de protection de la disquette et relancez. Le préchauffage ne fait que lire : ce message n'apparaît qu'à la première commande qui efface ou écrit, après lui. |
| `** FATAL ERROR:` juste après `gw info`, avec `Port:` et `Model:` affichés | La carte fonctionne : seule la recherche en ligne du firmware a échoué, faute de connexion Internet par exemple. |
| `Calibration : avertissement validé automatiquement après 120 s sans réponse.` | La case « Écriture sans surveillance » était cochée et personne n'a répondu : la calibration a utilisé la disquette insérée, puis l'image y a été écrite normalement. Une calibration seule, par « Calibrer », n'est jamais validée ainsi. |
| L'image a été écrite sur la disquette sacrifiée. | Elle était encore dans le lecteur quand vous avez cliqué sur « Écrire l'image ». Insérez la disquette à écrire et cliquez de nouveau sur « Écriture lente » : la calibration est conservée. |
| `Préchauffage du lecteur A arrêté après 2 lectures de suite sans aboutir …` | La carte, le lecteur ou la disquette ne répond pas. La calibration ou l'écriture commence quand même, et sa première commande signale le défaut s'il persiste : vérifiez le montage (étape 3) et la disquette. |
| `Écriture annulée : …` | Rien n'a été écrit, et la fin du message en donne la raison. Relancez « Écriture lente » quand vous êtes prêt. Une calibration terminée est conservée, sauf si vous avez refusé son résultat : voir [La première fois : la calibration](#la-première-fois--la-calibration). |
| Fenêtre « Contrôle de surface » pendant la calibration | La disquette de calibration paraît très défectueuse, ou le lecteur ne tourne pas à la vitesse du type de disquette. Lisez la liste des défauts, puis changez de disquette, ou cliquez sur « Arrêter ». Si la fenêtre commence par « Le lecteur ne tourne pas à la vitesse de ce type de disquette. », vérifiez le lecteur et le type choisi : voir [Dépannage](Dépannage#contrôle-de-surface-et-vitesse-du-lecteur). |
| `Écriture annulée : calibration refaite sur une autre disquette ; relancez l'écriture depuis la Bibliothèque une fois la courbe choisie.` | Vous avez cliqué sur « Refaire sur une autre disquette ». Choisissez la courbe dans la fenêtre de comparaison, puis relancez « Écriture lente ». Si vous avez conservé une courbe, le jeu est écrit sans nouvelle calibration. |

D'autres cas sont décrits dans le [Dépannage](Dépannage).

## Détails techniques

- **Journal.** Chaque commande est précédée de `>>>` et suivie de `<<< Terminé (code retour : …, … s, … ligne(s) reçues)`. « Chrono » ajoute l'option globale `--time` devant l'action, et gw imprime alors `Time elapsed: ... seconds`.
- **Carte « Tester le Greaseweazle ».** Elle lance la même commande que le bouton « Tester la carte (info) » de l'onglet « Outils », puis la recherche des connexions qui répondent si `gw info` sort avec le code 0. Elle est sans effet pendant une opération, et ne change jamais le lecteur du bandeau.
- **Recherche des connexions.** Seule cette carte en lance une, depuis la 12.11. Chaque essai est `gw seek --drive=<connexion> 0`, celle du lecteur du bandeau en premier, sans ligne `>>>` ni sortie de gw dans le journal. Un lecteur absent coûte environ 2,6 s, le temps que le firmware renonce à trouver la piste 0. Une réponse `Invalid unit number` fait sauter le lecteur (`Lecteur … : non pris en charge par cette carte (ligne de sélection absente).`). « Arrêter » interrompt la recherche. Les autres règles sont dans [Autres onglets](Autres-onglets).
- **Mode expert.** Une configuration d'une version qui ne connaissait pas cette case active le mode expert, pour ne rien changer à vos habitudes. Une première installation démarre sans.
- **Aide en ligne.** Pages ouvertes par F1 ou « Aide » : Accueil → Premiers-pas, Restauration → Restaurer-une-disquette, Écriture → Écriture, Qualité & alignement → Qualité-et-alignement, autres onglets → Autres-onglets.
