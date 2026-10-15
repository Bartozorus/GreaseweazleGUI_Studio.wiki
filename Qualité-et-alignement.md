# Qualité et alignement

## En bref

L'onglet « Qualité & alignement » lit une disquette sans rien y écrire et indique dans quel état elle se trouve. Chaque piste mesurée (un anneau de la disquette, sur une face) reçoit un verdict, SAIN, À SURVEILLER ou CRITIQUE, et un grand bandeau coloré résume l'état du support. Utilisez-le avant d'archiver une disquette ancienne, pour trier une collection ou pour comparer deux lecteurs avec la même disquette.

Le même onglet sert aussi à régler l'alignement de la tête d'un lecteur : un guide indique, mesure après mesure, dans quel sens tourner le moteur qui déplace la tête. Il s'agit d'une intervention mécanique, à réserver à un lecteur réellement soupçonné d'être déréglé.

On y accède par la carte « Vérifier une disquette ou un lecteur » de l'onglet « Accueil ». Le [contrôle après écriture](Contrôle-après-écriture) y affiche aussi son résultat. Les termes techniques de cette page sont définis dans le [Glossaire](Glossaire).

Le jitter maximal d'une piste SAINE se règle depuis la carte « Régler le jitter » de l'Accueil : voir « Régler le jitter » plus bas. Ce réglage change aussi le nombre de pistes que l'[écriture lente](Écriture-lente) réécrit.

## Pas à pas

### Mesurer une disquette

1. Protégez la disquette en écriture : sur une 3,5", ouvrez la fenêtre de protection ; sur une 5,25", couvrez l'encoche. La mesure ne fait que lire, mais c'est une bonne pratique avec un original.
2. Dans le bandeau du haut, choisissez le « Lecteur » : A ou B pour un lecteur branché sur une nappe PC avec twist (bus IBM-PC), 0 à 3 pour une nappe droite (bus Shugart), le cas typique d'un lecteur Amiga. Laissez « COM » vide (« auto ») : le Greaseweazle est détecté automatiquement.
3. Insérez la disquette et ouvrez l'onglet « Qualité & alignement ».
4. Choisissez la « Mesure » :
   - « Rapide (5 cylindres) » : cylindres 0, 20, 40, 60 et 79, pour un aperçu rapide ;
   - « Standard (0-70 pas 10) » : cylindres 0, 10, 20... jusqu'à 70, le réglage par défaut, pour trier une collection ;
   - « Complet (0-79) » : tous les cylindres, pour un état complet de la disquette.

   Un cylindre est une position de la tête : 0 au bord extérieur, 79 près du centre. L'infobulle annonce un contrôle en 30 s pour « Rapide » et 2 à 3 min pour « Complet ».
5. Laissez « Têtes » sur « 0+1 » pour mesurer les deux faces, et « Tours » sur 3. Un tour est une rotation complète de la disquette ; l'infobulle conseille 5 tours pour une disquette douteuse.
6. Cliquez sur « MESURER LA DISQUETTE ». Le bouton « Arrêter » de la barre inférieure interrompt la mesure.
7. Lisez le grand bandeau coloré (l'état du support), puis la ligne juste en dessous (la qualité de lecture). Le tableau du bas donne le détail piste par piste : l'exemple 1 explique chaque colonne.

### Régler le jitter

Le jitter est la dispersion des intervalles courts du signal, en nanosecondes : plus il est faible, plus la piste est nette. C'est l'un des quatre critères de l'état d'une piste, avec les erreurs, les trous et la stabilité. Deux seuils le jugent : sous le premier, la piste peut être SAINE ; sous le second, elle est au plus À SURVEILLER ; au-delà, elle est CRITIQUE.

1. Dans l'onglet « Accueil », cliquez sur la carte « Régler le jitter » (« Choisir le jitter maximal d'une piste saine : plus il est strict, plus l'écriture lente réécrit de pistes. »). La fenêtre « Réglage du jitter » s'ouvre.
2. Choisissez un « Préréglage : » :
   - « Standard (120 / 250 ns) » : le réglage d'origine ;
   - « Strict (90 / 180 ns) » ;
   - « Très strict (70 / 140 ns) ».

   Vous pouvez aussi saisir vos propres valeurs dans « SAIN si le jitter est inférieur à : » et « À SURVEILLER s'il est inférieur à : » : le préréglage affiche alors « Personnalisé ». La fenêtre rappelle « Au-delà : CRITIQUE. Les nouvelles valeurs valent pour les prochaines mesures. »
3. Cliquez sur « Enregistrer ». « Valeurs par défaut » revient au préréglage Standard ; « Annuler » ferme la fenêtre sans rien changer. Le journal confirme le réglage, par exemple `Réglage du jitter : SAIN sous 90 ns, À SURVEILLER sous 180 ns, CRITIQUE au-delà (prochaines mesures).`

![La fenêtre Réglage du jitter](images/reglage-jitter.png)

*La fenêtre « Réglage du jitter », ouverte par la carte « Régler le jitter » de l'Accueil.*

Les seuils s'appliquent à l'état des pistes et aux couleurs de la colonne « Jitter ns » de cet onglet, au [contrôle après écriture](Contrôle-après-écriture), qui réécrit toute piste qui n'est pas SAINE, et au contrôle de la copie lors d'une [restauration](Restaurer-une-disquette). Un réglage plus strict exige un signal plus net : le contrôle réécrit davantage de pistes, donc écrit davantage sur la disquette. Sauf raison précise, gardez « Standard ». Le garde-fou « plus de la moitié des pistes faibles » du contrôle après écriture et l'état de la disquette d'origine lors d'une restauration gardent toujours les seuils Standard (détail dans « Seuils de jitter », plus bas).

Le réglage est refusé pendant une opération (« Opération en cours : modifiez le réglage du jitter une fois l'opération terminée. ») : un contrôle en cours changerait sinon de critères en route.

### Régler l'alignement d'un lecteur (guide)

> **Attention avant d'ouvrir un lecteur.**
>
> - Ne réglez un lecteur que si vous avez une bonne raison de le croire désaligné : il lit mal des disquettes que d'autres lecteurs lisent bien, ou les disquettes qu'il écrit ne se relisent pas ailleurs. Un lecteur qui lit mal est le plus souvent sale : nettoyez d'abord ses têtes (bouton « NETTOYER » de l'onglet « Outils », voir [Autres onglets](Autres-onglets)) et mesurez de nouveau.
> - Le réglage se fait lecteur ouvert, sous tension, disquette en rotation. Ne touchez ni l'électronique ni les têtes, et tenez les outils métalliques à l'écart des composants.
> - Avant de desserrer quoi que ce soit, tracez un repère fin (pointe ou feutre) à cheval sur le moteur pas à pas et son support. Ce repère constitue votre position 0, et le seul moyen de revenir en arrière.
> - Réglez avec une disquette pressée, c'est-à-dire un original du commerce dupliqué en usine, en bon état. Jamais avec une disquette écrite par un lecteur : vous aligneriez le vôtre sur les défauts de l'autre.
> - Les disquettes que votre lecteur a écrites avant le réglage peuvent se relire moins bien après.
> - L'ouverture d'un lecteur se fait à vos risques. En cas de doute, contentez-vous de mesurer et de comparer avec un autre lecteur (exemple 2).

1. Choisissez le lecteur dans le bandeau, insérez la disquette pressée, choisissez la mesure « Standard » ou « Complet » et les têtes « 0+1 ».
2. Cochez « Mode réglage du lecteur (guide) ». Trois boutons apparaissent : « Repère (position 0) », « J'ai tourné +1 cran » et « J'ai tourné -1 cran ». Une ligne de position s'affiche à leur droite, et un petit champ numérique sous « Continu » : la pause, en secondes, entre deux mesures en mode continu (2 par défaut).
3. Le moteur étant sur son repère, cliquez sur « Repère (position 0) ». L'application mesure la position de départ et remet le guide à zéro.
4. Desserrez légèrement les vis du moteur pas à pas, tournez-le d'un petit cran dans un sens, que vous appellerez « + », puis cliquez sur « J'ai tourné +1 cran ». La mesure démarre.
5. Lisez la recommandation, sous le bandeau ; elle est aussi copiée dans le journal après « Guide alignement : ». Suivez-la :
   - « AMÉLIORATION » : continuez dans le même sens, d'un cran ;
   - « DÉGRADATION » : revenez d'un cran, puis essayez l'autre sens ;
   - « Pas de changement net » : le cran était trop petit, tournez encore d'un cran ;
   - « OPTIMUM TROUVÉ » : revenez d'un cran sur la meilleure position et resserrez les vis.
6. Règle d'or : **chaque fois que vous tournez le moteur, cliquez sur le bouton du sens dans lequel vous l'avez tourné**. C'est ainsi que le guide connaît la position courante. « MESURER LA DISQUETTE » mesure sans changer de position.
7. Une fois les vis resserrées, cliquez sur « MESURER LA DISQUETTE » pour vérifier que rien n'a bougé au serrage. La ligne de position doit indiquer que la position courante est la meilleure, et le score de la ligne « Qualité de lecture » doit rester proche du meilleur.

Pour suivre l'évolution du score pendant que vous tournez le moteur, cochez « Continu » avant « MESURER LA DISQUETTE » : la mesure se relance automatiquement après la pause. « Arrêter », actif pendant une mesure, coupe la boucle, et un clic sur un bouton du guide l'arrête aussi.

## Exemple

### Exemple 1 : vérifier une disquette Amiga avant de la sauvegarder

Réglages : « Lecteur » A dans le bandeau, « Mesure » « Standard (0-70 pas 10) », « Têtes » « 0+1 », « Tours » 3. Clic sur « MESURER LA DISQUETTE ».

**Le journal** (ici, la disquette est saine) :

```
>>> gw read --drive=A --revs=3 --tracks=c=0,10,20,30,40,50,60,70:h=0-1 "C:\Users\<utilisateur>\AppData\Local\Temp\GreaseweazleGUI\align.scp"
Reading c=0,10,20,30,40,50,60,70:h=0-1 revs=3
T0.0: Raw Flux (...)
T0.1: Raw Flux (...)
T10.0: Raw Flux (...)
...
T70.1: Raw Flux (...)
<<< Terminé (code retour : 0, ... s, ... ligne(s) reçues)
Mesure : SUPPORT SAIN  -  16/16 pistes propres (erreurs, trous, stabilité, jitter dans les normes)
Mesure : score moyen ... (BON)
```

Ligne par ligne :
- `>>> gw read ...` : la commande lancée par l'application. `read` lit la disquette ; `--drive=A` est le lecteur du bandeau ; `--revs=3` vient de « Tours » ; `--tracks=c=...:h=0-1` donne les cylindres de la « Mesure » (`c=`) et les deux têtes (`h=0-1`). Le fichier `align.scp`, dans le dossier temporaire de Windows (`%TEMP%`), reçoit le [flux](Glossaire) lu, c'est-à-dire le signal magnétique brut ; il est remplacé à chaque mesure.
- `Reading ...` : gw confirme les pistes et le nombre de tours.
- `T0.0: Raw Flux (...)` : cylindre 0, tête 0 lu. gw indique entre parenthèses le nombre de transitions magnétiques et la durée lue. Aucun format n'est donné : gw ne décode pas les secteurs, c'est l'application qui analyse le signal.
- `<<< Terminé (code retour : 0, ...)` : gw a terminé sans erreur (code 0), avec la durée et le nombre de lignes reçues.
- `Mesure : SUPPORT SAIN  -  16/16 ...` : 8 cylindres × 2 têtes = 16 pistes mesurées, toutes saines.
- `Mesure : score moyen ... (BON)` : la qualité de lecture moyenne (voir plus bas).

**À l'écran :**
- **Le grand bandeau** donne l'état du support. Vert : « SUPPORT SAIN ». Orange : `SUPPORT À SURVEILLER  -  <n>/<total> piste(s) marginale(s) : <liste>   ->  dump flux recommandé`. Rouge : `SUPPORT CRITIQUE  -  <n> piste(s) en erreur : <liste>   ->  dump flux immédiat conseillé`, chaque piste étant suivie de son nombre d'erreurs par tour ou de « (illisible) ». « Dump flux » signifie : sauvegarder la disquette en SCP sans attendre, voir « Lecture / Dump » dans [Autres onglets](Autres-onglets). Ce verdict ne dépend pas du contenu : il se compare d'une disquette à l'autre. Une piste à zone instable compte parmi les pistes marginales, y compris sur un original protégé en bon état : voir « Zones instables » dans les détails techniques.
- **La ligne en dessous** donne la qualité de lecture : `Qualité de lecture : score <s> - BON   |   meilleur <s>`. Le niveau va de EXCELLENT à BON, MOYEN et MAUVAIS ; plus le score est bas, meilleure est la lecture. Dès la deuxième mesure, une tendance s'ajoute : « MIEUX (v) », « MOINS BIEN (^) » ou « stable ». Ce score dépend du contenu de la disquette : ne comparez deux scores que sur la même disquette.
- **Les barres** : une barre par piste mesurée, étiquetée `c0.0`, `c0.1`... quand les deux têtes sont lues. Une barre courte correspond à un bon score ; sa couleur suit le niveau du score. Un trait noir marque la référence, un trait bleu le meilleur score obtenu depuis le dernier « Réinitialiser ».
- **Une ligne orange**, sous la ligne de qualité, seulement si une piste a une zone qui change d'un tour à l'autre : `Zone instable d'un tour à l'autre (protection contre la copie ou défaut du support) : <pistes>`. Quand au moins trois cylindres consécutifs d'une même face sont touchés, elle se poursuit par `; cylindres voisins <suites> : défaut du support probable`. La ligne ne tranche pas entre protection et défaut : voir « Zones instables » dans les détails techniques, et l'exemple 4.
- **Le tableau**, une ligne par piste, les cases de mesure colorées de vert (excellent) à rouge (mauvais) :

| Colonne | En clair |
|---|---|
| Piste | `cylindre.tête` : `40.1` = cylindre 40, tête 1 |
| État | verdict de la piste : SAIN, À SURVEILLER, CRITIQUE ou ILLISIBLE (signal inexploitable). « (zone instable) » s'ajoute à l'état d'une piste dont une zone change d'un tour à l'autre ; une telle piste est au moins À SURVEILLER. Après un contrôle après écriture, l'état peut aussi être ABSENTE ou NON JUGÉE (voir « Contrôle après écriture » dans les détails techniques) |
| Erreurs | intervalles entre deux transitions qui ne correspondent à aucune durée valide, en moyenne par tour. 0 attendu |
| Trous | absences de signal d'au moins 20 µs, en moyenne par tour : la couche magnétique ne répond plus à cet endroit. 0 attendu |
| Stab | stabilité : écart du nombre de transitions entre le tour le plus chargé et le moins chargé. Une piste saine se relit presque à l'identique d'un tour à l'autre |
| Jitter ns | dispersion des intervalles courts, en nanosecondes : plus la valeur est basse, plus le signal est net. Ses seuils se règlent depuis l'Accueil (voir « Régler le jitter ») |
| Score | note de lecture de la piste, plus basse = meilleure |
| vs réf | écart du score à la référence, en % ; négatif = mieux que la référence ; « - » sans référence |
| Asym. | asymétrie : écart des intervalles moyens et longs (3 et 4 cellules) à leur proportion théorique, 1,5 et 2 fois l'intervalle court. Elle colore sa case et entre dans le score, mais ne change jamais l'état de la piste : voir « Asymétrie » dans les détails techniques |
| Cell ns | durée d'une cellule, l'unité de temps de l'enregistrement : proche de 2 000 ns (2 µs) sur une disquette double densité standard, 1 890 ns sur une piste longue (long track) |

Laissez la souris sur le tableau : une infobulle rappelle les critères et les seuils en vigueur. Avec le préréglage Standard, elle affiche :

```
État par piste : SAIN / À SURVEILLER / CRITIQUE, d'après les erreurs, les trous, la stabilité et le jitter.
Jitter : SAIN sous 120 ns, À SURVEILLER sous 250 ns (onglet Accueil, « Régler le jitter »).
Couleurs de la colonne Jitter : <60 / <120 / <200 ns. Asymétrie : <0,02 / <0,05 / <0,10 (couleur et score seulement, sans effet sur l'état).
```

Les valeurs de jitter suivent le réglage de l'Accueil.

### Exemple 2 : comparer deux lecteurs avec la même disquette

1. Disquette pressée dans le lecteur A, mesure « Standard », clic sur « MESURER LA DISQUETTE ».
2. Clic sur « Fixer comme référence ». Sous les boutons, « Aucune référence » devient par exemple « Référence : lecteur A, tête 0+1, 15/10 14:05 (16 piste(s)) », et le journal écrit « Mesure : référence fixée (lecteur A, tête 0+1, 15/10 14:05). ». La référence est enregistrée dans la configuration : elle est conservée au prochain lancement.
3. Insérez la même disquette dans l'autre lecteur, choisissez-le dans le bandeau (B, par exemple) et cliquez sur « MESURER LA DISQUETTE ».
4. Lisez la colonne « vs réf » : `-15 %` sur une piste signifie que le second lecteur la lit 15 % mieux que le premier, `+40 %` qu'il la lit moins bien. La ligne de qualité ajoute `référence <score>` à côté du score courant. La disquette étant la même, l'écart vient du lecteur.

Le bouton « Réinitialiser » de l'onglet, à droite de « Fixer comme référence », efface la référence, le meilleur score, la tendance et le guide. À ne pas confondre avec « Réinitialiser » de la barre inférieure, qui rétablit tous les paramètres de l'application à leurs valeurs par défaut.

### Exemple 3 : une séance de réglage avec le guide

Les messages ci-dessous sont ceux de l'application ; les scores, propres à chaque disquette, sont notés `<s0>`, `<s1>`...

1. Moteur sur son repère, clic sur « Repère (position 0) » :
   `Position 0 mesurée (score <s0>). Tournez le stepper d'UN PETIT cran dans un sens, puis cliquez sur le bouton correspondant.`
   Le stepper est le moteur pas à pas.
2. Un cran dans le sens « + », clic sur « J'ai tourné +1 cran ». Le score a baissé de plus de 3 % :
   `AMÉLIORATION (<s0> -> <s1>) : CONTINUEZ dans le sens '+', encore un cran, puis mesurez.`
3. Encore un cran « + », clic sur « J'ai tourné +1 cran ». Le score remonte de plus de 3 %, et la position 1 est meilleure que ses deux voisines :
   `OPTIMUM TROUVÉ à la position 1 (score <s1>) : RECULEZ d'un cran (sens '-'), resserrez les vis, re-mesurez pour contrôle.`
4. Un cran en arrière, clic sur « J'ai tourné -1 cran » pour que le guide suive le mouvement. La ligne de position affiche « Position 1  |  meilleure position : 1 (score ...) ». La recommandation compare seulement avec la position précédente et peut proposer de continuer : fiez-vous à la ligne de position. Le moteur est sur la meilleure position : resserrez les vis.
5. Clic sur « MESURER LA DISQUETTE » : « Position 1 re-mesurée. Meilleure position connue : 1. » Le réglage n'a pas bougé au serrage. Si la position affichée n'est pas la meilleure, le guide indique de combien de crans revenir, et dans quel sens.

### Exemple 4 : des zones instables sur une copie

Une disquette Workbench a été écrite à partir d'un ADF, une image sans protection. Elle est mesurée en « Complet (0-79) », « Têtes » « 0+1 », « Tours » 3. Les numéros de pistes sont un exemple ; les scores sont omis.

```
Mesure : SUPPORT À SURVEILLER  -  6/160 piste(s) marginale(s) : 42.1, 58.1, 59.1, 60.1, 61.1, 67.0   ->  dump flux recommandé
Mesure : zone instable d'un tour à l'autre sur 6 piste(s) : 42.1, 58.1, 59.1, 60.1, 61.1, 67.0. Bits faibles d'une protection contre la copie probable, ou défaut localisé du support : une copie faite depuis un flux n'en écrit qu'un tour et ne les reproduit pas fidèlement.
Mesure : pistes instables sur des cylindres voisins d'une même face (c58-c61 tête 1) : défaut du support probable (rayure, usure) plutôt qu'une protection.
Mesure : score moyen ... (BON)
```

À l'écran, les six pistes sont « À SURVEILLER (zone instable) », et la ligne orange affiche `Zone instable d'un tour à l'autre (protection contre la copie ou défaut du support) : 42.1, 58.1, 59.1, 60.1, 61.1, 67.0 ; cylindres voisins c58-c61 tête 1 : défaut du support probable`.

Lecture du résultat :
- **58.1 à 61.1** : quatre cylindres consécutifs de la face 1. Une rayure ou une usure touche en général plusieurs pistes voisines : l'application signale un défaut du support probable.
- **42.1 et 67.0** : pistes isolées. La mesure seule ne permet pas de choisir entre une protection et un défaut ponctuel. Ici, la source tranche : un ADF ne contient que des secteurs décodés et ne peut porter aucune zone instable. Ces zones viennent donc de la disquette écrite.
- **Que faire** : la copie est défectueuse à ces endroits. Recopiez l'image sur une autre disquette, avec le [contrôle après écriture](Contrôle-après-écriture) : il applique lui-même cette règle et réécrit une piste qui se relit instable alors que la source n'en contient pas.

## En cas de problème

- **« Le module d'analyse SCP n'a pas pu être compilé (Add-Type). »** La mesure a besoin de ce module, compilé au démarrage de l'application : voir [Installation](Installation) et [Dépannage](Dépannage).
- **« Indiquez au moins un cylindre valide (0-83). »** Le champ « Cylindres » est vide ou ne contient aucun nombre de 0 à 83.
- **Toutes les pistes sont ILLISIBLE.** Aucune disquette dans le lecteur, mauvais lecteur choisi dans le bandeau, têtes sales, ou disquette d'un type que la mesure ne sait pas analyser : haute densité, ou codage autre que le MFM double densité (Commodore 64, Apple II...).
- **« Séquence interrompue : gw a retourné une erreur. » dans le journal (« Mesure interrompue (erreur gw) » sous le bandeau en mode continu).** gw a renvoyé une erreur : lisez les lignes du journal juste au-dessus (Greaseweazle non détecté, lecteur absent...).
- **Les scores varient fortement d'une disquette à l'autre.** Ce comportement est normal : le score dépend du contenu. Pour l'état d'une disquette, fiez-vous au bandeau SAIN / À SURVEILLER / CRITIQUE ; le score sert à comparer des lecteurs ou des réglages sur la même disquette.
- **La case « Asym. » est orange, mais la piste est SAINE.** Ce comportement est normal : l'asymétrie ne change pas l'état d'une piste et ne déclenche aucune réécriture. Voir « Asymétrie » dans les détails techniques, qui explique aussi quoi faire si elle reste moyenne.
- **« (zone instable) » après l'état d'une piste, qui est au moins À SURVEILLER, et une ligne orange « Zone instable d'un tour à l'autre (protection contre la copie ou défaut du support) : ... ».** Une zone de la piste se relit différemment à chaque tour : bits faibles d'une protection contre la copie, ou défaut localisé du support. La mesure d'une disquette inconnue ne permet pas de trancher. Relisez, comparez avec un autre exemplaire et faites un dump flux : voir « Que faire devant une zone instable » dans les détails techniques.
- **« ; cylindres voisins c58-c61 tête 1 : défaut du support probable » à la fin de la ligne orange.** Au moins trois cylindres consécutifs d'une même face ont une zone instable : une rayure ou une usure est plus probable qu'une protection. Voir l'exemple 4.
- **« Opération en cours : modifiez le réglage du jitter une fois l'opération terminée. »** La fenêtre « Réglage du jitter » ne s'ouvre pas tant qu'une commande gw est en cours (mesure, lecture, écriture), ni pendant une calibration, un contrôle après écriture ou une restauration. Attendez la fin de l'opération.
- **« Le seuil À SURVEILLER doit dépasser le seuil SAIN d'au moins 10 ns. »** Dans la fenêtre « Réglage du jitter », augmentez le second seuil ou baissez le premier.

Autres cas : [Dépannage](Dépannage).

## Détails techniques

### Mesure

Chaque cycle lit en flux les cylindres choisis, puis analyse chaque piste. La commande est `gw read --drive=<lecteur> [--device=<COM>] --revs=<Tours> --tracks=c=<cylindres>:h=<têtes> "%TEMP%\GreaseweazleGUI\align.scp"`, avec le lecteur et le port COM du bandeau seulement : les options de lecteur des onglets Écriture et Lecture (flippy, densel, fake index) ne sont pas transmises. Le fichier est supprimé avant chaque cycle.

- **Mesure** : préréglage des cylindres, Rapide (0, 20, 40, 60, 79), Standard (0 à 70 par pas de 10, par défaut) ou Complet (0 à 79). Le champ **Cylindres** accepte aussi une liste libre de cylindres de 0 à 83, séparés par des virgules (ou des points-virgules, ou des espaces), triés et dédoublonnés ; une saisie dans ce champ fait passer le préréglage à Personnalisé.
- **Têtes** : 0, 1 ou 0+1 (`h=0`, `h=1`, `h=0-1`).
- **Tours** lus par piste : 1 à 10, 3 par défaut.
- **Continu** : relance un cycle après la pause (champ visible en mode guide, 0 à 60 s, 2 par défaut), pour suivre l'effet d'un réglage en direct. Aucun cycle ne démarre pendant une autre opération. « Arrêter » écrit « Mesure continue arrêtée. » ; une erreur gw arrête la boucle.
- **Fixer comme référence** : mémorise la mesure courante (score de chaque piste et libellé « lecteur, tête, date »), enregistrée dans `GreaseweazleGUI.json`. Les mesures suivantes affichent leur écart à cette référence : (score − score de référence) / score de référence × 100.
- **Réinitialiser** (bouton de l'onglet) : efface le meilleur score, la tendance, la référence, le guide et le tableau.
- **Mode réglage du lecteur (guide)** : accompagne le réglage de la position de la tête, cran par cran.

### Analyse d'une piste

Le module d'analyse (C# compilé au démarrage) traite chaque tour séparément :

1. **Cellule** : médiane des intervalles compris entre 3 et 5 µs, divisée par 2. Cette fenêtre convient à la cellule de 2 µs (AmigaDOS) comme à celle de 1,89 µs (long tracks). Moins de 50 intervalles dans cette fenêtre sur un tour : piste ILLISIBLE.
2. **Classement** de chaque intervalle par son nombre de cellules arrondi : 2, 3 ou 4 cellules MFM ; 5 cellules, marqueur de format (long tracks, syncs spéciaux), toléré ; intervalle d'au moins 20 µs, **trou** ; intervalle à plus de 0,35 cellule d'un nombre entier, ou d'un autre nombre de cellules, **erreur** hors classe. Moins de 50 intervalles de 2 cellules classés : piste ILLISIBLE.
3. **Jitter** : écart-type des intervalles de 2 cellules, en ns.
4. **Asymétrie** : |R3 − 1,5| + |R4 − 2|, où R3 et R4 sont les moyennes des intervalles de 3 et de 4 cellules divisées par celle des intervalles de 2 cellules.

Pour la piste, jitter, R3, R4, erreurs, trous et cellule sont moyennés sur les tours. **Stabilité** = nombre maximal moins nombre minimal de transitions par tour. **Score** = jitter + 2 000 × asymétrie + 5 × erreurs + 50 × trous + stabilité, arrondi.

### États et seuils

| État | Conditions |
|---|---|
| SAIN | erreurs ≤ 3, trous = 0, stabilité ≤ 2 et jitter < seuil SAIN (120 ns en Standard) |
| À SURVEILLER | sinon, erreurs ≤ 20, trous ≤ 1, stabilité ≤ 10 et jitter < seuil À SURVEILLER (250 ns en Standard) |
| CRITIQUE | au moins une valeur au-delà |
| ILLISIBLE | flux inexploitable (voir l'analyse) |
| ABSENTE | contrôle après écriture seulement : piste absente de la relecture |
| NON JUGÉE | contrôle après écriture seulement : piste SAINE d'après ses mesures, relue avec une zone instable que la source peut contenir (voir « Contrôle après écriture », plus bas) |

Les erreurs, les trous, la stabilité et le jitter fixent l'état. Dans cet onglet, une piste à zone instable est en outre au moins À SURVEILLER : une piste SAINE par ses mesures passe À SURVEILLER, une piste CRITIQUE le reste. Au contrôle après écriture, la zone instable est jugée d'après la source écrite (voir « Contrôle après écriture »). L'asymétrie et le score ne changent jamais l'état.

Couleur de chaque case du tableau :

| Colonne | Vert franc | Vert-jaune | Orange | Rouge |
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

Les deux seuils de jitter viennent de la fenêtre « Réglage du jitter » (carte « Régler le jitter » de l'Accueil) :

| Préréglage | SAIN sous | À SURVEILLER sous | Couleurs de la colonne Jitter ns (vert franc / vert-jaune / orange) |
|---|---|---|---|
| « Standard (120 / 250 ns) », par défaut | 120 ns | 250 ns | < 60 / < 120 / < 200 ns |
| « Strict (90 / 180 ns) » | 90 ns | 180 ns | < 45 / < 90 / < 144 ns |
| « Très strict (70 / 140 ns) » | 70 ns | 140 ns | < 35 / < 70 / < 112 ns |

- **Valeurs personnalisées** : seuil SAIN de 30 à 300 ns (par pas de 5), seuil À SURVEILLER de 40 à 600 ns (par pas de 10), au moins 10 ns au-dessus du seuil SAIN, sinon « Enregistrer » est refusé.
- **Couleurs de la colonne Jitter ns** : vert franc sous la moitié du seuil SAIN, vert-jaune sous le seuil SAIN, orange sous la plus grande de ces deux valeurs : 0,8 fois le seuil À SURVEILLER, ou la moyenne des deux seuils ; rouge au-delà. La case orange commence donc toujours au seuil SAIN.
- **Portée** : état des pistes et couleurs de cet onglet, choix des pistes à réécrire par le [contrôle après écriture](Contrôle-après-écriture), contrôle de la copie lors d'une [restauration](Restaurer-une-disquette). Les seuils Standard (120 / 250 ns) restent appliqués, quel que soit le réglage, au garde-fou « plus de la moitié des pistes faibles » du contrôle après écriture, à l'état de la disquette d'origine en restauration et au repérage des pistes déjà critiques d'une image SCP avant son écriture.
- **Prise en compte** : à la prochaine mesure ; le tableau affiché n'est pas recalculé. Le réglage est enregistré dans `GreaseweazleGUI.json`, section `quality` (`jitterOk`, `jitterWatch`), et refusé pendant une opération.

### Asymétrie

**Ce qu'elle mesure.** Sur une disquette MFM, les intervalles entre deux transitions valent 2, 3 ou 4 cellules : l'intervalle de 3 cellules doit donc durer 1,5 fois l'intervalle de 2 cellules, et celui de 4 cellules 2 fois. Pour chaque piste, l'application calcule R3 et R4, les durées moyennes des intervalles de 3 et de 4 cellules divisées par celle des intervalles de 2 cellules, puis l'asymétrie : |R3 − 1,5| + |R4 − 2|. Une piste parfaite donne 0. La case est vert franc sous 0,02, vert-jaune sous 0,05, orange (moyenne) sous 0,10, rouge au-delà. L'asymétrie entre dans le score de la piste (2 000 × asymétrie : 0,05 ajoute 100 points), donc dans les barres et la ligne de qualité.

**Pourquoi elle ne change ni l'état de la piste ni le contrôle après écriture.**

- Elle n'a pas de signe : elle dit que les intervalles s'écartent de leur proportion, pas s'il faudrait plus ou moins de précompensation.
- Elle fait la moyenne de tous les intervalles sans tenir compte de leurs voisins. Or un intervalle est lu plus long ou plus court selon ses voisins. Le résultat dépend donc du contenu de la piste et du lecteur qui la relit, pas seulement de la qualité de l'écriture.
- C'est un effet systématique, pas aléatoire : une réécriture avec le même réglage reproduirait le même biais. Elle userait la disquette sans amélioration attendue. Le jitter, lui, mesure la part aléatoire du signal, qu'une réécriture peut corriger : c'est lui qui décide, avec les erreurs, les trous et la stabilité, de l'état SAIN, À SURVEILLER ou CRITIQUE et des réécritures.
- La calibration de la précompensation mesure déjà la bonne grandeur : le décalage de pic, avec son signe, calculé séparément selon les voisins de chaque intervalle, puis annulé cylindre par cylindre, avec une tolérance de 4 ns. Le détail figure dans la section « Asymétrie et précompensation » de la page [Précompensation et calibration](Précompensation-et-calibration).

**Que faire si elle reste moyenne.** Une piste SAINE dont l'asymétrie est moyenne est normale : rien n'est à corriger. Pour aller plus loin, refaites la calibration en « Test fin : tous les cylindres » sur une disquette sacrifiée (bouton « Calibrer » de l'onglet « Écriture »), ou essayez une autre disquette. Si l'asymétrie reste moyenne sur plusieurs disquettes, c'est la signature du lecteur. Comme le score, elle dépend du contenu : ne la comparez que sur une même disquette.

### Zones instables

Une zone instable est une portion de piste qui se relit différemment à chaque tour. Deux causes la produisent :

- les **bits faibles** d'une protection contre la copie : une zone écrite volontairement de façon ambiguë ;
- un **défaut localisé du support** : rayure, usure, couche magnétique fatiguée.

Sur une disquette inconnue, la mesure ne permet pas de distinguer ces deux causes. C'est pourquoi la ligne orange reste neutre (« protection contre la copie ou défaut du support ») et qu'une piste à zone instable est au moins À SURVEILLER : elle ne se relit pas à l'identique, elle n'est donc pas propre.

- **Détection** : pistes double densité (cellule de 1 700 à 2 300 ns) lues sur au moins deux tours. Le tour de référence est découpé en blocs de 32 intervalles, chacun recherché dans les autres tours ; un bloc est instable s'il manque dans au moins deux autres tours (dans l'autre tour quand seuls deux tours sont lus). Le premier et le dernier bloc sont ignorés. Deux tours de référence sont essayés, le moins instable est retenu.
- **Zone instable** : une suite d'au moins 3 blocs instables consécutifs, l'ensemble des blocs instables ne couvrant pas plus du quart de la piste.
- **État** : une piste à zone instable est au moins À SURVEILLER, par exemple « À SURVEILLER (zone instable) » ; une piste CRITIQUE le reste. Elle compte donc dans le bandeau « SUPPORT À SURVEILLER », qui recommande un dump flux.
- **Affichage** : « (zone instable) » après l'état de la piste ; ligne orange `Zone instable d'un tour à l'autre (protection contre la copie ou défaut du support) : <pistes>` sous la ligne de qualité (en mode guide, elle remplace la recommandation à l'écran, qui reste dans le journal) ; dans le journal, `Mesure : zone instable d'un tour à l'autre sur <n> piste(s) : <pistes>. Bits faibles d'une protection contre la copie probable, ou défaut localisé du support : une copie faite depuis un flux n'en écrit qu'un tour et ne les reproduit pas fidèlement.`
- **Cylindres voisins** : quand au moins trois cylindres consécutifs d'une même face ont une zone instable, la ligne orange se poursuit par `; cylindres voisins <suites> : défaut du support probable`, chaque suite sous la forme `c58-c61 tête 1`, et le journal ajoute `Mesure : pistes instables sur des cylindres voisins d'une même face (<suites>) : défaut du support probable (rayure, usure) plutôt qu'une protection.`

**Le repérage des cylindres voisins est une heuristique.** Une protection à bits faibles tient en général sur une piste isolée ; une rayure ou une usure touche en général des pistes voisines. Trois cylindres consécutifs instables sur une même face orientent donc vers un défaut du support, sans le prouver : une piste isolée peut aussi porter un défaut ponctuel, et rien n'interdit à une protection d'occuper des pistes voisines. Le repérage ne porte que sur les cylindres mesurés, et il exige des numéros qui se suivent : il ne joue qu'en « Complet (0-79) » ou avec une liste libre de cylindres consécutifs. En « Rapide » et en « Standard », les cylindres mesurés sont espacés et aucune suite n'est repérée. Le contrôle après écriture n'utilise pas ce repérage : il juge les zones instables d'après la source écrite.

**Que faire devant une zone instable.**

1. **Relisez.** Nettoyez les têtes si le lecteur n'a pas servi depuis longtemps, puis refaites la mesure avec 5 tours, comme le conseille l'infobulle pour une disquette douteuse, et en « Complet (0-79) », pour que le repérage des cylindres voisins puisse jouer. Une zone qui ne revient pas tenait à cette lecture ; une zone qui revient sur les mêmes pistes est sur la disquette. Un second lecteur, s'il est disponible, permet la même vérification (exemple 2).
2. **Comparez avec une autre disquette.** Mesurez de la même façon un autre exemplaire du même titre, par exemple un autre original du même jeu. Les mêmes pistes instables sur les deux exemplaires désignent la protection ; des pistes différentes, ou aucune, désignent un défaut de votre exemplaire. Pour une copie que vous avez écrite, comparez avec sa source : une image secteur (ADF, IMG, ST...) ne contient aucune zone instable, la zone vient alors de la copie (exemple 4).
3. **Faites un dump flux.** Sauvegardez la disquette en SCP sans attendre, sur plusieurs tours (« Lecture / Dump », voir [Autres onglets](Autres-onglets)) : le flux conserve la zone instable telle qu'elle est lue, qu'il s'agisse d'une protection ou d'un défaut, avant qu'un support fatigué ne se dégrade davantage. C'est le sens du conseil « dump flux recommandé » du bandeau.

**Conséquences pour l'écriture et la copie.**

- **Ce que gw écrit** : d'un flux (SCP ou KryoFlux), gw n'écrit que le premier tour : les bits faibles y sont figés et la protection n'est pas reproduite. D'un IPF, d'un HFE v3 ou d'un EDSK, qui décrivent leurs zones faibles, gw écrit au contraire chaque zone faible comme une zone sans flux, avec une transition toutes les 32 cellules, que le lecteur relit différemment à chaque tour : la protection est reproduite volontairement.
- **Écriture d'une image SCP** : si elle contient des zones instables, l'[écriture](Écriture-lente) demande d'abord une confirmation.
- **Contrôle après écriture** : une zone instable relue sur la copie est jugée d'après la source. Quand la source n'en contient pas, c'est un défaut de la copie, et la piste est réécrite ; quand la zone vient d'une image SCP ou d'un original restauré en flux, la piste n'est ni réécrite ni comptée ; quand la source peut en contenir sans que l'application puisse le vérifier, la piste est NON JUGÉE. Voir « Contrôle après écriture » ci-dessous et [Contrôle après écriture](Contrôle-après-écriture).
- **Restauration** : la [restauration](Restaurer-une-disquette) en copie exacte du flux signale ces pistes et ne les réécrit jamais sur l'original.

### Bandeaux

- **État du support** : SUPPORT CRITIQUE si une seule piste est critique ou illisible, SUPPORT À SURVEILLER si une piste est à surveiller, sinon SUPPORT SAIN. Il repose sur les erreurs, les trous, la stabilité et le jitter, avec les seuils de jitter réglés dans l'Accueil, et sur les zones instables, qui rendent une piste au moins à surveiller. Il ne dépend pas du score.
- **Qualité de lecture** : score moyen des seules pistes lisibles, EXCELLENT sous 100, BON sous 200, MOYEN sous 400, MAUVAIS au-delà. Tendance par rapport à la mesure précédente : « MIEUX (v) » si le score baisse de plus de 2 points, « MOINS BIEN (^) » s'il monte de plus de 2, sinon « stable ». « meilleur » est le meilleur score moyen depuis le dernier « Réinitialiser ». Le score dépend du contenu et ne se compare que sur une même image, par exemple entre deux lecteurs ou deux réglages.
- **Barres** : échelle automatique, la plus grande valeur affichée (mesure, référence ou meilleur) plus 15 %, arrondie à 50, au minimum 100.
- **Zone instable** : ligne orange sous la ligne de qualité, seulement si une piste a une zone instable, complétée des cylindres voisins le cas échéant (voir plus haut). Chaque nouvelle mesure la met à jour : elle disparaît quand aucune piste n'est plus instable. Après un contrôle après écriture, elle détaille l'origine des zones instables (voir ci-dessous).

### Guide

- Comparaison avec la position précédente : AMÉLIORATION si le score descend sous 97 % du précédent, DÉGRADATION s'il dépasse 103 %, sinon « Pas de changement net ».
- OPTIMUM TROUVÉ : la position précédente est la meilleure connue et ses deux voisines sont plus mauvaises de plus de 3 %.
- « (Meilleur connu : position N.) » est ajouté quand le score courant dépasse de plus de 10 % le meilleur.
- La ligne de position affiche « Position N  |  meilleure position : M (score S) », le meilleur score retenu pour chaque position.
- « Repère (position 0) » efface les positions mémorisées ; « MESURER LA DISQUETTE » mesure la position courante sans la changer ; les boutons du guide arrêtent le mode continu.

### Contrôle après écriture

Le [contrôle après écriture](Contrôle-après-écriture) utilise exactement les mêmes critères (même calcul par piste) et affiche son résultat dans cet onglet : état final de chaque piste, complété de « (réécrite xN) » ou « (essais xN) », et de « (zone instable) » le cas échéant, ligne « Contrôle après écriture : score moyen ... sur N piste(s) lisible(s) » et verdict « CONTRÔLE APRÈS ÉCRITURE : ... » dans le grand bandeau.

Il juge en revanche les zones instables d'après la source écrite, et non avec la règle de la mesure :

- sur la copie d'une source qui n'en contient pas (image secteur, HFE v1 ou v2, piste stable d'une image SCP analysée), la zone est un défaut de la copie : la piste est au moins À SURVEILLER et réécrite ;
- quand la source peut en contenir sans que l'application puisse le vérifier (IPF, HFE v3, EDSK, flux non analysés...), une piste SAINE par ailleurs s'affiche « NON JUGÉE (zone instable) », sur fond vert-jaune : elle n'est ni réécrite ni comptée parmi les pistes saines ;
- une piste instable ou déjà critique dans la source (image SCP, restauration en flux) garde son état mesuré, n'est pas réécrite et n'est pas comptée.

La ligne orange, mise à jour par chaque contrôle, réunit alors jusqu'à quatre parties séparées par « | » : `Zone instable sur la copie, défaut probable du support (la source n'en contient pas) : <pistes>`, `Zone instable de la source (protection probable, non reproductible) : <pistes>`, `Zone instable sur une piste déjà critique dans la source : <pistes>` et `Zone instable non jugée (la source peut contenir une protection) : <pistes>`. Le repérage des cylindres voisins n'y figure pas. Détail et exemple : [Contrôle après écriture](Contrôle-après-écriture).

### Limites

L'analyse est conçue pour le MFM double densité : elle cherche les intervalles de deux cellules entre 3 et 5 µs. Une disquette haute densité, GCR ou FM ne donne pas de mesure significative. Voir [Formats et limites](Formats-et-limites).
