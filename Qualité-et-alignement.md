# Qualité et alignement

## En bref

L'onglet « Qualité & alignement » lit une disquette sans rien y écrire et indique dans quel état elle se trouve. Chaque piste mesurée (un anneau de la disquette, sur une face) reçoit un verdict, SAIN, À SURVEILLER ou CRITIQUE, et un grand bandeau coloré résume l'état du support. Utilisez-le avant d'archiver une disquette ancienne, pour trier une collection ou pour comparer deux lecteurs avec la même disquette.

Le même onglet sert aussi à régler l'alignement de la tête d'un lecteur : un guide indique, mesure après mesure, dans quel sens tourner le moteur qui déplace la tête. Il s'agit d'une intervention mécanique, à réserver à un lecteur réellement soupçonné d'être déréglé.

On y accède par la carte « Vérifier une disquette ou un lecteur » de l'onglet « Accueil ». Le [contrôle après écriture](Contrôle-après-écriture) y affiche aussi son résultat. Les termes techniques de cette page sont définis dans le [Glossaire](Glossaire).

## Pas à pas

### Mesurer une disquette

1. Protégez la disquette en écriture : sur une 3,5", ouvrez la fenêtre de protection ; sur une 5,25", couvrez l'encoche. La mesure ne fait que lire, mais c'est une bonne pratique avec un original.
2. Dans le bandeau du haut, choisissez le « Lecteur » : A ou B pour un lecteur branché sur une nappe PC avec twist (bus IBM-PC), 0, 1 ou 2 pour une nappe droite (bus Shugart), le cas typique d'un lecteur Amiga. Laissez « COM » vide (« auto ») : le Greaseweazle est détecté automatiquement.
3. Insérez la disquette et ouvrez l'onglet « Qualité & alignement ».
4. Choisissez la « Mesure » :
   - « Rapide (5 cylindres) » : cylindres 0, 20, 40, 60 et 79, pour un aperçu rapide ;
   - « Standard (0-70 pas 10) » : cylindres 0, 10, 20... jusqu'à 70, le réglage par défaut, pour trier une collection ;
   - « Complet (0-79) » : tous les cylindres, pour un état complet de la disquette.

   Un cylindre est une position de la tête : 0 au bord extérieur, 79 près du centre. L'infobulle annonce un contrôle en 30 s pour « Rapide » et 2 à 3 min pour « Complet ».
5. Laissez « Têtes » sur « 0+1 » pour mesurer les deux faces, et « Tours » sur 3. Un tour est une rotation complète de la disquette ; l'infobulle conseille 5 tours pour une disquette douteuse.
6. Cliquez sur « MESURER LA DISQUETTE ». Le bouton « Arrêter » de la barre inférieure interrompt la mesure.
7. Lisez le grand bandeau coloré (l'état du support), puis la ligne juste en dessous (la qualité de lecture). Le tableau du bas donne le détail piste par piste : l'exemple 1 explique chaque colonne.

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
- **Le grand bandeau** donne l'état du support. Vert : « SUPPORT SAIN ». Orange : `SUPPORT À SURVEILLER  -  <n>/<total> piste(s) marginale(s) : <liste>   ->  dump flux recommandé`. Rouge : `SUPPORT CRITIQUE  -  <n> piste(s) en erreur : <liste>   ->  dump flux immédiat conseillé`, chaque piste étant suivie de son nombre d'erreurs par tour ou de « (illisible) ». « Dump flux » signifie : sauvegarder la disquette en SCP sans attendre, voir « Lecture / Dump » dans [Autres onglets](Autres-onglets). Ce verdict ne dépend pas du contenu : il se compare d'une disquette à l'autre.
- **La ligne en dessous** donne la qualité de lecture : `Qualité de lecture : score <s> - BON   |   meilleur <s>`. Le niveau va de EXCELLENT à BON, MOYEN et MAUVAIS ; plus le score est bas, meilleure est la lecture. Dès la deuxième mesure, une tendance s'ajoute : « MIEUX (v) », « MOINS BIEN (^) » ou « stable ». Ce score dépend du contenu de la disquette : ne comparez deux scores que sur la même disquette.
- **Les barres** : une barre par piste mesurée, étiquetée `c0.0`, `c0.1`... quand les deux têtes sont lues. Une barre courte correspond à un bon score ; sa couleur suit le niveau du score. Un trait noir marque la référence, un trait bleu le meilleur score obtenu depuis le dernier « Réinitialiser ».
- **Le tableau**, une ligne par piste, les cases de mesure colorées de vert (excellent) à rouge (mauvais) :

| Colonne | En clair |
|---|---|
| Piste | `cylindre.tête` : `40.1` = cylindre 40, tête 1 |
| État | verdict de la piste : SAIN, À SURVEILLER, CRITIQUE ou ILLISIBLE (signal inexploitable) |
| Erreurs | intervalles entre deux transitions qui ne correspondent à aucune durée valide, en moyenne par tour. 0 attendu |
| Trous | absences de signal d'au moins 20 µs, en moyenne par tour : la couche magnétique ne répond plus à cet endroit. 0 attendu |
| Stab | stabilité : écart du nombre de transitions entre le tour le plus chargé et le moins chargé. Une piste saine se relit presque à l'identique d'un tour à l'autre |
| Jitter ns | dispersion des intervalles courts, en nanosecondes : plus la valeur est basse, plus le signal est net |
| Score | note de lecture de la piste, plus basse = meilleure |
| vs réf | écart du score à la référence, en % ; négatif = mieux que la référence ; « - » sans référence |
| Asym. | écart des intervalles moyens et longs à leur proportion théorique (1,5 et 2 fois l'intervalle court) |
| Cell ns | durée d'une cellule, l'unité de temps de l'enregistrement : proche de 2 000 ns (2 µs) sur une disquette double densité standard, 1 890 ns sur une piste longue (long track) |

### Exemple 2 : comparer deux lecteurs avec la même disquette

1. Disquette pressée dans le lecteur A, mesure « Standard », clic sur « MESURER LA DISQUETTE ».
2. Clic sur « Fixer comme référence ». Sous les boutons, « Aucune référence » devient par exemple « Référence : lecteur A, tête 0+1, 15/10 14:05 (16 piste(s)) », et le journal écrit « Mesure : référence fixée (lecteur A, tête 0+1, 15/10 14:05). ». La référence est enregistrée dans la configuration : elle est conservée au prochain lancement.
3. Insérez la même disquette dans l'autre lecteur, choisissez-le dans le bandeau (B, par exemple) et cliquez sur « MESURER LA DISQUETTE ».
4. Lisez la colonne « vs réf » : `-15 %` sur une piste signifie que le second lecteur la lit 15 % mieux que le premier, `+40 %` qu'il la lit moins bien. La ligne de qualité ajoute `référence <score>` à côté du score courant. La disquette étant la même, l'écart vient du lecteur.

Le bouton « Réinitialiser » de l'onglet, à droite de « Fixer comme référence », efface la référence, le meilleur score, la tendance et le guide. À ne pas confondre avec « Réinitialiser » de la barre inférieure, qui rétablit tous les paramètres de l'application à leurs valeurs par défaut.

### Exemple 3 : une séance de réglage avec le guide

Les messages ci-dessous sont ceux de l'application ; les scores, propres à chaque disquette, sont notés `<s0>`, `<s1>`...

1. Moteur sur son repère, clic sur « Repère (position 0) » :
   `Position 0 mesurée (score <s0>). Tourne le stepper d'UN PETIT cran dans un sens, puis clique le bouton correspondant.`
   Le stepper est le moteur pas à pas.
2. Un cran dans le sens « + », clic sur « J'ai tourné +1 cran ». Le score a baissé de plus de 3 % :
   `AMÉLIORATION (<s0> -> <s1>) : CONTINUE dans le sens '+', encore un cran, puis mesure.`
3. Encore un cran « + », clic sur « J'ai tourné +1 cran ». Le score remonte de plus de 3 %, et la position 1 est meilleure que ses deux voisines :
   `OPTIMUM TROUVÉ à la position 1 (score <s1>) : RECULE d'un cran (sens '-'), resserre les vis, re-mesure pour contrôle.`
4. Un cran en arrière, clic sur « J'ai tourné -1 cran » pour que le guide suive le mouvement. La ligne de position affiche « Position 1  |  meilleure position : 1 (score ...) ». La recommandation compare seulement avec la position précédente et peut proposer de continuer : fiez-vous à la ligne de position. Le moteur est sur la meilleure position : resserrez les vis.
5. Clic sur « MESURER LA DISQUETTE » : « Position 1 re-mesurée. Meilleure position connue : 1. » Le réglage n'a pas bougé au serrage. Si la position affichée n'est pas la meilleure, le guide indique de combien de crans revenir, et dans quel sens.

## En cas de problème

- **« Le module d'analyse SCP n'a pas pu être compilé (Add-Type). »** La mesure a besoin de ce module, compilé au démarrage de l'application : voir [Installation](Installation) et [Dépannage](Dépannage).
- **« Indique au moins un cylindre valide (0-83). »** Le champ « Cylindres » est vide ou ne contient aucun nombre de 0 à 83.
- **Toutes les pistes sont ILLISIBLE.** Aucune disquette dans le lecteur, mauvais lecteur choisi dans le bandeau, têtes sales, ou disquette d'un type que la mesure ne sait pas analyser : haute densité, ou codage autre que le MFM double densité (Commodore 64, Apple II...).
- **« Séquence interrompue : gw a retourné une erreur. » dans le journal (« Mesure interrompue (erreur gw) » sous le bandeau en mode continu).** gw a renvoyé une erreur : lisez les lignes du journal juste au-dessus (Greaseweazle non détecté, lecteur absent...).
- **Les scores varient fortement d'une disquette à l'autre.** Ce comportement est normal : le score dépend du contenu. Pour l'état d'une disquette, fiez-vous au bandeau SAIN / À SURVEILLER / CRITIQUE ; le score sert à comparer des lecteurs ou des réglages sur la même disquette.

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
| SAIN | erreurs ≤ 3, trous = 0, stabilité ≤ 2 et jitter < 120 ns |
| À SURVEILLER | sinon, erreurs ≤ 20, trous ≤ 1, stabilité ≤ 10 et jitter < 250 ns |
| CRITIQUE | au moins une valeur au-delà |
| ILLISIBLE | flux inexploitable (voir l'analyse) |
| ABSENTE | contrôle après écriture seulement : piste absente de la relecture |

Couleur de chaque case du tableau :

| Colonne | Vert franc | Vert-jaune | Orange | Rouge |
|---|---|---|---|---|
| Erreurs | 0 | ≤ 3 | ≤ 20 | > 20 |
| Trous | 0 | - | ≤ 1 | > 1 |
| Stab | ≤ 2 | ≤ 5 | ≤ 10 | > 10 |
| Jitter ns | < 60 | < 120 | < 200 | ≥ 200 |
| Score | < 100 | < 200 | < 400 | ≥ 400 |
| vs réf (%) | ≤ 10 | ≤ 30 | ≤ 100 | > 100 |
| Asym. | < 0,02 | < 0,05 | < 0,10 | ≥ 0,10 |

La colonne État est verte (SAIN), orange (À SURVEILLER) ou rouge (CRITIQUE, ILLISIBLE, ABSENTE). La colonne Cell ns n'est pas colorée.

### Bandeaux

- **État du support** : SUPPORT CRITIQUE si une seule piste est critique ou illisible, SUPPORT À SURVEILLER si une piste est à surveiller, sinon SUPPORT SAIN. Il ne repose que sur les erreurs, les trous, la stabilité et le jitter : il est indépendant du contenu.
- **Qualité de lecture** : score moyen des seules pistes lisibles, EXCELLENT sous 100, BON sous 200, MOYEN sous 400, MAUVAIS au-delà. Tendance par rapport à la mesure précédente : « MIEUX (v) » si le score baisse de plus de 2 points, « MOINS BIEN (^) » s'il monte de plus de 2, sinon « stable ». « meilleur » est le meilleur score moyen depuis le dernier « Réinitialiser ». Le score dépend du contenu et ne se compare que sur une même image, par exemple entre deux lecteurs ou deux réglages.
- **Barres** : échelle automatique, la plus grande valeur affichée (mesure, référence ou meilleur) plus 15 %, arrondie à 50, au minimum 100.

### Guide

- Comparaison avec la position précédente : AMÉLIORATION si le score descend sous 97 % du précédent, DÉGRADATION s'il dépasse 103 %, sinon « Pas de changement net ».
- OPTIMUM TROUVÉ : la position précédente est la meilleure connue et ses deux voisines sont plus mauvaises de plus de 3 %.
- « (Meilleur connu : position N.) » est ajouté quand le score courant dépasse de plus de 10 % le meilleur.
- La ligne de position affiche « Position N  |  meilleure position : M (score S) », le meilleur score retenu pour chaque position.
- « Repère (position 0) » efface les positions mémorisées ; « MESURER LA DISQUETTE » mesure la position courante sans la changer ; les boutons du guide arrêtent le mode continu.

### Contrôle après écriture

Le [contrôle après écriture](Contrôle-après-écriture) utilise exactement les mêmes critères (même calcul par piste) et affiche son résultat dans cet onglet : état final de chaque piste, complété de « (réécrite xN) » ou « (essais xN) », ligne « Contrôle après écriture : score moyen ... sur N piste(s) lisible(s) » et verdict « CONTRÔLE APRÈS ÉCRITURE : ... » dans le grand bandeau.

### Limites

L'analyse est conçue pour le MFM double densité : elle cherche les intervalles de deux cellules entre 3 et 5 µs. Une disquette haute densité, GCR ou FM ne donne pas de mesure significative. Voir [Formats et limites](Formats-et-limites).
