# Onglet Écriture

L'onglet Écriture copie un fichier image (ADF, IPF, SCP, HFE...) sur une disquette. Tout le contenu de la disquette est remplacé : vérifiez que vous avez inséré la bonne.

La méthode conseillée passe par l'onglet « Bibliothèque ». Ses boutons « Écriture rapide » et « Écriture lente » règlent cet onglet, calibrent le lecteur si nécessaire, puis écrivent. Le bouton « ÉCRIRE LA DISQUETTE » de l'onglet Écriture sert quand vous voulez choisir chaque option vous-même : il ne fait jamais de calibration complète. Avant une écriture lente, « Écriture lente » comme « ÉCRIRE LA DISQUETTE » mesurent toutefois d'abord la disquette à écrire, si la case « Mesurer la disquette avant l'écriture lente (…) » est cochée : voir [La mesure de la disquette avant l'écriture](Écriture-lente#la-mesure-de-la-disquette-avant-lécriture).

![L'onglet Écriture après une écriture lente contrôlée](images/ecriture.png)

*L'onglet Écriture après une écriture lente contrôlée de `Workbench 1.3.adf` (gw simulé : les profils par tête affichés ne sont pas des mesures réelles).*

## Avant de commencer

- Le bandeau, en haut à droite, affiche « gw.exe prêt ».
- « Lecteur : » désigne votre lecteur : A ou B sur une nappe PC avec twist, 0 à 3 sur une nappe droite, cas typique d'un lecteur Amiga. Au démarrage, l'application sélectionne le premier lecteur qui répond (voir [Accueil](Autres-onglets#accueil)).
- « COM : » reste vide : la carte est détectée automatiquement.
- La disquette à écrire n'est pas protégée en écriture. Sur une 3,5", la fenêtre de protection doit être fermée ; sur une 5,25", l'encoche doit être découverte.
- Pour la première écriture d'un type d'image depuis la Bibliothèque, prévoyez si possible une [disquette sacrifiée](Glossaire#disquette-sacrifiée) : le lecteur sera calibré avant l'écriture.
- Une image haute densité (ADF HD, `ibm.1440`...) n'est jamais calibrée avant l'écriture. Pour qu'elle reçoive une courbe calibrée, calibrez d'abord le lecteur sur une disquette haute densité sacrifiée : voir [Calibrer en haute densité](Précompensation-et-calibration#calibrer-en-haute-densité).
- Une image FM (Acorn DFS, HFE en FM, IMD, D88), GCR (Commodore, Apple II, Macintosh) ou à codage propre au système est écrite sans précompensation et sans calibration : voir [Images FM, GCR et codages propres](#images-fm-gcr-et-codages-propres).
- Chaque lecteur a ses propres courbes de calibration : le lecteur choisi dans « Lecteur : » écrit avec les siennes, ou avec le profil d'origine s'il n'est pas calibré (voir [Courbes par lecteur](Précompensation-et-calibration#courbes-par-lecteur)).
- Pour une disquette destinée à un autre lecteur, celui d'un Amiga par exemple, faites une calibration croisée, puis choisissez ce lecteur dans la liste « Lecteur cible : » : voir [Écrire pour un lecteur cible](#écrire-pour-un-lecteur-cible).

## Pas à pas

### Depuis la Bibliothèque (conseillé)

1. Ouvrez l'onglet « Bibliothèque », ou cliquez sur la carte « Écrire une image sur une disquette » de l'onglet « Accueil ».
2. Choisissez le dossier de vos images dans « Racine : », puis retrouvez l'image dans l'arborescence ou avec « Recherche : ». Une image rangée dans une archive ZIP convient : elle est extraite dans un dossier temporaire avant l'écriture. L'onglet Écriture ne la garde pas à la fin de l'opération : pour l'écrire de nouveau, relancez-la depuis la Bibliothèque.
3. Cliquez sur l'image et insérez la disquette à écrire.
4. Cliquez sur « Écriture lente », la plus sûre, ou sur « Écriture rapide ». Pour choisir, voir [Écriture lente](Écriture-lente).
5. Si le lecteur n'est pas encore calibré pour ce type d'image, la fenêtre « Calibration precomp » s'ouvre avant toute écriture. La calibration écrit un motif de test plusieurs fois sur les mêmes pistes de la disquette insérée. Elle commence par préchauffer le lecteur, sans écrire, et la durée annoncée en tient compte. Trois réponses sont possibles :
   - **calibrer sur la disquette à écrire** : cliquez sur « Lancer la calibration ». Elle reçoit le motif de test, puis l'image ;
   - **l'épargner** : cochez « J'ai inséré une disquette sacrifiée : me redemander la disquette à écrire après la calibration ». Remplacez la disquette par une disquette sacrifiée, jamais par l'original, puis cliquez sur « Lancer la calibration ». À la fin, remettez la disquette à écrire et cliquez sur « Écrire l'image » ;
   - **renoncer** : « Annuler » n'écrit rien.

   L'avertissement attend votre réponse : rien n'est écrit tant qu'il est ouvert. Seule exception : avec la case « Écriture sans surveillance » cochée avant l'écriture, il se valide seul au bout de 120 secondes et lance la calibration sur la disquette insérée ; cocher la case de la disquette sacrifiée arrête ce compte à rebours (voir [Écriture sans surveillance](#écriture-sans-surveillance)). La fenêtre « Insérez la disquette à écrire », qui redemande la disquette à écrire après une calibration sur une disquette sacrifiée, n'a pas de compte à rebours : elle attend votre clic. Un résultat douteux ouvre une fenêtre de décision, qui attend aussi votre choix. Ces fenêtres sont décrites dans [Précompensation et calibration](Précompensation-et-calibration#lavertissement-avant-chaque-calibration). Après la première passe, la fenêtre « Contrôle de surface » peut aussi s'ouvrir, et le bouton « Refaire sur une autre disquette » de la fenêtre de décision annule l'écriture : voir [La calibration avant l'écriture](#la-calibration-avant-lécriture).
6. L'onglet Écriture s'affiche et montre la progression. Pendant une calibration ou un préchauffage, l'onglet « Accueil » la montre aussi, à la place de son titre (voir [Progression d'une calibration](Autres-onglets#progression-dune-calibration)). Une écriture lente commence par le préchauffage du lecteur, 5 minutes au plus par défaut, en général sauté juste après une calibration. Le bouton « Passer le préchauffage » de la barre du bas l'écourte : voir [Le préchauffage du lecteur](Écriture-lente#le-préchauffage-du-lecteur). Pendant le contrôle d'une écriture lente, l'onglet « Qualité & alignement » s'affiche et montre les pistes relues au fur et à mesure ; à la fin, l'application revient à l'onglet Écriture, qui affiche le verdict sous la ligne de calibration. L'onglet garde alors l'image écrite, prête pour une nouvelle écriture : voir [Ce que règlent les boutons de la Bibliothèque](#ce-que-règlent-les-boutons-de-la-bibliothèque).

Avec « Écriture lente » et une calibration par tête existante, la disquette à écrire est d'abord mesurée. C'est le rôle de la case « Mesurer la disquette avant l'écriture lente : précompensation mesurée sur l'image (environ 12 min) », cochée par défaut. Par défaut, la mesure se fait sur le contenu même de l'image : la fenêtre « Mesure de la disquette » annonce sa durée et propose « Mesurer puis écrire » ou « Écrire sans mesure ». L'image est ensuite écrite avec le facteur mesuré pour chaque tête. Avec « rapide, au motif » dans la liste « Mesure : », c'est la calibration rapide sur le motif de test : niveau de chaque tête et état de la surface. Dans les deux cas, laissez la disquette à écrire dans le lecteur, jamais une disquette sacrifiée. Au motif, une disquette nettement défectueuse ouvre la fenêtre « Disquette à écrire défectueuse », qui attend votre réponse. Voir [La mesure de la disquette avant l'écriture](Écriture-lente#la-mesure-de-la-disquette-avant-lécriture).

Avec « Test rapide : niveau et forme par disquette » choisi dans « Calibration précomp : », les deux boutons ne refont pas la calibration du lecteur. Avant chaque écriture, rapide ou lente, ils mesurent la disquette à écrire sur la courbe de la calibration complète du lecteur, sa référence : son niveau, et en écriture lente sa forme si elle diffère. Laissez-la dans le lecteur, jamais une disquette sacrifiée. Sans calibration complète utilisable comme référence, l'écriture est refusée et rien n'est écrit : faites d'abord la référence sur une disquette sacrifiée, avec la carte « Calibrer le lecteur » de l'Accueil. Après une courbe adaptée à la disquette, toutes les pistes sont contrôlées après l'écriture, même case « Contrôler toutes les pistes » décochée. Voir [La calibration rapide](Précompensation-et-calibration#la-calibration-rapide). La calibration rapide n'existe pas en haute densité : une image haute densité est écrite sans mesure du niveau.

Après une mise à jour qui change le calcul de calibration, la fenêtre « Calibrations d'un autre calcul » s'ouvre au démarrage. Si vous choisissez « Recalibrer (conseillé) », ou si vous la fermez sans choisir, ces courbes ne servent pas, y compris pour « ÉCRIRE LA DISQUETTE » : seul le profil « Manuel » garde les valeurs de ses champs. Le mode Auto applique les profils d'origine. Avec « Test standard » ou « Test fin », la prochaine écriture depuis la Bibliothèque qui a besoin de ces courbes calibre d'abord le lecteur, et « ÉCRIRE LA DISQUETTE » écrit sans calibrer. Avec « Test rapide », l'écriture d'une image calibrable en double densité est refusée sans nouvelle calibration complète du lecteur, à faire depuis la carte « Calibrer le lecteur » de l'Accueil. La prochaine restauration secteur par secteur en double densité calibre d'abord chaque tête en test fin. Prévoyez une disquette sacrifiée. Voir [Précompensation et calibration](Précompensation-et-calibration#calibrations-dun-autre-calcul).

### Avec le bouton « ÉCRIRE LA DISQUETTE »

Ce bouton écrit avec les réglages de l'onglet. Il ne fait jamais de calibration complète : il utilise le profil présent dans les champs de précompensation. En écriture lente, avec la case « Mesurer la disquette avant l'écriture lente (…) » cochée et le profil « Auto (selon image) », il mesure d'abord la disquette insérée, par défaut sur l'image, puis écrit avec le facteur ou le niveau mesuré. Avec « Test rapide : niveau et forme par disquette », il la mesure avant toute écriture, rapide ou lente, et refuse d'écrire sans référence utilisable.

1. Dans « Image : », choisissez le fichier avec le bouton dossier à droite du champ. Pour un ADF, « Format : » prend la valeur `amiga.amigados`.
2. Lisez le texte gris à droite du bouton « ÉCRIRE LA DISQUETTE » : il indique le profil de précompensation retenu et pourquoi, par exemple la cellule d'un IPF, ou la date et le lecteur d'une calibration. Un texte trop long pour ses deux lignes se termine par des points de suspension : survolez-le pour lire le texte complet.
3. Vérifiez les options avec le tableau [Réglages recommandés](#réglages-recommandés).
4. Insérez la disquette à écrire, puis cliquez sur « ÉCRIRE LA DISQUETTE ». Si la fenêtre manque de hauteur, faites défiler l'onglet pour faire apparaître le bouton. Sous le bouton, avec « Écriture lente » cochée, la case « Préchauffer le lecteur avant l'écriture lente (…) » fait précéder l'écriture d'un préchauffage du lecteur : voir [Écriture lente](Écriture-lente#le-préchauffage-du-lecteur). La case « Préchauffer le lecteur avant la calibration complète (…) » fait de même avant une calibration complète, et le champ « Durée du préchauffage : » règle la durée maximale des deux. La dernière case, « Mesurer la disquette avant l'écriture lente (…) », fait mesurer la disquette insérée avant l'image : voir [La mesure de la disquette avant l'écriture](Écriture-lente#la-mesure-de-la-disquette-avant-lécriture).

Pour calibrer avant d'écrire, utilisez le bouton « Calibrer » de la ligne « Calibration précomp : » (voir [Précompensation et calibration](Précompensation-et-calibration)). Avec « Test rapide : niveau et forme par disquette », cliquez sur « Calibrer », la disquette à écrire dans le lecteur : le profil mesuré est placé dans les champs de précompensation, pour cette seule disquette. Cliquez ensuite sur « ÉCRIRE LA DISQUETTE » sans changer d'image. Sans référence utilisable, « Calibrer » propose une calibration complète en test fin.

## Les deux boutons de la Bibliothèque

| | « Écriture rapide » | « Écriture lente » |
|---|---|---|
| Écriture | Une seule commande `gw write`, les deux têtes ensemble | Toute la tête 0, puis toute la tête 1, chacune avec sa précompensation |
| Contrôle | Vérification de chaque piste par gw | Vérification gw, puis relecture de toutes les pistes et réécriture des pistes faibles, 3 passes au plus |
| Calibration lancée si elle manque | Commune aux deux têtes | Une par tête |
| Avec « Test rapide : niveau et forme par disquette » | Niveau de la courbe commune mesuré sur la disquette, avant chaque écriture ; la forme n'est pas adaptée | Niveau de chaque courbe par tête mesuré sur la disquette, avant chaque écriture, et forme adaptée si elle diffère |
| Préchauffage du lecteur | Aucun avant l'écriture | Lectures sans écriture, 5 minutes au plus par défaut, avant l'écriture ou avant la mesure du niveau |
| Mesure de la disquette avant l'écriture | Aucune, hors « Test rapide » | Par défaut, mesure sur l'image, environ 12 minutes, si la calibration par tête existe et que la case « Mesurer la disquette avant l'écriture lente (…) » est cochée ; au motif selon la liste « Mesure : » |
| Facteur de précompensation | Facteur du lecteur, moyenne des deux têtes | Facteur mesuré sur la disquette, sinon facteur du lecteur, tête par tête |
| Durée | Effacement (disquette double densité), puis un passage d'écriture | Préchauffage, mesure de la disquette, effacement (disquette double densité), deux passages d'écriture, puis une relecture complète |

Les autres réglages qu'ils posent sont détaillés dans [Ce que règlent les boutons de la Bibliothèque](#ce-que-règlent-les-boutons-de-la-bibliothèque).

## Réglages recommandés

Ce sont les valeurs par défaut de l'onglet et, pour l'essentiel, celles que posent les boutons de la Bibliothèque. La colonne « Effet » donne l'option transmise à gw.

| Réglage | Conseillé | Effet |
|---|---|---|
| « Profil précomp. : » | « Auto (selon image) » | Choisit le profil selon l'image et applique vos calibrations. Une image haute densité ne reçoit jamais une courbe double densité : calibrable, elle reçoit celles de la famille « Haute densité 1 us » (voir [Image, profil et calibration](#image-profil-et-calibration)). Une image FM, GCR ou à codage propre est écrite sans précompensation (voir [Images FM, GCR et codages propres](#images-fm-gcr-et-codages-propres)). |
| « Effacer avant d'écrire » | Coché | Efface les pistes avant de les écrire. Indispensable sur une disquette déjà utilisée. En double densité, `gw erase --hfreq` les efface d'abord en haute fréquence, puis l'image est écrite sans `--pre-erase`. En haute densité, `--pre-erase` efface chaque piste juste avant son écriture. Voir [L'effacement avant l'écriture](#leffacement-avant-lécriture). |
| « Effacer les pistes vides » | Coché | `--erase-empty` : efface les pistes vides de l'image au lieu de les sauter avec leur ancien contenu (ligne gw `Erasing Track` sans `Writing Track`). |
| « Sans vérification » | Décoché | `--no-verify`, déconseillé : gw ne relit plus les pistes écrites, et son bilan devient `No tracks verified (Reason: Verify disabled)`. |
| « Essais : » | 10 | `--retries`, de 0 à 50 : réécritures d'une piste dont la vérification gw échoue. L'application transmet toujours la valeur du champ ; sans l'option, gw en ferait 3. |
| « Précompensation (--precomp) : » | Coché | Transmet le profil `cylindre=ns:cylindre=ns...` : chaque valeur s'applique à partir de son cylindre. Cochée d'office quand un profil est appliqué. Pour une image FM, GCR ou à codage propre, le profil n'est pas transmis, sauf avec « Manuel ». |
| « Écriture lente » | Selon le cas | Tête 0 puis tête 1, une précompensation par tête : voir [Écriture lente](Écriture-lente). |
| « Contrôler toutes les pistes » | Coché | Relit tout le disque après l'écriture et réécrit les pistes faibles : voir [Contrôle après écriture](Contrôle-après-écriture). |
| « Passes de réécriture : » | 3 | De 0 à 10 : nombre maximal de passes de réécriture des pistes faibles. 0 : contrôle seul. |
| « Préchauffer le lecteur avant l'écriture lente (…) », sous « ÉCRIRE LA DISQUETTE » | Coché | Écriture lente seulement : lectures `gw read` pendant la durée du préchauffage au plus, avant la première écriture. Voir [Le préchauffage du lecteur](Écriture-lente#le-préchauffage-du-lecteur). |
| « Préchauffer le lecteur avant la calibration complète (…) », juste en dessous | Coché | Lectures sans écriture des cylindres de test avant la première passe d'une calibration complète. Même réglage que la case de la carte « Calibrer le lecteur ». Voir [Le préchauffage du lecteur](Précompensation-et-calibration#le-préchauffage-du-lecteur). |
| « Durée du préchauffage : » | 5 | Durée maximale des deux préchauffages, en minutes : de 0 à 30, par demi-minute. 0 : aucun préchauffage, et les deux cases sont grisées. |
| « Écriture sans surveillance », à droite de la durée du préchauffage | Décoché | Prochaine écriture seulement : l'avertissement de calibration de la disquette à écrire se valide seul après 120 s sans réponse, et la fenêtre « Mesure de la disquette » ne s'affiche pas. La case se décoche à la fin de l'écriture et n'est pas enregistrée. Voir [Écriture sans surveillance](#écriture-sans-surveillance). |
| « Mesurer la disquette avant l'écriture lente : précompensation mesurée sur l'image (environ 12 min) », en dernier | Coché | Écriture lente seulement : la disquette à écrire est mesurée avant l'image, avec la mesure choisie dans la liste « Mesure : ». Son texte suit la liste : « … : niveau de précompensation et état de la surface (environ 1 min) » avec « rapide, au motif ». Décochée, l'écriture reçoit le facteur du lecteur. Avec « Test rapide : niveau et forme par disquette », elle devient « Mesurer la disquette avant l'écriture : toujours en « Test rapide » (…) », cochée et verrouillée. Avec un lecteur cible, elle est inactive, comme la liste « Mesure : ». Voir [La mesure de la disquette avant l'écriture](Écriture-lente#la-mesure-de-la-disquette-avant-lécriture). |
| « Mesure : », sous cette case | « sur l'image à écrire (environ 12 min) » | Écriture lente mesurée seulement. « sur l'image à écrire » : 40 cylindres de l'image écrits à trois niveaux de la courbe du lecteur et relus, puis l'image écrite au meilleur niveau, tête par tête, pour les images double densité MFM (voir [La mesure sur l'image à écrire](Précompensation-et-calibration#la-mesure-sur-limage-à-écrire)). « rapide, au motif (1 à 2 min) » : la calibration rapide. « complète, au motif (25 à 30 min) » : la mesure de la disquette à écrire sur tous ses cylindres, une courbe par tête, sans modifier la référence du lecteur (voir [La mesure complète de cette disquette](Précompensation-et-calibration#la-mesure-complète-de-cette-disquette)). |
| « Lecteur cible : », à droite de la liste « Mesure : » | « (même lecteur) » | Lecteur qui relira la disquette. « (même lecteur) » : écriture ordinaire, avec la courbe du lecteur du bandeau et le facteur de marque. Un autre lecteur : l'image est écrite avec la courbe croisée mesurée par « Calibrer pour un lecteur cible… », telle quelle, sans mesure de la disquette ; sans courbe croisée, l'écriture est refusée. Le choix est mémorisé pour chaque lecteur du bandeau. Voir [Écrire pour un lecteur cible](#écrire-pour-un-lecteur-cible). |
| « Options avancées » | Vides et décochées | Réservées à un matériel particulier (voir [Options avancées](#options-avancées)). |

gw ne vérifie pas un flux écrit tel quel (SCP ou RAW sans format) : son bilan est alors `No tracks verified (Reason: Verify unavailable)`. Il ne lui applique pas non plus la précompensation : l'application ne transmet alors pas `--precomp`, ne mesure pas la disquette avant l'écriture, et le journal le dit : `Image flux … écrite telle quelle (sans --format) : gw n'applique pas la précompensation à un flux, --precomp n'est pas transmis.`

Depuis la 12.10, une image FM (Acorn DFS, HFE en FM, IMD, D88), GCR (Commodore, Apple II, Macintosh) ou à codage propre au système (M2FM, Data General) est aussi écrite sans précompensation, avec le profil « Auto (selon image) » comme avec un profil forcé : la précompensation de gw et la courbe du lecteur ne valent que pour le MFM. Le journal le dit, avec l'origine du codage reconnu : `Image … en codage FM (format acorn.dfs.ss déduit de l'extension .ssd) : écrite sans précompensation, --precomp n'est pas transmis. La précompensation de gw et la courbe du lecteur ne valent que pour le MFM.` Voir [Images FM, GCR et codages propres](#images-fm-gcr-et-codages-propres).

Le bouton « Réinitialiser » de la barre inférieure rétablit ces valeurs, mais aussi **tous** les autres paramètres de l'interface, après confirmation. Ses effets sont décrits dans [Configuration et fichiers](Configuration-et-fichiers).

## Écriture sans surveillance

Par défaut, l'avertissement « Calibration precomp » attend votre réponse aussi longtemps qu'il le faut : une écriture qui doit d'abord calibrer s'y arrête tant que vous n'avez pas cliqué. Pour lancer une écriture et vous absenter, cochez avant de la lancer la case « Écriture sans surveillance », à droite du champ « Durée du préchauffage : ».

La case vaut pour la prochaine écriture, lancée par « ÉCRIRE LA DISQUETTE », par « Écriture rapide » ou « Écriture lente » de la Bibliothèque, ou par « RESTAURER LA DISQUETTE » de l'onglet « Restauration ». Elle a deux effets :

- **L'avertissement de calibration de la disquette à écrire**, celui de la calibration complète ou rapide qui précède l'écriture, affiche la ligne orange « Sans réponse, la calibration démarre automatiquement dans 120 s. ». Sans réponse, il se valide seul : la disquette insérée reçoit le motif de test, puis l'image. Cocher la case de la disquette sacrifiée arrête ce compte à rebours, comme saisir ou choisir une marque dans « Marque de la disquette insérée : ». Le délai de 120 s n'est pas réglable. Pour épargner la disquette à écrire d'une calibration complète, calibrez d'abord le lecteur sur une disquette sacrifiée, avec « Calibrer » ou la carte « Calibrer le lecteur ».
- **La fenêtre « Mesure de la disquette » ne s'affiche pas** : la mesure sur l'image démarre avec la dernière marque choisie (voir [La mesure sur l'image à écrire](Écriture-lente#la-mesure-sur-limage-à-écrire)).

Les autres fenêtres attendent toujours votre réponse : l'avertissement d'une calibration seule (bouton « Calibrer », carte « Calibrer le lecteur » de l'Accueil), ceux de la calibration croisée, de la calibration B, de la mesure complète de cette disquette et de la calibration complète proposée après une calibration rapide (« Calibration complète sur une disquette sacrifiée »), ainsi que « Insérez la disquette à écrire », « Contrôle de surface », la fenêtre de décision et « Disquette à écrire défectueuse ». Une écriture laissée sans surveillance peut donc s'arrêter sur l'une d'elles.

Le journal note :

- au lancement de l'écriture : `Écriture sans surveillance : l'avertissement de calibration de la disquette à écrire sera validé seul après 120 s ; une calibration seule n'est jamais concernée.` ;
- si personne n'a répondu à l'avertissement : `Calibration : avertissement validé automatiquement après 120 s sans réponse.` ;
- à la place de la fenêtre de la mesure sur l'image : `Mesure de la disquette : fenêtre non affichée (écriture sans surveillance) : mesure sur l'image, marque « … ».` ;
- à la fin : `Écriture sans surveillance : option décochée (fin de l'écriture).`

La case se décoche seule à la fin de l'écriture, aussi après une annulation ou une erreur. Elle n'est pas enregistrée : elle est décochée au démarrage de l'application. Cochée pendant une écriture déjà lancée, elle vaut pour la suite de celle-ci.

## Afficher la courbe de calibration

Le bouton « Courbe », à droite de « Profil précomp. : », affiche la courbe de précompensation calibrée pour la famille de l'image choisie, standard, long track ou haute densité, et pour le lecteur choisi dans « Lecteur : ». Il reste grisé pour un flux (SCP, RAW...) et tant que ce lecteur n'a aucune courbe pour cette famille. Changer de lecteur dans le bandeau ferme la fenêtre « Courbe ». Les courbes croisées ne s'affichent qu'à la fin de leur calibration (voir [Calibration croisée pour un lecteur cible](Précompensation-et-calibration#calibration-croisée-pour-un-lecteur-cible)). Avec « Écriture lente » cochée, il montre les courbes par tête si elles sont à jour, sinon la courbe commune. Décochée, il ne montre que la courbe commune : si vous n'avez fait que des écritures lentes, cochez la case pour l'activer.

Sans choisir d'image, la carte « Calibrer le lecteur » de l'onglet « Accueil » affiche la courbe d'un type de disquette : choisissez le type dans sa fenêtre, puis cliquez sur « Afficher la courbe » (voir [Calibrer depuis l'Accueil](Précompensation-et-calibration#calibrer-depuis-laccueil)). La fenêtre « Courbe » s'ouvre aussi d'elle-même à la fin d'une calibration lancée par « Calibrer ». Sa lecture est expliquée dans [Précompensation et calibration](Précompensation-et-calibration#afficher-la-courbe-de-calibration).

![Fenêtre Courbe : courbe monotone par segments, changement de sens en pointillés](images/courbe-segments.png)

*Une courbe monotone par segments : le trait vertical en pointillés marque le cylindre où le besoin de précompensation change de sens.*

## Écrire pour un lecteur cible

Une disquette destinée à un autre lecteur que celui qui l'écrit s'écrit avec une courbe croisée, mesurée par la calibration croisée. Par exemple, pour écrire avec un lecteur Sony branché en `A` des disquettes lues dans un Amiga équipé d'un lecteur TEAC, branché pour la calibration en `0`, faites d'abord la calibration croisée « A → 0 » (voir [Calibration croisée pour un lecteur cible](Précompensation-et-calibration#calibration-croisée-pour-un-lecteur-cible)), puis choisissez `0` dans la liste « Lecteur cible : ». L'écriture n'utilise que le lecteur qui écrit.

### La liste « Lecteur cible : »

Elle se trouve sur la ligne de la liste « Mesure : », à sa droite. Elle propose « (même lecteur) », le choix par défaut, puis les autres lecteurs de la liste « Lecteur : » du bandeau : `A`, `B` et `0` à `3`, sauf celui du bandeau.

- **« (même lecteur) »** : écriture ordinaire, avec la courbe du lecteur du bandeau, la mesure de la disquette et le facteur de marque.
- **Un autre lecteur** : l'image est écrite par le lecteur du bandeau avec la courbe croisée vers ce lecteur cible, telle quelle.

Le choix est mémorisé pour le lecteur du bandeau, celui qui écrit : choisir un autre lecteur dans « Lecteur : » affiche le choix fait pour lui. Chaque changement est noté au journal, par exemple `Lecteur cible des écritures du lecteur A : 0 (avant : (même lecteur)).` Le choix est enregistré dans la configuration, et gardé par « Réinitialiser » comme par « Effacer les calibrations ». L'infobulle de la liste résume les règles qui suivent.

### Ce qui change dans l'écriture

- **Le profil.** Avec « Auto (selon image) », les champs de précompensation reçoivent la courbe croisée de la famille de l'image ; avec « Standard 2 us » ou « Long track 1,89 us », celle de cette famille. En écriture lente, ce sont les courbes croisées par tête si elles existent et sont au moins aussi récentes que la courbe croisée commune ; sinon, la courbe commune pour les deux têtes. Le texte gris à droite de « ÉCRIRE LA DISQUETTE » nomme alors la courbe croisée entre ses parenthèses, à la place du profil du lecteur qui écrit, avec son sens, son test, sa date et son calcul : par exemple « Auto : image secteur (.adf) -> standard 2 us (courbes croisées A → 0 par tête, test fin, 09/11/2026 18:40, calcul v12.10) » en écriture lente, ou « … (courbe croisée A → 0, test standard, …, calcul v12.10) » en écriture rapide. Si les deux têtes n'ont pas la même date, chacune a la sienne (« …, tête 0 du …, tête 1 du …, calcul v12.10 ») ; une courbe commune en écriture lente donne « courbe croisée A → 0 pour les deux têtes, … ». Pour une image IPF, SCP ou HFE, la détection se réduit à l'extension, par exemple « Auto : image .ipf -> LONG TRACK (courbe croisée A → 0, …) », texte que reprend la ligne `Profil precomp : …` du journal ; avec un profil forcé, « Profil forcé : standard 2 us (courbe croisée A → 0, …) ».
- **Facteur 1.** La courbe croisée est écrite telle quelle. Le facteur de marque, mesuré par la relecture du lecteur qui écrit, ne vaut pas pour le lecteur cible : il n'est pas appliqué. Le journal le dit avant l'écriture, par exemple :

  ```
  Écriture pour le lecteur cible 0 : courbes croisées A → 0 par tête (Standard 2 us, test fin, tête 0 du 09/11/2026 18:40, tête 1 du 09/11/2026 18:40, calcul v12.10), facteur 1,00.
  Facteur de marque non appliqué : écriture pour le lecteur cible 0 (le facteur est mesuré par la relecture du lecteur A, il ne vaut pas pour le lecteur cible).
  ```

- **Champs remis au lancement.** Si les champs de précompensation ne portent plus la courbe croisée au moment d'écrire, par exemple après une calibration rapide qui y a placé une courbe adaptée, une modification à la main ou un changement de la case « Écriture lente », ils y sont remis avant l'écriture.
- **Ni mesure ni calibration.** La mesure de la disquette avant l'écriture, la calibration rapide et la calibration automatique ne sont pas proposées : elles reliraient avec le lecteur qui écrit, pas avec le lecteur cible. La case « Mesurer la disquette avant l'écriture lente (…) » et la liste « Mesure : » sont inactives, et l'infobulle de la case le dit : « Mesure de la disquette non disponible pour un lecteur cible : elle relirait avec le lecteur A, pas avec le lecteur cible 0. L'image est écrite avec la courbe croisée telle quelle. » Quand une mesure aurait eu lieu, au « Test rapide » par exemple, « ÉCRIRE LA DISQUETTE » note au journal `Mesure de la disquette avant l'écriture non faite : écriture pour le lecteur cible 0 (la mesure relirait avec le lecteur A). Écriture avec la courbe croisée telle quelle.`
- **Le contrôle après écriture** relit avec le lecteur qui écrit, pas avec le lecteur cible. Les pistes faibles pour le lecteur qui écrit sont réécrites comme d'habitude, car elles sont très probablement faibles aussi pour le lecteur cible. Le journal le rappelle avant le contrôle, et le verdict se termine par exemple par « (relu par le lecteur A, pas par le lecteur cible 0) ». Le juge final reste la relecture par le lecteur cible.

![L'onglet Écriture avec le lecteur cible 0 choisi : courbes croisées A → 0 dans les champs de précompensation](images/ecriture-lecteur-cible.png)

*L'onglet « Écriture » après la calibration croisée A → 0 en test fin, « Écriture lente » cochée et `0` choisi dans « Lecteur cible : » : les champs de précompensation portent les courbes croisées par tête, que nomme le texte gris à droite de « ÉCRIRE LA DISQUETTE », et la case de la mesure et la liste « Mesure : » sont inactives (gw simulé : ces valeurs ne sont pas des mesures réelles).*

**Sans effet.** Le lecteur cible ne change rien avec le profil « Manuel », dont le champ est transmis tel quel, avec la case « Précompensation (--precomp) : » décochée, ni pour une image écrite sans précompensation : flux écrit tel quel, image FM, GCR ou à codage propre. Le journal le dit, par exemple `Lecteur cible 0 sans effet sur cette écriture : profil Manuel, champ --precomp transmis tel quel.`

### Refus et messages

L'écriture pour un lecteur cible est refusée dans trois cas, sans rien écrire ni calibrer. La fenêtre « Écriture refusée » s'ouvre, et le journal reprend son texte. Avec « ÉCRIRE LA DISQUETTE », elle s'ouvre avant la confirmation d'une écriture partielle ; avec la Bibliothèque, avant toute calibration. Le texte gris l'annonce déjà, avant le clic.

| Cas | Message | Que faire |
|---|---|---|
| Aucune courbe croisée pour la famille de l'image | « Écriture refusée : Aucune courbe croisée A → 0 pour la famille Standard 2 us : lancez « Calibrer pour un lecteur cible… » (onglet Écriture, lecteur A dans le bandeau, lecteur cible 0), ou choisissez « (même lecteur) » dans la liste « Lecteur cible ». » ; texte gris : « ; lecteur cible 0 : aucune courbe croisée A → 0, écriture refusée (« Calibrer pour un lecteur cible… ») » | Faites la calibration croisée de cette famille, ou choisissez « (même lecteur) ». |
| Écriture rapide avec des courbes croisées par tête seulement, faites avec « Écriture lente » cochée | « Écriture refusée : Les courbes croisées A → 0 de la famille Standard 2 us sont par tête (calibration croisée faite avec « Écriture lente » cochée) : elles ne servent qu'à une écriture lente. … » ; texte gris : « ; lecteur cible 0 : courbes croisées A → 0 par tête, écriture rapide refusée (cochez « Écriture lente ») » | Cochez « Écriture lente », ou choisissez « Écriture lente » dans la Bibliothèque. Pour l'écriture rapide, refaites la calibration croisée case décochée : elle donne une courbe commune. |
| Image haute densité | « Écriture refusée : Écriture pour le lecteur cible 0 impossible en haute densité : la calibration croisée n'existe qu'en double densité (standard, long track). … » ; texte gris : « ; lecteur cible 0 : écriture refusée en haute densité (la calibration croisée n'existe qu'en double densité) » | Choisissez « (même lecteur) », ou le profil « Manuel ». |

**Depuis la Bibliothèque.** « Écriture rapide » et « Écriture lente » suivent les mêmes règles : jamais de calibration automatique ni de mesure de la disquette, avec la ligne `Écriture pour le lecteur cible 0 : ni calibration automatique ni mesure de la disquette (elles reliraient avec le lecteur A) ; écriture avec la courbe croisée telle quelle.`, et les mêmes refus. « Écriture rapide » demande une courbe croisée commune ; « Écriture lente » prend les courbes croisées par tête, à défaut la courbe commune. Après un refus, rien n'a été lancé : l'onglet « Écriture » retrouve ses réglages d'avant, le journal se termine par `Bibliothèque : écriture refusée, réglages de l'onglet Écriture rétablis (le préréglage de la Bibliothèque n'est pas enregistré) : ….`, et l'avis à côté de « ÉCRIRE LA DISQUETTE » dit « Bibliothèque : écriture refusée. Onglet Écriture rétabli : …. ».

**En restauration.** La copie est écrite de même pour le lecteur cible choisi ici, et la restauration refuse dès son lancement quand l'écriture serait refusée : voir [Restaurer pour un lecteur cible](Restaurer-une-disquette#restaurer-pour-un-lecteur-cible).

### Pas à pas : écrire pour un lecteur cible

1. Faites une fois la calibration croisée du lecteur qui écrit vers le lecteur cible, pour la famille et l'écriture voulues : courbe commune pour l'écriture rapide, courbes par tête pour l'écriture lente.
2. Choisissez le lecteur qui écrit dans « Lecteur : », `A` dans l'exemple, puis `0` dans la liste « Lecteur cible : ».
3. Choisissez l'image, puis lisez le texte gris : il doit nommer la courbe croisée, sans annoncer de refus.
4. Insérez la disquette à écrire dans le lecteur A, puis cliquez sur « ÉCRIRE LA DISQUETTE », ou passez par la Bibliothèque.
5. Relisez la disquette avec le lecteur cible, qui en est le juge final : dans l'Amiga, ou dans l'onglet « Qualité & alignement » avec `0` choisi dans « Lecteur : ». De retour sur `A`, la liste « Lecteur cible : » retrouve `0`.

## Ce que vous verrez

### Exemple : `Workbench 1.3.adf` avec « ÉCRIRE LA DISQUETTE »

Lecteur A, image `D:\Amiga\Workbench 1.3.adf`, réglages recommandés, « Écriture lente » décochée, aucune calibration encore faite. Avant le clic, le texte gris indique :

```
Auto : image secteur (.adf) -> standard 2 us (0=70:40=100:65=140)
```

Un ADF appartient toujours à la famille standard, celle des disquettes double densité. Faute de calibration, `0=70:40=100:65=140` est le profil d'origine. Après le clic, le journal affiche (extrait) :

```
Effacement haute fréquence avant l'écriture (disquette double densité, lecteur A) : pistes c=0-79:h=0-1, puis écriture sans pré-effacement.
>>> gw erase --drive=A --hfreq --tracks=c=0-79:h=0-1
T0.0: Erasing Track
…
>>> gw write --drive=A --erase-empty --retries=10 --precomp 0=70:40=100:65=140 --format=amiga.amigados "D:\Amiga\Workbench 1.3.adf"
Format amiga.amigados
Writing c=0-79:h=0-1
Precomp MFM, 0-:70ns, 40-:100ns, 65-:140ns
T0.0: Writing Track (Flux: …)
…
All tracks verified
Écriture : aucune piste n'a nécessité de nouvel essai.
<<< Terminé (code retour : 0, … s, … ligne(s) reçues)
```

La première ligne annonce l'effacement de la disquette, double densité comme tout ADF de 880 Ko. La commande `gw erase` efface en haute fréquence les 160 pistes que l'écriture va recevoir (voir [L'effacement avant l'écriture](#leffacement-avant-lécriture)). La commande `gw write` écrit ensuite l'image. `--drive=A` vient de « Lecteur : » ; un port saisi dans « COM : » ajouterait `--device=...`. Les autres options viennent des réglages du tableau ci-dessus. `--precomp 0=70:40=100:65=140` applique 70 ns du cylindre 0 au 39, 100 ns du 40 au 64, puis 140 ns. `--format=amiga.amigados` désigne le format AmigaDOS double densité : 80 cylindres, 2 faces, 11 secteurs de 512 octets par piste. « Pistes : » étant vide, gw écrit toutes les pistes du format.

Les lignes suivantes viennent de gw. `Writing c=0-79:h=0-1` annonce les cylindres 0 à 79 sur les têtes 0 et 1, et `Precomp MFM, …` la précompensation reçue, palier par palier. gw écrit chaque piste `T<cylindre>.<tête>`, que `gw erase` vient d'effacer. `All tracks verified` conclut une écriture réussie, et `code retour : 0` indique que gw s'est terminé sans erreur.

« Contrôler toutes les pistes » étant coché, l'application relit ensuite tout le disque :

```
Contrôle après écriture : relecture en flux de 160 piste(s) de l'image (3 tours).
>>> gw read --drive=A --revs=3 --tracks=c=0-79:h=0-1 "…\GreaseweazleGUI\check-r0-0.scp"
Contrôle après écriture : … intervalle(s) hors classe du raccord d'écriture de gw, dans la zone de ± 1 ms autour de l'index (jusqu'à … ms), non compté(s), sur … piste(s) relue(s) en 3 tours.
Contrôle complet : 160 piste(s) mesurée(s), 160 saine(s), 0 à surveiller, 0 critique(s) ou illisible(s).
CONTRÔLE APRÈS ÉCRITURE : 160/160 pistes saines
```

La ligne du raccord d'écriture est normale : gw laisse ce raccord près de l'index, et le contrôle ne le compte pas parmi les erreurs. Pendant la relecture, l'onglet « Qualité & alignement » s'affiche et montre les pistes relues au fur et à mesure ; à la fin, l'application revient à l'onglet Écriture. Le verdict s'affiche sous la ligne de calibration, et le détail de chaque piste reste dans l'onglet « Qualité & alignement ». Voir [Contrôle après écriture](Contrôle-après-écriture).

### La calibration avant l'écriture

Une calibration lancée par « Écriture rapide » ou « Écriture lente » se déroule comme toute calibration complète (voir [Précompensation et calibration](Précompensation-et-calibration)). Deux fenêtres peuvent s'ouvrir en chemin. Elles n'ont pas de compte à rebours : elles attendent votre réponse.

**Contrôle de surface.** La première passe écrit le motif de test sans précompensation, puis le relit. L'application en tire un contrôle de la disquette et de la vitesse du lecteur, résumé dans le journal par les lignes `Contrôle de surface (passe 1, …)` et `Contrôle de vitesse et de densité (passe 1) : …`. La fenêtre « Contrôle de surface » s'ouvre si la disquette paraît très défectueuse, si la densité relue n'est pas celle du motif, ou si le lecteur ne tourne pas à la vitesse de ce type de disquette :

- « Changer de disquette » : insérez une autre disquette, cochez « J'ai inséré une autre disquette », puis cliquez sur le bouton. Si c'est une disquette sacrifiée, cochez aussi « J'ai inséré une disquette sacrifiée : me redemander la disquette à écrire après la calibration » : la disquette à écrire vous sera redemandée à la fin. La calibration reprend à la première passe, avec les mêmes réglages et sans nouvel avertissement. Si vous calibrez déjà sur une disquette sacrifiée, la seconde case n'apparaît pas : insérez une autre disquette sacrifiée.
- « Continuer » : la calibration se poursuit sur cette disquette, puis l'image est écrite.
- « Arrêter », Échap ou la croix : la calibration s'arrête et l'image n'est pas écrite (`Écriture annulée : calibration interrompue.`).

Quand seule la vitesse du lecteur est en cause, la fenêtre commence par « Le lecteur ne tourne pas à la vitesse de ce type de disquette. » et ne propose pas « Changer de disquette » : une autre disquette n'y changerait rien. Une disquette douteuse sans défaut grossier n'ouvre pas cette fenêtre : elle donne une réserve de la fenêtre de décision, qui commence par « support : ». Quelques pistes défectueuses sont seulement notées au journal. Le détail du contrôle est dans [Le contrôle de surface de la première passe](Précompensation-et-calibration#le-contrôle-de-surface-de-la-première-passe).

**« Refaire sur une autre disquette ».** La fenêtre de décision propose ce bouton quand une réserve peut venir de la disquette : calibration non convergée, plafond atteint, précompensation nulle encore excessive, vérifications contradictoires, contrôle de surface. Avant une écriture, il **annule l'écriture**. La courbe obtenue est mise de côté, la calibration précédente rétablie, puis la même calibration est refaite sur une autre disquette sacrifiée. Le journal note :

```
Écriture annulée : calibration refaite sur une autre disquette ; relancez l'écriture depuis la Bibliothèque une fois la courbe choisie.
```

À la fin de la seconde calibration, une fenêtre compare les deux courbes et vous en choisissez une. Relancez ensuite le même bouton de la Bibliothèque : si vous avez conservé une courbe, il écrit sans recalibrer. Voir [Refaire sur une autre disquette](Précompensation-et-calibration#refaire-sur-une-autre-disquette).

### Échec de vérification d'une piste

Si la vérification d'une piste échoue, gw la réécrit : `T12.0: Writing Track (Verify Failure: Retry #1)`. La barre d'état affiche alors `essai 1`, et le journal liste en fin d'écriture les pistes concernées, par exemple `Pistes ayant nécessité de nouveaux essais : 12.0 (x1)`. Quelques nouveaux essais isolés sont sans gravité. Si les 10 essais échouent, gw s'arrête sur `** FATAL ERROR:` suivi de `Failed to verify Track 12.0`, avec le code retour 1.

## En cas de problème

| Situation | Que faire |
|---|---|
| `Disk is Write Protected` après `Command Failed:`, puis `ERREUR : l'effacement a échoué …` ou `ERREUR : opération incomplète, …` | La disquette est protégée en écriture. Retirez la protection, puis relancez l'écriture. En double densité, l'effacement qui précède l'écriture la signale le premier. En écriture lente, ce message n'arrive qu'après le préchauffage du lecteur. |
| `ERREUR : l'effacement a échoué (« Command Failed » de gw, code 0) : …`, sans `Disk is Write Protected` | gw a refusé l'effacement qui précède l'écriture, et l'image n'a pas été écrite. Les pistes déjà effacées sont vierges. Vérifiez le lecteur, le câble USB et l'alimentation, puis relancez l'écriture. |
| `Effacement avant l'écriture : … : pré-effacement de chaque piste (--pre-erase), comme avant.` | Cette écriture double densité garde le pré-effacement, pour la raison donnée : option de lecteur, flux SCP sans module d'analyse ou pistes de l'image inconnues. Si « Densel : » est en cause, voir [L'effacement avant l'écriture](#leffacement-avant-lécriture). |
| Écriture arrêtée en cours, par « Arrêter » ou une erreur de gw | En double densité, les pistes sont effacées avant d'être écrites : celles qui restaient à écrire sont vierges. Relancez l'écriture complète de l'image. |
| « Fichier image introuvable. » | Le chemin de « Image : » ne mène à aucun fichier. Choisissez l'image avec le bouton dossier. |
| `Sector image requires a disk format to be specified`, ou fenêtre « Format requis » depuis la Bibliothèque | Une image IMG, IMA, ST ou DSK (sans signature CPC) ne contient pas sa géométrie. Choisissez son format dans « Format : », par exemple `ibm.720` ou `atarist.720`, puis relancez. |
| `Failed to verify Track …`, ou nombreux nouveaux essais | Disquette usée, têtes encrassées ou précompensation inadaptée. Essayez une autre disquette, nettoyez les têtes (carte « Nettoyer les têtes du lecteur » de l'Accueil : voir [Nettoyer les têtes](Nettoyer-les-têtes)), passez à l'[écriture lente](Écriture-lente) ou calibrez. |
| « Calibration non prise en charge pour le format … : … » au clic sur « Calibrer » | Le format choisi dans « Format : » n'est pas calibrable : FM, GCR, codage propre, secteurs durs, très haute densité (ED), 360 tr/min... La raison suit le nom du format. Écrivez sans calibrer : une image FM, GCR ou à codage propre est écrite sans précompensation, les autres gardent le profil courant. |
| « Image … en codage … : pas de calibration (elle ne mesure que le MFM), écriture sans précompensation. » au clic sur « Calibrer » | L'image est reconnue FM, GCR ou à codage propre à son extension ou à son en-tête, sans format choisi. Écrivez sans calibrer : voir [Images FM, GCR et codages propres](#images-fm-gcr-et-codages-propres). |
| « Calibration non prise en charge pour cette image haute densité (…) : … » | Seule la haute densité MFM à 1 µs par cellule et à 300 tr/min se calibre. L'image reçoit le profil d'origine de sa famille double densité. Pour une image IMG, IMA, ST ou DSK, la parenthèse « image secteur de … octets » signale une image jugée haute densité à sa seule taille, faute de format : choisissez son format dans « Format : », par exemple `ibm.1440`, pour la rendre calibrable. |
| `Image haute densité (…) : pas de calibration … à jour pour la famille Haute densité 1 us (…) : écriture avec le profil …` | Le lecteur n'a pas de courbe haute densité à jour pour ce mode d'écriture : l'image est écrite avec le profil indiqué, sans calibration automatique. Pour calibrer, utilisez la carte « Calibrer le lecteur » de l'Accueil, ou « Calibrer » dans cet onglet avec l'image choisie, sur une disquette haute densité sacrifiée. Pour l'écriture lente, demandez une courbe par tête. |
| Fenêtre « Contrôle de surface » pendant la calibration | La disquette insérée paraît très défectueuse, ou le lecteur ne convient pas à ce type de disquette. Voir [La calibration avant l'écriture](#la-calibration-avant-lécriture). |
| Fenêtre « Disquette à écrire défectueuse » avant une écriture lente | La mesure de la disquette l'a trouvée nettement défectueuse. « Arrêter » n'écrit pas l'image, « Écrire quand même » l'écrit. Voir [Si la disquette à écrire paraît défectueuse](Écriture-lente#si-la-disquette-à-écrire-paraît-défectueuse). |
| `Mesure de la disquette avant l'écriture non faite : …` | La disquette n'a pas été mesurée, et la ligne en donne la raison : profil autre qu'Auto, précompensation décochée, champ « Pistes : » limité, image à une seule face ou calibration inutilisable comme référence. Voir [Règles de la mesure de la disquette](Écriture-lente#règles-de-la-mesure-de-la-disquette). |
| Fenêtre « Mesure de la disquette » avant une écriture lente | C'est la mesure sur l'image, environ 12 minutes. « Mesurer puis écrire » la lance, « Écrire sans mesure » écrit tout de suite avec le facteur du lecteur, « Fermer » n'écrit rien. Voir [La mesure sur l'image à écrire](Écriture-lente#la-mesure-sur-limage-à-écrire). |
| `Mesure sur l'image non faite (…) : calibration rapide au motif avant cette écriture.` | L'image ou le contexte ne se prête pas à la mesure sur l'image ; la raison est entre parenthèses. Voir [Règles de la mesure de la disquette](Écriture-lente#règles-de-la-mesure-de-la-disquette). |
| Fenêtre « Écriture refusée » : « Écriture refusée : Aucune courbe croisée … → … pour la famille … : lancez « Calibrer pour un lecteur cible… » … » | Un lecteur cible est choisi, mais aucune courbe croisée n'existe pour ce couple de lecteurs et la famille de l'image. Rien n'a été écrit. Faites la calibration croisée, ou choisissez « (même lecteur) » : voir [Refus et messages](#refus-et-messages). |
| Fenêtre « Écriture refusée » : « … sont par tête (calibration croisée faite avec « Écriture lente » cochée) : elles ne servent qu'à une écriture lente. … » ou « … impossible en haute densité : … » | Écriture rapide avec des courbes croisées par tête seulement, ou image haute densité pour un lecteur cible. Rien n'a été écrit. Voir [Refus et messages](#refus-et-messages). |
| `Lecteur cible … sans effet sur cette écriture : …` | Le lecteur cible ne change rien à cette écriture, pour la raison donnée : profil « Manuel », précompensation décochée, image flux, FM, GCR ou à codage propre. Rien n'est à faire si c'est voulu. |
| Après un changement de « Lecteur : », le bouton « Courbe » est grisé et le texte gris annonce le profil d'origine | Ce lecteur n'a pas encore de courbe pour cette famille : chaque lecteur a ses propres courbes depuis la 12.10, et un lecteur sans calibration écrit avec le profil d'origine. Calibrez-le : voir [Courbes par lecteur](Précompensation-et-calibration#courbes-par-lecteur). |
| `Image … en codage … (…) : écrite sans précompensation, --precomp n'est pas transmis. …` | Normal depuis la 12.10 pour une image FM, GCR ou à codage propre, en profil Auto ou forcé ; la parenthèse dit comment le codage a été reconnu. Pour appliquer quand même une précompensation, choisissez « Manuel » : voir [Images FM, GCR et codages propres](#images-fm-gcr-et-codages-propres). |
| `Profil manuel sur une image en codage … : --precomp … est transmis tel quel ; sans type=fm ou type=gcr, gw y applique la règle du MFM.` | Votre champ est transmis à gw sans changement. Ajoutez-y `type=fm` ou `type=gcr`, parmi les éléments séparés par `:`, pour que gw applique la règle de ce codage. |
| `CONTRÔLE APRÈS ÉCRITURE : … piste(s) encore faible(s) après … passe(s) de réécriture : …  ->  autre type de disquette ou usure, non distingués ; essayez une autre disquette` | Des pistes restent faibles après les réécritures. Le verdict ne présume pas la cause : une disquette d'un autre type que celle de la calibration, ou usée à cet endroit, donne le même résultat. Essayez une autre disquette ; si les mêmes pistes restent faibles sur plusieurs disquettes, c'est le lecteur. Voir [Si des pistes restent faibles](Contrôle-après-écriture#si-des-pistes-restent-faibles). |
| `CONTRÔLE APRÈS ÉCRITURE interrompu par une erreur gw à la passe … : … piste(s) faible(s) ou non remesurée(s) : …  ->  disquette ou lecteur en défaut, non distingués` | gw a échoué pendant une réécriture. Lisez son erreur dans le journal : le verdict ne dit pas si la disquette ou le lecteur est en cause. Voir [Contrôle après écriture](Contrôle-après-écriture#garde-fous). |
| « Une opération est déjà en cours : attendez sa fin ou cliquez sur « Arrêter ». » dans la Bibliothèque | Une écriture lancée depuis la Bibliothèque, ou une restauration, est en cours : une seule opération de la Bibliothèque à la fois. Attendez la fin, ou cliquez sur « Arrêter » dans la barre du bas. |
| `Bibliothèque : opération terminée. L'onglet Écriture garde l'image de l'opération, … ; ses autres réglages sont rétablis (…) …`, puis `Champ Pistes : « … » retiré, il visait l'image précédente (…).` ou `Image … à une seule face : h=… placé dans le champ Pistes, …` | Normal depuis la 12.10 : l'onglet Écriture garde l'image écrite depuis la Bibliothèque. Vérifiez l'image et le champ « Pistes : » avant de cliquer sur « ÉCRIRE LA DISQUETTE ». Voir [Ce que règlent les boutons de la Bibliothèque](#ce-que-règlent-les-boutons-de-la-bibliothèque). |
| `Image … extraite d'une archive ZIP : l'onglet Écriture ne la garde pas, …` | Le fichier extrait est temporaire, et une autre archive peut le remplacer : l'onglet Écriture retrouve son image d'avant. Pour écrire de nouveau cette image, relancez-la depuis la Bibliothèque. |
| `Écriture annulée : calibration refaite sur une autre disquette ; …` | Vous avez cliqué sur « Refaire sur une autre disquette ». Choisissez la courbe à la fin de la seconde calibration, puis relancez le même bouton de la Bibliothèque. |
| Le bouton « Courbe » reste grisé | Voir [Afficher la courbe de calibration](#afficher-la-courbe-de-calibration). Des courbes d'un autre calcul en attente de votre choix, ou abandonnées par « Recalibrer (conseillé) », ne s'affichent pas. |
| Fenêtre « Protection contre la copie » avant l'écriture d'une image SCP | Voir [Image SCP à pistes non reproductibles](#image-scp-à-pistes-non-reproductibles). N'écrivez jamais une telle image sur une disquette d'origine. |
| `Écriture annulée : la disquette à écrire n'a pas été remise après la calibration.` | L'image n'est pas écrite, mais la calibration est enregistrée. Insérez la disquette à écrire et relancez le même bouton : il écrit sans recalibrer. |
| L'image a été écrite sur la disquette sacrifiée | Les disquettes n'ont pas été échangées avant « Écrire l'image ». L'application ne vérifie pas la disquette insérée. Insérez la disquette à écrire et relancez le même bouton : la calibration est enregistrée. |
| `Écriture refusée : le test rapide n'a pas de référence utilisable pour cette image (…). Rien n'a été écrit.` | « Test rapide : niveau et forme par disquette » est choisi, mais le lecteur n'a pas de calibration complète utilisable pour ce type d'image. Faites-la sur une disquette sacrifiée, avec la carte « Calibrer le lecteur » de l'Accueil, ou choisissez un autre test. Voir [Activer le test rapide](Précompensation-et-calibration#activer-le-test-rapide). |
| Fenêtre « Calibration complète sur une disquette sacrifiée » | La calibration rapide n'a pas pu adapter la forme de la disquette, et vous avez cliqué sur « Calibration complète ». Elle ne démarre jamais seule. Voir [Quand la forme ne peut pas être adaptée](Précompensation-et-calibration#quand-la-forme-ne-peut-pas-être-adaptée). |
| `Mesure complète de cette disquette non conservée : l'écriture a été annulée. …` | gw a échoué pendant le nouvel essai des cylindres non convergés d'une mesure complète : rien n'est enregistré, la référence du lecteur reste en place. Vérifiez le lecteur et la disquette, puis relancez l'écriture. Voir [La mesure complète de cette disquette](Précompensation-et-calibration#la-mesure-complète-de-cette-disquette). |
| Autre `Écriture annulée : …` ou `Calibration : …` | Après un `Écriture annulée`, l'image n'est pas écrite, et la fin du message en donne la raison. Si une calibration a eu lieu, la disquette garde le motif de test sur les cylindres calibrés. Voir « En cas de problème » dans [Précompensation et calibration](Précompensation-et-calibration#en-cas-de-problème), puis [Dépannage](Dépannage). |

Pour les autres cas, voir [Dépannage](Dépannage).

## Détails techniques

### Image, profil et calibration

- **« Image : »** accepte IPF, ADF, SCP, HFE, IMG, ST, DSK, RAW, D64, IMD... Choisi avec le bouton dossier, un ADF reçoit le format `amiga.amigados`, ou `amiga.amigados_hd` pour un ADF haute densité, reconnu à sa taille (1 802 240 octets pour un ADF HD standard). Toute autre image remet le format à `(auto)`.
- **« Format : »** : `(auto)` ne transmet aucun `--format`, ce qui est obligatoire pour IPF, SCP et HFE. Liste : `amiga.amigados`, `amiga.amigados_hd`, `atarist.720`, `atarist.800`, `atarist.880`, `ibm.360`, `ibm.720`, `ibm.1440`, `ibm.scan`, `commodore.1541`, `mac.800`, `raw.250`, `raw.500`. La saisie libre est possible. Le rôle de chaque format est décrit dans [Formats et limites](Formats-et-limites).
- **« Profil précomp. : »**
  - « Auto (selon image) » mesure la [cellule](Glossaire#cellule) de l'image, la durée d'un bit : bits par piste d'un IPF ou d'un HFE, débit d'un HFE v3, flux d'un SCP. Pour un HFE en FM ou Apple II, enregistré à double débit, la cellule est comptée à sa valeur réelle d'après l'en-tête (voir [Codage de l'image](Formats-et-limites#codage-de-limage)). Une cellule inférieure à 1 950 ns désigne une image long track ; sinon, le profil standard 2 µs s'applique. Les images secteur (ADF, IMG, ST) sont standard par définition. Voir [Formats et limites](Formats-et-limites#détection-de-la-haute-densité).
  - Une image haute densité MFM à 300 tr/min (ADF HD, `ibm.1440`, IPF ou HFE de cellule 900 à 1 100 ns...) relève de la famille « Haute densité 1 us ». Elle reçoit la courbe calibrée de cette famille si elle existe : la courbe commune, ou en écriture lente les courbes par tête si elles sont à jour. Le texte gris le dit, par exemple « Auto : image haute densité (…) -> profil calibré Haute densité 1 us (…) » avec la courbe commune. Sans courbe, elle reçoit le profil d'origine `0=70:40=100:65=140` : « Auto : image haute densité (…) -> profil d'origine Haute densité 1 us (0=70:40=100:65=140), non calibré : calibrez le lecteur en haute densité (carte « Calibrer le lecteur » de l'Accueil) ».
  - Une image haute densité non calibrable (très haute densité, codage propre, 360 tr/min, image secteur ou IMD reconnue haute densité à sa taille ou à son débit sans format haute densité choisi) reçoit le profil d'origine de sa famille double densité, jamais une courbe calibrée : « … : calibration non disponible pour cette image ».
  - « Standard 2 us » ou « Long track 1,89 us » force le profil de cette famille. « Manuel » ne modifie jamais les champs de précompensation. Pour une image FM, GCR ou à codage propre, un profil forcé remplit les champs mais n'est pas transmis ; seul « Manuel » transmet son champ tel quel (voir [Images FM, GCR et codages propres](#images-fm-gcr-et-codages-propres)).
  - Sans calibration, les profils d'origine sont `0=70:40=100:65=140` en standard et en haute densité, et `0=85:20=110:40=120:65=140` en long track. Une calibration de la famille les remplace. Une courbe faite avec un autre calcul de calibration n'est utilisée que si vous l'avez conservée (voir [Calibrations d'un autre calcul](Précompensation-et-calibration#calibrations-dun-autre-calcul)).
- **Facteur appliqué.** En profil « Auto (selon image) », une image double densité écrite avec une courbe du lecteur du bandeau reçoit un facteur par tête : facteur mesuré sur l'image juste avant, sinon facteur du lecteur. Une écriture pour un lecteur cible reçoit le facteur 1 : la courbe croisée est écrite telle quelle (voir [Écrire pour un lecteur cible](#écrire-pour-un-lecteur-cible)). Quand le facteur diffère de 1, le texte gris à droite de « ÉCRIRE LA DISQUETTE » se termine par « ; facteur appliqué à l'écriture : tête 0 × …, tête 1 × … », ou en écriture rapide par « ; facteur appliqué à l'écriture rapide : × …, moyenne des deux têtes ». Les champs de précompensation gardent la courbe du lecteur : le facteur s'applique au lancement de l'écriture, et le journal donne les profils transmis à gw. Les mesures sur l'image faites avec un autre calcul de calibration ne comptent plus : tant qu'aucune nouvelle mesure n'est faite, le facteur du lecteur vaut 1. Voir [Le facteur du lecteur](Précompensation-et-calibration#le-facteur-du-lecteur).
- **« Calibration précomp : »** choisit le test, y compris pour les calibrations lancées par les boutons de la Bibliothèque : « Test standard : 1 cylindre sur 10 » (quelques minutes), « Test fin : tous les cylindres » (environ 25 minutes pour 80 cylindres en double densité, effacement compris) ou « Test rapide : niveau et forme par disquette ». « Calibrer » lance ce test sans écrire d'image. Une calibration complète commence par le préchauffage du lecteur si la case « Préchauffer le lecteur avant la calibration complète (…) » est cochée, et contrôle la disquette à sa première passe (voir [La calibration avant l'écriture](#la-calibration-avant-lécriture)). Voir [Précompensation et calibration](Précompensation-et-calibration).
  - Avec une image haute densité calibrable, « Calibrer » calibre la famille « Haute densité 1 us », en test standard ou fin, une courbe par tête si « Écriture lente » est cochée. En « Test rapide », il répond « Calibration rapide non applicable à cette image : la haute densité n'a pas encore de calibration rapide : faites une calibration complète. ». La carte « Calibrer le lecteur » de l'Accueil fait la même calibration sans image (voir [Calibrer en haute densité](Précompensation-et-calibration#calibrer-en-haute-densité)).
  - Pour une image IMG, IMA ou ST, la calibration prend le nombre de cylindres du format choisi dans « Format : », 35 au moins : 40 pour `ibm.360`. L'avertissement l'indique, par exemple « 40 cylindres d'après le format ibm.360 ». Sans format, elle en prend 80.
  - « Calibrer » refuse un format de gw 1.23 qui n'est pas calibrable : FM, GCR, codage propre, secteurs durs, très haute densité (ED), 360 tr/min, cellule hors plage ou balayage (`ibm.scan`). Le message « Calibration non prise en charge pour le format … : … » en donne la raison.
- **« Calibrer pour un lecteur cible… »**, le bouton à icône entre « Calibrer » et « Effacer les calibrations », lance la calibration croisée : le lecteur du bandeau écrit le motif de test, un autre lecteur le relit, et vous déplacez la disquette de l'un à l'autre à chaque demande. Voir [Calibration croisée pour un lecteur cible](Précompensation-et-calibration#calibration-croisée-pour-un-lecteur-cible).
- **« Effacer les calibrations »** supprime, après confirmation, toutes les courbes de tous les lecteurs, haute densité et courbes croisées comprises, y compris celles d'un autre calcul en attente de votre choix, les niveaux mesurés, la mémoire par marque et les facteurs mesurés sur l'image. Les profils d'origine reviennent, et le facteur des écritures suivantes revient à 1. Le lecteur cible choisi est gardé : les écritures pour lui sont refusées jusqu'à une nouvelle calibration croisée. S'il y avait une courbe haute densité, la confirmation rappelle que la haute densité reprend son profil d'origine, sans calibration automatique. **L'opération ne s'annule pas dans l'application** : seule la copie de la configuration faite juste avant permet de revenir en arrière (voir [Revenir à une calibration précédente](Configuration-et-fichiers#revenir-à-une-calibration-précédente)). La confirmation dit aussi ce que font ensuite les écritures : avec « Test standard » ou « Test fin », la Bibliothèque recalibre et « ÉCRIRE LA DISQUETTE » écrit sans calibrer ; avec « Test rapide », l'écriture est refusée jusqu'à une nouvelle calibration complète ; la restauration d'une copie secteur par secteur en double densité calibre chaque tête en test fin (voir [Effacer les calibrations](Précompensation-et-calibration#effacer-les-calibrations)).

### Images FM, GCR et codages propres

La précompensation de gw et la courbe du lecteur ne valent que pour le MFM. Depuis la 12.10, une image FM (Acorn DFS, HFE en FM, IMD, D88), GCR (Commodore, Apple II, Macintosh) ou à codage propre au système (M2FM, Data General) est écrite sans précompensation, avec le profil « Auto (selon image) » comme avec « Standard 2 us » ou « Long track 1,89 us » : `--precomp` n'est pas transmis, même case « Précompensation (--precomp) : » cochée. Jusqu'à la 12.9, ces images recevaient la précompensation du MFM.

- **Comment le codage est reconnu.** Dans cet ordre : le format choisi dans « Format : » (`commodore.1541`, `acorn.dfs.ss`…) ; sinon le format que gw déduit de l'extension (`.d64`, `.d71`, `.do`, `.po`, `.ssd`, `.dsd`…) ; sinon l'en-tête de l'image : octet d'encodage d'un HFE, mode de la première piste d'un IMD, drapeau de densité du premier secteur d'un D88. Sans indication, l'image est supposée MFM et écrite comme avant. Les règles sont dans [Formats et limites](Formats-et-limites#codage-de-limage).
- **Ce que vous voyez.** Avec « Auto (selon image) », le texte gris à droite de « ÉCRIRE LA DISQUETTE » annonce par exemple « Auto : image en codage FM (format acorn.dfs.ss déduit de l'extension .ssd) -> sans précompensation (--precomp n'est pas transmis) ». Avec un profil forcé, il se termine par « ; image en codage … (…) : --precomp n'est pas transmis ». Au lancement, le journal le redit, avec l'origine du codage : `Image … en codage GCR (format commodore.1541) : écrite sans précompensation, --precomp n'est pas transmis. La précompensation de gw et la courbe du lecteur ne valent que pour le MFM.`
- **Ni calibration ni mesure.** Depuis la Bibliothèque comme avec « ÉCRIRE LA DISQUETTE », ces images ne déclenchent ni calibration automatique ni mesure de la disquette avant l'écriture lente, et le journal l'indique : `Image … en codage FM : pas de calibration (elle ne mesure que le MFM), écriture sans précompensation.` « Calibrer » refuse aussi une image FM ou GCR reconnue à son extension ou à son en-tête, avec le même message. Le contrôle après écriture est bloqué pour une image FM ou GCR (voir [Contrôle après écriture](Contrôle-après-écriture)).
- **Profil « Manuel ».** Votre champ est transmis tel quel, y compris sur ces images : c'est le moyen d'appliquer quand même une précompensation. Précisez-y `type=fm` ou `type=gcr`, parmi les éléments séparés par `:` ; sinon gw y applique la règle du MFM, et le journal avertit : `Profil manuel sur une image en codage … : --precomp … est transmis tel quel ; sans type=fm ou type=gcr, gw y applique la règle du MFM.`
- **Secteurs durs.** Les disquettes à secteurs durs suivent le codage de leur format : North Star en FM (`northstar.fm.ss`, `northstar.fm.ds`), sans précompensation ; Micropolis et North Star en MFM, avec précompensation, comme avant.

### L'effacement avant l'écriture

La case « Effacer avant d'écrire » fait disparaître l'ancien contenu des pistes avant leur écriture. Sa méthode dépend de la densité de l'image.

- **Double densité.** L'application efface d'abord en haute fréquence, avec le lecteur qui écrit, exactement les pistes que l'écriture va recevoir (`gw erase --hfreq`). gw écrit ensuite l'image sans `--pre-erase`. En écriture lente, l'effacement suit le préchauffage et précède la commande de la tête 0. Le journal donne les pistes effacées : `Effacement haute fréquence avant l'écriture (disquette double densité, lecteur …) : pistes …, puis écriture sans pré-effacement.`
- **Haute densité.** gw efface chaque piste en continu juste avant de l'écrire, et avant chaque nouvel essai (`--pre-erase`). La méthode haute fréquence n'a pas été essayée en haute densité.
- **Case décochée.** Rien n'est effacé avant l'écriture.

**Pourquoi.** Dans nos essais, une disquette double densité écrite par un lecteur haute densité, puis relue par un lecteur double densité comme celui d'un Amiga, a gagné environ 60 ns de [marge de lecture](Glossaire#marge-de-lecture). Le gain vaut aussi par-dessus un ancien contenu écrit par un autre lecteur. Le pré-effacement en continu faisait perdre 35 à 65 ns de marge. N'effacez donc pas une disquette en continu juste avant de l'écrire, avec un aimant ou avec le bouton « EFFACER » d'une version antérieure à la 12.8.2. L'écriture efface elle-même ses pistes.

**Autres opérations.** En double densité, elles effacent aussi en haute fréquence, chacune ses propres pistes :

- chaque réécriture du contrôle après écriture efface ses seules pistes juste avant de les écrire, même case décochée ;
- chaque passe d'une calibration, complète ou rapide, vérifications comprises, efface d'abord les pistes qu'elle écrit, même case décochée ;
- chacune des trois passes de la mesure sur l'image efface ses pistes, case cochée ;
- le bouton « EFFACER » de l'onglet « Outils » efface toujours en haute fréquence, quelle que soit la disquette.

**Cas qui gardent le pré-effacement.** Une écriture double densité garde le pré-effacement de chaque piste dans quelques cas, avec une ligne au journal qui commence par « Effacement avant l'écriture : ». Les options « Secteurs durs », « TG43 » et « Densel : » l'imposent, car `gw erase` ne les prend pas en charge. Un flux SCP dont la densité est inconnue, faute de module d'analyse, le garde aussi. Une image dont l'application ne connaît pas les pistes le garde enfin : voir [Effacement avant l'écriture](Formats-et-limites#effacement-avant-lécriture). Sur un lecteur 3,5 pouces dont la broche 2 n'est pas câblée, « Densel : » est sans effet : laissez-le à « (non) ».

**« Effacer les pistes vides ».** gw efface en continu les pistes absentes de l'image, qui ne portent pas de données.

**Durée.** L'effacement ajoute environ une minute à l'écriture d'une disquette entière. Les durées annoncées le comptent : environ une minute et demie de plus pour la mesure sur l'image, environ cinq minutes pour la mesure complète ou le test fin.

**Arrêt et échec.** Comme les pistes sont effacées avant l'écriture, un arrêt de gw pendant l'écriture laisse vierges celles qui restaient à écrire. Après une erreur de gw pendant une réécriture du contrôle, ces pistes sont comptées illisibles et citées au journal : `Contrôle après écriture : piste(s) effacée(s) en haute fréquence et non réécrite(s) après l'arrêt de gw : …`. Après un clic sur « Arrêter » pendant une réécriture, elles restent vierges sans être citées : réécrivez l'image. Quand le Greaseweazle refuse un effacement, gw l'écrit au journal (`Command Failed`) mais rend un code de succès. L'application le traite comme une erreur et ne lance pas l'écriture qui devait suivre. En restauration, sur une disquette identique à l'original, chaque tête est effacée juste avant son écriture : voir [Restaurer une disquette](Restaurer-une-disquette).

### Options avancées

| Option | Effet |
|---|---|
| « Pistes : » | `--tracks`. Vide : toutes les pistes du format (`c=0-81:h=0-1` sans format). Syntaxe ci-dessous. |
| « Densel : » | `--densel=H` ou `--densel=L` : force le signal density select, broche 2, sur les lecteurs qui l'exploitent. « (non) » : rien n'est transmis. |
| « Fake index : » | `--fake-index`, par exemple `300rpm` ou `200ms`, pour un lecteur sans capteur d'index. |
| « Diskdefs : » | `--diskdefs` : fichier de définitions de formats personnalisé (`.cfg`). Vide : formats intégrés à gw. |
| « Face B flippy (--reverse) » | `--reverse`, pour la face B d'une disquette flippy. |
| « Secteurs durs (--hard-sectors) » | `--hard-sectors`. |
| « TG43 lecteur 8 pouces (--gen-tg43) » | `--gen-tg43`, pour les lecteurs 8 pouces. |

gw refuse de combiner « Fake index » et « Secteurs durs », ainsi que « Densel » et « TG43 ».

Le champ « Pistes : » assemble des éléments séparés par `:` :

| Élément | Sens | Exemple |
|---|---|---|
| `c=` | Cylindres : nombres et plages séparés par des virgules, pas possible | `c=0-79`, `c=24`, `c=0-7,9-12`, `c=0-79/2` |
| `h=` | Têtes, 0 et/ou 1 | `h=0`, `h=0-1` |
| `step=` | Pas physiques de la tête entre deux cylindres | `step=2` : disquette 40 pistes dans un lecteur 80 pistes |
| `h0.off=`, `h1.off=` | Décalage de cylindre physique d'une tête | `h1.off=-1` |
| `hswap` | Inverse les têtes physiques | `hswap` |

Un élément absent garde la valeur du format : `h=1` seul écrit tous les cylindres du format sur la tête 1, et `c=0:h=0` la seule piste 0 de la face 0. Pour réécrire le cylindre 24 sur les deux faces, saisissez `c=24` : gw annonce `Writing c=24:h=0-1`, et le contrôle ne relit que ces pistes. Videz le champ ensuite.

**Écriture partielle.** Le champ « Pistes : » est gardé d'une session à l'autre. Quand il retire des pistes de l'image (`c=`, `h=`) ou change le pas du lecteur (`step=` autre que 1), « ÉCRIRE LA DISQUETTE » demande d'abord confirmation, avant toute mesure ou écriture :

- la fenêtre « Écriture partielle » nomme l'image et les pistes, par exemple « Seules les pistes c=24 de Workbench 1.3.adf seront écrites (2 piste(s) sur les 160 de l'image). », puis rappelle que le champ est gardé et qu'il suffit de le vider pour écrire toute l'image. « Écrire ces pistes » continue ; « Fermer » n'écrit rien : « Écriture annulée : écriture partielle non confirmée, rien n'a été écrit. » ;
- si aucune piste de l'image n'est retenue, elle le dit : aucune donnée de l'image ne sera écrite, et les pistes du champ seront effacées si « Effacer les pistes vides » est cochée ;
- avec `step=` seul, la fenêtre s'intitule « Pas du lecteur modifié », avec « Écrire avec ce pas » ;
- `hswap`, `h0.off` et `h1.off` ne demandent pas de confirmation. La Bibliothèque et la restauration retirent `c=` et `h=` de leur préréglage, et ne passent pas par cette fenêtre.

Le contrôle après écriture ne relit que les pistes du champ : « Contrôle après écriture : relecture en flux de … piste(s) de l'image, celles du champ Pistes (« … ») (3 tours). ».

### Ce que règlent les boutons de la Bibliothèque

- **Réglages appliqués** : image entière, profil « Auto (selon image) », effacement avant l'écriture, effacement des pistes vides, vérification gw, 10 essais, précompensation transmise. « Écriture lente » ajoute tête 0 puis tête 1, contrôle de toutes les pistes et 3 passes de réécriture. « Écriture rapide » écrit les deux têtes en une commande, sans contrôle complet des pistes.
- **Options conservées** : les options de lecteur (flippy, densel, fake index, diskdefs, secteurs durs, TG43) décrivent le matériel et restent telles quelles. Dans « Pistes : », `step`, `h0.off`, `h1.off` et `hswap` sont gardés, `c=` et `h=` sont retirés. Le journal l'annonce : `Champ Pistes : éléments de lecteur conservés (…).`
- **Faces** : si le nombre de faces de l'image est inconnu (IMG, ST, IMD, D64...), les deux boutons décochent « Effacer les pistes vides » : gw n'écrit alors que les pistes présentes dans l'image. Pour une image à une seule face (IPF ou HFE qui le déclarent), « Écriture rapide » place `h=0` ou `h=1` dans « Pistes : ». « Écriture lente » n'écrit déjà que les faces de l'image. Un ADF a toujours deux faces. Un SCP donne ses faces par sa table des pistes : « Effacer les pistes vides » reste cochée, et les pistes absentes du fichier sont effacées au lieu de garder leur ancien contenu.
- **Format** : un ADF est écrit en `amiga.amigados`, ou en `amiga.amigados_hd` selon sa taille. Une image secteur sans géométrie (IMG, IMA, ST, DSK sans signature CPC) ouvre la fenêtre « Format requis », avant toute calibration, tant qu'aucun format n'a été choisi pour elle dans l'onglet Écriture. Choisissez-le, puis cliquez de nouveau sur le bouton : ce choix ne vaut que pour la même source. La calibration prend alors les cylindres de ce format, 35 au moins. Les autres images passent en `(auto)`, et gw déduit le format.
- **Calibration automatique** : « Écriture rapide » calibre la courbe commune, « Écriture lente » les courbes par tête, quand elles manquent au lecteur du bandeau pour la famille de l'image, sauf en haute densité et sauf pour un lecteur cible (voir [Écrire pour un lecteur cible](#écrire-pour-un-lecteur-cible)). Une courbe plus courte que l'image de plus de 4 cylindres est aussi refaite, sur les cylindres de l'image : `Calibration … de la famille … mesurée sur … cylindres seulement, image de … cylindres : elle est refaite.` Les règles complètes sont dans [Calibration : détails techniques](Calibration-détails-techniques#calibration-automatique).
- **Écriture sans calibration automatique** : flux (SCP, RAW...), image FM, GCR ou à codage propre, reconnue au format choisi, à l'extension ou à l'en-tête (écrite sans précompensation : `Image … en codage … : pas de calibration (elle ne mesure que le MFM), écriture sans précompensation.`), image haute densité, image dont la densité n'est pas établie (IMD, TD0, D88, MSA, DSK CPC... en MFM), format de gw 1.23 choisi dans « Format : » et non calibrable (secteurs durs en MFM, 360 tr/min, cellule hors plage, balayage), IPF ou HFE dont la cellule sort de 1 700 à 2 300 ns, « Secteurs durs » ou « TG43 » cochés, module d'analyse indisponible. Le journal en donne la raison, par exemple `Format … non calibrable (…) : pas de calibration automatique, écriture avec le profil courant.`, ou `Image haute densité (…) : pas de calibration automatique, écriture avec le profil courant.` pour une image haute densité non calibrable, qui reçoit le profil d'origine de sa famille. Le contrôle après écriture a ses propres exclusions : la liste de référence et ses critères sont dans [Formats et limites](Formats-et-limites).
- **Image haute densité calibrable** : jamais de calibration automatique, ni de calibration rapide. Le journal dit quelle calibration est appliquée, par exemple `Image haute densité (format haute densité amiga.amigados_hd) : calibration commune de la famille Haute densité 1 us du … appliquée par le mode Auto ; jamais de calibration automatique en haute densité.` Sans courbe à jour, il donne le profil écrit et la façon de calibrer : `Image haute densité (…) : pas de calibration commune à jour pour la famille Haute densité 1 us (aucune courbe) : écriture avec le profil 0=70:40=100:65=140, sans calibration automatique (jamais en haute densité). Pour calibrer : carte « Calibrer le lecteur » de l'Accueil, ou bouton « Calibrer » de l'onglet Écriture, avec une disquette haute densité sacrifiée.` En écriture lente, sans courbes par tête, la courbe commune s'applique aux deux têtes, et la parenthèse le précise.
- **Une opération à la fois** : pendant une écriture lancée depuis la Bibliothèque, ou pendant une restauration, « Écriture rapide » et « Écriture lente » refusent une nouvelle opération : « Une opération est déjà en cours : attendez sa fin ou cliquez sur « Arrêter ». » Attendez la fin, ou cliquez sur « Arrêter » dans la barre du bas.
- **À la fin de l'opération** : depuis la 12.10, l'onglet Écriture garde l'image écrite, son format et sa source, prêts pour une nouvelle écriture ou un contrôle ; vos autres réglages d'écriture sont rétablis, et le préréglage de la Bibliothèque n'est pas enregistré. Le journal le résume (`Bibliothèque : opération terminée. L'onglet Écriture garde l'image de l'opération, … ; ses autres réglages sont rétablis (…) et le préréglage de la Bibliothèque n'est pas enregistré.`), et un avis à côté de « ÉCRIRE LA DISQUETTE » le rappelle. Les faces de l'image gardée sont recalculées pour vos réglages : pour une image à une seule face, `h=0` ou `h=1` est placé dans « Pistes : », si bien que « ÉCRIRE LA DISQUETTE » n'écrit que cette tête ; quand le nombre de faces est inconnu, « Effacer les pistes vides » est décochée ; un `c=` ou un `h=` qui visait l'image précédente est retiré du champ, avec une ligne au journal. Vérifiez l'image affichée et le champ « Pistes : » avant de cliquer sur « ÉCRIRE LA DISQUETTE ». L'image n'est gardée que si son écriture a commencé : après un refus, ou une calibration annulée ou arrêtée avant l'écriture, tout est rétabli. Une image extraite d'une archive ZIP n'est jamais gardée, car son fichier extrait est temporaire : pour l'écrire de nouveau, relancez-la depuis la Bibliothèque. Après « Arrêter », l'image gardée n'est peut-être pas entièrement écrite : pour reprendre avec le préréglage de la Bibliothèque, relancez-la depuis la Bibliothèque ; « ÉCRIRE LA DISQUETTE » l'écrirait avec les réglages de l'onglet.

### Image SCP à pistes non reproductibles

Certaines protections contre la copie reposent sur des [bits faibles](Glossaire#bits-faibles-et-zone-instable) : une zone de la piste se relit différemment à chaque tour. Une image SCP garde ces variations, mais gw n'écrit que le premier tour d'un flux : sur la disquette écrite, ces bits sont figés, et la protection risque de ne pas fonctionner.

Avant d'écrire une image SCP, depuis « ÉCRIRE LA DISQUETTE » comme depuis la Bibliothèque, l'application analyse le flux de chaque piste (« Analyse de l'image flux... » dans la barre d'état). Le résultat resservira tant que le fichier ne change pas. Si des pistes changent d'un tour à l'autre, le journal les liste, puis la fenêtre « Protection contre la copie », sous le bandeau « Image protégée contre la copie », demande confirmation. Par exemple, pour une image `Jeu.scp` (nom et pistes donnés à titre d'exemple) :

```
L'image Jeu.scp contient 2 piste(s) dont le contenu change d'un tour à l'autre (0.0, 79.1) : bits faibles d'une protection contre la copie probable.

gw n'écrit que le premier tour de chaque piste : ces bits seront figés et la protection risque de ne pas fonctionner sur la disquette écrite. N'écrivez jamais cette image sur une disquette d'origine.
```

- « Fermer », la croix ou Échap n'écrivent rien : `Écriture annulée : image protégée non écrite.` La touche Entrée ne lance rien.
- Pour écrire l'image, cochez « La disquette du lecteur A n'est pas une disquette d'origine », puis cliquez sur « Écrire quand même », qui reste grisé tant que la case n'est pas cochée. Le contrôle après écriture ne réécrit pas ces pistes, ni celles que l'image porte déjà critiques ou illisibles, signalées au journal sans question. S'il ne les relit pas saines, ou s'il y relit une zone instable, il ne les compte pas parmi les pistes saines et son verdict les nomme à part.

Le contrôle traite de même, sans fenêtre, les pistes qui ont déjà plus de 2 erreurs par tour dans l'image : protection comme Copylock, ou défaut d'origine. Une réécriture ne les corrigerait pas. Le journal du contrôle les cite (`Contrôle : … piste(s) déjà hors norme dans l'original, non réécrite(s) : …`), et un verdict favorable les nomme à part. Une écriture ratée sur ces pistes n'est donc pas détectée.

L'état des pistes de l'image est jugé avec les seuils de jitter Standard (120 / 250 ns), quel que soit le réglage de l'onglet « Accueil ». Le test déterminant reste l'essai de la disquette écrite sur la machine d'origine. Les critères de l'analyse, et le cas des images IPF, HFE v3 et EDSK, dont gw reproduit les zones faibles, sont dans [Formats et limites](Formats-et-limites#protections-à-bits-faibles). L'analyse n'a pas lieu pendant une restauration, qui traite elle-même les pistes non reproductibles de l'original (voir [Restaurer une disquette](Restaurer-une-disquette)).

### Pendant l'écriture

- Avant chaque lancement, le journal affiche la commande exacte, précédée de `>>>`. La ligne `<<< Terminé` donne le code retour, la durée et le nombre de lignes reçues de gw.
- La barre d'état indique la piste en cours, la progression, par exemple `piste 12.0  (25/160, 16 %)`, et le numéro d'essai s'il y en a un.
- En double densité, l'écriture commence par l'effacement `gw erase --hfreq`, après le préchauffage éventuel. Un arrêt après l'effacement laisse vierges les pistes qui restaient à écrire (voir [L'effacement avant l'écriture](#leffacement-avant-lécriture)).
- « Arrêter » interrompt gw et toute la séquence en cours, y compris entre deux commandes : `*** Interrompu par l'utilisateur ***`. Les onglets restent verrouillés pendant une opération. Pendant une écriture lancée depuis la Bibliothèque, ou pendant une restauration, la Bibliothèque refuse une nouvelle opération.
- Pendant le préchauffage d'une écriture lente ou d'une calibration, « Passer le préchauffage » s'ajoute à la barre du bas : voir [Le préchauffage du lecteur](Écriture-lente#le-préchauffage-du-lecteur).
- Une erreur de gw (code retour différent de 0) arrête la séquence : `Séquence interrompue : gw a retourné une erreur.`
- Si gw se termine avec le code 0 sans sa ligne de bilan (`All tracks verified`, `No tracks verified...` ou `... tracks verified...`), l'application signale une opération incomplète (`ERREUR : opération incomplète, …`) et n'enchaîne aucune étape. C'est le cas d'une disquette protégée en écriture : gw affiche `Command Failed:`, la commande refusée et `Disk is Write Protected`. Pour un effacement refusé, le message est `ERREUR : l'effacement a échoué (« Command Failed » de gw, code 0) : …`.
- La case « Chrono » du bandeau ajoute `--time` : gw termine par `Time elapsed: … seconds`.

### Pendant une restauration

L'onglet « Restauration » écrit la copie par cet onglet, avec des règles plus strictes : écriture lente, 20 essais, 5 passes de réécriture et contrôle de toutes les pistes. Il ne refait jamais une calibration existante, et ne calibre chaque tête, en test fin, que si le type d'image n'a aucune calibration. En mode secteur et en double densité, quels que soient la case « Mesurer la disquette avant l'écriture lente (…) » et le test choisi, il mesure la disquette de destination qui n'est pas l'original : le niveau de la calibration existante, et sa forme si elle diffère, ou toute sa courbe avec « complète, au motif (25 à 30 min) » dans la liste « Mesure : ». La mesure sur l'image ne se fait pas en restauration : avec « sur l'image à écrire », la destination reçoit la calibration rapide, puis la copie le facteur du lecteur. Une copie exacte du flux n'est jamais mesurée. En haute densité, il ne calibre jamais : la copie reçoit les courbes haute densité du lecteur si elles existent, sinon le profil d'origine. Avec un lecteur cible choisi dans la liste « Lecteur cible : », il écrit la copie secteur avec la courbe croisée, sans calibrer ni mesurer la destination, et refuse dès le lancement quand cette écriture serait refusée (voir [Restaurer pour un lecteur cible](Restaurer-une-disquette#restaurer-pour-un-lecteur-cible)). Le préchauffage de l'écriture lente s'applique, mais il est en général sauté avec un seul lecteur, que la lecture de l'original vient de faire travailler. Les options « Face B flippy (--reverse) », « Densel : » et « Fake index : » de l'onglet s'appliquent à ses lectures et écritures ; « Secteurs durs » ou « TG43 » cochés l'empêchent de démarrer. À la fin, il rétablit les réglages de l'onglet Écriture. Voir [Restaurer une disquette](Restaurer-une-disquette).
