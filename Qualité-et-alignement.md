# Qualité et alignement

L'onglet « Qualité & alignement » lit une disquette sans rien y écrire et donne l'état de chaque piste : SAIN, À SURVEILLER ou CRITIQUE. Servez-vous-en avant d'archiver une disquette ancienne, pour trier une collection ou pour comparer deux lecteurs.

Le même onglet guide le réglage de l'alignement de la tête d'un lecteur, une intervention mécanique à réserver à un lecteur réellement déréglé. Il affiche aussi le résultat du [contrôle après écriture](Contrôle-après-écriture). On y accède par la carte « Vérifier une disquette ou un lecteur » de l'Accueil.

## Avant de commencer

- Une disquette [MFM](Glossaire) double densité (Amiga, Atari ST, PC 720 Ko). Une disquette haute densité, GCR ou FM ne donne pas de mesure significative : voir [Formats et limites](Formats-et-limites).
- Un original protégé en écriture (fenêtre ouverte sur une 3,5", encoche couverte sur une 5,25") : la mesure ne fait que lire, mais c'est une bonne pratique.
- Pour comparer des lecteurs ou régler un alignement : une [disquette pressée](Glossaire) en bon état, original du commerce dupliqué en usine.
- Le module d'analyse de flux, compilé au démarrage : voir [Installation](Installation).

## Pas à pas

### Mesurer une disquette

1. Dans le champ « Lecteur : » du bandeau du haut, choisissez A ou B pour une nappe PC avec twist, ou 0 à 3 pour une nappe droite, le cas typique d'un lecteur Amiga (voir [Premiers pas](Premiers-pas)). Laissez « COM : » vide : le Greaseweazle est détecté automatiquement.
2. Insérez la disquette et ouvrez l'onglet « Qualité & alignement ».
3. Dans la liste « Mesure : », choisissez :
   - « Rapide (5 cylindres) » : cylindres 0, 20, 40, 60 et 79, pour un aperçu (30 s selon l'infobulle) ;
   - « Standard (0-70 pas 10) » : le réglage par défaut, pour trier une collection ;
   - « Complet (0-79) » : tous les cylindres, pour un état complet (2 à 3 min).

   Un cylindre est une position de la tête : 0 au bord extérieur, 79 près du centre.
4. Laissez « Têtes : » sur « 0+1 » pour mesurer les deux faces (« 0 » ou « 1 » pour une seule), et « Tours : » sur 3 (1 à 10). Pour une disquette douteuse, l'infobulle conseille 5 tours.
5. Cliquez sur « MESURER LA DISQUETTE ». Le bouton « Arrêter » de la barre inférieure interrompt la mesure.
6. Lisez le grand bandeau coloré (l'état du support), la ligne en dessous (la qualité de lecture), puis le tableau.

### Régler le jitter

Le [jitter](Glossaire) est la dispersion des intervalles courts du signal : plus il est faible, plus la piste est nette. Sous le premier seuil, la piste peut être SAINE ; sous le second, elle est au plus À SURVEILLER ; au-delà, elle est CRITIQUE.

1. Dans l'Accueil, cliquez sur la carte « Régler le jitter ».
2. Dans la fenêtre « Réglage du jitter », choisissez un « Préréglage : » : « Standard (120 / 250 ns) », le réglage d'origine, « Strict (90 / 180 ns) » ou « Très strict (70 / 140 ns) ». Vous pouvez aussi saisir vos valeurs dans « SAIN si le jitter est inférieur à : » et « À SURVEILLER s'il est inférieur à : » ; le préréglage affiche alors « Personnalisé ».
3. Cliquez sur « Enregistrer ». « Valeurs par défaut » revient au préréglage Standard. Le journal confirme, par exemple : `Réglage du jitter : SAIN sous 90 ns, À SURVEILLER sous 180 ns, CRITIQUE au-delà (prochaines mesures).`

![La fenêtre Réglage du jitter](images/reglage-jitter.png)

*La fenêtre « Réglage du jitter », ouverte par la carte « Régler le jitter » de l'Accueil.*

Ces seuils valent pour cet onglet, pour le [contrôle après écriture](Contrôle-après-écriture) et pour le contrôle de la copie lors d'une [restauration](Restaurer-une-disquette). Un réglage plus strict fait réécrire davantage de pistes, donc écrire davantage sur la disquette. Sauf raison précise, gardez « Standard (120 / 250 ns) ». Quelques jugements gardent toujours les seuils Standard : voir [Seuils de jitter](#seuils-de-jitter).

### Régler l'alignement d'un lecteur (guide)

> **Attention avant d'ouvrir un lecteur.**
>
> - Ne réglez un lecteur que s'il lit mal des disquettes que d'autres lisent bien, ou si ses disquettes ne se relisent pas ailleurs. Un lecteur qui lit mal est le plus souvent sale : nettoyez d'abord ses têtes avec une disquette de nettoyage (carte « Nettoyer les têtes du lecteur » de l'Accueil, voir [Nettoyer les têtes](Nettoyer-les-têtes)).
> - Le réglage se fait lecteur ouvert, sous tension, disquette en rotation. Ne touchez ni l'électronique ni les têtes ; tenez les outils métalliques à l'écart.
> - Avant de desserrer quoi que ce soit, tracez un repère fin à cheval sur le moteur pas à pas et son support : c'est votre position 0, et le seul moyen de revenir en arrière.
> - Réglez avec une disquette pressée, jamais avec une disquette écrite par un lecteur : vous aligneriez le vôtre sur les défauts de l'autre.
> - Les disquettes écrites par votre lecteur avant le réglage peuvent se relire moins bien après.
> - L'ouverture d'un lecteur se fait à vos risques. En cas de doute, contentez-vous de mesurer et de comparer avec un autre lecteur.

1. Choisissez le lecteur et insérez la disquette pressée. Choisissez la mesure « Standard (0-70 pas 10) » ou « Complet (0-79) », et les têtes « 0+1 ».
2. Cochez « Mode réglage du lecteur (guide) » : les boutons « Repère (position 0) », « J'ai tourné +1 cran » et « J'ai tourné -1 cran » apparaissent, avec une ligne de position. Le petit champ sous « Continu » règle la pause du mode continu, en secondes.
3. Le moteur étant sur son repère, cliquez sur « Repère (position 0) » : l'application mesure la position de départ et remet le guide à zéro.
4. Desserrez légèrement les vis du moteur pas à pas. Tournez-le d'un petit cran dans un sens, que vous appellerez « + », puis cliquez sur « J'ai tourné +1 cran ». La mesure démarre.
5. Suivez la recommandation affichée sous le bandeau (le journal la reprend après « Guide alignement : ») :
   - « AMÉLIORATION » : continuez dans le même sens, d'un cran ;
   - « DÉGRADATION » : revenez d'un cran, puis essayez l'autre sens ;
   - « Pas de changement net » : le cran était trop petit, tournez encore d'un cran ;
   - « OPTIMUM TROUVÉ » : revenez d'un cran sur la meilleure position, cliquez sur le bouton de ce sens, puis resserrez les vis.

   La recommandation ne compare qu'avec la position précédente : après ce retour, elle peut proposer de continuer. Fiez-vous alors à la ligne de position, par exemple « Position 1  |  meilleure position : 1 (score …) ».
6. **Chaque fois que vous tournez le moteur, cliquez sur le bouton du sens dans lequel vous l'avez tourné** : c'est ainsi que le guide connaît la position courante.
7. Vis resserrées, cliquez sur « MESURER LA DISQUETTE », qui mesure sans changer de position, pour vérifier que rien n'a bougé au serrage. Le guide répond par exemple « Position 1 re-mesurée. Meilleure position connue : 1. ». Le score de la ligne « Qualité de lecture » doit rester proche du meilleur. Si la position courante n'est pas la meilleure, le guide indique de combien de crans revenir, et dans quel sens.

Pour suivre le score pendant que vous tournez le moteur, cochez « Continu » avant de cliquer sur « MESURER LA DISQUETTE » : la mesure se relance après la pause. « Arrêter », actif pendant une mesure, coupe la boucle, comme un clic sur un bouton du guide.

## Ce que vous verrez

### Le journal

Exemple : disquette Amiga saine, lecteur A, mesure « Standard (0-70 pas 10) », têtes « 0+1 », 3 tours. La sortie de gw est résumée par « … ».

```
>>> gw read --drive=A --revs=3 --tracks=c=0,10,20,30,40,50,60,70:h=0-1 "C:\Users\<utilisateur>\AppData\Local\Temp\GreaseweazleGUI\align.scp"
…
<<< Terminé (code retour : 0, … s, … ligne(s) reçues)
Mesure : SUPPORT SAIN  -  16/16 pistes propres (erreurs, trous, stabilité, jitter dans les normes)
Mesure : score moyen … (BON)
```

La commande lit en [flux](Glossaire) les cylindres choisis (`c=`) sur les deux têtes (`h=0-1`), avec le nombre de tours demandé (`--revs=3`). gw ne décode pas les secteurs : l'application analyse elle-même le signal. Le fichier `align.scp` est remplacé à chaque mesure.

### À l'écran

- **Le grand bandeau** donne l'état du support : `SUPPORT SAIN` en vert, `SUPPORT À SURVEILLER … ->  dump flux recommandé` en orange, `SUPPORT CRITIQUE … ->  dump flux immédiat conseillé` en rouge, avec les pistes en cause. Un dump flux est une sauvegarde en SCP : voir « Lecture / Dump » dans [Autres onglets](Autres-onglets). Ce verdict ne dépend pas du contenu : il se compare d'une disquette à l'autre. Une piste à zone instable compte parmi les pistes marginales, même sur un original protégé en bon état.
- **La ligne en dessous** donne la qualité de lecture, par exemple `Qualité de lecture : score … - BON   |   meilleur …`, de EXCELLENT à MAUVAIS ; plus le score est bas, meilleure est la lecture. Dès la deuxième mesure s'ajoute une tendance : « MIEUX (v) », « MOINS BIEN (^) » ou « stable ». Le score dépend du contenu : il ne se compare que sur la même disquette.
- **Les barres**, une par piste (`c0.0`, `c0.1`... quand les deux têtes sont lues) : une barre courte correspond à un bon score. Un trait noir marque la référence, un trait bleu le meilleur score depuis le dernier « Réinitialiser ».
- **Une ligne orange**, seulement si une piste a une zone qui change d'un tour à l'autre : `Zone instable d'un tour à l'autre (protection contre la copie ou défaut du support) : …`. Elle ne tranche pas entre les deux causes : voir [Zones instables](#zones-instables).
- **Le tableau**, une ligne par piste, aux cases colorées du vert (excellent) au rouge (mauvais). Son infobulle rappelle les seuils en vigueur.

| Colonne | Contenu |
|---|---|
| Piste | `cylindre.tête` : `40.1` est le cylindre 40, tête 1. |
| État | SAIN, À SURVEILLER, CRITIQUE ou ILLISIBLE (signal inexploitable), suivi de « (zone instable) » si une zone change d'un tour à l'autre. Le contrôle après écriture ajoute ABSENTE et NON JUGÉE. |
| Erreurs | Intervalles qui ne correspondent à aucune durée valide, en moyenne par tour. 0 attendu. |
| Trous | Absences de signal, en moyenne par tour : la couche magnétique ne répond plus. 0 attendu. |
| Stab | Écart du nombre de transitions entre le tour le plus chargé et le moins chargé. |
| Jitter ns | Dispersion des intervalles courts, en nanosecondes. |
| Score | Note de lecture de la piste : plus basse, meilleure. |
| vs réf | Écart du score à la référence, en % : négatif, mieux que la référence. |
| Asym. | Asymétrie des intervalles moyens et longs. Elle entre dans le score, mais ne change jamais l'état : voir [Asymétrie](#asymétrie). |
| Cell ns | Durée d'une cellule, l'unité de temps de l'enregistrement : proche de 2 000 ns en double densité standard, de 1 890 ns sur une piste longue (long track). |

## Exemples

### Comparer deux lecteurs avec la même disquette

1. Mesurez une disquette pressée dans le lecteur A, en « Standard (0-70 pas 10) ».
2. Cliquez sur « Fixer comme référence ». Sous les boutons, « Aucune référence » devient par exemple « Référence : lecteur A, tête 0+1, 15/10 14:05 (16 piste(s)) ». La référence est conservée au prochain lancement.
3. Insérez la même disquette dans l'autre lecteur, choisissez-le dans le bandeau et cliquez sur « MESURER LA DISQUETTE ».
4. Lisez la colonne « vs réf » : `-15 %` signifie que le second lecteur lit la piste 15 % mieux que le premier, `+40 %` qu'il la lit moins bien. La disquette étant la même, l'écart vient du lecteur.

Le bouton « Réinitialiser » de l'onglet efface la référence, le meilleur score, la tendance, le guide et le tableau. Ne le confondez pas avec « Réinitialiser » de la barre inférieure, qui remet tous les paramètres de l'interface à leurs valeurs par défaut et supprime le fichier de configuration, après confirmation.

### Des zones instables sur une copie

Une disquette Workbench, écrite à partir d'un ADF sans protection, est mesurée en « Complet (0-79) ». Le bandeau affiche « SUPPORT À SURVEILLER … », et six pistes sont « À SURVEILLER (zone instable) » : 42.1, 58.1 à 61.1 et 67.0 (numéros d'exemple). Le journal ajoute :

```
Mesure : pistes instables sur des cylindres voisins d'une même face (c58-c61 tête 1) : défaut du support probable (rayure, usure) plutôt qu'une protection.
```

Pour 42.1 et 67.0, pistes isolées, la mesure seule ne tranche pas, mais la source le fait : un ADF ne porte aucune zone instable, toutes ces zones viennent donc de la disquette écrite. Recopiez l'image sur une autre disquette, avec le [contrôle après écriture](Contrôle-après-écriture) : il réécrit lui-même une piste qui se relit instable alors que la source n'en contient pas.

## En cas de problème

| Situation | Que faire |
|---|---|
| « Le module d'analyse SCP n'a pas pu être compilé (Add-Type). » | La mesure a besoin de ce module : voir [Installation](Installation) et [Dépannage](Dépannage). |
| « Indiquez au moins un cylindre valide (0-83). » | Le champ « Cylindres : » est vide ou ne contient aucun nombre de 0 à 83. |
| Toutes les pistes sont ILLISIBLE. | Vérifiez la disquette, le lecteur choisi dans le bandeau et la propreté des têtes. Une disquette haute densité ou d'un autre codage que le MFM double densité (Commodore 64, Apple II...) ne se mesure pas. |
| « Séquence interrompue : gw a retourné une erreur. » dans le journal, ou « Mesure interrompue (erreur gw) » en mode continu. | Lisez les lignes du journal juste au-dessus : Greaseweazle non détecté, lecteur absent... |
| La case « Asym. » est orange, mais la piste est SAINE. | C'est normal : l'asymétrie ne change pas l'état et ne déclenche aucune réécriture. Voir [Asymétrie](#asymétrie). |
| « (zone instable) » après l'état d'une piste. | Bits faibles d'une protection ou défaut localisé du support : relisez, comparez avec un autre exemplaire et faites un dump flux. Voir [Zones instables](#zones-instables). |
| « Opération en cours : modifiez le réglage du jitter une fois l'opération terminée. » | La fenêtre « Réglage du jitter » ne s'ouvre pas pendant une commande gw, une calibration, un contrôle après écriture ou une restauration, pour qu'un contrôle en cours ne change pas de critères. Attendez la fin de l'opération. |
| « Le seuil À SURVEILLER doit dépasser le seuil SAIN d'au moins 10 ns. » | Augmentez le second seuil ou baissez le premier. |

Autres cas : [Dépannage](Dépannage).

## Détails techniques

### Mesure

Le fichier `%TEMP%\GreaseweazleGUI\align.scp` est supprimé avant chaque cycle. Seuls le lecteur et le port COM du bandeau sont transmis à `gw read`, pas les options flippy, densel ou fake index des onglets Écriture et Lecture.

- **Cylindres** : liste libre de 0 à 83, séparés par des virgules, des points-virgules ou des espaces, triés et dédoublonnés. Une saisie dans ce champ fait passer la liste « Mesure : » à « Personnalisé ».
- **Continu** : pause de 0 à 60 s entre deux cycles, 2 s par défaut ; une erreur gw arrête la boucle.
- **Fixer comme référence** : mémorise le score de chaque piste et le libellé « lecteur, tête, date », dans la [configuration](Configuration-et-fichiers). « vs réf » vaut (score − score de référence) / score de référence × 100.

### Analyse d'une piste

Le module d'analyse (C#, compilé au démarrage) traite chaque tour séparément :

1. **Cellule** : médiane des intervalles compris entre 3 et 5 µs, divisée par 2, ce qui convient à la cellule de 2 µs (AmigaDOS) comme à celle de 1,89 µs (long tracks). Moins de 50 intervalles dans cette fenêtre sur un tour : piste ILLISIBLE.
2. **Classement** de chaque intervalle par son nombre de cellules arrondi : 2, 3 ou 4 (MFM) ; 5, marqueur de format toléré (long tracks, syncs spéciaux) ; au moins 20 µs, **trou** ; à plus de 0,35 cellule d'un entier, ou tout autre nombre, **erreur**. Moins de 50 intervalles de 2 cellules : ILLISIBLE.
3. **Jitter** : écart-type des intervalles de 2 cellules, en ns.
4. **Asymétrie** : |R3 − 1,5| + |R4 − 2|, où R3 et R4 sont les moyennes des intervalles de 3 et de 4 cellules divisées par celle des intervalles de 2 cellules.

Jitter, R3, R4, erreurs, trous et cellule sont moyennés sur les tours. La **stabilité** vaut le nombre maximal moins le nombre minimal de transitions par tour. Le **score** vaut jitter + 2 000 × asymétrie + 5 × erreurs + 50 × trous + stabilité, arrondi.

### États et seuils

| État | Conditions |
|---|---|
| SAIN | erreurs ≤ 3, trous = 0, stabilité ≤ 2 et jitter < seuil SAIN (120 ns en Standard) |
| À SURVEILLER | sinon, erreurs ≤ 20, trous ≤ 1, stabilité ≤ 10 et jitter < seuil À SURVEILLER (250 ns en Standard) |
| CRITIQUE | au moins une valeur au-delà |
| ILLISIBLE | flux inexploitable (voir l'analyse) |
| ABSENTE | contrôle après écriture : piste absente de la relecture |
| NON JUGÉE | contrôle après écriture : piste SAINE par ses mesures, relue avec une zone instable que la source peut contenir |

Dans cet onglet, une piste à zone instable est en outre au moins À SURVEILLER. L'asymétrie et le score ne changent jamais l'état.

| Couleur des cases | Vert franc | Vert-jaune | Orange | Rouge |
|---|---|---|---|---|
| Erreurs | 0 | ≤ 3 | ≤ 20 | > 20 |
| Trous | 0 | - | ≤ 1 | > 1 |
| Stab | ≤ 2 | ≤ 5 | ≤ 10 | > 10 |
| Jitter ns (Standard) | < 60 | < 120 | < 200 | ≥ 200 |
| Score | < 100 | < 200 | < 400 | ≥ 400 |
| vs réf (%) | ≤ 10 | ≤ 30 | ≤ 100 | > 100 |
| Asym. | < 0,02 | < 0,05 | < 0,10 | ≥ 0,10 |

La colonne État est verte (SAIN), vert-jaune (NON JUGÉE), orange (À SURVEILLER) ou rouge (CRITIQUE, ILLISIBLE, ABSENTE). La colonne Cell ns n'est pas colorée.

### Seuils de jitter

| Préréglage | SAIN sous | À SURVEILLER sous | Couleurs Jitter ns (vert franc / vert-jaune / orange) |
|---|---|---|---|
| Standard, par défaut | 120 ns | 250 ns | < 60 / < 120 / < 200 ns |
| Strict | 90 ns | 180 ns | < 45 / < 90 / < 144 ns |
| Très strict | 70 ns | 140 ns | < 35 / < 70 / < 112 ns |

- **Valeurs personnalisées** : seuil SAIN de 30 à 300 ns par pas de 5, seuil À SURVEILLER de 40 à 600 ns par pas de 10, au moins 10 ns au-dessus du seuil SAIN. La case est vert franc sous la moitié du seuil SAIN, vert-jaune sous le seuil SAIN, orange sous la plus grande de deux valeurs (0,8 fois le seuil À SURVEILLER, ou la moyenne des deux seuils).
- **Toujours aux seuils Standard**, quel que soit le réglage : le garde-fou « plus de la moitié des pistes faibles » du contrôle après écriture, l'état de la disquette d'origine en restauration et le repérage des pistes déjà critiques d'une image SCP avant son écriture.
- Le réglage vaut à partir de la prochaine mesure et s'enregistre dans la [configuration](Configuration-et-fichiers).

### Asymétrie

L'intervalle de 3 cellules doit durer 1,5 fois celui de 2 cellules, et celui de 4 cellules 2 fois. L'asymétrie mesure l'écart à ces proportions. Elle vaut 0 pour une piste parfaite, et 0,05 ajoute 100 points au score.

Elle ne change ni l'état de la piste ni les réécritures du contrôle après écriture, pour trois raisons :

- elle n'a pas de signe, et ne dit donc pas s'il faut plus ou moins de précompensation ;
- elle ne tient pas compte des voisins de chaque intervalle, et dépend donc aussi du contenu de la piste et du lecteur ;
- c'est un biais systématique : une réécriture avec le même réglage le reproduirait et userait la disquette sans gain.

Le jitter, lui, mesure la part aléatoire du signal, qu'une réécriture peut corriger. La calibration mesure la bonne grandeur, le décalage de pic, avec son signe : voir [Calibration : détails techniques](Calibration-détails-techniques).

Une piste SAINE à l'asymétrie moyenne est normale. Pour aller plus loin, refaites la calibration en « Test fin : tous les cylindres » sur une disquette sacrifiée (bouton « Calibrer » de l'onglet « Écriture »), ou essayez une autre disquette. Une asymétrie moyenne sur plusieurs disquettes est la signature du lecteur. Comme le score, elle ne se compare que sur une même disquette.

### Zones instables

Une zone instable est une portion de piste qui se relit différemment à chaque tour. Elle vient des **bits faibles** d'une protection contre la copie, écrits volontairement de façon ambiguë, ou d'un **défaut localisé du support** (rayure, usure). Sur une disquette inconnue, la mesure ne peut pas les distinguer : la ligne orange reste neutre, et la piste est au moins À SURVEILLER, puisqu'elle ne se relit pas à l'identique.

- **Détection** : pistes double densité (cellule de 1 700 à 2 300 ns) lues sur au moins deux tours. Le tour de référence est découpé en blocs de 32 intervalles, chacun recherché dans les autres tours. Un bloc est instable s'il manque dans au moins deux autres tours, ou dans l'autre tour quand seuls deux tours sont lus. Le premier et le dernier bloc sont ignorés. Avec trois tours ou plus, deux tours de référence sont essayés et le moins instable est retenu.
- **Zone instable** : au moins 3 blocs instables consécutifs, l'ensemble des blocs instables ne couvrant pas plus du quart de la piste. Le journal liste les pistes concernées (`Mesure : zone instable d'un tour à l'autre sur … piste(s) : …`). En mode guide, la ligne orange remplace la recommandation à l'écran, qui reste dans le journal.
- **Cylindres voisins** : quand au moins trois cylindres consécutifs d'une même face sont instables, la ligne orange se poursuit par `; cylindres voisins … : défaut du support probable`, et le journal ajoute une ligne. C'est une heuristique : une protection tient en général sur une piste isolée, une rayure touche des pistes voisines. Le repérage ne joue qu'en « Complet (0-79) » ou avec une liste libre de cylindres consécutifs.

**Que faire devant une zone instable.**

1. **Relisez** en « Complet (0-79) » avec 5 tours, têtes propres, ou avec un second lecteur. Une zone qui revient sur les mêmes pistes est sur la disquette.
2. **Comparez** avec un autre exemplaire du même titre : les mêmes pistes instables désignent la protection, des pistes différentes un défaut. Une copie se compare à sa source : une image secteur (ADF, IMG, ST...) ne contient aucune zone instable.
3. **Faites un dump flux** sur plusieurs tours (« Lecture / Dump », voir [Autres onglets](Autres-onglets)) avant qu'un support fatigué ne se dégrade.

**Conséquences pour la copie.** D'un flux (SCP ou KryoFlux), gw n'écrit que le premier tour : les bits faibles y sont figés et la protection n'est pas reproduite. Un IPF, un HFE v3 ou un EDSK, au contraire, décrit ses zones faibles, et gw les reproduit. Le contrôle après écriture utilise le même calcul par piste, mais juge chaque zone instable d'après la source : voir [Zones instables sur la copie](Contrôle-après-écriture#zones-instables-sur-la-copie).

### Bandeaux, barres et guide

- **État du support** : SUPPORT CRITIQUE dès qu'une piste est critique ou illisible, SUPPORT À SURVEILLER dès qu'une piste est à surveiller, sinon SUPPORT SAIN. Il ne dépend pas du score.
- **Qualité de lecture** : score moyen des pistes lisibles, EXCELLENT sous 100, BON sous 200, MOYEN sous 400, MAUVAIS au-delà. La tendance compare à la mesure précédente, avec une marge de 2 points. « meilleur » est le meilleur score moyen depuis le dernier « Réinitialiser ». Avec une référence fixée, la ligne ajoute `référence …`, le score moyen de la référence.
- **Barres** : échelle automatique, la plus grande valeur affichée plus 15 %, arrondie à 50, au minimum 100.
- **Guide** : AMÉLIORATION si le score descend sous 97 % de celui de la position précédente, DÉGRADATION s'il dépasse 103 %, sinon « Pas de changement net ». OPTIMUM TROUVÉ quand la position précédente est la meilleure connue et que ses deux voisines sont plus mauvaises de plus de 3 %. « (Meilleur connu : position N.) » s'ajoute quand le score courant dépasse le meilleur de plus de 10 %. « Repère (position 0) » efface les positions mémorisées.
