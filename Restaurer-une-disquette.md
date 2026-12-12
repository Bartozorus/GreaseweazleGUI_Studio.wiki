# Restaurer une disquette

La page « Restauration » copie une disquette d'origine sur une disquette vierge, avec les contrôles les plus stricts de l'application. Elle lit l'original et en garde une sauvegarde sur le PC, puis écrit la copie, la relit et la compare à l'original. Un seul lecteur suffit : l'application vous demande de changer de disquette entre la lecture et l'écriture. L'opération dure de quelques minutes à plus d'une demi-heure, selon la calibration et l'état des disquettes. Tout le contenu de la disquette de destination est remplacé ; protégez l'original en écriture avant de commencer.

Sur cette page, la touche F1 ou le bouton « Aide » du bandeau ouvrent cette page du wiki.

![La page Restauration avant de lancer, format en détection automatique](images/restauration.png)

*La page « Restauration » avant le lancement : les trois cadres à gauche, dont le rappel du lecteur, ici « (lecteur choisi) » pour un lecteur enregistré (« (lecteur choisi, page « Lecteurs ») » pour un lecteur sans nom) ; à droite, les huit étapes et les règles appliquées (lecteur et image fictifs).*

## Avant de commencer

- **La carte Greaseweazle**, branchée, avec « gw.exe prêt » dans la pastille du bandeau, en haut à droite de la fenêtre. La carte « Tester le Greaseweazle » de la page « Accueil » vérifie qu'elle répond. Voir [Installation](Installation) et [Premiers pas](Premiers-pas).
- **Un lecteur**, le lecteur qui écrit, choisi dans « Lecteur qui écrit les disquettes : » de la page « Lecteurs » et rappelé dans la pastille du bandeau. Il lit l'original, puis écrit la copie sur la disquette de destination que vous insérez à sa place. La restauration à deux lecteurs n'existe plus depuis la version 12.8. L'application ne reconnaît pas le lecteur branché : choisissez-le dans la liste. Si plusieurs lecteurs nommés partagent sa connexion, la fenêtre « Lecteur branché » vous le fait confirmer au lancement (voir [Lecteurs](Autres-onglets#lecteurs)).
- **La disquette d'origine, protégée en écriture** : sur une 3,5", fenêtre de protection ouverte (on voit à travers) ; sur une 5,25", encoche couverte d'un adhésif. Même une erreur de manipulation ne pourra plus l'effacer.
- **Une disquette de destination** du même type que l'original (double densité pour une disquette Amiga standard), **non protégée**, sinon l'écriture échoue.
- **Une [disquette sacrifiée](Glossaire)** du même type, facultative, si aucune calibration n'existe encore pour ce type de disquette. Elle reçoit le motif de test de la calibration à la place de la disquette de destination. Ce ne doit jamais être l'original.
- **Le lecteur cible**, seulement si la copie est destinée à un autre lecteur, celui d'un Amiga par exemple : choisissez-le avant de lancer dans « Les disquettes seront lues par : » de la page « Lecteurs », ou dans la liste « Lecteur cible : » de l'onglet « Écriture », après une calibration croisée. Sinon, laissez « (même lecteur) ». Voir [Restaurer pour un lecteur cible](#restaurer-pour-un-lecteur-cible).

Les termes techniques (piste, secteur, cylindre, flux, précompensation) sont définis dans le [Glossaire](Glossaire).

## Pas à pas

### 1. Réglez la page

Ouvrez la page « Restauration » : dans le rail, cliquez sur « Disquettes », puis sur la carte « Restaurer », ou cliquez sur la carte « Restaurer une disquette » de la page « Accueil ». Elle est proposée sans le mode expert.

| Cadre | Champ | Réglage |
|---|---|---|
| « 1. Disquette d'origine » | « Lecteur : » | Rappel du lecteur utilisé, par exemple « A  (lecteur choisi, page « Lecteurs ») ». Pour en changer, choisissez un autre lecteur dans « Lecteur qui écrit les disquettes : » de la page « Lecteurs » : `A` ou `B` sur une nappe PC avec twist, `0` à `3` sur une nappe droite (lecteur Amiga). |
| | « Format : » | « Détection automatique (conseillée) », le réglage par défaut : le format est reconnu à la lecture de l'original (voir [Détection automatique du format](#détection-automatique-du-format)). Vous pouvez aussi choisir « Copie exacte du flux (disquette protégée ou format inconnu) », qui recopie le signal brut, ou un format : `amiga.amigados`, `amiga.amigados_hd`, `atarist.720`, `atarist.800`, `atarist.880`, `ibm.360`, `ibm.720` ou `ibm.1440`. |
| | (ligne sous la liste) | En détection automatique, « Format détecté à la lecture », puis le résultat de la détection, par exemple « Format détecté : Amiga double densité (amiga.amigados) ». Son infobulle donne le texte complet. |
| « 2. Calibration du lecteur » | (résumé) | Les courbes du lecteur choisi que la restauration appliquera, par exemple « Double densité : par tête, 12/10/2026, lecteur A. Haute densité : aucune courbe. ». « non convergée » s'y ajoute s'il y a lieu. En copie exacte du flux, aucune ne s'applique : gw écrit le flux tel quel, et l'infobulle le rappelle. Avec un lecteur cible, une phrase en tête du cadre nomme la courbe croisée écrite à la place, ou annonce le refus, sauf en copie exacte du flux, que le lecteur cible ne concerne pas (voir [Restaurer pour un lecteur cible](#restaurer-pour-un-lecteur-cible)). |
| | « Courbe » | Affiche la courbe de précompensation appliquée : haute densité pour un format haute densité, double densité pour un format double densité ; en détection automatique, où le format n'est connu qu'à la lecture, double densité, à défaut haute densité ; avec un lecteur cible, la courbe croisée double densité que la restauration écrit. Inactif quand aucune courbe ne s'applique : sans courbe de la famille du format choisi, en copie exacte du flux (écrite sans précompensation), et quand la restauration pour le lecteur cible serait refusée. |
| « 3. Sauvegarde (original lu, copie relue, rapport) » | « Dossier : » | Où enregistrer la lecture de l'original, la relecture de la copie et le rapport. Vide : `Documents\Greaseweazle Studio\Restaurations`, créé au besoin. |
| | « Nom : » | Le nom des fichiers, par exemple `Workbench 1.3`. Vide : la date et l'heure, par exemple `disquette 2026-10-15 14h05`. |

Le choix du format est expliqué dans [Détection automatique, format ou copie exacte du flux](#détection-automatique-format-ou-copie-exacte-du-flux). Le texte gris à droite, « Règles appliquées à la copie : … », résume les [règles strictes](#règles-strictes) qui s'appliquent au format choisi : copie secteur double densité ou détection automatique ; format haute densité, sans calibration, ni mesure de la destination, ni contrôle des pistes ; copie exacte du flux, sans précompensation, ni vérification par gw, ni calibration, ni mesure, ni comparaison secteur par secteur ; ou lecteur cible.

L'application conserve d'une session à l'autre le format et le dossier, mais pas le nom. Le lecteur est le lecteur qui écrit, lui-même conservé.

### 2. Lancez la restauration

1. Insérez l'original dans le lecteur.
2. Cliquez sur « RESTAURER LA DISQUETTE ».
3. La fenêtre « Restauration », titrée « Restaurer une disquette », résume le mode, le lecteur et le dossier de sauvegarde. Elle rappelle « La disquette de destination sera entièrement effacée puis écrite. ».
4. Cochez « La disquette d'ORIGINE est dans le lecteur A », puis cliquez sur « Commencer la lecture ». « Fermer », Échap ou la croix ramènent aux réglages ; la touche Entrée ne lance rien. Après le lancement, le champ « Dossier : » affiche le chemin complet.

![La fenêtre Restaurer une disquette, case non cochée](images/confirmation.png)

*La fenêtre « Restaurer une disquette », ici en détection automatique du format (« Restauration (format détecté à la lecture). ») : tant que la case n'est pas cochée, « Commencer la lecture » reste grisé (gw simulé).*

Votre réponse est notée au journal, par exemple « Confirmation : Restaurer une disquette : confirmée ». Pendant toute la restauration, les autres pages, les trois cadres, le choix du lecteur qui écrit et la case « Mode expert » de la page « Paramètres » sont verrouillés.

### 3. Suivez les étapes

À droite, la liste « Étapes » progresse seule. Chaque ligne commence par une icône d'état et se termine par un court détail, par exemple « 1760/1760 secteurs lus ». Survolez une ligne pour lire un détail tronqué. Sous la liste, une ligne bleue indique l'opération et la piste en cours.

| Icône | Signification |
|---|---|
| anneau gris | à faire |
| horloge | en cours (en gras) |
| ✓ vert | réussie |
| ✗ rouge | échec |
| anneau gris barré d'un tiret | non applicable dans ce cas |
| ! orange | passée avec une réserve : lisez son détail |

L'infobulle, le rapport et le journal gardent les symboles ○ ▶ ✓ ✗ – !.

| Étape | Ce qu'elle fait |
|---|---|
| 1. « Lire la disquette d'origine » | En détection automatique, identifie d'abord le format sur deux pistes (« identification du format (pistes 0.0 et 0.1) »). Lit ensuite l'original et l'enregistre dans le dossier de sauvegarde. |
| 2. « Vérifier la lecture » | Avec un format, exige que tous les secteurs soient lus, sinon arrête avant toute écriture. En copie de flux, note chaque piste et repère celles qui changent d'un tour à l'autre. |
| 3. « Changer de disquette » | Met la restauration en pause jusqu'à votre confirmation. |
| 4. « Vérifier la disquette de destination » | S'assure que l'original n'est pas resté dans le lecteur. |
| 5. « Calibrer le lecteur si nécessaire » | Réutilise la calibration existante ; ne calibre le lecteur que s'il n'en existe aucune. |
| 6. « Écrire la tête 0 puis la tête 1 » | Écrit la copie face par face, chacune avec sa précompensation. |
| 7. « Contrôler toutes les pistes » | Relit et note chaque piste, puis réécrit les pistes faibles. |
| 8. « Comparer la copie à l'original » | Relit la copie et la compare, secteur par secteur, à la sauvegarde de l'original. |

### 4. Changez de disquette

Après la lecture, la restauration se met en pause. Un son d'alerte retentit, la page « Restauration » s'affiche et un encadré jaune donne la consigne : « Retirez l'ORIGINAL du lecteur A et rangez-le. Insérez la disquette de DESTINATION : tout son contenu sera remplacé. Puis cliquez sur « Continuer ». ». La barre d'état rappelle « Restauration : changez de disquette, puis cliquez sur « Continuer ». ».

![Pause du changement de disquette](images/restauration-attente.png)

*L'encadré jaune du changement de disquette.*

En copie exacte du flux, l'encadré peut commencer par un avertissement sur l'original : « N piste(s) critique(s) dans la lecture : normal pour une protection, sinon nettoyez le lecteur et relancez. » ou « PROTECTION PROBABLE : … ». Voir [Disquettes protégées : pistes non reproductibles](#disquettes-protégées--pistes-non-reproductibles).

Cliquez sur « Continuer » quand la bonne disquette est en place. « Annuler » arrête la restauration : à ce stade, rien n'a été écrit, et la barre d'état revient à « Prêt. ». La pause n'a pas de compte à rebours : la restauration attend votre clic.

### 5. Vérification de la destination

Au clic sur « Continuer », l'application vérifie que la disquette insérée n'est pas l'original. Une disquette vierge ou différente passe : l'étape 4 affiche ✓ « ce n'est pas l'original ».

Si l'application reconnaît l'original, elle refuse d'écrire. L'étape 4 passe en ✗ « la disquette insérée semble être l'original ». L'encadré jaune revient avec un message « ATTENTION : … » et un bouton rouge « Écraser quand même ». S'il s'agit bien de l'original, remplacez-le par la disquette de destination et cliquez sur « Continuer » : la vérification est refaite.

**Avec un format**, l'application compare les secteurs du cylindre 0 à ceux de l'original. Pour refaire une ancienne copie de la même disquette, cliquez sur « Écraser quand même ». La fenêtre « C'est peut-être l'ORIGINAL » prévient qu'une protection contre la copie serait définitivement détruite. Cochez « La disquette du lecteur A peut être écrasée », puis cliquez sur « Écraser quand même » : l'écriture commence, et l'étape 4 affiche « ! » « contrôle ignoré à votre demande ». « Fermer » ramène à la pause.

**En copie de flux**, l'application compare une **empreinte**. Pendant la lecture, elle a retenu 8 courts fragments du signal sur la piste stable la plus riche de l'original. Elle relit cette piste sur la disquette insérée : à partir de 6 fragments retrouvés sur 8, la disquette est prise pour l'original.

- **Pour remplacer une ancienne copie**, cliquez sur « Annuler », effacez la disquette avec le bouton « EFFACER » de la page « Outils » (Lecteurs, lien « Outils de la carte et du lecteur… »), puis relancez la restauration. N'utilisez pas « Écraser quand même » : certains cylindres garderaient l'ancien contenu.
- **Pour rafraîchir l'original**, c'est-à-dire réécrire son contenu sur la même disquette, retirez sa protection en écriture et cliquez sur « Écraser quand même ». Les cylindres qui portent une piste non reproductible, déjà critique ou déjà hors norme sont **préservés** : ni réécrits ni contrôlés, pour ne pas détruire une protection. La confirmation les liste ; si tous les cylindres devaient être préservés, l'écrasement est refusé.

Après « Écraser quand même », sur une disquette double densité, chaque tête est effacée juste avant son écriture. Si l'écriture s'arrête, le verdict et le journal citent les pistes de l'original effacées et non réécrites, ainsi que l'image lue qui les contient. Écrivez alors cette image sur la disquette pour les rétablir.

Si aucune piste de l'original ne permet une empreinte, par exemple quand ses pistes stables ne portent qu'un remplissage répété, « Continuer » ouvre la fenêtre « Changement de disquette non vérifiable ». Cochez « J'ai retiré l'ORIGINAL et inséré la disquette de DESTINATION dans le lecteur A », puis cliquez sur « Écrire la copie ». L'étape 4 affiche alors « – » « non vérifiable : aucune empreinte exploitable sur l'original ».

Si la vérification ne lit aucune disquette, l'encadré revient avec « Aucune disquette lisible n'a été détectée dans le lecteur de destination. ». Insérez la disquette et cliquez sur « Continuer ».

### 6. Calibration du lecteur, si nécessaire

La calibration mesure la [précompensation](Glossaire) qui convient au lecteur, tête par tête, en écrivant plusieurs fois un motif de test. Elle ne concerne que le mode secteur en double densité : une copie de flux ne calibre jamais le lecteur, et en haute densité l'étape 5 affiche « – ». En haute densité, la copie reçoit toutefois la courbe haute densité du lecteur si vous l'avez calibrée à l'avance (voir [Haute densité](#haute-densité)). Avec un lecteur cible, le lecteur n'est ni calibré ni mesuré : la copie reçoit la courbe croisée (voir [Restaurer pour un lecteur cible](#restaurer-pour-un-lecteur-cible)). Les calibrations sont celles du lecteur choisi : depuis la 12.10, chaque lecteur a les siennes (voir [Courbes par lecteur](Précompensation-et-calibration#courbes-par-lecteur)). Cette section décrit son déroulement pendant une restauration ; le reste est dans [Précompensation et calibration](Précompensation-et-calibration).

- **Une calibration existe** pour la famille de l'image (« Standard 2 us » pour les formats double densité de la liste) : elle est réutilisée telle quelle, jamais refaite. Peu importe qu'elle vienne d'une restauration, de la Bibliothèque, du bouton « Calibrer » ou de la carte « Calibrer le lecteur ». Le niveau et la forme de la destination sont ensuite mesurés juste avant l'écriture, quels que soient la case « Mesurer la disquette avant l'écriture lente : … » et le test choisi dans l'onglet « Écriture » : voir le paragraphe « Niveau mesuré sur la destination » ci-dessous. Quand la mesure n'a pas lieu, par exemple sur une disquette identique à l'original écrasée à votre demande, le journal en donne la raison, et l'étape 5 affiche « ! » « calibration existante (par tête), pas de recalibration ; niveau non mesuré : … », ou « calibration existante (commune aux deux têtes), … » si la courbe est commune aux deux têtes.
- **Aucune calibration n'existe**, par exemple pour une toute première restauration : l'application calibre chaque tête en test fin, sur tous les cylindres, après la fenêtre « Calibration precomp ».

![Fenêtre Calibration precomp pendant une restauration, avec la case de la disquette sacrifiée](images/calibration-avertissement.png)

*La fenêtre « Calibration precomp » pendant une restauration : test fin, avec la case de la disquette sacrifiée (gw simulé). La durée estimée comprend jusqu'à 5 min de préchauffage et environ 3 min de conditionnement du lecteur. La ligne orange du compte à rebours n'apparaît qu'en écriture sans surveillance.*

La fenêtre, ouverte avec un son d'alerte, annonce les cylindres de test « ÉCRASÉS à chaque passe » et la durée. Celle-ci compte le préchauffage du lecteur qui ouvre la calibration ; il est en général sauté, car la lecture de l'original vient de faire travailler le lecteur. Trois réponses sont possibles.

- **Calibrer sur la disquette de destination** : laissez la case décochée et cliquez sur « Lancer la calibration ». La destination reçoit le motif de test, puis la copie. C'est le plus simple si vous avez d'autres disquettes du même type : le contrôle et la comparaison signalent de toute façon une copie fragile.
- **Calibrer sur une disquette sacrifiée**, pour épargner une destination précieuse :
  1. Cochez « J'ai inséré une disquette sacrifiée : me redemander la disquette de destination après la calibration ». En écriture sans surveillance, le compte à rebours s'arrête.
  2. Remplacez la disquette de destination par la disquette sacrifiée, **jamais** par l'original : elle n'est pas vérifiée, et le motif de test écraserait son contenu.
  3. Cliquez sur « Lancer la calibration ».
  4. À la fin, l'encadré jaune revient : « Calibration terminée. Retirez la disquette sacrifiée du lecteur A et insérez la disquette de DESTINATION : … ». Réinsérez la destination et cliquez sur « Continuer ». Elle est de nouveau vérifiée, puis écrite sans nouvelle calibration ; l'étape 5 affiche ✓ « faite sur une disquette sacrifiée (aucune calibration existante) ». Cette vérification ne reconnaît que l'original : assurez-vous d'avoir bien retiré la disquette sacrifiée.
- **Ne pas calibrer** : « Annuler », Échap ou la croix. La restauration s'arrête sans rien écrire, et l'étape 5 passe en ✗ « l'écriture n'a pas démarré (calibration refusée ou annulée ? voir le journal) ».

**La fenêtre « Calibration precomp » attend votre réponse**, sans limite de temps. Pour qu'une restauration sans surveillance n'y reste pas bloquée, cochez avant de la lancer la case « Écriture sans surveillance » de l'onglet « Écriture » : sans réponse, la calibration démarre alors au bout de 120 s sur la disquette insérée, donc sur la destination (voir [Écriture sans surveillance](Écriture#écriture-sans-surveillance)). Après une calibration sur disquette sacrifiée, en revanche, la pause du changement de disquette n'a jamais de compte à rebours : la restauration attend « Continuer ». Pour épargner la destination sans rester devant l'écran, calibrez donc à l'avance (paragraphe « Calibrer à l'avance (facultatif) », plus bas).

**Contrôle de surface.** Après sa première passe, la calibration contrôle la disquette insérée et la vitesse du lecteur. Si la disquette paraît très défectueuse, si la densité relue n'est pas celle du motif, ou si le lecteur ne tourne pas à la vitesse de ce type de disquette, la fenêtre « Contrôle de surface » s'ouvre. Elle n'a pas de compte à rebours, et la restauration l'attend. Elle affiche l'état de chaque face, de la vitesse du lecteur et de la densité relue, avec une icône. Ses boutons dépendent de la case cochée dans la fenêtre « Calibration precomp » :

- **calibration sur la destination**, case décochée : seuls « Continuer » et « Arrêter » sont proposés. La destination, déjà vérifiée, ne peut pas être changée ici. « Continuer » poursuit la calibration, puis la copie est écrite sur cette disquette ;
- **calibration sur une disquette sacrifiée** : « Changer de disquette » s'y ajoute, comme action principale. Insérez une autre disquette sacrifiée, cochez « J'ai inséré une autre disquette », puis cliquez sur le bouton. La calibration reprend à la première passe, et la destination vous est redemandée ensuite.

« Arrêter », Échap ou la croix arrêtent la calibration et la restauration : « RESTAURATION ÉCHOUÉE : calibration interrompue ». Relancez avec une autre disquette de destination, ou calibrez à l'avance sur une disquette sacrifiée en bon état. Quand seule la vitesse du lecteur est en cause, la fenêtre commence par « Le lecteur ne tourne pas à la vitesse de ce type de disquette. » et ne propose jamais « Changer de disquette ». Une disquette douteuse sans défaut grossier n'ouvre pas cette fenêtre : elle donne une raison de la fenêtre de décision, qui commence par « support : ». Quelques pistes défectueuses sont seulement notées au journal. Voir [Le contrôle de surface de la première passe](Précompensation-et-calibration#le-contrôle-de-surface-de-la-première-passe).

**Résultat douteux.** La courbe obtenue peut être douteuse, par exemple si elle ne suit pas la mesure sur certains cylindres ou atteint le [plafond](Glossaire#plafond-de-précompensation), 400 ns par défaut. Avant de conclure à une non-convergence, la calibration fait au plus un [nouvel essai automatique des cylindres non convergés](Précompensation-et-calibration#le-nouvel-essai-des-cylindres-non-convergés). Une forte dérive du lecteur entre les deux vérifications de la courbe est aussi une raison, de même que deux vérifications contradictoires sur une zone quand leur écart dépasse 12 ns ou que la dérive n'a pas pu être mesurée (voir [Les raisons](Précompensation-et-calibration#les-raisons)). Une fenêtre de décision s'ouvre alors avant toute écriture, sans compte à rebours. Son texte commence par « La calibration ne donne pas un bon résultat : », suivi des raisons. Après une calibration sur disquette sacrifiée, elle précède la pause du changement de disquette. Pendant une restauration, elle ne propose jamais « Refaire sur une autre disquette » : pour comparer deux disquettes sacrifiées, calibrez à l'avance, hors restauration. Une courbe qui dépasse 300 ns sans atteindre le plafond n'ouvre pas cette fenêtre à elle seule : le journal le signale (voir [Précompensation et calibration](Précompensation-et-calibration)).

- « Écrire l'image » continue avec cette courbe. Si une tête n'a pas convergé, l'étape 5 affiche « ! » « faite, non convergée sur une tête : voir le journal ». Si une courbe reste au plafond, l'étape 5 affiche aussi « ! », et son détail ajoute « courbe au plafond de … ns de son calcul ».
- « Arrêter », Échap ou la croix arrêtent la restauration avec « résultat de calibration refusé ». L'image n'est pas écrite et la courbe n'est pas conservée : la restauration suivante calibrera de nouveau. Une destination qui a servi à la calibration ne porte que le motif de test.

Une erreur de gw pendant la passe du nouvel essai garde le jugement de la vérification précédente : la calibration se termine et reste enregistrée, mais la restauration s'arrête sans écrire la copie. Pendant une mesure complète de la destination (voir ci-dessous), cette mesure n'est pas conservée, et l'onglet « Écriture » garde vos réglages.

**Niveau mesuré sur la destination.** En mode secteur et en double densité, la disquette de destination est mesurée dès qu'elle n'est pas l'original : cylindre 0 différent de celui de l'original, ou changement de disquette confirmé. La case « Mesurer la disquette avant l'écriture lente : … » et le choix de « Calibration précomp : » (onglet « Écriture ») n'y changent rien. La restauration ne recalibre toujours pas le lecteur. Elle mesure seulement le niveau de la courbe existante sur la disquette de destination, et sa forme si elle diffère de la référence, juste avant l'écriture. Le journal l'annonce : « Restauration : niveau et forme mesurés sur la disquette de destination (calibration rapide), la calibration du lecteur n'est pas refaite. ». L'étape 5 ajoute alors « ; niveau mesuré sur la destination : tête 0 … ns, tête 1 … ns (… passe(s)) ».

**Toujours au motif.** La [mesure sur l'image](Précompensation-et-calibration#la-mesure-sur-limage-à-écrire) ne se fait jamais en restauration : la destination est toujours mesurée sur le motif de test. Avec « sur l'image à écrire », le choix par défaut de la liste « Mesure : », la restauration fait la calibration rapide et le journal le précise : « Restauration : destination mesurée au motif (calibration rapide) ; la mesure sur l'image ne se fait pas en restauration. ». La copie reçoit ensuite le [facteur du lecteur](Précompensation-et-calibration#le-facteur-du-lecteur), tiré de ses mesures sur l'image faites hors restauration. Le journal donne le facteur de chaque tête avant l'écriture : « Facteur de précompensation de cette écriture (lecteur A, marque « … ») : tête 0 × … ». Ce facteur vaut 1 tant qu'aucune mesure sur l'image n'a été faite avec le calcul de calibration actuel.

**Mesure complète de la destination.** Avec « complète, au motif (26 à 31 min) » dans la liste « Mesure : » de l'onglet « Écriture », la destination reçoit une [mesure complète](Précompensation-et-calibration#la-mesure-complète-de-cette-disquette) à la place de la calibration rapide : sa précompensation est mesurée sur tous ses cylindres, chaque tête, environ 26 à 31 minutes, sans modifier la calibration du lecteur. Le journal l'annonce : « Restauration : disquette de destination mesurée sur tous ses cylindres (mesure complète de cette disquette, liste « Mesure » de l'onglet Écriture), la calibration du lecteur n'est pas refaite. ». Son avertissement a une case obligatoire, « Cette disquette sera effacée, puis l'image y sera écrite. », et pas de compte à rebours : la restauration l'attend. L'étape 5 ajoute « ; courbe mesurée sur la destination (mesure complète de cette disquette, … passe(s)) ». Un défaut grossier de la surface ouvre la fenêtre « Disquette à écrire défectueuse » : « Arrêter : la restauration s'arrête ; relancez-la avec une autre disquette de destination. ».

- La fenêtre de la calibration rapide n'a pas de case et rappelle « N'insérez pas de disquette sacrifiée. ». Elle propose le champ « Marque de la disquette insérée : » (voir [La mémoire par marque de disquette](Précompensation-et-calibration#la-mémoire-par-marque-de-disquette)). Elle attend votre clic, sauf en écriture sans surveillance, où elle se valide seule au bout de 120 s. « Annuler » arrête la restauration à l'étape 5.
- Un résultat douteux ouvre la fenêtre de décision, avec « Écrire l'image » et « Arrêter ». « Arrêter » ne conserve pas le niveau mesuré. Pendant une restauration, la calibration rapide ne propose jamais de calibration complète.
- Quand la forme de la courbe a été adaptée à la destination, toutes les pistes sont contrôlées après l'écriture, comme toujours pendant une restauration, et le journal note « Contrôle après écriture imposé : courbe adaptée à cette disquette. ».
- Sans calibration existante, la restauration calibre d'abord le lecteur. Sur une disquette sacrifiée, le niveau est ensuite mesuré sur la destination remise ; sans la case de la disquette sacrifiée, l'image est écrite aussitôt après la calibration.
- Si la courbe ne peut pas servir de référence (mesurée sur un autre lecteur, par exemple), le niveau n'est pas mesuré et l'image est écrite avec la calibration existante ; le journal en donne la raison, et l'étape 5 passe en « ! » avec « niveau non mesuré : … ».
- Après « Écraser quand même », la disquette écrasée n'est pas mesurée. Le journal le note : « Restauration : disquette de destination non mesurée avant l'écriture : elle a le contenu de l'original, écrasée à votre demande : la mesure ne se fait que sur une autre disquette. ». Si une calibration sur disquette sacrifiée suit, la disquette remise ensuite est de nouveau vérifiée, et mesurée si ce n'est pas l'original.
- En copie exacte du flux, la destination n'est jamais mesurée : gw écrit le flux tel quel, sans précompensation (voir [Détection automatique, format ou copie exacte du flux](#détection-automatique-format-ou-copie-exacte-du-flux)), et la mesure ne changerait pas la copie. Le journal le note : « Restauration : disquette de destination non mesurée avant l'écriture : copie exacte du flux, écrite telle quelle par gw, sans précompensation ; la mesure ne servirait pas. », et l'étape 5 affiche « – » « non applicable à une copie de flux ».
- La première passe contrôle aussi la surface de la destination, sur les cylindres mesurés. Avec la case, un défaut grossier ouvre la fenêtre « Disquette à écrire défectueuse », sans compte à rebours. « Écrire quand même » poursuit la mesure, puis la copie est écrite sur cette disquette. « Arrêter », Échap ou la croix arrêtent la restauration : « RESTAURATION ÉCHOUÉE : calibration interrompue ». Relancez-la avec une autre disquette de destination. Un défaut de vitesse seul ouvre la même fenêtre, intitulée « Contrôle de surface ». Avec le test rapide, cette fenêtre ne s'ouvre pas : le journal note le défaut, et la fenêtre de décision le cite si elle s'ouvre.
- Après « Écrire quand même », une mesure sans niveau exploitable laisse la copie s'écrire avec la calibration existante, et l'étape 5 passe en « ! » avec « niveau non mesuré : … ».
- La mesure n'a pas lieu si la copie ne recouvrirait pas les cylindres mesurés : image à une seule face, ou champ « Pistes : » avec `c=`, `h=` ou `step=`, par exemple pour une écriture sur une disquette identique à l'original. Le journal en donne la raison, et l'étape 5 garde « calibration existante (…), pas de recalibration ». Voir [La mesure de la disquette avant l'écriture](Écriture-lente#la-mesure-de-la-disquette-avant-lécriture).

**Si l'étape 5 affiche « ! ».** La calibration existante a servi malgré une réserve, que le détail précise, par exemple « calibration existante (par tête), pas de recalibration ; mesurée sur le lecteur A ». Le journal conseille : « … Pour la refaire, lancez « Calibrer » dans l'onglet Écriture, « Écriture lente » cochée, avant la restauration. ».

| Réserve | Signification |
|---|---|
| « mesurée sur le lecteur X » | Calibration faite sur un autre lecteur que celui de la restauration. |
| « non convergée » | À la dernière vérification, un écart retenu restait hors tolérance : la courbe ne suivait pas la mesure à ces cylindres. La dérive mesurée du lecteur, les cylindres non reproductibles et la [zone non reproductible](Glossaire#zone-non-reproductible) n'y comptent pas ([règle](Calibration-détails-techniques#vérification)). Une courbe garde le verdict obtenu à sa calibration, même après une mise à jour. Si elle a été conservée d'un autre calcul, refaites-la pour lui appliquer les règles actuelles. |
| « mesurée sur le contenu d'une image, avant le motif de test » | Ancienne calibration, antérieure au motif de test. |
| « calcul de calibration v12.6, conservé (calcul actuel v12.8.2) » | Courbe d'un autre calcul, conservée à votre demande. Faite avant la 12.3, elle ne sert pas de référence au test rapide. |
| « courbe de … cylindres pour une image de … » | La courbe couvre plus de 4 cylindres de moins que l'original, par exemple après une calibration d'un type de 40 cylindres. Au-delà de sa fin, gw applique sa dernière valeur. Recalibrez à l'avance, avec une image du même nombre de cylindres que l'original. |
| « courbe au plafond de … ns de son calcul » | La courbe reste sous-compensée au plafond de son calcul : 300 ns jusqu'au calcul 12.3, puis la borne réglée lors de la calibration, 400 ns par défaut. Sous la borne actuelle, une recalibration peut monter plus haut. À la borne actuelle, recalibrez sur une disquette sacrifiée en bon état : si elle atteint aussi le plafond, le lecteur est en cause. La borne se règle de 300 à 470 ns dans le fichier de configuration ([Configuration et fichiers](Configuration-et-fichiers#régler-la-borne-de-précompensation)). |
| « niveau non mesuré : … » | Mesure du niveau : la courbe ne peut pas servir de référence, ou la mesure n'a donné aucun niveau exploitable après « Écrire quand même ». |

Le contrôle et la comparaison jugent ensuite la copie : après « RESTAURATION RÉUSSIE », rien n'est à faire ; sinon, calibrez à l'avance et relancez.

**Après une mise à jour.** Les calibrations sont conservées, sauf si le calcul de calibration a changé : la fenêtre « Calibrations d'un autre calcul » s'ouvre alors au démarrage. La version 12.8.2 change le calcul de la double densité et du long track, car le motif de test est désormais écrit après un effacement haute fréquence : la fenêtre s'ouvre donc au premier démarrage. Les courbes haute densité sont reprises sans question. Après « Recalibrer (conseillé) », la restauration suivante d'une copie secteur par secteur en double densité calibre d'abord chaque tête en test fin, quel que soit le test choisi dans l'onglet « Écriture », s'il ne reste aucune courbe de la famille ; après « Conserver ces courbes », elle les réutilise avec la réserve « calcul de calibration … ». Une courbe conservée garde le plafond de son calcul, 300 ns pour le calcul 12.3 : si elle l'atteint, la réserve « courbe au plafond de 300 ns de son calcul » s'ajoute. Si vous fermez la fenêtre sans choisir, une restauration secteur par secteur lancée avant le prochain démarrage calibre de même chaque tête : prévoyez une disquette sacrifiée. Voir [Précompensation et calibration](Précompensation-et-calibration).

**Calibrer à l'avance (facultatif).** Pour qu'aucune calibration n'ait lieu pendant la restauration, le plus simple est la carte « Calibrer le lecteur » de la page « Accueil », qui calibre sans image :

1. Insérez une disquette sacrifiée dans le lecteur qui écrit.
2. Ouvrez la carte, choisissez le type de la disquette, par exemple `amiga.amigados`, laissez cochée « Une courbe par tête (écriture lente et restauration) » et choisissez « Test fin (calibration complète, tous les cylindres) » (voir [Calibrer depuis l'Accueil](Précompensation-et-calibration#calibrer-depuis-laccueil)).
3. Lancez la calibration, puis cliquez sur « Lancer la calibration » dans la fenêtre « Calibration precomp ».

Depuis l'onglet « Écriture », choisissez dans « Image : » une image du même type et du même nombre de cylindres, par exemple un `.adf`, cochez « Écriture lente », réglez « Calibration précomp : » sur « Test fin : tous les cylindres », puis cliquez sur « Calibrer ». Cette fenêtre n'a ni case de disquette sacrifiée ni compte à rebours : la disquette sacrifiée doit être en place avant le clic sur « Lancer la calibration ».

Les restaurations suivantes réutiliseront cette calibration ; le cadre « 2. Calibration du lecteur » la résume. Pour une disquette haute densité, calibrer à l'avance est le seul moyen d'obtenir une courbe, car la restauration ne calibre jamais en haute densité. Choisissez le type `amiga.amigados_hd` ou `ibm.1440` dans la fenêtre de la carte, ou une image haute densité dans l'onglet « Écriture », et insérez une disquette haute densité sacrifiée (voir [Calibrer en haute densité](Précompensation-et-calibration#calibrer-en-haute-densité)). Hors restauration, la fenêtre de décision d'un résultat douteux peut aussi proposer « Refaire sur une autre disquette », qui compare deux disquettes sacrifiées.

### 7. Écriture et contrôle

La suite est automatique : écriture de la tête 0 puis de la tête 1, contrôle de toutes les pistes et réécriture des pistes faibles, 5 passes au plus. En mode secteur viennent ensuite la relecture et la comparaison avec l'original. Le contrôle est décrit dans [Contrôle après écriture](Contrôle-après-écriture) ; son tableau piste par piste reste visible dans l'onglet « Qualité & alignement ».

Comme toute [écriture lente](Écriture-lente#le-préchauffage-du-lecteur), l'écriture peut commencer par le préchauffage du lecteur, 5 minutes au plus de lecture sans écriture. L'étape 6 affiche alors « préchauffage du lecteur », et la ligne bleue son avancement. Ce préchauffage est en général sauté : la lecture de l'original vient de faire travailler le lecteur, sauf si le changement de disquette a duré plus de 5 minutes. Le bouton « Passer le préchauffage » de la barre du bas l'écourte. Pour le supprimer, décochez avant le lancement la case « Préchauffer le lecteur avant l'écriture lente (…) » de l'onglet « Écriture », ou réglez « Durée du préchauffage » sur 0.

### 8. Lisez le verdict

À la fin, un encadré remplace l'encadré jaune, avec une grande icône d'état à gauche :

- **vert**, icône ✓ : « RESTAURATION RÉUSSIE », suivi d'une phrase d'explication ;
- **orangé**, icône ! : « RESTAURATION RÉUSSIE (avec réserve : protection non reproductible) », en copie de flux. La copie est saine, mais l'original porte une protection qu'elle ne reproduit pas, ou certains cylindres n'ont pas été réécrits ;
- **rouge**, icône ✗ : « RESTAURATION ÉCHOUÉE : » suivi de la raison, puis d'un conseil.

![Verdict RESTAURATION RÉUSSIE après une restauration Amiga](images/restauration-resultat.png)

*Verdict d'une première restauration Amiga ; survolez une étape pour lire son détail en entier (gw simulé).*

Le verdict est aussi écrit dans le journal et dans le rapport du dossier de sauvegarde. Depuis la 12.11, la barre d'état l'annonce aussi : « Restauration réussie », « Restauration réussie avec réserve » ou « Restauration échouée », suivi de l'heure. L'onglet « Écriture » retrouve ensuite ses réglages d'avant. La configuration est alors enregistrée, avec les calibrations et les niveaux obtenus.

### Interrompre une restauration

| Moment | Action | Verdict |
|---|---|---|
| Pendant une commande gw (détection, lecture, préchauffage, calibration, écriture, contrôle) | « Arrêter », dans la barre du bas | « RESTAURATION ÉCHOUÉE : interrompue par l'utilisateur » |
| Pendant la pause du changement de disquette | « Annuler », dans l'encadré jaune | « RESTAURATION ÉCHOUÉE : annulée par l'utilisateur » |
| Dans la fenêtre « Calibration precomp » | « Annuler » | « RESTAURATION ÉCHOUÉE : l'écriture n'a pas démarré (calibration refusée ou annulée ? voir le journal) » |
| Dans la fenêtre « Contrôle de surface » | « Arrêter », Échap ou la croix | « RESTAURATION ÉCHOUÉE : calibration interrompue » |
| Dans la fenêtre « Disquette à écrire défectueuse » | « Arrêter », Échap ou la croix | « RESTAURATION ÉCHOUÉE : calibration interrompue » |
| Dans la fenêtre de décision | « Arrêter », Échap ou la croix | « RESTAURATION ÉCHOUÉE : résultat de calibration refusé » |
| À tout moment | Fermer l'application, puis « Oui » à « Une restauration est en cours. Quitter quand même ? La disquette de destination restera incomplète. » | « RESTAURATION ÉCHOUÉE : fenêtre fermée pendant la restauration » |

Le rapport est enregistré dans tous les cas. Une calibration terminée reste enregistrée même si la restauration échoue ensuite, sauf si vous l'avez refusée dans la fenêtre de décision. Si l'écriture avait commencé, la destination est incomplète : relancez une restauration, ou gardez-la comme disquette sacrifiée. En double densité, ses pistes sont effacées avant d'être écrites : celles qui restaient à écrire sont vierges.

## Détection automatique, format ou copie exacte du flux

| | Avec un format | « Copie exacte du flux » |
|---|---|---|
| Pour quelles disquettes | Disquettes ordinaires, d'un format de la liste. | Disquettes protégées contre la copie, formats absents de la liste. |
| Lecture de l'original | Chaque secteur décodé et vérifié, avec relectures en cas d'échec. | Signal brut enregistré tel quel, 5 tours par piste, sans relecture. |
| Secteur illisible sur l'original | Arrêt avant toute écriture, sauf en détection automatique : relance en copie exacte du flux. | Pas de vérification par secteur : la zone est recopiée telle quelle. |
| Protection à bits faibles | Ni détectée ni recopiée. | Détectée et signalée ; la copie n'en reçoit qu'un tour figé. |
| Vérification de la destination | Sur le cylindre 0. | Par l'empreinte d'une piste, si l'original en fournit une. |
| Calibration et précompensation | Oui. En haute densité, pas de calibration : la courbe haute densité du lecteur s'applique si elle existe. | Non : gw n'applique pas la précompensation à un flux recopié tel quel. |
| Mesure de la destination | Oui en double densité, par la calibration rapide ou, avec « complète, au motif » dans la liste « Mesure : » de l'onglet « Écriture », par la mesure complète de cette disquette ; sauf sur l'original écrasé à votre demande et pour un lecteur cible. | Non : gw n'applique pas la précompensation à un flux, la mesure ne servirait pas ; le journal le dit. |
| Vérification par gw après chaque piste | Oui. | Non : gw ne sait pas vérifier un flux. |
| Contrôle de toutes les pistes | Oui, sauf en haute densité. | Oui ; les pistes déjà critiques, non reproductibles ou déjà hors norme sur l'original ne sont pas comptées. |
| Comparaison finale | Secteur par secteur, aucune différence admise. | Non : essayez la copie sur la machine d'origine. |
| Haute densité | Oui, avec `amiga.amigados_hd` ou `ibm.1440`. | Refusée : la copie ne pourrait pas être contrôlée. |
| Fichiers enregistrés | `.adf`, `.st` ou `.img`. | `.scp`. |

Laissez en général « Détection automatique (conseillée) » : elle choisit l'un ou l'autre mode pour vous. Choisissez vous-même « Copie exacte du flux » pour un original protégé par des pistes longues dont tous les secteurs restent lisibles : la détection ne reconnaît pas cette protection, et une copie secteur par secteur la perdrait.

### Détection automatique du format

En détection automatique, l'étape 1 commence par une lecture de deux pistes, 0.0 et 0.1, en flux brut. Ce flux est ensuite décodé hors ligne, sans nouvelle lecture du disque : en AmigaDOS, puis en secteurs IBM, et, pour un format IBM, son secteur de démarrage. La détection prend 5 à 12 s. Le journal donne les scores des décodeurs et la décision, par exemple « Détection du format : AmigaDOS 22/22, IBM 0 (pistes 0.0 et 0.1 : vide, vide) ; format retenu : amiga.amigados. ».

| Ce que trouve la détection | Décision |
|---|---|
| 11 secteurs AmigaDOS par piste (22 en haute densité), pistes complètes | `amiga.amigados` (`amiga.amigados_hd`), copie secteur par secteur |
| 9 secteurs IBM de 512 octets par piste, double densité | « 9 secteurs de 512 octets, format PC » : `ibm.720`, sauf si le secteur de démarrage désigne une disquette Atari ST |
| Secteur de démarrage Atari ST : premier octet 0x60, ou somme de contrôle 0x1234 | « Atari ST, 9 secteurs de 512 octets » : `atarist.720` |
| 10 ou 11 secteurs IBM par piste, double densité | Atari ST : `atarist.800` ou `atarist.880` |
| 18 secteurs IBM par piste, haute densité | `ibm.1440` |
| Piste 0.0 ou 0.1 incomplète, en double densité | Protection contre la copie probable : copie exacte du flux d'office |
| Secteur de démarrage qui annonce plus de cylindres que le format, par exemple une disquette de 81 à 83 cylindres | Copie exacte du flux en double densité ; arrêt en haute densité |
| Aucun format reconnu en double densité (codage FM, faces différentes, ambiguïté…) | Copie exacte du flux d'office |
| Aucun format reconnu en haute densité | Arrêt avant toute écriture : « format haute densité non reconnu (…) » |
| Aucune donnée sur les pistes 0.0 et 0.1 | En double densité, trois cylindres de plus sont sondés (1, 40 et 79). Des données ailleurs : piste 0 non formatée, protection probable, copie exacte du flux. Sinon : arrêt, « aucune donnée lisible : disquette vierge, absente ou têtes sales » |

Un secteur de démarrage qui annonce 40 cylindres (disquette 5,25 pouces de 360 Ko) donne `ibm.360` seulement si le champ « Pistes : » de l'onglet « Écriture » contient `step=2` ; sinon `ibm.720`, qui lit les 80 cylindres, et le journal conseille `step=2`.

Une disquette n'est dite « Atari ST » que sur un critère positif : le premier octet ou la somme de contrôle de son secteur de démarrage. Sans ce critère, une disquette à 9 secteurs est copiée au format PC, sans affirmer la machine d'origine : les données sont recopiées à l'identique, secteur de démarrage compris. La détection des disquettes PC et Atari ST a été vérifiée sur des flux de test et sur des images Atari ST, mais **pas encore sur une vraie disquette**.

**Relance en copie exacte du flux.** En détection automatique et en double densité, une lecture secteur qui trouve des secteurs illisibles, ou des secteurs hors du format que gw ignore, est relancée d'office en copie exacte du flux. Une lecture ne détruit rien. Le journal l'annonce, par exemple « Restauration : 11 secteur(s) illisible(s) en lecture secteur (pistes 10.1) : protection contre la copie probable, ou têtes sales. Relance automatique de la lecture en copie exacte du flux, sans comparaison par secteur. ». La lecture secteur est gardée sous `<nom> - lecture secteur incomplète.<ext>`. Le flux est ensuite jugé piste par piste, comme une copie de flux choisie : avec des têtes sales, les pistes critiques arrêtent la restauration avant l'écriture.

Quand la copie de flux vient de la détection ou de cette relance, l'étape 2 passe en « ! », avec la raison en tête de son détail, par exemple « copie exacte du flux, protection contre la copie probable ; … ».

**Avec un format choisi**, la restauration garde le comportement des versions précédentes, avec un arrêt de plus : si gw ignore des secteurs hors du format choisi, la restauration s'arrête avant toute écriture, car une copie secteur par secteur les perdrait. Relancez avec « Copie exacte du flux », ou choisissez le format exact.

## Disquettes protégées : pistes non reproductibles

Certaines protections contre la copie reposent sur des **bits faibles** : une petite zone d'une piste se relit différemment à chaque tour de disque. Le logiciel protégé vérifie que cette zone change ; sur une copie, elle ne change plus, et il risque de refuser de démarrer. gw n'écrit que le premier tour d'un flux : aucune copie ne peut reproduire fidèlement une telle piste, dite **non reproductible**. L'application ne contourne pas cette limite, mais elle la détecte en copie exacte du flux et vous prévient. En mode secteur, le flux n'est pas analysé : une telle protection n'est ni détectée ni recopiée.

Quand l'original porte de telles pistes :

- l'étape 2 affiche « ! », avec un détail qui se termine par « …, N à zone instable », et le journal liste ces pistes ;
- l'encadré du changement de disquette commence par « PROTECTION PROBABLE : N piste(s) de l'original changent d'un tour à l'autre (bits faibles) : une copie ne peut pas les reproduire et risque de ne pas fonctionner. » ;
- au contrôle, une piste faible ou instable sur la copie n'est ni réécrite ni comptée : une nouvelle écriture ne la rendrait pas plus fidèle ;
- le rapport les liste sur la ligne `Instables` ;
- un verdict favorable devient « RESTAURATION RÉUSSIE (avec réserve : protection non reproductible) », complété par « Attention : N piste(s) de l'original non reproductible(s) … : la copie n'en a reçu qu'un tour figé et risque de ne pas fonctionner. ».

**Que faire.** Essayez la copie sur la machine d'origine : c'est le seul test qui vaille. Si elle ne démarre pas, la protection en est probablement la cause, et aucune nouvelle restauration n'y changera rien. Conservez le fichier `… - original.scp` : il contient les 5 tours lus, protection comprise, et constitue l'archive de référence de votre disquette.

Une zone instable plus courte, raccord d'écriture ou courte protection, ne déclenche aucun avertissement ; le journal la signale, et « Écraser quand même » ne réécrit pas son cylindre.

**Pistes déjà hors norme.** Une piste de l'original peut aussi être hors norme par ses seules erreurs : protection comme Copylock, ou défaut d'origine. En copie exacte du flux, le contrôle ne la réécrit pas et ne la compte pas si elle se relit faible sur la copie, car une réécriture ne la rendrait pas plus conforme. Le journal la cite : `Contrôle : … piste(s) déjà hors norme dans l'original, non réécrite(s) : …`. La restauration n'échoue pas à cause d'elle, et « Écraser quand même » ne réécrit pas son cylindre. Une écriture ratée sur cette piste n'est donc pas détectée : essayez la copie sur la machine d'origine.

**Avec un format choisi**, des secteurs illisibles regroupés sur une ou deux pistes sont souvent des secteurs volontairement illisibles d'une protection. La restauration s'arrête avant d'écrire et conseille « Relancez avec « Copie exacte du flux ». » : suivez ce conseil, ou relancez en détection automatique.

## Restaurer pour un lecteur cible

Une copie destinée à un autre lecteur que celui de la restauration, par exemple restaurée avec un lecteur de PC branché en `A` pour être lue dans un Amiga dont le lecteur est branché en `0` pour la calibration croisée, s'écrit avec la courbe croisée « A → 0 » (voir [Calibration croisée pour un lecteur cible](Précompensation-et-calibration#calibration-croisée-pour-un-lecteur-cible)). La restauration n'a pas de réglage propre pour cela : elle suit le lecteur cible choisi pour le lecteur qui écrit dans la page « Lecteurs » ou dans la liste « Lecteur cible : » de l'onglet « Écriture » (voir [Écrire pour un lecteur cible](Écriture#écrire-pour-un-lecteur-cible)). Choisissez-le avant de lancer : pendant la restauration, l'onglet « Écriture » est verrouillé.

**Ce qui change.**

- Le cadre « 2. Calibration du lecteur » le signale, par exemple « Lecteur cible 0 : courbe croisée A → 0 (par tête, 09/11/2026), à la place de celle du lecteur A, sans calibration. ». Le texte gris des règles, à droite, devient « Règles appliquées à la copie : écriture tête par tête par le lecteur A avec la courbe croisée A → 0 et, si le lecteur A a sa courbe, son facteur de marque, sans calibration ni mesure de la destination, … », et l'infobulle du cadre ne parle pas de la calibration d'un lecteur sans courbe.
- Au lancement, le journal l'annonce : `Restauration pour le lecteur cible 0 : une copie secteur sera écrite par le lecteur A avec la courbe croisée A → 0 de sa famille, sans calibration ni mesure de la destination ; le contrôle après écriture relit avec le lecteur A.`
- La copie secteur par secteur est écrite tête par tête avec les courbes croisées standard par tête si elles sont à jour, sinon avec la courbe croisée commune pour les deux têtes. Depuis la 12.11, quand le lecteur qui écrit a sa propre courbe, son facteur de marque s'y applique, comme à une écriture ordinaire sans mesure ; sinon, le facteur 1. Le lecteur n'est pas calibré, même s'il n'a aucune courbe propre, et la destination n'est pas mesurée : `Restauration : écriture pour le lecteur cible 0 avec la courbe croisée, le lecteur A n'est pas calibré.` L'étape 5 affiche « – » avec « écriture pour le lecteur cible 0 : courbe croisée A → 0, ni calibration ni mesure de la destination ».
- Le contrôle après écriture et la comparaison relisent avec le lecteur A, pas avec le lecteur cible. Le verdict du contrôle le rappelle par « (relu par le lecteur A, pas par le lecteur cible 0) ». Le juge final reste la relecture par le lecteur cible.
- Une copie exacte du flux n'est pas concernée : gw l'écrit telle quelle, sans précompensation, et le journal note que le lecteur cible est sans effet sur cette écriture. Le cadre « 2. Calibration du lecteur » et le texte gris des règles n'en parlent pas.

**Refus au lancement.** Quand l'écriture de la copie serait refusée, la restauration refuse dès le clic sur « RESTAURER LA DISQUETTE », avant de lire l'original, avec une fenêtre « Restauration ». Rien n'est lu ni écrit.

| Cas | Message |
|---|---|
| Aucune courbe croisée standard pour ce couple de lecteurs, ni par tête à jour, ni commune | « Restauration refusée : lecteur cible 0 choisi pour le lecteur A dans l'onglet Écriture, sans courbe croisée A → 0 pour la famille Standard 2 us (copie secteur double densité). Lancez « Calibrer pour un lecteur cible… » (onglet Écriture, lecteur qui écrit A, lecteur cible 0, famille Standard 2 us), ou choisissez « (même lecteur) » dans la liste « Lecteur cible ». » |
| Format haute densité choisi dans la liste « Format : » | « Restauration refusée : lecteur cible 0 choisi pour le lecteur A dans l'onglet Écriture, et format haute densité amiga.amigados_hd : la calibration croisée n'existe qu'en double densité. Choisissez « (même lecteur) » dans la liste « Lecteur cible » de l'onglet Écriture. » |

Le cadre « 2. Calibration du lecteur » annonce ces deux cas avant le clic : « Lecteur cible 0 : aucune courbe croisée standard A → 0, la restauration sera refusée au lancement. », ou, avec un format haute densité, « Lecteur cible 0 : aucune calibration croisée en haute densité, la restauration au format amiga.amigados_hd sera refusée. » ; dans les deux cas, le texte gris des règles annonce aussi le refus, par exemple « Règles appliquées à la copie : aucune avec le lecteur cible 0 : sans courbe croisée standard A → 0, la restauration sera refusée au lancement. … », et le bouton « Courbe » du cadre est inactif. En détection automatique, le format n'est connu qu'après la lecture de l'original : une disquette reconnue haute densité fait alors échouer la restauration à l'étape 5, avant toute écriture, avec « écriture pour le lecteur cible 0 refusée, rien n'a été écrit : l'original lu est en haute densité (…), et la calibration croisée n'existe qu'en double densité (standard, long track). Choisissez « (même lecteur) » dans la liste « Lecteur cible » de l'onglet Écriture, puis relancez la restauration. ». Si la restauration d'une disquette reconnue haute densité s'arrête plus tôt, à la lecture ou au changement de disquette, ce refus n'a pas eu lieu : la ligne « Règles » de son rapport dit « écriture pour le lecteur cible 0 non atteinte (elle serait refusée en haute densité : la calibration croisée n'existe qu'en double densité) ».

## Exemple 1 : disquette Amiga

Vous avez une disquette Amiga « Workbench 1.3 » d'origine et un lecteur 3,5", branché en A sur une nappe PC avec twist. C'est la première restauration sur ce lecteur.

1. Ouvrez la fenêtre de protection de l'original et insérez-le dans le lecteur. Vérifiez que la pastille du bandeau affiche « Écrit : A ».
2. Laissez « Format : » sur « Détection automatique (conseillée) » et réglez « Nom : » sur `Workbench 1.3`. Laissez « Dossier : » vide.
3. Cliquez sur « RESTAURER LA DISQUETTE », cochez « La disquette d'ORIGINE est dans le lecteur A », puis cliquez sur « Commencer la lecture ». La ligne sous la liste affiche « Format détecté : Amiga double densité (amiga.amigados) ». L'étape 2 affiche ✓ « 1760/1760 secteurs lus », soit 80 cylindres × 2 têtes × 11 secteurs.
4. Au son d'alerte, retirez l'original et rangez-le. Insérez la disquette vierge, fenêtre de protection fermée, et cliquez sur « Continuer ». L'étape 4 affiche ✓ « ce n'est pas l'original ».
5. La fenêtre « Calibration precomp » s'ouvre. Votre disquette vierge est neuve et vous en avez d'autres : laissez la case décochée et cliquez sur « Lancer la calibration ». La disquette reçoit le motif de test sur les cylindres 0 à 79, puis la copie.
6. Les huit étapes passent en ✓. L'encadré vert affiche « RESTAURATION RÉUSSIE », puis « La copie a été écrite tête par tête, toutes ses pistes sont saines et elle est identique à l'original, secteur par secteur. ».

Extrait du journal ; dans les extraits de cette page, `…` remplace une valeur variable, une partie d'un chemin ou des lignes omises :

```
=== RESTAURATION : Workbench 1.3 (format détecté à la lecture) ===
>>> gw read --drive=A --format=ibm.scan --raw --revs=2 --retries=0 --tracks=c=0:h=0-1 "C:\…\GreaseweazleGUI\detect-….scp"
…
Détection du format : AmigaDOS 22/22, IBM 0 (pistes 0.0 et 0.1 : vide, vide) ; format retenu : amiga.amigados.
Original : lecteur A -> C:\…\Workbench 1.3 - original.adf
…
Restauration : original lu en entier, 1760/1760 secteurs.
…
Écriture lente : image entière, profil Auto, effacement avant l'écriture (haute fréquence en double densité, pré-effacement en haute densité), effacement des pistes vides, tête 0 puis tête 1, contrôle de toutes les pistes, 3 passes de réécriture ; vérification du contenu par l'application quand elle s'applique, sinon vérification gw, 10 essais.
Restauration : calibration par tête en test fin (aucune calibration existante).
Restauration : écriture tête par tête, 20 essais par piste, contrôle de toutes les pistes (5 passes au plus).
…
Effacement haute fréquence avant l'écriture (disquette double densité, lecteur A) : pistes c=0-79:h=0-1, puis écriture sans pré-effacement.
…
CONTRÔLE APRÈS ÉCRITURE : 160/160 pistes saines
…
Restauration : copie IDENTIQUE à l'original, 1760 secteurs relus du premier coup.
RESTAURATION RÉUSSIE
```

La ligne « Écriture lente : … » donne les réglages habituels de ce bouton ; la restauration les remplace par les siens, deux lignes plus bas : 20 essais au lieu de 10, 5 passes au lieu de 3. Juste avant l'écriture, toutes les pistes de la copie sont effacées en [haute fréquence](Glossaire#effacement-haute-fréquence), puis écrites tête par tête.

Le dossier `Documents\Greaseweazle Studio\Restaurations` contient ensuite `Workbench 1.3 - original.adf` (901 120 octets), `Workbench 1.3 - copie relue.adf` et `Workbench 1.3 - rapport.txt`. La sauvegarde est une image Amiga standard : vous pouvez l'ouvrir dans un émulateur ou l'écrire plus tard sur une autre disquette.

Lors de la restauration suivante, la calibration enregistrée est réutilisée, sans recalibration. Avec la case « Mesurer la disquette avant l'écriture lente : … » cochée, la fenêtre « Calibration precomp » s'ouvre seulement pour mesurer le niveau sur la destination, au motif, même avec « sur l'image à écrire » dans la liste « Mesure : » : laissez la destination dans le lecteur.

## Exemple 2 : jeu protégé contre la copie

Vous avez un jeu Amiga sur une disquette protégée contre la copie, et un seul lecteur 3,5", en A.

1. Insérez l'original protégé dans le lecteur.
2. Laissez « Format : » sur « Détection automatique (conseillée) » et réglez « Nom : » sur `Jeu protégé`.
3. Cliquez sur « RESTAURER LA DISQUETTE », cochez la case, puis cliquez sur « Commencer la lecture ».

La protection rend une des deux premières pistes incomplète : la détection retient la copie exacte du flux, sans lecture secteur.

```
=== RESTAURATION : Jeu protégé (format détecté à la lecture) ===
…
Détection du format : AmigaDOS 11/22, IBM 0 (pistes 0.0 et 0.1 : vide, vide) ; protection contre la copie probable (piste 0.1 incomplète), copie exacte du flux.
Original : lecteur A -> C:\…\Jeu protégé - original.scp
>>> gw read --drive=A --revs=5 "C:\…\Jeu protégé - original.scp"
Reading c=0-81:h=0-1 revs=5
…
Restauration : flux de l'original, 164 pistes : … saines, … à surveiller, … critiques.
Restauration : empreinte de l'original prise sur la piste … (8 blocs de référence) : la disquette de destination y sera comparée.
```

La ligne sous la liste affiche « Format détecté : Amiga double densité, copie exacte du flux ». Sans format, gw enregistre le flux de chaque piste, sur 5 tours, dans un fichier `.scp`, le format de référence pour archiver une disquette. Il lit les cylindres 0 à 81, soit 164 pistes. L'étape 2 affiche « ! », avec « copie exacte du flux, protection contre la copie probable » en tête de son détail. Quelques pistes critiques sont normales : pistes de la protection, ou cylindres 80 et 81, qu'une disquette de 80 cylindres n'utilise pas. Si la disquette n'est pas protégée et que des pistes sont critiques, cliquez sur « Annuler » à la pause, nettoyez les têtes et relancez.

À la pause, remplacez l'original par une disquette vierge, non protégée, et cliquez sur « Continuer ». L'étape 4 relit la piste de l'empreinte et affiche ✓ « ce n'est pas l'original ». L'étape 8 affiche « – » « non applicable à une copie de flux ». L'étape 5 donne le résultat de la mesure de la destination, ou « – » avec la raison d'une mesure non faite, par exemple « niveau non mesuré : aucune calibration par tête à jour… ». Chaque commande d'écriture se termine par `No tracks verified (Reason: Verify unavailable)` : gw ne sait pas vérifier un flux, c'est normal. Le contrôle de l'étape 7 est donc le seul contrôle de qualité de la copie.

Un verdict « RESTAURATION RÉUSSIE » se termine par « … essayez-la sur la machine d'origine. ». Faites-le : c'est le seul véritable test d'une disquette protégée. « RESTAURATION ÉCHOUÉE : N piste(s) faible(s) : … » signale des pistes saines ou à surveiller sur l'original mais faibles sur la copie : essayez une autre disquette de destination. Une piste de protection que l'application n'a pas reconnue peut toutefois rester faible : essayez la copie sur sa machine avant de conclure.

Les fichiers obtenus sont `Jeu protégé - original.scp`, archive complète de l'original, et `Jeu protégé - rapport.txt`, sans « copie relue ».

## En cas de problème

| Situation | Que faire |
|---|---|
| « aucune donnée lisible : disquette vierge, absente ou têtes sales » à l'étape 1 | Rien n'a été écrit. Vérifiez que l'original est dans le lecteur choisi, puis nettoyez les têtes. |
| « format haute densité non reconnu (…) » ou « format haute densité étendu » à l'étape 1 | Rien n'a été écrit. Si vous connaissez le format, choisissez-le dans la liste « Format : ». |
| « … secteur(s) illisible(s) sur l'original … » ou « gw n'a imprimé aucun bilan de secteurs : … » | Rien n'a été écrit. Nettoyez les têtes et relancez, ou essayez un autre lecteur. Si presque tous les secteurs manquent, vérifiez le « Format : », ou laissez la détection automatique. Si le verdict évoque une protection, relancez avec « Copie exacte du flux ». |
| « … secteur(s) hors du format … ignoré(s) par gw … » | Rien n'a été écrit. Relancez avec « Copie exacte du flux », ou choisissez le format exact de la disquette. |
| « lecture sans données exploitables : … » | Rien n'a été écrit. Vérifiez que l'original est dans le lecteur choisi, nommé par le message, puis nettoyez les têtes. |
| « flux haute densité : … » | Relancez avec le format `amiga.amigados_hd` ou `ibm.1440`. |
| « opération gw incomplète : … » ou « la lecture n'a produit aucun fichier … » | Si le journal contient `Disk is Write Protected`, retirez la protection de la destination et relancez. Sinon, vérifiez la disquette et la lettre du lecteur. |
| « la disquette insérée semble être l'original » | Voir [5. Vérification de la destination](#5-vérification-de-la-destination). |
| « … secteur(s) différent(s) … » à l'étape 8, ou « N piste(s) faible(s) : … » à l'étape 7 | Essayez une autre disquette de destination, puis nettoyez les têtes. La sauvegarde `… - original.adf` peut aussi être écrite par l'écriture « Soignée » de la page « Écrire », avec des règles moins strictes ([Écriture lente](Écriture-lente)). |
| « l'écriture n'a pas démarré (calibration refusée ou annulée ? voir le journal) » | Relancez et cliquez sur « Lancer la calibration », après avoir inséré une disquette sacrifiée si besoin. Pour la mesure du niveau, laissez la destination dans le lecteur : le niveau se mesure sur elle. |
| « Restauration refusée : lecteur cible … choisi pour le lecteur … dans l'onglet Écriture, … » au lancement | Rien n'a été lu ni écrit. Faites la calibration croisée standard de ce couple de lecteurs, ou choisissez « (même lecteur) » dans la liste « Lecteur cible : » de l'onglet « Écriture ». Voir [Restaurer pour un lecteur cible](#restaurer-pour-un-lecteur-cible). |
| « écriture pour le lecteur cible … refusée, rien n'a été écrit : … » à l'étape 5 | La détection a reconnu un format pour lequel l'écriture pour le lecteur cible est refusée, haute densité par exemple. Relancez avec « (même lecteur) » dans la liste « Lecteur cible : ». |
| « résultat de calibration refusé », « calibration interrompue » ou « calibration sans mesure exploitable » | Calibrez à l'avance sur une disquette sacrifiée, une autre si celle-ci est en cause, puis relancez. |
| « calibration rapide sans mesure exploitable » ou « une face ne réagit pas à la précompensation » (mesure du niveau) | Essayez une autre disquette de destination. Si une face ne réagit toujours pas, faites contrôler la tête et le lecteur. |
| « Calibration : avertissement validé automatiquement après 120 s sans réponse. » | Ce n'est pas une erreur : la case « Écriture sans surveillance » était cochée et personne n'a répondu. La destination a reçu le motif de test avant la copie, et le verdict juge la copie. La calibration ne sera plus refaite. |
| Lecteur remplacé, branché à la même place | L'application reconnaît un lecteur à sa seule lettre ou à son numéro et réutilise la calibration de l'ancien, sans réserve. Calibrez le nouveau lecteur à l'avance : ses courbes par tête, plus récentes, remplacent celles de l'ancien. Autre solution, valable pour tous les types de disquettes et sans retour possible dans l'application, sauf par la copie de la configuration faite juste avant : « Effacer les calibrations ». La restauration suivante d'une disquette double densité, copiée secteur par secteur, calibre alors chaque tête en test fin ; voir [Effacer les calibrations](Précompensation-et-calibration#effacer-les-calibrations). |
| La copie d'une disquette protégée ne démarre pas | Après un verdict « avec réserve », aucune nouvelle restauration n'y changera rien. Conservez l'original et le fichier `… - original.scp`. |

Pour les autres messages, consultez [Dépannage](Dépannage).

## Détails techniques

### Règles strictes

Les règles les plus strictes ne consistent pas à essayer à l'infini : les critères d'acceptation sont sévères, et les essais plus nombreux qu'à l'ordinaire mais limités. Quand une limite est atteinte, la restauration s'arrête et en donne la raison.

| Règle | Valeur |
|---|---|
| Détection automatique | Pistes 0.0 et 0.1 lues en flux brut, 2 tours, sans nouvel essai ; décodages hors ligne |
| Tours lus par piste de l'original | 5 |
| Relectures d'une piste incomplète de l'original | 10 par série, 3 séries ; entre deux séries, la tête repart au cylindre 0 puis revient |
| Secteurs manquants acceptés | 0 : arrêt avant toute écriture, ou relance en copie exacte du flux en détection automatique |
| Vérification de la destination | Avec un format : cylindre 0, 3 tours, 2 relectures au plus. En copie de flux : piste de l'empreinte, 2 tours. |
| Calibration | Existante réutilisée, jamais refaite ; sinon par tête, en test fin, sur tous les cylindres, avec le contrôle de surface de la première passe. Jamais en haute densité |
| Mesure de la destination | Double densité : calibration rapide de la disquette de destination avant l'écriture, ou mesure complète de cette disquette avec « complète, au motif » dans la liste « Mesure : » de l'onglet « Écriture » ; jamais en copie exacte du flux, en haute densité, pour un lecteur cible, ni sur l'original écrasé à votre demande ; raison au journal quand elle n'a pas lieu |
| Préchauffage du lecteur | Avant l'écriture, comme toute écriture lente ; en général sauté, la lecture de l'original venant de faire travailler le lecteur |
| Écriture | Tête 0 puis tête 1, une commande par tête : dans une seule commande, gw appliquerait la même précompensation aux deux faces |
| Effacement avant l'écriture | Double densité : effacement haute fréquence de toutes les pistes à écrire, puis écriture sans pré-effacement ; sur une disquette identique à l'original, chaque tête juste avant son écriture. Haute densité : pré-effacement de chaque piste |
| Vérification par gw | Chaque piste relue juste après son écriture (mode secteur) |
| Essais d'écriture par piste | 20 |
| Contrôle de toutes les pistes | 3 tours par piste, seuils de jitter de la carte « Régler le jitter » de la page « Accueil » ; non applicable en haute densité |
| Passes de réécriture | 5 au plus, pistes faibles seulement |
| Relecture finale | Sans aucun nouvel essai |
| Différences acceptées à la comparaison | 0 secteur |

Pour comparaison, l'écriture « Soignée » de la page « Écrire » écrit avec 10 essais par piste et 3 passes de réécriture, sans relecture finale ni comparaison.

### Commandes gw

| Étape | Mode secteur | Copie de flux |
|---|---|---|
| 1. Détection (automatique seulement) | `gw read --format=ibm.scan --raw --revs=2 --retries=0 --tracks=c=0:h=0-1 "%TEMP%\GreaseweazleGUI\detect-<date>.scp"`, puis `gw convert --format=amiga.amigados --tracks=c=0:h=0-1` de ce flux vers `detect-<date>-amiga.adf` (`amiga.amigados_hd` pour un flux haute densité). Pour un format IBM : `gw convert --format=<format> --tracks=c=0:h=0` vers `detect-<date>-boot.img`, pour le secteur de démarrage. Piste 0 vierge en double densité : `gw read --revs=2 --tracks=c=1,40,79:h=0-1 "…\detect-<date>-sonde.scp"`. | Idem |
| 1. Lecture | `gw read --format=F --revs=5 --retries=10 --seek-retries=2 "<nom> - original.<ext>"` | `gw read --revs=5 "<nom> - original.scp"` |
| 4. Sonde | `gw read --format=F --tracks=c=0:h=0-1 --revs=3 --retries=2 "%TEMP%\GreaseweazleGUI\restore-probe-<date>.<ext>"` | Avec empreinte : `gw read --tracks=c=C:h=H --revs=2 "%TEMP%\GreaseweazleGUI\restore-probe-<date>.scp"`, C.H étant la piste de l'empreinte. Sinon, aucune. |
| 6. Préchauffage, s'il a lieu | `gw read --revs=3 --tracks=c=<un cylindre sur 10>:h=<têtes écrites> "%TEMP%\GreaseweazleGUI\write-warmup.scp"`, répété jusqu'à la durée prévue ([règles](Écriture-lente#règles-du-préchauffage)) | Idem |
| 6. Écriture | Double densité : `gw erase --hfreq --tracks=<pistes de l'image>`, puis `gw write [--erase-empty] --retries=20 --format=F --precomp <tête 0> --tracks=h=0`, puis la tête 1 avec `--tracks=h=1`. Haute densité : `gw write --pre-erase …`, sans `gw erase`. Après « Écraser quand même », chaque `gw write` suit le `gw erase --hfreq` de sa seule tête. | `gw erase --hfreq --tracks=<pistes du flux>`, puis `gw write --erase-empty --retries=20 … --tracks=h=0`, puis `h=1`. Après « Écraser quand même » avec des cylindres préservés : effacement et écriture de chaque tête limités à `--tracks=c=<cylindres réécrits>:h=0`, puis `h=1`. |
| 7. Contrôle | `gw read --revs=3 --tracks=<pistes écrites> …`, puis réécritures ciblées, chacune précédée de `gw erase --hfreq` sur ses pistes | Idem |
| 8. Relecture finale | `gw read --format=F --retries=0 "<nom> - copie relue.<ext>"` | Aucune |

- Chaque lecture et chaque écriture commencent par `--drive` (et `--device` si le champ « Port COM : » est rempli) et reprennent les options de lecteur de l'onglet « Écriture ». Les éléments de géométrie du champ « Pistes : » (`step`, `hswap`, `h0.off`, `h1.off`) sont ajoutés en `--tracks=` aux lectures, détection comprise, et conservés par l'écriture. Les décodages `gw convert` travaillent sur un fichier et n'utilisent pas le lecteur.
- `--retries` de `gw write` compte les réécritures après un échec de la vérification gw : en copie de flux, sans vérification, il ne sert pas, et un `--precomp` éventuel n'est pas appliqué.
- Extension : `.adf` pour `amiga.*`, `.st` pour `atarist.*`, `.img` pour `ibm.*`, `.scp` en copie de flux.

### Réglages appliqués pendant la restauration

L'écriture passe par l'onglet « Écriture », réglé le temps de la restauration : image `… - original`, format de la restauration (`(auto)` en copie de flux), « Écriture lente », « Effacer avant d'écrire » et « Contrôler toutes les pistes » cochés, « Sans vérification » décoché, « Essais : » 20, « Passes de réécriture : » 5, précompensation en profil Auto et « Calibration précomp : » sur « Test fin : tous les cylindres ». « Effacer les pistes vides » n'est coché que si le nombre de faces de l'image est connu : ADF, ou SCP d'après sa table des pistes. Ces réglages temporaires ne sont jamais enregistrés ; à la fin, réussie ou non, l'onglet retrouve son état d'avant.

Les options de lecteur « Face B flippy (--reverse) », « Densel : » et « Fake index : » s'appliquent à toutes les lectures et écritures ; « Diskdefs : », aux écritures seulement.

### Lecture en copie de flux

Chaque piste de l'original est notée comme dans l'onglet « Qualité & alignement », toujours aux seuils Standard : un réglage strict de « Régler le jitter » fait réécrire davantage de pistes de la copie, sans faire rejeter un original lisible. Les erreurs et la stabilité sont calculées comme dans cet onglet, sans le raccord d'écriture près de l'index et sur des tours alignés (voir [Analyse d'une piste](Qualité-et-alignement#analyse-dune-piste)). Les trous de signal sont comptés partout, comme au contrôle de la copie : l'original et sa copie sont jugés par la même règle. Le trou court qu'un duplicateur laisse près de l'index, que la mesure de l'onglet « Qualité & alignement » ne compte plus depuis la 12.14, compte donc ici comme avant : le bilan de l'original peut montrer « à surveiller » une piste que la mesure dit saine (voir [Analyse d'une piste](Qualité-et-alignement#analyse-dune-piste)). Ce jugement de l'original n'est qu'un constat : la décision de continuer reste la vôtre, à la pause. Saine : erreurs hors classe ≤ 2, aucun trou de signal, stabilité entre tours ≤ 2, jitter < 120 ns. À surveiller : erreurs ≤ 20, trous ≤ 1, stabilité ≤ 10, jitter < 250 ns. Critique : au-delà, ou piste illisible.

La restauration s'arrête avant toute écriture si aucune piste n'est saine, si plus de la moitié sont critiques, si le flux est illisible ou vide, ou s'il est en haute densité. Sinon, la décision de continuer vous revient à la pause. Les pistes critiques, non reproductibles ou à courte zone instable sont mémorisées pour le contrôle et pour « Écraser quand même ». Il en va de même des pistes déjà hors norme : plus de 2 erreurs par tour, sans être critiques ni à zone instable. Les pistes de stabilité non mesurable sont mémorisées pour le seul contrôle.

**Zones instables.** L'analyse porte sur les pistes double densité (cellule du premier tour de 1 700 à 2 300 ns) lues sur au moins deux tours. Chaque tour devient une suite de classes d'intervalles. Le tour de référence est découpé en blocs de 32 intervalles, cherchés dans les autres tours près de leur position attendue ; le premier et le dernier bloc sont ignorés, et une piste de moins de 8 blocs n'est pas analysée. Un bloc est instable s'il manque dans au moins deux autres tours (un seul avec deux tours) : une erreur de lecture ne touche qu'un tour, des bits faibles changent à chaque tour. À partir de trois tours, le calcul est refait avec le deuxième tour comme référence, et le résultat le moins instable est retenu. Au moins 3 blocs instables consécutifs, avec au plus un quart de blocs instables, font une piste **non reproductible** ; la même règle marque « (zone instable) » une piste dans l'onglet « Qualité & alignement ». Sinon, au moins 2 blocs instables consécutifs font une **courte zone instable**, retenue seulement sur une piste non critique.

**Empreinte.** Sur le premier tour de chaque piste ni critique ni non reproductible, l'application cherche des blocs *riches* de 64 intervalles : sans intervalle hors classe, sans classe au-delà de 60 % du bloc, et présents une seule fois dans le tour, ce qui écarte les remplissages et les en-têtes communs à un format. Une piste d'au moins 24 blocs riches fournit 8 blocs répartis sur la piste ; la plus riche est retenue.

### Sonde de la destination

- **Avec un format**, les secteurs du cylindre 0 sont comparés au début de l'original, sur 2 × secteurs par piste × 512 octets (11 264 octets pour `amiga.amigados`). Un secteur non relu, rempli par gw du motif `-=[BAD SECTOR]=-`, est ignoré. La disquette est prise pour l'original si au moins un secteur a été relu et que tous les secteurs relus sont identiques. Une disquette vierge, dont aucun secteur n'est lisible, passe donc.
- **En copie de flux**, chaque tour relu est classé avec la cellule de l'original et avec sa propre cellule, pour tolérer un lecteur d'une autre vitesse de rotation.
- Une sonde sans fichier, une erreur gw ou une lecture incomplète ramènent à la pause, sans échec.
- **« Écraser quand même » en copie de flux** : les cylindres préservés portent, sur l'une ou l'autre face, une piste critique, non reproductible, à courte zone instable ou déjà hors norme sur l'original. L'écriture se limite aux autres cylindres, et le contrôle ne relit pas les cylindres préservés. Le journal les liste (« Restauration : écriture sur une disquette identique à l'original : cylindres … non réécrits … »). Si aucun cylindre ne reste à écrire, l'écrasement est refusé ; une seconde garde arrêterait la restauration avec « aucun cylindre réécrivable sans toucher aux pistes non reproductibles : rien n'a été écrit ».

### Calibration pendant la restauration

Seules comptent les courbes du lecteur choisi retenues au démarrage : celles du calcul de calibration actuel de leur famille, quelle que soit la version de l'application qui les a faites, et celles d'un autre calcul que vous avez conservées. Avec un lecteur cible, ce sont les courbes croisées standard du lecteur choisi vers ce lecteur cible, et rien n'est calibré ni mesuré (voir [Restaurer pour un lecteur cible](#restaurer-pour-un-lecteur-cible)). Comme l'écriture lente, la restauration utilise les courbes par tête de la famille si les deux existent et ne sont pas antérieures à la courbe commune, sinon la courbe commune pour les deux têtes. Pour la mesure du niveau, une courbe commune est décalée séparément pour chaque tête.

Le nombre de cylindres de l'original vient de l'image lue (ADF) ou de son format (`.st`, `.img`) : 40 pour `ibm.360`, 80 pour les autres formats de la liste. Une courbe qui en compte plus de 4 de moins n'est pas refaite : elle reçoit la réserve « courbe de … cylindres pour une image de … », à l'étape 5 et dans la ligne `Remarque sur cette calibration : …` du journal. Une courbe plus longue que l'original le couvre, sans réserve.

Le détail de l'étape 5 se compose du texte de la calibration, de ses réserves, puis, si le niveau est mesuré, de « ; niveau mesuré sur la destination : … (n passe(s)) », de « ; forme approximative » s'il y a lieu et des réserves de la fenêtre de décision. Si le niveau n'a pas pu être mesuré, il se termine par « ; niveau non mesuré : … ». L'étape passe en « ! » si la calibration existante porte une réserve, si une tête n'a pas convergé pendant la calibration de cette restauration ou y reste au plafond de son calcul, si le niveau n'a pas été mesuré, ou si la fenêtre de décision de la mesure du niveau s'est ouverte.

La configuration n'est pas enregistrée pendant la restauration, même après une calibration. Elle l'est à la fin, réussie ou non, une fois l'onglet « Écriture » rétabli, avec les calibrations et les niveaux obtenus. Après les valeurs de la courbe, le journal d'une calibration faite pendant la restauration l'annonce :

```
Courbe obtenue avec le calcul de calibration v12.8.2.
Profils par tête appliqués par le mode Auto en écriture lente à toute image Standard 2 us ; ils seront enregistrés dans la configuration à la fin de la restauration.
```

Les algorithmes et les seuils de la calibration sont décrits dans [Calibration : détails techniques](Calibration-détails-techniques).

### Contrôle et comparaison

- Le contrôle est celui de [Contrôle après écriture](Contrôle-après-écriture), avec 5 passes au plus. La copie est jugée avec les seuils de « Régler le jitter », l'original toujours aux seuils Standard. À partir de 20 pistes, si plus de la moitié sont faibles au premier contrôle (seuils Standard), aucune réécriture n'est lancée.
- En copie de flux, les pistes critiques, non reproductibles ou déjà hors norme sur l'original sont mesurées, mais ni comptées ni réécrites si elles se relisent faibles ou instables. Le bilan les met à part : « CONTRÔLE APRÈS ÉCRITURE : n/m pistes saines, N piste(s) non reproductible(s) ou déjà critique(s) non comptée(s) : … », puis « , N piste(s) déjà hors norme dans l'original non comptée(s) : … ».
- Une zone instable sur une piste stable de l'original, ou sur toute piste en mode secteur, est un défaut de la copie : la piste passe au moins « À SURVEILLER » et elle est réécrite. Restée instable après 5 passes, elle fait échouer la restauration.
- En copie de flux, une zone instable sur une piste à courte zone instable de l'original, ou de stabilité non mesurée, est marquée « NON JUGÉE (zone instable) ». Elle n'est ni réécrite ni comptée parmi les pistes saines, et ne fait pas échouer la restauration, sauf si la piste dépasse par ailleurs les seuils de qualité.
- La comparaison porte sur chaque bloc de 512 octets. « non relu(s) du premier coup » compte les secteurs que la relecture a remplis du motif `-=[BAD SECTOR]=-`. « relecture de la copie impossible » signifie que la relecture finale n'a produit aucun fichier.

### Haute densité

Avec `amiga.amigados_hd` (ADF de 1 802 240 octets, 22 secteurs par piste) ou `ibm.1440`, la calibration est marquée « – » : la restauration ne calibre jamais en haute densité. L'écriture, en profil Auto, applique les courbes de la famille « Haute densité 1 us » : les courbes par tête si elles sont à jour, sinon la courbe commune, sinon le profil d'origine `0=70:40=100:65=140`. Le journal l'indique par « Profil precomp : Auto : image haute densité (…) -> … », puis, avec des courbes par tête :

```
Image haute densité (format haute densité amiga.amigados_hd) : calibration par tête de la famille Haute densité 1 us du … appliquée par le mode Auto ; jamais de calibration automatique en haute densité.
```

Sans courbes par tête à jour, la ligne devient « Image haute densité (…) : pas de calibration par tête à jour pour la famille Haute densité 1 us (…) : écriture avec le profil … », suivie de la façon de calibrer. Pour qu'une restauration haute densité reçoive des courbes par tête, calibrez à l'avance (voir le paragraphe « Calibrer à l'avance (facultatif) » de [6. Calibration du lecteur, si nécessaire](#6-calibration-du-lecteur-si-nécessaire)). Le contrôle des pistes est marqué « – » « non applicable à ce format » : l'analyse de flux est faite pour le MFM double densité. La sonde, la vérification gw et la comparaison ont lieu, et le verdict le précise : « … Le contrôle des pistes ne s'applique pas à ce format (haute densité). ». En copie de flux, la haute densité est refusée ; en détection automatique, un format haute densité inconnu arrête la restauration. Voir [Formats et limites](Formats-et-limites).

### Fichiers et rapport

| Fichier | Contenu |
|---|---|
| `<nom> - original.<ext>` | Lecture de l'original, conservée même après un échec. |
| `<nom> - lecture secteur incomplète.<ext>` | Lecture secteur gardée quand la détection automatique l'a relancée en copie exacte du flux. |
| `<nom> - copie relue.<ext>` | Relecture finale de la copie, mode secteur seulement. |
| `<nom> - rapport.txt` | Rapport texte UTF-8, écrit en fin de restauration, réussie ou non. |

Un « Dossier : » relatif est pris par rapport au dossier de l'application. Les caractères interdits dans un nom de fichier sont remplacés par `_`. Rien n'est jamais écrasé : si un rapport, un original ou une lecture secteur incomplète de ce nom existe déjà, quelle que soit son extension, le nom devient `<nom> (2)`, puis `<nom> (3)`.

Rapport de l'exemple 1 :

```
Greaseweazle Studio v12.8 - rapport de restauration
Date        : 15/10/2026 14:52, durée … min
Disquette   : Workbench 1.3
Mode        : secteur par secteur, format amiga.amigados
Détection   : Amiga double densité (amiga.amigados), 22/22 secteurs
Lecteur     : A
Original lu : C:\…\Workbench 1.3 - original.adf
Copie relue : C:\…\Workbench 1.3 - copie relue.adf
Règles      : lecture 5 tours, 10 essais x 3 séries ; destination mesurée avant l'écriture quand c'est possible (calibration rapide) ; écriture tête par tête, …

Étapes :
  [OK]    Lire la disquette d'origine : Workbench 1.3 - original.adf
  [OK]    Vérifier la lecture : 1760/1760 secteurs lus
  …
  [OK]    Calibrer le lecteur si nécessaire : faite (aucune calibration existante)
  …
  [OK]    Comparer la copie à l'original : identique, 1760 secteurs

CONTRÔLE APRÈS ÉCRITURE : 160/160 pistes saines

Verdict     : RESTAURATION RÉUSSIE
```

- `Date` : fin de la restauration ; `durée` en minutes, avec une décimale.
- `Détection` : en détection automatique seulement, le texte complet de la détection. Après un arrêt à l'étape 1, le rapport est écrit sans ligne `Original lu`.
- Lignes facultatives après `Original lu` : `Incomplète` (lecture secteur relancée en copie exacte du flux, avec le nombre de secteurs illisibles et hors du format), `Copie relue` (mode secteur), `Instables` (pistes non reproductibles), `Niveau` (niveau mesuré sur la destination et conservé, ou « niveau non mesuré : … » après « Écrire quand même »), `Préservés` (cylindres non réécrits).
- `Règles` : les règles de la copie faite, comme le texte gris de l'onglet : copie secteur double densité, comme dans l'exemple ; haute densité, sans calibration, ni mesure de la destination, ni contrôle des pistes ; copie exacte du flux, avec la lecture sans nouvel essai, sans précompensation, ni vérification gw, ni calibration, ni mesure, ni comparaison ; lecteur cible, avec la courbe croisée et la relecture par le lecteur de la restauration, ou « écriture pour le lecteur cible … refusée, rien n'a été écrit », ou encore, pour une restauration arrêtée avant une écriture qui serait refusée (original reconnu haute densité), « écriture pour le lecteur cible … non atteinte (elle serait refusée …) ».
- `Étapes` : `[OK]` réussie, `[ECHEC]` échec, `[-]` non applicable, `[!]` avec réserve, `[ ]` non atteinte, `[>]` en cours.
- `CONTRÔLE APRÈS ÉCRITURE` : seulement si le contrôle a eu lieu. `Verdict` : celui de l'écran, sans la phrase d'explication.

### Verdicts

- **Réussite** : le contrôle, s'il a eu lieu, n'a laissé aucune piste faible et, en mode secteur, la comparaison a trouvé une copie identique.
- **Réussite avec réserve**, en copie de flux : la copie a reçu au moins une piste non reproductible, ou au moins un cylindre a été préservé. Après « Écraser quand même », l'explication signale aussi les pistes non reproductibles préservées (« … protection d'origine intacte. ») et les cylindres ni réécrits ni contrôlés (« … s'il s'agissait d'une copie, elle est incomplète ; effacez-la puis relancez la restauration. »).
- **Échec en fin de parcours** : « RESTAURATION ÉCHOUÉE : » suivi des raisons, séparées par « ; », puis « Essayez une autre disquette de destination ; si le problème persiste, nettoyez les têtes du lecteur. Le détail est dans le rapport. ».
- **Arrêt en cours de route** : « RESTAURATION ÉCHOUÉE : » suivi de la cause, puis « Rien n'a été écrit : la disquette de destination n'a pas été touchée. » aux étapes 1 et 2, ou « Le détail est dans le journal et dans le rapport. » ensuite. Un arrêt pendant la pause, ou par « Annuler » dans la fenêtre « Calibration precomp », laisse aussi la destination intacte.

Autres causes d'arrêt : « gw a retourné le code N, voir le journal », « gw n'a pas pu être lancé », « contrôle des pistes indisponible », « erreur gw pendant le contrôle des pistes », « contrôle des pistes interrompu », « erreur interne : … », « l'écriture n'a pas démarré après la calibration, voir le journal » et « séquence arrêtée sans suite, voir le journal ». Cette dernière vient d'un chien de garde : il arrête la restauration si plus rien n'est en cours pendant plus de 5 s, hors des pauses et des fenêtres qui attendent votre réponse.

### Refus au départ et verrouillage

« RESTAURER LA DISQUETTE » refuse de démarrer, avec un message, si une opération est déjà en cours (préchauffage, détection des lecteurs et mesure continue de la qualité comprises), si `gw.exe` est introuvable, si le module d'analyse de flux n'a pas pu être compilé, si « Secteurs durs (--hard-sectors) » ou « TG43 lecteur 8 pouces (--gen-tg43) » sont cochés dans l'onglet « Écriture », ou si le dossier de sauvegarde ne peut pas être créé (« Dossier de sauvegarde inaccessible : … »). Avec un lecteur cible choisi dans l'onglet « Écriture », elle refuse aussi, avant de lire l'original, sans courbe croisée standard pour ce couple de lecteurs ou avec un format haute densité choisi (« Restauration refusée : lecteur cible … », voir [Restaurer pour un lecteur cible](#restaurer-pour-un-lecteur-cible)).

Pendant la restauration, « Enregistrer » et « Réinitialiser » sont désactivés, en plus des contrôles verrouillés ; les réglages temporaires de l'onglet « Écriture » ne sont jamais enregistrés. Pendant une commande gw, tout l'onglet est inactif et « Arrêter » est le seul moyen d'interrompre. Pendant la pause, « Arrêter » est inactif : utilisez « Annuler ».
