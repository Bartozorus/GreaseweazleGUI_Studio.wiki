# Écriture lente

L'écriture lente écrit toute la face 0 de la disquette, puis toute la face 1, chacune avec sa propre [précompensation](Glossaire#précompensation). Elle relit ensuite tout le disque et réécrit les pistes faibles. Elle dure plus longtemps qu'une écriture rapide, mais c'est le mode le plus sûr, et celui qu'utilise la [restauration](Restaurer-une-disquette). Comme toute écriture, elle remplace tout le contenu de la disquette.

Depuis la 12.12, la page « Écrire » l'appelle « Soignée », et l'écriture rapide « Rapide » : ce sont les mêmes écritures, avec les mêmes réglages (voir [La page « Écrire »](Écriture#la-page--écrire-)). Dans l'onglet « Écriture », la case garde le nom « Écriture lente ».

Chaque face est écrite par sa propre tête, la tête 0 ou la tête 1. Les deux têtes d'un même lecteur ne se comportent pas toujours de la même façon : une précompensation calibrée pour chacune corrige mieux la face qui en a besoin.

## Rapide ou lente : que choisir ?

| Votre situation | Choix | Pourquoi |
|---|---|---|
| Vous débutez, ou vous hésitez | « Soignée » (écriture lente) | Le mode le plus sûr ; son seul inconvénient est la durée. |
| Disquette à conserver (jeu, disquette système) | « Soignée » (écriture lente) | Chaque piste est relue après l'écriture, son contenu comparé à l'image quand l'image s'y prête, et les pistes faibles sont réécrites. |
| Les nouveaux essais ou les pistes faibles touchent surtout une face (pistes en `.1` : `12.1`, `41.1`...) | « Soignée » (écriture lente) | Chaque tête reçoit la précompensation calibrée pour elle. |
| Lecteur et disquettes en bon état, vous voulez aller vite | « Rapide » (écriture rapide) | Un seul passage d'écriture sur le disque, sans préchauffage du lecteur ni mesure de la disquette, hors « Test rapide » ; gw vérifie malgré tout chaque piste. |
| Image haute densité (ADF HD, `ibm.1440`...), lecteur calibré en haute densité avec une courbe par tête | Au choix | En écriture lente, chaque tête reçoit sa courbe haute densité, aux réglages encore provisoires. Ni la calibration automatique ni le contrôle de toutes les pistes ne s'appliquent à la haute densité. |
| Image haute densité sans courbe haute densité par tête, GCR (`commodore.1541`, `mac.800`, D64...) ou FM (`acorn.dfs.ss`, `.ssd`, HFE en FM...) | « Rapide » (écriture rapide) | Ni la calibration automatique ni le contrôle de toutes les pistes ne s'y appliquent, et une image FM ou GCR est écrite sans précompensation : l'écriture lente n'ajouterait qu'un second passage. |
| Flux SCP ou RAW, par exemple d'une disquette protégée | Au choix | gw n'applique pas la précompensation à un flux : séparer les têtes n'apporte rien sur ce point. L'écriture lente garde l'avantage du contrôle de toutes les pistes. |
| Copier une disquette d'origine sur une disquette vierge | Page « Restauration » | Il lit l'original, puis l'écrit en écriture lente avec des règles plus strictes : voir [Restaurer une disquette](Restaurer-une-disquette). |
| Vous venez de changer de lecteur | Recalibrer d'abord | L'application ne reconnaît pas le lecteur physique : voir [En cas de problème](#en-cas-de-problème). |

Les limites par format sont détaillées dans [Formats et limites](Formats-et-limites).

## Avant de commencer

- La disquette à écrire, non protégée en écriture : tout son contenu sera remplacé.
- Pour la première écriture lente d'un type d'image, une [disquette sacrifiée](Glossaire#disquette-sacrifiée) en bon état, si vous voulez épargner la disquette à écrire pendant la calibration par tête.
- Le temps nécessaire : le lecteur est d'abord préchauffé, jusqu'à 5 minutes par défaut, et la disquette à écrire mesurée, environ 12 minutes avec la mesure sur l'image. Sur une disquette double densité, le disque est ensuite effacé. Il est enfin parcouru deux fois et relu entièrement (voir [La mesure de la disquette avant l'écriture](#la-mesure-de-la-disquette-avant-lécriture)).

## Pas à pas

### Depuis la Bibliothèque (le plus simple)

1. Dans la page « Bibliothèque », choisissez le jeu, puis la disquette à écrire dans la liste de ses fichiers.
2. Insérez la disquette à écrire.
3. Cliquez sur « Écrire sur disquette ». Dans la page « Écrire », gardez « Soignée », lisez « Ce qui va se passer », puis cliquez sur « ÉCRIRE LA DISQUETTE ». L'application règle l'onglet Écriture, et la page suit l'écriture étape par étape.
4. Si aucune calibration par tête n'existe encore pour ce type d'image, ou si elle est à refaire (voir [Calibration : détails techniques](Calibration-détails-techniques#calibration-automatique)), la fenêtre « Calibration precomp » s'ouvre avec un son d'alerte. Les réponses sont décrites dans [Écriture](Écriture#depuis-la-bibliothèque-conseillé) :
   - « Lancer la calibration » calibre sur la disquette insérée, qui reçoit ensuite l'image ;
   - pour épargner la disquette à écrire, cochez d'abord la case de la disquette sacrifiée et échangez les disquettes : l'application redemande la disquette à écrire après la calibration ;
   - « Annuler » n'écrit rien.

   La fenêtre attend votre réponse. Avec la case « Écriture sans surveillance » de l'onglet « Écriture » cochée, elle se valide seule au bout de 120 secondes, et la calibration démarre sur la disquette insérée (voir [Écriture sans surveillance](Écriture#écriture-sans-surveillance)). Après sa première passe, la fenêtre « Contrôle de surface » peut s'ouvrir, et le bouton « Refaire sur une autre disquette » de la fenêtre de décision annule l'écriture : voir [La calibration avant l'écriture](Écriture#la-calibration-avant-lécriture). Une image haute densité n'est jamais calibrée ainsi : voir [Calibration par tête](#calibration-par-tête).
5. Pour une image SCP dont certaines pistes changent d'un tour à l'autre, la fenêtre « Protection contre la copie » demande d'abord confirmation : voir « Image SCP à pistes non reproductibles » dans [Écriture](Écriture#image-scp-à-pistes-non-reproductibles).
6. Si la calibration par tête existait déjà, l'application mesure d'abord la disquette à écrire. C'est le rôle de la case « Mesurer la disquette avant l'écriture lente (…) » de l'onglet Écriture, cochée par défaut. Par défaut, la mesure se fait sur l'image : la fenêtre « Mesure de la disquette » annonce sa durée, préchauffage compris, et propose « Mesurer puis écrire » ou « Écrire sans mesure ». Sa case « Retenir ce choix et ne plus afficher cette fenêtre (modifiable dans Paramètres) » garde votre réponse pour les écritures suivantes (voir [La mesure sur l'image à écrire](#la-mesure-sur-limage-à-écrire)). Avec « rapide, au motif » dans la liste « Mesure : », c'est la fenêtre « Calibration precomp » de la calibration rapide qui s'ouvre. Dans les deux cas, laissez la disquette à écrire dans le lecteur. Voir [La mesure de la disquette avant l'écriture](#la-mesure-de-la-disquette-avant-lécriture).
7. Avant la première écriture, ou avant la mesure, l'application préchauffe le lecteur en relisant la disquette, sans rien y écrire, pendant 5 minutes au plus par défaut. Avant la mesure sur l'image, ce préchauffage suit la case « Préchauffer le lecteur avant la calibration complète (…) ». Juste après une calibration ou une mesure, le préchauffage de l'écriture est en général sauté. Pour écrire tout de suite, cliquez sur « Passer le préchauffage » dans la barre du bas. Voir [Le préchauffage du lecteur](#le-préchauffage-du-lecteur).
8. Attendez la fin de l'opération. La page « Écrire » coche chaque étape faite, puis affiche l'écran de fin : « Écriture réussie », « Écriture à vérifier » ou « Écriture à refaire », avec la carte des pistes (voir [L'écran de fin](Écriture#lécran-de-fin)). Le verdict du contrôle, par exemple « CONTRÔLE APRÈS ÉCRITURE : 160/160 pistes saines », est au journal et dans l'onglet « Écriture » ; « Détail par piste » ouvre l'onglet « Qualité & alignement ».

Avec « Test rapide : niveau et forme par disquette » choisi dans « Calibration précomp : », l'écriture « Soignée » ne refait pas les courbes par tête existantes. Avant chaque écriture, elle mesure sur la disquette à écrire le niveau de chacune, et sa forme si elle diffère de la référence : la courbe est alors adaptée à la disquette. Le préchauffage a lieu avant cette mesure : le niveau est ainsi mesuré dans l'état du lecteur au moment de l'écriture. La fenêtre d'avertissement de cette mesure n'a pas de case de disquette sacrifiée : laissez la disquette à écrire dans le lecteur. Elle propose « Marque de la disquette insérée : », dont la forme mémorisée sert de point de départ. Sans courbes par tête utilisables comme référence, l'écriture est refusée et rien n'est écrit : faites d'abord la référence sur une disquette sacrifiée. Voir [La calibration rapide](Précompensation-et-calibration#la-calibration-rapide).

Si la fenêtre « Calibrations d'un autre calcul » s'est ouverte au démarrage, après une mise à jour, voir [Précompensation et calibration](Précompensation-et-calibration#calibrations-dun-autre-calcul). Après « Recalibrer (conseillé) », ou si vous l'avez fermée sans choisir, la prochaine écriture « Soignée » qui a besoin de ces courbes calibre d'abord chaque tête avec « Test standard » ou « Test fin » : prévoyez une disquette sacrifiée. Avec « Test rapide », elle est refusée sans nouvelle calibration complète par tête, à faire sur une disquette sacrifiée depuis la carte « Calibrer le lecteur » de l'Accueil ou le bouton « Calibrer le lecteur qui écrit… » de la page « Lecteurs ».

### Depuis l'onglet Écriture

L'onglet s'ouvre par le lien « Écrire une image choisie dans un fichier… » de la rubrique « Disquettes », ou par « Régler les options… » de la carte « Sur mesure » de la page « Écrire ».

1. Choisissez l'image dans « Image : ».
2. Cochez « Écriture lente », dans le cadre « 2. Disquette et lecteur ». La case « Mesurer la disquette avant l'écriture lente : précompensation mesurée sur l'image (environ 12 min) », juste en dessous, s'active : laissez-la cochée. Dans les options avancées, la case « Précompensation (--precomp) : » devient « Précomp. tête 0 (--precomp) : », le champ « Précomp. tête 1 (--precomp) : » s'active en dessous, et la case « Préchauffer le lecteur avant l'écriture lente (5 min au plus de lecture sans écriture) » s'active aussi : laissez-la cochée. La case du préchauffage avant la calibration complète et le champ « Durée du préchauffage : » ne dépendent pas de « Écriture lente ». Repliées, ces options gardent leur valeur et leur effet.
3. Avec le profil « Auto (selon image) », les deux champs se remplissent d'eux-mêmes : avec les courbes par tête si elles existent et sont à jour, sinon avec le même profil pour les deux têtes. Le texte gris sous l'image indique lequel, et la ligne « Ce qui va se passer » annonce « écriture tête 0 puis tête 1 ». Une image haute densité calibrable suit la même règle avec les courbes de la famille « Haute densité 1 us », puis le profil d'origine `0=70:40=100:65=140` s'il n'y en a aucune. Une image haute densité non calibrable reçoit le profil d'origine de sa famille sur les deux têtes (voir [Formats et limites](Formats-et-limites#détection-de-la-haute-densité)).
4. Pour obtenir des courbes par tête, insérez d'abord une disquette sacrifiée, puis cliquez sur « Calibrer », « Écriture lente » cochée. Pour une image haute densité, utilisez une disquette haute densité sacrifiée. La fenêtre « Calibration precomp » conseille « Insérez de préférence une disquette sacrifiée (vierge ou sans valeur), puis validez. » et attend votre clic, sans compte à rebours. Avec « Test rapide : niveau et forme par disquette », « Calibrer » mesure au contraire les deux courbes par tête sur la disquette à écrire, niveau et forme : il place les deux profils obtenus dans les champs, pour cette seule disquette. La calibration rapide n'existe pas en haute densité.
5. Cliquez sur « ÉCRIRE LA DISQUETTE ». Ce bouton ne fait jamais de calibration complète. Avec la case de la mesure cochée et le profil « Auto (selon image) », il mesure d'abord la disquette insérée, puis écrit l'image avec le facteur mesuré sur l'image, ou le niveau mesuré au motif : voir [La mesure de la disquette avant l'écriture](#la-mesure-de-la-disquette-avant-lécriture). Si la case du préchauffage est cochée, il préchauffe d'abord le lecteur, avant la mesure s'il y en a une ; juste après une calibration, ce préchauffage est en général sauté.

![Onglet Écriture, écriture lente cochée et options avancées affichées : un champ de précompensation par tête et les cases du préchauffage](images/ecriture-avancee.png)

*« Écriture lente » cochée et options avancées affichées : « Précomp. tête 0 (--precomp) : » et « Précomp. tête 1 (--precomp) : », avec une entrée `cylindre=ns` à chaque changement de valeur, puis les deux cases du préchauffage et « Durée du préchauffage : » (valeurs fictives, gw simulé).*

## Ce que vous verrez

### Les deux commandes d'une écriture lente

Lecteur A, au repos depuis plus de 5 minutes, image `D:\Amiga\Workbench 1.3.adf`, [réglages recommandés](Écriture#réglages-recommandés), « Écriture lente » et « Contrôler toutes les pistes » cochées, aucune calibration encore faite. Le texte gris sous l'image indique :

```
Auto : image secteur (.adf) -> standard 2 us (0=70:40=100:65=140) ; écriture lente : même profil pour les deux têtes (aucune calibration par tête pour cette famille)
```

Sans calibration par tête, les deux têtes reçoivent le même profil d'origine. Après un clic sur « ÉCRIRE LA DISQUETTE », le journal affiche (extrait) :

```
Mesure sur l'image non faite (aucune courbe du lecteur A) : calibration rapide au motif avant cette écriture.
Mesure de la disquette avant l'écriture non faite : aucune calibration par tête à jour pour la famille Standard 2 us. Écriture avec le profil d'origine ; une calibration complète en test fin servira de référence aux prochaines mesures.
Effacement haute fréquence avant l'écriture (disquette double densité, lecteur A) : pistes c=0-79:h=0-1, puis écriture sans pré-effacement.
Écriture lente : 2 commande(s) gw write, tête 0 puis tête 1 ; precomp tête 0 : 0=70:40=100:65=140 ; tête 1 : 0=70:40=100:65=140
Préchauffage du lecteur A : 5 min 00 s de lecture sans écriture avant l'écriture lente, pour stabiliser sa température.
…
>>> gw erase --drive=A --hfreq --tracks=c=0-79:h=0-1
…
>>> gw write --drive=A --erase-empty --no-verify --format=amiga.amigados --precomp 0=70:40=100:65=140 --tracks=h=0 "D:\Amiga\Workbench 1.3.adf"
Writing c=0-79:h=0
…
>>> gw write --drive=A --erase-empty --no-verify --format=amiga.amigados --precomp 0=70:40=100:65=140 --tracks=h=1 "D:\Amiga\Workbench 1.3.adf"
Writing c=0-79:h=1
…
Contrôle après écriture : relecture en flux de 160 piste(s) de l'image (3 tours).
…
Vérification du contenu : 160 piste(s) comparée(s) au flux que gw tire de l'image, aucune différence.
CONTRÔLE APRÈS ÉCRITURE : 160/160 pistes saines
```

Depuis la 12.12, pour un ADF écrit avec « Contrôler toutes les pistes », gw écrit sans sa vérification (`--no-verify`, sans `--retries`) : le contrôle compare lui-même chaque piste relue à l'image, et une ligne du journal le dit, « Vérification du contenu par l'application : … ». L'écriture de chaque tête en est nettement plus courte. Pour une image qui ne se prête pas à cette comparaison, les commandes gardent `--retries=10` et la vérification de gw. Voir [Vérification du contenu](Contrôle-après-écriture#vérification-du-contenu).

Les deux premières lignes viennent de la case « Mesurer la disquette avant l'écriture lente (…) » : sans courbe du lecteur, la disquette n'est mesurée ni sur l'image ni au motif. Aucune ligne de facteur ne suit : sans courbe du lecteur, l'écriture ne reçoit pas de facteur. La troisième annonce l'effacement haute fréquence des 160 pistes de l'image, double densité comme tout ADF de 880 Ko (voir [L'effacement avant l'écriture](Écriture#leffacement-avant-lécriture)). La quatrième annonce le plan : deux commandes `gw write` et la précompensation de chaque tête. La cinquième ouvre le [préchauffage du lecteur](#le-préchauffage-du-lecteur), dont les lectures sont omises ici. La commande `gw erase` efface ensuite les deux faces, avant la première écriture. Les deux commandes `gw write` ne diffèrent que par `--tracks=h=0` puis `--tracks=h=1`, ajoutés par l'écriture lente, et, après une calibration par tête, par la valeur de `--precomp`. Cette valeur vient de « Précomp. tête 0 » pour la première commande, de « Précomp. tête 1 » pour la seconde. gw confirme par `Writing c=0-79:h=0`, puis `h=1` : le disque est parcouru deux fois. Si la première commande échoue, la seconde n'est pas lancée. Les autres options sont expliquées dans [Écriture](Écriture#réglages-recommandés).

Le contrôle relit ensuite les 160 pistes (80 cylindres × 2 têtes) en une fois, sur trois tours chacune, puis les classe saines, à surveiller ou critiques. Voir [Contrôle après écriture](Contrôle-après-écriture).

### Le préchauffage du lecteur

La température du lecteur modifie son besoin de précompensation. Avant une écriture lente, l'application relit donc la disquette insérée, sans rien y écrire, pendant 5 minutes au plus par défaut. Une calibration complète commence par le [même préchauffage](Précompensation-et-calibration#le-préchauffage-du-lecteur) : la disquette est ainsi écrite dans l'état du lecteur où sa précompensation a été mesurée. Le préchauffage précède toute écriture lente : écriture « Soignée » de la page « Écrire », « ÉCRIRE LA DISQUETTE » avec « Écriture lente » cochée, restauration, écriture qui suit une calibration. Quand la disquette est d'abord mesurée, il précède la mesure.

Pendant le préchauffage :

- la ligne sous « Calibration précomp : » affiche l'avancement : « Préchauffage avant l'écriture : … %, reste environ … (lecteur A, lecture …, sans écriture) » ;
- la barre d'état affiche « Préchauffage en cours... » ;
- la page « Accueil » affiche, à la place de son titre, « Préchauffage avant l'écriture lente : lecteur A », avec la barre de progression et la même ligne d'avancement (voir [Progression d'une calibration](Autres-onglets#progression-dune-calibration)) ;
- le bouton « Passer le préchauffage » apparaît dans la barre du bas, à droite d'« Arrêter » ; « Enregistrer » et « Réinitialiser » disparaissent le temps du préchauffage. Ce bouton termine le préchauffage à la fin de la lecture en cours, puis l'écriture commence ;
- « Arrêter » interrompt le préchauffage et annule l'écriture. Rien n'est écrit, et le journal note `Écriture annulée : préchauffage du lecteur interrompu.`

Le préchauffage est réduit, ou sauté, si le lecteur vient de travailler, par exemple juste après une calibration. Le journal l'indique :

```
Préchauffage du lecteur A sauté : lecteur déjà en activité pendant … (dernière commande terminée il y a …).
```

Pour écrire sans préchauffage, décochez la case « Préchauffer le lecteur avant l'écriture lente (…) », dans les options avancées de l'onglet Écriture. Ce choix est enregistré ; il vaut aussi pour l'écriture « Soignée » de la page « Écrire » et pour la restauration. La durée se règle dans le champ « Durée du préchauffage : » de l'onglet Écriture, de 0 à 30 minutes : voir [Régler la durée du préchauffage](Configuration-et-fichiers#régler-la-durée-du-préchauffage).

Une disquette protégée en écriture n'est signalée qu'au premier effacement ou à la première écriture, donc après le préchauffage : vérifiez sa protection avant de lancer l'écriture. Les règles du préchauffage sont dans [Règles du préchauffage](#règles-du-préchauffage).

### Si une piste est faible au contrôle

Une piste faible est réécrite seule, par la commande de sa tête et avec la précompensation de cette tête. En double densité, elle est d'abord effacée en haute fréquence, même case « Effacer avant d'écrire » décochée. Par exemple, pour la piste 41 de la tête 1 :

```
Réécriture des pistes faibles, passe 1/3 : 41.1
Effacement haute fréquence des pistes faibles avant leur réécriture (disquette double densité) : c=41:h=1.
>>> gw erase --drive=A --hfreq --tracks=c=41:h=1
…
>>> gw write --drive=A --erase-empty --retries=10 --format=amiga.amigados --precomp 0=70:40=100:65=140 --tracks=c=41:h=1 "D:\Amiga\Workbench 1.3.adf"
…
>>> gw read --drive=A --revs=3 --tracks=c=41:h=1 "…\GreaseweazleGUI\check-r1-0.scp"
```

`passe 1/3` est la première des 3 « Passes de réécriture : » autorisées. La relecture qui suit remesure cette seule piste.

Une zone qui se relit différemment d'un tour à l'autre sur la copie est jugée selon l'image :

- **L'image n'en contient pas** (image secteur comme un ADF, HFE v1 ou v2, piste stable d'une image SCP analysée) : c'est un défaut de la copie : disquette usée ou abîmée à cet endroit, ou d'un autre type que celle de la calibration, non distingués. La piste est réécrite comme une piste faible, et le journal l'annonce : `Contrôle : zone instable d'un tour à l'autre sur la copie, piste(s) … : la source n'en contient pas, défaut probable du support. Ces pistes sont traitées comme faibles.`
- **L'image peut en contenir** (IPF, HFE v3, EDSK, flux .raw, .kf, .a2r ou .ctr, image SCP dont l'analyse a échoué, piste SCP à courte zone instable ou de stabilité non mesurable) : l'application ne peut pas savoir si la zone vient de la source. Une telle piste, saine par ailleurs, est « NON JUGÉE (zone instable) » : elle n'est ni réécrite ni comptée parmi les pistes saines.

Si des pistes restent faibles après les passes de réécriture, le verdict le dit, par exemple `CONTRÔLE APRÈS ÉCRITURE : 1 piste(s) encore faible(s) après 3 passe(s) de réécriture : 42.1  ->  autre type de disquette ou usure, non distingués ; essayez une autre disquette`. Recopiez alors l'image sur une autre disquette. Le détail des verdicts est dans [Contrôle après écriture](Contrôle-après-écriture).

### Première écriture lente depuis la Bibliothèque

Même image, cette fois écrite depuis la Bibliothèque, avec la carte « Soignée » de la page « Écrire », sans calibration existante. « Ce qui va se passer » annonce d'abord, en orange, « Calibration automatique par tête du lecteur (…) : un motif de test est écrit sur la disquette, puis l'image. ». Après « ÉCRIRE LA DISQUETTE », le journal commence ainsi :

```
Image sélectionnée : D:\Amiga\Workbench 1.3.adf
Écriture lente : image entière, profil Auto, effacement avant l'écriture (haute fréquence en double densité, pré-effacement en haute densité), effacement des pistes vides, tête 0 puis tête 1, contrôle de toutes les pistes, 3 passes de réécriture ; vérification du contenu par l'application quand elle s'applique, sinon vérification gw, 10 essais.
Aucune calibration par tête pour la famille Standard 2 us : calibration automatique, puis écriture.
```

La deuxième ligne liste les réglages appliqués à l'onglet Écriture. La troisième annonce la calibration par tête de la famille « Standard 2 us », celle des disquettes double densité, dont un ADF fait toujours partie. La fenêtre « Calibration precomp » s'ouvre alors.

![La fenêtre Calibration precomp pendant une restauration, avec la case de la disquette sacrifiée](images/calibration-avertissement.png)

*La fenêtre d'avertissement, ici pendant une restauration, où elle parle de « la disquette de destination ». La durée estimée comprend le préchauffage et le conditionnement du lecteur (gw simulé). La ligne orange du compte à rebours n'apparaît qu'en écriture sans surveillance.*

Répondez comme pour toute écriture depuis la Bibliothèque (voir [Écriture](Écriture#depuis-la-bibliothèque-conseillé)). Si vous cochez la case de la disquette sacrifiée, le journal note `Calibration sur une disquette sacrifiée : la disquette à écrire sera redemandée avant l'écriture.` La calibration commence par le préchauffage du lecteur, puis prend quelques minutes en test standard. Après la première passe, le journal donne le bilan du contrôle de la disquette et de la vitesse du lecteur, par exemple :

```
Contrôle de surface (passe 1, motif écrit sans précompensation) : face 0 : 9 cylindres, 0 défectueux, … ; face 1 : 9 cylindres, 0 défectueux, … ; contrôle partiel en test standard, cylindres de test seulement.
Contrôle de vitesse et de densité (passe 1) : face 0 : tour de … ms en médiane (200 ms attendues), flux à … % du motif ; face 1 : tour de … ms en médiane (200 ms attendues), flux à … % du motif.
```

Si la disquette paraît très défectueuse, ou si le lecteur ne tourne pas à la bonne vitesse, la fenêtre « Contrôle de surface » s'ouvre : voir [La calibration avant l'écriture](Écriture#la-calibration-avant-lécriture). À la fin, le journal donne le profil de chaque tête, préfixé par `[tête 0]` ou `[tête 1]`, puis :

```
Courbe obtenue avec le calcul de calibration v12.10.
Profils par tête enregistrés dans la configuration et appliqués par le mode Auto en écriture lente à toute image Standard 2 us.
Calibration terminée : écriture de l'image avec le profil obtenu.
```

Entre les deux dernières lignes peuvent s'ouvrir la fenêtre de décision, si le résultat est douteux, puis la fenêtre qui redemande la disquette à écrire, si vous avez coché la case. Ces deux fenêtres sont décrites dans [Précompensation et calibration](Précompensation-et-calibration).

L'écriture se poursuit comme dans le premier exemple, chaque commande avec le profil calibré de sa tête. Son préchauffage est en général sauté, car la calibration vient de faire travailler le lecteur. Cette écriture ne mesure pas la disquette : la calibration vient d'être faite sur elle, ou sur une disquette sacrifiée. Le journal donne, avant la ligne « Écriture lente : … », le facteur de chaque tête : 1 tant qu'aucune mesure sur l'image n'a été faite avec ce lecteur et le calcul de calibration actuel (voir [Le facteur du lecteur](Précompensation-et-calibration#le-facteur-du-lecteur)).

Les écritures lentes suivantes d'une image de la même famille ne recalibrent pas le lecteur. Avec la case de la mesure cochée, son réglage par défaut, elles mesurent en revanche chaque nouvelle disquette, par défaut sur l'image, après la confirmation de cette mesure : voir ci-dessous. Il en va de même avec « Test rapide : niveau et forme par disquette ».

### La mesure de la disquette avant l'écriture

Sur un même lecteur, deux disquettes ne demandent pas toujours la même précompensation (voir [Principe](Précompensation-et-calibration#principe)). Avant une écriture lente, l'application mesure donc la disquette à écrire, si la case « Mesurer la disquette avant l'écriture lente (…) » est cochée. Cette case, dans le cadre « 2. Disquette et lecteur » de l'onglet Écriture, est cochée par défaut. Elle n'est active qu'avec « Écriture lente ». Avec « Test rapide : niveau et forme par disquette », elle devient « Mesurer la disquette avant l'écriture : toujours en « Test rapide » (…) », cochée et verrouillée : la disquette est alors mesurée au motif avant toute écriture, rapide ou lente. Son choix est enregistré et vaut pour « ÉCRIRE LA DISQUETTE », pour l'écriture « Soignée » de la page « Écrire » et pour la restauration. La page « Paramètres », thème « Mesure de la disquette », reprend la case et la liste qui suit : « Mesurer la disquette avant une écriture lente » et « Type de mesure ».

Sous la case, la liste « Mesure : » choisit la mesure faite avant une écriture lente. Le texte de la case la rappelle :

| Choix de la liste « Mesure : » | Texte de la case | Mesure |
|---|---|---|
| « sur l'image à écrire (environ 12 min) », le choix par défaut | « … : précompensation mesurée sur l'image (environ 12 min) » | 40 cylindres de l'image écrits à trois niveaux de la courbe du lecteur et relus ; l'image est écrite, tête par tête, avec le facteur où l'asymétrie relue s'annule, à défaut celui de la meilleure marge. Images double densité MFM seulement : voir « La mesure sur l'image à écrire » ci-dessous. |
| « rapide, au motif (1 à 2 min) » | « … : niveau de précompensation et état de la surface (environ 1 min) » | La calibration rapide des versions précédentes, sur le motif de test : voir « La calibration rapide au motif » ci-dessous. |
| « complète, au motif (26 à 31 min) » | « … : précompensation et état de la surface » | La disquette à écrire est mesurée sur tous ses cylindres, une courbe par tête, sans modifier la référence du lecteur : voir [La mesure complète de cette disquette](Précompensation-et-calibration#la-mesure-complète-de-cette-disquette). |

Le choix est enregistré ; la liste n'est active qu'avec « Écriture lente » et la case cochée. À sa droite, la liste « Lecteur cible : » désigne le lecteur qui relira la disquette. Depuis la 12.11, avec un autre lecteur que « (même lecteur) », la case et la liste « Mesure : » restent actives : la disquette est mesurée par le lecteur qui écrit, comme pour lui-même, puis sa courbe est multipliée cylindre par cylindre par le facteur de la calibration croisée. Sans courbe propre du lecteur qui écrit pour la famille de l'image, elles sont inactives, et l'image est écrite avec la courbe croisée telle quelle (voir [Écrire pour un lecteur cible](Écriture#écrire-pour-un-lecteur-cible)).

Le « Test rapide » et la restauration mesurent toujours au motif. Une image qui ne se prête pas à la mesure sur l'image est mesurée au motif, avec une ligne au journal. Dans tous ces cas, avec « rapide, au motif » ou « complète, au motif » dans la liste « Mesure : », et quand la case est décochée, l'écriture reçoit le [facteur du lecteur](Précompensation-et-calibration#le-facteur-du-lecteur) pour la marque de la disquette : la médiane de ses dernières mesures sur l'image de cette marque, 1 tant qu'aucune n'est faite. Depuis la 12.11, quand ces mesures s'étendent de plus de 0,15 d'une disquette à l'autre, la ligne « Ce qui va se passer », l'infobulle de cette case (sauf en écriture rapide et au « Test rapide », où la case est grisée et son infobulle ne s'affiche pas) et le journal de l'écriture le disent avant l'écriture, avec le geste qui ferait mesurer cette disquette sur l'image selon l'onglet : cocher la case, choisir la mesure « sur l'image à écrire », choisir le test standard ou fin plutôt que le « Test rapide », ou écrire en écriture lente. Par exemple, case décochée : `Facteur de la marque « … » dispersé sur ce lecteur (tête 0 : étendue … sur 3 mesures) : la médiane appliquée peut être loin du facteur de cette disquette ; pour mesurer celle-ci au lieu d'appliquer la médiane, cochez « Mesurer la disquette avant l'écriture lente », avec la mesure « sur l'image à écrire ».` Une image long track écrite avec le facteur 1, faute de mesure de la marque, reçoit au journal un conseil semblable. Rien de cela en restauration, pour une image qui ne se prête pas à la mesure sur l'image, ni quand la mesure sur l'image détermine déjà le facteur. Le facteur appliqué ne change pas.

#### La mesure sur l'image à écrire

La mesure sur l'image juge la précompensation sur le contenu même de l'image. Depuis la 12.11, elle règle le facteur sur l'asymétrie relue, et la marge de lecture ne décide plus qu'à défaut. Son principe est expliqué dans [La mesure sur l'image à écrire](Précompensation-et-calibration#la-mesure-sur-limage-à-écrire). Elle demande une courbe du lecteur qui écrit pour la famille de l'image : les courbes par tête si elles sont à jour, sinon la courbe commune pour les deux têtes.

1. La fenêtre « Mesure de la disquette » s'ouvre, sous le bandeau « Mesure de la disquette sur l'image ». Elle indique le lecteur, le nombre de cylindres mesurés, les niveaux de la courbe du lecteur, la durée avant l'écriture de l'image, et rappelle que ces pistes reçoivent 3 écritures de plus, ainsi que la durée et l'écriture qu'ajoute une quatrième passe. Case « Effacer avant d'écrire » cochée, elle précise que ces pistes sont effacées en haute fréquence avant chaque passe, durée comprise. Depuis la 12.9, sa liste « Marque de la disquette insérée : », pré-remplie avec la dernière marque choisie, accepte un nom libre : marque, année ou lot. Elle propose « (non précisée) », les marques déjà mesurées par ce lecteur pour cette famille d'images (« … - facteur mémorisé le … »), celles d'un ancien calcul (« … - à remesurer (calcul changé) »), puis les autres marques connues. Le facteur mesuré est mémorisé pour ce lecteur et cette marque. La fenêtre n'a pas de compte à rebours :
   - « Mesurer puis écrire » lance la mesure ;
   - « Écrire sans mesure » écrit tout de suite l'image avec le facteur du lecteur pour la marque choisie, ou avec la courbe du lecteur telle quelle si cette marque n'a pas de mesure : `Mesure sur l'image non faite à votre demande : écriture avec le facteur du lecteur.` ;
   - « Fermer », Échap ou la croix n'écrivent rien : `Écriture annulée : mesure de la disquette non lancée.`

   ![La fenêtre Mesure de la disquette, avec la marque et la case Retenir ce choix](images/mesure-disquette.png)

   *La fenêtre « Mesure de la disquette » : durée annoncée, « Marque de la disquette insérée : », case « Retenir ce choix et ne plus afficher cette fenêtre (modifiable dans Paramètres) », boutons « Mesurer puis écrire » et « Écrire sans mesure » (lecteur et valeurs fictifs).*

   **Retenir ce choix.** Depuis la 12.12, la case « Retenir ce choix et ne plus afficher cette fenêtre (modifiable dans Paramètres) » garde votre réponse, « Mesurer puis écrire » ou « Écrire sans mesure ». Les écritures suivantes ne montrent plus la fenêtre, et la marque est celle choisie dans « Marque de la disquette : » de la page « Écrire ». « Ce qui va se passer » l'annonce, par exemple « sans mesure de la disquette (choix retenu dans Paramètres) » ; l'écriture applique alors le facteur mémorisé pour cette marque, ou la courbe du lecteur telle quelle si la marque n'a jamais été mesurée. Pour changer ce choix ou faire revenir la fenêtre, ouvrez la page « Paramètres », thème « Mesure de la disquette », ligne « Fenêtre de la mesure » : « Demander à chaque fois », « Mesurer la disquette, sans demander » ou « Écrire sans mesure, sans demander ».

   Avec la case « Écriture sans surveillance » de l'onglet « Écriture » cochée, la fenêtre ne s'affiche pas : la mesure est lancée avec la dernière marque choisie, et le journal le dit (`Mesure de la disquette : fenêtre non affichée (écriture sans surveillance) : mesure sur l'image, marque « … ».`). Voir [Écriture sans surveillance](Écriture#écriture-sans-surveillance).
2. Si la case « Préchauffer le lecteur avant la calibration complète (…) » est cochée, le lecteur est préchauffé, sans écriture, avant la mesure. Ce préchauffage est réduit ou sauté si le lecteur vient de travailler, et « Passer le préchauffage » l'écourte.
3. Trois passes suivent. Case « Effacer avant d'écrire » cochée, chacune commence par effacer ses pistes en haute fréquence. Chacune écrit ensuite les 40 cylindres de la mesure, tête 0 puis tête 1, avec le contenu de l'image et les options de l'écriture lente, toujours sans la vérification de gw depuis la 12.11, puis les relit sur 3 tours. La ligne sous « Calibration précomp : » affiche l'avancement, par exemple « Mesure de la disquette sur l'image : 41 %, reste environ 5 min 10 s (passe 2/3, tête 0 puis tête 1, écriture) ». La page « Accueil » affiche aussi « Mesure de la disquette en cours : lecteur A, … ». Après la troisième passe, si l'optimum d'une tête atteint 0,9 fois la courbe du lecteur ou plus, ou si sa marge n'a pas de sommet, une quatrième passe écrit les mêmes cylindres à 1,6 et 1 fois la courbe, soit environ 3 minutes de plus : `Mesure sur l'image : optimum au-dessus des niveaux mesurés (tête … : k ≈ …) : 4e passe aux niveaux 1,6 et 1 (environ … min de plus).`
4. À la fin, le journal donne, pour chaque tête, le facteur par l'asymétrie, celui de la marge et celui qui est appliqué. L'image est aussitôt écrite avec ces facteurs, sans fenêtre de décision : `Mesure de la disquette sur l'image terminée en … : écriture de l'image avec le facteur mesuré.` Quand une tête n'écrit pas un facteur mesuré sur cette disquette, la ligne donne le facteur de chaque tête : `… : écriture de l'image (tête 0 : … ; tête 1 : …).` Le préchauffage de l'écriture est en général sauté, le lecteur venant de travailler.

« Arrêter », pendant la mesure, l'interrompt et annule l'écriture : `Calibration precomp interrompue`, puis `Écriture annulée : calibration interrompue.` Rien n'est enregistré, et les cylindres déjà mesurés gardent l'image à l'un des niveaux mesurés : réécrivez la disquette.

**Sans vérification de gw.** Depuis la 12.11, les écritures de la mesure se font sans la vérification de gw, que la case « Sans vérification » soit cochée ou non : la relecture qui suit chaque passe est la mesure elle-même. Auparavant, la vérification réécrivait une piste écrite à un niveau bas qu'elle ne décodait pas, et l'échec de ce niveau ne se voyait plus. La durée annoncée baisse d'environ un quart. L'écriture de l'image garde la vérification de gw, selon la case « Sans vérification » et le nombre d'essais, sauf quand le contenu est vérifié par l'application, depuis la 12.12 (voir [Vérification du contenu](Contrôle-après-écriture#vérification-du-contenu)).

**Une fenêtre qui ne se fige plus.** Depuis la 12.12, l'analyse de chaque relecture de la mesure, qui bloquait la fenêtre 6 à 10 secondes quatre ou cinq fois par écriture, passe en code compilé et traite les pistes en parallèle : elle est nettement plus rapide, le gain dépendant du poste. Les résultats ne changent pas : les marges, les comptes et les asymétries sont identiques, au dernier chiffre près, à ceux de la version précédente. Avec la case « Afficher les durées dans le journal » cochée, dans la page « Paramètres », le journal donne la durée de chaque passe.

**Arrêt de gw sur une piste.** Jusqu'à la 12.10, après ses nouveaux essais, gw pouvait refuser la vérification d'une piste et arrêter la commande (`Failed to verify Track …`). La mesure continue : la piste reste dans la mesure, à son niveau, et l'écriture de la tête reprend au cylindre suivant. Un second arrêt sur la même tête, à la même passe, écarte de cette passe les cylindres restants. Le journal le dit, par exemple `Mesure sur l'image : gw s'est arrêté sur la piste 55.1 (vérification refusée après les nouveaux essais) ; elle reste dans la mesure, à son niveau. Reprise de la tête 1 aux cylindres 56-59,65-69,75-79.`

**Pistes écartées.** Les pistes absentes de l'image, et les pistes longues ou protégées d'un IPF, sont écartées avant l'écriture. Depuis la 12.14, les pistes d'un IPF qui n'ont pas la longueur des autres pistes de l'image le sont aussi, avec la règle de la [précompensation selon la longueur de chaque piste](Écriture#précompensation-selon-la-longueur-de-chaque-piste-images-ipf) et la même case de la page « Paramètres » : elles ne répondent pas à la précompensation comme les autres, et l'écriture qui suit leur donne celle de leur longueur. Après les relectures, les pistes vides ou effacées, de longueur hors norme, ou qui ne se relisent en MFM à aucun niveau sont écartées aussi. Le journal les liste par raison, les pistes d'une autre longueur sous « longueur hors norme » : `Mesure sur l'image : pistes écartées : vides ou effacées : … ; longueur hors norme : … ; non écrites (arrêt de gw) : ….`

**Tête non mesurée.** Une tête qui garde trop peu de pistes exploitables, moins de 20 cylindres, reçoit le facteur du lecteur : `[tête 1] Facteur non mesuré (trop peu de pistes exploitables (… cylindres)) : facteur du lecteur appliqué (…).` Depuis la 12.13, si l'autre tête de la disquette a été mesurée, elle reprend son facteur, multiplié par le rapport habituel entre les têtes du lecteur : `[tête 1] Facteur non mesuré (…) : facteur repris de l'autre tête (…).` (voir [Le facteur du lecteur](Précompensation-et-calibration#le-facteur-du-lecteur)).

Le journal donne, par exemple (image fictive `exemple.ipf` de 84 cylindres, lecteur A, valeurs données à titre d'exemple) :

```
=== Mesure de la disquette sur l'image : lecteur A, marque « (non précisée) », image exemple.ipf (Standard 2 us) ; 40 cylindres (0-4,10-14,20-24,30-34,45-49,55-59,65-69,75-79), niveaux 1 ; 0,6 ; 0,25 × courbe du lecteur ; calibration du lecteur inchangée ===
Mesure sur l'image : relectures gardées dans …\GreaseweazleGUI\mesures-image (contenu-…-A-p*.scp, .json ; 5 dernières mesures conservées).
Mesure sur l'image : courbe du lecteur du … (une courbe par tête) ; précompensation écrite bornée à 0..400 ns.
Mesure sur l'image : disquette double densité, chaque passe commence par un effacement haute fréquence de ses pistes (gw erase --hfreq) ; écritures sans pré-effacement.
Préchauffage du lecteur A : 5 min 00 s de lecture sans écriture avant la mesure de la disquette sur l'image et l'écriture lente.
…
Mesure sur l'image : passe 1/3, tête 0 puis tête 1, c0-4 × 1 ; c10-14 × 0,6 ; c20-24 × 0,25 ; c30-34 × 1 ; …
>>> gw erase --drive=A --hfreq --tracks=c=0-4,10-14,20-24,30-34,45-49,55-59,65-69,75-79:h=0-1
…
>>> gw write --drive=A --erase-empty --no-verify --precomp 0=51:1=51:…:79=118 --tracks=c=0-4,10-14,20-24,30-34,45-49,55-59,65-69,75-79:h=0 "…\exemple.ipf"
…
>>> gw read --drive=A --revs=3 --tracks=c=0-4,10-14,20-24,30-34,45-49,55-59,65-69,75-79:h=0-1 "…\GreaseweazleGUI\mesures-image\contenu-…-A-p1.scp"
[tête 0] Mesure sur l'image, passe 1/3 (cylindre, niveau, précomp écrite -> marge fixe, ns) : c0 1,00 51 -> 797,7 ; c1 1,00 51 -> 798,7 ; …
…
[tête 0] Facteur par l'asymétrie : k = 0,77 ± 0,05 (jackknife par zone … ; pente … × 2/cellule, t = … ; … cylindres à 2 niveaux au moins, … pistes ; écart-type résiduel …).
[tête 0] Facteur mesuré : k = 0,80 ± 0,04 (courbure commune en ns … /ns, t = … ; écart entre zones χ²/ddl … ; 40 cylindres, 120 pistes dont … pondérées ; écart-type résiduel 10,6 ns).
[tête 0] Optimums par zone (cylindres : k ± incertitude) : c0-4 : 0,87 ± 0,20 ; c10-14 : non déterminé (± 0,62) ; …
[tête 0] Facteur appliqué : k = 0,77, par l'asymétrie.
[tête 1] Facteur par l'asymétrie : k = 0,70 ± … (…).
…
Mesure de la disquette sur l'image terminée en 11 min 10 s : écriture de l'image avec le facteur mesuré.
Facteur de précompensation de cette écriture (lecteur A, marque « (non précisée) ») : tête 0 × 0,77 (k 0,77 mesuré sur cette disquette) ; tête 1 × 0,70 (k 0,70 mesuré sur cette disquette). Courbe écrite = facteur × courbe, bornée à 0..400 ns ; une valeur déjà au-dessus n'est jamais augmentée.
Effacement haute fréquence avant l'écriture (disquette double densité, lecteur A) : pistes …, puis écriture sans pré-effacement.
Écriture lente : 2 commande(s) gw write, tête 0 puis tête 1 ; precomp tête 0 : … ; tête 1 : …
```

Depuis la 12.11, la ligne « Facteur par l'asymétrie » vient en premier : le facteur où l'asymétrie relue s'annule, son incertitude, la pente de l'asymétrie et son rapport t, les cylindres et les pistes retenus. Quand elle ne donne pas de résultat assez sûr, elle devient « Facteur par l'asymétrie non déterminé (…) : la marge décide. ». La ligne « Facteur appliqué » dit lequel est écrit, et signale un écart de plus de 0,3 entre les deux. La ligne « Facteur mesuré », celle de la marge, donne le facteur et son incertitude, la courbure commune de la marge et son rapport t à son erreur-type, l'écart entre les optimums des zones, le nombre de cylindres et de pistes retenus, avec celui des pistes que l'ajustement pondère moins, et la dispersion qui reste. La ligne suivante donne le facteur de chaque zone de 5 cylindres. Quand l'asymétrie n'a pas décidé, une réserve peut suivre : marge plate (t sous 2) ou facteur peu déterminé (incertitude au-delà de 0,25), et l'écriture prend alors le facteur mémorisé pour la marque, sinon la courbe du lecteur telle quelle ; ou optimum au-delà de 2 ou sous 0, et le facteur est ramené à cette borne. Quand l'asymétrie a décidé, la réserve dit seulement l'état de la marge, par exemple « Marge plate (t = …, il faut au moins 2) : pas de facteur par la marge. », et le facteur par l'asymétrie reste celui qui est écrit. Les profils de la ligne « Écriture lente : … » sont ceux de la courbe du lecteur multipliée par le facteur. Le format des lignes est détaillé dans [Calibration : détails techniques](Calibration-détails-techniques#mesure-sur-limage-à-écrire).

#### La calibration rapide au motif

Avec « rapide, au motif » dans la liste « Mesure : », ou quand l'image ne se prête pas à la mesure sur l'image, la mesure est une [calibration rapide](Glossaire#calibration-rapide). Elle reprend la forme des courbes par tête du lecteur, ou, à défaut et en restauration seulement, de sa courbe commune : c'est la [référence de forme](Glossaire#référence-de-forme). Elle mesure le [niveau](Glossaire#niveau-calibration-rapide) de chaque tête sur la disquette insérée, et sa forme si elle diffère de la référence : la courbe est alors adaptée à la disquette (voir [Calibration rapide adaptative](Glossaire#calibration-rapide-adaptative)). Le motif de test est écrit au plus 3 fois, sur 4 à 9 cylindres par tête, puis l'image les recouvre. La relecture de la première passe contrôle aussi la surface de ces cylindres et la vitesse du lecteur.

1. La fenêtre « Calibration precomp » s'ouvre. Elle commence par « Calibration rapide avant l'écriture : la disquette à écrire reçoit le motif de test sur ces seuls cylindres, au plus 3 fois, puis l'image. » et n'a pas de case de disquette sacrifiée. Elle propose « Marque de la disquette insérée : » (voir [La mémoire par marque de disquette](Précompensation-et-calibration#la-mémoire-par-marque-de-disquette)). Elle attend votre clic ; en écriture sans surveillance, la mesure démarre seule au bout de 120 secondes. « Annuler » n'écrit rien : `Écriture annulée : la calibration rapide n'a pas été lancée.`
2. Si la case du préchauffage est cochée, le lecteur est préchauffé avant la mesure. Le niveau est ainsi mesuré dans l'état du lecteur au moment de l'écriture.
3. La mesure prend 1 à 3 passes, 3 quand la forme est adaptée. Une courbe adaptée ouvre en général la fenêtre « Courbe adaptée à cette disquette », qui propose de mémoriser sa forme pour la marque. Un résultat douteux ouvre la fenêtre de décision de la calibration rapide avant l'écriture (voir [La calibration rapide](Précompensation-et-calibration#la-calibration-rapide)).
4. L'image est écrite avec le niveau mesuré, ou la courbe adaptée. Après une courbe adaptée, toutes les pistes sont contrôlées après l'écriture, même case « Contrôler toutes les pistes » décochée. Le préchauffage de l'écriture est en général sauté, car la mesure vient de faire travailler le lecteur.

Le profil mesuré ne vaut que pour cette disquette : à la fin de l'écriture, contrôle compris, les champs de précompensation reprennent le profil du lecteur. Le journal donne, par exemple :

```
=== Calibration rapide : lecteur A, image Workbench 1.3.adf (Standard 2 us, une courbe par tête) ===
…
Contrôle de surface de la disquette (calibration rapide, passe 1, cylindres mesurés seulement) : face 0 : … ; face 1 : ….
Contrôle de vitesse et de densité (passe 1) : face 0 : tour de … ms en médiane (200 ms attendues), flux à … % du motif ; face 1 : ….
…
Niveau retenu : tête 0 … ns, tête 1 … ns.
Calibration rapide terminée : écriture de l'image avec le niveau mesuré.
…
Préchauffage du lecteur A sauté : lecteur déjà en activité pendant … (dernière commande terminée il y a …).
```

Les deux lignes du contrôle donnent toujours le bilan de chaque face, sur les seuls cylindres mesurés. Quelques pistes défectueuses ajoutent `Contrôle de surface : défaut ponctuel de la disquette (…) ; la calibration rapide continue.` Une disquette douteuse ajoute `Contrôle de surface : disquette douteuse (…) ; la calibration rapide continue, avec une réserve si la fenêtre de décision s'ouvre.` Si la fenêtre de décision s'ouvre ensuite pour une autre raison, elle cite la réserve « support : … ». Les cas où la disquette n'est pas mesurée sont dans [Règles de la mesure de la disquette](#règles-de-la-mesure-de-la-disquette).

#### Si la disquette à écrire paraît défectueuse

La fenêtre « Disquette à écrire défectueuse » s'ouvre après la première passe de la mesure au motif, avant l'écriture de l'image, si la disquette paraît nettement défectueuse sur les cylindres mesurés. Les critères sont ceux du défaut grossier de la calibration complète (voir [Le contrôle de surface de la première passe](Précompensation-et-calibration#le-contrôle-de-surface-de-la-première-passe)). Le journal note `Contrôle de surface : disquette à écrire défectueuse (…) : décision demandée.`

La fenêtre liste les défauts face par face et prévient que l'image risque d'être mal écrite et mal relue. Elle n'a pas de compte à rebours : une écriture lente lancée sans surveillance l'attend.

- « Écrire quand même » : la mesure se poursuit, puis l'image est écrite sur cette disquette (`Contrôle de surface : écriture poursuivie sur cette disquette à votre demande.`). Si la mesure ne donne ensuite aucun niveau exploitable, l'image est écrite avec la courbe du lecteur : `Mesure de la disquette sans niveau exploitable : écriture poursuivie à votre demande avec la courbe du lecteur, sans niveau mesuré.`
- « Arrêter », Échap ou la croix : l'image n'est pas écrite (`Contrôle de surface : écriture arrêtée à votre demande, l'image n'est pas écrite.`). Les cylindres mesurés portent déjà le motif de test. Une restauration s'arrête.

Quand seule la vitesse du lecteur est en cause, la fenêtre s'intitule « Contrôle de surface » et commence par « Le lecteur ne tourne pas à la vitesse de ce type de disquette. ». Une autre disquette n'y changerait rien : voir [Le lecteur ne tourne pas à la bonne vitesse](Précompensation-et-calibration#le-lecteur-ne-tourne-pas-à-la-bonne-vitesse).

## En cas de problème

| Situation | Que faire |
|---|---|
| « Écriture lente : le champ Pistes ne sélectionne ni la tête 0 ni la tête 1. » | « Pistes : » contient par exemple `h=2`. Videz le champ, ou corrigez `h=`. |
| « Écriture lente : nombre de faces de l'image inconnu (…) » | L'application ignore si l'image IMG, ST, D64… a une ou deux faces. Indiquez `h=0-1` (deux faces) ou `h=0` (une face) dans « Pistes : », ou décochez « Effacer les pistes vides ». Les cartes « Rapide » et « Soignée » de la page « Écrire » la décochent d'elles-mêmes. |
| L'écriture ne commence qu'après plusieurs minutes de lectures | C'est le [préchauffage du lecteur](#le-préchauffage-du-lecteur). Pour écrire tout de suite, cliquez sur « Passer le préchauffage », ou décochez la case « Préchauffer le lecteur avant l'écriture lente (…) » avant de lancer l'écriture. |
| Fenêtre « Mesure de la disquette » à chaque écriture lente | C'est la [mesure sur l'image](#la-mesure-sur-limage-à-écrire), environ 12 minutes. « Écrire sans mesure » écrit tout de suite avec le facteur du lecteur. Pour ne plus la voir, cochez sa case « Retenir ce choix et ne plus afficher cette fenêtre (modifiable dans Paramètres) », décochez « Mesurer la disquette avant l'écriture lente (…) » dans le cadre « 2. Disquette et lecteur » de l'onglet Écriture, ou choisissez « rapide, au motif » dans la liste « Mesure : ». Décocher la case convient à un lecteur déjà mesuré plusieurs fois, mais l'écriture ne s'adapte plus à chaque disquette. |
| `Facteur de la marque « … » dispersé sur ce lecteur (…) : la médiane appliquée peut être loin du facteur de cette disquette ; pour mesurer celle-ci au lieu d'appliquer la médiane, ….` ou `Aucun facteur mesuré pour la marque « … » sur ce lecteur : en long track, le meilleur facteur s'écarte souvent de 1 ; pour le mesurer, ….` | Conseil : l'écriture applique, sans mesurer cette disquette sur l'image, la médiane des dernières mesures de la marque sur ce lecteur, dispersées de plus de 0,15, ou le facteur 1 en long track. La ligne « Ce qui va se passer » signale aussi le facteur dispersé, avant l'écriture, de même que l'infobulle de la case de la mesure, sauf en écriture rapide et au « Test rapide », où cette case est grisée et son infobulle ne s'affiche pas. Rien d'obligatoire : l'écriture se poursuit avec ce facteur. Pour mesurer cette disquette, faites le geste que donne la fin de la ligne : en général, écriture lente, case « Mesurer la disquette avant l'écriture lente (…) » cochée et « sur l'image à écrire » choisi dans la liste « Mesure : », sans « Test rapide ». Voir [La mesure de la disquette avant l'écriture](#la-mesure-de-la-disquette-avant-lécriture). |
| Fenêtre « Calibration precomp » à chaque écriture lente, avec « Calibration rapide avant l'écriture : … » | C'est la [calibration rapide au motif](#la-calibration-rapide-au-motif), choisie dans la liste « Mesure : » ou faite à la place de la mesure sur l'image. Laissez la disquette à écrire dans le lecteur. Pour écrire sans mesure, décochez « Mesurer la disquette avant l'écriture lente (…) » dans le cadre « 2. Disquette et lecteur » de l'onglet Écriture. |
| `Mesure sur l'image non faite (…) : calibration rapide au motif avant cette écriture.` | L'image ou le contexte ne se prête pas à la mesure sur l'image, pour la raison entre parenthèses : élément `hswap`, `h0.off` ou `h1.off` dans « Pistes : », aucune courbe du lecteur, courbe d'un autre lecteur ou plus courte que l'image, moins de 20 cylindres, trop de pistes exclues. La calibration rapide au motif la remplace si elle est possible ; sinon, la ligne suivante en donne la raison. Le facteur du lecteur s'applique ensuite. Voir [Règles de la mesure de la disquette](#règles-de-la-mesure-de-la-disquette). |
| `Mesure sur l'image : gw s'est arrêté sur la piste …` | gw a refusé la vérification d'une piste pendant la mesure. Rien n'est à faire : la mesure continue et reprend la tête au cylindre suivant. Si cela revient souvent sur la même face, la disquette y est faible : préférez-en une autre pour une image importante. |
| `Mesure sur l'image : relecture absente ou illisible (…) : mesure arrêtée.` | La relecture d'une passe a échoué : l'écriture est annulée et rien n'est enregistré. Vérifiez la disquette et le lecteur, puis relancez l'écriture. |
| `Écriture annulée : une commande gw est déjà en cours, mesure de la disquette non lancée.` | Une autre opération occupait gw. Attendez sa fin, puis relancez l'écriture. |
| `[tête …] Facteur non mesuré (…) : facteur du lecteur appliqué (…).` | Cette tête n'a pas gardé assez de pistes exploitables. Elle reçoit le facteur du lecteur ; l'autre tête garde le sien. |
| `[tête …] Facteur non mesuré (…) : facteur repris de l'autre tête (…).` | Depuis la 12.13 : cette tête n'a pas gardé assez de pistes exploitables, mais l'autre tête a été mesurée : elle reprend son facteur, au rapport habituel entre les têtes du lecteur. |
| Fenêtre « Disquette à écrire défectueuse » | La disquette à écrire paraît nettement défectueuse sur les cylindres mesurés. Cliquez sur « Arrêter » et relancez avec une autre disquette, ou sur « Écrire quand même » : voir [Si la disquette à écrire paraît défectueuse](#si-la-disquette-à-écrire-paraît-défectueuse). |
| `Mesure de la disquette avant l'écriture non faite : …` | La disquette n'a pas été mesurée, pour la raison que donne la ligne, et l'image est écrite sans mesure : voir [Règles de la mesure de la disquette](#règles-de-la-mesure-de-la-disquette). |
| `Préchauffage du lecteur … arrêté après 2 lectures de suite sans aboutir …` | Les lectures échouent : Greaseweazle, lecteur ou disquette absent. L'écriture commence quand même et signale le défaut s'il persiste. Vérifiez la disquette et la lettre du lecteur. |
| `Disk is Write Protected` après le préchauffage | La protection n'est détectée qu'au premier effacement ou à la première écriture. Retirez-la, puis relancez l'écriture. En double densité, le journal affiche aussi `ERREUR : l'effacement a échoué …`. |
| Image haute densité : `Image haute densité (…) : pas de calibration par tête à jour pour la famille Haute densité 1 us (…) : écriture avec le profil …` | L'écriture lente ne calibre jamais en haute densité. Sans courbes par tête, elle écrit avec la courbe commune haute densité, sinon avec le profil d'origine. Pour des courbes par tête, cochez « Une courbe par tête (écriture lente et restauration) » dans la fenêtre de la carte « Calibrer le lecteur » de l'Accueil, ou cliquez sur « Calibrer » dans l'onglet Écriture, « Écriture lente » cochée, sur une disquette haute densité sacrifiée. |
| Fenêtre « Contrôle de surface » pendant la calibration | La disquette insérée paraît très défectueuse, ou le lecteur ne convient pas à ce type de disquette : voir [La calibration avant l'écriture](Écriture#la-calibration-avant-lécriture). |
| La calibration s'arrête sur « … le décalage ne varie pas avec la précompensation écrite, cette face n'a pas été écrite (tête ou circuit d'écriture défaillant ?) » | Une tête n'écrit pas, et rien n'est enregistré. Essayez une autre disquette ; si le message revient, la tête ou le lecteur est en cause. |
| Vous avez changé de lecteur | L'application ne reconnaît pas le lecteur branché : les courbes sont rangées sous le lecteur choisi, connexion ou lecteur nommé. Enregistrez le nouveau lecteur par « Ajouter un lecteur… » de la page « Lecteurs », choisissez-le dans « Lecteur qui écrit les disquettes : », puis calibrez-le sur une disquette sacrifiée par « Calibrer le lecteur qui écrit… », avec une courbe par tête. Un lecteur remplacé sur la même connexion sans être enregistré garde les courbes de l'ancien : ni la page « Écrire » ni la restauration ne s'en aperçoivent. Voir [Courbes par lecteur](Précompensation-et-calibration#courbes-par-lecteur). |
| Le contrôle réécrit plus de pistes qu'avant | Le réglage du jitter de l'Accueil est peut-être plus strict que « Standard (120 / 250 ns) » : voir [Réglage du jitter](#réglage-du-jitter). |
| Pistes « NON JUGÉE (zone instable) » | L'image peut contenir des zones faibles, ou l'application n'a pas pu juger la piste de l'image SCP. L'essai de la disquette sur la machine d'origine tranche. |
| `Contrôle : … piste(s) déjà hors norme dans l'original, non réécrite(s) : …` | Ces pistes ont déjà trop d'erreurs dans l'image SCP ou dans l'original : protection comme Copylock, ou défaut d'origine. Une réécriture ne les corrigerait pas, et le contrôle ne les compte pas. L'essai de la disquette sur la machine d'origine tranche. |
| Des pistes restent faibles après les 3 passes | Recopiez l'image sur une autre disquette ; voir [Contrôle après écriture](Contrôle-après-écriture). |
| `Écriture refusée : le test rapide n'a pas de référence utilisable pour cette image (…). Rien n'a été écrit.` | Le test rapide n'a pas de courbes par tête utilisables comme référence : faites-les d'abord sur une disquette sacrifiée. Voir [Activer le test rapide](Précompensation-et-calibration#activer-le-test-rapide). |
| Message de la calibration (`Écriture annulée : …`, avertissement validé automatiquement après 120 s, « Forme non conforme à la référence : … »), ou image écrite sur la disquette sacrifiée | Voir « En cas de problème » dans [Écriture](Écriture#en-cas-de-problème) et dans [Précompensation et calibration](Précompensation-et-calibration#en-cas-de-problème). |

Autres cas : [Dépannage](Dépannage).

## Détails techniques

### Pourquoi deux commandes

gw n'applique `--precomp` que par cylindre : dans une même commande, les deux faces d'un cylindre reçoivent la même valeur. Écrire chaque tête par sa propre commande `gw write` est le seul moyen de donner à chaque tête sa propre précompensation. Le disque est balayé deux fois, d'où la durée.

### Règles

- Un champ de précompensation vide écrit la tête correspondante sans `--precomp`. La case placée devant le premier champ, « Précomp. tête 0 (--precomp) : », vaut pour les deux têtes : décochée, aucune tête ne reçoit `--precomp`. Pour retirer la précompensation d'une seule tête, videz son champ en profil « Manuel », qui ne le remplit pas de nouveau.
- Le champ « Pistes : » est respecté : `c=0-9:h=1` n'écrit que la tête 1. Les éléments `step`, `h0.off`, `h1.off` et `hswap` sont repris dans les deux commandes. Un champ qui ne retient ni la tête 0 ni la tête 1, comme `h=2`, est refusé.
- Avec `hswap`, la tête logique 0 est écrite par la tête physique 1. Les champs « Précomp. tête 0 » et « Précomp. tête 1 » correspondent aux têtes physiques, celles que mesure la calibration : chaque tête logique reçoit donc le profil de la tête physique qui l'écrit.
- Sans `c=` dans « Pistes : », gw garde les cylindres du format, ou `c=0-81` sans format, comme pour une écriture normale.
- Sans `h=`, l'application écrit les têtes que déclare l'image : IPF, HFE, ADF, et SCP d'après sa table des pistes. Pour une image à une seule face, elle n'écrit que cette tête et l'annonce (`Écriture lente : image à une seule face, seule la tête 0 est écrite.`). Pour les autres images (IMG, ST, D64...), le nombre de faces dépend du format. Si « Effacer les pistes vides » est coché, l'écriture est alors refusée tant que `h=0-1` ou `h=0` n'est pas indiqué : gw effacerait sinon toute la tête 1 d'un format simple face, par exemple la face B d'une disquette flippy.
- En double densité, case « Effacer avant d'écrire » cochée, l'effacement `gw erase --hfreq` des pistes des deux têtes suit le préchauffage et précède la commande de la tête 0. Sur une disquette identique à l'original, en restauration, chaque tête est effacée juste avant sa commande. Voir [L'effacement avant l'écriture](Écriture#leffacement-avant-lécriture).
- Si la commande de la tête 0 échoue ou reste incomplète, par exemple sur une disquette protégée en écriture, celle de la tête 1 n'est pas lancée. De même, un effacement refusé empêche toute écriture.
- Avec « Contrôler toutes les pistes », le contrôle relit les pistes écrites par les deux commandes et cumule leurs nouveaux essais. Les réécritures de pistes faibles se font aussi tête par tête.
- **Facteur de chaque tête.** En profil « Auto (selon image) », pour une image double densité dont la courbe vient du lecteur qui écrit, le profil de chaque tête est multiplié par son facteur avant d'être transmis à gw : facteur mesuré sur l'image juste avant, sinon [facteur du lecteur](Précompensation-et-calibration#le-facteur-du-lecteur). Une écriture pour un lecteur cible reçoit de même le facteur mesuré par le lecteur qui écrit, puis le facteur par cylindre de la calibration croisée (voir [Écrire pour un lecteur cible](Écriture#écrire-pour-un-lecteur-cible)). Les champs de précompensation ne changent pas : le journal donne le facteur, puis les profils réellement transmis, sur la ligne « Écriture lente : … precomp tête 0 : … ». Les réécritures du contrôle après écriture gardent ces profils. Avec `hswap`, chaque profil reçoit le facteur de la tête physique qui l'écrit.
- Avec un facteur de 1, les profils transmis sont exactement ceux de la version 12.8. Le journal donne pourtant la ligne du facteur à chaque écriture qui en reçoit un, par exemple `Facteur de précompensation de cette écriture (lecteur A, marque « (non précisée) ») : tête 0 × 1,00 (k 1 (aucune mesure de ce lecteur pour la marque « (non précisée) »)) ; …`. Si les seules mesures du lecteur viennent d'un autre calcul de calibration, la parenthèse devient « k 1 (mesures de ce lecteur faites avec un autre calcul de calibration, à refaire) » : refaites une mesure sur l'image.
- Un profil autre qu'« Auto (selon image) », la case « Précomp. tête 0 (--precomp) : » décochée, une image haute densité, flux, FM ou GCR, ou une courbe d'un autre lecteur ne reçoivent pas de facteur. Le journal ne le signale que si le facteur du lecteur diffère de 1, par exemple `Facteur mesuré du lecteur A (tête 0 × 0,77, tête 1 × 0,70) non appliqué à cette écriture : profil précomp. « Manuel ».`

Les réglages posés par l'écriture « Soignée » de la page « Écrire », et les cas où il écrit sans calibration, sont décrits dans [Écriture](Écriture#ce-que-règlent-les-cartes-rapide-et-soignée).

### Règles du préchauffage

- **Durée.** Champ « Durée du préchauffage : » de l'onglet Écriture : 5 minutes par défaut, de 0 à 30 minutes, enregistrée dans la configuration. À 0, ni l'écriture lente ni la calibration complète ne préchauffent le lecteur, et la case affiche « Préchauffer le lecteur avant l'écriture lente (désactivé : durée du préchauffage à 0) ». Une fois lancé, le préchauffage fait au moins une lecture. Il s'arrête à la durée prévue, ou quand il en reste moins d'une demi-lecture.
- **Lecteur qui vient de travailler.** Si la dernière commande gw qui a fait tourner son moteur s'est terminée il y a moins de 5 minutes, la durée est réduite du temps d'activité continue du lecteur. Cette activité s'interrompt après 5 minutes sans commande, et une commande en échec immédiat n'y compte pas. Une pause plus courte, dans une fenêtre de décision ou pendant un changement de disquette, n'interrompt donc rien. S'il reste moins d'une minute, le préchauffage est sauté. L'activité est suivie lecteur par lecteur.
- **Pistes lues.** Un cylindre sur 10 de la zone écrite, plus le premier et le dernier, sur les têtes écrites, en 3 tours. La zone vient de `c=` dans « Pistes : », sinon des cylindres de l'image ADF, IPF ou HFE, sinon elle couvre 40 cylindres. Les éléments `step`, `hswap`, `h0.off` et `h1.off` du champ « Pistes : » sont repris : les lectures passent sur les pistes physiques de l'écriture. Pour un ADF : `gw read --drive=A --revs=3 --tracks=c=0,10,20,30,40,50,60,70,79:h=0-1 "…\GreaseweazleGUI\write-warmup.scp"`. Ce fichier est supprimé après chaque lecture.
- **Options de lecteur.** Les lectures reprennent celles de l'écriture : « Face B flippy (--reverse) », « Densel : », « Fake index : », et « Secteurs durs (--hard-sectors) » ou « TG43 lecteur 8 pouces (--gen-tg43) » s'ils sont cochés. Avec des secteurs durs, chaque lecture est plus longue.
- **Lecture qui n'aboutit pas.** Une lecture terminée par un code d'erreur, ou incomplète, est sans effet sur l'écriture : le préchauffage continue. Après 2 lectures de suite sans aboutir, il s'arrête et l'écriture commence : `Préchauffage du lecteur A arrêté après 2 lectures de suite sans aboutir (Greaseweazle, lecteur ou disquette absent ?) : l'écriture commence, elle signalera le défaut s'il persiste.`
- **Aucun préchauffage** pour l'écriture rapide, ni pour les réécritures du contrôle après écriture. Case décochée, le journal note `Préchauffage du lecteur A non demandé (case « Préchauffer le lecteur avant l'écriture lente » décochée) : écriture lente tout de suite.`
- **Calibration complète qui précède.** Elle a son propre préchauffage, réglé par la case « Préchauffer le lecteur avant la calibration complète (…) », et non par celle de l'écriture lente. Celui de l'écriture est ensuite en général sauté, le lecteur venant de travailler. Si vous passez le préchauffage de la calibration, l'écriture commence aussi sans préchauffage : `Préchauffage du lecteur A passé à votre demande pendant la calibration : écriture lente tout de suite.`
- **Calibration rapide qui précède**, test rapide ou [mesure de la disquette](#la-mesure-de-la-disquette-avant-lécriture). Le préchauffage de l'écriture a lieu avant la mesure du niveau, si la case est cochée. Il n'est en général pas refait avant l'écriture qui suit : la mesure vient de faire travailler le lecteur. L'avertissement de la calibration rapide l'annonce et compte sa durée : « Préchauffage du lecteur avant la mesure du niveau : jusqu'à … de lecture sans écriture (moins si le lecteur vient de servir), compris dans la durée estimée. »

### Réglage du jitter

Le contrôle réécrit chaque piste qui n'est pas SAINE, avec quelques exceptions. Il ne réécrit pas les pistes non reproductibles, déjà critiques ou [déjà hors norme](Glossaire#piste-déjà-hors-norme) d'une image SCP ou de l'original d'une copie exacte du flux. Il ne réécrit pas non plus les pistes « NON JUGÉE (zone instable) ». Le jitter maximal d'une piste SAINE se règle dans la carte « Régler le jitter » de la page « Accueil » : « Standard (120 / 250 ns) » par défaut, « Strict (90 / 180 ns) », « Très strict (70 / 140 ns) » ou des valeurs personnalisées. Plus le réglage est strict, plus le contrôle trouve de pistes à réécrire, toujours dans la limite des « Passes de réécriture : ». La disquette reçoit alors davantage d'écritures. Le garde-fou qui suspend les réécritures quand plus de la moitié des pistes sont faibles reste calculé avec les seuils Standard. Le réglage vaut aussi pour le contrôle de la copie en restauration.

L'asymétrie (colonne « Asym. ») n'entraîne jamais de réécriture : réécrite avec la même précompensation, la piste reproduirait le même biais. Détails : [Qualité et alignement](Qualité-et-alignement).

### Calibration par tête

Lancée avec « Écriture lente » cochée, la calibration analyse le décalage face par face et enregistre une courbe par tête pour la famille de l'image, sans toucher au profil commun. Le profil Auto applique ces courbes en écriture lente, tant qu'aucune calibration commune plus récente n'a été faite. Sinon, par exemple après un changement de lecteur suivi d'une calibration commune, « ÉCRIRE LA DISQUETTE » reprend le profil commun pour les deux têtes, et le texte gris l'indique (`écriture lente : courbes par tête antérieures au profil commun, profil commun pour les deux têtes`). L'écriture « Soignée » de la page « Écrire » refait alors les courbes par tête. Le motif de test ayant toujours deux faces, une image simple face peut servir à calibrer les deux têtes.

En haute densité, les courbes par tête de la famille « Haute densité 1 us » suivent les mêmes règles, mais aucune écriture ne les calibre d'elle-même : ni l'écriture « Soignée » de la page « Écrire », ni la restauration. Calibrez-les depuis la carte « Calibrer le lecteur » de l'Accueil, avec « Une courbe par tête (écriture lente et restauration) » cochée, ou par « Calibrer », « Écriture lente » cochée, sur une disquette haute densité sacrifiée. Sans elles, l'écriture lente applique la courbe commune haute densité aux deux têtes, sinon le profil d'origine `0=70:40=100:65=140` (voir [Calibrer en haute densité](Précompensation-et-calibration#calibrer-en-haute-densité)). Avec des courbes par tête à jour, le journal note `Image haute densité (…) : calibration par tête de la famille Haute densité 1 us du … appliquée par le mode Auto ; jamais de calibration automatique en haute densité.`

Les passes et les règles de la calibration par tête sont dans [Calibration : détails techniques](Calibration-détails-techniques#calibration-par-tête).

### Règles de la mesure de la disquette

La mesure a lieu avant une écriture lente, case « Mesurer la disquette avant l'écriture lente (…) » cochée, quand une calibration du lecteur peut servir de référence. Avec « sur l'image à écrire » dans la liste « Mesure : », la mesure sur l'image est tentée d'abord ; les cas où elle cède la place à la calibration rapide au motif sont en tête du tableau. La mesure n'a pas lieu du tout dans les autres cas :

| Cas | Ce qui se passe |
|---|---|
| « sur l'image à écrire », avec `hswap`, `h0.off` ou `h1.off` dans « Pistes : », sans courbe du lecteur qui écrit pour cette famille, avec une courbe d'un autre lecteur ou plus courte que l'image, une image de moins de 20 cylindres, ou trop de pistes écartées | `Mesure sur l'image non faite (…) : calibration rapide au motif avant cette écriture.`, avec la raison entre parenthèses, puis les règles ci-dessous pour la calibration rapide. |
| « sur l'image à écrire » au « Test rapide » | Calibration rapide au motif : `Test rapide : mesure au motif (calibration rapide) ; la mesure sur l'image ne se fait qu'en test standard ou fin, avec la case « Mesurer la disquette avant l'écriture lente ».` |
| « sur l'image à écrire » en restauration | Calibration rapide au motif de la destination : `Restauration : destination mesurée au motif (calibration rapide) ; la mesure sur l'image ne se fait pas en restauration.` |
| Écriture rapide (« Écriture lente » décochée, ou carte « Rapide ») hors « Test rapide », réécriture d'une piste faible par le contrôle après écriture | Aucune mesure, sans ligne de journal. |
| Écriture qui suit une calibration complète de la Bibliothèque | Aucune mesure, même après une calibration sur une disquette sacrifiée. En restauration, après une calibration sur une disquette sacrifiée, le niveau est en revanche mesuré sur la destination remise. |
| Case décochée | Aucune mesure, sans ligne de journal. |
| « Test rapide : niveau et forme par disquette » dans « Calibration précomp : » | La case est cochée et verrouillée. « ÉCRIRE LA DISQUETTE », la Bibliothèque et la restauration mesurent la disquette avant toute écriture, rapide ou lente, avec les mêmes exceptions que ci-dessous. Sans référence utilisable, l'écriture est refusée, sauf en restauration, qui écrit avec la calibration existante, sans mesure, ou calibre d'abord le lecteur s'il n'en a aucune ([Activer le test rapide](Précompensation-et-calibration#activer-le-test-rapide)). |
| Image haute densité | La calibration rapide n'existe pas en haute densité : `Mesure de la disquette non disponible en haute densité : écriture avec la courbe HD du lecteur.`, ou « … : écriture avec le profil d'origine. » sans courbe haute densité. Depuis « ÉCRIRE LA DISQUETTE », avec un profil autre qu'« Auto (selon image) » ou la précompensation décochée : `Mesure de la disquette non disponible en haute densité.` |
| « ÉCRIRE LA DISQUETTE » avec un profil autre qu'« Auto (selon image) » | `Mesure de la disquette avant l'écriture non faite : profil précomp. « … » choisi ; la mesure ne se fait qu'avec le profil Auto.` |
| « ÉCRIRE LA DISQUETTE » avec « Précomp. tête 0 (--precomp) : » décochée | `Mesure de la disquette avant l'écriture non faite : précompensation désactivée (case --precomp décochée) ; écriture sans précompensation.` La case reste décochée. |
| « Pistes : » avec `c=`, `h=` ou `step=` | `Mesure de la disquette avant l'écriture non faite : le champ Pistes (« … ») limite les pistes écrites ; le motif de test resterait sur des cylindres que l'image ne recouvre pas. Écriture sans mesure.` Les éléments `hswap`, `h0.off` et `h1.off` n'empêchent pas la mesure. |
| Image à une seule face | `Mesure de la disquette avant l'écriture non faite : image à une seule face ; le motif de test resterait sur l'autre face, que l'image n'écrit pas. Écriture sans mesure.` |
| Image IMG, ST… au nombre de faces inconnu, « Effacer les pistes vides » cochée | Le message « Écriture lente : nombre de faces de l'image inconnu (…) » s'affiche avant toute écriture du motif, et rien n'est écrit. |
| Aucune calibration utilisable comme référence | `Mesure de la disquette avant l'écriture non faite : …. Écriture avec la courbe du lecteur ; une calibration complète en test fin servira de référence aux prochaines mesures.`, ou « … Écriture avec le profil d'origine ; … » si le lecteur n'a aucune courbe pour cette famille. La raison est celle de la calibration rapide, par exemple « aucune calibration par tête à jour pour la famille Standard 2 us ». La mesure ne lance jamais de calibration complète. Au « Test rapide », l'écriture est au contraire refusée. Sans aucune calibration par tête, l'écriture « Soignée » de la page « Écrire » calibre d'abord le lecteur, puis écrit sans mesure. |
| Image que l'application ne calibre pas : flux, secteurs durs, TG43, format non calibrable, densité non établie, cellule hors plage | Aucune mesure : l'image est écrite comme sans la case. Pour une image flux, à laquelle gw n'applique pas la précompensation, le journal le dit : `Mesure de la disquette avant l'écriture non faite : image flux …, écrite telle quelle, à laquelle gw n'applique pas la précompensation (flux sans --format). Écriture sans mesure.` |

La mesure au motif écrit le motif sur des cylindres répartis sur tout le disque, sur les deux faces, sans tenir compte du champ « Pistes : ». C'est pourquoi une image qui ne recouvrirait pas ces cylindres n'est pas mesurée : ils garderaient le motif de test. La mesure sur l'image écrit l'image elle-même sur ses 40 cylindres, à d'autres niveaux de précompensation, et l'écriture de l'image les recouvre ensuite ; elle suit les mêmes exclusions. Le contrôle de surface ne porte que sur ces 4 à 9 cylindres par tête, avec des seuils provisoires : un défaut ailleurs n'apparaît qu'au contrôle après écriture, s'il a lieu.

### Pendant une restauration

La restauration écrit en écriture lente, avec 20 essais par piste et 5 passes de réécriture au plus. En mode secteur et en double densité, elle ne refait jamais une calibration existante : elle retient les courbes par tête si elles sont à jour, sinon la courbe commune pour les deux têtes. Quels que soient le test choisi et la case « Mesurer la disquette avant l'écriture lente (…) », elle mesure la disquette de destination juste avant l'écriture, dès qu'elle n'est pas l'original : leur niveau, et leur forme si elle diffère, par la calibration rapide, ou toute la courbe de chaque tête avec « complète, au motif (26 à 31 min) » dans la liste « Mesure : ». La mesure sur l'image ne se fait jamais en restauration : avec « sur l'image à écrire », la destination reçoit la calibration rapide, puis la copie le facteur du lecteur. En copie exacte du flux, la destination n'est jamais mesurée : gw écrit le flux tel quel, sans précompensation. Elle ne calibre chaque tête, en test fin, que si la famille de l'image n'a aucune calibration. En haute densité, elle ne calibre jamais : elle applique les courbes par tête haute densité si elles sont à jour, sinon la courbe commune, sinon le profil d'origine. Avec un seul lecteur, son préchauffage est en général sauté : la lecture de l'original vient de faire travailler le lecteur. Voir [Restaurer une disquette](Restaurer-une-disquette).

### Courbe par tête

Quand « Écriture lente » est cochée et que les courbes par tête de la famille sont à jour, le bouton « Courbe » affiche les deux courbes, tête 0 en bleu et tête 1 en orange, avec le tableau des valeurs de chacune. Sinon, il affiche la courbe commune, s'il en existe une.

![Courbe par tête, données de simulation](images/courbe-par-tete.png)

*Une calibration par tête en test fin (données de simulation) : deux courbes linéaires, tête 0 en bleu, de 112 à 182 ns, et tête 1 en orange, de 124 à 202 ns, avec les mesures encadrées et leur barre d'incertitude ; dessous, le profil et le tableau des valeurs de la tête 0. Après une calibration rapide, la fenêtre ajoute en tirets les courbes décalées au niveau de la dernière disquette mesurée, et ses mesures en losanges.*
