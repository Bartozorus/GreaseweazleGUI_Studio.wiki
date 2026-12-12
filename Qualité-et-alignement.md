# Qualité et alignement

L'onglet « Qualité & alignement » lit une disquette sans rien y écrire et donne l'état de chaque piste : SAIN, À SURVEILLER ou CRITIQUE. Servez-vous-en avant d'archiver une disquette ancienne, pour trier une collection ou pour comparer deux lecteurs.

Le même onglet guide le réglage de l'alignement de la tête d'un lecteur, une intervention mécanique à réserver à un lecteur réellement déréglé. Il affiche aussi le résultat du [contrôle après écriture](Contrôle-après-écriture). Depuis la 12.12, il s'ouvre par la rubrique « Disquettes » du rail, carte « Vérifier », par la carte « Vérifier une disquette ou un lecteur » de l'Accueil, ou par « Détail par piste » à la fin d'une écriture de la page « Écrire ». Sa bande de titre porte le lien « ‹ Disquettes ».

Depuis la 12.14, le lien « Assistant d'alignement… », en haut à droite de l'onglet, ouvre l'assistant qui aide à régler le capteur de piste 0 d'un lecteur démonté, puis à contrôler ses têtes : voir [Assistant d'alignement](#assistant-dalignement).

## Avant de commencer

- Une disquette [MFM](Glossaire) double densité (Amiga, Atari ST, PC 720 Ko). Une disquette haute densité, GCR ou FM ne donne pas de mesure significative : voir [Formats et limites](Formats-et-limites).
- Un original protégé en écriture (fenêtre ouverte sur une 3,5", encoche couverte sur une 5,25") : la mesure ne fait que lire, mais c'est une bonne pratique.
- Pour comparer des lecteurs ou régler un alignement : une [disquette pressée](Glossaire) en bon état, original du commerce dupliqué en usine.
- Le module d'analyse de flux, compilé au démarrage : voir [Installation](Installation).

## Pas à pas

### Mesurer une disquette

1. Dans la page « Lecteurs », que le bouton « Changer » du bandeau ouvre, choisissez dans « Lecteur qui écrit les disquettes : » A ou B pour une nappe PC avec twist, 0 à 3 pour une nappe droite, le cas typique d'un lecteur Amiga, ou le nom d'un lecteur enregistré (voir [Premiers pas](Premiers-pas)). L'application ne reconnaît pas le lecteur branché : le résultat porte le nom du lecteur choisi. Laissez vide « Port COM : », dans la même page : le Greaseweazle est détecté automatiquement.
2. Insérez la disquette, puis, dans le rail, cliquez sur « Disquettes » et sur la carte « Vérifier » : l'onglet « Qualité & alignement » s'ouvre.
3. Dans la liste « Mesure : », choisissez :
   - « Rapide (5 cylindres) » : cylindres 0, 20, 40, 60 et 79, pour un aperçu (30 s selon l'infobulle) ;
   - « Standard (0-70 pas 10) » : le réglage par défaut, pour trier une collection ;
   - « Complet (0-79) » : tous les cylindres, pour un état complet (2 à 3 min).

   Un cylindre est une position de la tête : 0 au bord extérieur, 79 près du centre. Le choix de la liste se règle aussi dans la page « Paramètres », thème « Contrôle et qualité », ligne « Pistes mesurées ».
4. Laissez « Têtes : » sur « 0+1 » pour mesurer les deux faces (« 0 » ou « 1 » pour une seule), et « Tours : » sur 3 (1 à 10). Ne descendez pas sous 3 tours : avec moins, l'index de certains lecteurs peut fausser la stabilité (voir [Analyse d'une piste](#analyse-dune-piste)). Pour une disquette douteuse, l'infobulle conseille 5 tours.
5. Cliquez sur « MESURER LA DISQUETTE ». Le bouton « Arrêter » de la barre inférieure interrompt la mesure. Une mesure limitée au seul cylindre 0 est acceptée.
6. Lisez la carte de résultat : la qualité de lecture à gauche, celle de la pire piste lisible depuis la 12.12, l'état du support à droite (voir [À l'écran](#à-lécran)). Le tableau détaille ensuite chaque piste.
7. Pour garder les résultats, cliquez sur « Exporter le tableau », à droite de la ligne « Référence » : le tableau des pistes est enregistré en CSV ou en texte tabulé, précédé de l'en-tête du résultat. Un clic droit sur le tableau ou Ctrl+C le copie dans le presse-papiers (voir [Exporter le tableau](#exporter-le-tableau)).

### Mesurer pour le lecteur cible

Depuis la 12.12, quand le lecteur choisi a un lecteur cible (« Lu par : … » dans la pastille du bandeau ; « La disquette sera lue par : » de la page « Écrire », ou « Les disquettes seront lues par : » de la page « Lecteurs »), la case « Juger pour le lecteur cible » apparaît sur la ligne de la référence, cochée par défaut. La mesure juge alors la disquette pour une lecture par le lecteur cible, comme le contrôle après écriture :

- l'asymétrie relue est comparée à celle qu'une écriture lente de l'application pour le lecteur cible montrerait au lecteur qui mesure : colonnes « Attendue » et « Écart », ligne sous le score (voir [Asymétrie attendue d'une écriture pour un lecteur cible](#asymétrie-attendue-dune-écriture-pour-un-lecteur-cible)) ;
- les pistes saines où ce lecteur compte des erreurs sont signalées, et la disquette est alors dite « déconseillée pour le lecteur cible », comme après l'écriture ; la carte l'ajoute à l'état du support.

Décochez « Juger pour le lecteur cible » pour juger la disquette pour le lecteur qui mesure. La case vaut à partir de la prochaine mesure, et son infobulle nomme les deux lecteurs. Depuis la 12.14, elle est masquée tant que la case « Mode réglage du lecteur (guide) » est cochée : une mesure en mode guide n'est jamais jugée pour le lecteur cible. Elle réapparaît dans le même état quand vous quittez le guide. Le même réglage se trouve dans la page « Paramètres », thème « Contrôle et qualité », ligne « Juger les mesures pour le lecteur cible ».

**Ce que ce jugement ne dit pas.** Le test ne connaît pas le facteur de la disquette mesurée : l'attendu est celui d'une écriture sans mesure, avec le facteur mémorisé pour la marque choisie dans la page « Écrire », ou 1 si cette marque n'a jamais été mesurée. Une asymétrie éloignée de l'attendu rend la disquette déconseillée ; une asymétrie conforme ne prédit pas la lecture par le lecteur cible. Le score change avec ce jugement : comparez des mesures faites avec la case dans le même état.

### Régler le jitter

Le [jitter](Glossaire) est la dispersion des intervalles courts du signal : plus il est faible, plus la piste est nette. Sous le premier seuil, la piste peut être SAINE ; sous le second, elle est au plus À SURVEILLER ; au-delà, elle est CRITIQUE.

1. Dans l'Accueil, cliquez sur la carte « Régler le jitter ». Les deux seuils se règlent aussi dans la page « Paramètres », thème « Contrôle et qualité » : « Jitter maximal d'une piste saine, en ns » et « Jitter maximal d'une piste à surveiller, en ns ».
2. Dans la fenêtre « Réglage du jitter », choisissez un « Préréglage : » : « Standard (120 / 250 ns) », le réglage d'origine, « Strict (90 / 180 ns) » ou « Très strict (70 / 140 ns) ». Vous pouvez aussi saisir vos valeurs dans « SAIN si le jitter est inférieur à : » et « À SURVEILLER s'il est inférieur à : » ; le préréglage affiche alors « Personnalisé ».
3. Cliquez sur « Enregistrer ». « Valeurs par défaut » revient au préréglage Standard. Le journal confirme, par exemple : `Réglage du jitter : SAIN sous 90 ns, À SURVEILLER sous 180 ns, CRITIQUE au-delà (prochaines mesures).`

![La fenêtre Réglage du jitter](images/reglage-jitter.png)

*La fenêtre « Réglage du jitter », ouverte par la carte « Régler le jitter » de l'Accueil.*

Ces seuils valent pour cet onglet, pour le [contrôle après écriture](Contrôle-après-écriture) et pour le contrôle de la copie lors d'une [restauration](Restaurer-une-disquette). Quand ils changent, le résultat affiché est marqué « PÉRIMÉ » (« Seuils de jitter modifiés : relancez la mesure ») : il ne peut pas être recalculé sans nouvelle mesure. Un réglage plus strict fait réécrire davantage de pistes, donc écrire davantage sur la disquette. Sauf raison précise, gardez « Standard (120 / 250 ns) ». Quelques jugements gardent toujours les seuils Standard : voir [Seuils de jitter](#seuils-de-jitter).

### Régler l'alignement d'un lecteur (guide)

> **Attention avant d'ouvrir un lecteur.**
>
> - Ne réglez un lecteur que s'il lit mal des disquettes que d'autres lisent bien, ou si ses disquettes ne se relisent pas ailleurs. Un lecteur qui lit mal est le plus souvent sale : nettoyez d'abord ses têtes avec une disquette de nettoyage (Disquettes > Nettoyer, voir [Nettoyer les têtes](Nettoyer-les-têtes)).
> - Le réglage se fait lecteur ouvert, sous tension, disquette en rotation. Ne touchez ni l'électronique ni les têtes ; tenez les outils métalliques à l'écart.
> - Avant de desserrer quoi que ce soit, tracez un repère fin à cheval sur le moteur pas à pas et son support : c'est votre position 0, et le seul moyen de revenir en arrière.
> - Réglez avec une disquette pressée, jamais avec une disquette écrite par un lecteur : vous aligneriez le vôtre sur les défauts de l'autre.
> - Les disquettes écrites par votre lecteur avant le réglage peuvent se relire moins bien après.
> - L'ouverture d'un lecteur se fait à vos risques. En cas de doute, contentez-vous de mesurer et de comparer avec un autre lecteur.

1. Choisissez le lecteur et insérez la disquette pressée. Choisissez la mesure « Standard (0-70 pas 10) » ou « Complet (0-79) », et les têtes « 0+1 ».
2. Cochez « Mode réglage du lecteur (guide) » : les boutons « Repère (position 0) », « J'ai tourné +1 cran » et « J'ai tourné -1 cran » apparaissent, avec une ligne de position. Le champ « Pause (s) : », qui apparaît sur la ligne de la référence, juste avant « Exporter le tableau », règle la pause du mode continu, en secondes. La case « Juger pour le lecteur cible », qui occupe cette ligne hors du guide, est alors masquée.
3. Le moteur étant sur son repère, cliquez sur « Repère (position 0) » : l'application mesure la position de départ et remet le guide à zéro.
4. Desserrez légèrement les vis du moteur pas à pas. Tournez-le d'un petit cran dans un sens, que vous appellerez « + », puis cliquez sur « J'ai tourné +1 cran ». La mesure démarre.
5. Suivez la recommandation affichée sous la carte de résultat (le journal la reprend après « Guide alignement : ») :
   - « AMÉLIORATION » : continuez dans le même sens, d'un cran ;
   - « DÉGRADATION » : revenez d'un cran, puis essayez l'autre sens ;
   - « Pas de changement net » : le cran était trop petit, tournez encore d'un cran ;
   - « OPTIMUM TROUVÉ » : revenez d'un cran sur la meilleure position, cliquez sur le bouton de ce sens, puis resserrez les vis.

   La recommandation ne compare qu'avec la position précédente : après ce retour, elle peut proposer de continuer. Fiez-vous alors à la ligne de position, par exemple « Position 1  |  meilleure : 1 (score …) ».
6. **Chaque fois que vous tournez le moteur, cliquez sur le bouton du sens dans lequel vous l'avez tourné** : c'est ainsi que le guide connaît la position courante.
7. Vis resserrées, cliquez sur « MESURER LA DISQUETTE », qui mesure sans changer de position, pour vérifier que rien n'a bougé au serrage. Le guide répond par exemple « Position 1 re-mesurée. Meilleure position connue : 1. ». Le score de la carte de résultat doit rester proche du meilleur. Si la position courante n'est pas la meilleure, le guide indique de combien de crans revenir, et dans quel sens.

Pour suivre le score pendant que vous tournez le moteur, cochez « Continu » avant de cliquer sur « MESURER LA DISQUETTE » : la mesure se relance après la pause, et la carte affiche « MESURE CONTINUE · PASSE n ». « Arrêter », actif pendant une mesure comme pendant la pause entre deux passes, coupe la boucle, comme un clic sur un bouton du guide. Pendant une mesure continue, « Réinitialiser » de la barre du bas est inactif, et les actions qui utilisent le lecteur (calibration, restauration, comparaison, détection des lecteurs…) sont refusées.

### Assistant d'alignement

Depuis la 12.14, la page « Assistant d'alignement », dans la rubrique « Lecteurs », aide à remettre en état un lecteur démonté, par exemple après le déplacement du circuit de son capteur de piste 0. Elle s'ouvre par le lien « Assistant d'alignement… » de cet onglet ou par le bouton « Assistant d'alignement… » de la page « Lecteurs ». Sur cette page, F1 et le bouton « Aide » ouvrent la page Qualité et alignement ; l'assistant y est décrit dans cette section, et en détail dans la page [Assistant d'alignement](Assistant-d'alignement).

- **Le lecteur réglé** est le lecteur branché au Greaseweazle, celui de toute l'application : « Lecteur réglé : … » le rappelle en haut de la page. Pour en régler un autre, branchez-le et choisissez-le dans la page « Lecteurs ».
- **La disquette de référence** est une disquette au format standard (AmigaDOS ou PC) écrite par un lecteur bien réglé : une disquette du commerce, ou une disquette écrite par votre autre lecteur. L'assistant ne fait que lire : elle n'est pas modifiée.

Trois boutons, en haut de la page, choisissent l'étape :

1. **« 1. Capteur de piste 0 »**. « Contrôler le capteur » éloigne la tête de la piste 0, remet le Greaseweazle dans l'état de la mise sous tension (`gw reset`) pour qu'il cherche de nouveau le capteur, puis lit les cylindres 0 à 3 et compare le cylindre inscrit dans les en-têtes de secteurs au cylindre demandé. Un bandeau lisible de loin donne le verdict, par exemple « Capteur correct : retour au cylindre 0 », « Capteur décalé de 1 cylindre(s) : tête trop près du centre » ou « Capteur de piste 0 introuvable », et le conseil dit dans quel sens déplacer le capteur. Cochez « En continu » pour relancer le contrôle après la pause (« Pause (s) : », de 0 à 30 s) pendant que vous déplacez le capteur ; « Arrêter » finit la boucle. « Tester la répétabilité (10 retours) » ramène ensuite dix fois la tête au capteur, depuis les cylindres 2, 5, 10, 20, 40, 79, 1, 3, 60 et 30 : elle doit revenir chaque fois au cylindre 0.
2. **« 2. Alignement des têtes »**. Si seul le circuit du capteur a été déplacé, le moteur pas à pas n'a pas bougé : l'alignement des têtes n'a pas à être retouché. Sinon, « Ouvrir le guide de réglage » affiche cet onglet avec la case « Mode réglage du lecteur (guide) » cochée (voir [Régler l'alignement d'un lecteur (guide)](#régler-lalignement-dun-lecteur-guide)).
3. **« 3. Contrôle final »**. « Lancer le contrôle final » ramène la tête au capteur, puis lit les cylindres 0, 1, 2, 39, 40, 41, 78 et 79 avec les deux têtes, et compare le cylindre et la tête lus à ceux demandés. Le verdict porte sur l'ensemble, par exemple « Capteur correct, têtes 0 et 1 lues sur les bons cylindres ». La colonne « Jitter ns » du tableau est indicative (double densité seulement) : elle dépend aussi de la disquette.

**Capteur introuvable.** gw répond de la même façon quand aucun lecteur n'est relié et alimenté : le conseil fait d'abord vérifier que la tête se déplace. Pendant cette recherche, la tête peut buter en fin de course : le claquement est attendu.

**Ce que l'assistant ne voit pas.** Il constate sur quel cylindre la tête s'arrête, pas la marge du capteur à l'intérieur d'un pas. Pour le centrer, suivez la « Méthode pour centrer le capteur » de la page : « En continu » coché, déplacez très légèrement le capteur dans un sens jusqu'à ce que le résultat change, repérez la position, revenez dans l'autre sens jusqu'au changement opposé, repérez-la aussi, fixez le capteur au milieu des deux repères, puis testez la répétabilité. Sans disquette d'alignement analogique ni oscilloscope, l'application ne mesure pas non plus l'alignement radial des têtes.

Le détail de chaque verdict est dans la page [Assistant d'alignement](Assistant-d'alignement).

## Ce que vous verrez

### Le journal

Exemple : disquette Amiga saine, lecteur A, mesure « Standard (0-70 pas 10) », têtes « 0+1 », 3 tours. La sortie de gw est résumée par « … ».

```
>>> gw read --drive=A --revs=3 --tracks=c=0,10,20,30,40,50,60,70:h=0-1 "C:\…\AppData\Local\Temp\GreaseweazleGUI\align.scp"
…
<<< Terminé (code retour : 0, … s, … ligne(s) reçues)
Mesure : SUPPORT SAIN  -  16/16 pistes propres (erreurs, trous, stabilité, jitter dans les normes)
Mesure : … intervalle(s) hors classe du raccord d'écriture, dans la zone de ± 1 ms autour de l'index (jusqu'à … ms), non compté(s), sur … piste(s).
Mesure : score … (BON), pire piste … ; … piste(s) au niveau BON sur 16 ; score moyen …
```

Depuis la 12.12, la dernière ligne donne d'abord le score et le niveau de la pire piste lisible, puis cette piste, le nombre de pistes de son niveau (« toutes les pistes au niveau … » quand elles le sont toutes) et le score moyen, suivi de la tendance quand il y a une mesure précédente.

La commande lit en [flux](Glossaire) les cylindres choisis (`c=`) sur les deux têtes (`h=0-1`), avec le nombre de tours demandé (`--revs=3`). gw ne décode pas les secteurs : l'application analyse elle-même le signal. Le fichier `align.scp` est remplacé à chaque mesure. Dans le journal, chaque niveau a sa couleur : SUPPORT SAIN, EXCELLENT et BON en vert, À SURVEILLER et MOYEN en orange, CRITIQUE et MAUVAIS en rouge.

La deuxième ligne « Mesure : » compte les intervalles laissés près de l'index par le [raccord d'écriture](Glossaire#raccord-décriture) de la disquette. Ils ne disent rien de son état : l'application ne les compte pas comme erreurs. Cette ligne n'apparaît que si la mesure en a trouvé et, en mesure continue, à la première passe seulement. Depuis la 12.10, une ligne `Mesure : … intervalle(s) hors classe reproductibles d'un tour à l'autre à la même position, sur … piste(s), non compté(s) : raccord d'écriture d'une longue piste ou protection ; un petit défaut fixe du support (jusqu'à 6 intervalles par tour) y passerait aussi.` peut la suivre, aux mêmes conditions : ces intervalles reviennent à la même position dans tous les tours lus, et ne sont pas comptés non plus, jusqu'à 6 par tour. Une piste qui en a davantage est jugée sur toutes ses erreurs, et une autre ligne la cite : `Mesure : … piste(s) avec plus de 6 intervalles hors classe reproductibles par tour, tous comptés comme erreurs (au-delà d'un raccord d'écriture ou d'une protection : défaut du support ou écriture à revoir) : ….` (voir [Analyse d'une piste](#analyse-dune-piste)).

### À l'écran

![L'onglet Qualité & alignement après une mesure : carte de résultat, bouton « Exporter le tableau » et tableau des pistes](images/qualite-carte.png)

*L'onglet « Qualité & alignement » après une mesure : à gauche de la carte, le score et le niveau de la pire piste lisible ; à droite, l'état du support ; dessous, le tableau des pistes (lecteur et mesure fictifs).*

- **La carte de résultat**, sous les réglages, résume la mesure :
  - à gauche, une icône de 48 px (la disquette du logo, avec des barres de signal : 4 barres pleines pour EXCELLENT, 1 pour MAUVAIS), le **score** en grand, la légende « pire piste · plus bas = mieux », puis le **niveau** : EXCELLENT, BON, MOYEN ou MAUVAIS. Depuis la 12.12, le score, le niveau et la couleur sont ceux de la piste lisible la plus mauvaise : une seule piste faible suffit à rendre une disquette douteuse, et une moyenne « BON » pouvait cacher des pistes de niveau MOYEN. Plus le score est bas, meilleure est la lecture ; il dépend du contenu et ne se compare que sur la même disquette ;
  - sur la ligne suivante, la **piste en cause**, par exemple « piste 79.1 », suivie de « (zone instable) » si sa zone l'est, le nombre de pistes de son niveau, par exemple « 2 piste(s) au niveau MOYEN sur 16 », puis le **score moyen**, « score moyen … », qui sert aux comparaisons, et la **tendance** : « Mieux que la mesure précédente (…) », « Moins bien que la mesure précédente (…) » ou « Stable », puis « meilleure moyenne … » et, avec une référence fixée, « (réf. …) » après le score moyen. La tendance, la meilleure moyenne et la référence comparent des scores moyens ;
  - à droite, l'**état du support** avec son icône : ✓ SUPPORT SAIN, ! SUPPORT À SURVEILLER, ✗ SUPPORT CRITIQUE, puis son détail : « 16/16 pistes propres », depuis la 12.14 « aucune piste jugée » quand aucune piste n'a pu être jugée hors des pistes protégées contre la copie (au lieu de « 0/0 pistes propres »), ou les pistes en cause, complété par « , disquette déconseillée pour le lecteur cible » pour une mesure [jugée pour le lecteur cible](#mesurer-pour-le-lecteur-cible), et, depuis la 12.13, par « , 1 piste(s) protégée(s) (IPF) non jugée(s) » (voir [Relire une disquette écrite pour un lecteur cible](#relire-une-disquette-écrite-pour-un-lecteur-cible)). Depuis la 12.14, des pistes sans signal s'y ajoutent : « , 1 piste(s) sans signal non jugée(s) », ou « , 6 piste(s) sans signal : lecture à confirmer » quand elles sont trop nombreuses pour une simple fin de disquette non formatée, quel que soit l'état du support, critique ou à surveiller compris (voir [Pistes sans signal](#pistes-sans-signal)). Viennent ensuite le lecteur, les têtes, les tours et l'heure de la mesure. Ce verdict ne dépend pas du contenu : il se compare d'une disquette à l'autre. Une piste à zone instable compte parmi les pistes marginales, même sur un original protégé en bon état.

  Un badge ! ou ✗ sur l'icône du score signale un support à surveiller ou critique, ou des pistes illisibles. L'infobulle de la carte donne les textes complets et les définitions. Après un résultat À SURVEILLER ou CRITIQUE, faites un dump flux, une sauvegarde en SCP, par Disquettes > Sauvegarder : voir [Lecture / Dump](Autres-onglets#lecture--dump).
- **Les états de la carte** :

  | La carte affiche | Signification |
  |---|---|
  | « Aucune mesure » | Rien n'a encore été mesuré : « Insérez une disquette, puis cliquez sur « MESURER LA DISQUETTE ». ». |
  | « Mesure en cours » | Première mesure en cours, avec ce qui est lu : « Lecture de 8 cylindre(s), tête(s) 0+1, 3 tour(s) (lecteur A) ». |
  | Résultat en gris et pastille « MESURE EN COURS » | Une nouvelle mesure est en cours : le résultat précédent reste affiché en gris jusqu'à la fin. En mesure continue, la pastille devient « MESURE CONTINUE · PASSE n ». |
  | Pastille « CONTRÔLE EN COURS » | Un [contrôle après écriture](Contrôle-après-écriture) est en cours : lancé de l'onglet « Écriture », l'onglet s'est affiché de lui-même au début de la relecture, la carte affiche son étape et le tableau se remplit au fur et à mesure. Depuis la 12.12, l'onglet reste à l'écran avec le résultat à la fin ; seul un arrêt du contrôle ramène à l'onglet d'avant. |
  | Résultat en couleurs | Le résultat de la dernière mesure ou du dernier contrôle, à jour. |
  | Résultat en gris et pastille « PÉRIMÉ » | Le résultat affiché n'est plus celui de la disquette, avec la raison : mesure interrompue par « Arrêter », erreur de gw, fichier de lecture absent, seuils de jitter modifiés, disquette écrite ou effacée depuis, contrôle interrompu. Relancez la mesure. |
  | « COPIE À VÉRIFIER » ou « COPIE À REFAIRE » | Contrôle après écriture à vérifier ou à refaire sans piste faible, par exemple une disquette déconseillée pour le lecteur cible. |
  | « Aucune piste analysable » | La mesure n'a trouvé aucune piste lisible : « Vérifiez la disquette, le lecteur et le format ». |
  | « AUCUNE PISTE FORMATÉE » | Depuis la 12.14 : toutes les pistes lues sont sans signal, avec le détail « aucune piste formatée reconnue ». Disquette vierge ou effacée, ou lecture en défaut : voir [Pistes sans signal](#pistes-sans-signal). |

- **Les pistes illisibles** ne comptent ni dans le score affiché, celui de la pire piste lisible, ni dans le score moyen. La carte le signale par le badge ✗ et par « sur n piste(s) lisible(s), m illisible(s) non comptée(s) », ou au moins « m piste(s) illisible(s) non comptée(s) » quand la place manque. Les pistes « SANS SIGNAL » ne comptent pas non plus (voir [Pistes sans signal](#pistes-sans-signal)).
- **Une ligne orange**, seulement si une piste a une zone qui change d'un tour à l'autre : `Zone instable d'un tour à l'autre (protection contre la copie ou défaut du support) : …`. Elle ne tranche pas entre les deux causes : voir [Zones instables](#zones-instables).
- **Le tableau**, une ligne par piste, aux cases colorées du vert (excellent) au rouge (mauvais, en texte blanc). Une icône d'état précède l'état (✓ SAIN, ! À SURVEILLER, ✗ CRITIQUE ou ILLISIBLE, ? NON JUGÉE ou SANS SIGNAL), et une icône de barres précède le score. Son infobulle rappelle les seuils en vigueur et ce que comptent les erreurs et la stabilité.

Tant que le résultat affiché n'est pas le résultat courant (mesure en cours ou résultat périmé), la carte, la ligne orange et le tableau sont grisés : un ancien résultat n'est jamais présenté comme actuel.

| Colonne | Contenu |
|---|---|
| Piste | `cylindre.tête` : `40.1` est le cylindre 40, tête 1. |
| État | Icône, puis SAIN, À SURVEILLER, CRITIQUE ou ILLISIBLE (signal inexploitable), suivi de « (zone instable) » si une zone change d'un tour à l'autre. Le contrôle après écriture ajoute ABSENTE et NON JUGÉE. Depuis la 12.13, une mesure par le lecteur cible montre aussi « NON JUGÉE, protégée (IPF) » pour une piste protégée contre la copie de l'image IPF écrite pour lui (voir [Relire une disquette écrite pour un lecteur cible](#relire-une-disquette-écrite-pour-un-lecteur-cible)). Depuis la 12.14, une mesure montre « SANS SIGNAL » pour une piste qui ne porte aucun signal reconnaissable, le plus souvent jamais formatée : elle n'est pas jugée (voir [Pistes sans signal](#pistes-sans-signal)). |
| Erreurs | Intervalles qui ne correspondent à aucune durée valide, en moyenne par tour, sans le raccord d'écriture laissé près de l'index ni les intervalles hors classe présents à la même position dans tous les tours, jusqu'à 6 par tour (au-delà, tous comptent). 0 attendu. |
| Trous | Absences de signal, en moyenne par tour : la couche magnétique ne répond plus. 0 attendu. Depuis la 12.14, la mesure ne compte pas le trou que laisse près de l'index le raccord d'écriture de certains duplicateurs, quand il revient à la même place à chaque tour (voir [Analyse d'une piste](#analyse-dune-piste)). |
| Stab | Écart du nombre de transitions d'un tour à l'autre ; en double densité et à partir de 3 tours, les tours sont alignés sur les mêmes données. |
| Jitter ns | Dispersion des intervalles courts, en nanosecondes. |
| Score | Icône de barres, puis la note de lecture de la piste : plus basse, meilleure. « - » pour une piste ILLISIBLE ou « SANS SIGNAL », qui n'a pas de score ; depuis la 12.14, l'infobulle du tableau le rappelle. |
| vs réf | Écart du score à la référence, en % : négatif, mieux que la référence. « - » quand la piste n'a pas de score dans la référence, par exemple parce qu'elle était illisible ou sans signal à la mesure de référence (avant la 12.14, la case montrait alors « -99 % »). |
| Asym. | Asymétrie des intervalles moyens et longs, avec un signe depuis la 12.11 : « +0,031 » relus trop longs, « -0,031 » trop courts. Elle entre dans le score, mais ne change jamais l'état : voir [Asymétrie](#asymétrie). Depuis la 12.14, un « - » seul, sans nombre, signale une asymétrie non mesurée : piste presque vide (voir [Asymétrie non mesurée](#asymétrie-non-mesurée)) ou piste « SANS SIGNAL ». |
| Cell ns | Durée d'une cellule, l'unité de temps de l'enregistrement : proche de 2 000 ns en double densité standard, de 1 890 ns sur une piste longue (long track). |
| Attendue, Écart | Seulement après le contrôle d'une écriture pour un lecteur cible, ou depuis la 12.12 pour une mesure [jugée pour le lecteur cible](#mesurer-pour-le-lecteur-cible) : asymétrie attendue, et écart de l'asymétrie mesurée à celle-ci. « Asym. », « Attendue » et « Écart » s'affichent alors juste après « État ». Voir [Asymétrie attendue d'une écriture pour un lecteur cible](#asymétrie-attendue-dune-écriture-pour-un-lecteur-cible). « - » quand l'asymétrie de la piste n'est pas mesurée. |

**Place du tableau.** Journal affiché, le tableau ne montre que quelques lignes à la taille par défaut de la fenêtre, moins encore avec le guide d'alignement affiché ou après le contrôle d'une écriture pour un lecteur cible. Pour en voir plus, agrandissez la fenêtre, réduisez la place du journal, ou masquez-le par « Journal », en bas du rail. La rangée des boutons du guide et la ligne des recommandations ou des zones instables ne prennent de place que quand elles s'affichent. Une mesure tient d'ordinaire dans la largeur du tableau, sans défilement horizontal. Une colonne de nombres, d'« Erreurs » à « Cell ns », s'élargit quand une valeur n'y tient pas, par exemple un score de 1 000 ou plus, qui se lit alors en entier, quitte à faire défiler le tableau.

### Exporter le tableau

Le bouton « Exporter le tableau », à droite sous la case « Mode réglage du lecteur (guide) », enregistre le tableau des pistes dans un fichier :

- en **CSV** (`.csv`), avec le séparateur de liste de la langue du poste (« ; » en français, « , » en anglais) et son séparateur décimal : le fichier s'ouvre directement dans le tableur, une colonne par colonne ;
- en **texte tabulé** (`.txt`), champs séparés par des tabulations.

Un clic droit sur le tableau, ou Ctrl+C quand il a le focus, copie le même contenu dans le presse-papiers, en tabulations : collez-le dans un tableur, un message ou une discussion, à la place d'une capture d'écran.

Le fichier commence par l'en-tête du résultat, une ligne par information : application et version, date de l'export, type de résultat (mesure de la disquette ou contrôle après écriture, avec « (périmé) » et la raison si le résultat affiché ne correspond plus à la disquette), heure du résultat, lecteur, têtes et tours pour une mesure, état du support, score, celui de la pire piste lisible depuis la 12.12, avec cette piste et le score moyen, référence si une référence est fixée, asymétrie, nombre de pistes. Depuis la 12.11, la ligne « Asymétrie » est toujours présente, placée avant « Pistes » : si vous relisez ce fichier par numéro de ligne, comptez une ligne de plus. Suivent la ligne des colonnes, puis une ligne par piste, dans l'ordre du tableau. Les nombres sont écrits sans séparateur de milliers. Deux colonnes s'ajoutent à celles de l'écran : « Écart 3T » et « Écart 4T », les écarts signés des rapports moyens 3T/2T et 4T/2T à leurs valeurs nominales 1,5 et 2 ; la colonne « Asym. » en est la somme des valeurs absolues. Un écart positif signifie que les intervalles longs sont relus trop longs par rapport aux courts, un écart négatif trop courts (voir [Asymétrie](#asymétrie)). Le fichier garde la valeur de « Asym. » sans signe, à côté de ces deux colonnes. Après le contrôle d'une écriture pour un lecteur cible, ou une mesure jugée pour lui, deux colonnes s'ajoutent en fin de ligne, « Asym. attendue » et « Écart à l'attendu ». Les pistes illisibles ou absentes ont des tirets, comme, depuis la 12.14, le score d'une piste « SANS SIGNAL » et les asymétries non mesurées.

À la fin d'une écriture de la page « Écrire », « Exporter le rapport » enregistre ce même tableau avec le journal, sous la même date et heure (voir [L'écran de fin](Écriture#lécran-de-fin)).

Le fichier est en UTF-8 avec marque d'ordre des octets : les accents sont lus correctement par Excel et LibreOffice. Sans tableau affiché, le bouton écrit une ligne au journal et ne crée aucun fichier.

## Exemples

### Comparer deux lecteurs avec la même disquette

1. Mesurez une disquette pressée dans le lecteur A, en « Standard (0-70 pas 10) ».
2. Cliquez sur « Fixer comme référence ». Sous les boutons, « Aucune référence » devient par exemple « Référence : lecteur A, tête 0+1, 15/10 14:05 (16 piste(s)) ». Depuis la 12.11, ce nom vient de la mesure mémorisée : le lecteur qui l'a lue, ses têtes et l'heure de la mesure, même si vous avez changé de lecteur depuis. La référence est conservée au prochain lancement.
3. Insérez la même disquette dans l'autre lecteur, choisissez-le dans la page « Lecteurs », revenez à « Qualité & alignement » et cliquez sur « MESURER LA DISQUETTE ».
4. Lisez la colonne « vs réf » : `-15 %` signifie que le second lecteur lit la piste 15 % mieux que le premier, `+40 %` qu'il la lit moins bien. La disquette étant la même, l'écart vient du lecteur.

Le bouton « Réinitialiser » de l'onglet efface la référence, la meilleure moyenne, la tendance, le guide et le tableau, et remet la carte sur « Aucune mesure ». Ne le confondez pas avec « Réinitialiser » de la barre inférieure, qui remet tous les paramètres de l'interface à leurs valeurs par défaut, après confirmation, sans toucher à vos lecteurs ni à leurs calibrations.

### Des zones instables sur une copie

Une disquette Workbench, écrite à partir d'un ADF sans protection, est mesurée en « Complet (0-79) ». La carte affiche « SUPPORT À SURVEILLER », et six pistes sont « À SURVEILLER (zone instable) » : 42.1, 58.1 à 61.1 et 67.0 (numéros d'exemple). Le journal ajoute :

```
Mesure : pistes instables sur des cylindres voisins d'une même face (c58-c61 tête 1) : défaut du support probable (rayure, usure) plutôt qu'une protection.
```

Pour 42.1 et 67.0, pistes isolées, la mesure seule ne tranche pas, mais la source le fait : un ADF ne porte aucune zone instable, toutes ces zones viennent donc de la disquette écrite. Recopiez l'image sur une autre disquette, avec le [contrôle après écriture](Contrôle-après-écriture) : il réécrit lui-même une piste qui se relit instable alors que la source n'en contient pas.

## En cas de problème

| Situation | Que faire |
|---|---|
| « Le module d'analyse SCP n'a pas pu être compilé (Add-Type). » | La mesure a besoin de ce module : voir [Installation](Installation) et [Dépannage](Dépannage). |
| « Indiquez au moins un cylindre valide (0-83). » | Le champ « Cylindres : » est vide ou ne contient aucun nombre de 0 à 83. |
| « Aucune piste analysable » sur la carte, ou toutes les pistes ILLISIBLE. | Vérifiez la disquette, le lecteur choisi (« Écrit : … » dans la pastille du bandeau) et la propreté des têtes. Une disquette haute densité ou d'un autre codage que le MFM double densité (Commodore 64, Apple II...) ne se mesure pas. |
| « Séquence interrompue : gw a retourné une erreur. » dans le journal, ou « Mesure interrompue (erreur gw) » en mode continu ; carte « PÉRIMÉ ». | Lisez les lignes du journal juste au-dessus : Greaseweazle non détecté, lecteur absent... La carte garde le résultat précédent, en gris. |
| Pastille « PÉRIMÉ » sur la carte. | Le résultat affiché ne correspond plus à la disquette : mesure arrêtée, erreur, seuils de jitter modifiés, disquette écrite ou effacée depuis. La raison est écrite sur la carte. Relancez la mesure. |
| La case « Asym. » est orange, mais la piste est SAINE. | C'est normal : l'asymétrie ne change pas l'état et ne déclenche aucune réécriture. Son signe dit dans quel sens la précompensation s'écarte pour ce lecteur. Voir [Asymétrie](#asymétrie). |
| `Recalage de la courbe croisée … → … sur cette relecture non proposé : ….` | La mesure relisait une disquette écrite pour ce lecteur cible, mais ne remplit pas la règle du recalage, pour la raison donnée : mesurez toute la disquette, mêmes cylindres et mêmes têtes que l'écriture. Voir [Relire une disquette écrite pour un lecteur cible](#relire-une-disquette-écrite-pour-un-lecteur-cible). |
| « (zone instable) » après l'état d'une piste. | Bits faibles d'une protection ou défaut localisé du support : relisez, comparez avec un autre exemplaire et faites un dump flux. Voir [Zones instables](#zones-instables). |
| Après la mise à jour vers la 12.8.2, « vs réf » montre un gain sur presque toutes les pistes, et le score passe sous « réf. … ». | La référence a été fixée avec une version précédente, dont le calcul donnait des scores plus élevés. Mesurez de nouveau la disquette de référence dans le même lecteur, puis cliquez sur « Fixer comme référence ». |
| Après la mise à jour vers la 12.12, le score d'une disquette monte, et une disquette « BON » apparaît « MOYEN », sans qu'elle ait changé. | C'était un score moyen, c'est maintenant le score de la pire piste lisible. Les scores de chaque piste et les seuils des niveaux ne changent pas ; le score moyen reste affiché à côté. Comparez des scores moyens à des scores moyens. |
| La case « Juger pour le lecteur cible » n'apparaît pas. | Le lecteur choisi n'a pas de lecteur cible : choisissez-le dans « Les disquettes seront lues par : » de la page « Lecteurs ». Depuis la 12.14, elle est aussi masquée tant que « Mode réglage du lecteur (guide) » est cochée. |
| « disquette déconseillée pour le lecteur cible » sur une mesure | La mesure est jugée pour le lecteur cible : des pistes saines comptent des erreurs, ou l'asymétrie s'écarte de l'attendu. Une asymétrie conforme ne prédit pas pour autant la lecture par le lecteur cible. Voir [Mesurer pour le lecteur cible](#mesurer-pour-le-lecteur-cible). |
| `Mesure : … intervalle(s) hors classe reproductibles d'un tour à l'autre à la même position, sur … piste(s), non compté(s) : …` | Information : ces intervalles reviennent à la même position dans tous les tours lus, raccord d'écriture d'une longue piste ou protection à intervalles fixes, et ne sont pas comptés comme erreurs, jusqu'à 6 par tour. Un petit défaut fixe du support à la même position y passe aussi : relisez la piste avec un autre lecteur, ou comparez avec un autre exemplaire, pour le distinguer. Voir [Analyse d'une piste](#analyse-dune-piste). |
| `Mesure : … piste(s) avec plus de 6 intervalles hors classe reproductibles par tour, tous comptés comme erreurs (au-delà d'un raccord d'écriture ou d'une protection : défaut du support ou écriture à revoir) : ….` | Ces pistes ont plus d'intervalles hors classe à la même position qu'un raccord d'écriture ou une protection courante n'en laisse : défaut du support, écriture ratée, ou protection comme Copylock. Ils sont tous comptés comme erreurs, comme en 12.9 : une piste Copylock reste « à surveiller ». Pour une copie, réécrivez-la ou essayez une autre disquette ; pour un original, relisez-le avec un autre lecteur ou comparez avec un autre exemplaire. Voir [Analyse d'une piste](#analyse-dune-piste). |
| `Mesure : stabilité de … piste(s) jugée sur l'écart du nombre de flux entre les tours, faute de repère commun pour les aligner : …` | L'application n'a pas retrouvé, dans tous les tours de ces pistes, de suite d'intervalles commune pour les aligner. Leur stabilité peut alors être faussée par l'index de certains lecteurs. Avant de conclure sur une piste À SURVEILLER par sa seule colonne « Stab », relisez-la avec un autre lecteur. |
| « Opération en cours : modifiez le réglage du jitter une fois l'opération terminée. » | La fenêtre « Réglage du jitter » ne s'ouvre pas pendant une commande gw, une calibration, un contrôle après écriture, une restauration, un préchauffage ou une mesure continue, pour qu'une mesure en cours ne change pas de critères. Attendez la fin de l'opération. |
| « Le seuil À SURVEILLER doit dépasser le seuil SAIN d'au moins 10 ns. », dans la fenêtre « Réglage du jitter » | Augmentez le second seuil ou baissez le premier, puis cliquez de nouveau sur « Enregistrer ». |
| « SANS SIGNAL » sur une ou deux pistes de fin de disquette | Le plus souvent, des pistes jamais formatées, que le logiciel n'utilise pas : elles ne changent pas l'état du support. Une piste effacée ou abîmée se lit de la même façon : seul le logiciel lancé sur sa machine dit si elle lui manque. Voir [Pistes sans signal](#pistes-sans-signal). |
| « SUPPORT À SURVEILLER », pistes propres « mais trop de pistes sans signal pour dire le support sain », ou « lecture à confirmer » sur la carte | Plus de 4 pistes sans signal, ou plus d'un quart des pistes lues : face ou zone jamais formatée, ou lecture en défaut. Nettoyez la tête et relisez, ou relisez avec un autre lecteur, avant de conclure. |
| « AUCUNE PISTE FORMATÉE » sur la carte | Toutes les pistes lues sont sans signal : disquette vierge ou effacée, mauvais lecteur choisi, tête encrassée ou lecteur en panne. Vérifiez la disquette et le lecteur choisi (« Écrit : … » dans la pastille du bandeau), nettoyez la tête, puis relisez. |
| « - » dans la case « Asym. » | Asymétrie non mesurée : piste presque vide, ou piste « SANS SIGNAL ». Rien à faire. Voir [Asymétrie non mesurée](#asymétrie-non-mesurée). |
| « Impossible de convertir la valeur « NaN » en type « System.Int32 » », la mesure s'arrête sans résultat (versions 12.11 à 12.13) | Une piste sans aucun intervalle long, piste de remplissage d'un original par exemple, arrêtait la mesure. Corrigé en 12.14 : installez cette version. |
| `Mesure : … trou(s) de signal au raccord d'écriture près de l'index, non compté(s), sur … piste(s) : ….` | Information, depuis la 12.14 : trou laissé près de l'index par le duplicateur d'un original, au même endroit à chaque tour. Le plus souvent, ce n'est pas un défaut du support ; un petit défaut fixe, seul à cet endroit, serait écarté de la même façon. Voir [Analyse d'une piste](#analyse-dune-piste). |

Autres cas : [Dépannage](Dépannage).

## Détails techniques

### Mesure

Le fichier `%TEMP%\GreaseweazleGUI\align.scp` est supprimé avant chaque cycle. Depuis la 12.12, les pistes relues sont analysées en même temps, sur tous les cœurs du processeur, au lieu de l'une après l'autre, fenêtre figée : les résultats sont les mêmes, l'attente est plus courte, et le gain dépend du poste. Avec la case « Afficher les durées dans le journal » cochée, dans la page « Paramètres », le journal donne la durée de l'analyse. Seuls le lecteur choisi et le port COM sont transmis à `gw read`, pas les options flippy, densel ou fake index des onglets Écriture et Lecture.

- **Cylindres** : liste libre de 0 à 83, séparés par des virgules, des points-virgules ou des espaces, triés et dédoublonnés. Une saisie dans ce champ fait passer la liste « Mesure : » à « Personnalisé ».
- **Continu** : pause de 0 à 60 s entre deux cycles, 2 s par défaut ; une erreur gw arrête la boucle.
- **Fixer comme référence** : mémorise le score de chaque piste et le libellé « lecteur, tête, date », dans la [configuration](Configuration-et-fichiers). Depuis la 12.11, le libellé vient de la mesure affichée, ou de la dernière mesure d'un contrôle après écriture : lecteur qui l'a lue, têtes du résultat, heure de la mesure. « vs réf » vaut (score − score de référence) / score de référence × 100. Depuis la 12.14, la référence ne retient que les pistes qui ont un score mesuré : une piste sans score dans la référence, illisible par exemple, affiche « - » au lieu d'un écart.

### Analyse d'une piste

Le module d'analyse (C#, compilé au démarrage) traite chaque tour séparément :

1. **Cellule** : médiane des intervalles compris entre 3 et 5 µs, divisée par 2, ce qui convient à la cellule de 2 µs (AmigaDOS) comme à celle de 1,89 µs (long tracks). Moins de 50 intervalles dans cette fenêtre sur un tour : piste ILLISIBLE.
2. **Classement** de chaque intervalle par son nombre de cellules arrondi : 2, 3 ou 4 (MFM) ; 5, marqueur de format toléré (long tracks, syncs spéciaux) ; au moins 20 µs, **trou** ; à plus de 0,35 cellule d'un entier, ou tout autre nombre, **erreur**. Moins de 50 intervalles de 2 cellules : ILLISIBLE.
3. **Jitter** : écart-type des intervalles de 2 cellules, en ns.
4. **Asymétrie** : |R3 − 1,5| + |R4 − 2|, où R3 et R4 sont les moyennes des intervalles de 3 et de 4 cellules divisées par celle des intervalles de 2 cellules. Son signe, à l'écran, est celui de R3 − 1,5 et R4 − 2 quand ils sont de même signe.

Jitter, R3, R4, erreurs, trous et cellule sont moyennés sur les tours. La **stabilité** compare le nombre de transitions des tours (voir plus bas). Le **score** vaut jitter + 2 000 × asymétrie + 5 × erreurs + 50 × trous + stabilité, arrondi.

**Intervalles non comptés comme erreurs.** L'application corrige ensuite le compte des erreurs de chaque piste :

- **Premier intervalle de la lecture.** gw le coupe au début de la capture : il n'est jamais compté comme erreur. S'il dure 20 µs ou plus, il reste compté comme trou.
- **[Raccord d'écriture](Glossaire#raccord-décriture).** Il laisse quelques intervalles hors classe près de l'index. En double densité, l'application écarte une seule grappe par bout de tour, dans la zone de ± 1 ms autour de l'index. Cette grappe compte au plus 12 intervalles hors classe, sur 60 µs au plus. Avec une grappe de chaque côté de l'index, les deux réunies comptent au plus 12 intervalles, et leurs distances à l'index ne dépassent pas 60 µs en tout. Plusieurs grappes, une grappe plus longue ou une grappe qui se prolonge hors de la zone sont comptées entièrement.
- **Zone comptée comme le reste de la piste.** Rien n'est écarté si la zone du premier tour contient des données. Ces données sont un bloc varié de 32 intervalles, unique à cet endroit, ou la marque de synchronisation d'un secteur MFM. Cette marque compte si elle commence moins de 1 ms après l'index, ou moins de 18,5 ms avant la fin du tour. Rien n'est écarté non plus dans ces cas :
  - plus de 5 % des intervalles du premier tour sont hors classe ;
  - la piste est en haute densité ;
  - l'index est simulé ;
  - les tours d'un fichier SCP ne sont pas calés sur l'index ;
  - la piste a plusieurs index par tour (disque à secteurs durs).

  Les trous de signal sont comptés partout, sauf le cas suivant.
- **Trou du raccord d'un duplicateur** (12.14). Sur certains originaux du commerce, le raccord d'écriture du duplicateur laisse près de l'index un trou de signal, un intervalle de 20 µs ou plus, au même endroit à chaque tour. Il comptait comme un trou de signal et suffisait à faire juger la piste à surveiller. La mesure d'une disquette ne le compte plus quand toutes ces conditions sont réunies :
  - il est dans la zone de ± 1 ms autour de l'index, sur une piste dont cette zone ne porte pas de données ;
  - c'est le seul trou de cette zone dans son tour, et il dure au plus 32 µs ;
  - les autres tours ont, à 50 µs près de la même distance à l'index, un intervalle d'au moins 9 µs ;
  - il est vu dans au moins 2 tours.

  Le journal le dit, avec les pistes concernées : `Mesure : … trou(s) de signal au raccord d'écriture près de l'index, non compté(s), sur … piste(s) : …. Un seul par tour, jusqu'à … µs de long et à … µs de l'index au plus, retrouvé à la même position aux autres tours : raccord laissé par le duplicateur d'une disquette du commerce ; un petit défaut fixe du support à cet endroit y passerait aussi.` Un trou plus long, plusieurs trous dans la zone au même tour, un trou qui ne revient pas aux autres tours, ou un trou dans une zone de l'index qui porte des données restent comptés. Comme la ligne le dit, un petit défaut fixe du support, seul à cet endroit et présent à chaque tour, serait écarté de la même façon. La règle vaut pour toute mesure d'une disquette dans cet onglet, relecture par le [lecteur cible](Écriture#écrire-pour-un-lecteur-cible) comprise : une écriture de l'application laisse au raccord un intervalle d'environ 10 µs, jamais 20. Elle ne vaut ni pour le [contrôle après écriture](Contrôle-après-écriture), ni pour la [restauration](Restaurer-une-disquette), ni pour la calibration : ils comptent ces trous comme avant. Le bilan de l'original d'une restauration peut donc montrer « à surveiller » une piste que la mesure dit saine.

Le journal donne le nombre d'intervalles écartés et, après « jusqu'à », la plus grande distance à l'index d'une grappe écartée. Un petit défaut du support, groupé tout près de l'index comme un raccord, n'est donc pas compté. Des erreurs plus nombreuses ou plus étalées le restent.

**Intervalles reproductibles d'un tour à l'autre** (12.10). Sur une longue piste, le raccord d'écriture tombe là où l'image le place, souvent loin de l'index, et laisse un ou deux intervalles hors classe par tour, identiques d'un tour à l'autre ; une protection à intervalles fixes fait de même. Comptés comme erreurs, ils faisaient passer des pistes saines « à surveiller » et réécrire pour rien 20 à 30 pistes par disquette (constat du 02/11/2026 sur une image long track). En double densité, long track compris, et à partir de 2 tours lus, un intervalle hors classe n'est plus compté s'il est présent dans tous les autres tours à la même position : même indice d'intervalle à 3 près, plus l'écart du nombre de flux entre les deux tours, gw calant chaque tour sur l'index. Les trous restent comptés, et les bouts de tour déjà traités par la zone de l'index ne sont pas revisités. Un petit défaut fixe du support à la même position n'est pas compté non plus : une réécriture ne le corrigerait pas davantage. Le journal donne le nombre : `Mesure : … intervalle(s) hors classe reproductibles d'un tour à l'autre à la même position, sur … piste(s), non compté(s) : raccord d'écriture d'une longue piste ou protection ; un petit défaut fixe du support (jusqu'à 6 intervalles par tour) y passerait aussi.`

**Au plus 6 par tour.** Ce retrait ne vaut que pour une piste dont aucun tour n'a plus de 6 intervalles hors classe reproductibles. Au-delà, il ne s'applique pas à la piste : aucun de ses intervalles reproductibles n'est retiré, ils comptent tous comme erreurs, comme en 12.9, et le journal la cite : `Mesure : … piste(s) avec plus de 6 intervalles hors classe reproductibles par tour, tous comptés comme erreurs (au-delà d'un raccord d'écriture ou d'une protection : défaut du support ou écriture à revoir) : ….` Le plafond vient d'une mesure sur 1 920 pistes réelles : sur une disquette long track et sur un original protégé, raccord d'écriture et marqueurs de protection en laissent 1 à 4 par tour, jamais plus ; des pistes abîmées en ont de 7 à plus de 200, et celles d'une écriture ratée de 129 à 259, soit 70 % de leurs erreurs. Une erreur d'écriture systématique se reproduit en effet à la même position d'un tour à l'autre, et ce retrait la masquait : une piste abîmée ou mal écrite est maintenant jugée sur toutes ses erreurs. Certaines protections dépassent aussi le plafond, Copylock par exemple, avec 17 intervalles par tour : sa piste redevient « à surveiller », comme en 12.9.

**Stabilité sur tours alignés.** L'index de certains lecteurs se décale de quelques transitions d'un tour à l'autre. Un simple écart du nombre de transitions par tour jugerait alors instable une piste saine. En double densité et à partir de 3 tours, l'application repère deux suites de 32 intervalles du premier tour, l'une au début (A), l'autre à la fin (B), et les retrouve dans chaque tour. La stabilité vaut le plus grand de deux écarts entre les tours : celui du nombre de transitions de A à B, et celui de B au A du tour suivant, à travers l'index. Un décalage de l'index ne change aucun de ces comptes.

La stabilité reste l'écart entre le plus grand et le plus petit nombre de transitions des tours dans les autres cas : 2 tours, haute densité, plusieurs index par tour, plus de 5 % d'intervalles hors classe au premier tour. C'est aussi le cas quand A ou B ne se retrouvent pas dans tous les tours, et le journal cite alors ces pistes (voir [En cas de problème](#en-cas-de-problème)).

**Ce qui garde le comptage complet.** La calibration et son contrôle de surface comptent tous les intervalles : leurs courbes ne changent pas. Si le calcul échoue sur une piste, ce qui est rare, la piste est jugée avec le comptage complet, et le journal l'indique : `Analyse SCP : calcul 12.8.2 des erreurs et de la stabilité en échec sur … piste(s), jugée(s) comme dans les versions précédentes : …`.

### États et seuils

| État | Conditions |
|---|---|
| SAIN | erreurs ≤ 2, trous = 0, stabilité ≤ 2 et jitter < seuil SAIN (120 ns en Standard) |
| À SURVEILLER | sinon, erreurs ≤ 20, trous ≤ 1, stabilité ≤ 10 et jitter < seuil À SURVEILLER (250 ns en Standard) |
| CRITIQUE | au moins une valeur au-delà |
| ILLISIBLE | flux inexploitable (voir l'analyse) |
| ABSENTE | contrôle après écriture : piste absente de la relecture |
| NON JUGÉE | contrôle après écriture : piste SAINE par ses mesures, relue avec une zone instable que la source peut contenir ; depuis la 12.13, piste protégée contre la copie d'une image IPF, au contrôle après son écriture (voir [Pistes protégées d'une image IPF](Contrôle-après-écriture#pistes-protégées-dune-image-ipf)) comme à la mesure par le lecteur cible, même illisible |
| SANS SIGNAL | mesure d'une disquette, depuis la 12.14 : aucune structure MFM reconnue (voir [Pistes sans signal](#pistes-sans-signal)) ; la piste n'est pas jugée |

Dans cet onglet, une piste à zone instable est en outre au moins À SURVEILLER. L'asymétrie et le score ne changent jamais l'état.

| Couleur des cases | Vert franc | Vert-jaune | Orange | Rouge |
|---|---|---|---|---|
| Erreurs | 0 | ≤ 2 | ≤ 20 | > 20 |
| Trous | 0 | - | ≤ 1 | > 1 |
| Stab | ≤ 2 | ≤ 5 | ≤ 10 | > 10 |
| Jitter ns (Standard) | < 60 | < 120 | < 200 | ≥ 200 |
| Score | < 100 | < 200 | < 400 | ≥ 400 |
| vs réf (%) | ≤ 10 | ≤ 30 | ≤ 100 | > 100 |
| Asym. | < 0,02 | < 0,05 | < 0,10 | ≥ 0,10 |

La colonne État est verte (SAIN), vert-jaune (NON JUGÉE, SANS SIGNAL), orange (À SURVEILLER) ou rouge (CRITIQUE, ILLISIBLE, ABSENTE). Une case rouge s'écrit en blanc. La colonne Cell ns n'est pas colorée, pas plus que les cases « Score » et « Asym. » d'une piste « SANS SIGNAL », la case « Asym. » d'une asymétrie non mesurée et, depuis la 12.14, la case « Asym. » d'une piste protégée d'une image IPF : l'asymétrie d'une piste de protection ne se juge pas comme celle d'une piste ordinaire, et la case garde seulement sa valeur. Hors résultat courant, toutes les cases sont grises.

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

L'intervalle de 3 cellules doit durer 1,5 fois celui de 2 cellules, et celui de 4 cellules 2 fois. L'asymétrie mesure l'écart à ces proportions : |R3 − 1,5| + |R4 − 2|. Elle vaut 0 pour une piste parfaite, et 0,05 ajoute 100 points au score.

**Le signe.** Depuis la 12.11, la case « Asym. » porte un signe quand les intervalles de 3 et de 4 cellules s'écartent dans le même sens : « + » s'ils sont relus trop longs, comme après une écriture au-dessus du niveau de précompensation qui centre les intervalles pour ce lecteur ; « - » s'ils sont relus trop courts, comme après une écriture au-dessous. Sans signe, les deux écarts vont en sens opposés. Une valeur sous 0,02, en vert, reste sans signe. L'infobulle du tableau explique le signe. Quand quatre pistes lisibles sur cinq au moins portent le même signe et que l'asymétrie médiane atteint 0,02, le journal, l'infobulle de la carte et l'export le disent en une phrase, par exemple : « Asymétrie positive sur 14 piste(s) sur 16 (médiane …) : les intervalles longs sont relus trop longs, comme après une écriture au-dessus du niveau de précompensation qui centre les intervalles pour ce lecteur. Elle compte pour … point(s) du score moyen et ne change pas l'état des pistes. »

Elle ne change ni l'état de la piste ni les réécritures du contrôle après écriture :

- elle dépend aussi du contenu de la piste et du lecteur qui relit ;
- c'est un biais systématique : une réécriture avec le même réglage le reproduirait et userait la disquette sans gain.

Son signe dit en revanche dans quel sens la précompensation s'écarte, pour le lecteur qui relit. C'est la grandeur que règle la mesure sur l'image : le facteur retenu est celui où l'asymétrie relue s'annule (voir [La mesure sur l'image à écrire](Précompensation-et-calibration#la-mesure-sur-limage-à-écrire)). Une asymétrie positive sur la plupart des pistes d'une écriture ordinaire dit que la disquette a reçu plus de précompensation que ce lecteur n'en demande ; une mesure sur l'image avant l'écriture corrige le facteur. Comme le score, elle ne se compare que sur une même disquette.

**En long track.** Sur le lecteur étudié pour la 12.11 (un lecteur, des images long track, une session de mesures), l'asymétrie forte relue en 12.10 n'était pas un biais de lecture : elle suivait la précompensation écrite, positive au-delà du niveau qui centre les intervalles, et retombait avec le facteur mesuré sur l'image. Dans ces mesures, le score désignait le même niveau d'écriture que la marge de lecture neuf fois sur dix : le conseil de la 12.10, juger une écriture long track sur les erreurs et le jitter plutôt que sur le score, est retiré. La correction par la référence du motif, livrée désactivée en 12.10, est retirée ; scores et états ne changent pas.

### Asymétrie non mesurée

Une piste de remplissage, ou presque vide, ne porte que peu d'intervalles de 3 ou de 4 cellules, voire aucun. Jusqu'à la 12.13, son asymétrie se calculait sur cette poignée d'intervalles : elle pouvait faire de cette piste la pire d'une disquette saine, et une piste sans aucun intervalle long arrêtait la mesure sur l'erreur « Impossible de convertir la valeur « NaN » en type « System.Int32 » » (voir [Dépannage](Dépannage#mesure-de-qualité-et-contrôle-après-écriture)).

Depuis la 12.14, l'asymétrie d'une telle piste est **non mesurée** :

- la case « Asym. » montre « - », sans couleur, à l'écran, dans l'export et dans la copie du tableau ; « Écart 3T » et « Écart 4T » de l'export aussi ;
- l'asymétrie ne compte pas dans le score de la piste, qui reste jugée sur ses erreurs, ses trous, sa stabilité et son jitter ;
- la piste ne pèse ni sur le résumé de l'asymétrie (la part des pistes de même signe se compte sur les seules pistes mesurées), ni sur la [correction par zones](Contrôle-après-écriture#correction-par-zones-dune-écriture-pour-un-lecteur-cible), ni sur le recalage de la courbe croisée ; ses colonnes « Attendue » et « Écart » montrent « - ».

Le journal cite ces pistes :

```
Mesure : asymétrie non mesurée sur 2 piste(s), qui portent trop peu d'intervalles de 3 ou de 4 cellules (piste de remplissage ou presque vide) ; elle ne compte pas dans leur score : 1.0, 2.1.
```

![Le tableau des pistes avec une asymétrie non mesurée](images/qualite-asymetrie-non-mesuree.png)

*Deux pistes presque vides, 1.0 et 2.1 : leur case « Asym. » montre « - », et leur score ne compte pas l'asymétrie (données fictives).*

### Asymétrie attendue d'une écriture pour un lecteur cible

Une disquette écrite pour un [lecteur cible](Écriture#écrire-pour-un-lecteur-cible) porte exprès une précompensation qui n'est pas celle du lecteur qui l'écrit. Après le contrôle d'une telle écriture, avec le facteur par cylindre de la calibration croisée, l'onglet montre l'asymétrie attendue (voir [Contrôle après écriture](Contrôle-après-écriture#écriture-pour-un-lecteur-cible)) :

- **La carte** porte, sous le score et « COPIE SAINE », une ligne qui reprend le jugement et, depuis la 12.13, l'écart médian de la mesurée à l'attendue, ramené à l'échelle d'une piste de données, par exemple « Lecteur cible 0 : asymétrie éloignée de l'attendu (écart -0,018) ; disquette sous-compensée d'environ 18 ns ». Jusqu'à la 12.12, elle donnait l'attendue et la mesurée (« attendue +0,040, mesurée +0,022 »), deux valeurs du lecteur qui relit, que l'on pouvait prendre pour une estimation de l'asymétrie du lecteur cible. Mesurée sous l'attendue, la disquette a reçu moins de précompensation que voulu pour le lecteur cible (« sous-compensée ») ; au-dessus, plus (« sur-compensée »). Le nombre de ns est un ordre de grandeur, et la ligne ne dit rien du score qu'obtiendra le lecteur cible. Sa couleur suit le jugement : vert pour « conforme », orange pour « proche », rouge pour « éloignée ». Un nom de lecteur cible trop long pour la carte est retiré de la ligne ; l'infobulle de la carte garde la phrase complète. Quand le contrôle a trouvé des zones écartées de l'attendu (voir [Correction par zones](Contrôle-après-écriture#correction-par-zones-dune-écriture-pour-un-lecteur-cible)), la ligne dit combien ont été corrigées, même aucune (« ; zones corrigées : 1 sur 2 »), ou le laisse à l'infobulle sur une carte trop étroite.
- **Le tableau** gagne deux colonnes, « Attendue » et « Écart » (mesurée moins attendue), affichées avec « Asym. » juste après « État » : à la taille par défaut de la fenêtre, les trois se lisent sans faire défiler le tableau, et la barre de défilement horizontale montre les autres colonnes. L'export et la copie du tableau les gardent en fin de ligne. La case « Asym. » garde la valeur mesurée, et sa couleur juge l'écart de la piste à l'attendu. Depuis la 12.13, le score de la piste compte l'écart de sa tête à l'attendu au cylindre de la piste, et non plus l'écart de la piste seule (voir le paragraphe « Score sur la tendance de la tête » de [Correction d'une tête entière](Contrôle-après-écriture#correction-dune-tête-entière-écartée-de-lattendu)), et l'attendue suit le contenu de la piste : une piste presque vide, dont la précompensation ne déplace que peu de transitions, a une attendue et un écart plus petits qu'une piste de données. Ces scores ne se comparent pas à ceux de la 12.12.
- **La carte est un peu plus haute** et le tableau commence un peu plus bas, le temps de ce résultat. Depuis la 12.12, une mesure jugée pour le lecteur cible porte la même ligne et les mêmes colonnes. Une mesure ordinaire, ou le contrôle d'une écriture ordinaire, garde la carte et le tableau habituels.

![L'onglet Qualité & alignement après une mesure jugée pour le lecteur cible : ligne du lecteur cible sur la carte, colonnes Asym., Attendue et Écart](images/qualite-lecteur-cible.png)

*Une mesure jugée pour le lecteur cible « Lecteur B », case « Juger pour le lecteur cible » cochée (lecteurs et mesure fictifs) : « SUPPORT SAIN », « 160/160 pistes propres, disquette déconseillée pour… », la ligne « Lecteur cible Lecteur B : asymétrie éloignée de l'attendu (écart +0,021) ; disquette sur-compensée d'environ 24 ns » sous le score, et les colonnes « Asym. », « Attendue » et « Écart » juste après « État ». Le contrôle après une écriture pour le lecteur cible montre la même ligne et les mêmes colonnes.*

Depuis la 12.12, une mesure lancée ensuite dans l'onglet par le lecteur qui écrit est jugée de même pour le lecteur cible, case « Juger pour le lecteur cible » cochée : son attendu est celui d'une écriture sans mesure de la disquette (voir [Mesurer pour le lecteur cible](#mesurer-pour-le-lecteur-cible)). Case décochée, la mesure, qui ne sait pas comment la disquette a été écrite, compte toute l'asymétrie : son score est en général plus élevé, donc moins bon, que celui du contrôle.

### Relire une disquette écrite pour un lecteur cible

Choisissez le lecteur cible dans « Lecteur qui écrit les disquettes : » de la page « Lecteurs » et mesurez toute la disquette, par une mesure simple, sur les mêmes cylindres et les mêmes têtes que l'écriture, par exemple « Complet (0-79) » et « 0+1 » pour une image de 80 cylindres. Quand cette relecture est « SUPPORT SAIN » et que la règle l'admet, la fenêtre « Recalage de la courbe croisée » propose de recaler la courbe croisée sur cette relecture. Sinon, le journal dit pourquoi elle n'est pas retenue. Une mesure continue ne propose rien. Depuis la 12.14, le recalage peut aller jusqu'à ± 32 ns, et la fenêtre n'est plus proposée quand il changerait chaque tête de moins de 2 ns : le journal le dit, et rien n'est enregistré. Voir [Recaler la courbe croisée](Précompensation-et-calibration#recaler-la-courbe-croisée-sur-une-relecture-par-le-lecteur-cible).

**Pistes protégées d'une image IPF.** Depuis la 12.13, quand la dernière écriture gardée en mémoire pour ce lecteur cible vient d'une image IPF qui décrit des pistes protégées contre la copie (densité non standard), une mesure qui compte autant de pistes que cette écriture, de la même famille, ne juge pas ces pistes : elles ne changent ni l'état du support, ni la liste des zones instables, ni la pire piste ; le score moyen les garde, comme au contrôle après écriture. Le tableau les montre « NON JUGÉE, protégée (IPF) », même illisibles, sans couleur dans la case « Asym. » depuis la 12.14, la carte ajoute par exemple « , 1 piste(s) protégée(s) (IPF) non jugée(s) » à l'état du support, et le journal nomme l'image et la date de l'écriture (ligne écrite à la première passe d'une mesure continue) :

```
Mesure : 1 piste(s) protégée(s) contre la copie dans l'image IPF image.ipf écrite le 15/10/2026 14:05 pour ce lecteur (densité non standard), non jugée(s) : ni état du support, ni zone instable, ni pire piste : 79.1. Seul le logiciel lancé sur sa machine dit si la protection fonctionne.
Mesure : SUPPORT SAIN  -  159/159 pistes propres (erreurs, trous, stabilité, jitter dans les normes) ; 1 piste(s) protégée(s) contre la copie de l'image IPF, non jugée(s) : 79.1
```

Ces pistes n'empêchent plus le recalage de la courbe croisée proposé après la mesure et n'entrent pas dans son estimation. Une mesure par le lecteur qui a écrit, ou d'une disquette écrite sans lecteur cible, les juge comme les autres. L'application ne reconnaît pas la disquette : jusqu'à la prochaine écriture pour ce lecteur, une autre disquette de même format qu'il mesure entièrement voit aussi ces pistes non jugées. Elle ne dit pas non plus si la protection est bien écrite : seul le logiciel lancé sur sa machine le dit.

### Zones instables

Une zone instable est une portion de piste qui se relit différemment à chaque tour. Elle vient des **bits faibles** d'une protection contre la copie, écrits volontairement de façon ambiguë, ou d'un **défaut localisé du support** (rayure, usure). Sur une disquette inconnue, la mesure ne peut pas les distinguer : la ligne orange reste neutre, et la piste est au moins À SURVEILLER, puisqu'elle ne se relit pas à l'identique.

- **Détection** : pistes double densité (cellule de 1 700 à 2 300 ns) lues sur au moins deux tours. Le tour de référence est découpé en blocs de 32 intervalles, chacun recherché dans les autres tours. Un bloc est instable s'il manque dans au moins deux autres tours, ou dans l'autre tour quand seuls deux tours sont lus. Le premier et le dernier bloc sont ignorés. Avec trois tours ou plus, deux tours de référence sont essayés et le moins instable est retenu.
- **Zone instable** : au moins 3 blocs instables consécutifs, l'ensemble des blocs instables ne couvrant pas plus du quart de la piste. Le journal liste les pistes concernées (`Mesure : zone instable d'un tour à l'autre sur … piste(s) : …`). En mode guide, la ligne orange remplace la recommandation à l'écran, qui reste dans le journal.
- **Cylindres voisins** : quand au moins trois cylindres consécutifs d'une même face sont instables, la ligne orange se poursuit par `; cylindres voisins … : défaut du support probable`, et le journal ajoute une ligne. C'est une heuristique : une protection tient en général sur une piste isolée, une rayure touche des pistes voisines. Le repérage ne joue qu'en « Complet (0-79) » ou avec une liste libre de cylindres consécutifs.

**Que faire devant une zone instable.**

1. **Relisez** en « Complet (0-79) » avec 5 tours, têtes propres, ou avec un second lecteur. Une zone qui revient sur les mêmes pistes est sur la disquette.
2. **Comparez** avec un autre exemplaire du même titre : les mêmes pistes instables désignent la protection, des pistes différentes un défaut. Une copie se compare à sa source : une image secteur (ADF, IMG, ST...) ne contient aucune zone instable.
3. **Faites un dump flux** sur plusieurs tours (Disquettes > Sauvegarder, voir [Lecture / Dump](Autres-onglets#lecture--dump)) avant qu'un support fatigué ne se dégrade.

**Conséquences pour la copie.** D'un flux (SCP ou KryoFlux), gw n'écrit que le premier tour : les bits faibles y sont figés et la protection n'est pas reproduite. Un IPF, un HFE v3 ou un EDSK, au contraire, décrit ses zones faibles, et gw les reproduit. Le contrôle après écriture utilise le même calcul par piste, mais juge chaque zone instable d'après la source : voir [Zones instables sur la copie](Contrôle-après-écriture#zones-instables-sur-la-copie).

### Pistes sans signal

Une piste qui ne porte aucun signal reconnaissable se lit comme du bruit : beaucoup d'intervalles hors classe, un jitter énorme, rien de commun d'un tour à l'autre. C'est le plus souvent une piste que le fabricant n'a jamais formatée, en fin de disquette, ou une piste absente de l'image écrite, que le logiciel n'utilise pas. Jusqu'à la 12.13, une telle piste faisait juger toute la disquette « SUPPORT CRITIQUE », avec un score de plusieurs dizaines de milliers.

Depuis la 12.14, la mesure d'une disquette la montre « SANS SIGNAL » et ne la juge pas :

- elle ne compte ni dans l'état du support, ni dans la pire piste, ni dans le score moyen ;
- ses cases « Score » et « Asym. » montrent « - » ; ses erreurs, trous, stabilité, jitter et cellule gardent leurs valeurs ;
- l'état du support les cite à la suite, par exemple « SUPPORT SAIN  -  157/157 pistes propres (…) ; 3 piste(s) sans signal, non jugée(s) : 77.1, 78.1, 79.1 », et la carte ajoute « , 3 piste(s) sans signal non jugée(s) » ;
- une ligne du journal rappelle ce que cet état ne dit pas :

```
Mesure : 3 piste(s) sans signal (aucune structure MFM reconnue), non jugée(s) : ni état du support, ni pire piste, ni score moyen : 77.1, 78.1, 79.1. Le plus souvent, une piste jamais formatée (laissée vide par le fabricant, ou absente de l'image écrite) et que le logiciel n'utilise pas ; …
```

Une piste effacée ou abîmée se lit de la même façon : seul le logiciel lancé sur sa machine dit si elle lui manque.

![Le tableau des pistes avec trois pistes SANS SIGNAL](images/qualite-sans-signal.png)

*Une mesure complète dont les trois dernières pistes de la tête 1 (77.1, 78.1, 79.1) n'ont jamais été formatées : elles sont « SANS SIGNAL », hors du verdict, et l'état du support les cite à la suite (données fictives).*

**Trop de pistes sans signal.** Quelques pistes sans signal en fin de disquette sont normales. Au-delà de **4 pistes**, ou d'**un quart des pistes lues** pour une mesure de quelques cylindres, l'explication ne suffit plus : une face ou une zone jamais formatée ou effacée se lit ainsi, mais aussi une tête encrassée ou un lecteur en panne. Si les autres pistes sont propres, l'état devient alors « SUPPORT À SURVEILLER », avec le conseil « nettoyer la tête et relire », et la carte dit « … piste(s) sans signal : lecture à confirmer ». Une piste en erreur ou marginale garde l'état « SUPPORT CRITIQUE » ou « SUPPORT À SURVEILLER », que la carte complète du même « lecture à confirmer ». Le journal le dit :

```
Mesure : 6 piste(s) sans signal (aucune structure MFM reconnue), non jugée(s) une à une : ni pire piste, ni score moyen : …. Leur nombre, ou leur part des pistes lues, dépasse ce qu'explique une fin de disquette que le fabricant n'a pas formatée : face ou zone jamais formatée ou effacée, ou lecture en défaut (tête encrassée, lecteur en panne). Nettoyer la tête et relire, ou relire avec un autre lecteur, avant de conclure.
```

Nettoyez les têtes (voir [Nettoyer les têtes](Nettoyer-les-têtes)) et relisez la disquette, ou relisez-la avec un autre lecteur, avant de conclure.

**Aucune piste formatée.** Quand toutes les pistes lues sont sans signal, la carte affiche « AUCUNE PISTE FORMATÉE » et le journal `AUCUNE PISTE FORMATÉE RECONNUE  -  … piste(s) lue(s), toutes sans signal : disquette vierge ou effacée, ou lecture en défaut`. Ce n'est ni « SUPPORT SAIN », ni « SUPPORT CRITIQUE ».

**Ce qui ne change pas.**

- Le [contrôle après écriture](Contrôle-après-écriture) ne reconnaît pas les pistes sans signal : une piste écrite qui se relit ainsi reste « CRITIQUE » et elle est réécrite.
- Une relecture par le lecteur cible qui compte une piste sans signal ne propose pas de recalage de la courbe croisée : sur une disquette écrite pour ce lecteur, c'est un défaut d'écriture ou de lecture. La raison du refus nomme ces pistes à part (voir [Relire une disquette écrite pour un lecteur cible](#relire-une-disquette-écrite-pour-un-lecteur-cible)).
- Quand aucune piste n'est jugée, toutes étant protégées d'une image IPF par exemple, l'état du support reste celui de la 12.13 ; seul son texte change : « SUPPORT SAIN  -  aucune piste jugée hors des pistes protégées contre la copie », au lieu de « 0/0 pistes propres », et la carte dit « aucune piste jugée ».

**Seuils.** Une piste est sans signal quand, à chaque tour lu, au moins 20 % de ses intervalles sont hors classe et son jitter atteint au moins 0,15 cellule (300 ns pour une cellule de 2 µs), et, quand les tours peuvent être comparés, qu'au moins la moitié de ses blocs de 32 intervalles manquent dans les autres tours. Ces seuils ont été réglés sur plus de 2 000 pistes formatées réelles, toutes très loin de ces valeurs, mais sur deux pistes sans signal seulement : une piste abîmée d'une autre façon peut encore être jugée « CRITIQUE » ou « ILLISIBLE ». Les limites de 4 pistes et d'un quart des pistes lues sont des valeurs de prudence : aucune lecture par une tête en défaut n'a pu être rejouée.

### Carte et guide

- **État du support** : SUPPORT CRITIQUE dès qu'une piste est critique ou illisible, SUPPORT À SURVEILLER dès qu'une piste est à surveiller, sinon SUPPORT SAIN. Il ne dépend pas du score. Depuis la 12.13, les pistes protégées non jugées d'une image IPF n'y comptent pas (voir [Relire une disquette écrite pour un lecteur cible](#relire-une-disquette-écrite-pour-un-lecteur-cible)). Depuis la 12.14, les pistes sans signal non plus, mais plus de 4 pistes sans signal, ou plus d'un quart des pistes lues, font passer un support sain à SUPPORT À SURVEILLER, et une mesure dont toutes les pistes sont sans signal est « AUCUNE PISTE FORMATÉE » (voir [Pistes sans signal](#pistes-sans-signal)).
- **Qualité de lecture** : depuis la 12.12, score de la piste lisible la plus mauvaise, la première en cas d'égalité, niveau pris après arrondi : EXCELLENT sous 100, BON sous 200, MOYEN sous 400, MAUVAIS au-delà. Les scores de chaque piste et les seuils des niveaux ne changent pas : une disquette « BON » avec la version précédente peut apparaître « MOYEN ». Le score moyen des pistes lisibles reste calculé comme avant : la tendance le compare à la mesure précédente, avec une marge de 2 points ; « meilleure moyenne » est le meilleur score moyen depuis le dernier « Réinitialiser » ; avec une référence fixée, la carte ajoute « (réf. …) », le score moyen de la référence. Le guide de réglage du lecteur garde aussi le score moyen, qui convient à ces comparaisons.
- **Icône du score** : barres de signal dans la couleur du niveau, 4 pleines pour EXCELLENT, 3 pour BON, 2 pour MOYEN, 1 pour MAUVAIS ; grises hors résultat courant, vides sans mesure, horloge pendant une première mesure.
- **Guide** : AMÉLIORATION si le score descend sous 97 % de celui de la position précédente, DÉGRADATION s'il dépasse 103 %, sinon « Pas de changement net ». OPTIMUM TROUVÉ quand la position précédente est la meilleure connue et que ses deux voisines sont plus mauvaises de plus de 3 %. « (Meilleur connu : position N.) » s'ajoute quand le score courant dépasse le meilleur de plus de 10 %. « Repère (position 0) » efface les positions mémorisées.
