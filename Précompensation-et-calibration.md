# Précompensation et calibration

## Principe

À la lecture d'une disquette MFM, une transition magnétique est repoussée par sa voisine la plus proche : un intervalle court encadré par deux longs est lu trop long, un intervalle de trois cellules encadré par deux courts est lu trop court. C'est le décalage de pic. La précompensation, `--precomp` de `gw write`, décale à l'écriture les transitions concernées pour compenser. Le besoin croît vers les cylindres intérieurs, où la densité linéaire des bits est la plus forte.

Un profil s'écrit `cylindre=nanosecondes`, avec des entrées séparées par `:`. Chaque entrée vaut pour son cylindre et les suivants : `0=70:40=100:65=140` applique 70 ns aux cylindres 0 à 39, 100 ns de 40 à 64, puis 140 ns. gw n'applique la précompensation qu'aux pistes à bits : images à bits ou à secteurs, et flux SCP ou RAW seulement s'ils sont décodés avec un `--format` ; un flux écrit tel quel ne la reçoit pas. Dans une même commande, la valeur est commune aux deux faces : pour une valeur par tête, voir [Écriture lente](Écriture-lente).

## Calibration automatique

La ligne « Calibration précomp » de l'onglet Écriture détermine le profil adapté au lecteur d'écriture, sans réglage manuel.

1. Choisir l'image à écrire. Elle fixe la famille, la densité du motif de test et le nombre de cylindres, lu dans le fichier : taille d'un ADF, enregistrements d'un IPF, en-tête d'un HFE, 80 à défaut. Il faut une image à bits ou à secteurs, double densité : une image haute densité est refusée (format gw à 500 ou 1 000 kbit/s comme `_hd`, `.1440` ou `raw.500`, format implicite d'un HDM, XDF, FDI, DIM, DCP, D2M ou D4M, ADF HD, IMD à 500 kbit/s, image secteur brute d'au moins 1 200 000 octets, IPF ou HFE à cellule courte). Elle est aussi refusée avec « Secteurs durs » ou « TG43 » cochés, et pour un IPF ou un HFE dont la cellule sort de 1 700 à 2 300 ns, plage que l'analyse sait mesurer. Son contenu n'est pas écrit, voir « Motif de test » ci-dessous.
2. Choisir le test :
   - **standard** : un cylindre sur dix plus le dernier, quelques minutes ;
   - **fin** : tous les cylindres, un quart d'heure environ.
3. Insérer une disquette vierge ou sans valeur, cliquer « Calibrer » et confirmer. Les cylindres de test, deux faces, sont écrasés à chaque passe.

Déroulement :

- **Passes de mesure.** Trois passes écrivent les cylindres de test avec une précompensation unique de 0, 100 puis 200 ns, et les relisent en flux sur trois tours. L'analyse mesure le décalage de pic résiduel, signé : positif, la précompensation est insuffisante ; négatif, excessive ; nul, idéale.
- **Valeur par cylindre.** Pour chaque cylindre testé, la valeur qui annule le décalage est interpolée entre les deux mesures de signes opposés qui l'encadrent, avec la pente locale, et accompagnée de son incertitude.
- **Passe d'encadrement.** Un cylindre encore sous-compensé à 200 ns, dont la valeur ne serait qu'extrapolée, est écrit à son estimation plus 80 ns, 300 ns au plus, puis remesuré : sa valeur est alors interpolée elle aussi. Une valeur qui reste extrapolée reçoit une incertitude élargie de 25 % de la distance extrapolée ; une valeur hors de 0 à 300 ns est plafonnée.
- **Courbe.** Une courbe croissante vers l'intérieur est ajustée sur ces valeurs, pondérées par leur incertitude. Trois formes sont essayées : linéaire en cylindre, en 1/rayon et en 1/rayon². Si aucune n'explique les mesures, par exemple un lecteur au comportement en coude, les mesures lissées sont interpolées de façon monotone. La courbe est évaluée pour chaque cylindre de l'image : une valeur entière en nanosecondes par cylindre, y compris entre les cylindres testés.
- **Vérification.** Une passe écrit le profil obtenu et mesure le résidu. Chaque mesure de vérification devient un point de plus pour son cylindre, et l'estimation est recalculée. Aux cylindres hors tolérance, 4 ns, élargie à trois erreurs-types quand la mesure est plus bruitée, la courbe est corrigée localement, puis une dernière passe vérifie.
- **Bilan.** Le journal signale les cylindres non convergés, dont le résidu reste hors tolérance après la dernière vérification ou que celle-ci n'a pas pu relire, les écarts entre la courbe et la mesure supérieurs à la fois à 15 ns et à trois incertitudes, typiquement un besoin non croissant lissé par la courbe, et les valeurs extrapolées ou plafonnées. Une calibration non convergée est signalée dans le journal, sur la ligne de calibration tant qu'une autre opération ne remplace pas ce texte, et par « NON CONVERGÉE » dans le titre de la fenêtre Courbe : refaire un test fin sur la zone, ou essayer une autre disquette.

La calibration compte quatre à six passes, passe d'encadrement comprise. Les relectures reprennent les options de lecteur de l'onglet Écriture : flippy, densel et fake index. Une barre de progression globale affiche la passe en cours, la phase et le temps restant estimé.

Le profil obtenu remplace celui de la famille de l'image, standard 2 µs ou long track 1,89 µs. Il est enregistré dans la configuration, et le profil Auto l'applique ensuite à toute image de la même famille. Si la case « Écriture lente » est cochée, la calibration enregistre à la place une courbe par tête et laisse le profil commun inchangé ; cette case est conservée d'une session à l'autre, voir [Écriture lente](Écriture-lente). Le bouton Arrêter interrompt la calibration sans modifier le profil.

## Effacer les calibrations

Le bouton « Effacer les calibrations », à droite de « Calibrer », supprime après confirmation toutes les courbes, communes et par tête, des familles standard et long track. Les profils de famille reprennent leurs valeurs d'origine, `0=70:40=100:65=140` en standard et `0=85:20=110:40=120:65=140` en long track, et le mode Auto les applique aussitôt. L'opération est irréversible et refusée pendant une calibration ou une écriture. Une écriture rapide ou lente recalibre ensuite automatiquement le lecteur.

## Motif de test

La calibration n'écrit pas les pistes de l'image : chaque passe écrit un motif généré, un HFE de données pseudo-aléatoires codées MFM, à la densité de l'image : 101 344 cellules par piste pour un ADF, soit 1 973,5 ns par cellule comme gw l'écrit avec l'horloge AmigaDOS, nombre de bits par piste pour un IPF ou un HFE, lu dans sa table des pistes (400 × débit pour un HFE v3), 2 µs par cellule pour les autres formats à secteurs. gw calant chaque piste sur un tour du lecteur, c'est ce nombre de cellules qui fixe la densité écrite. Toutes ses pistes ont la même richesse de motifs, de l'ordre de 3 000 occurrences de chaque contexte mesuré par piste.

La mesure compare des intervalles selon leurs voisins. Sur une piste pauvre de l'image, faite surtout d'intervalles courts, comme des secteurs vides, elle ne s'appuie plus que sur quelques dizaines d'en-têtes et de marques de synchronisation : le résultat est plus bruité, et biaisé de quelques nanosecondes, jusqu'à une quinzaine selon deux simulations indépendantes. Le motif rend la calibration indépendante de l'image choisie : seules sa densité, sa famille et son nombre de cylindres comptent. Le fichier `precomp-pattern.hfe` est créé dans `%TEMP%\GreaseweazleGUI\`.

L'analyse cale la cellule sur le motif, durée du tour divisée par son nombre de cellules connu : la médiane des intervalles, utilisée pour une image quelconque, dérive quand le décalage résiduel est grand. Une piste n'est retenue que si les quatre contextes comparés comptent chacun au moins 30 occurrences, et l'incertitude de la mesure vient de la dispersion mesurée dans ces contextes.

## Fenêtre « Courbe »

Le bouton « Courbe » affiche la courbe de la famille de l'image courante. Elle s'ouvre aussi en fin de calibration lancée par « Calibrer » ; après une calibration automatique depuis la bibliothèque, l'écriture enchaîne et la courbe reste accessible par ce bouton. On y trouve :

- les mesures par cylindre testé, avec leur incertitude et leur origine : point plein pour une valeur encadrée, rond creux pour une valeur extrapolée, carré pour une valeur plafonnée, anneau rouge pour un écart à la courbe supérieur à la fois à 15 ns et à trois incertitudes ;
- la courbe retenue, une valeur par cylindre, avec une zone hachurée au-dessus de la plus forte précompensation mesurée, où les valeurs ne sont qu'extrapolées ;
- « NON CONVERGÉE » en rouge dans le titre si le résidu reste hors tolérance après la dernière vérification, ou si un cylindre mesuré n'a pas pu y être relu ;
- le profil `--precomp` correspondant ;
- le tableau des valeurs par cylindre, avec l'origine de chaque mesure, l'écart à la courbe et le résidu de vérification, copiable.

## Limites

- **Anomalie d'un seul cylindre.** En test standard, une anomalie située sur un cylindre non testé passe inaperçue. Sur un cylindre testé, elle est mesurée, mais sa correction est interpolée sur les cylindres voisins non testés. Seul le test fin mesure chaque cylindre. Dans les deux cas, la courbe reste croissante : une anomalie ponctuelle est lissée sur ses voisins, pas reproduite telle quelle.
- **Format.** La mesure est calibrée pour le MFM double densité.
- **Lisibilité.** Une disquette illisible sur les cylindres de test ne donne aucune mesure exploitable ; le profil reste alors inchangé.
