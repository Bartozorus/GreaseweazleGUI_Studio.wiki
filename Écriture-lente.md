# Écriture lente

L'écriture lente écrit toute la face 0 de la disquette, puis toute la face 1, chacune avec sa propre [précompensation](Glossaire#précompensation). Elle relit ensuite tout le disque et réécrit les pistes faibles. Elle dure plus longtemps qu'une écriture rapide, mais c'est le mode le plus sûr, et celui qu'utilise la [restauration](Restaurer-une-disquette). Comme toute écriture, elle remplace tout le contenu de la disquette.

Chaque face est écrite par sa propre tête, la tête 0 ou la tête 1. Les deux têtes d'un même lecteur ne se comportent pas toujours de la même façon : une précompensation calibrée pour chacune corrige mieux la face qui en a besoin.

## Rapide ou lente : que choisir ?

| Votre situation | Choix | Pourquoi |
|---|---|---|
| Vous débutez, ou vous hésitez | « Écriture lente » | Le mode le plus sûr ; son seul inconvénient est la durée. |
| Disquette à conserver (jeu, disquette système) | « Écriture lente » | Chaque piste est relue après l'écriture, et les pistes faibles sont réécrites. |
| Les nouveaux essais ou les pistes faibles touchent surtout une face (pistes en `.1` : `12.1`, `41.1`...) | « Écriture lente » | Chaque tête reçoit la précompensation calibrée pour elle. |
| Lecteur et disquettes en bon état, vous voulez aller vite | « Écriture rapide » | Un seul passage sur le disque, sans préchauffage du lecteur ni mesure de la disquette, hors « Test rapide » ; gw vérifie malgré tout chaque piste. |
| Image haute densité (ADF HD, `ibm.1440`...), lecteur calibré en haute densité avec une courbe par tête | Au choix | En écriture lente, chaque tête reçoit sa courbe haute densité, aux réglages encore provisoires. Ni la calibration automatique ni le contrôle de toutes les pistes ne s'appliquent à la haute densité. |
| Image haute densité sans courbe haute densité par tête, GCR (`commodore.1541`, `mac.800`, D64...), ou format FM choisi dans « Format : » (`acorn.dfs.ss`...) | « Écriture rapide » | Ni la calibration automatique ni le contrôle de toutes les pistes ne s'y appliquent : l'écriture lente n'ajouterait qu'un second passage. |
| Flux SCP ou RAW, par exemple d'une disquette protégée | Au choix | gw n'applique pas la précompensation à un flux : séparer les têtes n'apporte rien sur ce point. L'écriture lente garde l'avantage du contrôle de toutes les pistes. |
| Copier une disquette d'origine sur une disquette vierge | Onglet « Restauration » | Il lit l'original, puis l'écrit en écriture lente avec des règles plus strictes : voir [Restaurer une disquette](Restaurer-une-disquette). |
| Vous venez de changer de lecteur | Recalibrer d'abord | L'application ne reconnaît pas le lecteur physique : voir [En cas de problème](#en-cas-de-problème). |

Les limites par format sont détaillées dans [Formats et limites](Formats-et-limites).

## Avant de commencer

- La disquette à écrire, non protégée en écriture : tout son contenu sera remplacé.
- Pour la première écriture lente d'un type d'image, une [disquette sacrifiée](Glossaire#disquette-sacrifiée) en bon état, si vous voulez épargner la disquette à écrire pendant la calibration par tête.
- Le temps nécessaire : le lecteur est d'abord préchauffé, jusqu'à 5 minutes par défaut, et la disquette à écrire mesurée, puis le disque est parcouru deux fois et relu entièrement (voir [La mesure de la disquette avant l'écriture](#la-mesure-de-la-disquette-avant-lécriture)).

## Pas à pas

### Depuis la Bibliothèque (le plus simple)

1. Dans l'onglet « Bibliothèque », sélectionnez l'image.
2. Insérez la disquette à écrire.
3. Cliquez sur « Écriture lente ». L'application règle l'onglet Écriture et l'affiche.
4. Si aucune calibration par tête n'existe encore pour ce type d'image, ou si elle est à refaire (voir [Calibration : détails techniques](Calibration-détails-techniques#calibration-automatique)), la fenêtre « Calibration precomp » s'ouvre avec un son d'alerte. Les réponses sont décrites dans [Écriture](Écriture#depuis-la-bibliothèque-conseillé) :
   - « Lancer la calibration » calibre sur la disquette insérée, qui reçoit ensuite l'image ;
   - pour épargner la disquette à écrire, cochez d'abord la case de la disquette sacrifiée et échangez les disquettes : l'application redemande la disquette à écrire après la calibration ;
   - « Annuler » n'écrit rien.

   Sans réponse, la calibration démarre au bout de 120 secondes sur la disquette insérée. Après sa première passe, la fenêtre « Contrôle de surface » peut s'ouvrir, et le bouton « Refaire sur une autre disquette » de la fenêtre de décision annule l'écriture : voir [La calibration avant l'écriture](Écriture#la-calibration-avant-lécriture). Une image haute densité n'est jamais calibrée ainsi : voir [Calibration par tête](#calibration-par-tête).
5. Pour une image SCP dont certaines pistes changent d'un tour à l'autre, la fenêtre « Protection contre la copie » demande d'abord confirmation : voir « Image SCP à pistes non reproductibles » dans [Écriture](Écriture#image-scp-à-pistes-non-reproductibles).
6. Si la calibration par tête existait déjà, l'application mesure d'abord la disquette à écrire. C'est le rôle de la case « Mesurer la disquette avant l'écriture lente (…) » de l'onglet Écriture, cochée par défaut. La fenêtre « Calibration precomp » de cette mesure s'ouvre, sans case de disquette sacrifiée : laissez la disquette à écrire dans le lecteur. Voir [La mesure de la disquette avant l'écriture](#la-mesure-de-la-disquette-avant-lécriture).
7. Avant la première écriture, ou avant la mesure, l'application préchauffe le lecteur en relisant la disquette, sans rien y écrire, pendant 5 minutes au plus par défaut. Juste après une calibration ou une mesure, le préchauffage de l'écriture est en général sauté. Pour écrire tout de suite, cliquez sur « Passer le préchauffage » dans la barre du bas. Voir [Le préchauffage du lecteur](#le-préchauffage-du-lecteur).
8. Attendez la fin de l'opération. L'onglet « Qualité & alignement » s'ouvre avec le verdict du contrôle, par exemple « CONTRÔLE APRÈS ÉCRITURE : 160/160 pistes saines ».

Avec « Test rapide : niveau et forme par disquette » choisi dans « Calibration précomp : », « Écriture lente » ne refait pas les courbes par tête existantes. Avant chaque écriture, elle mesure sur la disquette à écrire le niveau de chacune, et sa forme si elle diffère de la référence : la courbe est alors adaptée à la disquette. Le préchauffage a lieu avant cette mesure : le niveau est ainsi mesuré dans l'état du lecteur au moment de l'écriture. La fenêtre d'avertissement de cette mesure n'a pas de case de disquette sacrifiée : laissez la disquette à écrire dans le lecteur. Elle propose « Marque de la disquette insérée : », dont la forme mémorisée sert de point de départ. Sans courbes par tête utilisables comme référence, l'écriture est refusée et rien n'est écrit : faites d'abord la référence sur une disquette sacrifiée. Voir [La calibration rapide](Précompensation-et-calibration#la-calibration-rapide).

Si la fenêtre « Calibrations d'un autre calcul » s'est ouverte au démarrage, après une mise à jour, voir [Précompensation et calibration](Précompensation-et-calibration#calibrations-dun-autre-calcul). Après « Recalibrer (conseillé) », ou si vous l'avez fermée sans choisir, la prochaine « Écriture lente » de la Bibliothèque qui a besoin de ces courbes calibre d'abord chaque tête avec « Test standard » ou « Test fin » : prévoyez une disquette sacrifiée. Avec « Test rapide », elle est refusée sans nouvelle calibration complète par tête, à faire sur une disquette sacrifiée depuis la carte « Calibrer le lecteur » de l'Accueil.

### Depuis l'onglet Écriture

1. Choisissez l'image dans « Image : ».
2. Cochez « Écriture lente ». La case « Précompensation (--precomp) : » devient « Précomp. tête 0 (--precomp) : », et le champ « Précomp. tête 1 (--precomp) : » s'active en dessous. Sous le bouton « ÉCRIRE LA DISQUETTE », la case « Préchauffer le lecteur avant l'écriture lente (5 min au plus de lecture sans écriture) » s'active aussi, ainsi que la dernière case, « Mesurer la disquette avant l'écriture lente : niveau de précompensation et état de la surface (environ 1 min) » : laissez-les cochées. Entre les deux, la case du préchauffage avant la calibration complète et le champ « Durée du préchauffage : » ne dépendent pas de « Écriture lente ».
3. Avec le profil « Auto (selon image) », les deux champs se remplissent d'eux-mêmes : avec les courbes par tête si elles existent et sont à jour, sinon avec le même profil pour les deux têtes. Le texte gris à droite de « ÉCRIRE LA DISQUETTE » indique lequel. Une image haute densité calibrable suit la même règle avec les courbes de la famille « Haute densité 1 us », puis le profil d'origine `0=70:40=100:65=140` s'il n'y en a aucune. Une image haute densité non calibrable reçoit le profil d'origine de sa famille sur les deux têtes (voir [Formats et limites](Formats-et-limites#détection-de-la-haute-densité)).
4. Pour obtenir des courbes par tête, insérez d'abord une disquette sacrifiée, puis cliquez sur « Calibrer », « Écriture lente » cochée. Pour une image haute densité, utilisez une disquette haute densité sacrifiée. La fenêtre « Calibration precomp » conseille « Insérez de préférence une disquette sacrifiée (vierge ou sans valeur), puis validez. » et lance la calibration d'elle-même au bout de 120 secondes. Avec « Test rapide : niveau et forme par disquette », « Calibrer » mesure au contraire les deux courbes par tête sur la disquette à écrire, niveau et forme : il place les deux profils obtenus dans les champs, pour cette seule disquette. La calibration rapide n'existe pas en haute densité.
5. Cliquez sur « ÉCRIRE LA DISQUETTE ». Ce bouton ne fait jamais de calibration complète. Avec la case de la mesure cochée et le profil « Auto (selon image) », il mesure d'abord la disquette insérée, puis écrit l'image avec le niveau mesuré : voir [La mesure de la disquette avant l'écriture](#la-mesure-de-la-disquette-avant-lécriture). Si la case du préchauffage est cochée, il préchauffe d'abord le lecteur, avant la mesure s'il y en a une ; juste après une calibration, ce préchauffage est en général sauté.

![Onglet Écriture, écriture lente cochée](images/ecriture.png)

*« Écriture lente » cochée : un champ de précompensation par tête, avec une entrée `cylindre=ns` à chaque changement de valeur, et la case du préchauffage sous « ÉCRIRE LA DISQUETTE » (gw simulé : ces valeurs ne sont pas des mesures réelles).*

## Ce que vous verrez

### Les deux commandes d'une écriture lente

Lecteur A, au repos depuis plus de 5 minutes, image `D:\Amiga\Workbench 1.3.adf`, [réglages recommandés](Écriture#réglages-recommandés), « Écriture lente » et « Contrôler toutes les pistes » cochées, aucune calibration encore faite. Le texte gris indique :

```
Auto : image secteur (.adf) -> standard 2 us (0=70:40=100:65=140) ; écriture lente : même profil pour les deux têtes (aucune calibration par tête pour cette famille)
```

Sans calibration par tête, les deux têtes reçoivent le même profil d'origine. Après un clic sur « ÉCRIRE LA DISQUETTE », le journal affiche (extrait) :

```
Mesure de la disquette avant l'écriture non faite : aucune calibration par tête à jour pour la famille Standard 2 us. Écriture avec le profil d'origine ; une calibration complète en test fin servira de référence aux prochaines mesures.
Écriture lente : 2 commande(s) gw write, tête 0 puis tête 1 ; precomp tête 0 : 0=70:40=100:65=140 ; tête 1 : 0=70:40=100:65=140
Préchauffage du lecteur A : 5 min 00 s de lecture sans écriture avant l'écriture lente, pour stabiliser sa température.
…
>>> gw write --drive=A --pre-erase --erase-empty --retries=10 --format=amiga.amigados --precomp 0=70:40=100:65=140 --tracks=h=0 "D:\Amiga\Workbench 1.3.adf"
Writing c=0-79:h=0
…
>>> gw write --drive=A --pre-erase --erase-empty --retries=10 --format=amiga.amigados --precomp 0=70:40=100:65=140 --tracks=h=1 "D:\Amiga\Workbench 1.3.adf"
Writing c=0-79:h=1
…
Contrôle après écriture : relecture en flux de 160 piste(s) de l'image (3 tours).
…
CONTRÔLE APRÈS ÉCRITURE : 160/160 pistes saines
```

La première ligne vient de la case « Mesurer la disquette avant l'écriture lente (…) » : sans calibration par tête, la disquette n'est pas mesurée. La deuxième annonce le plan : deux commandes `gw write` et la précompensation de chaque tête. La troisième ouvre le [préchauffage du lecteur](#le-préchauffage-du-lecteur), dont les lectures sont omises ici. Les deux commandes ne diffèrent que par `--tracks=h=0` puis `--tracks=h=1`, ajoutés par l'écriture lente, et, après une calibration par tête, par la valeur de `--precomp`. Cette valeur vient de « Précomp. tête 0 » pour la première commande, de « Précomp. tête 1 » pour la seconde. gw confirme par `Writing c=0-79:h=0`, puis `h=1` : le disque est parcouru deux fois. Si la première commande échoue, la seconde n'est pas lancée. Les autres options sont expliquées dans [Écriture](Écriture#réglages-recommandés).

Le contrôle relit ensuite les 160 pistes (80 cylindres × 2 têtes) en une fois, sur trois tours chacune, puis les classe saines, à surveiller ou critiques. Voir [Contrôle après écriture](Contrôle-après-écriture).

### Le préchauffage du lecteur

La température du lecteur modifie son besoin de précompensation. Avant une écriture lente, l'application relit donc la disquette insérée, sans rien y écrire, pendant 5 minutes au plus par défaut. Une calibration complète commence par le [même préchauffage](Précompensation-et-calibration#le-préchauffage-du-lecteur) : la disquette est ainsi écrite dans l'état du lecteur où sa précompensation a été mesurée. Le préchauffage précède toute écriture lente : bouton « Écriture lente » de la Bibliothèque, « ÉCRIRE LA DISQUETTE » avec « Écriture lente » cochée, restauration, écriture qui suit une calibration. Quand la disquette est d'abord mesurée, il précède la mesure.

Pendant le préchauffage :

- la ligne sous « Calibration précomp : » affiche l'avancement : « Préchauffage avant l'écriture : … %, reste environ … (lecteur A, lecture …, sans écriture) » ;
- la barre d'état affiche « Préchauffage en cours... » ;
- l'onglet « Accueil » affiche, à la place de son titre, « Préchauffage avant l'écriture lente : lecteur A », avec la barre de progression et la même ligne d'avancement (voir [Progression d'une calibration](Autres-onglets#progression-dune-calibration)) ;
- le bouton « Passer le préchauffage » apparaît dans la barre du bas, à droite d'« Arrêter » ; « Enregistrer » et « Réinitialiser » disparaissent le temps du préchauffage. Ce bouton termine le préchauffage à la fin de la lecture en cours, puis l'écriture commence ;
- « Arrêter » interrompt le préchauffage et annule l'écriture. Rien n'est écrit, et le journal note `Écriture annulée : préchauffage du lecteur interrompu.`

Le préchauffage est réduit, ou sauté, si le lecteur vient de travailler, par exemple juste après une calibration. Le journal l'indique :

```
Préchauffage du lecteur A sauté : lecteur déjà en activité pendant … (dernière commande terminée il y a …).
```

Pour écrire sans préchauffage, décochez la case « Préchauffer le lecteur avant l'écriture lente (…) », sous « ÉCRIRE LA DISQUETTE » dans l'onglet Écriture. Ce choix est enregistré ; il vaut aussi pour le bouton de la Bibliothèque et pour la restauration. La durée se règle dans le champ « Durée du préchauffage : » de l'onglet Écriture, de 0 à 30 minutes : voir [Régler la durée du préchauffage](Configuration-et-fichiers#régler-la-durée-du-préchauffage).

Une disquette protégée en écriture n'est signalée qu'à la première écriture, donc après le préchauffage : vérifiez sa protection avant de lancer l'écriture. Les règles du préchauffage sont dans [Règles du préchauffage](#règles-du-préchauffage).

### Si une piste est faible au contrôle

Une piste faible est réécrite seule, par la commande de sa tête et avec la précompensation de cette tête. Par exemple, pour la piste 41 de la tête 1 :

```
Réécriture des pistes faibles, passe 1/3 : 41.1
>>> gw write --drive=A --pre-erase --erase-empty --retries=10 --format=amiga.amigados --precomp 0=70:40=100:65=140 --tracks=c=41:h=1 "D:\Amiga\Workbench 1.3.adf"
…
>>> gw read --drive=A --revs=3 --tracks=c=41:h=1 "…\GreaseweazleGUI\check-r1-0.scp"
```

`passe 1/3` est la première des 3 « Passes de réécriture : » autorisées. La relecture qui suit remesure cette seule piste.

Une zone qui se relit différemment d'un tour à l'autre sur la copie est jugée selon l'image :

- **L'image n'en contient pas** (image secteur comme un ADF, HFE v1 ou v2, piste stable d'une image SCP analysée) : c'est un défaut de la copie, en général un support fatigué à cet endroit. La piste est réécrite comme une piste faible, et le journal l'annonce : `Contrôle : zone instable d'un tour à l'autre sur la copie, piste(s) … : la source n'en contient pas, défaut probable du support. Ces pistes sont traitées comme faibles.`
- **L'image peut en contenir** (IPF, HFE v3, EDSK, flux .raw, .kf, .a2r ou .ctr, image SCP dont l'analyse a échoué, piste SCP à courte zone instable ou de stabilité non mesurable) : l'application ne peut pas savoir si la zone vient de la source. Une telle piste, saine par ailleurs, est « NON JUGÉE (zone instable) » : elle n'est ni réécrite ni comptée parmi les pistes saines.

Si des pistes restent faibles après les passes de réécriture, le verdict le dit, par exemple `CONTRÔLE APRÈS ÉCRITURE : 1 piste(s) encore faible(s) après 3 passe(s) de réécriture : 42.1  ->  support fatigué, réécrire sur une autre disquette`. Recopiez alors l'image sur une autre disquette. Le détail des verdicts est dans [Contrôle après écriture](Contrôle-après-écriture).

### Première écriture lente depuis la Bibliothèque

Même image, cette fois avec le bouton « Écriture lente » de la Bibliothèque, sans calibration existante. Le journal commence ainsi :

```
Image sélectionnée : D:\Amiga\Workbench 1.3.adf
Écriture lente : image entière, profil Auto, pré-effacement, effacement des pistes vides, vérification gw, 10 essais, tête 0 puis tête 1, contrôle de toutes les pistes, 3 passes de réécriture.
Aucune calibration par tête pour la famille Standard 2 us : calibration automatique, puis écriture.
```

La deuxième ligne liste les réglages appliqués à l'onglet Écriture. La troisième annonce la calibration par tête de la famille « Standard 2 us », celle des disquettes double densité, dont un ADF fait toujours partie. La fenêtre « Calibration precomp » s'ouvre alors.

![La fenêtre Calibration precomp, avec la case de la disquette sacrifiée et le compte à rebours](images/calibration-avertissement.png)

*La fenêtre d'avertissement, ici pendant une restauration, où elle parle de « la disquette de destination ». La durée estimée comprend le préchauffage du lecteur (gw simulé).*

Répondez comme pour toute écriture depuis la Bibliothèque (voir [Écriture](Écriture#depuis-la-bibliothèque-conseillé)). Si vous cochez la case de la disquette sacrifiée, le journal note `Calibration sur une disquette sacrifiée : la disquette à écrire sera redemandée avant l'écriture.` La calibration commence par le préchauffage du lecteur, puis prend quelques minutes en test standard. Après la première passe, le journal donne le bilan du contrôle de la disquette et de la vitesse du lecteur, par exemple :

```
Contrôle de surface (passe 1, motif écrit sans précompensation) : face 0 : 9 cylindres, 0 défectueux, … ; face 1 : 9 cylindres, 0 défectueux, … ; contrôle partiel en test standard, cylindres de test seulement.
Contrôle de vitesse et de densité (passe 1) : face 0 : tour de … ms en médiane (200 ms attendues), flux à … % du motif ; face 1 : tour de … ms en médiane (200 ms attendues), flux à … % du motif.
```

Si la disquette paraît très défectueuse, ou si le lecteur ne tourne pas à la bonne vitesse, la fenêtre « Contrôle de surface » s'ouvre : voir [La calibration avant l'écriture](Écriture#la-calibration-avant-lécriture). À la fin, le journal donne le profil de chaque tête, préfixé par `[tête 0]` ou `[tête 1]`, puis :

```
Courbe obtenue avec le calcul de calibration v12.6.
Profils par tête enregistrés dans la configuration et appliqués par le mode Auto en écriture lente à toute image Standard 2 us.
Calibration terminée : écriture de l'image avec le profil obtenu.
```

Entre les deux dernières lignes peuvent s'ouvrir la fenêtre de décision, si le résultat est douteux, puis la fenêtre qui redemande la disquette à écrire, si vous avez coché la case. Ces deux fenêtres sont décrites dans [Précompensation et calibration](Précompensation-et-calibration).

L'écriture se poursuit comme dans le premier exemple, chaque commande avec le profil calibré de sa tête. Son préchauffage est en général sauté, car la calibration vient de faire travailler le lecteur. Cette écriture ne mesure pas la disquette : la calibration vient d'être faite sur elle, ou sur une disquette sacrifiée.

Les écritures lentes suivantes d'une image de la même famille ne recalibrent pas le lecteur. Avec la case de la mesure cochée, son réglage par défaut, elles mesurent en revanche le niveau de chaque tête sur chaque nouvelle disquette, après l'avertissement de cette mesure : voir ci-dessous. Il en va de même avec « Test rapide : niveau et forme par disquette ».

### La mesure de la disquette avant l'écriture

Sur un même lecteur, deux disquettes ne demandent pas toujours le même niveau de précompensation (voir [Principe](Précompensation-et-calibration#principe)). Avant une écriture lente, l'application mesure donc la disquette à écrire, si la case « Mesurer la disquette avant l'écriture lente : niveau de précompensation et état de la surface (environ 1 min) » est cochée. Cette case, la dernière sous « ÉCRIRE LA DISQUETTE », est cochée par défaut. Elle n'est active qu'avec « Écriture lente ». Avec « Test rapide : niveau et forme par disquette », elle devient « Mesurer la disquette avant l'écriture : toujours en « Test rapide » (…) », cochée et verrouillée : la disquette est alors mesurée avant toute écriture, rapide ou lente. Son choix est enregistré et vaut pour « ÉCRIRE LA DISQUETTE », pour le bouton « Écriture lente » de la Bibliothèque et pour la restauration.

Sous la case, la liste « Mesure : » choisit la mesure faite avant une écriture lente : « rapide (1 à 2 min) », le choix par défaut, décrit ci-dessous, ou « complète (20 à 25 min) ». Avec « complète », la disquette à écrire est mesurée sur tous ses cylindres, une courbe par tête, sans modifier la référence du lecteur, puis l'image est écrite avec cette courbe : voir [La mesure complète de cette disquette](Précompensation-et-calibration#la-mesure-complète-de-cette-disquette). Le choix est enregistré ; la liste n'est active qu'avec « Écriture lente » et une disquette mesurée.

La mesure est une [calibration rapide](Glossaire#calibration-rapide). Elle reprend la forme des courbes par tête du lecteur, ou, à défaut et en restauration seulement, de sa courbe commune : c'est la [référence de forme](Glossaire#référence-de-forme). Elle mesure le [niveau](Glossaire#niveau-calibration-rapide) de chaque tête sur la disquette insérée, et sa forme si elle diffère de la référence : la courbe est alors adaptée à la disquette (voir [Calibration rapide adaptative](Glossaire#calibration-rapide-adaptative)). Le motif de test est écrit au plus 3 fois, sur 4 à 9 cylindres par tête, puis l'image les recouvre. La relecture de la première passe contrôle aussi la surface de ces cylindres et la vitesse du lecteur.

1. La fenêtre « Calibration precomp » s'ouvre. Elle commence par « Calibration rapide avant l'écriture : la disquette à écrire reçoit le motif de test sur ces seuls cylindres, au plus 3 fois, puis l'image. » et n'a pas de case de disquette sacrifiée. Elle propose « Marque de la disquette insérée : » (voir [La mémoire par marque de disquette](Précompensation-et-calibration#la-mémoire-par-marque-de-disquette)). Sans réponse, la mesure démarre au bout de 120 secondes. « Annuler » n'écrit rien : `Écriture annulée : la calibration rapide n'a pas été lancée.`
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

La fenêtre « Disquette à écrire défectueuse » s'ouvre après la première passe de la mesure, avant l'écriture de l'image, si la disquette paraît nettement défectueuse sur les cylindres mesurés. Les critères sont ceux du défaut grossier de la calibration complète (voir [Le contrôle de surface de la première passe](Précompensation-et-calibration#le-contrôle-de-surface-de-la-première-passe)). Le journal note `Contrôle de surface : disquette à écrire défectueuse (…) : décision demandée.`

La fenêtre liste les défauts face par face et prévient que l'image risque d'être mal écrite et mal relue. Elle n'a pas de compte à rebours : une écriture lente lancée sans surveillance l'attend.

- « Écrire quand même » : la mesure se poursuit, puis l'image est écrite sur cette disquette (`Contrôle de surface : écriture poursuivie sur cette disquette à votre demande.`). Si la mesure ne donne ensuite aucun niveau exploitable, l'image est écrite avec la courbe du lecteur : `Mesure de la disquette sans niveau exploitable : écriture poursuivie à votre demande avec la courbe du lecteur, sans niveau mesuré.`
- « Arrêter », Échap ou la croix : l'image n'est pas écrite (`Contrôle de surface : écriture arrêtée à votre demande, l'image n'est pas écrite.`). Les cylindres mesurés portent déjà le motif de test. Une restauration s'arrête.

Quand seule la vitesse du lecteur est en cause, la fenêtre s'intitule « Contrôle de surface » et commence par « Le lecteur ne tourne pas à la vitesse de ce type de disquette. ». Une autre disquette n'y changerait rien : voir [Le lecteur ne tourne pas à la bonne vitesse](Précompensation-et-calibration#le-lecteur-ne-tourne-pas-à-la-bonne-vitesse).

## En cas de problème

| Situation | Que faire |
|---|---|
| « Écriture lente : le champ Pistes ne sélectionne ni la tête 0 ni la tête 1. » | « Pistes : » contient par exemple `h=2`. Videz le champ, ou corrigez `h=`. |
| « Écriture lente : nombre de faces de l'image inconnu (…) » | L'application ignore si l'image IMG, ST, D64… a une ou deux faces. Indiquez `h=0-1` (deux faces) ou `h=0` (une face) dans « Pistes : », ou décochez « Effacer les pistes vides ». Le bouton de la Bibliothèque la décoche de lui-même. |
| L'écriture ne commence qu'après plusieurs minutes de lectures | C'est le [préchauffage du lecteur](#le-préchauffage-du-lecteur). Pour écrire tout de suite, cliquez sur « Passer le préchauffage », ou décochez la case « Préchauffer le lecteur avant l'écriture lente (…) » avant de lancer l'écriture. |
| Fenêtre « Calibration precomp » à chaque écriture lente, avec « Calibration rapide avant l'écriture : … » | C'est la [mesure de la disquette](#la-mesure-de-la-disquette-avant-lécriture). Laissez la disquette à écrire dans le lecteur. Pour écrire sans mesure, décochez « Mesurer la disquette avant l'écriture lente (…) » sous « ÉCRIRE LA DISQUETTE ». |
| Fenêtre « Disquette à écrire défectueuse » | La disquette à écrire paraît nettement défectueuse sur les cylindres mesurés. Cliquez sur « Arrêter » et relancez avec une autre disquette, ou sur « Écrire quand même » : voir [Si la disquette à écrire paraît défectueuse](#si-la-disquette-à-écrire-paraît-défectueuse). |
| `Mesure de la disquette avant l'écriture non faite : …` | La disquette n'a pas été mesurée, pour la raison que donne la ligne, et l'image est écrite sans mesure : voir [Règles de la mesure de la disquette](#règles-de-la-mesure-de-la-disquette). |
| `Préchauffage du lecteur … arrêté après 2 lectures de suite sans aboutir …` | Les lectures échouent : Greaseweazle, lecteur ou disquette absent. L'écriture commence quand même et signale le défaut s'il persiste. Vérifiez la disquette et la lettre du lecteur. |
| `Disk is Write Protected` après le préchauffage | La protection n'est détectée qu'à la première écriture. Retirez-la, puis relancez l'écriture. |
| Image haute densité : `Image haute densité (…) : pas de calibration par tête à jour pour la famille Haute densité 1 us (…) : écriture avec le profil …` | L'écriture lente ne calibre jamais en haute densité. Sans courbes par tête, elle écrit avec la courbe commune haute densité, sinon avec le profil d'origine. Pour des courbes par tête, cochez « Une courbe par tête (écriture lente et restauration) » dans la fenêtre de la carte « Calibrer le lecteur » de l'Accueil, ou cliquez sur « Calibrer » dans l'onglet Écriture, « Écriture lente » cochée, sur une disquette haute densité sacrifiée. |
| Fenêtre « Contrôle de surface » pendant la calibration | La disquette insérée paraît très défectueuse, ou le lecteur ne convient pas à ce type de disquette : voir [La calibration avant l'écriture](Écriture#la-calibration-avant-lécriture). |
| La calibration s'arrête sur « … le décalage ne varie pas avec la précompensation écrite, cette face n'a pas été écrite (tête ou circuit d'écriture défaillant ?) » | Une tête n'écrit pas, et rien n'est enregistré. Essayez une autre disquette ; si le message revient, la tête ou le lecteur est en cause. |
| Vous avez changé de lecteur | La courbe note la lettre du lecteur, pas le lecteur physique. Insérez une disquette sacrifiée, cochez « Écriture lente », puis cliquez sur « Calibrer » dans l'onglet Écriture. Ni le bouton de la Bibliothèque ni la restauration ne recalibrent d'eux-mêmes. |
| Le contrôle réécrit plus de pistes qu'avant | Le réglage du jitter de l'Accueil est peut-être plus strict que « Standard (120 / 250 ns) » : voir [Réglage du jitter](#réglage-du-jitter). |
| Pistes « NON JUGÉE (zone instable) » | L'image peut contenir des zones faibles, ou l'application n'a pas pu juger la piste de l'image SCP. L'essai de la disquette sur la machine d'origine tranche. |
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
- Si la commande de la tête 0 échoue ou reste incomplète, par exemple sur une disquette protégée en écriture, celle de la tête 1 n'est pas lancée.
- Avec « Contrôler toutes les pistes », le contrôle relit les pistes écrites par les deux commandes et cumule leurs nouveaux essais. Les réécritures de pistes faibles se font aussi tête par tête.

Les réglages posés par le bouton « Écriture lente » de la Bibliothèque, et les cas où il écrit sans calibration, sont décrits dans [Écriture](Écriture#ce-que-règlent-les-boutons-de-la-bibliothèque).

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

Le contrôle réécrit chaque piste qui n'est pas SAINE, sauf les pistes non reproductibles ou déjà critiques d'une image SCP et les pistes « NON JUGÉE (zone instable) ». Le jitter maximal d'une piste SAINE se règle dans la carte « Régler le jitter » de l'onglet « Accueil » : « Standard (120 / 250 ns) » par défaut, « Strict (90 / 180 ns) », « Très strict (70 / 140 ns) » ou des valeurs personnalisées. Plus le réglage est strict, plus le contrôle trouve de pistes à réécrire, toujours dans la limite des « Passes de réécriture : ». La disquette reçoit alors davantage d'écritures. Le garde-fou qui suspend les réécritures quand plus de la moitié des pistes sont faibles reste calculé avec les seuils Standard. Le réglage vaut aussi pour le contrôle de la copie en restauration.

L'asymétrie (colonne « Asym. ») n'entraîne jamais de réécriture : réécrite avec la même précompensation, la piste reproduirait le même biais. Détails : [Qualité et alignement](Qualité-et-alignement).

### Calibration par tête

Lancée avec « Écriture lente » cochée, la calibration analyse le décalage face par face et enregistre une courbe par tête pour la famille de l'image, sans toucher au profil commun. Le profil Auto applique ces courbes en écriture lente, tant qu'aucune calibration commune plus récente n'a été faite. Sinon, par exemple après un changement de lecteur suivi d'une calibration commune, « ÉCRIRE LA DISQUETTE » reprend le profil commun pour les deux têtes, et le texte gris l'indique (`écriture lente : courbes par tête antérieures au profil commun, profil commun pour les deux têtes`). Le bouton « Écriture lente » de la Bibliothèque refait alors les courbes par tête. Le motif de test ayant toujours deux faces, une image simple face peut servir à calibrer les deux têtes.

En haute densité, les courbes par tête de la famille « Haute densité 1 us » suivent les mêmes règles, mais aucune écriture ne les calibre d'elle-même : ni le bouton de la Bibliothèque, ni la restauration. Calibrez-les depuis la carte « Calibrer le lecteur » de l'Accueil, avec « Une courbe par tête (écriture lente et restauration) » cochée, ou par « Calibrer », « Écriture lente » cochée, sur une disquette haute densité sacrifiée. Sans elles, l'écriture lente applique la courbe commune haute densité aux deux têtes, sinon le profil d'origine `0=70:40=100:65=140` (voir [Calibrer en haute densité](Précompensation-et-calibration#calibrer-en-haute-densité)). Avec des courbes par tête à jour, le journal note `Image haute densité (…) : calibration par tête de la famille Haute densité 1 us du … appliquée par le mode Auto ; jamais de calibration automatique en haute densité.`

Les passes et les règles de la calibration par tête sont dans [Calibration : détails techniques](Calibration-détails-techniques#calibration-par-tête).

### Règles de la mesure de la disquette

La mesure a lieu avant une écriture lente, case « Mesurer la disquette avant l'écriture lente (…) » cochée, quand une calibration du lecteur peut servir de référence. Elle n'a pas lieu dans ces cas :

| Cas | Ce qui se passe |
|---|---|
| « Écriture rapide » hors « Test rapide », réécriture d'une piste faible par le contrôle après écriture | Aucune mesure, sans ligne de journal. |
| Écriture qui suit une calibration complète de la Bibliothèque | Aucune mesure, même après une calibration sur une disquette sacrifiée. En restauration, après une calibration sur une disquette sacrifiée, le niveau est en revanche mesuré sur la destination remise. |
| Case décochée | Aucune mesure, sans ligne de journal. |
| « Test rapide : niveau et forme par disquette » dans « Calibration précomp : » | La case est cochée et verrouillée. « ÉCRIRE LA DISQUETTE », la Bibliothèque et la restauration mesurent la disquette avant toute écriture, rapide ou lente, avec les mêmes exceptions que ci-dessous. Sans référence utilisable, l'écriture est refusée, sauf en restauration, qui écrit avec la calibration existante, sans mesure, ou calibre d'abord le lecteur s'il n'en a aucune ([Activer le test rapide](Précompensation-et-calibration#activer-le-test-rapide)). |
| Image haute densité | La calibration rapide n'existe pas en haute densité : `Mesure de la disquette non disponible en haute densité : écriture avec la courbe HD du lecteur.`, ou « … : écriture avec le profil d'origine. » sans courbe haute densité. Depuis « ÉCRIRE LA DISQUETTE », avec un profil autre qu'« Auto (selon image) » ou la précompensation décochée : `Mesure de la disquette non disponible en haute densité.` |
| « ÉCRIRE LA DISQUETTE » avec un profil autre qu'« Auto (selon image) » | `Mesure de la disquette avant l'écriture non faite : profil précomp. « … » choisi ; la mesure ne se fait qu'avec le profil Auto.` |
| « ÉCRIRE LA DISQUETTE » avec « Précomp. tête 0 (--precomp) : » décochée | `Mesure de la disquette avant l'écriture non faite : précompensation désactivée (case --precomp décochée) ; écriture sans précompensation.` La case reste décochée. |
| « Pistes : » avec `c=`, `h=` ou `step=` | `Mesure de la disquette avant l'écriture non faite : le champ Pistes (« … ») limite les pistes écrites ; le motif de test resterait sur des cylindres que l'image ne recouvre pas. Écriture sans mesure.` Les éléments `hswap`, `h0.off` et `h1.off` n'empêchent pas la mesure. |
| Image à une seule face | `Mesure de la disquette avant l'écriture non faite : image à une seule face ; le motif de test resterait sur l'autre face, que l'image n'écrit pas. Écriture sans mesure.` |
| Image IMG, ST… au nombre de faces inconnu, « Effacer les pistes vides » cochée | Le message « Écriture lente : nombre de faces de l'image inconnu (…) » s'affiche avant toute écriture du motif, et rien n'est écrit. |
| Aucune calibration utilisable comme référence | `Mesure de la disquette avant l'écriture non faite : …. Écriture avec la courbe du lecteur ; une calibration complète en test fin servira de référence aux prochaines mesures.`, ou « … Écriture avec le profil d'origine ; … » si le lecteur n'a aucune courbe pour cette famille. La raison est celle de la calibration rapide, par exemple « aucune calibration par tête à jour pour la famille Standard 2 us ». La mesure ne lance jamais de calibration complète. Au « Test rapide », l'écriture est au contraire refusée. Sans aucune calibration par tête, le bouton « Écriture lente » de la Bibliothèque calibre d'abord le lecteur, puis écrit sans mesure. |
| Image que l'application ne calibre pas : flux, secteurs durs, TG43, format non calibrable, densité non établie, cellule hors plage | Aucune mesure : l'image est écrite comme sans la case. Pour une image flux, à laquelle gw n'applique pas la précompensation, le journal le dit : `Mesure de la disquette avant l'écriture non faite : image flux …, écrite telle quelle, à laquelle gw n'applique pas la précompensation (flux sans --format). Écriture sans mesure.` |

La mesure écrit le motif sur des cylindres répartis sur tout le disque, sur les deux faces, sans tenir compte du champ « Pistes : ». C'est pourquoi une image qui ne recouvrirait pas ces cylindres n'est pas mesurée : ils garderaient le motif de test. Le contrôle de surface ne porte que sur ces 4 à 9 cylindres par tête, avec des seuils provisoires : un défaut ailleurs n'apparaît qu'au contrôle après écriture, s'il a lieu.

### Pendant une restauration

La restauration écrit en écriture lente, avec 20 essais par piste et 5 passes de réécriture au plus. En mode secteur et en double densité, elle ne refait jamais une calibration existante : elle retient les courbes par tête si elles sont à jour, sinon la courbe commune pour les deux têtes. Quels que soient le test choisi et la case « Mesurer la disquette avant l'écriture lente (…) », elle mesure la disquette de destination juste avant l'écriture, dès qu'elle n'est pas l'original : leur niveau, et leur forme si elle diffère, par la calibration rapide, ou toute la courbe de chaque tête avec « complète (20 à 25 min) » dans la liste « Mesure : ». En copie exacte du flux, la destination n'est jamais mesurée : gw écrit le flux tel quel, sans précompensation. Elle ne calibre chaque tête, en test fin, que si la famille de l'image n'a aucune calibration. En haute densité, elle ne calibre jamais : elle applique les courbes par tête haute densité si elles sont à jour, sinon la courbe commune, sinon le profil d'origine. Avec un seul lecteur, son préchauffage est en général sauté : la lecture de l'original vient de faire travailler le lecteur. Voir [Restaurer une disquette](Restaurer-une-disquette).

### Courbe par tête

Quand « Écriture lente » est cochée et que les courbes par tête de la famille sont à jour, le bouton « Courbe » affiche les deux courbes, tête 0 en bleu et tête 1 en orange, avec le tableau des valeurs de chacune. Sinon, il affiche la courbe commune, s'il en existe une.

![Courbe par tête, données de simulation](images/courbe-par-tete.png)

*Calibration simulée en test fin : tête 0 en bleu, tête 1 en orange, environ 40 ns au-dessus, marche entre les cylindres 43 et 44 ; en tirets, les courbes décalées au niveau de la dernière disquette mesurée, et ses mesures en losanges.*
