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

Sans calibration, chaque famille a son profil d'origine, mesuré avec un lecteur d'Amiga 600 : `0=70:40=100:65=140` en standard, `0=85:20=110:40=120:65=140` en long track.

En profil « Auto (selon image) », une image haute densité reçoit toujours le profil d'origine de sa famille, jamais un profil calibré : la règle est décrite dans [Formats et limites](Formats-et-limites#détection-de-la-haute-densité).

## Conditions

L'image choisie fixe la famille, la densité du motif et le nombre de cylindres : taille d'un ADF, enregistrements d'un IPF, en-tête d'un HFE. Pour une image secteur sans géométrie (IMG, IMA, ST, DSK), le nombre de cylindres est celui de la définition du format gw choisi, 35 au moins : 40 pour `ibm.360`. Sans format, ou avec un format absent de la table de gw 1.23, il vaut 80. Il est borné de 2 à 84. Les cylindres de test sont un cylindre sur dix, plus le dernier, en test standard, et tous les cylindres en test fin.

La calibration, complète ou rapide, est refusée sans image, pour un flux (SCP, RAW, KF, A2R, CTR), pour une image haute densité (liste sur [Formats et limites](Formats-et-limites)), avec « Secteurs durs (--hard-sectors) » ou « TG43 lecteur 8 pouces (--gen-tg43) » cochés, et pour un IPF ou un HFE dont la cellule sort de 1 700 à 2 300 ns. Elle l'est aussi pour un format gw choisi non calibrable : FM, GCR, codage propre, secteurs durs, vitesse autre que 300 tr/min, balayage (règles sur [Formats et limites](Formats-et-limites#formats-gw-et-calibration)). Elle l'est enfin si le module d'analyse SCP n'a pas pu être compilé.

**Carte « Calibrer le lecteur ».** Elle n'utilise aucune image. L'application crée une image de géométrie, `precomp-geometry.hfe` dans `%TEMP%\GreaseweazleGUI\` : un HFE au nombre de cylindres choisi, de 35 à 84, et aux cellules par piste du type de disquette. Ce sont 101 344 cellules pour `amiga.amigados`, 105 808 pour « Amiga longues pistes (IPF, HFE) », 100 000 pour les autres types calibrables. La calibration, complète ou rapide, en tire la famille, les cylindres et la densité comme d'une image. Les règles de refus sont les mêmes ; un type non calibrable ne peut pas être lancé.

## Motif de test

La calibration n'écrit pas les pistes de l'image, mais un motif généré à sa densité : un HFE de données pseudo-aléatoires codées MFM, produit à partir d'une graine fixe, donc reproductible. gw cale chaque piste sur un tour du lecteur : c'est le nombre de cellules par piste qui fixe la densité écrite.

| Image | Cellules par piste |
|---|---|
| ADF | 101 344, soit 1 973,5 ns par cellule, comme gw l'écrit avec l'horloge AmigaDOS |
| IPF ou HFE | Les bits par piste de sa table des pistes (400 × débit pour un HFE v3), s'ils sont compris entre 50 000 et 260 000 |
| Autres formats à secteurs | 100 000, soit 2 µs par cellule ; 1,89 µs pour un IPF ou HFE long track hors de la plage ci-dessus |

Toutes les pistes du motif ont la même richesse, de l'ordre de 3 000 occurrences de chaque contexte mesuré. Une piste d'image pauvre, faite surtout de secteurs vides, ne fournirait que quelques dizaines d'en-têtes et de synchronisations. La mesure serait alors plus bruitée, et biaisée de quelques nanosecondes, jusqu'à une quinzaine selon deux simulations indépendantes.

L'analyse cale la cellule sur la durée du tour divisée par le nombre de cellules connu du motif. Une piste n'est retenue que si les quatre contextes comparés comptent chacun au moins 30 occurrences, et l'incertitude vient de leur dispersion. Les fichiers `precomp-pattern.hfe` et `precomp-calib.scp` sont créés dans `%TEMP%\GreaseweazleGUI\`.

## Borne de précompensation

La borne est la plus forte précompensation qu'une calibration peut retenir ou écrire : 400 ns par défaut. Elle se règle dans le fichier de configuration, de 300 à 470 ns, et l'application l'enregistre avec les autres réglages (voir [Configuration et fichiers](Configuration-et-fichiers#section-write)). Elle limite le zéro estimé de chaque cylindre, les valeurs de la courbe, ses corrections à la vérification et la courbe appliquée par la calibration rapide. Les passes de mesure, elles, s'arrêtent toujours à 300 ns.

- **Plage.** La borne ne descend pas sous 300 ns, le plafond des passes de mesure. Au-delà de 470 ns, la précompensation déplacerait une transition d'un quart de cellule sur une image long track (1,89 µs).
- **Au démarrage.** Une borne valide différente de 400 ns est rappelée par `Borne de précompensation réglée dans la configuration (precompMaxNs) : … ns, au lieu de 400 ns par défaut.` Une valeur hors de la plage est ramenée à la limite la plus proche : `Borne de précompensation (precompMaxNs) de … ns ramenée à … ns : elle va de 300 à 470 ns. …`. Une valeur qui n'est pas un nombre donne `Borne de précompensation (precompMaxNs) illisible (…) : 400 ns par défaut.`
- **Courbes existantes.** Changer la borne ne recalcule aucune courbe : l'écriture applique leurs valeurs telles quelles. Chaque courbe garde la borne de son propre calcul (voir « Borne enregistrée » dans [Bilan et enregistrement](Calibration-détails-techniques#bilan-et-enregistrement)). Seule la calibration rapide ramène à la borne actuelle une référence qui la dépasse (voir [Courbe appliquée et historique](Calibration-détails-techniques#courbe-appliquée-et-historique)).

## Calibration complète

### Préchauffage

Après l'avertissement, avant la première passe de mesure, l'application préchauffe le lecteur. Elle relit en boucle les cylindres de test, sur les deux têtes, avec `gw read --revs=3` vers `precomp-warmup.scp`, sans rien écrire. Les options de lecteur des relectures (flippy, densel, fake index) sont reprises.

- **Durée.** Réglée dans la configuration : 5 min par défaut, de 0 à 30 min, décimales admises ; 0 supprime le préchauffage. Une valeur illisible donne 5 min, une valeur hors de la plage est ramenée à la limite la plus proche, avec une ligne de journal dans les deux cas (voir [Régler la durée du préchauffage](Configuration-et-fichiers#régler-la-durée-du-préchauffage)). La même durée sert au préchauffage de l'[écriture lente](Écriture-lente).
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
Préchauffage du lecteur A arrêté après 2 lectures de suite sans aboutir (Greaseweazle, lecteur ou disquette absent ?) : la calibration commence, sa première écriture signalera le défaut s'il persiste.
```

La troisième ligne vient de la case de préchauffage de la carte « Calibrer le lecteur ». Sans lecture en échec, le bilan se termine après la durée : `Préchauffage du lecteur A terminé : … lecture(s) en ….` Le libellé de progression a la forme `Préchauffage avant la calibration : … %, reste environ … (lecteur A, lecture …, sans écriture)`.

**Avant la mesure du niveau.** Une calibration rapide qui précède une écriture lente est préchauffée de la même façon, sur ses cylindres de mesure, si la case « Préchauffer le lecteur avant l'écriture lente » est cochée. Le journal le dit : `Préchauffage du lecteur A : … de lecture sans écriture avant la calibration rapide et l'écriture lente, pour que le niveau soit mesuré dans l'état du lecteur au moment de l'écriture.` Lancée seule, la calibration rapide n'est pas préchauffée.

### Passes de mesure

Chaque passe écrit le motif sur les cylindres de test avec `gw write --pre-erase --no-verify`, puis les relit sur trois tours avec `gw read --revs=3`. Les options de lecteur de l'onglet « Écriture » (flippy, densel, fake index) sont reprises. Aucune passe de mesure n'écrit plus de 300 ns ; les valeurs de la courbe, elles, vont jusqu'à la [borne de précompensation](Calibration-détails-techniques#borne-de-précompensation), 400 ns par défaut.

- **Trois passes de mesure** écrivent les cylindres de test à 0, 100 puis 200 ns. L'analyse mesure le décalage résiduel, signé : positif, la précompensation est insuffisante ; négatif, excessive.
- **Valeur par cylindre.** Le zéro est interpolé entre les deux mesures de signes opposés qui l'encadrent, avec la pente locale. Faute d'encadrement, il est extrapolé depuis les deux mesures les plus proches de zéro, avec la pente locale si elle est nettement négative, sinon la pente commune (médiane des pentes nettement négatives, −2 à défaut). Une mesure dont le décalage reste dans deux erreurs-types de zéro compte comme encadrée. Le zéro est borné entre 0 ns et la borne ; hors de ces limites, la valeur est « plafonnée ».
- **Passe d'encadrement.** Un cylindre encore sous-compensé à 200 ns est écrit à son estimation plus 80 ns, au moins 40 ns au-dessus de 200 ns et sans dépasser 300 ns, puis remesuré. Une valeur qui reste extrapolée reçoit une incertitude élargie de 25 % de la distance extrapolée. Un cylindre encore sous-compensé à 300 ns garde le zéro extrapolé de ses mesures : voir [Besoin au-delà de 300 ns](Calibration-détails-techniques#besoin-au-delà-de-300-ns).
- **Mesures complémentaires** (test standard). Une chute du besoin de plus de 15 ns et de trois incertitudes entre deux cylindres testés voisins ajoute les cylindres situés entre les deux, et ceux situés deux crans avant et après. Une estimation éloignée d'une courbe provisoire de plus de 15 ns et de trois incertitudes ajoute les cylindres à 1, 2 et 4 crans de part et d'autre. La passe A écrit chaque cylindre ajouté à la valeur interpolée entre ses voisins testés, la passe B de l'autre côté du zéro attendu, à 15 ns au moins. Elles distinguent une marche, une rampe ou un point isolé, dans la limite de 2 zones et 30 cylindres.
- **Points isolés.** Sur des mesures denses, un cylindre est écarté s'il s'éloigne de ses voisins, jusqu'à 3 de part et d'autre, de plus de 15 ns et de quatre incertitudes, alors que ces voisins s'accordent. Au plus 10 % des points, et 4, sont écartés, jamais le premier ni le dernier cylindre mesuré. Un point isolé ne compte pas pour la convergence.

La calibration compte quatre à huit passes en test standard, quatre à six en test fin. L'avertissement annonce l'estimation de départ, 5 passes (trois de mesure, deux de vérification), et le maximum ; sa durée estimée comprend le préchauffage. La barre de progression corrige ensuite le temps restant avec la durée des passes déjà faites.

### Ajustement de la courbe

Trois formes croissantes, pondérées par l'incertitude, sont essayées d'abord : linéaire en cylindre, en 1/rayon et en 1/rayon². Le rayon relatif va de 1 au cylindre 0 à 0,625 au dernier cylindre ; sur une 3,5", la piste passe de 39,5 à 24,7 mm du centre. La forme d'écart pondéré le plus faible est retenue.

Si elle n'explique pas les mesures (écart réduit supérieur à 4, avec au moins quatre cylindres mesurés), une courbe **monotone par segments** est essayée. Elle admet au plus deux changements de sens : montée, descente, remontée. Un changement de sens n'est retenu que si la chute atteint 15 ns et 3·√2 fois l'incertitude médiane, s'il améliore l'ajustement plus que sa pénalité, et s'il repose sur des cylindres encadrés. Sinon, les mesures lissées sont interpolées de façon monotone (« monotone interpolée »), ce qui est aussi le cas si le module d'ajustement par segments n'a pas pu être compilé.

La courbe donne une valeur entière, de 0 ns à la borne, pour chaque cylindre de l'image. Le profil `--precomp` contient une entrée à chaque changement de valeur. Un zéro extrapolé incertain au-delà de 300 ns est d'abord combiné avec la tendance de la courbe (voir [Besoin au-delà de 300 ns](Calibration-détails-techniques#besoin-au-delà-de-300-ns)).

### Vérification

Une passe écrit le profil obtenu et mesure le résidu. Chaque mesure de vérification devient un point de plus, et l'estimation est recalculée. La tolérance d'un cylindre est de 4 ns, élargie à trois erreurs-types quand sa mesure est plus bruitée. Un résidu hors tolérance n'est retenu que s'il traduit un écart réel de la courbe, selon la règle ci-dessous. Aux cylindres retenus, points isolés exceptés, la courbe est corrigée localement, sans traverser un changement de sens. La calibration fait deux vérifications au plus : seule la première peut corriger la courbe, la seconde sert au bilan. Après elle, seules les zones non reproductibles sont encore ramenées à leur valeur retenue, sans nouvelle écriture (voir [Zone non reproductible](Calibration-détails-techniques#zone-non-reproductible)). Cette seconde passe réécrit les cylindres dont la valeur a changé d'au moins 1 ns, ainsi que des témoins de dérive (voir [Dérive du lecteur entre deux vérifications](Calibration-détails-techniques#dérive-du-lecteur-entre-deux-vérifications)).

**Écarts retenus et écarts locaux.** Sur les 80 cylindres vérifiés d'un test fin, le bruit de mesure suffit souvent à en placer quelques-uns hors tolérance. Comparer chaque résidu à sa tolérance conclurait donc souvent à une non-convergence, même quand la courbe reste la même d'une calibration à l'autre. La vérification juge plutôt les résidus d'après le bruit de la disquette et le voisinage de chaque cylindre.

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

### Bilan et enregistrement

Un cylindre est non convergé quand son écart est retenu à la dernière vérification, ou quand celle-ci n'a pas pu le relire. Un seul cylindre non convergé suffit pour que la calibration soit enregistrée comme non convergée ; l'application affiche alors « NON CONVERGÉE : voir le journal et la fenêtre Courbe. » Le journal signale les cylindres non convergés, au plafond (encore sous-compensés à la borne) ou au plancher (encore sur-compensés à 0 ns). Il signale aussi les changements de sens retenus, les écarts à la courbe de plus de 15 ns et de trois incertitudes, le besoin au-delà de 300 ns et les valeurs extrapolées ou plafonnées. Les cylindres au plafond ou au plancher ne comptent pas comme non convergés : un message distinct indique qu'une nouvelle calibration n'y changera rien. Les cylindres non reproductibles, les zones non reproductibles et les écarts locaux ne comptent pas non plus, ni la dérive du lecteur, retirée du jugement.

Après les résidus, le bilan donne la dérive du lecteur, la zone non reproductible et les cylindres non reproductibles, s'il y a eu une seconde vérification (voir [Dérive du lecteur entre deux vérifications](Calibration-détails-techniques#dérive-du-lecteur-entre-deux-vérifications)). Viennent ensuite le bruit estimé et les seuils appliqués, puis, s'il y en a, la liste des écarts locaux. Exemple en test fin, sur la tête 0 :

```
[tête 0] Bruit de mesure estimé : 1,2 ns, sur 77 écarts entre cylindres vérifiés distants de 2 au plus. Un écart est retenu si la moyenne des résidus voisins (2 cylindres au plus) dépasse 4 ns, si un résidu dépasse 12 ns, s'il s'étend sur 3 cylindres ou plus, ou 2 en bord de piste ou de segment, au-delà de 4 ns, ou s'il couvre 2 cylindres au-delà de 8,5 ns. Seuils relevés quand le bruit est fort. Un écart dont un cylindre a moins de 2 autres cylindres vérifiés à 2 cylindres au plus est retenu sur sa seule tolérance ; les points isolés et les cylindres au plafond ou au plancher ne comptent ni dans le bruit ni dans le voisinage, les cylindres non reproductibles ni dans le bruit ni dans les moyennes.
[tête 0] Écarts locaux non retenus : c27 (-5,3), c53 (+5,8), c60 (+4,1). Hors tolérance, mais sous les seuils ci-dessus : ces écarts ne sont pas corrigés.
```

La ligne du bruit manque quand moins de 10 différences sont disponibles, par exemple en test standard sans mesures complémentaires.

Des cylindres non convergés, au plafond, au plancher ou éloignés de la courbe, ainsi qu'une dérive du lecteur de plus de 8 ns de décalage, ouvrent la fenêtre de décision (voir [Raisons de la fenêtre de décision](Calibration-détails-techniques#raisons-de-la-fenêtre-de-décision)). Une zone non reproductible l'ouvre si ses vérifications s'écartent de plus de 12 ns, ou si la dérive n'a pas été mesurée. Un besoin au-delà de 300 ns sous la borne, des cylindres non reproductibles ou des écarts locaux ne sont pas des raisons de l'ouvrir. La courbe est enregistrée avant cette fenêtre, puis rétablie à la précédente si vous l'abandonnez. Pendant une restauration, la configuration n'est écrite qu'à la fin de celle-ci.

**Borne enregistrée.** Chaque courbe est enregistrée avec la borne de ses valeurs, celle en vigueur lors de son calcul : 400 ns par défaut (voir [Borne de précompensation](Calibration-détails-techniques#borne-de-précompensation)). Une courbe des calculs antérieurs à la 12.4 n'en porte pas ; sa borne est 300 ns, et elle la garde si vous la conservez. Une courbe est au plafond de son calcul quand une valeur atteint cette borne avec un résidu de vérification positif, ou quand une estimation y est plafonnée. La fenêtre « Calibrations d'un autre calcul » le signale quand cette borne est inférieure à la borne actuelle, et la restauration par « courbe au plafond de … ns de son calcul ». Le champ correspondant est décrit dans [Configuration et fichiers](Configuration-et-fichiers#champs-dune-courbe).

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
>>> gw write --drive=A --pre-erase --no-verify --tracks=c=0,10,20,30,40,50,60,70,79:h=0-1 --precomp 0=0 "…\Temp\GreaseweazleGUI\precomp-pattern.hfe"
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
| `gw write …` | `--pre-erase` efface chaque piste avant de l'écrire, `--no-verify` supprime la vérification de gw, `--tracks=c=…:h=0-1` limite l'écriture aux cylindres de test, sur les deux têtes, et `--precomp 0=0` applique 0 ns partout. |
| `0 ns : décalage résiduel moyen …` | Le décalage mesuré à cette valeur. Une mention `, illisibles : …` liste les cylindres non relus. |
| `Pente moyenne : …` | La variation du décalage pour 1 ns de précompensation, négative, puis le zéro de chaque cylindre. Un `*` signale une valeur extrapolée, un `^` une valeur plafonnée à 0 ns ou à la borne, un `!` un point isolé. |
| `Courbe ajustée : …` | Le type de courbe (« linéaire », « 1/rayon », « 1/rayon² », « monotone interpolée » ou « monotone par segments ») et le profil qui en découle. |
| `passe de vérification` | Le profil obtenu est écrit puis relu. Une seconde vérification, annoncée par `Calibration : passe de vérification 2/2 ciblée sur les cylindres modifiés : …`, porte sur les cylindres dont la valeur a changé. La ligne `Calibration : témoins de dérive, réécrits à leur valeur inchangée et relus pour mesurer l'écart du lecteur entre deux vérifications : …` liste les témoins qu'elle relit en plus. |
| `Résidu après vérification` | Le décalage restant, tel que relu : la dérive du lecteur n'en est pas retirée, et un témoin y figure avec sa relecture. Le résidu d'un point isolé est suivi de « (isolée) ». |
| `Dérive du lecteur …` | La dérive mesurée sur les témoins, ou la raison pour laquelle elle ne l'est pas : voir [Dérive du lecteur entre deux vérifications](Calibration-détails-techniques#dérive-du-lecteur-entre-deux-vérifications). |
| `Zone non reproductible …` | Les cylindres aux vérifications contradictoires, ramenés à la médiane : voir [Zone non reproductible](Calibration-détails-techniques#zone-non-reproductible). |
| `Cylindres non reproductibles …` | Les cylindres mis à part, avec leurs deux zéros : voir [Cylindres non reproductibles](Calibration-détails-techniques#cylindres-non-reproductibles). |
| `Bruit de mesure estimé : …` | Le bruit σ, le nombre de différences et les seuils du jugement des résidus (voir « Écarts retenus et écarts locaux » dans [Vérification](Calibration-détails-techniques#vérification)). Une ligne `Écarts locaux non retenus : …` peut suivre. Absente dans cet exemple : en test standard sans mesures complémentaires, il y a moins de 10 différences. |
| `Besoin au-delà de 300 ns, …` | Voir [Besoin au-delà de 300 ns](Calibration-détails-techniques#besoin-au-delà-de-300-ns). |

Viennent ensuite le bilan et le profil final, avec la valeur de chaque cylindre, dix par ligne. Suivent `Courbe obtenue avec le calcul de calibration v12.6.`, la ligne d'enregistrement du profil et, s'il y a lieu, celles du résultat douteux.

## Calibration par tête

Avec « Écriture lente » cochée, ou « Une courbe par tête (écriture lente et restauration) » dans la fenêtre de la carte « Calibrer le lecteur », la calibration enregistre une courbe par tête et laisse le profil commun inchangé. Les trois passes de mesure restent communes, mais le décalage est analysé face par face, et la vérification écrit chaque tête avec son profil. Une tête dont le décalage ne varie pas avec la précompensation écrite interrompt la calibration sans rien enregistrer : cette face n'a pas été écrite (voir [Écriture lente](Écriture-lente)).

## Calibration automatique

**Bibliothèque.** Le bouton « Écriture rapide » calibre si la courbe commune manque, « Écriture lente » si une courbe par tête manque. Ces boutons recalibrent aussi une calibration mesurée sur le contenu d'une image, avant l'arrivée du motif de test, et, en écriture lente, des courbes par tête antérieures à une calibration commune. Ils ne vérifient pas le lecteur qui a servi à une calibration existante. Une courbe d'un autre calcul compte comme absente, sauf si vous l'avez conservée. Le test utilisé est celui choisi dans « Calibration précomp : ».

Ces boutons recalibrent enfin une courbe qui a plus de 4 cylindres de moins que l'image, comptés comme pour la calibration : `Calibration … de la famille … mesurée sur … cylindres seulement, image de … cylindres : elle est refaite.` Une courbe plus longue que l'image est gardée : elle couvre les mêmes cylindres. Un format gw choisi non calibrable n'est jamais calibré automatiquement : `Format … non calibrable (…) : pas de calibration automatique, écriture avec le profil courant.` Les cas où ces boutons écrivent sans calibrer sont détaillés sur [Écriture lente](Écriture-lente) et [Formats et limites](Formats-et-limites).

**Restauration.** En mode secteur et double densité, la restauration ne refait jamais une calibration existante. Elle retient les deux courbes par tête si elles sont à jour, sinon la courbe commune appliquée aux deux têtes. Elle signale sans recalibrer les réserves « mesurée sur le contenu d'une image, avant le motif de test », « mesurée sur le lecteur A » (autre que la destination), « non convergée », « calcul de calibration v12.4, conservé (calcul actuel v12.6) », « courbe au plafond de … ns de son calcul » et « courbe de … cylindres pour une image de … ». Cette dernière signale une courbe qui a plus de 4 cylindres de moins que l'image de l'original. Elle ne calibre, par tête et en test fin, que si la famille n'a aucune calibration. Voir [Restaurer une disquette](Restaurer-une-disquette).

## Calibration rapide

### Référence et domaine

La référence est la courbe que l'écriture utiliserait : la courbe commune, ou les deux courbes par tête si « Écriture lente » est demandée. Une restauration accepte aussi la courbe commune, décalée séparément pour chaque tête (« forme commune, niveau mesuré par tête »). La calibration rapide est impossible dans ces cas :

- « aucune calibration commune pour la famille … » ou « aucune calibration par tête à jour pour la famille … » ;
- « référence mesurée sur le contenu d'une image, avant le motif de test » ;
- « référence mesurée sur le lecteur …, et non … » ;
- « référence antérieure à la calibration rapide (pente ou densité non enregistrée) », pour toute courbe antérieure à la 12.3 ;
- « trop peu de cylindres de mesure fiables dans la référence (…, 4 au moins) ».

Une calibration complète en test fin est alors faite d'abord depuis la Bibliothèque, ou proposée par « Calibrer ». Pendant une restauration, l'image est écrite avec la calibration existante. Une référence non convergée ou en test standard est acceptée, avec une note qui conseille une référence en test fin. Une courbe d'un autre calcul conservée à votre demande sert de référence si elle porte la pente et la densité, avec la note `Référence faite avec le calcul de calibration ….` Si elle finit au plafond de 300 ns de son calcul, le témoin du plafond mesure cette zone, et la courbe appliquée peut la porter jusqu'à la borne actuelle.

L'image est hors du domaine de la référence si son nombre de cylindres diffère de plus de 4, ou si la densité de son motif diffère de plus de 5 %. Elle est alors écrite avec la courbe du lecteur, sans mesure du niveau. Entre 2 et 5 % d'écart de densité, la mesure a lieu, avec une note. Une référence qui a plus de 4 cylindres de moins que l'image fait exception : une calibration complète en test fin est faite d'abord depuis la Bibliothèque, ou proposée par « Calibrer », comme sans référence. Une restauration écrit alors avec la calibration existante.

Depuis la carte « Calibrer le lecteur », le type de disquette tient lieu d'image, et les raisons en parlent : « type de … cylindres, référence de … », « densité de ce type différente de celle de la référence de … % (5 % au plus) ». Le mode rapide est alors grisé.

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
- **Forme très différente dès la première passe** : avant une écriture depuis la Bibliothèque, sauf juste après une référence faite sur une disquette sacrifiée, si le contrôle de forme échoue déjà avec des seuils doublés. La mesure s'arrête, le niveau estimé est retenu, non vérifié, et la fenêtre de décision propose une calibration complète.
- **Échec** : moins de 3 cylindres mesurables ; ou, en écriture lente ou en restauration, à partir de la deuxième passe, une tête dont le décalage ne varie pas avec la précompensation écrite. Ce dernier cas n'est conclu que si la pente mesurée reste supérieure à max(−0,2 ; −0,5 × p), alors que l'écart médian des précompensations écrites sur un même cylindre, multiplié par p, devait faire varier le décalage d'au moins 4 ns. L'écriture est annulée, et une restauration s'arrête.
- **Plafond, plancher ou trop peu de cylindres** : moins de 3 cylindres de niveau ont un zéro entre 0 ns et la borne. Le niveau estimé sur ceux-là est retenu, non vérifié, ou le niveau en cours s'il n'en reste aucun.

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

### Courbe appliquée et historique

Chaque valeur de la référence reçoit le niveau, bornée entre 0 ns et la borne actuelle. Une valeur au plafond du calcul de la référence n'est jamais abaissée : seul un niveau positif la relève. Les cylindres où la référence décalée dépasserait ces limites sont signalés. Une référence calculée avec une borne plus haute que la borne actuelle fait exception : ses valeurs au-dessus de la borne reçoivent le niveau, puis sont ramenées à la borne si elles la dépassent encore. Le journal le note par `Référence calculée avec une borne de … ns, au-delà de la borne actuelle (precompMaxNs = … ns) aux cylindres … : valeurs ramenées à … ns.` Ce n'est pas un plafond atteint : ni « support fatigué ? », ni fenêtre de décision. La zone au plafond de la référence dépend ensuite du témoin :

- **zéro mesuré au témoin**, à la borne au plus : la zone est interpolée linéairement jusqu'à ce zéro, depuis le dernier cylindre hors zone (`Zone plafonnée de la référence (c… à c…) : besoin mesuré au témoin c… : … ns ; zone interpolée jusqu'à cette valeur.`) ;
- **besoin au-delà de la borne au témoin** : la zone est portée jusqu'à la borne, jamais sous la référence relevée du niveau, et le témoin compte parmi les cylindres au plafond (`Zone plafonnée de la référence (c… à c…) : le besoin dépasse encore … ns au témoin c… ; zone portée jusqu'à … ns.`) ;
- **témoin non résolu** : la zone garde la référence, relevée du niveau s'il est positif, et une réserve le signale.

L'historique garde, par référence et par tête, les 10 derniers niveaux vérifiés de forme conforme ou approximative. À partir de 3 niveaux, une disquette qui dépasse de plus de 25 ns la médiane des 5 derniers au plus est signalée comme fatiguée. Si les 5 dernières disquettes, celle-ci comprise, s'écartent toutes de plus de 25 ns de la référence dans le même sens, le journal conseille de refaire la référence. Un résultat n'est repris au démarrage qu'avec la courbe de référence qui l'a produit, même date et même lecteur, et s'il vient du même algorithme de niveau.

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

Après chaque passe, une ligne `Niveau estimé : …` donne le niveau, son incertitude et l'écart de forme. `Niveau hors tolérance (…) : passe suivante à … ns.` annonce une passe de plus. Ce journal, la légende de la fenêtre « Courbe » et son tableau écrivent les nombres décimaux de la calibration rapide avec la virgule.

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

Un besoin au-delà de 300 ns sous la borne, des cylindres non reproductibles, une zone non reproductible de 12 ns d'écart au plus avec une dérive mesurée et des écarts locaux n'en sont pas. Les raisons d'une calibration rapide :

| Raison | Condition |
|---|---|
| « niveau non vérifié par une écriture du motif (… passe(s)) » | Niveau stable, 3 passes ou arrêt anticipé, sans relecture dans la tolérance. |
| « besoin au-delà de … ns sur la plupart des cylindres mesurés (support fatigué ?) » | Moins de 3 cylindres de niveau ont un zéro entre 0 ns et la borne, et plus de la moitié sont au plafond. |
| « précompensation nulle encore excessive sur la plupart des cylindres mesurés » | Même cas, avec plus de la moitié au plancher. |
| « niveau estimé sur … cylindre(s) de niveau seulement (… au plafond ou au plancher) » | Même cas, sans majorité au plafond ni au plancher. La forme n'est pas vérifiée. |
| « besoin hors de 0 à … ns aux cylindres de niveau …, loin du niveau de cette disquette : écartés du niveau » | Zéro hors de 0 ns à la borne, alors que la référence décalée y reste à plus de 15 ns de la limite dépassée. |
| « plafond de … ns atteint aux cylindres … (support fatigué ?) » | La référence décalée y dépasserait la borne, ou le témoin du plafond y mesure un besoin au-delà de la borne : ces cylindres restent à la borne, sous-compensés. Une référence ramenée à une borne abaissée n'en fait pas partie. |
| « précompensation nulle encore excessive aux cylindres … » | La référence décalée y descendrait sous 0 ns. |
| « forme non conforme à la référence : … » | Voir « Contrôle de la forme ». |
| « témoin du plafond c… non résolu : zone de c… à c… laissée à la référence (… ns, plafond de son calcul), relevée du niveau s'il est positif, sans mesure sur cette disquette » | Le témoin n'a pas donné de zéro confirmé. |

## Symboles de la fenêtre Courbe

| Symbole | Signification |
|---|---|
| Point plein | Valeur encadrée par deux mesures |
| Rond creux | Valeur extrapolée |
| Carré | Valeur plafonnée à 0 ns ou à la borne de sa courbe (400 ns par défaut, 300 ns pour une courbe d'un calcul antérieur à la 12.4) |
| Croix | Point isolé, écarté de la courbe |
| Anneau rouge | Mesure à plus de 15 ns et de trois incertitudes de la courbe |
| Trait vertical en pointillés | Changement de sens du besoin |
| Zone hachurée | Au-delà de la plus forte précompensation mesurée : valeurs extrapolées |
| Tirets et losanges | Courbe décalée et mesures du niveau de la dernière calibration rapide ; parmi ces mesures, une croix marque un écart isolé, un carré une mesure au plafond ou au plancher |

La légende reprend ces symboles ; « isolée » et « changement de sens » n'y figurent que si la courbe en comporte. Le nom de la forme apparaît dans le titre pour une courbe commune, dans la légende et le tableau pour des courbes par tête, suivi de « + corrections locales » si la vérification a corrigé la courbe. Le pas de graduation de l'axe des précompensations suit la plus forte valeur affichée : 20 ns jusqu'à 120 ns, 50 ns jusqu'à 400 ns, 100 ns au-delà. La fenêtre de décision utilise la même représentation.

## Limites

- **Test standard.** Une anomalie sur un cylindre non testé passe inaperçue ; seul le test fin mesure chaque cylindre.
- **Changements de sens.** La courbe en admet deux au plus. Un besoin plus irrégulier est lissé, et les écarts restants sont signalés.
- **Bornes.** Les passes de mesure s'arrêtent à 300 ns. Au-delà, la valeur d'un cylindre est extrapolée de ses mesures, parfois combinée avec la tendance de la courbe, puis mesurée par la vérification, qui la corrige une fois au plus. La courbe reste entre 0 ns et la borne, 400 ns par défaut : au-delà, une nouvelle calibration n'y change rien.
- **Dérive du lecteur.** Elle n'est mesurée qu'entre les deux vérifications, et seulement quand la première a changé la courbe : aucune mesure de dérive ne porte sur les passes de mesure. Le nombre de témoins, 10 au plus, et leur minimum de 6 sont provisoires.
- **Zone non reproductible.** La valeur retenue est la médiane de trois estimations, et non une mesure faite à cette valeur : son résidu n'est pas enregistré.
- **Préchauffage.** Sa durée est fixée par le réglage et la règle d'activité, sans mesure de la température du lecteur. « Passer le préchauffage » attend la fin de la lecture en cours, qui couvre en test fin tous les cylindres sur les deux têtes. Une disquette protégée en écriture n'est signalée qu'à la première écriture, après le préchauffage.
- **Format.** La mesure est calibrée pour le MFM double densité. Les formats simple face sont calibrés sur les deux faces, ce qui demande un lecteur double face. Le double pas, `step` du champ « Pistes : », n'est pas appliqué. Les formats Atari à 260 et 261 kbit/s sont mesurés à 2 µs par cellule. Voir [Formats et limites](Formats-et-limites#formats-gw-et-calibration).
- **Lecteur.** Seule la lettre ou le numéro de lecteur est enregistré avec la courbe : un lecteur remplacé sous la même lettre passe inaperçu. Chaque famille n'a qu'une courbe commune et une courbe par tête, pour tous les lecteurs : calibrer un autre lecteur, ou un type d'un autre nombre de cylindres, remplace la courbe de tous.
- **Version du calcul.** Une courbe d'un autre calcul n'est utilisée que si vous la conservez, telle quelle, sans être recalculée. Elle garde son verdict de convergence et la borne de son calcul, 300 ns avant le calcul 12.4.
- **Calibration rapide.** Elle suppose que la forme de la courbe tient au lecteur, ce qui n'a été observé que sur le matériel de l'auteur.
