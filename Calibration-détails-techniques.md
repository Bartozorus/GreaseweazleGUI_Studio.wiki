# Calibration : détails techniques

Cette page décrit le fonctionnement interne de la calibration de la précompensation : mesures, ajustement de la courbe, seuils et journal. Elle s'adresse au lecteur curieux. L'utilisation, les fenêtres et les choix à faire sont décrits dans [Précompensation et calibration](Précompensation-et-calibration), et les champs enregistrés dans [Configuration et fichiers](Configuration-et-fichiers).

## Le phénomène

À la lecture d'une disquette MFM, une transition magnétique est repoussée par sa voisine la plus proche. Un intervalle court encadré par deux longs est lu trop long ; un intervalle de trois cellules encadré par deux courts est lu trop court. C'est le décalage de pic. La précompensation, option `--precomp` de `gw write`, décale à l'écriture les transitions concernées pour le compenser. Le besoin croît en général vers les cylindres intérieurs, où la densité linéaire des bits est la plus forte, mais il redescend localement sur certains lecteurs.

## Le profil `--precomp`

Un profil s'écrit `cylindre=nanosecondes`, avec des entrées séparées par `:`. Chaque entrée vaut pour son cylindre et les suivants : `0=70:40=100:65=140` applique 70 ns aux cylindres 0 à 39, 100 ns de 40 à 64, puis 140 ns. Au début de l'écriture, gw affiche le profil reçu sous la forme `Precomp MFM, 0-:70ns, 40-:100ns, 65-:140ns`.

gw n'applique la précompensation qu'aux pistes à bits : images à bits ou à secteurs, et flux SCP ou RAW seulement s'ils sont décodés avec un `--format`. Dans une même commande, la valeur est commune aux deux faces ; l'[écriture lente](Écriture-lente) écrit chaque tête avec son propre profil.

## Familles et profils d'origine

- **Standard 2 µs** : ADF, formats IBM et Atari, et toute image à secteurs.
- **Long track 1,89 µs** : IPF ou HFE dont la cellule mesurée est inférieure à 1 950 ns, typiquement des formats propriétaires à pistes longues. Pour choisir le profil, le mode Auto mesure aussi la cellule d'un flux SCP.
- **Haute densité 1 µs** : MFM haute densité à 300 tr/min. Ce sont les 15 formats gw haute densité calibrables, l'ADF haute densité et les IPF ou HFE de cellule comprise entre 900 et 1 100 ns (voir [Calibration haute densité](Calibration-détails-techniques#calibration-haute-densité)).

Sans calibration, chaque famille a son profil d'origine : `0=70:40=100:65=140` en standard, `0=85:20=110:40=120:65=140` en long track, mesurés avec un lecteur d'Amiga 600. La haute densité reprend `0=70:40=100:65=140`, que recevaient déjà les ADF et IMG haute densité ; ce profil n'a pas été mesuré en haute densité.

En profil « Auto (selon image) », une image haute densité calibrable reçoit la courbe de sa famille, sinon ce profil d'origine. Une image haute densité non calibrable reçoit le profil d'origine de sa famille double densité, jamais un profil calibré : la règle est décrite dans [Formats et limites](Formats-et-limites#détection-de-la-haute-densité).

## Conditions

L'image choisie fixe la famille, la densité du motif et le nombre de cylindres : taille d'un ADF, enregistrements d'un IPF, en-tête d'un HFE. Pour une image secteur sans géométrie (IMG, IMA, ST, DSK), le nombre de cylindres est celui de la définition du format gw choisi, 35 au moins : 40 pour `ibm.360`. Sans format, ou avec un format absent de la table de gw 1.23, il vaut 80. Il est borné de 2 à 84. Les cylindres de test sont un cylindre sur dix, plus le dernier, en test standard, et tous les cylindres en test fin.

La calibration, complète ou rapide, est refusée sans image, pour un flux (SCP, RAW, KF, A2R, CTR), pour une image haute densité non calibrable (règles sur [Formats et limites](Formats-et-limites#détection-de-la-haute-densité)), avec « Secteurs durs (--hard-sectors) » ou « TG43 lecteur 8 pouces (--gen-tg43) » cochés, et pour un IPF ou un HFE dont la cellule sort des plages mesurables, 900 à 1 100 ns et 1 700 à 2 300 ns. Elle l'est aussi pour un format gw choisi non calibrable : FM, GCR, codage propre, secteurs durs, très haute densité, haute densité à 360 tr/min, double densité à une autre vitesse que 300 tr/min, balayage (règles sur [Formats et limites](Formats-et-limites#formats-gw-et-calibration)). Elle l'est enfin si le module d'analyse SCP n'a pas pu être compilé. La calibration rapide est refusée, en plus, pour toute image haute densité.

**Carte « Calibrer le lecteur ».** Elle n'utilise aucune image. L'application crée une image de géométrie, `precomp-geometry.hfe` dans `%TEMP%\GreaseweazleGUI\` : un HFE au nombre de cylindres choisi, de 35 à 84, et aux cellules par piste du type de disquette. Ce sont 101 344 cellules pour `amiga.amigados`, 105 808 pour « Amiga longues pistes (IPF, HFE) », 100 000 pour les autres types double densité calibrables, 202 688 pour `amiga.amigados_hd` et 200 000 pour les autres types haute densité calibrables. La calibration, complète ou rapide, en tire la famille, les cylindres et la densité comme d'une image. Les règles de refus sont les mêmes ; un type non calibrable ne peut pas être lancé.

## Motif de test

La calibration n'écrit pas les pistes de l'image, mais un motif généré à sa densité : un HFE de données pseudo-aléatoires codées MFM, produit à partir d'une graine fixe, donc reproductible. gw cale chaque piste sur un tour du lecteur : c'est le nombre de cellules par piste qui fixe la densité écrite.

| Image | Cellules par piste |
|---|---|
| ADF | 101 344, soit 1 973,5 ns par cellule, comme gw l'écrit avec l'horloge AmigaDOS |
| ADF haute densité | 202 688, soit 986,7 ns par cellule |
| IPF ou HFE | Les bits par piste de sa table des pistes (400 × débit pour un HFE v3), s'ils sont compris entre 50 000 et 260 000 |
| Autres formats à secteurs | 100 000, soit 2 µs par cellule ; 1,89 µs pour un IPF ou HFE long track hors de la plage ci-dessus ; 200 000, soit 1 µs par cellule, en haute densité |

Toutes les pistes du motif ont la même richesse, de l'ordre de 3 000 occurrences de chaque contexte mesuré. Une piste d'image pauvre, faite surtout de secteurs vides, ne fournirait que quelques dizaines d'en-têtes et de synchronisations. La mesure serait alors plus bruitée, et biaisée de quelques nanosecondes, jusqu'à une quinzaine selon deux simulations indépendantes.

L'analyse cale la cellule sur la durée du tour divisée par le nombre de cellules connu du motif. Une piste n'est retenue que si les quatre contextes comparés comptent chacun au moins 30 occurrences, et l'incertitude vient de leur dispersion. Les fichiers `precomp-pattern.hfe` et `precomp-calib.scp` sont créés dans `%TEMP%\GreaseweazleGUI\`.

## Borne de précompensation

La borne est la plus forte précompensation qu'une calibration peut retenir ou écrire. Depuis la 12.11, elle se choisit dans les options avancées de l'onglet « Écriture », liste « Borne de précompensation : », et l'application l'enregistre avec les autres réglages (voir [Configuration et fichiers](Configuration-et-fichiers#section-write)). Elle limite le zéro estimé de chaque cylindre, les valeurs de la courbe, ses corrections à la vérification et la courbe appliquée par la calibration rapide. Les passes de mesure, elles, s'arrêtent toujours à 300 ns, 150 ns en haute densité.

- **Réglage automatique**, par défaut : 400 ns pour la famille standard, 470 ns pour le long track, le quart de sa cellule de 1,89 µs. **Valeur choisie** : de 300 à 470 ns, la même pour les deux familles. Une configuration qui porte 400 ns sans la clé `precompMaxAuto`, ou avec elle à vrai, est en réglage automatique ; 400 ns avec la clé à faux est « 400 ns » choisi ; toute autre valeur est une valeur choisie.
- **Plage.** La borne ne descend pas sous 300 ns, le plafond des passes de mesure. Au-delà de 470 ns, la précompensation déplacerait une transition d'un quart de cellule sur une image long track (1,89 µs). Pour un long track dont la cellule est plus courte que 1,88 µs, 470 ns dépasse déjà ce quart (454 ns pour 110 000 cellules par piste).
- **Haute densité.** Une calibration haute densité prend la moitié de la borne réglée, arrondie : 200 ns par défaut, de 150 à 235 ns. Elle n'a pas de réglage propre.
- **Au démarrage.** Une borne valide différente de 400 ns est rappelée par `Borne de précompensation réglée dans la configuration (precompMaxNs) : … ns, au lieu de 400 ns par défaut.` Une valeur hors de la plage est ramenée à la limite la plus proche : `Borne de précompensation (precompMaxNs) de … ns ramenée à … ns : elle va de 300 à 470 ns. …`. Une valeur qui n'est pas un nombre donne `Borne de précompensation (precompMaxNs) illisible (…) : 400 ns par défaut.`
- **Choix pendant une opération.** Un choix de la liste pendant une opération, ou tant qu'une calibration B attend votre décision, n'est pas pris : `Borne de précompensation inchangée : une opération est en cours ou une calibration attend votre décision.` Un changement pris est noté : `Borne de précompensation : … (avant : …).`
- **À l'écriture.** La courbe multipliée par le facteur de précompensation et la mesure sur l'image sont bornées à 400 ns en standard et 470 ns en long track en réglage automatique, sinon à la valeur choisie ; une valeur déjà au-dessus n'est jamais augmentée.
- **Plafond par disquette.** La courbe adaptée d'une calibration rapide, d'un modèle autre que le niveau seul, la courbe partie de la forme d'une marque et la mesure complète de la disquette peuvent monter, quand leur besoin modélisé dépasse la plus haute des deux valeurs, 400 ns ou la borne réglée, jusqu'au quart de la cellule de la piste écrite, arrondi au ns inférieur, 500 ns au plus. La cellule vaut 200 ms divisés par les cellules de la piste écrite : celles du motif, ou 400 fois le débit quand le format choisi dépasse 250 kbit/s en double densité (`atari.130`, `atarist.440`, `atarist.880` : 478 à 480 ns). Exemples : 500 ns pour une cellule de 2 µs, 493 ns pour le codec AmigaDOS (ADF, ou format `amiga.amigados` quelle que soit l'image), 472 à 474 ns en long track. Pour un IPF ou un HFE dont les pistes n'ont pas toutes la même longueur, la piste la plus longue fixe le plafond. Le plafond reste à 470 ns quand l'application ne connaît pas la cellule que gw écrira (format saisi à la main et inconnu, image calibrée sans format qui n'est ni un ADF, ni un IPF, ni un HFE dont la longueur des pistes se lit dans le fichier ; un HFE v3 garde 470 ns), et pour une calibration rapide lancée depuis la carte « Calibrer le lecteur », sans image. Les cylindres où la référence elle-même dépasse la borne ne déclenchent pas ce plafond, mais le suivent quand il est porté. La référence, le niveau seul, la courbe d'un refus et toute calibration complète restent à la borne. Au-delà de 400 ns, ou de la borne réglée plus haut, le contrôle après écriture est imposé. Une borne réglée sous 400 ns n'est jamais relevée : elle borne alors la courbe de la disquette. Aucune mesure n'a encore demandé plus de 470 ns : entre 471 et 500 ns, la règle repose sur une simulation du décodage.
- **Conseil de relever la borne.** Quand une courbe adaptée atteint la borne, le journal et la fenêtre de décision ne conseillent de la relever que jusqu'au plafond de l'image, 470 ns au plus (« la borne se règle jusqu'à 454 ns » pour un long track de 110 000 cellules), et ne conseillent rien quand la borne est déjà à ce plafond ou au-dessus.
- **Courbes existantes.** Changer la borne ne recalcule aucune courbe : l'écriture applique leurs valeurs telles quelles. Chaque courbe garde la borne de son propre calcul (voir le paragraphe « Borne enregistrée » de [Bilan et enregistrement](#bilan-et-enregistrement)). Seule la calibration rapide ramène à la borne actuelle une référence qui la dépasse (voir [Courbe appliquée et historique](Calibration-détails-techniques#courbe-appliquée-et-historique)).

## Calibration complète

### Préchauffage

Après l'avertissement, avant la première passe de mesure, l'application préchauffe le lecteur. Elle relit en boucle les cylindres de test, sur les deux têtes, avec `gw read --revs=3` vers `precomp-warmup.scp`, sans rien écrire. Les options de lecteur des relectures (flippy, densel, fake index) sont reprises.

- **Durée.** Champ « Durée du préchauffage » de l'onglet « Écriture », enregistré dans la configuration : 5 min par défaut, de 0 à 30 min, décimales admises ; 0 supprime le préchauffage. La case « Préchauffer le lecteur avant la calibration complète (…) », de l'onglet « Écriture » ou de la carte « Calibrer le lecteur », le désactive pour la calibration complète. Une valeur illisible donne 5 min, une valeur hors de la plage est ramenée à la limite la plus proche, avec une ligne de journal dans les deux cas (voir [Régler la durée du préchauffage](Configuration-et-fichiers#régler-la-durée-du-préchauffage)). La même durée sert au préchauffage de l'[écriture lente](Écriture-lente).
- **Activité du lecteur.** Elle est suivie par lecteur et par Greaseweazle. Une commande gw `read`, `write`, `erase`, `clean` ou `rpm` qui a fait tourner le moteur, avec le code 0 ou au moins une piste lue ou écrite, ouvre ou prolonge une série d'activité. Une commande lancée 5 min ou plus après la fin de la précédente ouvre une nouvelle série. Une commande en échec immédiat ne compte pas.
- **Réduction.** Si la dernière commande de la série s'est terminée il y a moins de 5 min, la durée réglée est réduite de celle de la série. Le préchauffage est sauté s'il reste moins d'une minute. Le journal ne parle de durée réduite qu'à partir d'une seconde d'activité. Une pause de moins de 5 min, une fenêtre de décision ou un changement de disquette, compte comme activité.
- **Fin.** Il y a toujours une lecture au moins. Le préchauffage s'arrête à la durée prévue, ou avant une lecture qui la dépasserait de plus de la moitié de la durée moyenne d'une lecture. Le bouton « Passer le préchauffage » l'arrête après la lecture en cours. « Arrêter » interrompt la calibration.
- **Lectures sans aboutir.** Une lecture compte comme un échec si son code est non nul, ou si elle se termine avec le code 0 mais incomplète. Le premier échec est signalé une fois, sans effet sur la calibration. Après 2 échecs de suite, le préchauffage est abrégé et la première passe commence.
- **Durée estimée.** L'avertissement ajoute la durée réglée à celle des passes : c'est une borne haute, le plan réel n'étant calculé qu'après l'avertissement.

Le journal donne l'une des trois premières lignes au début, puis un bilan comme les deux dernières :

```
Préchauffage du lecteur A : 5 min 00 s de lecture sans écriture avant la calibration, pour stabiliser sa température.
Préchauffage du lecteur A sauté : lecteur déjà en activité pendant … (dernière commande terminée il y a …).
Préchauffage du lecteur A désactivé pour cette calibration.
…
Préchauffage du lecteur A terminé : … lecture(s) en …, dont … sans aboutir (sans effet sur la calibration).
Préchauffage du lecteur A arrêté après 2 lectures de suite sans aboutir (Greaseweazle, lecteur ou disquette absent ?) : la calibration commence, sa première commande signalera le défaut s'il persiste.
```

La troisième ligne vient de la case « Préchauffer le lecteur avant la calibration complète (…) » décochée. Sans lecture en échec, le bilan se termine après la durée : `Préchauffage du lecteur A terminé : … lecture(s) en ….` Le libellé de progression a la forme `Préchauffage avant la calibration : … %, reste environ … (lecteur A, lecture …, sans écriture)`.

**Avant la mesure du niveau.** Une calibration rapide qui précède une écriture lente est préchauffée de la même façon, sur ses cylindres de mesure, si la case « Préchauffer le lecteur avant l'écriture lente » est cochée. Le journal le dit : `Préchauffage du lecteur A : … de lecture sans écriture avant la calibration rapide et l'écriture lente, pour que le niveau soit mesuré dans l'état du lecteur au moment de l'écriture.` Lancée seule, la calibration rapide n'est pas préchauffée.

### Passes de mesure

Chaque passe écrit le motif sur les cylindres de test, puis les relit sur trois tours avec `gw read --revs=3`. Les options de lecteur de l'onglet « Écriture » (flippy, densel, fake index) sont reprises. Aucune passe de mesure n'écrit plus de 300 ns ; les valeurs de la courbe, elles, vont jusqu'à la [borne de précompensation](Calibration-détails-techniques#borne-de-précompensation), 400 ns par défaut. Les valeurs de cette section sont celles de la double densité ; la haute densité les divise par deux (voir [Calibration haute densité](Calibration-détails-techniques#calibration-haute-densité)).

L'effacement qui précède l'écriture du motif dépend de la densité :

- **Double densité et long track.** La passe efface d'abord en haute fréquence exactement les pistes qu'elle va écrire, avec `gw erase --hfreq`, puis écrit le motif avec `gw write --no-verify`, sans pré-effacement. Une piste que la passe ne réécrit pas garde son motif. `gw erase` ne reprend que l'option fake index.
- **Haute densité, ou `--densel` réglé.** La passe écrit avec `gw write --pre-erase --no-verify` : chaque piste est effacée juste avant son écriture. `gw erase` ne sait pas régler la broche 2, et l'effacement haute fréquence n'a pas été essayé en haute densité.
- **Toutes les calibrations.** La règle vaut pour chaque passe : mesure, encadrement, mesures complémentaires, vérifications et nouvel essai. Elle vaut aussi pour la calibration rapide, la mesure complète de cette disquette, la carte « Calibrer le lecteur » et la calibration B.

Le motif est ainsi écrit dans les mêmes conditions que l'image. Le calcul 12.8.2 de la double densité vient de ce changement : le motif était auparavant écrit après un pré-effacement en continu.

Le calcul 12.9 ajoute, avant la première passe de mesure, un **conditionnement** du lecteur : effacement haute fréquence puis écriture du motif sur tous les cylindres de la passe, sans relecture, une fois par calibration. La première écriture longue qui suit le préchauffage en lecture seule s'écarte de quelques nanosecondes sur les premiers cylindres (mesuré : +5 ns de c0 à c19, éteint vers c64) ; écrite avant les passes, cette écriture absorbe le transitoire. Environ 2 minutes réelles, 3 annoncées. Ligne « Calibration : conditionnement du lecteur … avant la première passe de mesure ».

La mesure de la courbe suit ces règles :

- **Trois passes de mesure** écrivent les cylindres de test à 0, 30 et 100 ns en standard et, depuis le calcul 12.10, à 0, 60 et 200 ns en long track, le double des niveaux du standard (0, 30 et 100 ns pour toute la double densité au calcul 12.9 ; 0, 100 et 200 ns jusqu'au calcul 12.8.2 ; 0, 50 et 100 ns en haute densité). En long track, cellule de 1,89 µs, le besoin vaut 1,4 à 1,7 fois celui du standard : aux niveaux du standard, tous les cylindres dépassaient 100 ns, aucun zéro n'était encadré par deux niveaux mesurés, le décalage commun de l'écriture de vérification n'était pas évaluable et toute la courbe venait d'extrapolations et d'encadrements. Le journal nomme les niveaux de chaque passe. À partir de 6 cylindres de test, les niveaux sont répartis par cylindre en carré latin : chaque passe écrit les trois niveaux, et chaque cylindre reçoit chaque niveau une fois en trois passes. L'écart propre à chaque passe d'écriture, de l'ordre de ±2 ns, est estimé par face, avec une ordonnée par cylindre, une pente commune et des décalages de somme nulle, puis retiré des mesures avant le calcul des zéros : la ligne « décalage propre à chaque passe de mesure … » le donne. La part commune aux trois passes ne se mesure pas et reste dans le niveau de la courbe. L'analyse mesure le décalage résiduel, signé : positif, la précompensation est insuffisante ; négatif, excessive.
- **Valeur par cylindre.** Le zéro est interpolé entre les deux mesures de signes opposés qui l'encadrent, avec la pente locale. Faute d'encadrement, il est extrapolé depuis les deux mesures les plus proches de zéro, avec la pente locale si elle est nettement négative, sinon la pente commune (médiane des pentes nettement négatives, −2 à défaut). Une mesure dont le décalage reste dans deux erreurs-types de zéro compte comme encadrée. Le zéro est borné entre 0 ns et la borne ; hors de ces limites, la valeur est « plafonnée ».
- **Passe d'encadrement.** Un cylindre encore sous-compensé au niveau maximal des passes de mesure (100 ns ; 200 ns en long track) est écrit à son estimation plus 80 ns, au moins 40 ns au-dessus de sa plus forte valeur mesurée et sans dépasser 300 ns, puis remesuré. Une valeur qui reste extrapolée reçoit une incertitude élargie de 25 % de la distance extrapolée. Un cylindre encore sous-compensé à 300 ns garde le zéro extrapolé de ses mesures : voir [Besoin au-delà de 300 ns](Calibration-détails-techniques#besoin-au-delà-de-300-ns).
- **Mesures complémentaires** (test standard). Une chute du besoin de plus de 15 ns et de trois incertitudes entre deux cylindres testés voisins ajoute les cylindres situés entre les deux, et ceux situés deux crans avant et après. Une estimation éloignée d'une courbe provisoire de plus de 15 ns et de trois incertitudes ajoute les cylindres à 1, 2 et 4 crans de part et d'autre. La passe A écrit chaque cylindre ajouté à la valeur interpolée entre ses voisins testés, la passe B de l'autre côté du zéro attendu, à 15 ns au moins. Elles distinguent une marche, une rampe ou un point isolé, dans la limite de 2 zones et 30 cylindres.
- **Dent locale du besoin** (calcul 12.9). Un lecteur peut demander quelques nanosecondes de moins à un cylindre, le besoin remontant ensuite. Quand les trois passes montrent, entre deux cylindres voisins, une baisse d'au moins 5 ns en moyenne et d'au moins 2,5 ns à chaque passe, qui persiste au cylindre suivant, la courbe y admet une rupture supplémentaire, deux au plus par courbe, au lieu de lisser un palier. La vérification doit la confirmer par une baisse d'au moins 2,5 ns entre les zéros mesurés ; sinon la dent est retirée et la courbe lissée. Lignes « Dent locale du besoin entre c… et c… », puis « Dent … confirmée par la vérification 1 ».
- **Points isolés.** Sur des mesures denses, un cylindre est écarté s'il s'éloigne de ses voisins, jusqu'à 3 de part et d'autre, de plus de 15 ns et de quatre incertitudes, alors que ces voisins s'accordent. Au plus 10 % des points, et 4, sont écartés, jamais le premier ni le dernier cylindre mesuré. Un point isolé ne compte pas pour la convergence.

Avec le conditionnement, une piste reçoit au plus 10 écritures du motif en test standard, 8 en test fin et 11 pour la mesure complète d'une disquette (6, 8 et 10 en haute densité, au calcul 12.7). Le [nouvel essai](#nouvel-essai-des-cylindres-non-convergés) est compté à part dans ce maximum, et ne réécrit jamais une piste déjà écrite ce nombre de fois. L'avertissement annonce l'estimation de départ, 5 passes (trois de mesure, deux de vérification), l'écriture de conditionnement et le maximum ; sa durée estimée comprend le préchauffage et l'effacement, estimé à 0,37 s par piste et par passe. Une ligne donne ce que le nouvel essai peut ajouter. La barre de progression corrige ensuite le temps restant avec la durée des passes déjà faites.

### Contrôle de surface de la première passe

La relecture de la première passe de mesure, motif écrit à 0 ns sur 3 tours, sert aussi à contrôler la disquette de calibration et le lecteur. Le contrôle n'écrit rien de plus. Il a lieu une fois par disquette, dans toute calibration complète, calibration B comprise. La calibration rapide a le sien, sur ses seuls cylindres mesurés (voir [Contrôle de surface de la calibration rapide](#contrôle-de-surface-de-la-calibration-rapide)). Il lit pour chaque tour les trous de signal (intervalles d'au moins 20 µs), les intervalles hors classe, le nombre de flux et la durée du tour. Tous ses seuils sont provisoires : ils viennent d'un SCP réel sain et de défauts simulés. Ses comptes ne suivent pas le calcul des « Erreurs » de l'onglet « Qualité & alignement » : il compte encore le premier intervalle de la relecture et le raccord d'écriture près de l'index. Ses seuils ont été réglés avec ce comptage (voir [Analyse d'une piste](Qualité-et-alignement#analyse-dune-piste)).

**Piste défectueuse.** Une piste testée est défectueuse pour l'une de ces raisons, que le journal et la fenêtre nomment :

| Raison | Règle |
|---|---|
| « illisible » | Piste absente de la relecture, ou aucun tour au décalage mesurable. |
| « trous de signal » | Trous de signal dans au moins 2 tours sur 3. |
| « intervalles hors classe » | Médiane des hors classe par tour supérieure à max(20 ; médiane de la face + 10 × max(1 ; MAD)), le MAD étant l'écart absolu médian normalisé (× 1,4826) des pistes jugées. Une piste dont le décalage résiduel dépasse 300 ns n'est pas jugée sur ce critère : ses hors classe ne dépendent plus alors que du décalage. Le journal la liste parmi les « non jugés sur les hors classe ». |
| « lecture différente d'un tour à l'autre » | Écart maximal du nombre de flux entre les tours supérieur à max(10 ; médiane de la face + 10 × max(1 ; MAD)). |

Une piste dont 1 ou 2 tours seulement sont mesurables est seulement notée « lecture partielle ». Le seuil de 20 hors classe par tour est la borne CRITIQUE de « Qualité & alignement ».

**Face douteuse.** Une face est douteuse si ses pistes défectueuses sont au moins max(2 ; ⌈10 % des cylindres testés⌉), si 3 cylindres testés consécutifs sont défectueux, ou si la médiane des hors classe de la face dépasse 20 sur au moins 3 pistes jugées (« hors classe sur toute la face »). Des pistes défectueuses sur une face qui n'est pas douteuse forment un défaut ponctuel, seulement noté au journal.

**Vitesse et densité.** Pour chaque piste, la médiane des tours donne la durée du tour et le nombre de flux. La durée attendue vaut 60 000 / tr/min ms, soit 200 ms à 300 tr/min, la vitesse de toutes les familles calibrables. Le nombre de flux attendu vaut 0,375 fois les cellules par piste du motif : le motif MFM pseudo-aléatoire porte en moyenne 0,75 transition par bit de donnée, soit par 2 cellules. Une piste est hors tolérance au-delà de 10 % d'écart. Un tour sans durée mesurée n'est pas jugé. En calibration, la cellule mesurée vaut la durée du tour divisée par les cellules du motif : la durée du tour donne donc la vitesse du lecteur, et le nombre de flux la densité relue. Sur une disquette double densité saine, par exemple, le tour dure de 199,94 à 199,98 ms et le nombre de flux va de 99,92 à 100,72 % de l'attendu.

**Défaut grossier.** Une face suffit : au moins max(1 ; ⌈50 % des cylindres testés⌉) pistes défectueuses, une face sans aucun tour mesurable comprise, ou une durée de tour ou un nombre de flux hors tolérance sur au moins max(1 ; ⌈50 % des pistes mesurées⌉). Le défaut grossier ouvre la fenêtre « Contrôle de surface ». Une disquette douteuse sans défaut grossier n'ouvre pas de fenêtre pendant la calibration : elle donne à la fin la réserve « support : … », qui ouvre la fenêtre de décision. Un défaut de durée du tour, sans face douteuse, est attribué au lecteur, même si la densité relue s'écarte aussi : la fenêtre ne propose pas « Changer de disquette », et la réserve qui en reste après « Continuer » n'est pas liée au support.

**Haute densité.** Les hors classe ne sont plus jugés au-delà de 150 ns de décalage. Un décalage de plus de 0,2 cellule, soit 200 ns pour 200 000 cellules par piste et 197 ns pour un ADF haute densité, est signalé par la ligne `Haute densité : décalage de plus de … ns à la première passe …`.

Le journal donne toujours une ligne de synthèse, face par face, puis, si la durée des tours est connue, la ligne de la vitesse et de la densité, et le verdict s'il y a un défaut (valeurs données à titre d'exemple) :

```
Contrôle de surface (passe 1, motif écrit sans précompensation) : face 0 : 9 cylindres, 0 défectueux, trous de signal dans 0 tour(s) sur 27, hors classe 0 par tour en médiane (seuil 20), écart du nombre de flux entre tours jusqu'à 0 (seuil 10) ; face 1 : 9 cylindres, 5 défectueux (…), … ; contrôle partiel en test standard, cylindres de test seulement.
Contrôle de vitesse et de densité (passe 1) : face 0 : tour de 199,97 ms en médiane (200 ms attendues), flux à 100,0 % du motif ; face 1 : …
Contrôle de surface : disquette de calibration douteuse (face 1 : 5 piste(s) défectueuse(s) sur 9) : décision demandée.
```

Pour chaque face, la ligne de synthèse donne les cylindres testés, les pistes défectueuses et leurs raisons, les tours avec trous de signal sur les tours relus, la médiane des hors classe et son seuil, l'écart maximal du nombre de flux et son seuil, puis, s'il y a lieu, les pistes non jugées sur les hors classe et les lectures partielles.

Après « Continuer » dans la fenêtre, le bilan note `Contrôle de surface de la première passe : disquette jugée douteuse (…), calibration poursuivie à votre demande : la courbe peut refléter ce support plutôt que le lecteur.` La réserve correspondante ne s'ajoute à la fenêtre de décision que si celle-ci s'ouvre pour une autre raison.

**Cylindre mesuré sur une seule face.** La mesure d'un cylindre de la courbe commune est la moyenne des deux faces. Si une seule face donne une mesure à une passe, elle sert seule : l'écart entre les têtes n'y est pas compensé. La ligne de la passe se termine alors par `, mesurés sans la face … : …`, et le bilan liste ces cylindres.

**Limite.** Le contrôle détecte la perte de signal : trous, bruit, transitions perdues. Une zone qui enregistre autrement sans perdre de signal, par exemple avec 60 ns de décalage de plus sur 10 % du tour, ne fait réagir aucun compteur. Seule la comparaison de deux calibrations peut la révéler (voir [Comparaison de deux calibrations](Calibration-détails-techniques#comparaison-de-deux-calibrations)).

### Ajustement de la courbe

Trois formes croissantes, pondérées par l'incertitude, sont essayées d'abord : linéaire en cylindre, en 1/rayon et en 1/rayon². Le rayon relatif va de 1 au cylindre 0 à 0,625 au dernier cylindre ; sur une 3,5", la piste passe de 39,5 à 24,7 mm du centre. La forme d'écart pondéré le plus faible est retenue.

Si elle n'explique pas les mesures (écart réduit supérieur à 4, avec au moins quatre cylindres mesurés), une courbe **monotone par segments** est essayée. Elle admet au plus deux changements de sens : montée, descente, remontée. Un changement de sens n'est retenu que si la chute atteint 15 ns et 3·√2 fois l'incertitude médiane, s'il améliore l'ajustement plus que sa pénalité, et s'il repose sur des cylindres encadrés. Sinon, les mesures lissées sont interpolées de façon monotone (« monotone interpolée »), ce qui est aussi le cas si le module d'ajustement par segments n'a pas pu être compilé.

La courbe donne une valeur entière, de 0 ns à la borne, pour chaque cylindre de l'image. Le profil `--precomp` contient une entrée à chaque changement de valeur. Un zéro extrapolé incertain au-delà de 300 ns est d'abord combiné avec la tendance de la courbe (voir [Besoin au-delà de 300 ns](Calibration-détails-techniques#besoin-au-delà-de-300-ns)).

### Vérification

Une passe écrit le profil obtenu et mesure le résidu. Chaque mesure de vérification devient un point de plus, et l'estimation est recalculée. La tolérance d'un cylindre est de 4 ns, élargie à trois erreurs-types quand sa mesure est plus bruitée. Un résidu hors tolérance n'est retenu que s'il traduit un écart réel de la courbe, selon la règle ci-dessous. Aux cylindres retenus, points isolés exceptés, la courbe est corrigée localement, sans traverser un changement de sens. La calibration fait deux vérifications au plus : seule la première peut corriger la courbe, la seconde sert au bilan. Un [nouvel essai](#nouvel-essai-des-cylindres-non-convergés) ciblé peut suivre, une fois, quand des cylindres restent non convergés. Après elle, seules les zones non reproductibles sont encore ramenées à leur valeur retenue, sans nouvelle écriture (voir [Zone non reproductible](Calibration-détails-techniques#zone-non-reproductible)). Cette seconde passe réécrit les cylindres dont la valeur a changé d'au moins 1 ns, ainsi que des témoins de dérive (voir [Dérive du lecteur entre deux vérifications](Calibration-détails-techniques#dérive-du-lecteur-entre-deux-vérifications)).

**Décalage commun de l'écriture de vérification** (calcul 12.9). Chaque commande d'écriture décale de quelques nanosecondes tous les cylindres qu'elle écrit : d'une écriture à l'autre du même lecteur, de −3 à +4 ns ont été mesurés. À chaque vérification complète, par tête et par commande, ce décalage est estimé par la médiane des résidus des cylindres dont la valeur écrite ne dépasse pas le niveau maximal des passes de mesure (100 ns en standard, 200 ns en long track) et dont le zéro est interpolé entre deux niveaux mesurés, hors points isolés et limites physiques. Il est retiré de tous les résidus de la tête, avant le jugement, le réajustement de la courbe et les cibles du nouvel essai, quand quatre conditions sont réunies : au moins 9 cylindres retenus ; un décalage au-delà de deux erreurs-types (1,2533 × max(1 ; 1,4826 MAD) / √n) ; au plus 8 ns ; le même ailleurs sur la piste, soit 2,5 ns d'écart au plus entre la médiane des cylindres retenus et celle des autres cylindres vérifiés, et entre les deux moitiés de la piste. Sinon il est seulement consigné : « dans le bruit », « au-delà de 8 ns », « non commun à toute l'écriture » ou « non évalué ». La courbe n'est pas déplacée. La ligne « Résidu après vérification » reste brute et rappelle le décalage retiré ; la dérive mesurée par les témoins entre deux vérifications est donnée en différence avec lui. Un lecteur dont presque tous les cylindres dépassent ce niveau n'a pas ce retrait ; ses cylindres au-delà du niveau relèvent de l'erreur de modèle ci-dessous.

#### Erreur de modèle aux forts besoins

Au-delà du niveau maximal des passes de mesure, le zéro d'un cylindre est extrapolé ou encadré. Sur un lecteur à fort besoin, le résidu de la première vérification peut suivre la valeur écrite : calibration du 01/11/2026 et essai du 02/11/2026 sur un lecteur réel, pente de −0,045 ns de résidu par ns écrit de 100 à 215 ns sur une tête, rien sur l'autre, soit environ 3 ns de surcompensation aux cylindres intérieurs, sous la tolérance cylindre par cylindre et classés écarts locaux isolés par le jugement des résidus, donc jamais corrigés.

Depuis le calcul 12.10, à chaque vérification complète, après le décalage commun, la pente du résidu jugé (décalage commun retiré) en fonction de la valeur écrite est estimée par tête, sur les cylindres vérifiés écrits au-delà du niveau maximal des passes, hors points isolés et limites physiques (les mêmes exclusions que pour le décalage commun) :

- **Estimateur.** Pente de Theil-Sen, médiane des pentes par paires de cylindres. Niveau : médiane de résidu − B × (valeur écrite − niveau maximal). Incertitude : 1,2533 × max(1 ; 1,4826 MAD des résidus à la droite) / √(somme des carrés des écarts de valeur écrite).
- **Pente établie.** Il faut au moins 10 cylindres, |B| ≥ 0,02 ns/ns et |B| > 2,5 erreurs-types. Sinon la pente est « dans le bruit ou négligeable », ou les cylindres trop peu nombreux, et rien ne change.
- **Cylindres corrigés.** Ceux dont le résidu de la droite dépasse 2 ns en valeur absolue rejoignent les [écarts retenus](#écarts-retenus-et-écarts-locaux) du jugement des résidus, même dans leur tolérance, et quittent les écarts locaux isolés : ils sont corrigés à leur zéro mesuré, puis réécrits et relus par la vérification suivante, comme toute correction. Une pente établie sans cylindre au-delà de 2 ns ne corrige rien.
- **Barème.** Double densité seulement, long track et mesure complète de cette disquette compris. Sans cylindre écrit au-delà du niveau mesuré, rien ne change.

Le seuil de 2,5 erreurs-types vient du banc de la 12.10 : à 2, une réponse linéaire bruitée sans erreur de modèle passait le critère environ une fois sur vingt (2,0 à 2,4) ; à 3, un fort besoin extrapolé au-delà de 300 ns perdait sa correction (2,7) ; les cas réels mesurés vont de 3,8 à 7 erreurs-types. Le journal donne, par tête, l'une de ces lignes (valeurs données à titre d'exemple) :

```
Vérification 1 : erreur de modèle aux forts besoins : au-delà de 100 ns écrits, le résidu suit la valeur écrite, pente -0,045 ns/ns (incertitude 0,006, 32 cylindres), de -0,3 ns à -5,2 ns d'une extrémité à l'autre (103 à 215 ns écrits) : 14 cylindre(s) corrigé(s) à leur zéro mesuré, même dans la tolérance (c61, c62, …).
Vérification 1 : pente du résidu avec la valeur écrite au-delà de 100 ns : 0,021 ns/ns (incertitude 0,006, 30 cylindres), établie mais sans résidu de la droite au-delà de 2 ns : aucune correction.
Vérification 1 : pas d'erreur de modèle aux forts besoins : pente du résidu avec la valeur écrite 0,004 ns/ns (incertitude 0,007, 28 cylindres au-delà de 100 ns écrits), dans le bruit ou négligeable.
```

Avec moins de 10 cylindres au-delà du niveau, aucune ligne n'apparaît.

#### Écarts retenus et écarts locaux

Sur les 80 cylindres vérifiés d'un test fin, le bruit de mesure suffit souvent à en placer quelques-uns hors tolérance. Comparer chaque résidu à sa tolérance conclurait donc souvent à une non-convergence, même quand la courbe reste la même d'une calibration à l'autre. La vérification juge plutôt les résidus d'après le bruit de la disquette et le voisinage de chaque cylindre.

- **Cylindres jugés.** Tous les cylindres vérifiés, sauf les points isolés, les cylindres non reproductibles, ceux d'une zone non reproductible et les limites physiques : courbe à la borne encore sous-compensée, ou à 0 ns encore sur-compensée.
- **Voisinage.** Les cylindres jugés situés à 2 cylindres au plus, le cylindre compris, soit 5 au plus. Il est tronqué, jamais décalé, en bout de piste et près d'un cylindre non jugé. Un cylindre non reproductible, ou d'une zone non reproductible, voisin compte pourtant comme cylindre vérifié pour la première règle ci-dessous, mais pas dans les moyennes.
- **Bruit σ.** L'écart-type robuste (écart absolu médian) des différences de résidu entre cylindres jugés consécutifs, distants de 2 au plus et dans le même segment de la courbe. Il faut au moins 10 différences. Sinon, la règle d'origine s'applique à toute la courbe : tout résidu hors tolérance est retenu.
- **Écart.** Des cylindres jugés consécutifs, distants de 2 au plus, hors tolérance et de même signe, forment un seul écart, même de part et d'autre d'un bord de segment. Un seul verdict vaut pour tous ses cylindres.

Avec T(n) = max(4 ns ; 3σ/√n) et H = max(12 ns ; 6σ), un écart est retenu dans l'un de ces cas :

- l'un de ses cylindres a moins de 2 autres cylindres jugés dans son voisinage : être hors tolérance suffit alors ;
- la moyenne des résidus du voisinage de l'un de ses cylindres dépasse T(n), n étant la taille de ce voisinage ;
- l'un de ses résidus dépasse H ;
- il compte au moins 3 cylindres, ou 2 en bord de piste ou de segment, et la moyenne de ses résidus dépasse T(longueur de l'écart) ;
- il compte 2 cylindres dont la moyenne dépasse H/√2, soit 8,5 ns quand le bruit est faible.

Un écart est en bord quand, d'un côté au moins, aucun cylindre jugé du même segment ne se trouve à 2 cylindres au plus : bout de piste, changement de sens ou cylindre au plafond. Les seuils de 4, 12 et 8,5 ns ne montent que si le bruit est fort. En test standard, les cylindres espacés de 10 gardent la règle d'origine ; seuls ceux des mesures complémentaires, rapprochés, peuvent être jugés sur le bruit.

Les autres écarts sont des **écarts locaux** : le journal les liste sous « Écarts locaux non retenus », la courbe n'est pas corrigée et la calibration reste convergée.

**Réajustement d'une courbe par segments.** Près d'un changement de sens, les mesures des passes à valeur unique et celles de la vérification, écrite avec le profil complet, peuvent différer bien au-delà de leur incertitude. Une simple correction locale transforme alors le sommet et ses voisins en palier. Sur un lecteur long track réel dont le besoin chute entre c45 et c46, les versions antérieures à la 12.3 aboutissaient ainsi à un palier d'environ 193 ns de c40 à c45 sur la tête 0, sans jamais converger.

Quand la courbe comporte un changement de sens et que des écarts sont retenus, la vérification calcule donc pour chaque cylindre relu son zéro local : la précompensation écrite moins le résidu divisé par la pente commune, borné entre 0 ns et la borne. Avec au moins quatre zéros, points isolés exclus, la courbe par segments est réajustée sur ces seuls zéros, et ses changements de sens peuvent se déplacer. Un cylindre sans écart retenu garde alors sa valeur écrite, un cylindre à écart retenu prend son zéro mesuré. Le journal l'indique par `Vérification : … cylindre(s) hors tolérance, courbe réajustée sur les zéros mesurés par la vérification (…) : …`. Si le réajustement ne retrouve aucun changement de sens, la correction locale s'applique.

#### Dérive du lecteur entre deux vérifications

D'une vérification à l'autre, le lecteur peut dériver, par exemple avec la température ou le contact de la tête. Tous les résidus relus bougent alors d'une même quantité, et des cylindres bien corrigés paraîtraient non convergés. Pour mesurer cette dérive, la seconde vérification réécrit et relit aussi des **témoins de dérive** : des cylindres non modifiés, réécrits à leur valeur inchangée.

- **Choix des témoins.** Les candidats sont les cylindres relus par la première vérification dont la valeur n'a pas changé, hors points isolés et hors cylindres à 0 ns ou à la borne. Ils sont choisis sans regarder leur résidu, régulièrement répartis, jusqu'à 10 par courbe : la courbe commune, ou chaque courbe par tête en écriture lente. Ils sont pris parmi les cylindres qu'une écriture de plus ne porte pas au-delà du nombre maximal d'écritures qu'atteint une piste de la calibration, seconde vérification des cylindres corrigés comprise. S'il en reste moins que le minimum ci-dessous, tous les candidats sont admis.
- **Minimum.** Il faut 6 témoins, ou 4 en test standard sans mesures complémentaires. Avec moins de candidats, la seconde vérification n'en relit aucun.
- **Mesure.** Pour chaque témoin, l'écart est son résidu relu moins celui de la première vérification. La dérive D est la médiane de ces écarts, en ns de décalage. Leur dispersion S est leur écart-type robuste (1,4826 fois l'écart absolu médian), comptée au moins 1 ns dans les calculs ; le journal affiche la valeur mesurée, ou « moins de 1 ns ». L'incertitude de D vaut 1,2533 × S / √(nombre de témoins). Il faut au moins le minimum de témoins relus ; un témoin illisible à la seconde vérification garde sa première mesure et ne compte pas.
- **Jugement.** Quand D est mesurée, les cylindres corrigés relus sont jugés sur leur résidu moins D. Les témoins sont jugés sur leur première mesure, résidu et tolérance compris : leur relecture ne sert qu'à mesurer D. Seuls les témoins d'un écart systématique (voir [Cylindres non reproductibles](Calibration-détails-techniques#cylindres-non-reproductibles)) sont jugés sur leur relecture moins D. Sans dérive mesurée, les résidus relus sont jugés tels quels, et les témoins sur leur première mesure.
- **Dérive forte.** Une dérive de plus de 8 ns de décalage, deux fois la tolérance de 4 ns, reste retirée du jugement. Elle ouvre pourtant la fenêtre de décision avec la raison « dérive du lecteur de … ns entre deux vérifications (lecteur ou support instable ?) ».

Le journal donne la dérive avant le bruit de mesure. La phrase « Le besoin de précompensation était plus élevé de … ns à la dernière vérification. », ou « plus faible », traduit D en précompensation, en la divisant par la pente commune ; elle manque quand cet équivalent arrondi est nul. L'écart des cylindres corrigés à leur prédiction est la médiane, pour chaque cylindre corrigé hors non reproductibles, de la variation de son résidu moins celle que prévoit la pente commune. Proche de D, il indique que les corrections ont agi comme prévu ; nettement différent, que ces cylindres n'ont pas répondu comme la pente le prévoyait. Exemple en test fin, courbe commune :

```
Calibration : passe de vérification 2/2 ciblée sur les cylindres modifiés : 41-47
Calibration : témoins de dérive, réécrits à leur valeur inchangée et relus pour mesurer l'écart du lecteur entre deux vérifications : 3,10,18,25,32,40,54,61,69,76
…
Dérive du lecteur entre les deux vérifications : +3,1 ± 0,7 ns de décalage commun sur 10 cylindres témoins (dispersion 1,8 ns). Le besoin de précompensation était plus élevé de 1,6 ns à la dernière vérification. Écart des cylindres corrigés à leur prédiction, dérive comprise : +3,6 ns en médiane sur 6. Les résidus des cylindres relus à la dernière vérification sont jugés sans ce décalage ; les témoins, inchangés, sur leur mesure précédente, sauf ceux d'un écart systématique, jugés sur leur relecture.
Cylindres non reproductibles d'une vérification à l'autre (zéro estimé à la pente commune par la vérification précédente, puis par la dernière, dérive retirée) : c44 (152,3 puis 141 ns). Ils ne comptent pas pour la convergence ; une nouvelle calibration peut leur donner une autre valeur.
```

Sans dérive mesurée, l'une de ces lignes remplace celle de la dérive :

- `Dérive du lecteur non mesurée : … témoin(s) exploitable(s) sur …, … au moins nécessaires ; résidus jugés sans correction de dérive, témoins sur leur mesure précédente.` : trop de témoins illisibles à la seconde vérification ;
- `Dérive du lecteur non mesurée : … cylindre(s) non modifié(s) disponible(s) comme témoins, … au moins nécessaires ; résidus jugés sans correction de dérive.` : trop peu de candidats, aucun témoin relu.

Aucune de ces lignes n'apparaît quand la première vérification n'a pas changé la courbe : il n'y a alors pas de seconde vérification.

#### Cylindres non reproductibles

Un cylindre dont la mesure change d'une vérification à l'autre sans rapport avec sa correction ne renseigne pas sur la courbe. Quand la dérive est mesurée, la seconde vérification le met à part ; sans dérive mesurée, aucun cylindre n'est mis à part. La limite L vaut max(12 ns ; 4 S) : trois fois la tolérance de 4 ns, ou quatre fois la dispersion des témoins si elle est plus forte.

- **Cylindre corrigé.** Sa variation de résidu, dérive retirée, est comparée à la variation prévue : la pente commune multipliée par le changement de sa valeur écrite. Il est candidat si elle part à l'inverse de la variation prévue de plus de L, ou si elle la dépasse entière de plus de L alors que son résidu relu, dérive retirée, reste hors de sa tolérance. Un cylindre d'une zone non reproductible n'est jamais candidat (voir [Zone non reproductible](Calibration-détails-techniques#zone-non-reproductible)). Une correction sans effet, ou plus faible que prévu, n'est pas candidate : le cylindre est jugé normalement et reste non convergé si son écart est retenu.
- **Témoin.** Il est candidat si son écart s'éloigne de D de plus de L.
- **Écart systématique.** Des candidats voisins dont l'écart à la prévision va dans le même sens forment une suite. Sont voisins deux candidats distants de 2 cylindres au plus, ou consécutifs parmi les cylindres relus aux deux vérifications, ce qui compte en test standard. Une suite d'au moins 3 candidats traduit un vrai écart régional : ses cylindres sont jugés normalement, sur leur relecture moins D, témoins compris.
- **Non reproductible.** Un candidat isolé, ou une suite de 2, est non reproductible. Il ne compte ni dans le bruit, ni dans les moyennes, ni pour la convergence, et n'est pas une raison de la fenêtre de décision. La nouvelle mesure d'un cylindre corrigé entre pourtant dans son estimation, comme toute mesure de vérification : elle peut le faire signaler comme éloigné de la courbe. Le journal le liste avec ses deux zéros, estimés à la pente commune : celui de la première vérification, puis celui de la seconde, dérive retirée.

Un cylindre à la borne encore sous-compensé, ou à 0 ns encore sur-compensé, est classé au plafond ou au plancher avant ce test.

#### Zone non reproductible

Sur certaines zones, les deux vérifications se contredisent : la première demande moins de précompensation que la valeur écrite, la seconde, après la correction, davantage, ou l'inverse. Après la seconde vérification, ces cylindres sont ramenés à une valeur retenue, sans nouvelle passe d'écriture.

- **Candidat.** Un cylindre corrigé de p1 à p2, hors point isolé. Soit r1 son résidu à la première vérification, et r2' son résidu à la seconde, moins la dérive D si elle est mesurée. Il est candidat si r2' est hors de sa tolérance du côté de p1, et si r1 est soit hors de sa tolérance du côté de p2, soit dans sa tolérance, quel que soit son signe. Ce second cas couvre un cylindre déplacé avec ses voisins par la correction, sans que la première vérification l'ait demandé.
- **Valeur retenue.** Les zéros des deux vérifications sont z1 = p1 − r1 / k et z2 = p2 − r2' / k, avec la pente commune k, ou −2 si elle n'est pas inférieure à −0,2. La valeur retenue est la médiane de z1, z2 et de l'estimation des seules passes de mesure, encadrement et mesures complémentaires compris, avant toute vérification et sans la tendance de la courbe. Sans cette estimation, c'est la moyenne de z1 et z2. Elle est bornée entre p1 et p2, arrondie, puis bornée entre 0 ns et la borne.
- **Écart entre les vérifications.** E = |z2 − z1|, en ns de précompensation. Un candidat dont E ne dépasse pas la tolérance de la première vérification, convertie en ns de précompensation par la même pente k, est en accord (2 ns si la conversion échoue).
- **Zone.** Une suite de candidats voisins, distants de 2 cylindres au plus ou consécutifs parmi les cylindres relus, forme une zone si l'un au moins de ses candidats n'est pas en accord. La suite entre alors en entier, candidats en accord compris, quelle que soit sa longueur. Une suite dont tous les candidats sont en accord, un cylindre isolé le plus souvent, n'est pas une zone : ses cylindres suivent les règles précédentes et gardent leur résidu.
- **Courbe.** Les cylindres vérifiés hors zone sont des points fixes. La valeur visée d'un cylindre de la zone est bornée par ses voisins fixes du même segment, dans le sens du segment. La courbe reçoit ensuite une correction locale par segments, monotonie conservée, et un nouveau profil. Un cylindre fixe déplacé malgré tout, en test standard surtout, est signalé : `Cylindres vérifiés … déplacés par le lissage croissant de la courbe autour de la zone non reproductible, sans nouvelle mesure : leur résidu n'est pas enregistré avec la courbe.`
- **Jugement.** Les cylindres de la zone sont hors du jugement de convergence. Ils ne comptent ni dans le bruit ni dans les moyennes, mais comptent comme voisins vérifiés pour la règle des cylindres épars. Un cylindre au plafond ou au plancher, d'après la valeur écrite à la dernière vérification, est classé comme tel et non dans la zone. Une contradiction n'est jamais classée non reproductible.

Le journal donne une ligne par courbe, après celle de la dérive :

```
Zone non reproductible d'une vérification à l'autre aux cylindres … : les deux vérifications placent le besoin de part et d'autre de la valeur écrite. La courbe y prend la médiane des passes de mesure et des deux vérifications, dans l'intervalle des deux valeurs écrites et sans dépasser les cylindres vérifiés voisins (écart entre les vérifications jusqu'à … ns de précompensation).
```

La fenêtre de décision s'ouvre si le plus grand écart E de la zone dépasse 12 ns, avec la raison « vérifications contradictoires aux cylindres … (écart jusqu'à … ns : lecteur ou support instable ?) ». Elle s'ouvre aussi, quel que soit l'écart, quand la dérive n'a pas été mesurée : sans témoins, une dérive entre les deux vérifications ne se distingue pas d'une contradiction. Dans les deux cas, ces cylindres ne rendent pas la calibration non convergée.

La courbe enregistre la liste des cylindres de la zone, sans leur résidu : aucune mesure n'a été faite à la valeur retenue. Le tableau de la fenêtre « Courbe » les marque « zone non reproductible », et la calibration rapide ne les choisit pas comme cylindres de niveau (voir [Cylindres de mesure](Calibration-détails-techniques#cylindres-de-mesure)).

#### Nouvel essai des cylindres non convergés

Après la dernière vérification, chaque unité, courbe commune ou tête en écriture lente, qui garde des cylindres non convergés reçoit **une seule** passe de vérification de plus, sans nouvelle correction ensuite. La règle vaut pour la calibration B de « Refaire sur une autre disquette ».

- **Causes exclues pour toute l'unité** : disquette douteuse au contrôle de surface, dérive forte (au-delà de deux tolérances), dérive non retirée faute de témoins, zone non reproductible, cylindres non reproductibles.
- **Causes exclues pour un cylindre** : valeur visée au plafond ou au plancher, piste déjà écrite le nombre maximal de fois annoncé par l'avertissement. Depuis le calcul 12.9, ce maximum compte le nouvel essai à part (8 écritures en test fin, 10 en test standard, 11 pour la mesure complète) : un cylindre mesuré par la passe d'encadrement y a droit. Un cylindre écarté du nouvel essai sans être relu reste non convergé tant qu'il est hors tolérance, même si ses voisins corrigés en feraient un écart local.
- **Cylindres relus** : les cylindres non convergés, leurs voisins immédiats parmi les cylindres testés, les cylindres que la correction modifie et les témoins de dérive.
- **Correction** : tirée de la dernière vérification, la valeur visée étant bornée par les cylindres vérifiés voisins de son segment. Un défaut de vitesse du lecteur seul n'exclut pas le nouvel essai.
- **Jugement** : la dérive se compte depuis le repère de la vérification 1, et seuls les témoins la mesurent. La réserve « dérive » juge le dernier intervalle entre deux vérifications. La surface n'est pas rejugée, et les unités sans nouvel essai ne sont ni réécrites ni rejugées.
- **Correction sans effet** : un cylindre dont le résidu n'a pas bougé, au bruit près, alors que sa valeur écrite a changé, reprend sa valeur d'avant le nouvel essai, en tout ou en partie, et reste non convergé, même si son nouveau voisinage en ferait un écart local. Le rétablissement est abandonné, avec une ligne de journal, si la courbe ne restait pas monotone.
- **Erreur de gw** pendant la passe, ou relevé absent ou illisible : le jugement de la vérification précédente est gardé, et la calibration se termine sans le nouvel essai ; l'écriture qui devait suivre est annulée. « Arrêter » abandonne la calibration.

Le nouvel essai ne change ni le calcul de la courbe ni sa version : 12.10 en double densité, 12.7 en haute densité.

### Bilan et enregistrement

Un cylindre est non convergé quand son écart est retenu à la dernière vérification, nouvel essai compris, ou quand celle-ci n'a pas pu le relire. Un seul cylindre non convergé suffit pour que la calibration soit enregistrée comme non convergée ; l'application affiche alors « NON CONVERGÉE : voir le journal et la fenêtre Courbe. » en tête de la ligne de calibration de l'onglet « Écriture » et, quand il donne le bilan, du texte gris sous l'image. Le journal signale les cylindres non convergés, au plafond (encore sous-compensés à la borne) ou au plancher (encore sur-compensés à 0 ns). Il signale aussi les changements de sens retenus, les écarts à la courbe de plus de 15 ns et de trois incertitudes, le besoin au-delà de 300 ns et les valeurs extrapolées ou plafonnées. Les cylindres au plafond ou au plancher ne comptent pas comme non convergés : un message distinct indique qu'une nouvelle calibration n'y changera rien. Les cylindres non reproductibles, les zones non reproductibles et les écarts locaux ne comptent pas non plus, ni la dérive du lecteur, retirée du jugement.

Après les résidus, le bilan donne la dérive du lecteur, la zone non reproductible et les cylindres non reproductibles, s'il y a eu une seconde vérification (voir [Dérive du lecteur entre deux vérifications](Calibration-détails-techniques#dérive-du-lecteur-entre-deux-vérifications)). Viennent ensuite le bruit estimé et les seuils appliqués, puis, s'il y en a, la liste des écarts locaux. Exemple en test fin, sur la tête 0 :

```
[tête 0] Bruit de mesure estimé : 1,2 ns, sur 77 écarts entre cylindres vérifiés distants de 2 au plus. Un écart est retenu si la moyenne des résidus voisins (2 cylindres au plus) dépasse 4 ns, si un résidu dépasse 12 ns, s'il s'étend sur 3 cylindres ou plus, ou 2 en bord de piste ou de segment, au-delà de 4 ns, ou s'il couvre 2 cylindres au-delà de 8,5 ns. Seuils relevés quand le bruit est fort. Un écart dont un cylindre a moins de 2 autres cylindres vérifiés à 2 cylindres au plus est retenu sur sa seule tolérance ; les points isolés et les cylindres au plafond ou au plancher ne comptent ni dans le bruit ni dans le voisinage, les cylindres non reproductibles ni dans le bruit ni dans les moyennes.
[tête 0] Écarts locaux non retenus : c27 (-5,3), c53 (+5,8), c60 (+4,1). Hors tolérance, mais sous les seuils ci-dessus : ces écarts ne sont pas corrigés.
```

La ligne du bruit manque quand moins de 10 différences sont disponibles, par exemple en test standard sans mesures complémentaires.

Des cylindres non convergés, au plafond, au plancher ou éloignés de la courbe, une dérive du lecteur de plus de 8 ns de décalage, ainsi qu'une disquette douteuse au contrôle de surface, sans défaut grossier, ouvrent la fenêtre de décision (voir [Raisons de la fenêtre de décision](Calibration-détails-techniques#raisons-de-la-fenêtre-de-décision)). Une zone non reproductible l'ouvre si ses vérifications s'écartent de plus de 12 ns, ou si la dérive n'a pas été mesurée. Un besoin au-delà de 300 ns sous la borne, des cylindres non reproductibles ou des écarts locaux ne sont pas des raisons de l'ouvrir. La courbe est enregistrée avant cette fenêtre, puis rétablie à la précédente si vous l'abandonnez. Pendant une restauration, la configuration n'est écrite qu'à la fin de celle-ci.

**Sauvegarde de la configuration.** Avant d'enregistrer une calibration complète qui remplace une courbe existante, l'application copie le fichier de configuration tel qu'il est sur le disque, octet pour octet, dans `GreaseweazleGUI.json.ref-<famille>-<AAAAMMJJ-HHMM>.bak`, à côté de lui. La date est celle de la plus récente des courbes remplacées ; une copie de même nom est remplacée. Les 10 copies les plus récentes sont gardées. « Effacer les calibrations » fait la même copie avant d'effacer. Le rétablissement est manuel : voir [Configuration et fichiers](Configuration-et-fichiers#revenir-à-une-calibration-précédente).

**Borne enregistrée.** Chaque courbe est enregistrée avec la borne de ses valeurs, celle en vigueur lors de son calcul : 400 ns par défaut (voir [Borne de précompensation](Calibration-détails-techniques#borne-de-précompensation)). Une courbe des calculs antérieurs à la 12.4 n'en porte pas ; sa borne est 300 ns, et elle la garde si vous la conservez. Une courbe est au plafond de son calcul quand une valeur atteint cette borne avec un résidu de vérification positif, ou quand une estimation y est plafonnée. La fenêtre « Calibrations d'un autre calcul » le signale quand cette borne est inférieure à la borne actuelle, et la restauration par « courbe au plafond de … ns de son calcul ». Le champ correspondant est décrit dans [Configuration et fichiers](Configuration-et-fichiers#champs-dune-courbe).

**Relevé d'asymétrie de référence** (12.10). À la première vérification complète, l'asymétrie du motif relu est relevée par piste, puis enregistrée avec chaque courbe, par cylindre et par tête : moyenne sur les tours des rapports 3T/2T − 1,5 et 4T/2T − 2, pistes sans valeur omises (champs `AsymCyl`, `AsymD3` et `AsymD4` de la courbe). Le relevé sert à l'étude. La correction de l'asymétrie affichée par cette référence, livrée désactivée en 12.10, est retirée en 12.11 : sur le lecteur étudié en long track, l'asymétrie forte suivait la précompensation écrite, et retombait avec le facteur mesuré sur l'image ; ce n'était pas un biais de lecture. L'asymétrie affichée est la valeur brute, signée depuis la 12.11.

**Comparaison avec la calibration précédente.** Elle n'a lieu qu'avec une calibration encore enregistrée de la même famille, de la même courbe et sous la même lettre de lecteur ; une courbe conservée d'un autre calcul compte, une courbe en attente de votre choix non. L'écart est la différence des deux courbes sur leurs cylindres communs. La forme comparée porte sur au moins 4 cylindres encadrés dans les deux calibrations : le niveau est la moyenne des différences de mesure, l'écart de forme leur écart-type. Un plafond atteint, ou un besoin au-delà de 300 ns, que la courbe précédente n'atteignait pas est signalé : voir [Besoin au-delà de 300 ns](Calibration-détails-techniques#besoin-au-delà-de-300-ns).

### Besoin au-delà de 300 ns

Les passes de mesure écrivent au plus 300 ns. Certains lecteurs demandent pourtant davantage : la courbe peut donc dépasser 300 ns, jusqu'à la [borne de précompensation](Calibration-détails-techniques#borne-de-précompensation), 400 ns par défaut.

- **Zéro extrapolé.** Un cylindre encore sous-compensé à sa plus forte valeur mesurée, 300 ns au plus, reçoit le zéro extrapolé de ses propres mesures, comme toute valeur non encadrée. Ce zéro peut dépasser 300 ns : il garde son type jusqu'à la borne et devient « plafonnée » au-delà.
- **Tendance de la courbe.** Ce zéro est jugé incertain si son incertitude dépasse 12,5 ns, ou si le cylindre n'a pas de pente propre et prend la pente commune. Il est alors combiné avec la tendance de la courbe : une droite pondérée, de pente positive ou nulle, ajustée sur les 6 derniers cylindres fiables qui le précèdent dans le même segment croissant. Un cylindre fiable a une incertitude de 6 ns au plus ; il n'est ni plafonné, ni isolé, ni lui-même combiné. En test fin ou après des mesures complémentaires, ces cylindres sont pris à 12 cylindres au plus et il en faut 3 ; sinon, à 36 cylindres au plus, et 2 suffisent.
- **Combinaison.** La valeur retenue est la moyenne des deux, pondérée par l'inverse de leurs variances. L'incertitude de la tendance comprend l'erreur-type de la prédiction et 25 % de la hausse prévue depuis le dernier cylindre fiable. La valeur retenue ne descend jamais sous la plus forte précompensation écrite à ce cylindre, et ne dépasse pas la borne. Elle ne sert qu'à l'ajustement : le contrôle des écarts à la courbe, le journal et les mesures enregistrées gardent l'estimation propre du cylindre.
- **Vérification.** Elle écrit la courbe à ces valeurs et les mesure, comme sur les autres cylindres. Une correction peut ensuite les modifier, jusqu'à la borne. Un cylindre encore sous-compensé à la borne est au plafond : message « Plafond de … ns atteint … » et fenêtre de décision.

Le journal annonce la combinaison avant la première vérification, puis le besoin au bilan :

```
[tête 1] Besoin au-delà de 300 ns, zéro extrapolé incertain (loin des mesures ou sans pente propre) : combiné avec la tendance de la courbe (c… : extrapolation … ± … ns, tendance … ± … ns, retenu … ns ; …). La vérification écrit la courbe à ces cylindres et la mesure.
…
[tête 1] Besoin au-delà de 300 ns, plafond des passes de mesure, aux cylindres … : courbe jusqu'à … ns, déduite par extrapolation des mesures et par la tendance de la courbe, puis contrôlée par la vérification. Un besoin aussi fort est inhabituel : si une disquette en bon état ne l'atteint pas, le support de calibration est probablement fatigué.
```

La première ligne n'apparaît qu'après une combinaison ; sans elle, la seconde dit seulement « déduite par extrapolation des mesures ». La seconde liste les cylindres dont la courbe dépasse 300 ns, sauf ceux restés à la borne quand le plafond est atteint.

Une disquette sacrifiée fatiguée surestime ce besoin. Après une calibration sur une disquette sacrifiée dont le besoin dépasse 300 ns, le journal ajoute `Calibration faite sur une disquette sacrifiée dont le besoin dépasse 300 ns : si elle est fatiguée, la courbe surestime le besoin de la disquette à écrire. Préférez une disquette sacrifiée en bon état.` La comparaison avec la calibration précédente du même lecteur ajoute `Besoin au-delà de 300 ns alors que la calibration précédente du même lecteur ne dépassait pas cette valeur : …`. Il faut pour cela que, sur leurs cylindres communs, la courbe précédente reste à 300 ns au plus, sous sa borne, et que le maximum de la nouvelle dépasse le sien de plus de 15 ns. La borne de la courbe précédente est ici ramenée à la borne actuelle si celle-ci est plus basse. Quand la nouvelle courbe atteint le plafond alors que la précédente restait sous sa borne, le message devient `Plafond atteint alors que la calibration précédente du même lecteur ne l'atteignait pas : …`.

### Lire le journal d'une calibration complète

Extrait pour un ADF en test standard (valeurs mesurées remplacées par « … »). Les lignes du préchauffage, s'il a lieu, le précèdent (voir [Préchauffage](Calibration-détails-techniques#préchauffage)).

```
Calibration : passe de mesure 1/3, precomp 0 ns
Calibration : disquette double densité, chaque passe efface d'abord en haute fréquence les pistes qu'elle écrit (gw erase --hfreq), puis écrit le motif sans pré-effacement.
>>> gw erase --drive=A --hfreq --tracks=c=0,10,20,30,40,50,60,70,79:h=0-1
>>> gw write --drive=A --no-verify --tracks=c=0,10,20,30,40,50,60,70,79:h=0-1 --precomp 0=0 "…\Temp\GreaseweazleGUI\precomp-pattern.hfe"
>>> gw read --drive=A --revs=3 --tracks=c=0,10,20,30,40,50,60,70,79:h=0-1 "…\Temp\GreaseweazleGUI\precomp-calib.scp"
  0 ns : décalage résiduel moyen … ns (de … à …), score jitter moyen …, 9 cylindre(s)
Pente moyenne : … ns de décalage par ns de precomp ; estimation par cylindre : c0=… c10=… … c79=…
Courbe ajustée : … (écart réduit …), de … ns au cylindre 0 à … ns au cylindre 79 ; profil : 0=…
Calibration : passe de vérification 1/2, profil 0=…
…
Résidu après vérification (ns, tolérance 4, élargie à 3 erreurs-types si la mesure est plus bruitée) : c0=… c10=… …
```

| Ligne | Signification |
|---|---|
| `Calibration : disquette double densité, …` | Une fois par calibration, en double densité et en long track : les passes effacent leurs pistes en haute fréquence avant d'écrire le motif. |
| `gw erase …` | `--hfreq` efface en haute fréquence, et `--tracks=c=…:h=0-1` limite l'effacement aux pistes que la passe va écrire. Absente en haute densité. |
| `gw write …` | `--no-verify` supprime la vérification de gw, `--tracks=c=…:h=0-1` limite l'écriture aux cylindres de test, sur les deux têtes, et `--precomp 0=0` applique 0 ns partout. En haute densité, `--pre-erase` s'ajoute : il efface chaque piste juste avant de l'écrire. |
| `0 ns : décalage résiduel moyen …` | Le décalage mesuré à cette valeur. Une mention `, illisibles : …` liste les cylindres non relus, et `, mesurés sans la face … : …` ceux d'une courbe commune relus sur une seule face. |
| `Contrôle de surface …`, `Contrôle de vitesse et de densité …` | Après la relecture de la première passe : voir [Contrôle de surface de la première passe](Calibration-détails-techniques#contrôle-de-surface-de-la-première-passe). |
| `Pente moyenne : …` | La variation du décalage pour 1 ns de précompensation, négative, puis le zéro de chaque cylindre. Un `*` signale une valeur extrapolée, un `^` une valeur plafonnée à 0 ns ou à la borne, un `!` un point isolé. |
| `Courbe ajustée : …` | Le type de courbe (« linéaire », « 1/rayon », « 1/rayon² », « monotone interpolée » ou « monotone par segments ») et le profil qui en découle. |
| `passe de vérification` | Le profil obtenu est écrit puis relu. Une seconde vérification, annoncée par `Calibration : passe de vérification 2/2 ciblée sur les cylindres modifiés : …`, porte sur les cylindres dont la valeur a changé. La ligne `Calibration : témoins de dérive, réécrits à leur valeur inchangée et relus pour mesurer l'écart du lecteur entre deux vérifications : …` liste les témoins qu'elle relit en plus. |
| `Résidu après vérification` | Le décalage restant, tel que relu : la dérive du lecteur n'en est pas retirée, et un témoin y figure avec sa relecture. Le résidu d'un point isolé est suivi de « (isolée) ». |
| `Dérive du lecteur …` | La dérive mesurée sur les témoins, ou la raison pour laquelle elle ne l'est pas : voir [Dérive du lecteur entre deux vérifications](Calibration-détails-techniques#dérive-du-lecteur-entre-deux-vérifications). |
| `Zone non reproductible …` | Les cylindres aux vérifications contradictoires, ramenés à la médiane : voir [Zone non reproductible](Calibration-détails-techniques#zone-non-reproductible). |
| `Cylindres non reproductibles …` | Les cylindres mis à part, avec leurs deux zéros : voir [Cylindres non reproductibles](Calibration-détails-techniques#cylindres-non-reproductibles). |
| `Bruit de mesure estimé : …` | Le bruit σ, le nombre de différences et les seuils du jugement des résidus (voir [Écarts retenus et écarts locaux](#écarts-retenus-et-écarts-locaux)). Une ligne `Écarts locaux non retenus : …` peut suivre. Absente dans cet exemple : en test standard sans mesures complémentaires, il y a moins de 10 différences. |
| `Besoin au-delà de 300 ns, …` | Voir [Besoin au-delà de 300 ns](Calibration-détails-techniques#besoin-au-delà-de-300-ns). |
| `[tête 0] Mesures de la passe … (valeur écrite -> décalage ± erreur-type, ns) : …` | Depuis la version 12.8, les mesures de chaque passe, cylindre par cylindre et face par face, courbe commune comprise : valeur écrite, décalage mesuré et son erreur-type, avec une décimale. Un rôle entre parenthèses peut suivre le cylindre, par exemple « (témoin) ». Ces lignes restent au journal même quand le résultat est refusé ; elles ne sont enregistrées ni avec la courbe ni dans la configuration. |
| `Calibration : nouvel essai automatique des cylindres non convergés … (vérification …)` | Voir [Nouvel essai des cylindres non convergés](#nouvel-essai-des-cylindres-non-convergés). Suivent `Calibration : passe de vérification …/… du nouvel essai, cylindres relus (non convergés, voisins immédiats et cylindres modifiés) : …`, puis la dérive « depuis la vérification 1, nouvel essai compris », avec ses deux intervalles. Sans nouvel essai : `Calibration : pas de nouvel essai automatique des cylindres non convergés … : ….` |

Viennent ensuite le bilan et le profil final, avec la valeur de chaque cylindre, dix par ligne. Suivent `Courbe obtenue avec le calcul de calibration v12.10.`, ou v12.7 en haute densité, la ligne d'enregistrement du profil et, s'il y a lieu, celles du résultat douteux.

## Calibration par tête

Avec « Écriture lente » cochée, ou « Une courbe par tête (écriture lente et restauration) » dans la fenêtre de la carte « Calibrer le lecteur », la calibration enregistre une courbe par tête et laisse le profil commun inchangé. Les trois passes de mesure restent communes, mais le décalage est analysé face par face, et la vérification écrit chaque tête avec son profil. Une tête dont le décalage ne varie pas avec la précompensation écrite interrompt la calibration sans rien enregistrer : cette face n'a pas été écrite (voir [Écriture lente](Écriture-lente)).

## Calibration automatique

**Page « Écrire ».** L'écriture « Rapide » calibre si la courbe commune manque, l'écriture « Soignée » si une courbe par tête manque. Ces écritures recalibrent aussi une calibration mesurée sur le contenu d'une image, avant l'arrivée du motif de test, et, en écriture lente, des courbes par tête antérieures à une calibration commune. Elles ne regardent que les courbes du lecteur qui écrit (voir [Courbes par lecteur et courbes croisées](#courbes-par-lecteur-et-courbes-croisées)). Une courbe d'un autre calcul compte comme absente, sauf si vous l'avez conservée. Le test utilisé est celui choisi dans « Calibration précomp : ». Avec un lecteur cible choisi dans l'onglet « Écriture », elles ne calibrent jamais : l'image est écrite avec la courbe croisée, ou refusée sans elle.

Ces écritures recalibrent enfin une courbe qui a plus de 4 cylindres de moins que l'image, comptés comme pour la calibration : `Calibration … de la famille … mesurée sur … cylindres seulement, image de … cylindres : elle est refaite.` Une courbe plus longue que l'image est gardée : elle couvre les mêmes cylindres. Un format gw choisi non calibrable n'est jamais calibré automatiquement : `Format … non calibrable (…) : pas de calibration automatique, écriture avec le profil courant.` Les cas où ces écritures se font sans calibrer sont détaillés sur [Écriture lente](Écriture-lente) et [Formats et limites](Formats-et-limites). La mesure de la disquette avant l'écriture lente ne refait jamais une courbe : elle en mesure le niveau, et la forme si besoin, sur la disquette à écrire (voir [Calibration rapide](#calibration-rapide)).

Une image haute densité n'est jamais calibrée automatiquement : ces boutons l'écrivent avec la courbe de sa famille si elle existe, sinon avec le profil d'origine, et le journal dit lequel (voir [Calibration haute densité](Calibration-détails-techniques#calibration-haute-densité)).

**Restauration.** En mode secteur et double densité, la restauration ne refait jamais une calibration existante du lecteur qui écrit. Avec un lecteur cible, elle ne calibre ni ne mesure : elle écrit la copie avec la courbe croisée standard, et refuse dès le lancement sans elle. Sinon, elle retient les deux courbes par tête si elles sont à jour, sinon la courbe commune appliquée aux deux têtes. Elle signale sans recalibrer les réserves « mesurée sur le contenu d'une image, avant le motif de test », « mesurée sur le lecteur A » (autre que celui de la restauration), « non convergée », « calcul de calibration v12.6, conservé (calcul actuel v12.8.2) », « courbe au plafond de … ns de son calcul » et « courbe de … cylindres pour une image de … ». Cette dernière signale une courbe qui a plus de 4 cylindres de moins que l'image de l'original. Elle ne calibre, par tête et en test fin, que si la famille n'a aucune calibration. En haute densité, elle ne calibre jamais : la copie reçoit les courbes par tête de la famille « Haute densité 1 us » si elles sont à jour, sinon sa courbe commune, sinon le profil d'origine. Voir [Restaurer une disquette](Restaurer-une-disquette).

## Calibration haute densité

La famille « Haute densité 1 us » mesure le MFM haute densité à 300 tr/min. Le calcul est celui de la double densité, avec deux différences : son barème, et l'effacement des passes, `--pre-erase` au lieu de l'effacement haute fréquence (voir [Passes de mesure](#passes-de-mesure)). Il est posé au début de chaque calibration selon la famille, puis remis à la double densité une fois l'application au repos.

**Principe du barème.** Les grandeurs exprimées en ns de précompensation, ou en ns de décalage rapportées à la cellule, sont multipliées par 0,5, le rapport des cellules de 1 et 2 µs. D'après une simulation, l'analyse du décalage reste sans biais jusqu'à 0,2 cellule : 400 ns en double densité, 200 ns en haute densité. Les seuils de bruit restent communs : tolérance de 4 ns, dérive forte au-delà de 8 ns, nombre de témoins, pentes, comptes du contrôle de surface. Ce barème est provisoire : il garde les rapports de la double densité, sans mesure haute densité réelle.

| Grandeur | Double densité | Haute densité |
|---|---|---|
| Passes de mesure | 0, 30 et 100 ns (0, 60 et 200 ns en long track) | 0, 50 et 100 ns |
| Plafond des passes de mesure | 300 ns | 150 ns |
| Borne | 400 ns par défaut (470 ns en long track), de 300 à 470 ns | moitié de la borne réglée : 200 ns par défaut, de 150 à 235 ns |
| Passe d'encadrement : marge sur l'estimation, pas minimal au-dessus de la plus forte valeur mesurée | 80 ns, 40 ns | 40 ns, 20 ns |
| Écart notable : point isolé, changement de sens, mesures complémentaires, anneau rouge, courbe éloignée des mesures, besoin nouveau au-delà du plafond des passes | 15 ns | 7,5 ns |
| Mesures complémentaires, passe B : écart minimal à la valeur de la passe A | 15 ns | 8 ns |
| Zéro extrapolé incertain, combiné avec la tendance de la courbe | au-delà de 12,5 ns | au-delà de 6,25 ns |
| Cylindre fiable pour la tendance | 6 ns au plus | 3 ns au plus |
| Incertitude d'un zéro : minimum d'un zéro extrapolé, maximum | 5 ns, 50 ns | 2,5 ns, 25 ns |
| Cible d'une passe sans aucune estimation | 100 ns | 50 ns |
| Vérifications contradictoires : fenêtre de décision au-delà de | 12 ns | 6 ns |
| Contrôle de surface : hors classe non jugés au-delà d'un décalage de | 300 ns | 150 ns |
| Comparaison de deux calibrations : écart de chaque cylindre d'une zone, moyenne d'une zone, écart ponctuel | 4, 8 et 15 ns | 2, 4 et 7,5 ns |
| Comparaison : forme commune, formes proches | 4 et 8 ns | 2 et 4 ns |
| Comparaison : préférence de forme, écart local d'une zone | 1 et 4 ns | 0,5 et 2 ns |
| Comparaison : niveau très différent | 25 ns | 12,5 ns |

Le journal cite les valeurs du barème actif, par exemple `Calibration : passe de mesure 2/3, precomp 50 ns`, `Besoin au-delà de 150 ns, …` ou « plafond de 200 ns atteint aux cylindres … ».

**Motif.** 200 000 cellules par piste, 1 000 ns par cellule ; 202 688 pour un ADF haute densité, 986,7 ns par cellule, comme gw l'écrit avec l'horloge AmigaDOS. Un IPF ou un HFE haute densité garde ses propres bits par piste.

**Version du calcul.** Chaque famille a la sienne : 12.10 pour la double densité et le long track, 12.7 pour la haute densité. Une courbe est reconnue haute densité à son motif, de 150 000 cellules par piste ou plus. Un changement du barème haute densité ne rouvrira la fenêtre « Calibrations d'un autre calcul » que pour les courbes haute densité. À l'inverse, les passages de la double densité aux calculs 12.8.2, 12.9 et 12.10 n'ont pas rouvert ce choix pour les courbes haute densité.

**Ce qui n'existe pas en haute densité.**

- **Calibration automatique.** Les écritures « Rapide » et « Soignée » de la page « Écrire » écrivent avec la courbe, ou avec le profil d'origine `0=70:40=100:65=140`. Le barème est provisoire, et, en écriture sans surveillance, l'avertissement d'une calibration automatique se valide seul au bout de 120 s : une calibration écrirait alors le motif sur la disquette à écrire.
- **Calibration rapide.** Ses seuils propres ont été réglés sur des données double densité. La référence est refusée : « la haute densité n'a pas encore de calibration rapide : faites une calibration complète ».
- **Contrôle après écriture.** L'analyse de flux est calibrée pour le MFM double densité : seule la vérification de gw juge l'écriture.
- **Famille à 360 tr/min.** La haute densité à 360 tr/min n'est pas calibrable : elle n'a pas été validée sur un lecteur réel.

Les formats calibrables et les raisons des refus sont sur [Formats et limites](Formats-et-limites#formats-gw-et-calibration).

## Calibration rapide

### Référence et domaine

La référence est la courbe que l'écriture utiliserait : la courbe commune, ou les deux courbes par tête si « Écriture lente » est demandée. Une restauration accepte aussi la courbe commune, décalée séparément pour chaque tête (« forme commune, niveau mesuré par tête »). La calibration rapide est impossible dans ces cas :

- « aucune calibration commune pour la famille … » ou « aucune calibration par tête à jour pour la famille … » ;
- « référence mesurée sur le contenu d'une image, avant le motif de test » ;
- « référence mesurée sur le lecteur …, et non … » ;
- « référence antérieure à la calibration rapide (pente ou densité non enregistrée) », pour toute courbe antérieure à la 12.3 ;
- « trop peu de cylindres de mesure fiables dans la référence (…, 4 au moins) ».

Au « Test rapide », l'écriture est alors refusée depuis « ÉCRIRE LA DISQUETTE » et la page « Écrire » (« Écriture refusée : le test rapide n'a pas de référence utilisable pour cette image (…). Rien n'a été écrit. »), et « Calibrer » propose une calibration complète en test fin. Pendant une restauration, l'image est écrite avec la calibration existante, sans mesure ; sans aucune calibration de la famille, la restauration calibre d'abord le lecteur. La mesure de la disquette au motif avant l'écriture lente, demandée par la case « Mesurer la disquette avant l'écriture lente (…) », ne lance jamais de calibration complète : sans référence utilisable, ou hors du domaine, l'image est écrite avec la courbe du lecteur, ou avec le profil d'origine s'il n'en a aucune (`Mesure de la disquette avant l'écriture non faite : …`). Une référence non convergée ou en test standard est acceptée, avec une note qui conseille une référence en test fin. Une courbe d'un autre calcul conservée à votre demande sert de référence si elle porte la pente et la densité, avec la note `Référence faite avec le calcul de calibration ….` Si elle finit au plafond de 300 ns de son calcul, le témoin du plafond mesure cette zone, et la courbe appliquée peut la porter jusqu'à la borne actuelle.

L'image est hors du domaine de la référence si son nombre de cylindres diffère de plus de 4, ou si la densité de son motif diffère de plus de 5 %. Elle est alors écrite avec la courbe du lecteur, sans mesure du niveau. Entre 2 et 5 % d'écart de densité, la mesure a lieu, avec une note. Une référence qui a plus de 4 cylindres de moins que l'image fait exception : l'écriture est refusée, comme sans référence, et « Calibrer » propose une calibration complète en test fin. Une restauration écrit alors avec la calibration existante.

Depuis la carte « Calibrer le lecteur », le type de disquette tient lieu d'image, et les raisons en parlent : « type de … cylindres, référence de … », « densité de ce type différente de celle de la référence de … % (5 % au plus) ». Le mode rapide est alors grisé.

La haute densité n'a pas de calibration rapide : « la haute densité n'a pas encore de calibration rapide : faites une calibration complète ». Aucune calibration complète n'est alors faite ni proposée : « Calibrer » répond « Calibration rapide non applicable à cette image : … », et la Bibliothèque comme la restauration écrivent avec la courbe haute densité, ou le profil d'origine, sans mesure du niveau.

### Cylindres de mesure

Les **cylindres de niveau** sont choisis dans la référence, sans rien écrire. Leur valeur doit être encadrée, sans croix ni anneau rouge, avec un résidu de vérification connu, de 4 ns au plus : un cylindre d'une zone non reproductible n'en a pas. Elle doit être comprise entre 20 et 260 ns, et différer de 15 ns au plus de ses deux voisines. Le cylindre doit être à plus d'un cylindre de chaque changement de sens et de son suivant, et hors des cylindres 0 et 1 et de la zone terminale au plafond du calcul de la référence. Avec moins de 4 candidats, les règles sont élargies : cylindres 0 et 1 admis, valeurs de 5 à 290 ns, résidu de 12 ns au plus.

Six candidats sont retenus : le premier et le dernier, ceux qui encadrent chaque changement de sens, puis, tour à tour, le plus éloigné de ceux déjà retenus. En écriture lente, les deux têtes partagent les mêmes cylindres si au moins 4 sont candidats sur les deux.

Les **témoins** sont mesurés, mais n'entrent pas dans le niveau :

- **témoins de marche** : le sommet du premier changement de sens et le cylindre mesuré suivant, s'il est à 3 cylindres au plus et que la référence y chute d'au moins 30 ns, deux valeurs encadrées et sans anneau rouge. Ils vérifient que la marche n'a pas bougé ;
- **témoin du plafond** : le dernier cylindre, si la référence finit sur une zone au plafond de son calcul, c'est-à-dire à sa borne enregistrée : 400 ns par défaut, 300 ns pour une courbe conservée d'un calcul antérieur. Écrit d'abord à la référence décalée, puis à son zéro estimé, jusqu'à la borne actuelle, il mesure le besoin réel de cette zone. Le journal l'annonce par `Témoin du plafond : c… (référence au plafond de … ns de son calcul, de c… à c…).` Si le niveau est vérifié à la première ou à la deuxième passe alors que ce témoin n'est pas résolu, une passe de plus écrit ce seul cylindre ; le niveau n'en change pas.

### Passes et niveau

Le niveau de départ vaut 0 ns, ou la médiane de 0 et des 4 derniers niveaux de l'historique. Chaque passe écrit sur chaque cylindre la référence plus le niveau en cours, bornée entre 0 ns et la borne actuelle, puis relit sur trois tours. Le zéro de chaque cylindre est calculé comme dans une calibration complète ; son écart à la référence donne un niveau par cylindre.

La pente commune est celle de la référence, en valeur absolue bornée entre 0,3 et 3 ns de décalage par ns de précompensation. Dès la deuxième passe, elle est remplacée par la pente médiane mesurée sur la disquette, si celle-ci est inférieure à −0,2. Elle sert au zéro d'un cylindre qui n'a qu'une mesure ou dont la pente propre n'est pas inférieure à −0,2, et à la tolérance. Entre les deux premières passes, le niveau change d'au moins max(4 ; 4 / p) ns, p étant la pente de la référence en valeur absolue.

**Niveau estimé.** C'est la moyenne pondérée des niveaux par cylindre, chacun pesé par 1/(σ² + 3²), σ étant son incertitude en ns. Son incertitude est élargie quand les écarts sont plus dispersés que leurs incertitudes ne l'expliquent. Sur 5 cylindres ou plus, un seul écart éloigné de la médiane pondérée de plus de max(15 ns ; 4 incertitudes) est écarté comme défaut ponctuel de la disquette ; deux écarts ou plus comptent comme une dispersion. L'**écart de forme** est la dispersion des écarts au-delà du bruit de mesure : la racine de leur variance moins la moyenne des variances de mesure.

**Arrêt.** Après chaque passe, le décalage moyen relu est comparé à une tolérance de 4 ns × min(1 ; pente / 2), élargie à deux erreurs-types si les mesures sont dispersées.

- **Niveau vérifié** : le décalage est dans la tolérance, et le niveau écrit est retenu.
- **Niveau stable** : dès la deuxième passe, le niveau estimé est celui qui vient d'être écrit, hors tolérance. Il est retenu, non vérifié.
- **3 passes** : le niveau estimé est retenu, non vérifié.
- **Forme très différente dès la première passe** : si le contrôle de forme échoue déjà avec des seuils doublés. En écriture lente, la mesure passe à la [calibration rapide adaptative](#calibration-rapide-adaptative). Avec une courbe commune, avant une écriture, sauf juste après une référence faite sur une disquette sacrifiée, la mesure s'arrête, le niveau estimé est retenu, non vérifié, et la fenêtre de décision propose une calibration complète.
- **Échec** : moins de 3 cylindres mesurables ; ou, en écriture lente ou en restauration, à partir de la deuxième passe, une tête dont le décalage ne varie pas avec la précompensation écrite. Ce dernier cas n'est conclu que si la pente mesurée reste supérieure à max(−0,2 ; −0,5 × p), alors que l'écart médian des précompensations écrites sur un même cylindre, multiplié par p, devait faire varier le décalage d'au moins 4 ns. L'écriture est annulée, et une restauration s'arrête. Après « Écrire quand même » dans la fenêtre « Disquette à écrire défectueuse », l'image est au contraire écrite avec la courbe du lecteur, sans niveau mesuré.
- **Plafond, plancher ou trop peu de cylindres** : moins de 3 cylindres de niveau ont un zéro entre 0 ns et la borne. Le niveau estimé sur ceux-là est retenu, non vérifié, ou le niveau en cours s'il n'en reste aucun.

### Contrôle de surface de la calibration rapide

La relecture de la première passe, sur trois tours, est jugée avec les règles du [contrôle de surface de la première passe](#contrôle-de-surface-de-la-première-passe) : pistes défectueuses, face douteuse, vitesse et densité, défaut grossier. Chaque face n'est jugée que sur les cylindres écrits à cette passe : cylindres de niveau, témoins de marche et du plafond de ses courbes. Une courbe commune donne les mêmes cylindres aux deux faces. Le journal donne toujours la ligne de synthèse, puis, si la durée des tours est connue, celle de la vitesse et de la densité :

```
Contrôle de surface de la disquette (calibration rapide, passe 1, cylindres mesurés seulement) : face 0 : … ; face 1 : ….
Contrôle de vitesse et de densité (passe 1) : face 0 : tour de … ms en médiane (200 ms attendues), flux à … % du motif ; face 1 : ….
```

| Résultat | Suite |
|---|---|
| Quelques pistes défectueuses | `Contrôle de surface : défaut ponctuel de la disquette (…) ; la calibration rapide continue.` |
| Disquette douteuse, ou défaut grossier sans fenêtre | `Contrôle de surface : disquette douteuse (…) ; la calibration rapide continue, avec une réserve si la fenêtre de décision s'ouvre.` |
| Défaut grossier, avant une écriture, liste « Calibration précomp : » au test standard ou fin | `Contrôle de surface : disquette à écrire défectueuse (…) : décision demandée.` et fenêtre « Disquette à écrire défectueuse », sans compte à rebours. Défaut de vitesse seul : `Contrôle de vitesse et de densité : … : décision demandée.`, et la fenêtre s'intitule « Contrôle de surface ». |

La fenêtre ne s'ouvre donc qu'avant une écriture lente mesurée au motif par la case « Mesurer la disquette avant l'écriture lente (…) » ; la [mesure sur l'image](#mesure-sur-limage-à-écrire) n'a pas de contrôle de surface. Après « Calibrer », depuis la carte « Calibrer le lecteur » ou avec « Test rapide : niveau et forme par disquette », un défaut grossier ne donne que la ligne de journal. En restauration, c'est la liste choisie avant le lancement qui compte. Le défaut s'ajoute aux raisons de la fenêtre de décision si elle s'ouvre pour une autre raison : « support : … », ou « contrôle de vitesse et de densité : … à la première passe » pour un défaut de vitesse seul. Les seuils restent provisoires, et 4 à 9 cylindres par tête seulement sont contrôlés : un défaut ailleurs n'apparaît qu'au contrôle après écriture, s'il a lieu.

### Contrôle de la forme

Chaque test échoué ajoute une raison à « Forme non conforme à la référence : … » :

| Raison | Test |
|---|---|
| « écarts dispersés (… cylindres hors de la forme) » | Au moins deux cylindres à plus de max(15 ns ; 4 incertitudes) de la médiane pondérée. |
| « écart de forme … ns » | Écart de forme supérieur à 8 ns. |
| « le niveau varie avec le cylindre (… ns de c… à c…) » | Sur au moins 4 cylindres couvrant la moitié de la disquette, la droite des écarts varie de plus de max(15 ns ; 3 erreurs-types). |
| « la marche de c… n'a pas la même hauteur (… ns d'écart de part et d'autre) » | Avec au moins deux cylindres de niveau de chaque côté du premier changement de sens, le niveau moyen d'un côté diffère de l'autre de plus de max(15 ns ; 3 erreurs-types). |
| « marche déplacée ou absente entre c… et c… (autre lecteur sous la même lettre ?) » | Un témoin de marche à plus de max(15 ns ; 4 incertitudes) du niveau. |

Sans raison, la forme est « conforme » jusqu'à 4 ns d'écart de forme, « approximative » au-delà. Pour l'arrêt anticipé de la première passe, les seuils de 8 ns et de 15 ns sont doublés, mais pas celui des écarts dispersés. Ces seuils sont provisoires : ils pourront être ajustés d'après des mesures sur d'autres lecteurs réels.

### Calibration rapide adaptative

En écriture lente, une courbe par tête, une forme non conforme ne s'arrête plus au niveau : la calibration rapide mesure la forme de la disquette et adapte la courbe. Les réglages de cette section sont provisoires : ils viennent de simulations faites sur les mesures d'un seul lecteur réel.

- **Déclenchement.** Une forme non conforme dès la première passe, ou en fin de première passe, ou à la deuxième passe si les zéros mesurés à la pente de la référence le confirment.
- **Passe de mesure.** Les cylindres de niveau sont réécrits à une autre précompensation : la correction de la première passe multipliée par 1,3, pour encadrer le zéro, avec 16 ns d'écart au moins entre les deux valeurs écrites d'un cylindre. Chaque cylindre donne ainsi sa pente propre et son vrai zéro. Une pente propre hors de 0,5 à 1,7 fois celle de la référence n'est pas plausible.
- **Ajustement.** Les zéros mesurés sont comparés à la référence. Le modèle ajoute au niveau, si les mesures le justifient, une échelle (proportionnelle à la référence) et une pente (linéaire du premier au dernier cylindre) : modèles `M0` (niveau seul), `Ms`, `Mb` ou `Msb`. Un terme n'est retenu qu'au-delà de 2 erreurs-types, avec une pénalité par terme en validation croisée, et seulement si son effet sur la face dépasse 8 ns. Il faut au moins 6 cylindres pour les trois paramètres, 5 pour deux, 3 pour le niveau seul.
- **Écart isolé.** En validation croisée, un cylindre à plus de max(15 ns ; 4 erreurs-types), plafonné à 20 ns, de la forme ajustée sans lui est écarté de l'ajustement, nommé et non compensé.
- **Refus.** La forme est refusée, avec la raison, si l'échelle dépasse 60 % ou la pente 60 ns du premier au dernier cylindre, si les écarts restent dispersés, si l'ajustement est impossible, ou si la vérification la dément. La disquette garde alors la courbe de la référence décalée : « Adaptation refusée : …. Courbe de la référence décalée conservée. ».
- **Cylindres de contrôle.** 2 cylindres hors de l'ajustement, entre le cylindre 60 et la fin de la face, choisis sur la référence du lecteur et annoncés dans l'avertissement. Leur tolérance vaut 3 erreurs-types, bornée entre 10 et 15 ns. Écrit à la passe de mesure puis à la vérification, un contrôle est jugé par la corde de ses deux écritures, sa pente propre, quand elles s'écartent de 16 ns au moins et que cette pente est plausible ; la vérification est ramenée à l'époque de la mesure par la dérive de la tête.
- **Terme de centre.** Colonne hc × ((c − 60)⁺ / (n − 1 − 60))², nulle jusqu'au cylindre 60 et égale à 1 au dernier cylindre. À la vérification, un contrôle hors tolérance sans nouveau cylindre hors de la forme déclenche l'essai. Il faut un appui : un autre cylindre du centre (contrôle, cylindre ajusté ou écart isolé, du cylindre 60 à la fin) écarté dans le même sens d'au moins 3 ns, et pour un contrôle d'au moins une erreur-type ; aucun cylindre ne doit s'écarter en sens contraire de plus de max(8 ns ; 2 erreurs-types). Le terme est ajusté sur les cylindres ajustés et les contrôles, avec l'écart isolé de même sens réintégré. Il est refusé s'il n'est pas significatif, si un résidu dépasse max(10 ns ; 3 erreurs-types), si l'écart de forme est trop grand, si la forme sort des bornes, ou si le contrôle le plus écarté n'est pas prédit sans lui à 20 ns près au plus. Corrigé à la vérification, il n'est pas vérifié par une nouvelle écriture : réserve de centre.
- **Reprise d'un refus.** Un refus de la passe 2 pour écarts dispersés, écart isolé, écart de forme résiduel ou forme hors des bornes est repris avec un terme de centre si les contrôles s'écartent dans le même sens que le centre, avec les mêmes règles d'appui et de refus. Les contrôles entrent dans l'ajustement, et un contrôle neuf hors ajustement est écrit à la passe 3 : le cylindre jamais écrit le plus proche du centre, ni pris ni voisin d'un cylindre pris, sous le dernier cylindre de l'image.
- **Contrôle hors tolérance.** Un refus par un contrôle seul, pour une forme autre que le niveau seul, garde la courbe adaptée avec une réserve de contrôle, et le contrôle après écriture est imposé.
- **Dérive.** La correction de dérive, décalage résiduel moyen divisé par la pente commune, s'applique avant le plafond. Quand le décalage moyen reste dans la moyenne des tolérances par cylindre, elle est gardée et le niveau est dit vérifié ; le premier palier d'acceptation d'un cylindre est alors jugé contre ce décalage moyen.
- **Vérification.** La troisième passe écrit la courbe adaptée sur les cylindres mesurés et les cylindres de contrôle. Un résidu d'ajustement de plus de 8 ns sur un cylindre donne la réserve « forme adaptée avec réserve (…) : défaut local possible ; contrôle après écriture imposé ». Un niveau décalé sans nouvelle écriture donne la réserve « niveau de la courbe adaptée non vérifié (…) ».
- **Écritures.** Chaque piste reçoit le motif 3 fois au plus, calibration rapide comprise.
- **Non tentée.** Avec une courbe commune aux deux faces, ou avec une référence qui finit au plafond de son calcul (témoin du plafond), l'adaptation n'est pas tentée, et la fenêtre de décision le rappelle : « calibration rapide adaptative non tentée : … ». Elle ne l'est pas non plus après un défaut grossier de surface, sur une face douteuse, avec trop peu de cylindres mesurables ou quand le budget d'écritures est atteint : le journal en donne la raison.

**Mémoire par marque.** Une marque mémorisée avec la référence en place, pour ce lecteur, cette courbe et cette famille, sert de point de départ : niveau médian de ses 10 derniers niveaux, échelle et pente médianes de ses 5 dernières formes. Une forme avec une réserve de forme, de contrôle ou de centre, ou avec un terme de centre, n'est jamais mémorisée. La mesure vérifie ce départ sur la disquette insérée. Une marque n'est mise à jour automatiquement que si la disquette lui ressemble ; l'alerte de fatigue compare alors aux niveaux de la marque. 30 marques sont gardées au plus.

**Après l'écriture.** Une courbe adaptée impose le contrôle de toutes les pistes après l'écriture, même case décochée, avec la ligne « Contrôle après écriture imposé : courbe adaptée à cette disquette. ». La règle suit la courbe réellement écrite.

**Enregistrement.** Le résultat d'une forme adaptée est enregistré avec l'algorithme `lvl2`, son modèle, son échelle `s` et sa pente `b` ; un niveau seul garde `lvl1`, que relit une version 12.7 (voir [Configuration et fichiers](Configuration-et-fichiers#enregistrements-levelshifts)). Le calcul des calibrations complètes ne change pas.

### Courbe appliquée et historique

Chaque valeur de la référence reçoit le niveau, bornée entre 0 ns et la borne actuelle. Une valeur au plafond du calcul de la référence n'est jamais abaissée : seul un niveau positif la relève. Les cylindres où la référence décalée dépasserait ces limites sont signalés. Une référence calculée avec une borne plus haute que la borne actuelle fait exception : ses valeurs au-dessus de la borne reçoivent le niveau, puis sont ramenées à la borne si elles la dépassent encore. Le journal le note par `Référence calculée avec une borne de … ns, au-delà de la borne actuelle (precompMaxNs = … ns) aux cylindres … : valeurs ramenées à … ns.` Ce n'est pas un plafond atteint : ni « support fatigué ? », ni fenêtre de décision. Quand le plafond par disquette est porté au-delà de la borne, ces valeurs le suivent, sans cette ligne. La zone au plafond de la référence dépend ensuite du témoin :

- **zéro mesuré au témoin**, à la borne au plus : la zone est interpolée linéairement jusqu'à ce zéro, depuis le dernier cylindre hors zone (`Zone plafonnée de la référence (c… à c…) : besoin mesuré au témoin c… : … ns ; zone interpolée jusqu'à cette valeur.`) ;
- **besoin au-delà de la borne au témoin** : la zone est portée jusqu'à la borne, jamais sous la référence relevée du niveau, et le témoin compte parmi les cylindres au plafond (`Zone plafonnée de la référence (c… à c…) : le besoin dépasse encore … ns au témoin c… ; zone portée jusqu'à … ns.`) ;
- **témoin non résolu** : la zone garde la référence, relevée du niveau s'il est positif, et une réserve le signale.

L'historique garde, par référence et par tête, les 10 derniers niveaux vérifiés de forme conforme ou approximative. À partir de 3 niveaux, une disquette qui dépasse de plus de 25 ns la médiane des 5 derniers au plus est signalée comme fatiguée ; de forme non conforme et sans marque, elle est dite « autre type de disquette ou usure, non distingués ». Si les 5 dernières disquettes, celle-ci comprise, s'écartent toutes de plus de 25 ns de la référence dans le même sens, le journal conseille de refaire la référence. Un résultat n'est repris au démarrage qu'avec la courbe de référence qui l'a produit, même date et même lecteur, et s'il vient d'un algorithme de niveau connu, `lvl1` ou `lvl2`.

### Journal de la calibration rapide

```
=== Calibration rapide : lecteur A, image Workbench 1.3.adf (Standard 2 us, courbe commune) ===
Référence de forme : calibration complète (test fin) du 14/10/2026 21:41, lecteur A ; cylindres de niveau : 2,22,43,48,63,79.
Témoins de marche : c45 et c46 (contrôle de la forme, hors calcul du niveau).
…
Niveau vérifié à la passe 2 : décalage résiduel moyen … ns (tolérance …) : niveau retenu … ns.
Forme conforme à la référence (écart de forme … ns).
Calibration rapide terminée en … : 2 passe(s), 32 écritures de piste sur 8 cylindres (2 faces), aucune ailleurs.
```

Après chaque passe, une ligne `Niveau estimé : …` donne le niveau, son incertitude et l'écart de forme. `Niveau hors tolérance (…) : passe suivante à … ns.` annonce une passe de plus.

Depuis la version 12.8, chaque passe donne aussi ses mesures par cylindre : `Mesures de la passe … (valeur écrite -> décalage ± erreur-type, ns) : …`, avec les rôles « (témoin) », « (plafond) » et « (contrôle) ». Dès qu'un cylindre a été mesuré à deux valeurs, `Zéros après la passe … (pente propre, × référence) : …` donne son zéro et sa pente propre. Ces lignes restent au journal même quand le résultat est refusé (« Résultat refusé : les mesures ci-dessus restent au journal, rien n'est enregistré pour cette disquette. »).

La calibration rapide adaptative ajoute ses lignes, par exemple :

```
[tête 1] Forme non conforme à la passe 1 (…) : calibration rapide adaptative, passe 2 de mesure à une autre précompensation sur les mêmes cylindres (pente propre et vrai zéro de chaque cylindre) ; cylindres de contrôle hors ajustement : 71,78.
[tête 1] Zéros mesurés à deux précompensations : pente propre de … à … fois celle de la référence ; écarts à la référence de … à … ns.
[tête 1] Forme ajustée (niveau, échelle et pente) : … ; écart de forme résiduel … ns ; validation croisée : écart maximal … ns à c… (tolérance …).
[tête 1] Vérification de la courbe adaptée à la passe 3 : décalage résiduel moyen … ns (tolérance …) ; cylindres vérifiés : … ; dans la forme : ….
[tête 1] Courbe adaptée retenue : besoin plus fort vers le centre (… ns à c…, … ns à c2) : autre type de disquette ou usure, non distingués ; à surveiller.
```

Avec un terme de centre et le plafond par disquette, par exemple :

```
[tête 1] Besoin plus fort vers le centre : contrôles c71 … ns, c78 … ns, appui … ; terme de centre … ns à c79 (± …), ajusté sur ….
[tête 1] Forme adaptée avec réserve : centre corrigé par les contrôles (c71 … ns, c78 … ns), non vérifié par une écriture du motif : vers le centre, la courbe peut s'écarter du besoin de cette disquette ; contrôle après écriture imposé.
[tête 1] Courbe adaptée au-delà de 400 ns aux cylindres … (jusqu'à … ns) : le besoin de cette disquette dépasse la borne precompMaxNs ; plafond porté à 493 ns pour cette disquette seulement ; contrôle après écriture imposé.
```

Le plafond porté est le quart de la cellule de la piste écrite, ici celle d'un ADF AmigaDOS (voir [Borne de précompensation](#borne-de-précompensation)).

Avec une marque, s'ajoutent `Point de départ : forme mémorisée pour la marque « … » (…).`, puis `Forme mémorisée pour la marque « … » : niveau … ns, échelle … %, pente … ns (… mesure(s)).`, ou `Forme non mémorisée pour la marque « … » : cette disquette s'en écarte (…). …`. Ce journal, la légende de la fenêtre « Courbe » et son tableau écrivent les nombres décimaux de la calibration rapide avec la virgule.

### Mesure complète de cette disquette

Le déroulement pour l'utilisateur est dans [La mesure complète de cette disquette](Précompensation-et-calibration#la-mesure-complète-de-cette-disquette). Les règles :

- **Mesure.** Calibration complète en test fin, une unité par tête, sur la disquette à écrire, avec le même calcul (12.10) : passes de mesure aux niveaux de la famille, encadrement, vérifications, erreur de modèle aux forts besoins, témoins de dérive et nouvel essai des cylindres non convergés. Seule la borne change (voir le paragraphe « Plafond par disquette » de [Borne de précompensation](#borne-de-précompensation)), avec deux étapes propres à cette mesure, sans effet sur la calibration complète du lecteur :
  - **Mesure directe.** Après l'encadrement, un cylindre encore sous-compensé au plafond des passes de mesure (300 ns) dont le zéro estimé le dépasse est écrit à cette estimation, bornée par la borne de la disquette, en une passe. Son zéro est alors pris sur la corde de la paire 300 ns et estimation : interpolation si le décalage change de signe, prolongement court sinon. La tendance de la courbe ne s'y mêle pas.
  - **Nouveaux essais.** Jusqu'à 3, au lieu d'un pour la calibration complète du lecteur. Un cylindre d'une correction sans effet n'est plus visé ; dès le deuxième, un cylindre dont la valeur visée, bornée par ses voisins vérifiés, ne change pas non plus. La dérive est jugée sur le dernier intervalle entre deux vérifications et cumulée depuis la vérification d'avant le premier nouvel essai. Écritures du motif par piste : 11 au plus en double densité, conditionnement du lecteur compris, 10 en haute densité ; une piste qui a atteint ce maximum n'est plus visée par un nouvel essai, ni relue, ni prise comme témoin de dérive.
- **Référence.** La référence de la calibration rapide, par tête : les courbes par tête à jour, ou, en restauration seulement, la courbe commune pour les deux têtes. L'écart de chaque tête, « Écart de cette disquette à la référence du lecteur (…) », est calculé contre cette référence, cylindre par cylindre.
- **Rien n'est remplacé.** Ni `precompCurves`, ni profil de famille, ni copie `.bak`, ni abandon des niveaux ou des marques. Chaque tête reçoit un enregistrement `mesure` dans `levelShifts`, qui garde l'historique de la référence. « Arrêter » rétablit les enregistrements d'avant. Une erreur de gw pendant le nouvel essai annule l'écriture : la mesure n'est alors pas conservée, et ni les champs `--precomp` ni la configuration ne changent.
- **Réserves.** Celles de la calibration complète, sans diagnostic du support de calibration, plus la courbe au-delà de 400 ns, réserve d'information. La fenêtre de décision ne propose ni « Refaire sur une autre disquette » ni « Calibration complète ».
- **Mémoire de la marque.** Seulement pour une tête convergée sans réserve, la courbe au-delà de 400 ns exceptée, et sans défaut de surface ou de vitesse poursuivi à votre demande. La forme est « expliquée » si l'ajustement niveau, échelle et pente sur tous les cylindres laisse un écart de forme d'au plus 8 ns, le seuil de la forme non conforme, et moins de 2 cylindres à plus de max(15 ns ; 4 erreurs-types) : la marque retient alors cette forme (modèle `M0` à `Msb`). Sinon, elle retient la courbe complète (modèle `Mc`), où les écarts isolés, les zones et cylindres non reproductibles et les écarts locaux sont remplacés par l'interpolation de leurs voisins, dans leur segment : un défaut de cette disquette n'entre pas dans la courbe de la marque. Une entrée existante de la marque, pour ce lecteur, cette référence et cette tête, est remplacée.
- **Départ de la courbe.** Une entrée `Mc` sert de point de départ si elle a le même lecteur, la même famille, la même date de référence, le même calcul et 4 cylindres d'écart au plus avec la référence : la courbe de la marque remplace la référence décalée, bornée au plafond par disquette, et le niveau part de la médiane des niveaux de la marque. Les cylindres de niveau et de contrôle, et la forme de l'adaptation, restent ceux de la référence du lecteur.
- **Garde de la première passe.** Pour une tête partie d'une courbe de marque : adaptation déclenchée, forme non conforme à cette courbe, ou niveau à plus de 25 ns de celui de la marque arrêtent la calibration rapide après la passe 1, et la fenêtre « Disquette différente de la marque » s'ouvre.
- **Facteur.** Depuis la version 12.8.1, le facteur du lecteur s'applique à la courbe de cette disquette au moment de l'écriture (voir « Mesure sur l'image à écrire », « Facteur des écritures »). Une mémoire de marque reste enregistrée sans facteur.

## Mesure sur l'image à écrire

Le déroulement pour l'utilisateur est dans [La mesure de la disquette avant l'écriture](Écriture-lente#la-mesure-de-la-disquette-avant-lécriture), et le principe dans [La mesure sur l'image à écrire](Précompensation-et-calibration#la-mesure-sur-limage-à-écrire). Cette mesure a sa propre version, `12.11` depuis la 12.11 (`12.9`, puis `12.8.1` auparavant), enregistrée avec chaque facteur ; elle ne touche ni au calcul de calibration (12.10, 12.7 en haute densité) ni aux courbes du lecteur.

### Conditions

La mesure sur l'image n'est tentée qu'avec « sur l'image à écrire » dans la liste « Mesure : », avant une écriture lente demandée par la case « Mesurer la disquette avant l'écriture lente (…) », en test standard ou fin, hors restauration. Les exclusions de la version 12.8 s'appliquent d'abord : image haute densité, flux ou non calibrable, profil autre qu'Auto, précompensation décochée, champ « Pistes : » avec `c=`, `h=` ou `step=`, image à une seule face. Ensuite, dans cet ordre, la calibration rapide au motif remplace la mesure sur l'image, avec la raison au journal :

| Condition | Raison au journal |
|---|---|
| Image calibrable en double densité MFM, famille standard ou long track | « image non mesurable sur son contenu (haute densité, flux, FM ou GCR) » |
| Champ « Pistes : » vide : ni `hswap`, ni `h0.off`, ni `h1.off` | « champ Pistes : … » |
| Courbe du lecteur pour la famille : les courbes par tête à jour, sinon la courbe commune pour les deux têtes | « aucune courbe du lecteur … » |
| Courbe(s) mesurée(s) sous la lettre du lecteur qui écrit | « courbe d'un autre lecteur (…) » |
| Courbe d'au moins min(80 ; cylindres de l'image) valeurs | « courbe du lecteur plus courte que l'image (… cylindres, … dans l'image) » |
| Image d'au moins 20 cylindres, soit 4 blocs | « moins de 20 cylindres dans l'image » |
| Au moins 20 cylindres par tête après les exclusions d'avant l'écriture | « trop de pistes exclues de l'image (protégées, longues ou vides) » |

### Plan

- **Blocs.** B = ⌊min(cylindres ; 80) / 5⌋ blocs de 5 cylindres. Avec 8 blocs ou plus, 8 sont retenus, ceux de rang ⌊i (B − 1) / 7 + 0,5⌋ pour i = 0 à 7 : les deux bords et 6 blocs répartis entre eux. De 4 à 7 blocs, tous sont retenus. Les cylindres 80 et au-delà ne sont jamais mesurés.
- **Niveaux.** (1 ; k_moyen ; k_bas), par défaut (1 ; 0,6 ; 0,25), réglages `contentKMid` et `contentKLow` du fichier de configuration. Ils sont contrôlés au chargement : 0 ≤ k_bas ≤ k_moyen − 0,2, k_moyen de 0,3 à 0,8, k_bas de 0 à 0,5 ; sinon, les deux défauts sont repris, avec une ligne du journal.
- **Carré latin.** Le bloc b reçoit à la passe p (0 à 2) le niveau de rang (b + p) modulo 3. Chaque bloc reçoit chaque niveau une fois, et chaque passe contient les trois niveaux. Le même plan sert aux deux têtes.
- **Quatrième passe** (depuis la 12.9). Après les trois passes, une tête dont l'optimum atteint 0,9 fois la courbe ou plus, ou dont la marge n'a pas de sommet, quel que soit son état, fait ajouter une passe, une seule fois : mêmes cylindres, blocs alternés à 1,6 et 1 fois la courbe. Le niveau 1 répété garde l'effet de cette passe mesurable.
- **Valeur écrite.** Au cylindre c de la tête h : arrondi de k × V_h(c), borné entre 0 et la borne de précompensation : en réglage automatique, 400 ns en standard et 470 ns en long track. V_h est la courbe par tête, ou la courbe commune pour les deux têtes, elle-même ramenée à cette borne.

### Commandes gw

Par passe : l'effacement, tête 0, puis tête 1, puis la relecture. Quand la case « Effacer avant d'écrire » est cochée, la passe commence par un `gw erase --hfreq` de ses seules pistes, et les écritures se font sans `--pre-erase`. Avec une option de lecteur que `gw erase` ne prend pas en charge, `--densel` par exemple, `--pre-erase` remplace l'effacement haute fréquence, comme pour l'écriture de l'image. Les écritures reprennent les autres options de l'écriture lente : `--erase-empty` selon la case, le format, puis `--precomp` avec une entrée `c=valeur` par cylindre écrit, et `--tracks=c=<cylindres>:h=<tête>`. Depuis la 12.11, elles ajoutent toujours `--no-verify`, sans `--retries` : la relecture qui suit est la mesure elle-même, et une vérification de gw réécrirait une piste écrite à un niveau bas qu'elle ne décode pas, masquant l'échec de ce niveau. Le temps d'écriture estimé passe de 1,25 à 0,67 s par piste. La relecture lit les 40 cylindres sur les deux têtes, en 3 tours. Depuis la 12.9, chaque passe a son fichier, `%TEMP%\GreaseweazleGUI\mesures-image\contenu-AAAAMMJJ-HHMMSS-<lecteur>-p<n>.scp`, avec un fichier JSON qui décrit la mesure, gardés pour les `contentKeepMeasures` dernières mesures (voir [Section `write`](Configuration-et-fichiers#section-write)). Avec 0, la relecture va dans `%TEMP%\GreaseweazleGUI\contenu-mesure.scp`, supprimé avant chaque relecture : il garde la dernière passe.

**Arrêt de gw.** Jusqu'à la 12.10, après ses nouveaux essais, gw 1.23 pouvait afficher `Failed to verify Track C.H` et arrêter la commande ; sans vérification, ce cas ne se produit plus. S'il survient, cet arrêt ne compte pas comme une erreur : la piste en échec reste dans la mesure, à son niveau, puisque sa faible marge est justement l'information cherchée. La première fois, à une passe et pour une tête, une commande de reprise écrit les cylindres restants ; un second arrêt les écarte de cette passe (« non écrits »). Toute autre erreur de gw, ou une relecture absente ou illisible, arrête la mesure et annule l'écriture, sans rien enregistrer.

### Marge fixe

Les intervalles de chaque tour sont mesurés avec une horloge fixe : la cellule T est la durée du tour divisée par son nombre de cellules, compté par arrondi des intervalles à la cellule de l'image. Pour un intervalle de f ns, de classe k (2, 3 ou 4 cellules en MFM), la marge vaut (1/2 − |f/T − k|) × T : la distance à la limite de décodage la plus proche. Elle est nulle hors de [1,5 T ; 4,5 T[. La **marge fixe** de la piste est le quantile 0,1 % des marges de ses trois tours réunis : 99,9 % des intervalles ont au moins cette marge. Elle s'exprime en ns ; plus elle est grande, mieux la piste se relit.

### Pistes écartées

| Moment | Raison au journal | Critère |
|---|---|---|
| Avant l'écriture | absentes de l'image | Piste absente de l'image (IPF, HFE, ADF), ou piste IPF sans bloc ni bit |
| Avant l'écriture | longues | IPF : bits de la piste au-delà de 1,02 fois la médiane de l'image |
| Avant l'écriture | protégées (IPF) | IPF : densité de la piste autre que « auto » |
| Avant l'écriture (12.14) | longueur hors norme | IPF, case « Adapter la précompensation à la longueur de chaque piste (images IPF) » cochée : part t ≥ 0,25 de la piste (voir [Précompensation selon la longueur de chaque piste](#précompensation-selon-la-longueur-de-chaque-piste)) |
| Après les relectures | vides ou effacées | Aucune lecture exploitable, ou flux moyen par tour sous la moitié de la médiane de la mesure à toutes les lectures |
| Après les relectures | longueur hors norme | Cellules par tour à plus de 2 % de la médiane de la mesure |
| Après les relectures | non MFM ou illisibles à tous les niveaux | Part des intervalles hors de [1,5 T ; 4,5 T[ au-dessus de 5 pour 10 000 à toutes les lectures de la piste |
| À une passe | non écrites (arrêt de gw) | Cylindres restants après un second arrêt de gw sur la tête |

Les exclusions d'après les relectures valent pour toute la mesure, à tous les niveaux : une piste mal relue à un seul niveau reste dans la mesure. Les autres formats (ADF, IMG, ST, DSK avec un format) n'ont pas d'exclusion avant l'écriture : gw les encode lui-même en MFM standard.

### Ajustement par l'asymétrie

Depuis la version de mesure `12.11`, le facteur de chaque tête se règle d'abord sur l'asymétrie relue. Pour chaque piste relue, l'asymétrie signée A est celle de la colonne « Asym. » de « Qualité & alignement », moyennée sur les tours. Depuis la 12.13, elle est ramenée à celle d'une piste de données, divisée par la part du gain que le contenu de la piste restitue (voir [Asymétrie attendue](#asymétrie-attendue)) : une piste presque vide réagit environ trois fois moins à la précompensation. Sur une image qui mêle les deux, le facteur est estimé avec moins d'incertitude ; rejoué sur une mesure réelle, il bouge d'environ 1 %. La version de mesure ne change pas, et les facteurs mémorisés restent valables ; une pente mémorisée avant la 12.13 sur une image à pistes vides peut être un peu sous-estimée (environ 8 % sur une image à 24 pistes presque vides sur 160), et les mesures suivantes de la marque la remplacent peu à peu. Par tête, sur les relectures retenues, avec w la précompensation écrite et V la courbe du lecteur au cylindre c :

- **Modèle.** Moindres carrés sans constante : A = s × w + g × V(c). L'asymétrie suit la précompensation écrite en ligne droite, de pente s ; le facteur est k = −g / s, le niveau de la courbe où l'asymétrie s'annule.
- **Incertitude.** Erreur-type de k par la méthode delta, et écart-type d'un jackknife par zone de 5 cylindres.
- **Facteur déterminé** si : au moins 24 cylindres lisibles à 2 niveaux au moins ; s positive, et s × cellule / 2 de 0,4 à 1,5 (pente relue rapportée à celle que suppose l'asymétrie attendue ; observée de 0,65 à 0,95) ; t de s d'au moins 10 ; erreur-type de k d'au plus 0,10, ou écart-type du jackknife d'au plus 0,15 ; k de 0,1 à 4, et au plus 1,5 fois le plus haut niveau écrit. Ces seuils sont des estimations tirées de cinq mesures réelles, avec une paire de lecteurs, en famille standard.
- **Choix.** Facteur par l'asymétrie déterminé : il est appliqué et mémorisé (état `mesure`, méthode `asym`), même si la marge n'a pas de facteur. Sinon, la marge décide comme en 12.10 (ci-dessous), puis, depuis la 12.13, le facteur repris de l'autre tête, puis le facteur de la marque, puis 1. Un écart de plus de 0,3 entre les deux facteurs est signalé ; l'asymétrie reste retenue.
- **Pente gardée** (12.13). Quand l'asymétrie ne détermine pas le facteur, sa pente sert quand même au contrôle de l'écriture qui suit (voir [Asymétrie attendue](#asymétrie-attendue)) si elle est mesurée comme pour un facteur (24 cylindres à 2 niveaux au moins, s positive, t de s d'au moins 10) et que s × cellule / 2 va de 0,15 à 1,5. C'est le cas des disquettes à faible réponse, dont la pente reste sous le seuil de 0,4 du facteur (0,23 à 0,30 relevées sur deux disquettes). Leur facteur reste non mesuré.
- **Facteur repris de l'autre tête** (12.13). Quand la mesure détermine le facteur d'une tête (état `mesure`, `haute` ou `basse`, par l'asymétrie ou par la marge) mais pas celui de l'autre, l'autre tête reçoit k = k de la tête mesurée × R, au plus la borne du facteur. R, rapport habituel entre les têtes du lecteur, est la médiane des rapports des 5 dernières mesures de ce lecteur et de cette famille dont les deux têtes ont un facteur mesuré sur la même disquette, toutes marques confondues (dès qu'une de ces mesures a ses deux facteurs par l'asymétrie, seules celles-là comptent), bornée de 1/1,5 à 1,5 ; R = 1 avec moins de 3 de ces mesures. Origine `tete` : la tête n'est pas tenue pour mesurée. Elle ne compte pas dans le facteur de la marque, n'apprend pas le recalage de la courbe croisée, et la correction d'une tête entière reste possible pour elle ; sans pente gardée, le contrôle prend la pente de l'autre tête.

### Ajustement par la marge

Depuis la version de mesure `12.9`, la marge est rapportée à la précompensation écrite, en ns. Par tête, sur les pistes retenues, avec W la précompensation écrite et V la courbe du lecteur au cylindre : marge = a_passe + g_cylindre − Q (W − k V)². L'effet de chaque cylindre et de chaque passe est ainsi séparé de celui de la précompensation : Q est la courbure commune de la marge, par ns, et k le facteur qui place l'optimum de chaque cylindre à k fois sa courbe. Il faut au moins 20 cylindres relus deux fois ou plus, et trois niveaux présents chacun sur au moins 6 de ces cylindres ; sinon, la marge ne donne pas de facteur pour la tête.

- **Pondération.** Moindres carrés pondérés de Huber (c = 1,345 ; écart robuste 1,4826 × MAD des résidus ; 10 itérations au plus) : une piste à la marge anormale compte moins. Celles de poids inférieur à 0,5 sont citées au journal.
- **Facteur.** Avec b0 et b1 les coefficients de W² et de V × W : Q = −b0 et, si Q est positif, k = b1 / 2Q. Son erreur-type est la plus grande de deux estimations : celle du modèle, par la méthode delta, et celle d'une variante qui situe l'optimum de chaque zone de 5 cylindres, en ns, puis ajuste la droite optimum = k × V par l'origine, pondérée par l'inverse des variances (2 zones au moins, optimums hors de −400 à 800 ns écartés, variance multipliée par χ²/ddl quand il dépasse 1). Le facteur de chaque zone va au journal.
- **État de la tête.** `plate` si Q n'est pas positif ou si t, rapport de Q à son erreur-type, est sous 2 : la marge est trop plate pour situer l'optimum ; sinon `peu` si l'erreur-type de k dépasse 0,25 ; sinon `haute` au-delà de 2, `basse` sous 0, `mesure` entre les deux.
- **Facteur appliqué à l'écriture qui suit, quand la marge décide.** États `mesure`, `haute` et `basse` : k ramené de 0 à 2. États `plate` et `peu` : facteur du lecteur pour la marque, tel qu'avant cette mesure, sinon 1. Seul l'état `mesure` compte ensuite pour le facteur du lecteur.

Il n'y a pas de fenêtre de décision : les réserves vont au journal, et l'écriture suit.

### Facteur des écritures

- **Facteur du lecteur.** Médiane des facteurs des 3 dernières mesures de ce lecteur, de cette famille, de cette tête et de cette marque, d'état `mesure`, faites avec la version de mesure `12.11` et le calcul de calibration actuel ; 1 sans mesure de la marque, jamais le facteur d'une autre marque. Dès qu'une mesure de méthode `asym` existe pour ce lecteur, cette famille, cette tête et cette marque, celles de la marge ne comptent plus. La marque est celle de la fenêtre « Mesure de la disquette » qui précède l'écriture, sinon la dernière marque choisie ; les noms sont comparés sans la casse ni les espaces des bords, et « (non précisée) » est une marque à part. La date de la courbe du lecteur n'est pas exigée : les facteurs sont gardés après une recalibration.
- **Mesures d'un autre calcul ou d'une autre version.** Chaque mesure enregistre le calcul de calibration de l'application et la version de mesure. Une mesure d'un autre calcul ou d'une autre version, par exemple faite avant la 12.11 (version de mesure `12.9`), reste enregistrée mais ne compte plus, et le journal le rappelle au démarrage : `Facteurs mesurés sur l'image avant la 12.11 : le facteur se règle désormais par l'asymétrie de lecture, ils ne sont plus appliqués. Refaites une mesure sur l'image pour chaque marque.`
- **Facteur appliqué.** Facteur mesuré sur l'image juste avant l'écriture, pour le même lecteur, la même famille et la même image, sinon facteur du lecteur pour la marque, ramené à [0 ; 4].
- **Mise à l'échelle.** Chaque entrée `c=v` des champs `--precomp` devient `c=w`, w = arrondi de f × v, au plus max(borne ; v), au moins 0 : une valeur déjà au-dessus de la borne, venue d'une mesure complète, n'est jamais augmentée. Avec f = 1, le profil est transmis tel quel.
- **Facteur de la marque dispersé.** Pour chaque tête dont le facteur vient du facteur du lecteur, étendue (plus grande moins plus petite) des mesures qui le donnent, arrondies à 0,01, s'il y en a deux au moins. Au-delà de 0,15, strictement, conseil dans la ligne « Ce qui va se passer », en tête de l'infobulle de la case de la mesure (qui ne s'affiche pas quand la case est grisée : écriture rapide, « Test rapide ») et au journal : chaque tête dispersée en écriture lente, la plus grande étendue en écriture rapide, avec le geste de mesure qui convient à l'onglet. Aucun conseil quand la mesure sur l'image détermine déjà le facteur de l'écriture, en restauration, ni pour une image non mesurable sur son contenu. Le facteur appliqué ne change pas.
- **Écriture rapide.** f = moyenne des facteurs des deux têtes, appliquée au profil commun.
- **Écriture lente.** Chaque profil reçoit le facteur de la tête physique qui l'écrit, avant l'inversion des têtes par `hswap`. Le contrôle après écriture contrôle et réécrit avec ces profils.
- **Écriture pour un lecteur cible.** Le facteur de la disquette s'applique à la courbe propre du lecteur qui écrit, puis le facteur par cylindre de la calibration croisée (voir [Écriture pour un lecteur cible](#écriture-pour-un-lecteur-cible)).
- **Jamais de facteur.** Profil autre qu'Auto, `--precomp` décoché, image autre que double densité calibrable (haute densité, flux, FM, GCR…), aucune courbe pour la famille, courbe d'un autre lecteur.

### Lignes du journal

| Moment | Ligne |
|---|---|
| Lancement | Sans la fenêtre « Mesure de la disquette », en écriture sans surveillance : `Mesure de la disquette : fenêtre non affichée (écriture sans surveillance) : mesure sur l'image, marque « … ».` Puis `=== Mesure de la disquette sur l'image : lecteur …, marque « … », image … (…) ; … cylindres (…), niveaux … × courbe du lecteur ; calibration du lecteur inchangée ===`, `Mesure sur l'image : relectures gardées dans … (… ; … dernières mesures conservées).` si des relectures sont gardées, et `Mesure sur l'image : courbe du lecteur du … (…) ; précompensation écrite bornée à 0..… ns.` Avec l'effacement haute fréquence suit `Mesure sur l'image : disquette double densité, chaque passe commence par un effacement haute fréquence de ses pistes (gw erase --hfreq) ; écritures sans pré-effacement.` |
| Chaque passe | `Mesure sur l'image : passe …/3, tête 0 puis tête 1, c0-4 × 1 ; …`, puis `passe 4/4` pour une quatrième passe |
| Quatrième passe | `Mesure sur l'image : optimum au-dessus des niveaux mesurés (tête … : k ≈ …) : 4e passe aux niveaux 1,6 et 1 (environ … min de plus).`, ou `… marge sans sommet dans les niveaux mesurés (tête …) : 4e passe …` ; une seule ligne pour les deux têtes |
| Chaque relecture, par tête | `[tête …] Mesure sur l'image, passe …/… (cylindre, niveau, précomp écrite -> marge fixe, ns) : c0 1,00 51 -> 797,7 ; …`, éléments `c<cylindre> <niveau> <précomp écrite> -> <marge fixe>` séparés par « ; », « -> - » pour une piste sans tour exploitable. Ce format est stable : il peut être lu par un script. |
| Fin, par tête | `[tête …] Facteur par l'asymétrie : k = … ± … (jackknife par zone … ; pente … × 2/cellule, t = … ; … cylindres à 2 niveaux au moins, … pistes ; écart-type résiduel …).`, ou `[tête …] Facteur par l'asymétrie non déterminé (…) : la marge décide.` ; puis la marge : `[tête …] Facteur mesuré : k = … ± … (courbure commune en ns … /ns, t = … ; …).`, `[tête …] Optimums par zone (cylindres : k ± incertitude) : ….` (depuis la 12.13, chaque zone avec son incertitude ; « non déterminé » à partir de ± 0,5) et sa réserve ; enfin `[tête …] Facteur appliqué : k = …, par l'asymétrie.`, ou `… ; la marge donnait k = …, écart au-delà de 0,3.` Depuis la 12.13, une pente gardée sans facteur déterminé donne `[tête 0] Pente de l'asymétrie de cette disquette (0,27 × 2/cellule) gardée pour le contrôle de l'écriture qui suit : asymétrie attendue calculée avec elle.`, et un facteur repris de l'autre tête `[tête 1] Facteur non mesuré (trop peu de pistes exploitables (18 cylindres)) : facteur repris de l'autre tête (k 1,62 = k 1,50 mesuré sur la tête 0 de cette disquette × 1,08, rapport habituel entre les têtes de ce lecteur (médiane de 5 mesures)).`, ou, avec moins de 3 mesures, `(k 1,50 mesuré sur la tête 0 de cette disquette, rapport entre les têtes de ce lecteur pas encore connu)` ; marge plate ou peu déterminée, la même origine suit « Facteur appliqué : ». |
| Fin | `Mesure de la disquette sur l'image terminée en … : écriture de l'image avec le facteur mesuré.` si les deux têtes écrivent un facteur mesuré sur cette disquette, sinon `… : écriture de l'image (tête 0 : … ; tête 1 : …).` |
| Écriture | `Facteur de précompensation de cette écriture (lecteur …, marque « … ») : tête 0 × … (…) ; tête 1 × … (…). Courbe écrite = facteur × courbe, bornée à 0..… ns ; une valeur déjà au-dessus n'est jamais augmentée.`, ou en écriture rapide `Facteur de précompensation de cette écriture rapide (lecteur …, marque « … ») : × …, moyenne des deux têtes (…).` L'origine de chaque facteur suit, par exemple « k … mesuré par l'asymétrie » ou « k …, médiane des … dernières mesures du lecteur pour la marque « … » (…) », et depuis la 12.13 « k 1,62 repris de la tête 0, mesurée sur cette disquette ». |
| Facteur borné | `Facteur de la tête … ramené de … à … (il va de 0 à 4,0).` |
| Sans facteur | `Facteur mesuré du lecteur … (tête 0 × …, tête 1 × …) non appliqué à cette écriture : ….` si le facteur du lecteur diffère de 1. |
| Écriture pour un lecteur cible | `Écriture pour le lecteur cible … : courbe de cette disquette (lecteur …, …) × facteur par cylindre de la calibration croisée … → … (…) ; tête 0 : facteur de … à …, médiane … ; …`, avec, depuis la 12.12, la ligne `c… : écart de la disquette à la courbe du lecteur reporté pour moitié en proportion, pour moitié en ns` pour les cylindres où les deux reports diffèrent ; depuis la 12.13, les cylindres de la hausse reportée en partie à sa médiane quittent cette ligne pour `c… : hausse demandée par la disquette reportée pour un tiers selon le cylindre, pour deux tiers au même niveau sur ces cylindres`, et ceux où un garde-fou a joué sont cités par `c… : report au même niveau limité sur ces cylindres (courbe croisée faible, proche de celle du lecteur qui écrit ou en dessous)` ; sans courbe propre, `Écriture pour le lecteur cible … : …, facteur 1,00 ; pas de courbe propre du lecteur … pour cette famille : courbe croisée telle quelle.` |
| Lecteur cible changé | `Lecteur cible des écritures du lecteur … : … (avant : …).`, à chaque changement de la liste « Lecteur cible : » |

### Enregistrement

Chaque tête mesurée donne un enregistrement dans `write.driveFactors` : lecteur, famille, tête, marque, état, date, image, facteur et réserves, ajustement, niveaux, facteur appliqué, courbe écrite, référence et versions ; depuis la 12.11, la méthode qui a donné le facteur (`asym` ou `marge`), le facteur par l'asymétrie, son erreur-type et sa pente, puis le facteur et l'état de la marge. Au plus 5 enregistrements sont gardés par lecteur, famille, tête, marque et version de mesure, 20 d'un autre calcul et 80 en tout. Le lecteur cible choisi pour chaque lecteur est dans `write.targetDrive`. Le détail des champs est dans [Configuration et fichiers](Configuration-et-fichiers#facteurs-mesurés-drivefactors).

## Courbes par lecteur et courbes croisées

Le principe et le déroulement sont dans [Courbes par lecteur](Précompensation-et-calibration#courbes-par-lecteur) et [Calibration croisée pour un lecteur cible](Précompensation-et-calibration#calibration-croisée-pour-un-lecteur-cible).

### Rangement des courbes

- **Clés.** Depuis la 12.10, chaque courbe est rangée sous une clé « lecteur|clé » : le lecteur qui l'a mesurée, `A`, `B` ou `0` à `3`, ou depuis la 12.11 le nom d'un lecteur enregistré, son identité, puis la clé de la courbe, `std`, `long` ou `hd` pour une courbe commune, `std_h0`, `std_h1`, `long_h0`, `long_h1`, `hd_h0` ou `hd_h1` pour une courbe par tête. Exemple : `A|std_h0`. Une courbe croisée est rangée sous « source>cible|clé », par exemple `A>0|std_h0` : écrite par le lecteur `A`, relue par le lecteur `0`.
- **Lecteurs de la courbe.** Chaque courbe porte `Drive`, le lecteur qui écrit, et, depuis la 12.10, `Target`, le lecteur qui relit : vide pour une courbe ordinaire, le lecteur cible pour une courbe croisée. La courbe croisée `A>0|std_h0` a ainsi `Drive` = `A` et `Target` = `0`.
- **Courbes en vigueur.** Les courbes appliquées partout sont celles du lecteur qui écrit, sous ses neuf clés ; une courbe croisée n'en fait jamais partie. Sans courbe commune de ce lecteur, le profil de la famille standard ou long track est le profil d'origine. Changer de lecteur qui écrit refait cette sélection, ferme la fenêtre « Courbe » et recalcule le profil de l'image de l'onglet « Écriture ».
- **Configuration.** Toutes les courbes, de tous les lecteurs, courbes croisées comprises, sont enregistrées dans le bloc `write.driveCurves`, sous leur clé de rangement. Le bloc `write.precompCurves` des versions précédentes ne contient plus que les courbes du lecteur qui écrit au moment de l'enregistrement : une 12.9 peut ainsi relire la configuration. Voir [Section write](Configuration-et-fichiers#section-write).
- **Niveaux et marques.** Les niveaux de la calibration rapide et la mémoire par marque restent liés au lecteur, à la clé et à la date de leur courbe de référence : une courbe d'un autre lecteur ne les reprend pas. Une calibration complète n'abandonne que les niveaux du lecteur calibré. Une courbe croisée n'a ni niveaux ni marques.

### Configuration d'une version antérieure

Au chargement, le bloc `driveCurves` est lu s'il existe. Une courbe ordinaire sans `drive` y reçoit le lecteur de sa clé ; une courbe croisée sans `drive` ni `target` reçoit la source et la cible de sa clé « source>cible ». Sans bloc `driveCurves`, dans une configuration 12.9 :

1. chaque courbe du bloc `precompCurves` est rangée sous le lecteur de son champ `drive` ; une courbe sans lecteur est rangée sous `global.drive`, le lecteur qui écrivait au dernier enregistrement ;
2. le journal le dit, avec les lecteurs trouvés : `Configuration d'une version antérieure : … courbe(s) de calibration rangée(s) par lecteur (…).` ;
3. une courbe d'un autre calcul est mise de côté sous sa clé de rangement, comme toute courbe d'un autre calcul, et la fenêtre « Calibrations d'un autre calcul » nomme son lecteur.

Une 12.9 n'avait qu'une courbe par famille : seule la dernière calibrée de chaque famille est donc reprise, sous son lecteur. Le profil de famille enregistré par la 12.9, `precompStd` ou `precompLong`, suit la courbe commune de la famille, quel que soit son lecteur : il n'est abandonné comme « profil de famille calibré sans courbe » que si aucun lecteur n'a de courbe commune de la famille, reprise ou mise de côté.

De retour en 12.9, la configuration est relue par son bloc `precompCurves` : seules les courbes du lecteur qui écrivait au dernier enregistrement sont vues. Une 12.9 ignore `driveCurves` et `targetDrive`, et les perd à son premier enregistrement.

### Calibration croisée

- **Commandes gw.** Les effacements `gw erase`, les écritures `gw write` et les lectures du préchauffage utilisent `--drive=` du lecteur qui écrit, les relectures des passes `gw read` celui du lecteur cible. Le port, `--device=` (« Port COM : » de la page « Lecteurs »), vaut pour les deux.
- **Échanges.** Avant un effacement ou une écriture, la disquette doit être dans le lecteur qui écrit ; avant une relecture, dans le lecteur cible. Quand elle n'y est pas, la fenêtre d'échange s'ouvre, bandeau « Déplacez la disquette vers le lecteur … », sans compte à rebours ; sinon, la calibration continue sans fenêtre, comme entre le conditionnement et la première passe. Le temps d'attente n'est compté ni dans la durée des phases ni dans l'estimation du temps restant.
- **Nombre d'échanges annoncé.** Pour n passes, 2n − 1 échanges : 7 pour 4 passes, 3 de mesure et une vérification, le minimum d'une calibration qui converge dès sa première vérification sans cylindre à corriger. Jusqu'à la 12.10, la fenêtre annonçait 9 au moins, pour 5 passes. Au plus, avec un encadrement, le nouvel essai des cylindres non convergés et, en test standard, deux passes de mesures complémentaires : 7 passes et 13 échanges en test fin, 9 passes et 17 échanges en test standard.
- **Calcul.** Celui de la calibration complète, calcul 12.10 : mêmes niveaux de mesure, 0, 30 et 100 ns en standard, 0, 60 et 200 ns en long track, mêmes vérifications, même correction des forts besoins, même nouvel essai. Le besoin mesuré est celui du lecteur cible à la relecture des écritures du lecteur source.
- **Cylindres.** Avec une image calibrable de la famille choisie dans l'onglet « Écriture », ceux de l'image, comme « Calibrer ». Sinon, une image de géométrie de 80 cylindres du type `amiga.amigados` en standard, ou « Amiga longues pistes (IPF, HFE) » en long track, comme la carte « Calibrer le lecteur », et le journal le dit : `Cylindres de test : … (80 cylindres, faute d'image de cette famille dans l'onglet Écriture)`. Si le seuil de famille `precompThresholdNs` range ce type dans une autre famille, la calibration croisée est refusée.
- **Ce qui ne se fait pas en croisé.** Ni profil de famille modifié, ni niveaux de la calibration rapide abandonnés, ni mémoire par marque, ni profil de l'image de l'onglet recalculé ; la calibration B n'est pas proposée. La comparaison avec la calibration précédente porte sur la courbe croisée précédente du même couple de lecteurs.
- **Enregistrement.** Clé « source>cible|clé », `Drive` = source, `Target` = cible, avec les champs de toute courbe : date, test, calcul, mesures, résidus et relevé d'asymétrie de référence, ici celui de la relecture par le lecteur cible. La copie `.ref-….bak` de la configuration est faite avant de remplacer une courbe croisée existante.

### Écriture pour un lecteur cible

- **Choix.** Le lecteur cible est mémorisé par lecteur source dans le bloc `write.targetDrive`. Un choix égal à la source, ou hors de la liste des lecteurs connus (connexions `A`, `B`, `0` à `3` et lecteurs nommés), vaut « (même lecteur) ».
- **Famille.** Celle du profil forcé, « Standard 2 us » ou « Long track 1,89 us » ; en Auto, celle de l'image, comme pour la courbe du lecteur, cellule mesurée comprise pour un flux SCP. Une image haute densité en Auto est refusée : la calibration croisée n'existe qu'en double densité.
- **Courbes croisées.** Les courbes « source>cible » de la famille : en écriture lente, les courbes par tête si les deux existent et ne sont pas antérieures à la courbe croisée commune, sinon la commune pour les deux têtes ; en écriture rapide, la commune. Sans courbe applicable, l'écriture est refusée ; en écriture rapide avec des courbes par tête seulement, le refus le dit et propose l'écriture lente.
- **Facteur par cylindre** (depuis la 12.11). Avec la courbe propre Sp du lecteur qui écrit pour la famille (mêmes règles que les courbes croisées) et des courbes chargées qui sont bien les siennes, la disquette suit le chemin d'une écriture ordinaire de ce lecteur : mesure, ou facteur de marque, qui donnent D, le profil qu'il écrirait pour lui-même sur cette disquette. Avec X la courbe croisée, la courbe écrite vaut, depuis la 12.12, cylindre par cylindre, la moyenne de deux parts :
  - **la part en rapport**, X(c) × D(c) / Sp(c). Le rapport D/Sp est pris sur la courbe de la disquette avant son arrondi, le facteur de la disquette appliqué à sa courbe de base : là où cette base est Sp elle-même, il vaut exactement le facteur, sur tous les cylindres, même là où Sp est sous 10 ns, sans reprise d'un voisin. Ailleurs, sous 10 ns, le facteur d'un cylindre voisin, ou moyen, est repris comme en 12.11 ;
  - **la part en ns**, X(c) + (D(c) − Sp(c)), tenue du même côté de X(c) que la part en rapport et jamais plus loin de X(c) qu'elle ; quand X(c) ≤ Sp(c), la part en rapport est seule retenue ;
  - arrondi au ns à la fin seulement, au moins 0, au plus max(borne de la disquette, X(c), D(c)). Quand D = Sp, la courbe écrite est X telle quelle.

  Jusqu'à la 12.11, la courbe écrite était la part en rapport, et la part en ns au plus quand D(c) > Sp(c), avec D arrondi au ns avant le report. Rejouée sur sept écritures relues par le lecteur cible (une paire de lecteurs, une disquette, double densité standard), la règle unique garde l'écart médian au besoin du lecteur cible sous 5 ns, là où la règle de la 12.11 allait jusqu'à 12 ns.

  **Hausse reportée en partie à sa médiane** (12.13). Quand D est la courbe propre Sp multipliée par un seul facteur f > 1, sur chaque cylindre (mesure sur l'image, facteur de la marque, facteur repris de l'autre tête), la hausse h(c) = w(c) − X(c) de la règle unique, là où elle est positive, devient m + (h(c) − m) / 3 avant l'arrondi : un tiers suit le cylindre, deux tiers restent au niveau médian m, médiane des hausses positives des cylindres 0 à 79, quel que soit le nombre de cylindres écrits (un cylindre au-delà de la dernière entrée des courbes prend la valeur de cette entrée). Garde-fous : jamais plus de 0,5 × X(c) au-dessus de la règle unique, jamais sous la plus petite de la règle unique et de D(c) non arrondi. Hors garde-fous, la médiane de la hausse reste celle de la règle unique : les recalages appris restent valables. Une baisse (w < X), D = Sp et une courbe D de forme libre, venue d'une calibration rapide ou d'une mesure complète de la disquette, gardent la règle unique : D peut y passer au-dessus de Sp sur une partie des cylindres seulement, et le report y créerait une marche. Raison : avec un facteur de 1,7 à 1,9 pour le lecteur qui écrit, sur une disquette que le lecteur cible lit comme une disquette ordinaire, la hausse de la règle unique grandissait avec la courbe ; relue par le lecteur cible, la courbe écrite était en dents de scie, trop basse au début de chaque partie de la courbe croisée et trop haute à sa fin, au bon niveau médian. Constat établi sur une seule image, huit écritures relues par le lecteur cible.
- **Recalage.** Le recalage appris pour cette tête (ci-dessous), arrondi au ns, s'ajoute ensuite, limité à ±25 % de la valeur de chaque cylindre (une valeur nulle reste nulle), puis la même borne s'applique. Il ne s'applique pas en profil « Manuel », ni quand le facteur de la disquette vaut 1 par défaut, ni pour une autre courbe croisée que celle qui l'a appris.
- **Courbe croisée telle quelle.** Sans courbe propre du lecteur qui écrit, ou avec des courbes chargées qui ne sont pas les siennes, la courbe croisée est écrite telle quelle, facteur 1, sans mesure, comme en 12.10.
- **Jamais de calibration automatique** pour un lecteur cible : elle changerait Sp. La restauration, qui écrit tête par tête, applique les mêmes courbes croisées à la famille standard, sans mesure de la destination, avec le facteur de marque du lecteur qui écrit quand il a sa courbe.
- **Ordre des contrôles.** Le refus vient avant toute calibration, mesure ou confirmation d'écriture partielle et, en restauration, avant la lecture de l'original, sauf pour un format reconnu à la lecture.
- **Sans effet.** Profil « Manuel », `--precomp` décoché, flux écrit tel quel, image FM, GCR ou à codage propre : le lecteur cible est ignoré pour cette écriture, avec une ligne au journal.

### Asymétrie attendue

Au contrôle d'une écriture qui applique le facteur par cylindre, chaque piste lisible reçoit une asymétrie attendue :

- **Excès.** Par cylindre, la courbe écrite moins D : ce que la piste porte de plus, ou de moins, que ce que le lecteur qui écrit aurait écrit pour lui-même.
- **Attendue** = g × excès / cellule, avec g = 2 × la pente de l'asymétrie relue de la mesure dont vient le facteur appliqué à la tête : la mesure sur l'image de cette disquette, ou, avec le facteur mémorisé pour la marque, la médiane des pentes de ses mesures par l'asymétrie (0,8 à 0,9 sur nos mesures). Une mesure par l'asymétrie n'est retenue qu'avec une pente de 0,4 à 1,5 : g va donc de 0,8 à 3. Depuis la 12.13, la pente mesurée sur cette disquette sert aussi quand elle n'a pas déterminé le facteur, dès 0,15 (voir « Pente gardée » dans [Ajustement par l'asymétrie](#ajustement-par-lasymétrie)) : g descend alors jusqu'à 0,3 ; un facteur repris de l'autre tête prend, sans pente gardée pour sa tête, celle de l'autre tête. Sans pente (facteur 1 par défaut, facteur par la marge sans pente gardée, mesures d'avant la 12.11), g = 1,7. Le journal de l'écriture donne g pour chaque tête : `Contrôle après écriture : asymétrie attendue (piste de données) = g × excès de précompensation / cellule, réduite selon son contenu pour une piste presque vide ; tête 0 : g = 1,70, deux fois la pente mesurée sur l'image ; tête 1 : g = 1,70 par défaut, pente non mesurée.`
- **Gain de chaque piste** (12.13). g vaut pour une piste de données. gw ne déplace que les transitions entre un intervalle de 2 cellules et un plus long : une piste presque vide en compte peu et réagit environ trois fois moins à la précompensation. Chaque piste reçoit donc g × Gs / 2,2, au moins 0,2 × g et au plus g. Gs, gain structurel de la piste relue, vaut (a3 + a4 + 3,5 × b2) / 2, avec a3 et a4 le nombre moyen de voisins de 2 cellules d'un intervalle de 3 et de 4 cellules, b2 le nombre moyen de voisins longs d'un intervalle de 2 cellules : 2,75 sur des données aléatoires, 0,5 à 0,9 sur une piste AmigaDOS vide. Avec moins de 30 intervalles de 3 et de 4 cellules, ou de 50 de 2 cellules, Gs n'est pas mesuré et la piste garde g. Une image pleine, comme un jeu du commerce, garde ainsi le gain de sa tête. L'attendue, l'écart, le score, le jugement, les zones et la correction d'une tête entière suivent ce gain ; les colonnes « Attendue » et « Écart » d'une piste vide portent donc des valeurs plus petites qu'en 12.12.
- **Écart** = asymétrie mesurée signée − attendue. La couleur de la case « Asym. » et le score de la piste lisent |écart 3T − attendue/2| + |écart 4T − attendue/2| à la place de l'asymétrie mesurée. Depuis la 12.13, le score compte à la place la tendance de la tête au cylindre de la piste, jamais négative : droite de Theil-Sen de cet écart sur ses médianes par blocs de 10 cylindres, tracée à part pour les pistes de données, sur leur écart ramené à celui d'une piste de données puis rendu à chacune selon sa part du gain, et pour les pistes presque vides (part du gain sous 0,5), sur leur écart tel que lu. La couleur de la case « Asym. » reste celle de la piste.
- **Jugement**, tête par tête, chaque écart ramené depuis la 12.13 à celui d'une piste de données (divisé par la part du gain de la piste) : « conforme » si l'écart médian ne dépasse pas 0,005 et que 80 % au moins des cases « Asym. » sont vertes, « proche » jusqu'à 0,02, « éloignée » au-delà ; la phrase garde le moins bon des deux. L'écart médian d'une tête peut différer de quelques millièmes de la différence entre les deux médianes de la phrase, calculées sur les deux têtes ensemble. L'écart que la carte montre à côté du jugement est, comme lui, ramené à celui d'une piste de données.
- **Piste adaptée à sa longueur** (12.14). Excès' = W' − D × (1 + t × (SpG(c) / SpF(c) − 1)) : la valeur réellement écrite moins le besoin du lecteur qui écrit ramené à la longueur de la piste, avec SpF et SpG ses courbes propres des deux familles (voir [Précompensation selon la longueur de chaque piste](#précompensation-selon-la-longueur-de-chaque-piste)). Sans courbe propre de l'autre famille, la piste n'a pas d'asymétrie attendue.
- **Asymétrie non mesurée.** Une piste qui porte trop peu d'intervalles de 3 ou de 4 cellules n'a pas d'asymétrie mesurée (case « - ») : elle n'a pas d'écart, n'entre pas dans les zones, et l'asymétrie ne compte pas dans son score ; le journal la cite (« Contrôle après écriture : asymétrie non mesurée sur … piste(s) … »).
- **ns de la carte.** L'écart se convertit en ns par la même règle : écart × cellule / g, avec le g de la piste depuis la 12.13.
- **Mesure jugée pour le lecteur cible** (12.12). Case « Juger pour le lecteur cible » cochée, une mesure de l'onglet « Qualité & alignement » par un lecteur qui a un lecteur cible calcule l'excès et g par tête comme pour une écriture lente pour ce lecteur cible sans mesure de la disquette : facteur mémorisé pour la marque choisie dans la page « Écrire », sinon 1, recalage compris, famille d'après la cellule médiane relue. Elle juge l'écart de la même façon et signale en plus les pistes saines où le lecteur qui mesure compte des erreurs. Inactive en mode réglage du lecteur.

La règle a été établie sur trois écritures relues ensuite par le lecteur cible, avec une paire de lecteurs : le jugement suit cette relecture trois fois sur trois, contre une sur trois avec un multiplicateur de 2. La valeur 1,7 sans pente mesurée n'a été vérifiée que sur une écriture. Elle reste à confirmer avec d'autres lecteurs, en long track, en écriture rapide et pour un lecteur cible qui demande moins de précompensation.

### Correction par zones

Depuis la 12.13, la case « Corriger les zones écartées de l'attendu (lecteur cible) » est de nouveau cochée par défaut, comme en 12.11 ; décochée par défaut en 12.12, elle est cochée une fois au premier lancement de la 12.13, avec la ligne `Case « Corriger les zones écartées de l'attendu (lecteur cible) » cochée, une seule fois : elle est de nouveau cochée par défaut dans cette version. …`, puis le choix suivant est gardé (marqueur `zoneFixDef1213` de la section `write`). Décochée, le contrôle cite les zones trouvées par les mêmes règles, en une ligne du journal, sans décalage ni réécriture. Au contrôle complet d'une écriture pour un lecteur cible avec le facteur par cylindre, case cochée et 2 passes de réécriture au moins, tête par tête, sur l'écart des pistes saines converti en ns (e = écart × cellule / g) :

- **Lissage.** Médiane de e sur les cylindres c − 2 à c + 2 ; un cylindre est marqué du signe de cette médiane quand elle atteint 8 ns ; les suites de même signe sont fusionnées par-dessus 2 cylindres non marqués au plus. Un cylindre sans piste retenue n'est pas marqué. Depuis la 12.13, seules les pistes de données sont retenues : une piste dont le contenu restitue moins de la moitié du gain de sa tête (voir [Asymétrie attendue](#asymétrie-attendue)) est trop peu sensible à la précompensation, et son écart converti en ns porte, multiplié par trois ou plus, le décalage propre à son asymétrie. La correction d'une tête entière garde ces pistes.
- **Zone.** 10 cylindres au moins, 8 pistes retenues au moins, médiane brute de e de même signe et de 8 ns au moins.
- **Correction.** Arrondi de −0,5 × la médiane, au plus ±15 ns, ajouté à la courbe écrite de la tête sur les cylindres de la zone, entre 0 et la borne de la courbe écrite ; une valeur nulle reste nulle. Les pistes de la zone sont réécrites une fois, avec les pistes faibles de la première passe.
- **Acceptation**, à la relecture par le lecteur qui écrit, sur des pistes appariées : les pistes retenues de la zone à sa détection et saines à la relecture, 8 au moins. Écarts médians d'avant (valeurs de la détection) et d'après sur ces seules pistes : l'écart s'est rapproché de l'attendu d'au moins 0,5 × la correction, sans dépasser 8 ns de l'autre côté ; le sens reste celui de la détection. Une piste faible à la détection, réécrite avec la zone, n'entre dans aucune médiane, même saine ensuite ; une piste devenue faible sort des deux. Zone refusée, ou moins de 8 pistes appariées : la zone reprend sa courbe d'origine, et ses pistes sont réécrites avec les pistes faibles de la passe suivante.
- **Conseil par tête.** Pour chaque tête, part des cylindres écrits, ceux que relit le contrôle, couverts par ses zones d'un même sens : deux morceaux de même sens comptent ensemble, des zones de sens contraires jamais. À 80 % au moins, seuil comparé sans arrondi, le journal donne une ligne pour cette tête, pourcentage tronqué à l'unité, avec la consigne de mesure : refaire la mesure sur l'image si une mesure sur l'image a précédé l'écriture, sinon le geste de mesure décidé au lancement, sinon aucune. Texte seulement : zones, corrections et réécritures inchangées. Depuis la 12.13, la même part, calculée même case décochée, sert à la [correction d'une tête entière](Contrôle-après-écriture#correction-dune-tête-entière-écartée-de-lattendu) dont le facteur n'a été mesuré que par la marge : zones d'un même sens sur 80 % au moins de ses cylindres écrits, 80 % au moins de ses pistes retenues du même côté de l'attendu, et un écart médian de 8 ns suffit, au lieu de 25 ns.

Les réglages (dix cylindres, 8 ns, moitié de l'écart, 15 ns au plus) sont au milieu des valeurs qui n'aggravent aucune zone sur trois écritures rejouées, avec une paire de lecteurs, en double densité standard : la règle y aurait corrigé six zones, toutes dans le bon sens, et rien sur la disquette déjà bien centrée.

### Recalage de la courbe croisée

- **Mémoire de l'écriture.** La dernière écriture pour chaque lecteur cible, avec le facteur par cylindre, est gardée dans `write.lastTargetWrite2` depuis la 12.12 (`write.lastTargetWrite` avant ; une écriture de cet ancien bloc, faite avec l'ancienne règle, n'apprend plus) : identifiant, date, image, famille, écriture lente ou rapide, pistes et têtes écrites, verdict du contrôle, calcul, et par tête la courbe écrite, le recalage appliqué, la date et la clé de la courbe croisée, le facteur k, son origine et s'il peut apprendre, et, depuis la 12.13, les pistes protégées contre la copie de l'image IPF écrite. Une nouvelle écriture pour ce lecteur cible remplace la mémoire dès son lancement ; une écriture interrompue n'est pas gardée.
- **Relecture admise.** Mesure simple de l'onglet « Qualité & alignement » par le lecteur cible de la mémoire, « SUPPORT SAIN » (aucune piste illisible, marginale, en erreur ou instable ; depuis la 12.13, les pistes protégées de l'image IPF écrite n'y comptent pas et n'entrent pas dans l'estimation), mêmes pistes, mêmes têtes et même famille que l'écriture, postérieure à elle, contrôle de l'écriture pas « éloigné de l'attendu ». Par tête : 60 pistes retenues au moins (saines, sans erreur, hors zones dont la correction est gardée ; depuis la 12.12, une zone reprise avec sa courbe d'origine, suivie d'une passe de réécriture, compte de nouveau), réparties sur 6 blocs de 10 cylindres ayant chacun 5 pistes retenues au moins ; courbe croisée et calcul inchangés depuis l'écriture ; facteur k mesuré sur la disquette elle-même (origine « mesure ») ; |écart médian| d'au plus 20 ns (12 ns jusqu'à la 12.11).
- **Écart relu.** e(c) = (écart 3T + écart 4T) × cellule / g, avec g = 2 × la pente de la dernière mesure sur l'image faite avec le lecteur cible pour cette famille et cette tête, sinon 1,7, qui sous-corrige d'environ 15 %. L'estimation d'une écriture est le recalage qu'elle portait moins la médiane de e.
- **Recalage.** Par tête physique du lecteur qui écrit : somme des estimations des n dernières écritures relues (5 au plus) divisée par n + 1/3, soit une part de leur moyenne de n / (n + 1/3) : 0,75 après une écriture relue, puis 6/7 (environ 0,86), 0,9, 12/13 (environ 0,92) et 15/16 (environ 0,94) ; au plus ±32 ns depuis la 12.14 (±16 ns en 12.12 et 12.13, ±8 ns avant), une décimale. Le recalage appris est recalculé au chargement de la configuration sur les estimations gardées, donc avec le plafond en vigueur. Une tête au plafond est signalée dans la fenêtre et au journal, avec le conseil de refaire la calibration croisée. Une seule entrée par tête, pour toutes les disquettes, quel que soit leur facteur ; chaque écriture relue garde son facteur k. Plusieurs relectures d'une même écriture comptent pour une, avec la moyenne de leurs estimations. Une autre courbe croisée (autre date) ou un autre calcul remet l'entrée à zéro. Le magasin est `write.targetRecal2` depuis la 12.12. Au premier démarrage, une configuration qui n'a que l'ancien bloc `write.targetRecal` est convertie : chaque écriture relue est décalée de l'écart médian entre les deux règles pour son facteur k ; une écriture dont le k reste inconnu, ou dont les courbes manquent, est oubliée, jamais gardée non convertie. L'ancien bloc est réécrit tel qu'il a été lu, pour une version précédente. Depuis la 12.13, renommer un lecteur renomme aussi ses clés de l'ancien bloc.
- **Proposition** (12.14). La fenêtre de recalage n'est ouverte que si le recalage arrondi au ns d'une tête retenue au moins change d'au moins 2 ns ; sinon, une ligne du journal le dit, « … non proposé : variation inférieure à 2 ns une fois le recalage arrondi au ns (…) ; rien n'est enregistré. ».
- **Pistes hors de l'estimation.** Outre les pistes protégées, les pistes dont la précompensation a été adaptée à leur longueur (12.14, voir [Précompensation selon la longueur de chaque piste](#précompensation-selon-la-longueur-de-chaque-piste)) : elles ne portent pas la courbe croisée de la famille de l'image. Les pistes dont l'asymétrie n'est pas mesurée (12.14, trop peu d'intervalles de 3 ou de 4 cellules) n'y comptent pas non plus.
- **Apprentissage et application.** Seule une écriture dont le facteur k a été mesuré sur la disquette elle-même apprend ; en écriture rapide, les deux têtes doivent l'être. Une écriture avec le facteur de la marque (origine « lecteur ») applique le recalage sans l'apprendre ; avec k = 1 par défaut, il n'est ni appris ni appliqué.
- **Validation.** Relues par le lecteur cible, quatre écritures bien réglées (une paire de lecteurs, double densité standard, une courbe croisée) portaient 2 à 9 ns de trop pour lui. Rejoué en laissant chaque fois une écriture de côté, le recalage réduisait l'écart moyen d'environ 1 ns et divisait à peu près par deux l'écart médian, sans aggraver aucune écriture. La part des trois quarts dès la première écriture relue est un réglage choisi, et non tiré de cette validation. Avec la règle unique de la 12.12, le recalage porte tout l'écart constant entre la courbe croisée et le besoin du lecteur cible, relevé entre 9 et 16 ns selon le format : d'où son plafond porté à 16 ns. Avec le plafond de 16 ns (12.12 et 12.13), une tête dont les relectures successives demandaient plus de 16 ns restait au plafond et gardait le reste de l'écart à chaque écriture : depuis la 12.14, le plafond est de 32 ns. Le recalage ne corrige pas les écarts par zones d'une disquette, rôle de la correction par zones. La limite de 25 % de la valeur, prévue pour les disquettes qui demandent peu de précompensation, n'a jamais joué sur les essais.

## Précompensation selon la longueur de chaque piste

Le déroulement pour l'utilisateur est dans [Écriture](Écriture#précompensation-selon-la-longueur-de-chaque-piste-images-ipf). Depuis la 12.14, une image IPF est écrite avec la courbe de sa famille, standard ou long track selon sa cellule médiane, et chaque piste d'une autre longueur reçoit une part de l'écart entre les courbes des deux familles.

- **Champ.** Case « Adapter la précompensation à la longueur de chaque piste (images IPF) » de la page « Paramètres », cochée par défaut (réglage `trackLenFix` de la section `write`), profil « Auto (selon image) », précompensation transmise, image IPF lisible en MFM, ni haute densité ni flux, famille standard ou long track, champ « Pistes : » lisible. Hors de ce champ, rien ne change et rien n'est dit.
- **Longueurs.** Bits de chaque piste de l'image, lus dans l'IPF. La référence est la longueur médiane des pistes de l'image, toutes têtes comprises : avec un nombre pair de pistes, la plus longue des deux valeurs centrales (rang ⌊n/2⌋ des longueurs triées, compté depuis 0), et non leur moyenne. C'est la valeur qui donne aussi la famille de l'image. Les deux choix ne diffèrent nettement que pour une image dont exactement la moitié des pistes a une autre longueur, un cas rare : la référence est alors dans la moitié de la famille de l'image, et les pistes de l'autre moitié reçoivent la part de leur longueur, et non la moitié de cette part. Les longueurs des deux familles, LF pour celle de l'image et LG pour l'autre, ne donnent que l'échelle : nombre de bits du motif de calibration des courbes de la tête 0, à défaut 100 000 bits en standard et 105 500 en long track ; si la longueur long track n'est pas plus grande que la longueur standard, les deux valeurs par défaut sont reprises.
- **Part.** t = (bits de la piste − référence) / (LG − LF), bornée à [0 ; 1] : 0 pour une piste de l'autre côté de la référence, rien n'est extrapolé. Une image à longues pistes a LG − LF négatif : sa piste plus courte que la référence a une part positive. Une piste n'est adaptée qu'à partir de t ≥ 0,25.
- **Valeur écrite.** W' = W × (1 + t × (RG(c) / RF(c) − 1)), arrondie au ns, au moins 0 et au plus la plus grande de la borne de précompensation et de W. W est la valeur de la tête au cylindre après toutes les autres règles (courbe, facteur, courbe croisée, recalage) ; RF et RG sont les courbes de la famille de l'image et de l'autre famille, celles du lecteur qui écrit, ou les courbes croisées pour un lecteur cible. Une valeur nulle reste nulle.
- **Écriture lente.** Chaque tête a son profil, chaque piste concernée reçoit sa part. **Écriture rapide** : un seul profil pour les deux têtes, un cylindre n'est adapté que si ses deux pistes écrites ont la même part à 0,1 près (moyenne des deux) ; sinon ses pistes sont laissées et citées au journal.
- **Courbe absente.** Sans courbe de l'une des deux familles, ou sans profil lisible, rien n'est adapté et le journal le dit.
- **Mesure sur l'image.** Les pistes de part t ≥ 0,25, calculée de la même façon avec les courbes du lecteur qui écrit, sont écartées avant l'écriture des passes, raison « longueur hors norme ».
- **Contrôle et recalage.** Asymétrie attendue d'une piste adaptée : voir [Asymétrie attendue](#asymétrie-attendue). Le recalage de la courbe croisée n'apprend pas sur ces pistes.

## Raisons de la fenêtre de décision

Les raisons d'une calibration complète correspondent au bilan de la vérification :

| Raison | Condition |
|---|---|
| « non convergée aux cylindres … » | Écart retenu à la dernière vérification, ou cylindre non relu (voir [Bilan et enregistrement](Calibration-détails-techniques#bilan-et-enregistrement)). |
| « plafond de … ns atteint aux cylindres … (support fatigué ?) » | Courbe à la borne, encore sous-compensée au-delà de la tolérance. |
| « précompensation nulle encore excessive aux cylindres … » | Courbe à 0 ns, encore sur-compensée au-delà de la tolérance. |
| « courbe éloignée des mesures (courbe moins mesure) : … » | Courbe à plus de 15 ns et de trois incertitudes de l'estimation du cylindre. |
| « dérive du lecteur de … ns entre deux vérifications (lecteur ou support instable ?) » | Dérive mesurée sur les témoins supérieure à 8 ns de décalage, dans un sens ou dans l'autre. Elle est déjà retirée du jugement des résidus (voir [Dérive du lecteur entre deux vérifications](Calibration-détails-techniques#dérive-du-lecteur-entre-deux-vérifications)). |
| « vérifications contradictoires aux cylindres … (écart jusqu'à … ns : lecteur ou support instable ?) » | Zone non reproductible dont le plus grand écart entre les deux vérifications dépasse 12 ns de précompensation (voir [Zone non reproductible](Calibration-détails-techniques#zone-non-reproductible)). |
| « vérifications contradictoires aux cylindres … sans mesure de la dérive du lecteur (écart jusqu'à … ns : dérive du lecteur ou zone non reproductible ?) » | Zone non reproductible, de 12 ns d'écart au plus, alors que la dérive du lecteur n'a pas été mesurée. |
| « support : … piste(s) défectueuse(s) à la première passe (…) » | Disquette douteuse au contrôle de surface, sans défaut grossier : pistes défectueuses par face et par raison (voir [Contrôle de surface de la première passe](Calibration-détails-techniques#contrôle-de-surface-de-la-première-passe)). Une face douteuse par ses seuls hors classe donne « support : face … : intervalles hors classe sur toute la face (… par tour en médiane) à la première passe ». |
| « contrôle de surface : disquette de calibration douteuse (…), calibration poursuivie à votre demande » | Défaut grossier poursuivi par « Continuer ». Ajoutée seulement si une autre raison ouvre la fenêtre. Pour un défaut de la seule vitesse du lecteur, la raison devient « contrôle de vitesse et de densité : …, calibration poursuivie à votre demande ». |

Un besoin au-delà de 300 ns sous la borne, des cylindres non reproductibles, une zone non reproductible de 12 ns d'écart au plus avec une dérive mesurée et des écarts locaux n'en sont pas. En haute densité, les seuils de 300, 15 et 12 ns valent 150, 7,5 et 6 ns ; celui de la dérive, 8 ns, ne change pas.

Les raisons liées au support sont « non convergée », « plafond », « précompensation nulle », les deux « vérifications contradictoires » et les raisons du contrôle de surface, hors vitesse du lecteur. L'une d'elles suffit pour que la fenêtre propose « Refaire sur une autre disquette », hors restauration et hors calibration B (voir [Comparaison de deux calibrations](Calibration-détails-techniques#comparaison-de-deux-calibrations)). Les raisons d'une calibration rapide :

| Raison | Condition |
|---|---|
| « niveau non vérifié par une écriture du motif (… passe(s)) » | Niveau stable, 3 passes ou arrêt anticipé, sans relecture dans la tolérance. |
| « besoin au-delà de … ns sur la plupart des cylindres mesurés (support fatigué ?) » | Moins de 3 cylindres de niveau ont un zéro entre 0 ns et la borne, et plus de la moitié sont au plafond. |
| « précompensation nulle encore excessive sur la plupart des cylindres mesurés » | Même cas, avec plus de la moitié au plancher. |
| « niveau estimé sur … cylindre(s) de niveau seulement (… au plafond ou au plancher) » | Même cas, sans majorité au plafond ni au plancher. La forme n'est pas vérifiée. |
| « besoin hors de 0 à … ns aux cylindres de niveau …, loin du niveau de cette disquette : écartés du niveau » | Zéro hors de 0 ns à la borne, alors que la référence décalée y reste à plus de 15 ns de la limite dépassée. |
| « plafond de … ns atteint aux cylindres … (support fatigué ?) » | La référence décalée y dépasserait la borne, ou le témoin du plafond y mesure un besoin au-delà de la borne : ces cylindres restent à la borne, sous-compensés. Une référence ramenée à une borne abaissée n'en fait pas partie. |
| « précompensation nulle encore excessive aux cylindres … » | La référence décalée y descendrait sous 0 ns. |
| « forme non conforme à la référence : … » | Voir « Contrôle de la forme ». Avec la calibration rapide adaptative, seulement si la forme n'a pas été adaptée. C'est le seul cas où la fenêtre propose « Calibration complète », hors restauration et hors écriture lente, où « Mesure complète de cette disquette » la remplace. |
| « adaptation refusée : … » | Forme adaptée refusée (voir [Calibration rapide adaptative](#calibration-rapide-adaptative)) : courbe de la référence décalée. |
| « courbe adaptée à cette disquette (besoin plus fort vers le centre, … ns à c…) : … ; à surveiller » | Information : l'effet de la forme adaptée dépasse 15 ns. Avec les seules raisons d'information, la fenêtre s'ouvre en version « information », « Écrire l'image » en bouton principal. |
| « forme adaptée avec réserve (…) : défaut local possible ; contrôle après écriture imposé » | Un cylindre reste loin de la forme ajustée. Un avertissement s'affiche au-dessus des boutons. |
| « niveau de la courbe adaptée non vérifié (…) : décalé de … ns sans nouvelle écriture » | La vérification de la forme adaptée a laissé un décalage hors tolérance, corrigé sans nouvelle écriture. |
| « plafond de … ns atteint aux cylindres … avec la courbe adaptée : … » | Variante neutre du plafond, pour une courbe adaptée : sans « support fatigué ? ». Elle conseille de relever la borne jusqu'au plafond de l'image, 470 ns au plus, sauf quand la borne est déjà à ce plafond ou au-dessus. |
| « plafond de … ns atteint aux cylindres … (autre type de disquette ou usure ?) » | Variante du plafond pour une disquette de forme non conforme. |
| « forme adaptée avec réserve (…) : vers le centre, la courbe peut s'écarter du besoin ; contrôle après écriture imposé » | Réserve de centre (terme de centre non vérifié par une écriture du motif) ou de contrôle (contrôle hors tolérance, courbe adaptée gardée). Avertissement au-dessus des boutons. |
| « courbe adaptée au-delà de 400 ns aux cylindres … (…) : contrôle après écriture imposé » | Information : plafond par disquette (voir [Borne de précompensation](#borne-de-précompensation)). |
| « calibration rapide adaptative non tentée : … » | Information : courbe commune, ou référence qui finit au plafond de son calcul (témoin du plafond). |
| « témoin du plafond c… non résolu : zone de c… à c… laissée à la référence (… ns, plafond de son calcul), relevée du niveau s'il est positif, sans mesure sur cette disquette » | Le témoin n'a pas donné de zéro confirmé. |

## Comparaison de deux calibrations

« Refaire sur une autre disquette » refait une calibration complète, A, sur une autre disquette sacrifiée, B, puis compare les deux. L'utilisation est décrite dans [Précompensation et calibration](Précompensation-et-calibration#refaire-sur-une-autre-disquette).

**Lancement.** Au clic, la courbe A est gardée en mémoire et la calibration d'avant A rétablie, configuration comprise. Avant la première commande gw de B, l'application vérifie que ses réglages sont ceux de A : lecteur, mode de test, courbe par tête, famille, cylindres de test de départ, type de disquette ou image, puis cellules par piste du motif. Le premier réglage différent est nommé dans « Calibration B impossible : réglage différent de la calibration A (…). La décision sur la courbe A est rouverte. ». En test standard, les cylindres ajoutés à A par ses mesures complémentaires ne comptent pas : B part des mêmes cylindres de test, puis fait ses propres mesures complémentaires. B est enregistrée à sa fin comme toute calibration.

**Mesures comparées.** La comparaison se fait face par face, sur les seules passes de mesure, d'encadrement et complémentaires, gardées par face : le zéro de chaque face est recalculé avec la pente commune de la calibration. Elle ignore la vérification, et n'a aucun effet sur les courbes. Elle porte sur les cylindres encadrés dans les deux calibrations, 4 au moins ; sinon, la face est notée « trop peu de cylindres encadrés par les deux calibrations pour les comparer ». Avec une courbe par tête, chaque face est comparée sur la courbe de sa tête.

- **Niveau** : moyenne des différences B − A.
- **Écart de forme** : écart-type des différences, niveau retiré. La ligne donne aussi l'écart le plus grand et son cylindre.
- **Bruit σ** : 1,4826 fois l'écart absolu médian des différences d'écart entre cylindres comparés distants de 2 au plus, divisé par √2, s'il y en a au moins 10 ; sinon, la médiane des incertitudes combinées des deux mesures.
- **Zone de désaccord** : au moins 3 cylindres comparés consécutifs, d'écarts de forme de même signe, chacun au-delà de 4 ns, dont la moyenne dépasse max(8 ns ; 3σ / √n), n étant le nombre de cylindres de la zone.
- **Écart ponctuel** : un cylindre hors zone dont l'écart de forme dépasse max(15 ns ; 4σ).

Une ligne par courbe donne aussi l'écart entre les valeurs appliquées, minimum, maximum et moyenne de B − A.

**Calibration précédente.** La courbe en place avant A sert de troisième point de vue si elle vient du même lecteur, du motif de test, et compte assez de cylindres encadrés en commun. Les estimations de A et de B lui sont comparées par la même méthode, et leurs écarts de forme moyens sont donnés. Sur les cylindres des zones de désaccord et des écarts ponctuels, l'écart local moyen de A et de B à cette courbe, niveau retiré, est aussi calculé. Sinon, une ligne dit pourquoi elle ne sert pas.

**Verdict.** Le premier cas qui s'applique :

| Condition | Texte |
|---|---|
| Une zone de désaccord ou un écart ponctuel, sur une face au moins | « Écart propre à une disquette (…) : défaut probable de l'une des deux disquettes ; la comparaison seule ne dit pas laquelle. » |
| Aucune face comparée | « Aucune face n'a pu être comparée : pas de verdict de forme. » |
| Plus grand écart de forme de 4 ns au plus | « Forme commune aux deux disquettes : elle vient du lecteur. » |
| De 8 ns au plus | « Formes proches sur les deux disquettes (écart de forme jusqu'à … ns), sans zone de désaccord. » |
| Au-delà | « Formes différentes sur les deux disquettes (écart de forme jusqu'à … ns), sans zone localisée : lecteur instable, ou supports très différents. » |

Trois lignes peuvent suivre. Un niveau de plus de 25 ns sur une face donne « Niveau très différent d'une disquette à l'autre (jusqu'à … ns) : … ». Des réserves liées au support dans les deux calibrations donnent « Les deux calibrations ont des réserves liées au support : deux disquettes défectueuses, ou un lecteur instable (préchauffage, têtes à nettoyer). ». Une dérive du lecteur de plus de 8 ns dans l'une des deux donne « … : la comparaison est peu concluante. ».

**Courbe conseillée.** Le premier critère qui départage :

- **avec une zone de désaccord ou un écart ponctuel** : l'écart local à la calibration précédente plus faible d'au moins 4 ns ; sinon, la seule des deux disquettes qui n'est pas douteuse au contrôle de surface ; sinon, aucune courbe : « Une troisième calibration, sur une autre disquette, peut trancher. » ;
- **sans zone** : l'écart de forme à la calibration précédente plus faible d'au moins max(1 ns ; 25 % de l'autre) ; puis la seule disquette qui n'est pas douteuse au contrôle de surface ; puis le moins de réserves liées au support ; puis le moins de cylindres non convergés ; sinon, aucune courbe.

Le texte nomme le critère retenu. Seule la courbe conseillée a le style principal ; sans courbe conseillée, aucun bouton ne l'a. La courbe conservée est toujours une courbe entière, A ou B : aucune mesure n'est fusionnée. La comparaison n'est enregistrée que dans le journal.

**Haute densité.** Les seuils de la comparaison sont divisés par deux : 2, 4 et 7,5 ns pour les zones et les écarts ponctuels, 2 et 4 ns pour le verdict de forme, 0,5 et 2 ns pour la courbe conseillée, 12,5 ns pour le niveau. La ligne du niveau rappelle alors que la haute densité n'a pas de calibration rapide.

**Limites.** En test standard, la comparaison ne porte que sur les cylindres testés. Le niveau est une moyenne sur la face : une marche qui ne touche que la moitié des cylindres se lit comme deux zones de signes opposés. L'application ne distingue pas deux disquettes : seule la case de la confirmation l'atteste. Tous ces seuils sont provisoires ; celui des zones vient de trois calibrations réelles.

## Symboles de la fenêtre Courbe

| Symbole | Signification |
|---|---|
| Point plein | Valeur encadrée par deux mesures |
| Rond creux | Valeur extrapolée |
| Carré | Valeur plafonnée à 0 ns ou à la borne de sa courbe (400 ns par défaut, 200 ns en haute densité, 300 ns pour une courbe d'un calcul antérieur à la 12.4) |
| Croix | Point isolé, écarté de la courbe |
| Anneau rouge | Mesure à plus de 15 ns, 7,5 ns en haute densité, et de trois incertitudes de la courbe |
| Trait vertical en pointillés | Changement de sens du besoin |
| Zone hachurée | Au-delà de la plus forte précompensation mesurée : valeurs extrapolées |
| Tirets et losanges | Courbe décalée et mesures du niveau de la dernière calibration rapide ; parmi ces mesures, une croix marque un écart isolé, un carré une mesure au plafond ou au plancher |
| Tirets, bandes verticales (comparaison A et B) | Courbe B, et zones de désaccord ou écarts ponctuels entre A et B ; une couleur par tête |

La légende reprend ces symboles ; « isolée » et « changement de sens » n'y figurent que si la courbe en comporte. Le nom de la forme apparaît dans le titre pour une courbe commune, dans la légende et le tableau pour des courbes par tête, suivi de « + corrections locales » si la vérification a corrigé la courbe. Le pas de graduation de l'axe des précompensations suit la plus forte valeur affichée : 20 ns jusqu'à 120 ns, 50 ns jusqu'à 400 ns, 100 ns au-delà. La fenêtre de décision utilise la même représentation. En comparaison, le titre nomme les calibrations A et B avec leur date, la légende chaque courbe (« A : courbe …, de … à … ns ») et « désaccord entre A et B », et la non-convergence est notée « A NON CONVERGÉE » ou « B NON CONVERGÉE ».

## Limites

- **Test standard.** Une anomalie sur un cylindre non testé passe inaperçue ; seul le test fin mesure chaque cylindre.
- **Changements de sens.** La courbe en admet deux au plus. Un besoin plus irrégulier est lissé, et les écarts restants sont signalés.
- **Bornes.** Les passes de mesure s'arrêtent à 300 ns, 150 ns en haute densité. Au-delà, la valeur d'un cylindre est extrapolée de ses mesures, parfois combinée avec la tendance de la courbe, puis mesurée par la vérification, qui la corrige une fois au plus. La courbe reste entre 0 ns et la borne, 400 ns par défaut, 200 ns en haute densité : au-delà, une nouvelle calibration n'y change rien.
- **Dérive du lecteur.** Elle n'est mesurée qu'entre les deux vérifications, et seulement quand la première a changé la courbe : aucune mesure de dérive ne porte sur les passes de mesure. Le nombre de témoins, 10 au plus, et leur minimum de 6 sont provisoires.
- **Zone non reproductible.** La valeur retenue est la médiane de trois estimations, et non une mesure faite à cette valeur : son résidu n'est pas enregistré.
- **Préchauffage.** Sa durée est fixée par le réglage et la règle d'activité, sans mesure de la température du lecteur. « Passer le préchauffage » attend la fin de la lecture en cours, qui couvre en test fin tous les cylindres sur les deux têtes. Une disquette protégée en écriture n'est signalée qu'après le préchauffage, au premier effacement ou à la première écriture.
- **Format.** La mesure est calibrée pour le MFM double densité et pour le MFM haute densité à 300 tr/min, avec un barème provisoire. Les formats simple face sont calibrés sur les deux faces, ce qui demande un lecteur double face. Le double pas, `step` du champ « Pistes : », n'est pas appliqué. Les formats Atari à 260 et 261 kbit/s sont mesurés à 2 µs par cellule. Voir [Formats et limites](Formats-et-limites#formats-gw-et-calibration).
- **Lecteur.** Seule la lettre ou le numéro de lecteur est enregistré avec la courbe : un lecteur remplacé sous la même lettre passe inaperçu. Depuis la 12.10, chaque lettre a sa courbe commune et ses courbes par tête dans chaque famille : calibrer un type d'un autre nombre de cylindres remplace la courbe de ce lecteur, pas celle des autres. Une courbe croisée vaut pour un couple de lettres, dans un sens.
- **Calibration croisée.** Elle a été vérifiée avec un Greaseweazle simulé, dont le besoin simulé ne dépend pas du lecteur : son déroulement est contrôlé, pas la physique de deux lecteurs réels. Sa validation physique se fait à la première calibration croisée réelle ; le juge final reste la relecture par le lecteur cible. Elle n'existe qu'en double densité, et le contrôle après écriture d'une écriture pour un lecteur cible relit avec le lecteur qui écrit.
- **Version du calcul.** Une courbe d'un autre calcul n'est utilisée que si vous la conservez, telle quelle, sans être recalculée. Elle garde son verdict de convergence et la borne de son calcul, 300 ns avant le calcul 12.4.
- **Calibration rapide.** Elle suppose que la forme de la courbe tient d'abord au lecteur, ce qui n'a été observé que sur le matériel de l'auteur. Sa version adaptative corrige un niveau, une échelle et une pente ; ses réglages viennent de simulations, et un petit défaut localisé de 20 à 25 ns au cylindre 2 peut rester masqué, d'où le contrôle après écriture imposé. Elle n'existe pas en haute densité.
- **Nouvel essai.** Une passe de plus au plus, dans la limite des écritures par piste : un besoin que la courbe ne peut pas suivre reste non convergé.
- **Contrôle de surface.** Il ne voit que la perte de signal et les écarts de vitesse ou de densité, avec des seuils provisoires. Des hors classe uniformes sur toute une face donnent une réserve, pas la fenêtre. En haute densité, une disquette double densité peu dégradée, dont le décalage dépasse 150 ns, passe inaperçue à la première passe.
- **Haute densité.** Le barème, le profil d'origine et les seuils de comparaison n'ont pas été validés sur un lecteur réel. La haute densité à 360 tr/min n'est pas calibrable.
