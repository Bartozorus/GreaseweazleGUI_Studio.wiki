# Précompensation et calibration

La précompensation corrige, au moment de l'écriture, un défaut physique des disquettes. La calibration mesure la bonne correction pour votre lecteur, cylindre par cylindre : l'application écrit un motif de test, le relit et en déduit une courbe. Le plus souvent, la calibration se lance d'elle-même à la première écriture depuis la Bibliothèque. Vous pouvez aussi la lancer depuis la carte « Calibrer le lecteur » de l'Accueil, pour un type de disquette, sans image. Une calibration complète écrase les pistes de test de la disquette insérée : faites-la sur une [disquette sacrifiée](Glossaire), jamais sur l'original.

Les algorithmes, les seuils et la lecture détaillée du journal sont décrits dans [Calibration : détails techniques](Calibration-détails-techniques).

## Le principe

Sur une disquette, les données sont de minuscules changements d'aimantation alignés le long de chaque piste : les transitions. Deux transitions proches se repoussent légèrement, comme deux aimants, et la relecture les trouve un peu décalées. C'est le décalage de pic. La [précompensation](Glossaire) décale très légèrement certaines transitions à l'écriture, pour qu'elles retombent au bon endroit.

Le besoin augmente en général vers le centre de la disquette, où les pistes sont plus courtes et les bits plus serrés. Les derniers cylindres demandent donc davantage de précompensation. Sur certains lecteurs, le besoin redescend par endroits, et la courbe le suit (voir « Quand le besoin redescend »).

La bonne valeur dépend du lecteur. L'application propose deux sortes de calibration :

- la **calibration complète**, en « Test standard : 1 cylindre sur 10 » ou en « Test fin : tous les cylindres », mesure la courbe du lecteur. Elle est enregistrée, puis le profil « Auto (selon image) » la réutilise à chaque écriture d'une image du même type ;
- la **calibration rapide**, « Test rapide : niveau et forme par disquette », est facultative. Elle reprend cette courbe et mesure son niveau sur la disquette qui va recevoir l'image, et aussi sa forme quand la disquette diffère de la référence, par exemple une disquette d'une autre marque (voir « La calibration rapide »).

Depuis la version 12.8.1, l'écriture lente mesure aussi par défaut la disquette à écrire **sur le contenu même de l'image**. Cette mesure garde la courbe du lecteur et cherche, tête par tête, le niveau de cette courbe qui se relit le mieux : le facteur, mémorisé ensuite pour le lecteur et, depuis la 12.9, pour la marque de la disquette (voir « La mesure sur l'image à écrire »).

Une disquette destinée à un autre lecteur, celui d'un Amiga par exemple, demande une autre précompensation que celle qui convient au lecteur qui l'écrit. Depuis la version 12.10, la **calibration croisée** la mesure : le lecteur qui écrit écrit le motif de test, le lecteur cible le relit. Depuis la 12.11, l'écriture pour ce lecteur cible mesure la disquette avec le lecteur qui écrit, puis applique, cylindre par cylindre, le facteur de la calibration croisée (voir « Calibration croisée pour un lecteur cible »).

Toute calibration mesure le lecteur dans les conditions de l'écriture de l'image. Sur une disquette double densité, chaque passe commence par un [effacement haute fréquence](Glossaire#effacement-haute-fréquence) des pistes qu'elle va écrire, puis écrit le motif de test sans pré-effacement. En haute densité, chaque piste est pré-effacée juste avant son écriture, comme l'image. La calibration efface ses pistes même si la case « Effacer avant d'écrire » de l'onglet « Écriture » est décochée.

Une calibration vaut pour une famille d'images : « Standard 2 us » (ADF, formats à secteurs), « Long track 1,89 us » (certains IPF ou HFE à pistes longues) ou « Haute densité 1 us » (Amiga HD, PC 1,44 Mo et autres formats MFM haute densité à 300 tr/min). Elle produit soit une courbe commune aux deux têtes, soit une courbe par tête, utilisée par l'[écriture lente](Écriture-lente). Depuis la version 12.10, chaque lecteur a ses propres courbes : pour chaque famille, une courbe commune et une courbe par tête, rangées sous le lecteur qui les a mesurées. Recalibrer un lecteur, même sur un autre nombre de cylindres, remplace sa courbe en place, sans toucher à celles des autres lecteurs (voir « Courbes par lecteur »).

Une image IPF est écrite avec la courbe de sa famille, mais certaines de ses pistes peuvent avoir la longueur de l'autre famille : le cylindre 0 de longueur standard d'une image à longues pistes, ou la longue piste d'une protection. Depuis la 12.14, chacune de ces pistes reçoit la précompensation de sa propre longueur, calculée d'après les courbes des deux familles : calibrez donc le lecteur pour le standard et pour le long track si vous écrivez des images IPF. Sans la courbe de l'autre famille, ces pistes gardent la précompensation de la famille de l'image, et le journal le dit. Voir [Précompensation selon la longueur de chaque piste](Écriture#précompensation-selon-la-longueur-de-chaque-piste-images-ipf).

La haute densité a ses propres règles : jamais de calibration automatique, pas de calibration rapide, réglages provisoires (voir « Calibrer en haute densité »). Restent non calibrables la haute densité à 360 tr/min, la très haute densité (ED), le FM, le GCR, les codages propres, les secteurs durs et la double densité à 360 tr/min (voir [Formats et limites](Formats-et-limites#formats-gw-et-calibration)). Depuis la 12.10, une image FM, GCR ou à codage propre est écrite sans précompensation : la précompensation de gw ne vaut que pour le MFM (voir [Images FM, GCR et codages propres](Écriture#images-fm-gcr-et-codages-propres)).

## Faut-il intervenir ?

En général, non.

- **Page « Écrire » (depuis la Bibliothèque).** Les cartes « Rapide » et « Soignée » de la page « Écrire », ouverte par « Écrire sur disquette », calibrent d'elles-mêmes si aucune calibration n'existe pour ce type d'image, après un avertissement : « Ce qui va se passer » l'annonce en orange avant le clic. Elles recalibrent aussi une courbe qui couvre plus de 4 cylindres de moins que l'image. Par défaut, la disquette à écrire reçoit d'abord le motif de test, puis l'image. Vous pouvez l'épargner en calibrant sur une disquette sacrifiée (voir « Pas à pas : épargner la disquette à écrire (page « Écrire ») »). Une image haute densité fait exception : elle n'est jamais calibrée automatiquement (voir « Calibrer en haute densité »).
- **Restauration.** Pour une copie secteur en double densité, la restauration utilise la calibration existante et ne la refait jamais. Elle ne calibre chaque tête, en test fin, que si aucune calibration n'existe pour ce type d'image. Voir [Restaurer une disquette](Restaurer-une-disquette).
- **Avant une écriture lente.** Quand le lecteur est déjà calibré, la case « Mesurer la disquette avant l'écriture lente (…) » de l'onglet « Écriture », cochée par défaut, fait mesurer la disquette à écrire. Par défaut, la mesure se fait sur l'image elle-même : 40 cylindres de l'image sont écrits à trois niveaux de la courbe du lecteur, puis relus, en 12 minutes environ (voir « La mesure sur l'image à écrire »). Avec « rapide, au motif » dans la liste « Mesure : », c'est la mesure courte des versions précédentes, qui écrit le motif de test sur quelques cylindres, que l'image recouvre ensuite (voir [La mesure de la disquette avant l'écriture](Écriture-lente#la-mesure-de-la-disquette-avant-lécriture)).
- **Disquette relue par un autre lecteur.** Si vos disquettes sont écrites par un lecteur et lues par un autre, par exemple écrites avec le lecteur d'un PC pour être lues dans un Amiga, branchez les deux lecteurs sur le Greaseweazle, faites une calibration croisée, puis choisissez le lecteur cible dans « Les disquettes seront lues par : » de la page « Lecteurs » ou « La disquette sera lue par : » de la page « Écrire » (voir « Calibration croisée pour un lecteur cible »).
- **Onglet « Écriture ».** « ÉCRIRE LA DISQUETTE » ne fait jamais de calibration complète. Il écrit avec le profil affiché dans les champs de précompensation, comme « Précompensation (--precomp) : ». Sans calibration, ce profil contient les valeurs d'origine, mesurées par l'auteur sur le lecteur d'un Amiga 600 : elles ne tiennent pas compte du vôtre. Au « Test rapide », il mesure la disquette avant d'écrire, et refuse d'écrire sans calibration complète de référence (voir « La calibration rapide »).
- **Cylindres non convergés.** Quand quelques cylindres restent hors tolérance à la dernière vérification, la calibration les corrige et les relit d'elle-même, une seule fois (voir « Le nouvel essai des cylindres non convergés »).
- **Disquette de calibration défectueuse.** La première passe de la calibration la contrôle. Un défaut grossier ouvre la fenêtre « Contrôle de surface », sans compte à rebours (voir « Le contrôle de surface de la première passe »).
- **Résultat douteux.** Une fenêtre affiche la courbe et vous laisse décider, sans compte à rebours (voir « Résultat douteux : la fenêtre de décision »). Si la réserve peut venir de la disquette, elle propose de refaire la calibration sur une autre disquette et de comparer les deux courbes (voir « Refaire sur une autre disquette »).
- **Mise à jour de l'application.** Vos calibrations sont reprises tant que le calcul de calibration ne change pas. S'il a changé, une fenêtre vous demande au démarrage de recalibrer ou de conserver vos courbes. La version 12.10 change ce calcul en double densité, long track compris : les courbes double densité d'un autre calcul sont mises de côté au démarrage, avec le choix de les garder telles quelles ; recalibrez le lecteur qui écrit, de préférence en test fin, puis refaites une mesure sur l'image pour chaque marque de disquette (voir « Calibrations d'un autre calcul »).

Les autres cas sont dans « Quand recalibrer ».

## Quelle disquette utiliser

Une calibration complète écrit le motif de test jusqu'à 8 fois en test fin et 10 fois en test standard sur les mêmes pistes, sur les deux faces, 11 fois pour la mesure complète d'une disquette ; la première écriture est le conditionnement du lecteur, avant les passes de mesure. Ces écritures répétées sollicitent la couche magnétique et peuvent la fatiguer. Utilisez donc une **disquette sacrifiée**, vierge ou sans valeur pour vous : tout son contenu sera perdu. L'application ne reconnaît pas l'original : une calibration lancée sur lui l'écraserait. Elle vérifie seulement, à la première passe, que le motif de test se relit sans défaut (voir « Le contrôle de surface de la première passe »).

- Prenez une disquette double face, en bon état et du même type que la disquette à écrire : double densité (DD) pour une image double densité, haute densité (HD, avec son trou de densité) pour une image haute densité. Plus elle lui ressemble, plus la courbe est représentative.
- En haute densité, il faut aussi un lecteur haute densité, qui tourne à 300 tr/min : un lecteur 3,5 pouces HD convient.
- Évitez une disquette fatiguée. Elle demande davantage de précompensation, parfois plus de 300 ns : la courbe surestime alors le besoin d'une disquette en bon état.
- Évitez une disquette abîmée. Le contrôle de la première passe signale ses pertes de signal. Si les cylindres de test sont illisibles et que vous poursuivez, la calibration n'obtient aucune mesure et le profil reste inchangé.
- Retirez la protection en écriture. Sur une 3,5", la fenêtre de protection doit être fermée.

La calibration rapide fait exception. Le niveau et la forme qu'elle mesure dépendent du support : ils se mesurent donc sur la disquette qui recevra l'image, jamais sur une disquette sacrifiée. Seule sa référence, une calibration complète, se fait de préférence sur une disquette sacrifiée, de la marque de vos disquettes habituelles : la forme de cette référence sert ensuite de point de départ à toutes les disquettes.

## L'avertissement avant chaque calibration

Avant toute calibration complète, quel que soit le bouton qui l'a lancée, la fenêtre « Calibration precomp » s'ouvre avec un son d'avertissement. Rien n'est écrit tant qu'elle est ouverte.

![Fenêtre d'avertissement Calibration precomp pendant une restauration](images/calibration-avertissement.png)

*L'avertissement avant une calibration par tête en test fin, pendant une restauration, avec les lignes du préchauffage et du conditionnement du lecteur, et la case de la disquette sacrifiée (gw simulé). La ligne orange du compte à rebours n'apparaît qu'en écriture sans surveillance.*

La fenêtre résume l'opération (lecteur, type de test, image ou type de disquette, cylindres de test, durée estimée) et rappelle l'usure du support. La durée estimée comprend le préchauffage du lecteur (voir « Le préchauffage du lecteur ») et, en double densité, l'effacement des pistes et le conditionnement du lecteur (voir « Le conditionnement avant la première passe »). Une ligne ajoute ce que peut coûter le nouvel essai des cylindres non convergés : « Si des cylindres restent non convergés, un nouvel essai automatique ajoute au plus … min (une passe de vérification ciblée). ». Si la courbe en place couvre plus de 4 cylindres de plus ou de moins, la fenêtre le dit : « La courbe actuelle couvre … cylindres : elle sera remplacée par une courbe de … cylindres, appliquée à toutes les images de la famille … ». Avant une écriture, elle propose la case « J'ai inséré une disquette sacrifiée : me redemander la disquette à écrire après la calibration », qui parle de « la disquette de destination » pendant une restauration. En bas figurent les boutons « Lancer la calibration » et « Annuler » (touche Échap ou croix) ; en écriture sans surveillance seulement, une ligne orange au-dessus d'eux décompte 120 secondes. La touche Entrée ne lance rien : il faut cliquer sur le bouton.

- **Sans réponse**, la fenêtre attend, sans limite de temps. Seule exception : l'avertissement de la disquette à écrire, quand la case « Écriture sans surveillance » de l'onglet « Écriture » est cochée. La calibration démarre alors au bout de 120 secondes avec la disquette insérée, pour qu'une écriture lancée sans surveillance ne reste pas bloquée, et le journal note `Calibration : avertissement validé automatiquement après 120 s sans réponse.` Voir [Écriture sans surveillance](Écriture#écriture-sans-surveillance).
- **Cocher la case** de la disquette sacrifiée arrête ce compte à rebours, même si vous la décochez ensuite : la fenêtre attend alors votre clic.
- **Avec le bouton « Calibrer »**, ou depuis la carte « Calibrer le lecteur », la fenêtre n'a ni case ni compte à rebours, même avec « Écriture sans surveillance » cochée : insérez la disquette sacrifiée avant de cliquer.
- **« Annuler »** n'écrit rien. Depuis la Bibliothèque, l'image n'est pas écrite. Une restauration s'arrête à l'étape « Calibrer le lecteur si nécessaire », sans toucher la disquette de destination. Pour reprendre, relancez l'écriture ou la restauration.

La calibration rapide a sa propre fenêtre, sans case, avec le champ de la marque en écriture lente (voir « La calibration rapide »). La calibration croisée a aussi la sienne, sans compte à rebours, avec une case obligatoire qui nomme le lecteur qui écrit (voir « Calibration croisée pour un lecteur cible »). La calibration refaite sur une autre disquette a aussi la sienne, « Calibration sur une autre disquette », sans compte à rebours (voir « Refaire sur une autre disquette »). La calibration complète proposée après une calibration rapide a la sienne, « Calibration complète sur une disquette sacrifiée », sans compte à rebours et avec une case obligatoire (voir « Quand la forme ne peut pas être adaptée »). Après « Changer de disquette » dans la fenêtre « Contrôle de surface », la calibration reprend sans nouvel avertissement.

### Pas à pas : épargner la disquette à écrire (page « Écrire »)

Vous écrivez une image depuis la Bibliothèque, aucune calibration n'existe pour ce type d'image, et la disquette à écrire est dans le lecteur A.

1. Dès l'ouverture de la fenêtre « Calibration precomp », cochez « J'ai inséré une disquette sacrifiée : me redemander la disquette à écrire après la calibration ». En écriture sans surveillance, le compte à rebours s'arrête.
2. Remplacez la disquette à écrire par une disquette sacrifiée, jamais par l'original.
3. Cliquez sur « Lancer la calibration ».
4. À la fin, la fenêtre « Insérez la disquette à écrire » vous demande de retirer la disquette sacrifiée et d'insérer la disquette à écrire. Elle n'a pas de compte à rebours : elle attend votre clic, et rien n'est écrit d'ici là.
5. Échangez les disquettes, puis cliquez sur « Écrire l'image », ou sur « Mesurer le niveau et écrire » au « Test rapide » : l'écriture démarre avec le profil obtenu.

**Vérifiez la disquette avant de cliquer.** L'application ne sait pas quelle disquette est insérée : si vous n'avez pas échangé les disquettes, c'est la disquette sacrifiée qui reçoit l'image.

**« Annuler » à l'étape 4** n'écrit rien (`Écriture annulée : la disquette à écrire n'a pas été remise après la calibration.`), mais la calibration reste enregistrée. Insérez la disquette à écrire et relancez l'écriture de la même façon : elle démarre sans nouvelle calibration.

Si le résultat est douteux, la fenêtre de décision s'ouvre avant celle de l'étape 4, pendant que la disquette sacrifiée est encore dans le lecteur.

### Pendant une restauration

La case porte sur la disquette de destination. Si vous la cochez, la restauration revient à l'étape « Changer de disquette » une fois la calibration terminée. Après « Continuer », l'application relit le cylindre 0 de la disquette insérée et refuse d'écrire s'il s'agit de l'original. Elle écrit ensuite l'image sans recalibrer.

Cette attente n'a pas de compte à rebours : seule « Continuer » reprend la restauration. La vérification ne reconnaît que l'original : une disquette sacrifiée encore dans le lecteur recevrait l'image. Le détail est dans [Restaurer une disquette](Restaurer-une-disquette).

## Le préchauffage du lecteur

Avant la première passe d'une calibration complète, l'application préchauffe le lecteur : elle relit la disquette insérée, sans rien y écrire, pendant 5 minutes au plus. Le lecteur atteint ainsi sa température de fonctionnement, qui modifie nettement le besoin de précompensation.

- **Durée.** 5 minutes par défaut. Elle se règle dans l'onglet « Écriture », champ « Durée du préchauffage », de 0, qui supprime le préchauffage, à 30 minutes (voir [Régler la durée du préchauffage](Configuration-et-fichiers#régler-la-durée-du-préchauffage)).
- **Désactiver.** Décochez « Préchauffer le lecteur avant la calibration complète (…) », dans l'onglet « Écriture » ou dans la fenêtre de la carte « Calibrer le lecteur » : c'est le même réglage.
- **Lecteur qui vient de servir.** Si une commande de ce lecteur s'est terminée il y a moins de 5 minutes, le préchauffage est réduit de la durée de cette activité. Il est sauté s'il en reste moins d'une minute. Pendant une restauration, la lecture de l'original dans le même lecteur le chauffe déjà : le préchauffage est alors en général sauté. Une écriture lente qui suit la calibration n'est en général pas préchauffée de nouveau.
- **Progression.** La ligne de calibration affiche par exemple `Préchauffage avant la calibration : 14 %, reste environ 4 min 17 s (lecteur A, lecture …, sans écriture)`.
- **« Passer le préchauffage ».** Ce bouton apparaît dans la barre inférieure pendant le préchauffage. Il le termine après la lecture en cours, puis la calibration commence. « Arrêter » interrompt le préchauffage et la calibration.
- **Lectures sans aboutir.** Une lecture qui n'aboutit pas est sans effet sur la calibration. Après deux lectures de suite sans aboutir, par exemple sans Greaseweazle, sans lecteur ou sans disquette, le préchauffage s'arrête et la calibration commence : sa première commande signale le défaut s'il persiste.
- **Disquette protégée en écriture.** Elle n'est signalée qu'après le préchauffage, au premier effacement ou à la première écriture.

Le journal l'annonce, par exemple :

```
Préchauffage du lecteur A : 5 min 00 s de lecture sans écriture avant la calibration, pour stabiliser sa température.
…
Préchauffage du lecteur A terminé : … lecture(s) en ….
Calibration : passe de mesure 1/3, niveaux 0/30/100 ns répartis sur les cylindres (chaque cylindre reçoit chaque niveau une fois en 3 passes)
```

Après une activité récente, la première ligne devient `Préchauffage du lecteur A sauté : lecteur déjà en activité pendant … (dernière commande terminée il y a …).`, ou mentionne une durée réduite.

**Calibration rapide.** Lancée seule, elle n'est pas précédée d'un préchauffage : elle mesure le niveau dans l'état du lecteur à ce moment. Quand elle précède une écriture lente, le préchauffage a lieu avant la mesure du niveau, si la case « Préchauffer le lecteur avant l'écriture lente » de l'onglet « Écriture » est cochée. Le niveau et l'écriture se font alors dans le même état du lecteur. Le préchauffage de l'écriture lente elle-même est décrit dans [Écriture lente](Écriture-lente).

Cette case ne concerne pas la calibration complète, qui a la sienne : « Préchauffer le lecteur avant la calibration complète (…) », dans l'onglet « Écriture » comme dans la fenêtre de la carte « Calibrer le lecteur » (voir « Calibrer depuis l'Accueil »).

### Le conditionnement avant la première passe

Depuis le calcul 12.9, le préchauffage en lecture seule est suivi d'une écriture de conditionnement : effacement haute fréquence puis écriture du motif de test sur tous les cylindres de la passe, sans relecture. La première écriture longue qui suit une lecture seule s'écarte de quelques nanosecondes sur les premiers cylindres ; faite avant les passes de mesure, cette écriture absorbe l'écart. Elle ajoute environ 2 minutes à la calibration complète double densité, 3 dans la durée annoncée, et une écriture sur toutes les pistes de la disquette sacrifiée. Le journal l'indique : « Calibration : conditionnement du lecteur … avant la première passe de mesure ».

### Les niveaux des passes de mesure

Les trois passes de mesure écrivent le motif à trois niveaux de précompensation, répartis sur les cylindres : 0, 30 et 100 ns pour la famille « Standard 2 us ». Depuis la 12.10, la famille « Long track 1,89 us » écrit 0, 60 et 200 ns. Sur une piste longue, le besoin vaut 1,4 à 1,7 fois celui du standard : aux niveaux du standard, tous les cylindres restaient sous-compensés à 100 ns, aucun zéro n'était encadré par deux niveaux mesurés, le décalage commun de l'écriture de vérification ne pouvait pas être évalué (voir « Dérive du lecteur et cylindres non reproductibles ») et toute la courbe venait d'extrapolations et d'encadrements. Avec des niveaux proportionnés à la famille, les zéros sont encadrés et le décalage commun évaluable, comme en standard. La haute densité garde 0, 50 et 100 ns. Le journal nomme les niveaux écrits à chaque passe de mesure, et la passe d'encadrement les cylindres encore sous-compensés au plus haut de ces niveaux.

## Le contrôle de surface de la première passe

La première passe d'une calibration complète écrit le motif de test sans précompensation, puis le relit sur 3 tours. L'application profite de cette relecture pour contrôler la disquette de calibration et le lecteur, sans écriture supplémentaire. Elle cherche, face par face, sur chaque cylindre testé :

- des **trous de signal**, quand ils reviennent d'un tour à l'autre ;
- des **intervalles hors classe**, de durée anormale ;
- une **lecture différente d'un tour à l'autre** ;
- des **pistes illisibles**.

Elle vérifie aussi la **vitesse du lecteur**, d'après la durée d'un tour, et la **densité relue**, d'après le nombre de flux relus par tour. Ces contrôles valent pour toutes les familles. Les seuils exacts sont dans [Calibration : détails techniques](Calibration-détails-techniques#contrôle-de-surface-de-la-première-passe).

Le contrôle a lieu une fois par disquette, dans toute calibration complète : bouton « Calibrer », carte « Calibrer le lecteur », Bibliothèque, restauration ou calibration refaite sur une autre disquette. La calibration rapide fait le même contrôle sur la relecture de sa première passe, limité à ses cylindres mesurés (voir « Pendant une calibration rapide » ci-dessous).

### Le journal du contrôle

Le journal donne toujours une ligne de synthèse, face par face, puis, si la durée des tours est connue, la ligne de la vitesse et de la densité. Par exemple, en test standard (valeurs données à titre d'exemple) :

```
Contrôle de surface (passe 1, motif écrit sans précompensation) : face 0 : 9 cylindres, 0 défectueux, trous de signal dans 0 tour(s) sur 27, hors classe 0 par tour en médiane (seuil 20), écart du nombre de flux entre tours jusqu'à 0 (seuil 10) ; face 1 : … ; contrôle partiel en test standard, cylindres de test seulement.
Contrôle de vitesse et de densité (passe 1) : face 0 : tour de 199,97 ms en médiane (200 ms attendues), flux à 100,0 % du motif ; face 1 : tour de 199,98 ms en médiane (200 ms attendues), flux à 100,0 % du motif.
```

La suite dépend de l'ampleur du défaut :

| Résultat | Ligne de journal ajoutée | Suite |
|---|---|---|
| Aucun défaut | aucune | La calibration continue. |
| Quelques pistes défectueuses, sous les seuils d'une disquette douteuse | `Contrôle de surface : défaut ponctuel de la disquette de calibration (…) ; la calibration continue.` | La calibration continue. |
| Disquette douteuse, sans défaut grossier | `Contrôle de surface : disquette de calibration douteuse (…) ; la calibration continue, avec une réserve au bilan.` | La calibration continue. À la fin, la réserve « support : … » ouvre la fenêtre de décision, avec « Refaire sur une autre disquette » hors restauration. |
| Défaut grossier | `Contrôle de surface : disquette de calibration douteuse (…) : décision demandée.` | La fenêtre « Contrôle de surface » s'ouvre. |

Une face est **douteuse** quand ses pistes défectueuses sont au moins 2, et au moins 10 % des cylindres testés, quand 3 cylindres testés consécutifs sont défectueux, ou quand toute la face relit des intervalles hors classe. Le défaut est **grossier** quand au moins la moitié des cylindres testés d'une face sont défectueux, une face illisible comprise, ou quand la vitesse du lecteur ou la densité relue s'écarte de plus de 10 % sur au moins la moitié des pistes d'une face.

### La fenêtre « Contrôle de surface »

![Fenêtre Contrôle de surface](images/calibration-surface.png)

*La fenêtre « Contrôle de surface » après un défaut grossier à la première passe : trous de signal sur la face 1 aux cylindres 0 à 40, soit 5 des 9 cylindres du test standard. « Changer de disquette » reste inactif tant que la case « J'ai inséré une autre disquette » n'est pas cochée (gw simulé).*

La fenêtre s'ouvre avec un son d'avertissement. Elle liste les défauts trouvés, face par face, puis l'effet de chaque choix. Elle n'a pas de compte à rebours : la disquette insérée est peut-être celle à écrire. Rien n'est écrit tant qu'elle est ouverte, et la ligne de calibration affiche `Calibration en attente : décision sur le contrôle de surface (lecteur A).`

- **« Changer de disquette ».** Insérez une autre disquette sacrifiée et cochez « J'ai inséré une autre disquette » : le bouton devient actif. La même calibration reprend à la première passe, avec les mêmes réglages et sans nouvel avertissement. Le journal note `=== Calibration precomp reprise sur une autre disquette (disquette 2) : mêmes réglages, cylindres … ===`. Le préchauffage suit la règle d'activité du lecteur : il est en général sauté. La nouvelle disquette est contrôlée à son tour, et vous pouvez en changer autant de fois que nécessaire.
- **« Continuer ».** La calibration se poursuit sur cette disquette. Le bilan le rappelle : `Contrôle de surface de la première passe : disquette jugée douteuse (…), calibration poursuivie à votre demande : la courbe peut refléter ce support plutôt que le lecteur.` Ce choix n'ouvre pas à lui seul la fenêtre de décision ; si elle s'ouvre pour une autre raison, la réserve y figure.
- **« Arrêter »**, la croix ou la touche Échap. La calibration s'arrête, rien de plus n'est écrit, et la calibration précédente reste en place. Une écriture qui devait suivre est annulée, et une restauration s'arrête.

Les choix dépendent du contexte :

| Contexte | Boutons | Particularité |
|---|---|---|
| « Calibrer », carte « Calibrer le lecteur » | les trois | — |
| Bibliothèque, case de la disquette sacrifiée de l'avertissement non cochée | les trois | Une seconde case, « J'ai inséré une disquette sacrifiée : me redemander la disquette à écrire après la calibration », devient active avec la première. Cochée, la disquette à écrire vous est redemandée à la fin de la calibration. La fenêtre rappelle que la disquette insérée est celle à écrire et, si l'avertissement s'est validé seul, qu'il l'a été automatiquement. |
| Bibliothèque, case de la disquette sacrifiée cochée | les trois | La disquette à écrire vous sera redemandée à la fin de la calibration. |
| Restauration sur une disquette sacrifiée | les trois | La disquette de destination vous sera redemandée ensuite. |
| Restauration sur la disquette de destination | « Continuer », « Arrêter » | La destination, déjà contrôlée par la restauration, ne peut pas être changée ici. « Arrêter » arrête aussi la restauration : relancez-la avec une autre disquette de destination. |
| Calibration B (« Refaire sur une autre disquette ») | les trois | « Arrêter » arrête la calibration B, puis vous décidez de la courbe A. |

### Le lecteur ne tourne pas à la bonne vitesse

Quand seule la vitesse est en cause, la fenêtre commence par « Le lecteur ne tourne pas à la vitesse de ce type de disquette. ». Elle donne la durée mesurée du tour et la vitesse qu'elle en déduit, par exemple « tour de 166,7 ms en médiane au lieu de 200 ms (9 piste(s) sur 9) : lecteur à environ 360 tr/min, ce type de disquette en demande 300 ». C'est le cas d'un lecteur 5,25 pouces haute densité, qui tourne à 360 tr/min, pour un format à 300 tr/min. Changer de disquette n'y changerait rien : la fenêtre ne propose que « Continuer » et « Arrêter ». Le journal note `Contrôle de vitesse et de densité : … : décision demandée.`

### En haute densité

En haute densité, un défaut grossier vient le plus souvent d'une disquette double densité, sans trou de densité, d'un lecteur sans mode haute densité, ou d'un lecteur resté en double densité. La fenêtre l'explique dans un paragraphe de plus et renvoie à l'option « Densel » de l'onglet « Écriture », pour un lecteur qui suit la broche 2. Utilisez une disquette haute densité sacrifiée dans un lecteur haute densité (voir « Calibrer en haute densité »).

### Courbe commune mesurée sur une seule face

Avec une courbe commune, quand une face d'un cylindre ne peut pas être relue à une passe, la mesure de l'autre face sert seule. Le journal le signale à la fin de la ligne de la passe, par `, mesurés sans la face 1 : …`, puis au bilan : `Cylindres mesurés sans la face 1 à au moins une passe : …. En courbe commune, leur valeur vient de l'autre face seule : l'écart entre les têtes n'y est pas compensé. Refaire la calibration en écriture lente (une courbe par tête), ou sur une autre disquette.`

### Pendant une calibration rapide

La calibration rapide applique les mêmes règles à la relecture de sa première passe, sur ses seuls cylindres mesurés : 4 à 9 par tête. Le journal donne la ligne `Contrôle de surface de la disquette (calibration rapide, passe 1, cylindres mesurés seulement) : …`, puis la ligne de la vitesse et de la densité.

- **Avant une écriture lente mesurée au motif par la case « Mesurer la disquette avant l'écriture lente (…) »**, avec « rapide, au motif » dans la liste « Mesure : » ou quand la calibration rapide remplace la mesure sur l'image, un défaut grossier ouvre la fenêtre « Disquette à écrire défectueuse », avec « Écrire quand même » et « Arrêter », sans compte à rebours (voir [La mesure de la disquette avant l'écriture](Écriture-lente#la-mesure-de-la-disquette-avant-lécriture)). Un défaut de vitesse seul ouvre la même fenêtre, intitulée « Contrôle de surface ».
- **Dans les autres cas** (« Calibrer », carte « Calibrer le lecteur », « Test rapide : niveau et forme par disquette » avant une écriture), aucune fenêtre ne s'ouvre. Le journal note `Contrôle de surface : disquette douteuse (…) ; la calibration rapide continue, avec une réserve si la fenêtre de décision s'ouvre.`

Une disquette douteuse donne la même ligne, et quelques pistes défectueuses la ligne `Contrôle de surface : défaut ponctuel de la disquette (…) ; la calibration rapide continue.` Le défaut ne figure dans la fenêtre de décision que si elle s'ouvre pour une autre raison.

### Limites du contrôle

- Il repère les pertes de signal et les écarts de vitesse ou de densité. Une zone de la disquette qui enregistre autrement, sans perdre de signal, ne se voit qu'en comparant deux disquettes (voir « Refaire sur une autre disquette »).
- Ses seuils sont provisoires : ils viennent d'un seul lecteur et de défauts simulés.
- En test standard, seuls les cylindres de test sont contrôlés.
- Des intervalles hors classe répartis sur toute une face donnent une réserve, pas la fenêtre.
- En haute densité, une disquette double densité peu dégradée, dans un lecteur haute densité, passe inaperçue à la première passe si son décalage dépasse 150 ns.

## Calibrer depuis l'Accueil

La carte « Calibrer le lecteur » de l'Accueil calibre le lecteur pour un type de disquette choisi dans une liste, sans image : l'application génère le motif de test à la densité de ce type. Depuis la 12.12, le bouton « Calibrer le lecteur qui écrit… » de la page « Lecteurs » ouvre la même fenêtre. Elle montre aussi l'état des courbes, et affiche la courbe. Comme avec « Calibrer », une calibration complète se fait sur une disquette sacrifiée.

![Fenêtre de la carte Calibrer le lecteur](images/calibrer-le-lecteur.png)

*La fenêtre de la carte « Calibrer le lecteur », type `amiga.amigados` choisi : à droite, la courbe commune et les courbes par tête « Standard 2 us » du lecteur, en test fin ; « Test rapide » est grisé, avec la raison « Indisponible : référence antérieure à la calibration rapide (pente ou densité non enregistrée) », car ces courbes fictives n'enregistrent ni pente ni densité ; après une calibration complète faite par l'application, le mode rapide est proposé et reprend la forme de cette calibration. En bas, le bouton « Calibration croisée pour un lecteur cible… » (données de simulation).*

### Ce que montre la fenêtre

- **La liste des types.** Elle contient tous les formats de gw 1.23 et trois types d'image propres à l'application : « Amiga longues pistes (IPF, HFE) », « Flux : SCP, RAW, KF, A2R, CTR » et « Géométrie libre : IMD, TD0, D88, MSA, DSK CPC ». Ils sont classés par groupe, du groupe « Amiga double densité » au groupe « Autres formats ». Les types haute densité, calibrables ou non, sont dans les groupes « Amiga haute densité » et « Haute densité : PC et autres ». La colonne « Calibration (famille) » donne la famille de calibration, ou « non calibrable ». L'infobulle d'une ligne non calibrable en donne la raison.
- **Le détail du type**, à droite. Il donne la famille, la densité du motif et les notes éventuelles : débit, piste 0 en FM, simple face, nombre de cylindres. Pour un type haute densité, une note rappelle qu'il faut une disquette et un lecteur haute densité, et que les réglages sont provisoires. Suit l'état des courbes de la famille, commune, tête 0 et tête 1, avec leur date, leur lecteur, leur test, leur nombre de cylindres et leur calcul. Pour un type non calibrable, le détail affiche « Non calibrable : » suivi de la raison, et rien ne peut être lancé. Depuis la 12.10, la raison distingue le GCR Macintosh à zones de vitesse du GCR Commodore ou Apple II, rappelle que la précompensation de gw n'agit pas de la même façon en FM, et précise pour ces codages que l'image est écrite sans précompensation, sauf avec le profil « Manuel », dont le champ est transmis tel quel ; pour une disquette 5,25 pouces haute densité à 360 tr/min, elle rappelle qu'un lecteur 5,25 pouces haute densité est nécessaire. Pour une image FM, GCR ou à codage propre, les écritures « Rapide » et « Soignée » de la page « Écrire » écrivent sans calibration ni précompensation, avec la ligne « Image … en codage … : pas de calibration (elle ne mesure que le MFM), écriture sans précompensation. » au journal. Les raisons sont détaillées dans [Formats et limites](Formats-et-limites#formats-gw-et-calibration).
- **« Cylindres : ».** Le nombre de cylindres calibrés : celui du format, 35 au moins, réglable de 35 à 84. Un type `ibm.360`, pour un lecteur 5,25 pouces 40 pistes, en propose 40.
- **« Une courbe par tête (écriture lente et restauration) ».** Cochée par défaut, la case produit une courbe par tête, celle de l'écriture lente et de la restauration. Décochée, elle produit une courbe commune, celle de l'écriture rapide.
- **La case de préchauffage.** Avec le réglage par défaut, elle s'intitule « Préchauffer le lecteur avant la calibration complète (5 min au plus de lecture sans écriture) ». C'est le même réglage que la case de l'onglet « Écriture » : elle est cochée selon ce réglage si une durée de préchauffage est réglée, et grisée pour la calibration rapide. Décochez-la pour commencer tout de suite : le journal note `Préchauffage du lecteur A désactivé pour cette calibration.`
- **Trois tests**, nommés comme dans la liste « Calibration précomp : » de l'onglet « Écriture » : « Test standard (calibration complète, 1 cylindre sur 10) : environ … min », « Test fin (calibration complète, tous les cylindres) : environ … min ; référence du test rapide » et « Test rapide (niveau et forme de la disquette insérée) : … min ». Pour une courbe commune, le dernier devient « Test rapide (niveau de la disquette insérée) : environ … min » : la forme ne s'adapte qu'en écriture lente. Ces durées comptent, en double densité, l'effacement des pistes et le conditionnement du lecteur, mais pas le préchauffage. Pour un type haute densité, le test fin n'est pas la référence d'un test rapide : son libellé s'arrête à la durée. À l'ouverture, le test coché est celui de « Calibration précomp : » dans l'onglet « Écriture ».
- **Le test rapide.** Il n'est proposé que si une calibration complète de référence convient au type choisi (voir « La calibration rapide »). Sinon, il est grisé et la raison s'affiche, par exemple « Indisponible : aucune calibration par tête à jour pour la famille Standard 2 us. » ou « Indisponible : type de 40 cylindres, référence de 80. ». Pour un type haute densité, il est toujours grisé : « Indisponible : la haute densité n'a pas encore de calibration rapide : faites une calibration complète. »
- **L'avertissement de remplacement.** Pour une calibration complète, la fenêtre signale en orange une courbe de plus de 4 cylindres d'écart, qu'elle va remplacer : « La courbe actuelle couvre … cylindres : elle sera remplacée par une courbe de … cylindres, … ». Depuis la 12.10, l'état des courbes et la courbe remplacée sont ceux du lecteur qui écrit : les courbes des autres lecteurs ne sont ni montrées ni touchées (voir « Courbes par lecteur »).
- **« Calibration croisée pour un lecteur cible… ».** Depuis la 12.11, ce bouton ferme la fenêtre et ouvre la fenêtre de choix de la calibration croisée, avec le type, les cylindres et la case « Une courbe par tête » choisis ici (voir « Calibration croisée pour un lecteur cible »).
- **Les boutons.** « Afficher la courbe » ouvre la fenêtre « Courbe » de la famille, par tête ou commune selon la case « Une courbe par tête (écriture lente et restauration) » ; il est grisé tant qu'aucune courbe n'existe. « Calibrer » lance la calibration, et « Fermer » ferme la fenêtre. Le type choisi est retenu pour la prochaine ouverture. Au lancement d'une calibration, la fenêtre retient aussi la case de la courbe par tête, le nombre de cylindres, la case de préchauffage et le test, qui devient celui de « Calibration précomp : » dans l'onglet « Écriture ».

La fenêtre demande un écran d'au moins 1 024 pixels de large. Sur un écran bas, elle se ramène à la hauteur de la zone de travail, avec un défilement.

### Pas à pas : calibrer depuis l'Accueil

1. Vérifiez le lecteur qui écrit, « Écrit : … » dans la pastille du bandeau : la carte calibre ce lecteur.
2. Sur l'Accueil, cliquez sur la carte « Calibrer le lecteur ». Pendant une opération, elle refuse de s'ouvrir : « Opération en cours : ouvrez la calibration une fois l'opération terminée. »
3. Choisissez le type de disquette dans la liste, par exemple `amiga.amigados`.
4. Réglez « Cylindres : », la case « Une courbe par tête (écriture lente et restauration) » et le test.
5. Insérez une disquette sacrifiée pour une calibration complète, ou la disquette à écrire pour une calibration rapide.
6. Cliquez sur « Calibrer ». La fenêtre se ferme, et l'avertissement de la calibration s'ouvre, avec le type de disquette. Cliquez sur « Lancer la calibration ».
7. Suivez la progression sur la carte, ou dans la zone qui remplace le titre de l'Accueil : ce qui est en cours, par exemple « Calibration en cours : lecteur A, amiga.amigados, test standard, courbe commune », la barre de progression et son détail. « Arrêter », dans la barre inférieure, interrompt la calibration.
8. À la fin, la fenêtre « Courbe » s'ouvre, après la fenêtre de décision si le résultat est douteux. La carte affiche le bilan jusqu'à la prochaine ouverture de sa fenêtre ; un bilan trop long pour ses deux lignes se termine par des points de suspension, et le survol affiche le texte complet. La zone de l'Accueil le garde aussi, par exemple « Calibration terminée : courbe convergée » ou « Calibration terminée avec réserves : voir le journal », avec les liens « Afficher la courbe » et « Fermer ». Elle s'efface à l'ouverture d'une carte ou au démarrage d'une nouvelle opération.

La courbe est enregistrée comme après « Calibrer » : le profil « Auto (selon image) » l'applique à toute image de sa famille écrite par ce lecteur. Après une calibration complète, le choix de « Profil précomp. : » dans l'onglet « Écriture » n'est pas modifié. Une calibration rapide place le profil de la disquette dans les champs `--precomp` de l'onglet « Écriture » seulement si l'image de cet onglet est de la même famille, et sans lecteur cible qui a un effet sur son écriture (le journal le dit alors). Sinon, son niveau reste affiché dans la fenêtre « Courbe ».

## Pas à pas : calibrer manuellement

Calibrez vous-même avant une série d'écritures, après un changement de lecteur ou pour remplacer une courbe douteuse. Cette méthode passe par l'onglet « Écriture » et une image ; la carte « Calibrer le lecteur » fait la même chose sans image (voir « Calibrer depuis l'Accueil »). Il vous faut une disquette sacrifiée double face, DD ou HD selon l'image, et une image du type que vous allez écrire, par exemple un ADF d'Amiga.

1. Ouvrez l'onglet « Écriture ».
2. Dans « Image : », choisissez avec le bouton « ... » une image du type à écrire. Son contenu n'est pas écrit : elle fixe seulement la famille, la densité et le nombre de cylindres. Pour une image IMG ou ST, le format choisi dans « Format : » fixe le nombre de cylindres, 35 au moins : 40 pour `ibm.360`. Sans format, la calibration en prend 80. Une image haute densité calibrable, un ADF HD ou une image IMG avec `ibm.1440` par exemple, est calibrée dans la famille « Haute densité 1 us ». Un format non calibrable, FM par exemple, est refusé (voir [Formats et limites](Formats-et-limites#formats-gw-et-calibration)).
3. Réglez la case « Écriture lente » :
   - décochée, la calibration produit une courbe commune aux deux têtes, celle de l'écriture « Rapide », et de « ÉCRIRE LA DISQUETTE » tant que la case reste décochée ;
   - cochée, elle produit une courbe par tête, celle d'« Écriture lente » et de la restauration.
4. Dans « Calibration précomp : », choisissez « Test standard : 1 cylindre sur 10 » (quelques minutes) ou « Test fin : tous les cylindres » (environ 25 minutes pour 80 cylindres en double densité, plus précis). Le préchauffage ajoute jusqu'à 5 minutes. Le troisième choix, « Test rapide : niveau et forme par disquette », ne fait pas de calibration complète.
5. Vérifiez le lecteur qui écrit, « Écrit : … » dans la pastille du bandeau, et insérez-y la disquette sacrifiée. Faites-le maintenant : la calibration écrit sur la disquette insérée. Son avertissement attend votre clic, sans compte à rebours.
6. Cliquez sur « Calibrer », puis sur « Lancer la calibration ».
7. Suivez la progression sous la ligne de calibration : d'abord le préchauffage, puis les passes, par exemple `Calibration : 0 %, reste environ … (passe 1/5, 0 ns, écriture)`.
8. À la fin, la ligne indique `Calibration terminée en …` et la fenêtre « Courbe » s'ouvre. Vérifiez la courbe avec les trois critères de « Lire la fenêtre « Courbe » en trois critères ». Si le résultat est douteux, la fenêtre de décision s'ouvre d'abord : la fenêtre « Courbe » ne suit que si vous conservez la courbe (voir « Résultat douteux : la fenêtre de décision »).

La courbe et son profil sont enregistrés pour ce lecteur, et le profil « Auto (selon image) » les applique à ses écritures suivantes. Pour interrompre la calibration, cliquez sur « Arrêter » dans la barre inférieure : le profil n'est pas modifié.

Le journal résume l'opération. Par exemple, pour un ADF en test standard (valeurs mesurées remplacées par « … ») :

```
=== Calibration precomp : lecteur A, image Workbench 1.3.adf (Standard 2 us, test standard, un cylindre sur 10) ===
Cylindres de test : 0,10,20,30,40,50,60,70,79 (80 cylindres d'après l'image)
…
Préchauffage du lecteur A : 5 min 00 s de lecture sans écriture avant la calibration, pour stabiliser sa température.
…
Calibration : passe de mesure 1/3, niveaux 0/30/100 ns répartis sur les cylindres (chaque cylindre reçoit chaque niveau une fois en 3 passes)
…
Calibration terminée : profil Standard 2 us = 0=…
  Précomp cylindres 0-9 : … ns
…
Courbe obtenue avec le calcul de calibration v12.10.
Profil enregistré dans la configuration et appliqué par le mode Auto à toute image Standard 2 us.
```

L'avant-dernière ligne donne le calcul enregistré avec la courbe (voir « Calibrations d'un autre calcul »). La dernière confirme l'enregistrement du profil ; pendant une restauration, elle annonce à la place un enregistrement à la fin de la restauration. La lecture ligne par ligne du journal complet est dans [Calibration : détails techniques](Calibration-détails-techniques#lire-le-journal-dune-calibration-complète).

## Calibrer en haute densité

Les disquettes haute densité MFM, à 1 µs par cellule et à 300 tr/min, se calibrent dans leur propre famille, « Haute densité 1 us ». Cette calibration est nouvelle : ses réglages sont provisoires, faute de mesures sur un lecteur réel, et seront ajustés d'après les premières.

### Ce qui se calibre

Quinze formats de gw 1.23 : `amiga.amigados_hd`, `ibm.1440`, `ibm.1680`, `ibm.dmf`, `acorn.adfs.1600`, `akai.1600`, `ensoniq.1600`, `gem.1600`, `commodore.cmd.fd2000.hd`, `mm1.os9.80dshd_32`, `mm1.os9.80dshd_33`, `mm1.os9.80dshd_36`, `mm1.os9.80dshd_37`, `pc98.2hs` et `raw.500`. Une image entre dans cette famille si elle a l'un de ces formats, choisi ou déduit de son extension, si c'est un ADF haute densité, ou si c'est un IPF ou un HFE dont la cellule mesure de 900 à 1 100 ns.

Les autres disquettes haute densité restent non calibrables. La fenêtre de la carte « Calibrer le lecteur » en donne la raison :

| Disquettes | Raison affichée |
|---|---|
| 5,25 pouces haute densité à 360 tr/min : `ibm.1200`, `pc98.2hd`, `pc98.n88basic.hd`, `luxor.1000.data`, `luxor.1000.program`, `luxor.1000.abcnet` | « disquette 5,25 pouces haute densité à 360 tr/min : calibration pas encore validée sur un lecteur réel (lecteur 5,25 pouces haute densité nécessaire) » |
| Très haute densité : `ibm.2880`, `commodore.cmd.fd4000.ed` | « très haute densité (ED) : cellule de 500 ns, trop courte pour l'analyse de la calibration (900 à 1 100 ns en haute densité) » |
| Codage propre : `hp.mmfm.9885`, `hp.mmfm.9895` | « codage propre au système (M2FM, Data General) : la calibration ne mesure que le codage MFM ; l'image est écrite sans précompensation » |

Toutes les règles sont dans [Formats et limites](Formats-et-limites#formats-gw-et-calibration).

### Lancer la calibration

- Utilisez une disquette haute densité sacrifiée, avec son trou de densité, dans un lecteur haute densité à 300 tr/min, par exemple un lecteur 3,5 pouces HD. Sinon, la première passe le signale souvent, mais pas toujours (voir « Le contrôle de surface de la première passe »).
- Lancez-la comme en double densité : depuis la carte « Calibrer le lecteur », avec le type de disquette, ou avec le bouton « Calibrer » de l'onglet « Écriture » et une image haute densité. Test standard ou test fin, courbe commune ou une courbe par tête : les choix sont les mêmes, sauf la calibration rapide. L'avertissement nomme la famille « Haute densité 1 us ».
- Les courbes haute densité s'ajoutent aux courbes double densité, sans les modifier.

### Ce qui change dans la mesure

Une cellule haute densité est deux fois plus courte. Les grandeurs exprimées en nanosecondes de précompensation sont donc divisées par deux :

| | Double densité | Haute densité |
|---|---|---|
| Motif de test | 100 000 cellules par piste, 101 344 pour un ADF | 200 000 cellules par piste, 202 688 pour un ADF haute densité |
| Passes de mesure | 0, 30 et 100 ns en standard, 0, 60 et 200 ns en long track, répartis par cylindre, après une écriture de conditionnement | 0, 50 et 100 ns, uniformes, sans conditionnement |
| Plafond des passes de mesure | 300 ns | 150 ns |
| Borne de précompensation | 400 ns par défaut (470 ns en long track), réglable de 300 à 470 ns | la moitié de la borne réglée : 200 ns par défaut, de 150 à 235 ns |
| Anneau rouge de la fenêtre « Courbe » | écart de plus de 15 ns et de trois incertitudes | écart de plus de 7,5 ns et de trois incertitudes |
| Vérifications contradictoires (fenêtre de décision) | écart de plus de 12 ns | écart de plus de 6 ns |

La tolérance de la vérification, 4 ns de décalage, et le seuil de la dérive du lecteur, 8 ns, ne changent pas. Les autres seuils sont dans [Calibration : détails techniques](Calibration-détails-techniques#calibration-haute-densité).

Le journal d'une calibration depuis la carte, en test standard (valeurs mesurées remplacées par « … ») :

```
=== Calibration precomp : lecteur A, type amiga.amigados_hd (Haute densité 1 us, test standard, un cylindre sur 10) ===
Cylindres de test : 0,10,20,30,40,50,60,70,79 (80 cylindres choisis dans l'Accueil)
Motif de test : HFE de données pseudo-aléatoires généré, 80 cylindres, 202688 cellules par piste (ADF haute densité, horloge AmigaDOS de gw), soit 986.7 ns par cellule à 300 tr/min, d'après le type de disquette choisi.
…
Calibration : passe de mesure 1/3, precomp 0 ns
…
Calibration : passe de mesure 2/3, precomp 50 ns
…
Courbe obtenue avec le calcul de calibration v12.7.
```

À la première passe, les cylindres dont le décalage dépasse 0,2 cellule, soit environ 200 ns, sont signalés : `Haute densité : décalage de plus de … ns à la première passe (précompensation nulle) aux cylindres … : la mesure y sort de sa plage de validité (0,2 cellule) et sous-estime le besoin, qui dépasse probablement la borne de … ns.` La calibration continue.

### Écrire une image haute densité

- **Jamais de calibration automatique.** « Rapide » et « Soignée » ne calibrent jamais une image haute densité, même sans courbe. Calibrez d'abord depuis la carte « Calibrer le lecteur », ou avec « Calibrer ».
- **Avec une courbe**, le profil « Auto (selon image) » l'applique : la courbe commune, ou les courbes par tête en écriture lente si elles sont à jour. Le journal le dit : `Image haute densité (…) : calibration … de la famille Haute densité 1 us du … appliquée par le mode Auto ; jamais de calibration automatique en haute densité.`
- **Sans courbe**, l'image reçoit le profil d'origine haute densité, `0=70:40=100:65=140`. Le texte gris de l'onglet « Écriture » affiche « Auto : image haute densité (…) -> profil d'origine Haute densité 1 us (0=70:40=100:65=140), non calibré : calibrez le lecteur en haute densité (carte « Calibrer le lecteur » de l'Accueil) ».
- **Courbe absente ou pas à jour.** Le journal l'annonce avant d'écrire : `Image haute densité (…) : pas de calibration … à jour pour la famille Haute densité 1 us (…) : écriture avec le profil …, sans calibration automatique (jamais en haute densité). …` La parenthèse donne la raison : « aucune courbe », « courbes par tête antérieures à la courbe commune », « courbe plus courte que l'image de … cylindres » ou, en écriture lente, « aucune courbe par tête : courbe commune du … pour les deux têtes ».
- **Pas de calibration rapide.** Avec « Test rapide : niveau et forme par disquette », une image haute densité est écrite avec sa courbe, sans mesure du niveau. En test rapide, « Calibrer » répond « Calibration rapide non applicable à cette image : la haute densité n'a pas encore de calibration rapide : faites une calibration complète. »
- **Pas de contrôle de toutes les pistes.** Il reste impossible en haute densité : seule la vérification de gw juge l'écriture (voir [Contrôle après écriture](Contrôle-après-écriture)).
- **Restauration.** L'étape « Calibrer le lecteur si nécessaire » reste non applicable, mais la copie reçoit la courbe haute densité si elle existe.

### Version du calcul et limites

La haute densité a sa propre version du calcul de calibration, la 12.7. La double densité, long track compris, est au calcul 12.10. Un futur réglage de la haute densité ne touchera donc pas vos courbes double densité. De même, le passage de la double densité au calcul 12.10 n'a pas touché vos courbes haute densité (voir « Calibrations d'un autre calcul »).

- Les réglages sont provisoires : passes, plafond, borne et seuils gardent les rapports de la double densité, sans mesure haute densité réelle.
- L'effacement haute fréquence n'a pas été essayé en haute densité : chaque passe pré-efface ses pistes, comme l'écriture de l'image.
- La haute densité à 360 tr/min n'est pas calibrable : elle n'a pas encore été validée sur un lecteur réel.
- Choisissez le format qui correspond à l'image. Un format haute densité choisi pour une image double densité, `amiga.amigados_hd` pour un ADF de 880 Ko par exemple, ne donne pas une calibration haute densité valable : le motif de test reste à la densité de l'image.

## Afficher la courbe de calibration

La courbe de la dernière calibration s'affiche de deux façons :

- **page « Accueil », carte « Calibrer le lecteur », bouton « Afficher la courbe »** : la courbe de la famille du type choisi dans la liste. Avec « Une courbe par tête (écriture lente et restauration) » cochée, il montre les deux courbes par tête si elles sont à jour, sinon la courbe commune. Il est grisé pour un type non calibrable et tant qu'aucune courbe n'existe pour cette famille ;
- **onglet « Écriture », bouton « Courbe »**, à droite de « Profil précomp. : » : la courbe que l'écriture applique, de la famille de l'image choisie dans « Image : » en profil « Auto », de celle du profil avec « Standard 2 us » ou « Long track 1,89 us ». Avec « Écriture lente » cochée, il montre les courbes par tête si elles sont à jour. En profil « Manuel », il montre la courbe calibrée du lecteur pour la famille de l'image, le champ --precomp étant transmis tel quel ; pour une image FM, GCR, à codage propre ou haute densité non calibrable, c'est une courbe MFM du lecteur, sans objet pour cette image. Il est grisé quand l'écriture n'applique aucune courbe calibrée (case « Précompensation (--precomp) : », « Précomp. tête 0 (--precomp) : » en écriture lente, décochée ; flux écrit tel quel, sans format : SCP, RAW… ; image FM, GCR ou à codage propre, hors profil « Manuel » ; image haute densité non calibrable en profil « Auto », écrite avec le profil d'origine), et tant qu'aucune courbe n'existe pour cette famille ; un flux écrit avec un format MFM montre la courbe de sa famille, comme les autres images.

La fenêtre « Courbe » s'ouvre aussi d'elle-même à la fin d'une calibration lancée par « Calibrer » ou depuis la carte « Calibrer le lecteur ». Après une calibration automatique, depuis la Bibliothèque ou pendant une restauration, l'écriture enchaîne et la fenêtre ne s'ouvre pas : utilisez l'un des deux accès ci-dessus.

### Lire la fenêtre « Courbe » en trois critères

![Fenêtre Courbe, une courbe par tête et la tendance lissée, données de simulation](images/courbe-par-tete.png)

*La fenêtre « Courbe » après une calibration complète par tête en test fin : deux courbes linéaires, tête 0 en bleu (de 112 à 182 ns) et tête 1 en orange (de 124 à 202 ns), les mesures encadrées avec leur barre d'incertitude, case « Tendance lissée » cochée ; dessous, le profil `--precomp` de la tête 0 (données de simulation). Après une calibration rapide, la fenêtre ajoute les courbes décalées au niveau de la dernière disquette, en tirets, et les mesures du niveau, en losanges (voir « Ce que montre la fenêtre « Courbe » » dans « La calibration rapide »).*

Le titre rappelle la famille, le lecteur, la date et le calcul de calibration, par exemple « Standard 2 us : lecteur A, 28/10/2026 21:41, une courbe par tête, calcul v12.10 ». Pour une courbe commune, il donne aussi le type de courbe et ses valeurs au premier et au dernier cylindre. Le graphique montre la précompensation en ns pour chaque cylindre : chaque point est une mesure avec sa barre d'incertitude, et la ligne la valeur retenue.

Une calibration est bonne si les trois critères sont remplis :

1. **Le titre ne contient pas « NON CONVERGÉE » en rouge.** Sinon, après la dernière vérification, la courbe restait à l'écart de la mesure : sur plusieurs cylindres voisins, ou très nettement sur un ou deux, ou un cylindre n'a pas pu être relu. Une correction restée sans effet, ou plus faible que prévu, laisse elle aussi la courbe à l'écart. Refaites un test fin, ou essayez une autre disquette. Quatre choses ne comptent pas :
   - de petits [écarts locaux](Glossaire#écart-local), de l'ordre du bruit de mesure de la disquette, que le journal liste sous `Écarts locaux non retenus : …` ;
   - une légère dérive du lecteur entre les deux vérifications : l'application la mesure et la retire avant de juger ;
   - les cylindres dont la mesure ne se reproduit pas d'une vérification à l'autre, listés à part ;
   - une zone non reproductible, où les deux vérifications se contredisent : le tableau sous le graphique la marque « zone non reproductible ».

   Les trois derniers cas sont expliqués dans « Dérive du lecteur et cylindres non reproductibles ». En test standard, les cylindres vérifiés sont en général trop espacés pour estimer le bruit : tout écart hors tolérance compte alors. Vérifiez aussi que le lecteur et la date du titre sont bien ceux de votre lecteur actuel.
2. **Aucun point n'est entouré d'un anneau rouge.** Un anneau rouge signale une mesure éloignée de la courbe de plus de 15 ns, 7,5 ns en haute densité, et de trois incertitudes : à cet endroit, la courbe ne suit pas le besoin mesuré. Un test fin mesure chaque cylindre et permet de trancher.
3. **Les points sont surtout pleins, et la courbe reste hors de la zone hachurée.** Un point plein est une valeur encadrée par deux mesures, donc fiable. Un rond creux est une valeur extrapolée, un carré une valeur plafonnée à 0 ns ou à la borne de la courbe : 400 ns par défaut, 200 ns en haute densité, 300 ns pour une courbe conservée d'un calcul antérieur (voir « La borne de précompensation »). Dans la zone hachurée, au-dessus de la plus forte précompensation essayée, la courbe n'est qu'extrapolée.

Une croix marque un point isolé, écarté volontairement de la courbe, et un trait vertical en pointillés un changement de sens du besoin (section suivante). Sous le graphique, un tableau copiable donne le profil `--precomp`, la valeur de chaque cylindre et le détail de chaque mesure. Les symboles sont détaillés dans [Calibration : détails techniques](Calibration-détails-techniques#symboles-de-la-fenêtre-courbe).

### La tendance lissée

Depuis la 12.10, la case « Tendance lissée », en bas à gauche de la fenêtre, est cochée par défaut. Elle dessine par-dessus la courbe retenue et ses mesures une tendance lissée sur ±4 cylindres, en pointillés d'une teinte plus sombre que la courbe, nommée « tendance lissée (affichage seul) » dans la légende. Avec une courbe par tête, cette mention a sa propre ligne de légende, sous celles des deux têtes. Les marches franches, d'au moins 6 ns en double densité et 3 ns en haute densité, et les changements de sens du besoin sont gardés : la tendance n'y est pas lissée. Elle n'apparaît que pour une courbe mesurée sur au moins 20 cylindres, test fin ou test standard complété de mesures complémentaires ; une courbe de test standard ordinaire s'affiche comme avant, case cochée ou non.

C'est un affichage seul : l'écriture utilise toujours la courbe retenue, et ni les courbes enregistrées ni le calcul de calibration ne changent. Sous le graphique, le tableau ajoute une ligne : `Tendance lissée (affichage seul, sans effet sur l'écriture) : écart à la courbe retenue de … à … ns, … ns en moyenne quadratique ; marches gardées : c…/c….` Un écart faible sur toute la courbe dit qu'elle est déjà régulière ; un cylindre où la courbe retenue s'écarte nettement de la tendance est un relief que la calibration a suivi, dent locale (voir « Quand le besoin redescend ») ou défaut de la disquette : comparez-le aux mesures et à leurs incertitudes. Décochez la case pour retrouver l'affichage de la 12.9 ; le choix est mémorisé dans la configuration. La fenêtre de comparaison de deux calibrations ne montre pas de tendance.

## Quand le besoin redescend

Sur certains lecteurs, le besoin de précompensation monte jusqu'à un cylindre, puis redescend. Un cas réel, observé sur un lecteur d'Amiga, donne 212 ns au cylindre 40, puis 154 ns au cylindre 50. La courbe est alors « monotone par segments » : elle monte jusqu'au pic, redescend jusqu'au creux, puis remonte si les mesures le demandent.

Beaucoup de lecteurs 3,5 pouces demandent nettement moins de précompensation à partir des cylindres 43 et 44, dans la zone intérieure du disque : c'est une signature physique du lecteur, pas un défaut. Depuis la 12.11, quand la calibration signale un changement de sens du besoin à cet endroit, le journal ajoute : « Cette chute du besoin vers les cylindres 43 et 44 est une signature connue de nombreux lecteurs 3,5 pouces (zone intérieure du disque) : la courbe est correcte, rien à refaire. »

En test standard, une chute nette entre deux cylindres testés déclenche deux passes de mesures complémentaires sur les cylindres situés entre les deux (`Calibration : anomalie de la courbe (…) : mesures complémentaires des cylindres …`). Le bilan signale ensuite la forme retenue, par exemple `Le besoin redescend à partir de c… : courbe monotone par segments. …`, ou `Changement de sens du besoin entre c… et c… : …` si le besoin remonte ensuite.

![Fenêtre Courbe d'une courbe monotone par segments](images/courbe-segments.png)

*Une courbe monotone par segments : le besoin redescend du cylindre 40 au cylindre 48, puis remonte ; deux traits verticaux en pointillés marquent ces changements de sens.*

Un seul cylindre écarté de voisins qui s'accordent entre eux est traité autrement : c'est un point isolé, probablement un défaut ponctuel de la disquette de calibration. Il est marqué d'une croix, et la courbe ne le suit pas (`Point(s) isolé(s) écarté(s) de la courbe : …`). Si plusieurs calibrations sur la même disquette en signalent, changez de disquette sacrifiée.

**Que faire ?** Rien, si la calibration a convergé : la courbe suit votre lecteur. Pour savoir si la forme vient du lecteur ou de la disquette, refaites une calibration sur une autre disquette sacrifiée. Si la même forme revient, elle vient du lecteur (voir « Lecteur ou support : comparer deux calibrations »).

Depuis le calcul 12.9, une baisse locale du besoin d'au moins 5 ns entre deux cylindres voisins, vue par les trois passes de mesure et confirmée par la vérification, est suivie par la courbe au lieu d'être lissée en palier : le journal l'appelle « dent locale du besoin », et la calibration n'est plus déclarée non convergée pour cette seule raison. Si elle revient sur une autre disquette, c'est une signature du lecteur.

## Besoin au-delà de 300 ns

Les passes de mesure écrivent au plus 300 ns de précompensation. Sur certains lecteurs, ou avec une disquette fatiguée, des cylindres restent sous-compensés à cette valeur, en général les derniers. La courbe peut alors monter jusqu'à la borne de précompensation, 400 ns par défaut, 470 ns en long track : c'est le [plafond](Glossaire#plafond-de-précompensation) de la calibration (voir « La borne de précompensation » ci-dessous).

- L'application déduit la valeur de chacun de ces cylindres de ses propres mesures, en prolongeant la variation du décalage.
- Si cette déduction est incertaine, elle la combine avec la tendance de la courbe sur les cylindres qui précèdent.
- La vérification écrit ensuite ces valeurs sur la disquette et les mesure, comme les autres. Elles comptent pour la convergence.

Le calcul est détaillé dans [Calibration : détails techniques](Calibration-détails-techniques#besoin-au-delà-de-300-ns). En haute densité, les mêmes règles valent au-delà de 150 ns, le plafond de ses passes de mesure, jusqu'à sa borne, 200 ns par défaut : le journal parle alors de « Besoin au-delà de 150 ns ».

Le journal liste ces cylindres : `Besoin au-delà de 300 ns, plafond des passes de mesure, aux cylindres … : courbe jusqu'à … ns, déduite par extrapolation des mesures, puis contrôlée par la vérification. …` Quand la tendance a servi, il précise « déduite par extrapolation des mesures et par la tendance de la courbe ». Ce message n'ouvre pas la fenêtre de décision. La calibration rapide applique la borne actuelle : la courbe décalée peut, elle aussi, l'atteindre.

Au-delà de la borne, la courbe reste plafonnée et ces cylindres restent sous-compensés. Le journal note `Plafond de … ns atteint aux cylindres … : …`, avec la valeur de la borne, et la fenêtre de décision s'ouvre (voir « Résultat douteux : la fenêtre de décision »).

**Que faire ?** Un besoin au-delà de 300 ns est inhabituel. Il vient du lecteur, ou d'une disquette sacrifiée fatiguée qui surestime le besoin de la disquette à écrire. Pour trancher, calibrez sur une autre disquette sacrifiée en bon état. Si le besoin dépasse encore 300 ns, il vient du lecteur, et la courbe le suit. S'il redescend, la première disquette était fatiguée : gardez la nouvelle courbe. Le journal vous alerte aussi quand ce besoin apparaît alors que la calibration précédente du même lecteur ne l'avait pas (voir « Lecteur ou support : comparer deux calibrations »).

### La borne de précompensation

La borne est la plus forte valeur que la calibration du lecteur retient pour un cylindre. Depuis la 12.11, elle se choisit dans les options avancées de l'onglet « Écriture », liste « Borne de précompensation : » :

- **« Automatique (400 ns ; 470 ns en long track) »**, le choix par défaut : 400 ns pour une image standard, 470 ns pour une image long track, le quart de sa cellule de 1,89 µs. Jusqu'à la 12.10, le long track était aussi borné à 400 ns : recalibrez-le pour profiter de la nouvelle borne.
- **Une valeur de 300 à 470 ns**, par pas de 10 ns, qui vaut alors pour le standard comme pour le long track : « 400 ns » choisi vaut donc 400 ns partout. Une autre valeur de la plage se règle encore dans le fichier de configuration, et la liste l'affiche telle quelle (voir [Configuration et fichiers](Configuration-et-fichiers#régler-la-borne-de-précompensation)).

L'infobulle de la liste explique la règle du quart de cellule et dit à partir de quelle valeur le contrôle de toutes les pistes est imposé après l'écriture. Comme les autres options avancées, une borne choisie est comptée par le lien « Options avancées… » et nommée dans la ligne « Ce qui va se passer », et « Réinitialiser » la remet sur « Automatique ». Un choix fait pendant une opération n'est pas pris : la liste revient sur le réglage en place, et le journal le dit.

- **Quand la relever.** Seulement si une disquette sacrifiée en bon état atteint elle aussi le plafond : le besoin vient alors du lecteur. Relevez la borne, puis recalibrez : la courbe pourra suivre ce besoin jusqu'à la nouvelle borne.
- **Courbes existantes.** Changer la borne ne modifie pas les courbes déjà enregistrées : la nouvelle borne vaut pour les calibrations suivantes, complètes ou rapides.
- **À l'écriture.** La borne en place plafonne aussi la courbe multipliée par le facteur de précompensation et la mesure sur l'image, et le journal l'écrit (« bornée à 0..N ns ») : en réglage automatique, 400 ns en standard et 470 ns en long track ; sinon la valeur choisie. Une valeur déjà au-dessus n'est jamais augmentée.
- **Haute densité.** Sa borne est la moitié de la borne réglée : 200 ns par défaut, de 150 à 235 ns. Elle n'a pas de réglage propre.
- **Calibration rapide sous une borne abaissée.** Les valeurs d'une référence qui dépassent la nouvelle borne y sont ramenées, avec la ligne `Référence calculée avec une borne de … ns, au-delà de la borne actuelle (…) aux cylindres … : valeurs ramenées à … ns.` Ce n'est pas le signe d'une disquette fatiguée. Ces valeurs ne déclenchent jamais le plafond par disquette ; quand les autres cylindres le déclenchent, elles le suivent.
- **Pour une seule disquette.** Quand le besoin d'une disquette dépasse 400 ns, ou la borne si elle est plus haute, sa courbe peut monter jusqu'au quart de la cellule de la piste écrite, 500 ns au plus : 500 ns pour une cellule de 2 µs, 493 ns pour un ADF AmigaDOS, 472 à 474 ns en long track. Ce plafond vaut pour la courbe adaptée d'une calibration rapide, la courbe mémorisée d'une marque et la mesure complète de la disquette. Le contrôle après écriture reste imposé, et le journal conseille d'essayer la disquette sur la machine à laquelle elle est destinée : aucune mesure n'a encore demandé plus de 470 ns, et cette règle repose sur une simulation du décodage. Une borne abaissée sous 400 ns reste le plafond des disquettes. Une calibration rapide lancée depuis la carte « Calibrer le lecteur », sans image, garde le plafond de 470 ns.

La raison de cette plage et les règles de la borne sont dans [Calibration : détails techniques](Calibration-détails-techniques#borne-de-précompensation).

## Dérive du lecteur et cylindres non reproductibles

Dans une calibration complète, quand la première vérification corrige la courbe, une seconde vérification réécrit et relit les cylindres corrigés. Entre ces deux passes, le lecteur peut dériver légèrement, par exemple sous l'effet de la température ou du contact de la tête : toute la disquette se relit alors avec un décalage un peu différent. Sans précaution, cette dérive ferait juger non convergés des cylindres pourtant bien corrigés.

Pour la mesurer, la seconde vérification réécrit aussi, à leur valeur inchangée, jusqu'à 10 cylindres non modifiés par courbe : les [témoins de dérive](Glossaire#témoin-de-dérive). Leur valeur écrite n'ayant pas changé, l'écart de leur mesure d'une passe à l'autre donne la dérive du lecteur. L'application retire cette dérive avant de juger les cylindres corrigés, et juge les témoins sur leur première mesure. Elle répartit les témoins sur la disquette sans qu'une piste reçoive plus d'écritures que la piste la plus sollicitée de la calibration, sauf s'il en manque. Ne les confondez pas avec le [témoin du plafond](Glossaire#témoin-du-plafond) de la calibration rapide.

**Le décalage propre à chaque écriture.** Depuis le calcul 12.9, la calibration tient aussi compte d'un autre effet : chaque commande d'écriture décale de quelques nanosecondes tous les cylindres qu'elle écrit. À chaque vérification complète, ce décalage commun est mesuré par tête et écrit au journal, « Vérification 1 : décalage commun de l'écriture … ». Quand il est net, ne dépasse pas 8 ns et vaut sur toute la piste, il est retiré des résidus avant le jugement : la courbe n'est pas déplacée, et le journal garde les résidus bruts. Sans ce retrait, un décalage de 4 ns faisait passer des dizaines de cylindres pour hors tolérance et les faisait réajuster à tort. Il n'est estimé que sur les cylindres écrits au plus au niveau maximal des passes de mesure, 100 ns en standard et 200 ns en long track ; au-delà, les cylindres relèvent de l'erreur de modèle aux forts besoins (voir « L'erreur de modèle aux forts besoins »). La dérive mesurée par les témoins est alors donnée en différence avec ce décalage.

### Ce que dit le journal

Exemple pour une courbe commune en test fin, dont la première vérification a corrigé les cylindres 41 à 46 (valeurs données à titre d'exemple) :

```
Calibration : témoins de dérive, réécrits à leur valeur inchangée et relus pour mesurer l'écart du lecteur entre deux vérifications : 3,11,18,25,33,40,54,61,68,76
…
Dérive du lecteur entre les deux vérifications : +3,2 ± 0,8 ns de décalage commun sur 10 cylindres témoins (dispersion 2,1 ns). Le besoin de précompensation était plus élevé de 1,6 ns à la dernière vérification. Écart des cylindres corrigés à leur prédiction, dérive comprise : +2,9 ns en médiane sur 5. Les résidus …
Cylindres non reproductibles d'une vérification à l'autre (…) : c43 (184 puis 195,4 ns). Ils ne comptent pas pour la convergence ; une nouvelle calibration peut leur donner une autre valeur.
```

La ligne de la dérive se lit en quatre parties :

- **la dérive** : entre les deux passes, les témoins se relisent avec 3,2 ns de décalage de plus, à 0,8 ns près. La dispersion indique combien ils diffèrent entre eux ;
- **le besoin de précompensation** : la même dérive, traduite en précompensation. Ici, le lecteur demandait 1,6 ns de plus à la dernière vérification ;
- **l'écart des cylindres corrigés à leur prédiction** : de combien ces cylindres ont bougé au-delà de ce que prévoyait leur correction. Proche de la dérive, comme ici, il montre qu'ils ont dérivé comme les témoins et que la correction a eu l'effet prévu ;
- **la fin de la ligne** rappelle la règle du jugement : les cylindres corrigés sans la dérive, les témoins sur leur première mesure.

La ligne `Résidu après vérification …`, qui précède, donne les mesures de la dernière relecture telles quelles, dérive comprise.

### Cylindres non reproductibles

Une correction fait bouger la mesure d'un cylindre dans un sens et d'une quantité prévus. À la seconde vérification, la mesure d'un cylindre seul, ou de deux voisins, peut partir à l'inverse, ou bien au-delà de la correction, nettement plus que le bruit : elle ne se reproduit pas d'une passe à l'autre. Il en va de même pour un témoin qui s'écarte nettement de la dérive des autres. Le journal liste ces [cylindres non reproductibles](Glossaire#cylindre-non-reproductible), avec le zéro estimé par chacune des deux vérifications. Ils ne comptent pas pour la convergence et n'ouvrent pas, à ce titre, la fenêtre de décision. La courbe garde à ces cylindres la valeur écrite à la dernière vérification. Quand les deux vérifications se contredisent de part et d'autre de la valeur écrite, il s'agit d'une zone non reproductible (voir ci-dessous). Ne les confondez pas avec les [pistes non reproductibles](Glossaire#piste-non-reproductible) d'une protection contre la copie.

Deux cas restent jugés normalement :

- **plusieurs cylindres voisins qui s'écartent dans le même sens**, trois au moins : c'est un écart réel de la courbe. Ils sont jugés sur leur dernière mesure, dérive retirée, témoins compris, et peuvent rendre la calibration « NON CONVERGÉE » ;
- **une correction restée sans effet, ou plus faible que prévu** : ce n'est pas une mesure non reproductible, et le cylindre reste jugé sur son résidu.

Les règles exactes sont dans [Calibration : détails techniques](Calibration-détails-techniques#dérive-du-lecteur-entre-deux-vérifications), sous « Dérive du lecteur entre deux vérifications » et « Cylindres non reproductibles ».

### Zone non reproductible

Sur certaines zones, la première vérification demande moins de précompensation, et la seconde, après la correction, davantage, ou l'inverse. Les deux vérifications placent alors le besoin entre les deux valeurs écrites, mais leurs estimations se contredisent. L'application ne suit donc plus la seule première vérification :

- à ces cylindres, la courbe prend la médiane de trois estimations : celle des passes de mesure et celles des deux vérifications ;
- cette valeur reste entre les deux valeurs écrites, sans dépasser les cylindres vérifiés voisins ;
- aucune passe d'écriture n'est ajoutée.

Le journal signale la zone après la ligne de la dérive, par exemple (valeurs données à titre d'exemple) :

```
Zone non reproductible d'une vérification à l'autre aux cylindres 2-16 : les deux vérifications placent le besoin de part et d'autre de la valeur écrite. La courbe y prend la médiane des passes de mesure et des deux vérifications, dans l'intervalle des deux valeurs écrites et sans dépasser les cylindres vérifiés voisins (écart entre les vérifications jusqu'à 3,5 ns de précompensation).
```

Ces cylindres ne comptent pas comme non convergés. Dans le tableau de la fenêtre « Courbe », leur colonne de résidu porte « zone non reproductible » : la valeur retenue n'a pas été mesurée. Pour la même raison, la calibration rapide ne les prend pas comme cylindres de niveau.

Deux cas restent jugés normalement :

- **des cylindres où les deux vérifications s'accordent**, à la tolérance de mesure près, sans voisin qui les contredit : ils sont jugés comme les autres cylindres ;
- **une correction restée sans effet, ou plus faible que prévu** : elle reste une non-convergence.

La fenêtre de décision s'ouvre dans deux cas :

- **les deux vérifications s'écartent de plus de 12 ns** de précompensation : « vérifications contradictoires aux cylindres … (écart jusqu'à … ns : lecteur ou support instable ?) » ;
- **la dérive du lecteur n'a pas pu être mesurée** : sans témoins, une dérive ne se distingue pas d'une contradiction. La raison est « vérifications contradictoires aux cylindres … sans mesure de la dérive du lecteur (écart jusqu'à … ns : dérive du lecteur ou zone non reproductible ?) ».

Dans les autres cas, la ligne du journal suffit. Les règles exactes sont dans [Calibration : détails techniques](Calibration-détails-techniques#zone-non-reproductible).

### Que faire ?

- **Dérive de quelques nanosecondes.** Rien : le verdict en tient déjà compte.
- **Dérive de plus de 8 ns de décalage**, dans un sens ou dans l'autre. La fenêtre de décision s'ouvre avec la raison « dérive du lecteur de … ns entre deux vérifications (lecteur ou support instable ?) ». La courbe a été jugée sans cette dérive, mais le lecteur ou la disquette ne se relit peut-être pas de façon stable. Recalibrez sur une autre disquette sacrifiée en bon état. Si la dérive revient, nettoyez les têtes (voir [Nettoyer les têtes](Nettoyer-les-têtes)), puis vérifiez le lecteur dans « Qualité & alignement ».
- **`Dérive du lecteur non mesurée : …`.** Trop peu de témoins ont pu être relus, ou trop peu de cylindres non modifiés pouvaient en servir. Le second cas arrive surtout en test standard, qui vérifie peu de cylindres. Les cylindres corrigés sont alors jugés sans correction de dérive, et aucun n'est déclaré non reproductible. Une zone non reproductible ouvre alors la fenêtre de décision. Si la calibration est « NON CONVERGÉE », un test fin dispose de davantage de témoins.
- **`Cylindres non reproductibles d'une vérification à l'autre …`.** Rien d'obligatoire. Si les mêmes cylindres reviennent d'une calibration à l'autre sur la même disquette, changez de disquette sacrifiée. S'ils reviennent sur une autre disquette, vérifiez le lecteur dans « Qualité & alignement ».
- **`Zone non reproductible d'une vérification à l'autre …`.** Rien d'obligatoire : la courbe y suit la médiane des mesures. Si la fenêtre de décision s'ouvre pour un écart de plus de 12 ns, faites comme pour une forte dérive : recalibrez sur une autre disquette sacrifiée en bon état. Sans mesure de la dérive, un test fin dispose de davantage de témoins.

## L'erreur de modèle aux forts besoins

Au-delà du niveau maximal des passes de mesure, 100 ns en standard et 200 ns en long track, le besoin d'un cylindre n'est pas encadré par deux niveaux mesurés : il est extrapolé, ou encadré par une passe de plus (voir « Besoin au-delà de 300 ns »). Sur un lecteur à fort besoin, cette extrapolation peut suivre la valeur écrite : la première vérification trouve alors un résidu qui croît ou décroît régulièrement avec la précompensation écrite, par exemple 3 ns de surcompensation aux cylindres intérieurs. Chaque résidu reste sous la tolérance cylindre par cylindre, et les écarts isolés sont classés écarts locaux : avant la 12.10, rien n'était corrigé. Le cas a été observé sur un lecteur réel : une pente de −0,045 ns de résidu par ns écrit, de 100 à 215 ns, sur une tête, et rien sur l'autre.

Depuis le calcul 12.10, la vérification complète mesure, sur les cylindres écrits au-delà du niveau mesuré, la pente du résidu avec la valeur écrite. Il faut 10 cylindres au moins. Quand la pente est établie, 0,02 ns de résidu par ns écrit au moins et 2,5 erreurs-types, les cylindres que la droite écarte de plus de 2 ns sont corrigés à leur zéro mesuré, même dans la tolérance, puis contrôlés par la vérification suivante comme toute correction. Les autres cylindres gardent le jugement habituel. La règle vaut pour la double densité, long track et mesure complète d'une disquette compris ; sans cylindre écrit au-delà du niveau mesuré, sur un lecteur à faible besoin, rien ne change.

Le journal donne, par tête, l'une de ces lignes après le décalage commun de l'écriture :

- « Vérification 1 : erreur de modèle aux forts besoins : au-delà de … ns écrits, le résidu suit la valeur écrite, pente … ns/ns (incertitude …, … cylindres), de … ns à … ns d'une extrémité à l'autre (… à … ns écrits) : … cylindre(s) corrigé(s) à leur zéro mesuré, même dans la tolérance (…). » : des cylindres sont corrigés ;
- « Vérification 1 : pente du résidu avec la valeur écrite au-delà de … ns : … ns/ns (incertitude …, … cylindres), établie mais sans résidu de la droite au-delà de 2 ns : aucune correction. » : la pente existe, mais aucun cylindre ne s'écarte assez de la droite ;
- « Vérification 1 : pas d'erreur de modèle aux forts besoins : pente du résidu avec la valeur écrite … ns/ns (incertitude …, … cylindres au-delà de … ns écrits), dans le bruit ou négligeable. ».

Avec moins de 10 cylindres au-delà du niveau mesuré, aucune ligne n'apparaît. Rien n'est à faire : la correction est contrôlée par la passe suivante, et ces cylindres comptent pour la convergence comme les autres. Si la ligne « erreur de modèle » revient à chaque calibration du même lecteur, c'est sa signature. Les règles exactes sont dans [Calibration : détails techniques](Calibration-détails-techniques#erreur-de-modèle-aux-forts-besoins).

## Le nouvel essai des cylindres non convergés

À la dernière vérification d'une calibration complète, quelques cylindres peuvent rester hors tolérance sans qu'une cause connue l'explique. Depuis la version 12.8, la calibration fait alors **une passe de vérification de plus**, ciblée, une seule fois :

- elle porte sur les cylindres non convergés, leurs voisins immédiats parmi les cylindres testés, les cylindres que la correction modifie et les témoins de dérive ;
- elle écrit la correction tirée de la dernière vérification, bornée par les cylindres vérifiés voisins ;
- aucune nouvelle correction ne suit : la calibration rend ensuite son verdict, avec ses règles habituelles.

Chaque courbe a au plus un nouvel essai : la courbe commune, ou chaque tête en écriture lente. La [mesure complète de cette disquette](#au-delà-de-300-ns-et-jusquà-la-convergence) en fait jusqu'à 3. La règle vaut pour les familles double densité, long track et haute densité, avec le barème de chacune, et pour la calibration B de « Refaire sur une autre disquette ». Un besoin que la courbe ne peut pas suivre reste « NON CONVERGÉE », avec sa fenêtre de décision.

**Pas de nouvel essai** quand une cause l'exclut, et le journal le dit (« Calibration : pas de nouvel essai automatique des cylindres non convergés … : …. ») :

- pour toute la courbe : disquette douteuse au contrôle de surface, forte dérive du lecteur, dérive non retirée faute de témoins, zone non reproductible, cylindres non reproductibles ;
- pour un cylindre : valeur visée au plafond ou au plancher, piste déjà écrite le nombre maximal de fois annoncé par l'avertissement.

**Durée et usure.** L'avertissement de la calibration annonce ce que le nouvel essai peut ajouter : « Si des cylindres restent non convergés, un nouvel essai automatique ajoute au plus … min (une passe de vérification ciblée). », soit environ 3 min en test standard et 5 min en test fin, pour 80 cylindres. Le nombre maximal d'écritures par piste annoncé reste celui des versions précédentes, et le nouvel essai ne le dépasse jamais.

Le journal suit le nouvel essai, par exemple (valeurs d'exemple) :

```
Calibration : nouvel essai automatique des cylindres non convergés … (vérification 2)
Calibration : passe de vérification 3/3 du nouvel essai, cylindres relus (non convergés, voisins immédiats et cylindres modifiés) : …
…
Dérive du lecteur depuis la vérification 1, nouvel essai compris : … ns de décalage commun sur … cylindres témoins (dispersion …), soit … ns jusqu'à la vérification 2, puis … ns jusqu'à la vérification 3.
```

**Correction sans effet.** Si le résidu d'un cylindre n'a pas bougé au nouvel essai, au bruit près, alors que sa valeur écrite a changé, la correction n'a servi à rien : la valeur d'avant le nouvel essai est rétablie, et le cylindre reste non convergé. Le journal le note : « Calibration : correction du nouvel essai sans effet aux cylindres … (résidu inchangé à … ns près alors que la valeur écrite a changé) : valeur d'avant le nouvel essai rétablie, ces cylindres restent non convergés. ». Si ce rétablissement rendait la courbe non monotone, il n'est pas fait, et une ligne le dit.

**Erreur de gw pendant la passe du nouvel essai.** Le jugement de la vérification précédente est gardé, et la calibration se termine sans le nouvel essai : « Calibration : erreur gw pendant la passe du nouvel essai : jugement de la vérification … conservé, la calibration se termine sans le nouvel essai. ». L'image n'est pas écrite (« Écriture annulée : erreur gw pendant le nouvel essai de la calibration. »), et une restauration s'arrête. Le bouton « Arrêter » abandonne la calibration, comme pendant toute autre passe.

Le nouvel essai ne change pas le calcul de calibration : vos courbes restent valables, et une courbe déjà marquée « NON CONVERGÉE » garde ce verdict jusqu'à sa prochaine calibration. Les règles exactes sont dans [Calibration : détails techniques](Calibration-détails-techniques#nouvel-essai-des-cylindres-non-convergés).

## Reprendre une calibration interrompue

Depuis la 12.11, une calibration du lecteur, ordinaire ou croisée, arrêtée par une erreur de gw (par exemple le Greaseweazle déconnecté) ou par « Arrêter », ne fait plus perdre les passes déjà faites. Le journal dit la cause de l'interruption, l'étape atteinte et que la reprise est possible, par exemple :

```
Calibration interrompue à l'étape 4 (vérification 1) : Greaseweazle déconnecté, gw n'a pas pu ouvrir son port, même à la nouvelle tentative. Passes faites, gardées en mémoire : passe de mesure 1/3, passe de mesure 2/3, passe de mesure 3/3.
```

**Reprendre.** Tant que l'application reste ouverte, relancez la même calibration : mêmes lecteurs, même famille, même test, même choix d'une courbe par tête, même image ou même type de disquette, sans avoir changé les options de lecteur ni la borne de précompensation. Avant l'avertissement habituel, la fenêtre « Reprendre la calibration interrompue ? » propose « Reprendre à l'étape 4 » ou « Recommencer ». Elle rappelle les passes gardées, que la disquette doit être la même et dans quel lecteur elle doit se trouver ; pour une calibration croisée, c'est celui où le journal l'annonçait à l'interruption, et l'application redemande ensuite chaque échange.

- **« Reprendre à l'étape … »** : l'étape interrompue est rejouée en entier, ses pistes de nouveau effacées, écrites puis relues, une écriture de plus que prévu. La calibration continue ensuite avec les mesures gardées : la courbe obtenue est celle des mêmes mesures sans interruption.
- **« Recommencer »** : les mesures gardées sont abandonnées, et la calibration repart de son avertissement.
- **Fermer la fenêtre** ne lance rien et garde la reprise possible.

**Quand les passes sont abandonnées.** Au choix de « Recommencer », dès qu'une autre calibration du lecteur ou une mesure complète d'une disquette commence, et à la fermeture de l'application. Une calibration rapide ou une mesure sur l'image ne les abandonne pas. Si le lancement n'est pas celui de la calibration interrompue, l'avertissement le dit en tête et nomme ce qui diffère.

**Ce qui n'est jamais gardé.** Rien n'est gardé quand la première passe n'était pas terminée, ni pour une calibration « Refaire sur une autre disquette », une mesure complète de la disquette, une calibration rapide, une mesure sur l'image, ou une calibration faite avant une écriture ou pendant une restauration.

**Greaseweazle déconnecté un instant.** Quand gw ne peut pas ouvrir le port de la carte (`could not open port`), la commande n'a rien lu ni écrit : l'application la relance une fois, trois secondes plus tard, et la calibration continue si la carte répond de nouveau. C'est seulement si cette nouvelle tentative échoue que la calibration s'arrête, et peut être reprise.

## Résultat douteux : la fenêtre de décision

À la fin d'une calibration, complète ou rapide, l'application examine le résultat. S'il est douteux, elle ne poursuit pas d'elle-même : une fenêtre « Calibration precomp » s'ouvre avec un son d'avertissement. Son bandeau, « Résultat douteux : décidez avant l'écriture » ou « Résultat douteux : décidez de la suite », donne les raisons et l'effet de chaque bouton. Au centre, elle trace la courbe obtenue, comme la fenêtre « Courbe ». La fenêtre garde une taille fixe ; sur un petit écran, la courbe se réduit, puis la fenêtre défile.

![Fenêtre de décision après une calibration rapide dont la forme ne correspond pas à la référence](images/calibration-decision.png)

*La fenêtre de décision après une calibration rapide dont la forme ne correspond pas à la référence (courbe commune, écriture rapide) : avertissement au-dessus des boutons, et « Calibration complète », proposée seulement dans ce cas (gw simulé).*

Cette fenêtre n'a pas de compte à rebours : décider demande de regarder la courbe, et elle attend votre réponse aussi longtemps que nécessaire. Pendant une restauration, celle-ci attend sans s'arrêter. La touche Entrée ne lance rien : avant une écriture, le bouton actif au départ est « Arrêter ». Sous les boutons, une ligne rappelle l'effet de la croix et de la touche Échap.

**Courbe adaptée.** Après une calibration rapide qui a adapté la courbe à la disquette, sans autre réserve qu'informative, la fenêtre s'ouvre en version « information » : bandeau « Courbe adaptée à cette disquette », texte « La calibration rapide a adapté la courbe à cette disquette : », « Écrire l'image » en bouton principal, et le champ « Mémoriser cette forme pour la marque : » (voir « La mémoire par marque de disquette »).

**Avertissement au-dessus des boutons.** Quand la courbe qu'écrirait « Écrire l'image » n'a pas été vérifiée et que la forme est non conforme, un avertissement en gras s'affiche au-dessus des boutons : « Attention : niveau non vérifié et forme non conforme. … ». Il en va de même pour une forme adaptée avec réserve : « Attention : forme adaptée avec réserve (c… suspect). … », « Attention : forme adaptée avec réserve (contrôle c… hors tolérance). … » ou « Attention : forme adaptée avec réserve (centre corrigé par les contrôles c71, c78). … ». « Écrire l'image » perd alors le style principal.

### Les raisons

Le texte commence par « La calibration ne donne pas un bon résultat : », suivi d'une raison par ligne. En calibration par tête, chaque raison commence par `[tête 0]` ou `[tête 1]`.

| Raison | Signification |
|---|---|
| « non convergée aux cylindres … » | Calibration complète : après la dernière vérification, la courbe reste à l'écart de la mesure à ces cylindres, ou ils n'ont pas pu être relus. Les écarts locaux, les cylindres non reproductibles et les zones non reproductibles n'y figurent pas, et la dérive du lecteur est retirée avant ce jugement (critère 1 de « Lire la fenêtre « Courbe » en trois critères »). Voir [Calibration : détails techniques](Calibration-détails-techniques#vérification). |
| « plafond de … ns atteint aux cylindres … (support fatigué ?) » | Ces cylindres restent sous-compensés au plafond, la borne de précompensation (400 ns par défaut), signe possible d'une disquette fatiguée (voir « Besoin au-delà de 300 ns »). Le cas inverse, à 0 ns, est « précompensation nulle encore excessive aux cylindres … ». |
| « dérive du lecteur de … ns entre deux vérifications (lecteur ou support instable ?) » | Calibration complète : la dérive du lecteur mesurée sur les témoins dépasse 8 ns de décalage entre les deux vérifications. La courbe est jugée sans cette dérive, mais le lecteur ou la disquette ne se relit peut-être pas de façon stable (voir « Dérive du lecteur et cylindres non reproductibles »). |
| « vérifications contradictoires aux cylindres … (écart jusqu'à … ns : lecteur ou support instable ?) » | Calibration complète : sur une zone non reproductible, les deux vérifications s'écartent de plus de 12 ns de précompensation. La courbe y prend déjà la médiane des mesures (voir « Zone non reproductible »). |
| « vérifications contradictoires aux cylindres … sans mesure de la dérive du lecteur (écart jusqu'à … ns : dérive du lecteur ou zone non reproductible ?) » | Calibration complète : même zone, mais la dérive du lecteur n'a pas pu être mesurée. Une dérive entre les deux vérifications ne se distingue alors pas d'une contradiction. |
| « courbe éloignée des mesures (courbe moins mesure) : … » | Calibration complète : ce sont les anneaux rouges de la fenêtre « Courbe ». |
| « support : … piste(s) défectueuse(s) à la première passe (…) », ou « support : face … : intervalles hors classe sur toute la face (…) à la première passe » | Calibration complète : le contrôle de la première passe a jugé la disquette de calibration douteuse, sans défaut grossier (voir « Le contrôle de surface de la première passe »). Cette raison suffit à ouvrir la fenêtre. |
| « contrôle de surface : disquette de calibration douteuse (…), calibration poursuivie à votre demande » | Calibration complète : vous avez choisi « Continuer » dans la fenêtre « Contrôle de surface ». Cette raison s'ajoute aux autres, mais n'ouvre pas la fenêtre à elle seule. La variante « contrôle de vitesse et de densité : …, calibration poursuivie à votre demande » vise un lecteur qui ne tourne pas à la vitesse du type de disquette. |
| « forme non conforme à la référence : … » | Calibration rapide : la forme mesurée ne correspond pas à celle de la référence, et n'a pas été adaptée (courbe commune, adaptation non tentée ou refusée). |
| « adaptation refusée : … » | Calibration rapide adaptative : la forme ajustée n'est pas plausible, ou la vérification la dément. La disquette garde la courbe de la référence décalée. |
| « courbe adaptée à cette disquette (besoin plus fort vers le centre, … ns à c…) : autre type de disquette ou usure, non distingués ; à surveiller » | Information : la courbe a été adaptée. La variante « besoin plus faible vers le centre » existe aussi. Seule, cette raison ouvre la fenêtre « information ». |
| « forme adaptée avec réserve (…) : défaut local possible ; contrôle après écriture imposé » | La courbe adaptée est vérifiée, mais un cylindre s'en écarte : défaut local possible de la disquette. Le contrôle de toutes les pistes suivra l'écriture. |
| « forme adaptée avec réserve (centre corrigé par les contrôles (…), non vérifié par une écriture du motif) : vers le centre, la courbe peut s'écarter du besoin ; contrôle après écriture imposé » | La courbe a reçu un terme de centre d'après les contrôles, sans nouvelle écriture pour le vérifier. La variante « (contrôle d'extrapolation hors tolérance à c… (…)) » vise un contrôle hors tolérance : la courbe adaptée est gardée. Un avertissement s'affiche au-dessus des boutons. |
| « courbe adaptée au-delà de 400 ns aux cylindres … (jusqu'à … ns, plafond porté à … ns pour cette disquette seulement) : contrôle après écriture imposé » | Information : le besoin de cette disquette dépasse la borne, et sa courbe adaptée la dépasse, jusqu'au quart de la cellule de la piste écrite, 500 ns au plus (voir « La borne de précompensation »). |
| « courbe de cette disquette au-delà de … ns aux cylindres … (jusqu'à … ns, plafond porté à … ns pour cette disquette seulement) : contrôle après écriture imposé » | Information, mesure complète de cette disquette : même règle que la courbe adaptée (voir « La mesure complète de cette disquette »). |
| « niveau de la courbe adaptée non vérifié (…) : décalé de … ns sans nouvelle écriture » | La courbe adaptée a été décalée d'après la vérification, sans nouvelle écriture du motif pour la confirmer. |
| « calibration rapide adaptative non tentée : … » | Information : la forme n'a pas été adaptée, par exemple avec une courbe commune aux deux faces. |
| « niveau non vérifié par une écriture du motif (… passe(s)) » | Calibration rapide : aucune passe n'a confirmé le niveau retenu. |
| « plafond de … ns atteint aux cylindres … avec la courbe adaptée : … la borne se règle jusqu'à … ns (precompMaxNs) » | La courbe adaptée atteint la borne de précompensation sur ces cylindres, qui resteront sous-compensés. Ce n'est pas, à lui seul, le signe d'une disquette fatiguée. Le conseil ne propose de relever la borne que jusqu'au plafond de l'image, 470 ns au plus, par exemple 454 ns pour un long track de 110 000 cellules par piste ; quand la borne vaut déjà ce plafond ou plus, la raison s'arrête à « … ces cylindres resteront sous-compensés ». |
| « plafond de … ns atteint aux cylindres … (autre type de disquette ou usure ?) » | Variante du plafond pour une disquette de forme non conforme : autre type de disquette ou usure, que l'application ne distingue pas. |
| Autres raisons de la calibration rapide | Des cylindres mesurés demandent plus que la borne de précompensation ou moins de 0 ns : le niveau repose sur les autres, ou n'est pas vérifié. Ou bien le témoin du plafond n'a pas donné de mesure : la fin de la disquette garde la valeur de la référence, relevée du niveau s'il est positif. |

Les conditions exactes de chaque raison sont dans [Calibration : détails techniques](Calibration-détails-techniques#raisons-de-la-fenêtre-de-décision).

### Les boutons et leur effet

| Situation | Continuer | Abandonner |
|---|---|---|
| Calibration complète avant une écriture (Bibliothèque ou restauration) | « Écrire l'image » : la courbe est conservée et l'image écrite avec elle. | « Arrêter » : l'image n'est pas écrite, et la calibration précédente est rétablie. |
| Calibration complète lancée par « Calibrer » ou depuis la carte « Calibrer le lecteur » | « Conserver la courbe » : elle est enregistrée et appliquée aux prochaines écritures. Avec un lecteur cible choisi pour ce lecteur, elle est enregistrée comme sa courbe propre : ses écritures pour le lecteur cible y rapportent le facteur par cylindre de la courbe croisée, et sont refusées sans courbe croisée ; en haute densité, elles sont refusées en profil « Auto ». | « Abandonner la courbe » : la calibration précédente est rétablie. |
| Calibration croisée, lancée par « Calibrer pour un lecteur cible… » | « Conserver la courbe » : elle est enregistrée pour les écritures du lecteur qui écrit destinées au lecteur cible, sans modifier sa courbe propre. | « Abandonner la courbe » : la courbe croisée précédente, s'il y en avait une, est rétablie. |
| Calibration rapide avant une écriture | « Écrire l'image » : l'image est écrite avec le niveau mesuré. | « Arrêter » : l'image n'est pas écrite, et les profils de la référence sont rétablis. |
| Calibration rapide lancée par « Calibrer » ou depuis la carte | « Conserver le niveau » : le profil décalé reste dans les champs `--precomp`, pour cette disquette seulement. | « Abandonner le niveau » : les champs `--precomp` reprennent leurs valeurs d'avant la calibration rapide. |
| Mesure complète de cette disquette, toujours avant une écriture | « Écrire l'image » : l'image est écrite avec la courbe mesurée sur cette disquette. | « Arrêter » : l'image n'est pas écrite et cette mesure n'est pas conservée ; la référence du lecteur, inchangée, reste en place. |

Depuis la carte, si l'image de l'onglet « Écriture » n'est pas de la famille calibrée, les champs `--precomp` ne sont pas touchés : « Conserver le niveau » l'enregistre pour cette disquette, et il reste affiché dans la fenêtre « Courbe ».

Fermer la fenêtre, par sa croix ou la touche Échap, équivaut à « Arrêter » avant une écriture, et à « Conserver » sinon. « Arrêter » n'écrit pas l'image : la disquette insérée garde le motif de test sur les cylindres calibrés, et une restauration s'arrête. Après l'abandon d'une calibration complète, une famille qui n'avait aucune calibration n'en a toujours pas.

Continuer garde le résultat tel quel, et une courbe non convergée garde sa mention « NON CONVERGÉE ». Les écritures suivantes de la Bibliothèque la réutilisent sans nouvelle fenêtre, avec un rappel dans le journal (`Calibration … de la famille … non convergée (…) : écriture avec cette courbe. …`). Une restauration l'utilise de même, avec la réserve « non convergée ».

**« Refaire sur une autre disquette ».** Ce bouton est proposé après une calibration complète, hors restauration et hors calibration croisée, quand une raison peut venir de la disquette de calibration : non convergée, plafond, précompensation nulle encore excessive, vérifications contradictoires ou contrôle de surface. La courbe obtenue est mise de côté et la même calibration refaite sur une autre disquette sacrifiée, puis les deux courbes sont comparées (voir « Refaire sur une autre disquette »).

**« Calibration complète ».** Ce bouton n'est proposé qu'après une calibration rapide dont la forme est non conforme et n'a pas pu être adaptée, jamais pour un plafond, une courbe « à surveiller » ou une autre réserve. Il ne l'est pas pendant une restauration, ni juste après une référence mesurée sur une disquette sacrifiée, ni avant une écriture lente, où « Mesure complète de cette disquette » le remplace. Le niveau mesuré reste dans les champs `--precomp`. La fenêtre « Calibration complète sur une disquette sacrifiée » s'ouvre ensuite, sans compte à rebours, avec une case obligatoire : voir « Quand la forme ne peut pas être adaptée ». Avant une écriture, la calibration se fait sur la disquette sacrifiée, puis la disquette à écrire est redemandée, mesurée, et l'image écrite.

**« Mesure complète de cette disquette (environ … min) ».** Avant une écriture lente, hors restauration, ce bouton est proposé quand la disquette s'écarte nettement de la référence : forme non conforme, forme adaptée avec réserve, courbe au-delà de 400 ns ou plafond atteint, besoin bien plus fort que d'habitude. Une ligne du bandeau l'explique : « Mesure complète de cette disquette : la précompensation est mesurée sur tous ses cylindres (environ … min), après un avertissement, puis l'image est écrite ; la référence du lecteur n'est pas modifiée. ». Le résultat de la calibration rapide n'est pas conservé, et la mesure complète commence par son avertissement (voir « La mesure complète de cette disquette »).

## Refaire sur une autre disquette

Une réserve comme « non convergée » ou « plafond … atteint » peut venir du lecteur comme de la disquette de calibration. La fenêtre de décision permet de trancher : la même calibration est refaite sur une autre disquette sacrifiée, la calibration B, puis les deux courbes sont comparées face par face. Vous gardez ensuite la courbe A, la courbe B, ou aucune des deux. Les mesures des deux disquettes ne sont jamais mélangées.

### Quand le bouton apparaît

« Refaire sur une autre disquette » apparaît dans la fenêtre de décision d'une calibration complète, quand au moins une raison peut venir du support :

- « non convergée aux cylindres … » ;
- « plafond de … ns atteint aux cylindres … (support fatigué ?) », ou « précompensation nulle encore excessive aux cylindres … » ;
- « vérifications contradictoires aux cylindres … », avec ou sans mesure de la dérive du lecteur ;
- une raison du contrôle de surface de la première passe.

Il n'apparaît pas :

- quand les seules raisons sont une dérive du lecteur, une courbe éloignée des mesures ou une vitesse du lecteur différente de celle du type de disquette ;
- pendant une restauration ;
- après une calibration rapide, qui propose « Calibration complète » ;
- dans les fenêtres de la calibration B : un seul essai de plus est proposé.

### Pas à pas : refaire la calibration

1. Dans la fenêtre de décision, cliquez sur « Refaire sur une autre disquette ». La courbe A est mise de côté, et la calibration précédente rétablie. Le journal note `Calibration : « Refaire sur une autre disquette » : courbe A du … mise de côté, calibration précédente rétablie pendant la calibration B.`
2. La fenêtre « Calibration sur une autre disquette » s'ouvre, sans compte à rebours. Retirez la disquette de la calibration A et insérez une autre disquette sacrifiée, jamais l'original ni la disquette à écrire.
3. Cochez « J'ai retiré la disquette de la calibration A et inséré une autre disquette sacrifiée », puis cliquez sur « Lancer la calibration B », inactif tant que la case n'est pas cochée. L'application ne peut pas distinguer deux disquettes : la case fait foi.
4. La calibration B reprend les réglages de A : lecteur, type de disquette ou image, test, cylindres de test, courbe commune ou par tête. Le préchauffage suit la règle d'activité du lecteur, et la première passe contrôle la nouvelle disquette. La ligne de calibration commence par `Calibration B :`.
5. À la fin, la fenêtre de comparaison s'ouvre, même si B n'a aucune réserve. Choisissez la courbe à conserver.

« Annuler », à l'étape 3, ne lance rien : la courbe A est rétablie et la fenêtre de décision de A se rouvre (`Calibration B non lancée : la courbe A est rétablie, décision sur la courbe A.`).

Avant une écriture depuis la Bibliothèque, le lancement de B annule l'écriture : `Écriture annulée : calibration refaite sur une autre disquette ; relancez l'écriture depuis la Bibliothèque une fois la courbe choisie.`

### La fenêtre de comparaison

![Fenêtre de comparaison des calibrations A et B](images/calibration-comparaison.png)

*La fenêtre de comparaison des calibrations A et B, une courbe par tête, test fin : la courbe B de la tête 1, en tirets, passe environ 13 ns au-dessus de A entre les cylindres 48 et 55, dans la bande de désaccord. La courbe A, non convergée, est conseillée : sur ces cylindres, elle est la plus proche de la calibration précédente (gw simulé).*

Le graphique superpose les deux calibrations : une couleur par tête, la courbe B en tirets, et les zones de désaccord en bandes verticales. Le titre nomme les deux calibrations, par exemple « Standard 2 us : lecteur A, calibrations A (…) et B (…), calcul v12.10 », suivi en rouge de « A NON CONVERGÉE » ou « B NON CONVERGÉE » s'il y a lieu.

Le texte, au-dessus, donne la comparaison. Exemple sur des données de simulation :

```
Comparaison des calibrations A (…) et B (…) du lecteur A, faites avec les mêmes réglages sur deux disquettes :
  face 0 : niveau B − A 0 ns, écart de forme 0,7 ns (au plus +2 ns à c20), aucune zone de désaccord
  face 1 : niveau B − A 0 ns, écart de forme 0,7 ns (au plus +2 ns à c5), aucune zone de désaccord
  courbe B − A : de -1 à +1 ns, 0 ns en moyenne
Réserves de A : non convergée aux cylindres c40 (+9,0)
Réserves de B : aucune
Contrôle de surface de la première passe : A aucun défaut ; B aucun défaut.
Écart de forme avec la calibration précédente du … : A 0,4 ns, B 0,5 ns.
Forme commune aux deux disquettes : elle vient du lecteur.
Courbe B conseillée : elle a moins de réserves liées au support.
```

- **Une ligne par face.** Le niveau B − A est l'écart moyen entre les deux disquettes. L'écart de forme est ce qui reste une fois ce niveau retiré. Suivent les zones de désaccord, où les deux formes divergent sur plusieurs cylindres voisins, et les écarts ponctuels. La comparaison porte sur les mesures des passes de mesure de chaque face, et seulement sur les cylindres encadrés dans les deux calibrations. Une face qui en a trop peu est signalée.
- **Une ligne par courbe**, l'écart entre les courbes appliquées.
- **Les réserves et le contrôle de surface** des deux calibrations.
- **La calibration précédente**, celle d'avant A : la forme de A et celle de B lui sont comparées, si elle vient du même lecteur et du motif de test.
- **Le verdict** : « Forme commune aux deux disquettes : elle vient du lecteur. », « Formes proches sur les deux disquettes (…), sans zone de désaccord. », « Formes différentes sur les deux disquettes (…), sans zone localisée : lecteur instable, ou supports très différents. », « Écart propre à une disquette (…) : défaut probable de l'une des deux disquettes ; la comparaison seule ne dit pas laquelle. » ou « Aucune face n'a pu être comparée : pas de verdict de forme. ».

D'autres lignes peuvent suivre : un niveau très différent d'une disquette à l'autre, des réserves liées au support dans les deux calibrations, une dérive du lecteur qui rend la comparaison peu concluante.

### La courbe conseillée

Quand c'est possible, la fenêtre conseille une courbe et dit pourquoi. Son bouton prend alors le style principal. Les critères viennent dans cet ordre :

- **avec une zone de désaccord** : la courbe la plus proche de la calibration précédente sur les cylindres en désaccord, sinon celle dont la disquette n'a pas de défaut au contrôle de surface. Sinon, aucune courbe n'est conseillée, et la fenêtre suggère une troisième calibration sur une autre disquette ;
- **sans zone de désaccord** : la forme la plus proche de la calibration précédente, puis la disquette sans défaut au contrôle de surface, puis le moins de réserves liées au support, puis le moins de cylindres non convergés.

Le critère de la calibration précédente suppose qu'elle a été faite sur une disquette saine : la fenêtre le rappelle. Les seuils exacts sont dans [Calibration : détails techniques](Calibration-détails-techniques#comparaison-de-deux-calibrations).

### Les boutons

| Bouton | Effet |
|---|---|
| « Conserver la courbe B » | La courbe B, déjà enregistrée, reste en place. Le journal note `Calibration B : courbe B conservée.` |
| « Conserver la courbe A » | La courbe A est rétablie et enregistrée. Le journal note `Calibration B : courbe A conservée à votre demande, courbe B abandonnée.` |
| « Abandonner les deux » | La calibration d'avant la calibration A est rétablie. |
| Croix ou touche Échap | Comme « Conserver la courbe B ». La fenêtre le rappelle sous ses boutons : « Fermer la fenêtre conserve la courbe B, déjà enregistrée. » |

Après « Conserver la courbe B » ou « Conserver la courbe A », la fenêtre « Courbe » s'ouvre.

### Si la calibration B s'arrête

Si la calibration B s'arrête avant sa fin, par « Arrêter », une erreur de gw, la fenêtre « Contrôle de surface » ou faute de mesure exploitable, aucune comparaison n'est possible. Le journal note `Calibration B arrêtée avant sa fin (…) : décision sur la courbe A.`, et une fenêtre vous fait décider de la courbe A seule : « Conserver la courbe A », ou « Abandonner la courbe », qui laisse en place la calibration d'avant A. La fermer conserve la courbe A.

### Limites de la comparaison

- **La courbe A n'est qu'en mémoire.** Pendant la calibration B, la configuration garde la calibration d'avant A : si vous fermez l'application avant la fin de B, la courbe A est perdue. La fenêtre de confirmation le rappelle.
- **La comparaison n'est pas enregistrée** : elle ne reste que dans le journal.
- **Deux disquettes indiscernables.** L'application ne vérifie pas que la disquette a changé : seule la case l'atteste.
- **Test standard.** Seuls les cylindres testés sont comparés : un défaut situé entre deux d'entre eux passe inaperçu.
- **Niveau moyen.** Le niveau est la moyenne des écarts B − A : une marche qui ne touche que la moitié des cylindres se lit comme deux zones de signes opposés.
- **Seuils provisoires**, divisés par deux en haute densité.

## La calibration rapide

### Principe

Des calibrations répétées par l'auteur sur un même lecteur ont montré que la forme de la courbe tient surtout au lecteur, et son niveau au support. La calibration rapide s'appuie sur cette observation. Elle reprend la courbe de la dernière calibration complète du lecteur, appelée **référence de forme**. Sur la disquette qui va recevoir l'image, elle mesure un **niveau** : un décalage uniforme, en nanosecondes, ajouté à toute la courbe. Le profil obtenu sert à écrire cette disquette, et elle seule.

Une disquette d'une autre marque, ou d'une autre fabrication, peut pourtant demander une autre forme, par exemple un besoin qui croît plus vite vers le centre. Depuis la version 12.8, la calibration rapide mesure alors aussi cette forme et **adapte la courbe** à la disquette, au lieu d'exiger une calibration complète :

1. **Passe 1**, comme avant : le motif est écrit sur les cylindres de mesure, au niveau attendu, puis relu. Avec une disquette habituelle, la forme correspond à la référence, et le déroulement est celui des versions précédentes : 2 passes en général, la même courbe décalée.
2. **Passe 2 de mesure**, seulement si la forme ne correspond pas : le motif est réécrit sur les mêmes cylindres, à une autre précompensation. Les deux passes donnent, pour chaque cylindre, sa pente propre et son vrai zéro. Une forme est ajustée : niveau, échelle et pente par rapport à la référence.
3. **Passe 3 de vérification** : la courbe adaptée est écrite et relue sur les cylindres mesurés, et sur 2 **cylindres de contrôle** situés entre le cylindre 60 et la fin de la face, par exemple c71 et c78, qui n'ont pas servi à l'ajustement. L'avertissement les annonce.

Chaque piste reçoit le motif 3 fois au plus. Un cylindre isolé qui s'écarte nettement de la forme ajustée est nommé dans le journal (« Écart isolé à c… : défaut ponctuel probable de cette disquette, écarté de l'ajustement et non compensé. ») : la courbe ne le suit pas. Une forme douteuse, hors des bornes plausibles ou démentie à la vérification, est refusée (« Adaptation refusée : …. Courbe de la référence décalée conservée. ») : la disquette reçoit alors la courbe de la référence décalée, comme avant.

**Vers le centre du disque.** Le besoin d'une disquette d'une autre marque peut croître, ou décroître, vers le centre plus vite que ne le prévoit la forme ajustée. Quand un cylindre de contrôle s'en écarte, qu'un autre cylindre du centre s'écarte dans le même sens et qu'aucun ne s'écarte en sens contraire, la forme reçoit un **terme de centre**, nul jusqu'au cylindre 60 et le plus fort au dernier cylindre. Il est ajusté sur les cylindres mesurés et les deux contrôles : « Besoin plus fort vers le centre : contrôles c71 … ns, c78 … ns, appui … ; terme de centre … ns à c79 (± …), ajusté sur …. ». Corrigé ainsi à la passe 3, ce terme n'est pas vérifié par une nouvelle écriture du motif : la forme est gardée avec réserve, et la fenêtre de décision l'annonce au-dessus des boutons, « Attention : forme adaptée avec réserve (centre corrigé par les contrôles c71, c78). … ».

**Reprise d'un refus.** Une forme refusée à la passe 2, par exemple pour des écarts dispersés ou un écart de forme résiduel, peut être reprise avec un terme de centre quand les contrôles s'écartent dans le même sens que le centre : « Adaptation reprise avec un terme de centre (…). ». Les deux contrôles entrent alors dans l'ajustement, et un contrôle neuf, par exemple c76, est écrit à la passe 3 : « Contrôles c71, c78 intégrés à l'ajustement ; contrôle neuf hors ajustement : c76. ». Ce contrôle neuf vérifie le terme de centre.

**Contrôle hors tolérance.** Un contrôle hors tolérance n'annule plus l'adaptation : la courbe adaptée est gardée avec réserve, « Contrôle hors tolérance : … ; courbe adaptée gardée avec réserve (contrôle après écriture imposé). », et la fenêtre de décision l'annonce par « Attention : forme adaptée avec réserve (contrôle c… hors tolérance). … ». Une forme gardée avec réserve, de contrôle ou de centre, n'est jamais mémorisée pour la marque.

**Dérive entre deux passes.** Le lecteur peut dériver de quelques nanosecondes entre la passe de mesure et la vérification. La courbe adaptée est alors corrigée de ce décalage ; s'il reste dans la tolérance de chaque cylindre, le niveau est dit vérifié : « Niveau de la courbe adaptée corrigé de … ns (dérive entre deux passes ; décalage résiduel moyen … ns, dans la tolérance par cylindre …). ».

**Au-delà de 400 ns, pour une seule disquette.** Quand le besoin d'une disquette, d'après sa forme adaptée, dépasse 400 ns, ou la borne precompMaxNs si vous l'avez réglée plus haut, sa courbe adaptée peut monter, pour cette disquette seulement, jusqu'au quart de la cellule de la piste écrite, 500 ns au plus : 500 ns pour une cellule de 2 µs, 493 ns pour un ADF AmigaDOS, 472 à 474 ns en long track. Jusqu'à la 12.10, ce plafond valait 470 ns pour toutes. Le journal le dit : « Courbe adaptée au-delà de 400 ns aux cylindres … (jusqu'à … ns) : le besoin de cette disquette dépasse la borne precompMaxNs ; plafond porté à … ns pour cette disquette seulement ; contrôle après écriture imposé. ». Quand l'application ne connaît pas la cellule que gw écrira (format saisi à la main et inconnu, image calibrée sans format qui n'est ni un ADF, ni un IPF, ni un HFE dont la longueur des pistes se lit dans le fichier), le plafond reste à 470 ns. Une calibration rapide lancée depuis la carte « Calibrer le lecteur », sans image, le garde aussi à 470 ns. La fenêtre en fait une réserve d'information, et toutes les pistes sont contrôlées après l'écriture. La courbe partie de la forme d'une marque mémorisée suit la même règle, comme la [mesure complète de cette disquette](#la-mesure-complète-de-cette-disquette). Une borne precompMaxNs réglée sous 400 ns est respectée : la courbe d'une disquette ne la dépasse jamais. La courbe du lecteur, le niveau seul et toute calibration complète restent bornés par precompMaxNs. Aucune mesure n'a encore demandé plus de 470 ns : entre 471 et 500 ns, la règle du quart de cellule repose sur une simulation du décodage. Le contrôle après écriture en juge, et le journal conseille d'essayer la disquette sur la machine à laquelle elle est destinée.

**Écriture rapide.** Avec une courbe commune aux deux têtes, seul le niveau est mesuré, comme en 12.7 : la forme ne s'adapte qu'en écriture lente, une courbe par tête. Une réserve le rappelle : « calibration rapide adaptative non tentée : courbe commune aux deux faces : l'écriture lente adapte la courbe de chaque face ». L'adaptation n'est pas tentée non plus quand la référence finit au plafond de son calcul (voir le [témoin du plafond](Glossaire#témoin-du-plafond)).

**Contrôle imposé.** Après une courbe adaptée, toutes les pistes sont contrôlées après l'écriture, même si « Contrôler toutes les pistes » est décochée : « Contrôle après écriture imposé : courbe adaptée à cette disquette. ». Le contrôle juge la copie, et réécrit au besoin les pistes faibles (voir [Contrôle après écriture](Contrôle-après-écriture)).

L'observation de départ ne porte que sur le matériel de l'auteur, et les seuils de forme sont provisoires. La calibration rapide vérifie donc à chaque mesure la forme de la disquette, et vous laisse décider quand le résultat est douteux.

### Quand l'utiliser

| Situation | Conseil |
|---|---|
| Vous écrivez des disquettes d'âges ou d'états différents | Test rapide : chaque disquette reçoit le niveau qui lui convient. |
| Vous écrivez des disquettes de plusieurs marques | Test rapide en écriture lente : la forme de chaque disquette est adaptée si besoin. Nommez la marque dans l'avertissement : sa forme sert ensuite de point de départ (voir « La mémoire par marque de disquette »). |
| La disquette à écrire est rare et vous voulez la ménager | Test rapide, avec une référence faite une fois pour toutes sur une disquette sacrifiée : au plus 3 écritures du motif par piste, sur 4 à 9 cylindres par tête, 2 de plus quand la forme est adaptée et un contrôle neuf après une reprise avec un terme de centre, au lieu de 4 à 8 passes. |
| Aucune calibration complète n'existe pour ce type d'image et ce lecteur | Le test rapide refuse d'écrire : faites d'abord la référence, sur une disquette sacrifiée en bon état (étape 1 du pas à pas). |
| Une disquette s'écarte nettement de la référence, ou vous voulez la courbe la plus juste pour une disquette précise | [Mesure complète de cette disquette](#la-mesure-complète-de-cette-disquette), en écriture lente : 26 à 31 min, tous les cylindres, sans modifier la référence. |
| Vous alternez deux lecteurs | Possible depuis la 12.10 : chaque lecteur a sa propre référence, à faire une fois pour lui (voir « Courbes par lecteur »). |
| Vous écrivez pour un lecteur cible | Depuis la 12.11, le test rapide mesure la disquette avec le lecteur qui écrit, juste avant l'écriture lancée par « ÉCRIRE LA DISQUETTE » ou la Bibliothèque ; le facteur par cylindre de la calibration croisée est ensuite appliqué. « Calibrer » seul ne la fait pas : « Calibration rapide seule non proposée pour le lecteur cible 0. Pour mesurer cette disquette avec le lecteur A avant de l'écrire pour le lecteur cible, gardez « Test rapide » (ou cochez « Mesurer la disquette avant l'écriture lente ») et cliquez « ÉCRIRE LA DISQUETTE » : … » (voir « Calibration croisée pour un lecteur cible »). Un lecteur cible sans effet sur l'écriture, avec le profil « Manuel » par exemple, ne change rien au test rapide. |
| Image haute densité | Sans effet : la calibration rapide n'existe pas encore en haute densité. L'image est écrite avec sa courbe haute densité, ou le profil d'origine, sans mesure du niveau. |
| Flux, secteurs durs, TG43, format non calibrable | Sans effet : ces écritures se font sans calibration (voir [Formats et limites](Formats-et-limites)). gw n'applique pas la précompensation à une image flux écrite sans format : elle n'est jamais mesurée, et le journal le dit. |

### Activer le test rapide

Dans l'onglet « Écriture », choisissez « Test rapide : niveau et forme par disquette » dans « Calibration précomp : ». Le choix est enregistré. La case « Mesurer la disquette avant l'écriture … » est alors cochée et verrouillée, et la même règle vaut partout :

- **« ÉCRIRE LA DISQUETTE »**, les écritures « Rapide » et « Soignée » de la page « Écrire » mesurent la disquette avant chaque écriture, rapide ou lente, sur la courbe commune ou sur les courbes par tête ;
- **« Calibrer »** mesure la disquette insérée, sans écrire d'image ;
- **la restauration** mesure la disquette de destination en copie secteur, avec ou sans ce choix (voir « Pendant une restauration » ci-dessous).

Il n'y a pas de mesure quand l'image ne recouvrirait pas tout le motif de test : image à une seule face, champ « Pistes : » avec `c=`, `h=` ou `step=`. Il n'y en a pas non plus avec un profil autre que « Auto (selon image) », ou la case « Précompensation (--precomp) : » décochée. Le journal en donne chaque fois la raison.

Au « Test rapide », la mesure ne se fait jamais sur l'image : avec « sur l'image à écrire » dans la liste « Mesure : », c'est la calibration rapide au motif ; avec « complète, au motif », une écriture lente reçoit la mesure complète de cette disquette. Dans le premier cas, le journal le rappelle : `Test rapide : mesure au motif (calibration rapide) ; la mesure sur l'image ne se fait qu'en test standard ou fin, avec la case « Mesurer la disquette avant l'écriture lente ».` Le facteur du lecteur s'applique ensuite à la courbe mesurée (voir « Le facteur du lecteur »).

La carte « Calibrer le lecteur » de l'Accueil propose aussi la calibration rapide, sans changer ce choix (voir « Calibrer depuis l'Accueil »).

**Sans référence utilisable**, le test rapide refuse d'écrire depuis « ÉCRIRE LA DISQUETTE » ou la Bibliothèque : rien n'est écrit ni calibré sur la disquette à écrire. C'est le cas sans calibration complète de la famille de l'image, avec une référence mesurée sur un autre lecteur ou sur le contenu d'une image, ancienne, ou couvrant plus de 4 cylindres de moins que l'image. Le message dit :

```
Écriture refusée : le test rapide n'a pas de référence utilisable pour cette image (…). Rien n'a été écrit.
```

Il explique ensuite que le test rapide part d'une calibration complète faite au préalable sur une disquette sacrifiée, et propose « Afficher maintenant l'Accueil et sa carte « Calibrer le lecteur » ? ». « Oui » affiche l'Accueil : faites-y la référence (étape 1 du pas à pas).

**Un profil pour une seule disquette.** Le profil obtenu est placé dans les champs de précompensation, sans être enregistré comme profil de la famille. « Profil précomp. : » passe à « Auto (selon image) » : le profil de la référence revient au prochain changement d'image, de format, de profil ou de la case « Écriture lente ». Après une écriture depuis la Bibliothèque, il revient dès la fin de l'écriture, contrôle compris. Après « Calibrer », le profil décalé reste dans les champs : écrivez la disquette mesurée avec « ÉCRIRE LA DISQUETTE », sans changer d'image ni de format.

### Pas à pas : de la référence à chaque disquette

1. **Faites la référence, une fois.** Insérez une disquette sacrifiée en bon état, de la marque et du type de vos disquettes habituelles. Depuis la carte « Calibrer le lecteur », choisissez le type de disquette et « Test fin (calibration complète, tous les cylindres) … », avec « Une courbe par tête (écriture lente et restauration) » si vous écrivez en écriture lente ou si vous restaurez. Depuis l'onglet « Écriture », choisissez plutôt une image du type à écrire, cochez « Écriture lente » dans les mêmes cas, choisissez « Test fin : tous les cylindres », puis cliquez sur « Calibrer ». Une référence en test standard est acceptée, mais le journal conseille le test fin.
2. **Choisissez « Test rapide : niveau et forme par disquette »** dans « Calibration précomp : ».
3. **Pour chaque disquette**, sélectionnez l'image dans la page « Bibliothèque » et cliquez sur « Écrire sur disquette ». Insérez la disquette à écrire, jamais une disquette sacrifiée, choisissez « Soignée » ou « Rapide » dans la page « Écrire », puis cliquez sur « ÉCRIRE LA DISQUETTE ».
4. La fenêtre d'avertissement de la calibration rapide s'ouvre. En écriture lente, choisissez ou saisissez la marque dans « Marque de la disquette insérée : » ; la dernière marque choisie est proposée par défaut. Cliquez sur « Lancer la calibration » : la fenêtre attend votre clic. En écriture sans surveillance, la mesure démarre seule au bout de 120 secondes sur la disquette insérée ; saisir ou choisir une marque arrête ce compte à rebours. « Annuler » n'écrit rien.
5. Suivez la progression sous la ligne de calibration, par exemple `Calibration rapide : 0 %, reste environ … (passe 1/2, niveau +6 ns, écriture)`. La mesure prend 1 à 3 passes, 2 en général, 3 quand la forme est adaptée. Avant une écriture lente, le préchauffage du lecteur la précède (voir « Le préchauffage du lecteur »).
6. Selon le résultat :
   - `Calibration rapide terminée en … : niveau …, forme conforme.`, ou `… forme approximative.` : l'image est écrite aussitôt, sauf autre réserve ;
   - `… forme adaptée à cette disquette.` : la fenêtre « Courbe adaptée à cette disquette » s'ouvre en général d'abord. Elle montre la courbe adaptée, sous le texte « La calibration rapide a adapté la courbe à cette disquette : », et propose « Mémoriser cette forme pour la marque : ». « Écrire l'image » est le bouton principal ;
   - `… forme NON CONFORME.` ou `… forme non vérifiée (…)` : la fenêtre de décision s'ouvre (voir « Résultat douteux : la fenêtre de décision »).

![La fenêtre Courbe adaptée à cette disquette, avec le champ de la marque](images/courbe-adaptee.png)

*La fenêtre « Courbe adaptée à cette disquette » avant une écriture lente, pour une disquette au besoin plus fort vers le centre (autre type de disquette ou usure, non distingués) : courbes de la référence en traits pleins, courbes adaptées en tirets, mesures en losanges, et « Mémoriser cette forme pour la marque : » prérempli avec la marque choisie dans l'avertissement (gw simulé).*

Pour la disquette suivante, reprenez à l'étape 3 : la référence est réutilisée, la disquette est mesurée de nouveau.

### La fenêtre d'avertissement et ce qui est écrit

La fenêtre indique la référence reprise, l'image ou le type de disquette, les cylindres mesurés, les 2 cylindres de contrôle et la durée estimée, par exemple « 3 à 5 min » : 2 passes en général, 3 quand la forme est adaptée, préchauffage compris s'il a lieu. Ses boutons sont ceux de la calibration complète, comme son compte à rebours en écriture sans surveillance. Elle n'a pas de case de disquette sacrifiée. Avant une écriture, elle le rappelle : « N'insérez pas de disquette sacrifiée. » Après « Calibrer », elle vous demande d'insérer la disquette que vous allez écrire : aucune image n'est écrite, et le profil obtenu ne vaut que pour elle.

Seuls les cylindres de mesure sont écrits, sur les deux faces : 6 cylindres de niveau (4 ou 5 si la référence n'en offre pas davantage), plus 2 témoins si la référence a une marche nette et 1 si elle atteint en fin de disquette le plafond de son calcul. Ce plafond est la borne enregistrée avec la courbe : 300 ns pour une courbe conservée d'un calcul antérieur, sinon la borne en vigueur lors de sa calibration, 400 ns par défaut. Le témoin mesure alors le besoin réel de cette fin de disquette, jusqu'à la borne actuelle. Cela fait 4 à 9 cylindres par tête, plus les 2 cylindres de contrôle quand la forme est adaptée, et un contrôle neuf après une reprise avec un terme de centre : l'avertissement n'annonce que les 2 cylindres de contrôle. Chaque piste reçoit le motif 3 fois au plus. Aucune autre piste n'est touchée avant l'écriture de l'image, qui remplace ensuite le motif.

### La mémoire par marque de disquette

En écriture lente, l'avertissement de la calibration rapide propose « Marque de la disquette insérée : ». C'est un nom libre : marque, année ou lot, par exemple « TDK 1994 ». La liste propose les marques déjà mesurées sur ce lecteur, avec leur date (« … - mémorisée le … »), et « (non précisée) ». Une marque mémorisée avec une référence précédente est proposée « … - à remesurer (référence du lecteur changée) ».

![L'avertissement de la calibration rapide avec la marque de la disquette](images/calibration-rapide-marque.png)

*L'avertissement de la calibration rapide avant une écriture lente : cylindres mesurés, 2 cylindres de contrôle si la forme est adaptée, et « Marque de la disquette insérée : » avec la dernière marque choisie (gw simulé).*

- **Point de départ.** Une marque mémorisée avec la référence actuelle sert de point de départ : sa forme et son niveau. La mesure reste faite sur la disquette insérée : souvent, la forme de la marque se confirme dès la première passe, ce qui économise une passe. Le journal l'annonce : « Point de départ : forme mémorisée pour la marque « … » (niveau … ns, échelle … %, pente … ns de c0 à c… ; … mesure(s), dernière le …). ».
- **Mémoriser.** Après une courbe adaptée et vérifiée, la fenêtre « Courbe adaptée à cette disquette » propose « Mémoriser cette forme pour la marque : », prérempli avec la marque choisie dans l'avertissement. Validez par « Écrire l'image » (ou « Conserver le niveau » après « Calibrer ») : la forme est enregistrée pour cette marque. Laissez le champ vide pour ne rien mémoriser.
- **Mise à jour automatique.** Une marque déjà mémorisée est mise à jour à chaque mesure, seulement si la disquette lui ressemble. Sinon, le journal le dit et conseille : « Forme non mémorisée pour la marque « … » : cette disquette s'en écarte (…). Si elle est d'une autre marque, choisissez celle-ci, ou « (non précisée) », dans l'avertissement de la prochaine calibration rapide. ».
- **Disquette fatiguée.** Avec une marque mémorisée, l'alerte de fatigue compare la disquette aux mesures de cette marque : « Cette disquette demande … ns de plus que la marque « … » (médiane de … mesures) : disquette probablement fatiguée, l'écriture y sera moins sûre. ».
- **Nouvelle référence.** Après une nouvelle calibration complète, les marques mémorisées avec l'ancienne référence ne servent plus de point de départ : elles sont « à remesurer », et le journal le signale. « Effacer les calibrations » efface toute la mémoire par marque.
- **Courbe complète d'une marque.** Après une [mesure complète de cette disquette](#la-mesure-complète-de-cette-disquette), la marque retient la courbe complète de chaque tête sans réserve, quand sa forme ne s'explique pas par un niveau, une échelle et une pente ; sinon, elle retient cette forme, comme ci-dessus. La liste de l'avertissement la propose « … - courbe complète mémorisée le … ». Une telle courbe ne sert qu'avec le même lecteur, la même référence et le même calcul de calibration : une courbe d'un autre calcul est proposée « … - à remesurer (calcul de calibration changé) ».
- **Départ de la courbe.** Une calibration rapide de cette marque part alors de sa courbe : « Point de départ : courbe complète mémorisée pour la marque « … » le … (niveau … ns ; … mesure(s), dernière le …). ». Le niveau mesuré s'y ajoute, et la mesure reste faite sur la disquette insérée.
- **Disquette différente de la marque.** Si, dès la première passe, la disquette ne ressemble pas à cette courbe (adaptation déclenchée, forme non conforme, ou niveau très éloigné de celui de la marque), la calibration s'arrête : « Cette disquette ne ressemble pas à la courbe de la marque « … » (…) : calibration arrêtée après la passe 1. ». La fenêtre « Disquette différente de la marque » propose alors « Calibration rapide sur la référence », sans la marque, « Mesure complète de cette disquette (environ … min) » avant une écriture lente hors restauration, ou « Fermer », qui interrompt la calibration sans rien écrire de plus.

Une version 12.7 ignore la mémoire par marque, et l'efface à son prochain enregistrement. Le contenu de cette mémoire est décrit dans [Configuration et fichiers](Configuration-et-fichiers#mémoire-par-marque-levelbrands).

### Quand la forme ne peut pas être adaptée

Quand la forme de la disquette ne correspond pas à la référence et n'a pas pu être adaptée, la fenêtre de décision propose « Calibration complète », en plus d'« Écrire l'image » et « Arrêter ». C'est le seul cas où elle la propose : jamais pour un plafond, une courbe « à surveiller » ou une réserve. Elle ne la propose pas pendant une restauration.

Avant une écriture lente, hors restauration, elle propose à la place « Mesure complète de cette disquette (environ … min) » : la disquette à écrire est mesurée sur tous ses cylindres, et la référence du lecteur reste en place, au lieu d'être remplacée par une disquette d'un autre type (voir « La mesure complète de cette disquette »). La suite de cette section vaut pour les autres cas : écriture rapide, ou « Calibrer ».

« Calibration complète » ouvre la fenêtre « Calibration complète sur une disquette sacrifiée ». Elle explique que la calibration complète mesure de nouveau le lecteur et remplace la référence de forme, utilisée ensuite pour toutes vos disquettes, et qu'une sauvegarde de la configuration est faite avant. Elle n'a **pas de compte à rebours** : « Pas de démarrage automatique : cochez la case, puis cliquez sur « Lancer la calibration complète ». »

![La fenêtre Calibration complète sur une disquette sacrifiée](images/calibration-complete-sacrifiee.png)

*La fenêtre « Calibration complète sur une disquette sacrifiée » : pas de compte à rebours, et « Lancer la calibration complète » grisé tant que la case n'est pas cochée (gw simulé).*

1. Retirez la disquette à écrire et insérez une disquette sacrifiée, de la marque de vos disquettes habituelles.
2. Cochez « J'ai retiré la disquette à écrire et inséré une disquette sacrifiée, de la marque de mes disquettes habituelles : elle deviendra la référence du lecteur ». « Lancer la calibration complète » ne s'active qu'une fois la case cochée.
3. Cliquez sur « Lancer la calibration complète ». À la fin, la disquette à écrire vous est redemandée, puis mesurée, et l'image est écrite.

« Fermer » ne lance rien, et rien de plus n'est écrit. Votre réponse est notée au journal.

### Avec le bouton « Calibrer »

- **Référence utilisable** : la disquette insérée est mesurée, puis la fenêtre « Courbe » s'ouvre avec la courbe décalée ou adaptée, après la fenêtre de décision si le résultat est douteux.
- **Pas de référence utilisable**, ou référence plus courte que l'image de plus de 4 cylindres : la fenêtre « Calibration rapide impossible » en donne la raison et propose une calibration complète en test fin. « Calibration complète » la lance, après son avertissement habituel ; « Fermer » ne fait rien.
- **Autre image hors du domaine de la référence** : un message l'indique, et rien n'est mesuré.

Une image hors du domaine de la référence, par sa géométrie ou sa densité, est écrite depuis la Bibliothèque avec la courbe du lecteur, sans mesure (`Calibration rapide non applicable à cette image : …`). Pour mesurer ce type d'image, faites une référence avec une image du même type.

### Pendant une restauration

En copie secteur, la restauration mesure la disquette de destination dès qu'elle n'est pas l'original, quels que soient le test choisi et la case « Mesurer la disquette avant l'écriture lente : … » :

- **une calibration existe** : elle n'est jamais refaite. La disquette de destination est mesurée, chaque tête, juste avant l'écriture, forme comprise. La fenêtre de décision, si elle s'ouvre, propose seulement « Écrire l'image » et « Arrêter » : jamais de calibration complète pendant une restauration ;
- **aucune calibration n'existe** : la restauration calibre chaque tête en test fin, comme d'habitude. Sur une disquette sacrifiée, la destination est ensuite mesurée, une fois remise et vérifiée. Sur la disquette de destination elle-même, l'image est écrite aussitôt ;
- **la calibration existante ne peut pas servir de référence**, par exemple mesurée sur un autre lecteur : l'image est écrite avec cette calibration, sans mesure, et le journal en donne la raison ;
- **la disquette est identique à l'original**, écrasée à votre demande par « Écraser quand même » : elle n'est pas mesurée, et le journal en donne la raison.

La mesure suit la liste « Mesure : » de l'onglet « Écriture » : avec « complète, au motif (26 à 31 min) », la destination reçoit une [mesure complète](#la-mesure-complète-de-cette-disquette) au lieu de la calibration rapide. Avec « sur l'image à écrire », le choix par défaut, elle reçoit la calibration rapide : la mesure sur l'image ne se fait pas en restauration, et le journal le dit (`Restauration : destination mesurée au motif (calibration rapide) ; la mesure sur l'image ne se fait pas en restauration.`). Le facteur du lecteur s'applique ensuite à la copie (voir « Le facteur du lecteur »). En copie exacte du flux, la destination n'est jamais mesurée : gw écrit le flux tel quel, sans précompensation.

Le détail de l'étape « Calibrer le lecteur si nécessaire » et du rapport est dans [Restaurer une disquette](Restaurer-une-disquette).

### Avant chaque écriture lente, sans le test rapide

Avec « Test standard : 1 cylindre sur 10 » ou « Test fin : tous les cylindres » dans « Calibration précomp : », la case « Mesurer la disquette avant l'écriture lente (…) » fait mesurer la disquette avant une écriture lente. Elle vaut pour « ÉCRIRE LA DISQUETTE » et l'écriture « Soignée » de la page « Écrire » ; la restauration mesure sa destination même sans elle. Elle est cochée par défaut. Avec « sur l'image à écrire », le choix par défaut de la liste « Mesure : », c'est la [mesure sur l'image](#la-mesure-sur-limage-à-écrire). Avec « rapide, au motif », ou quand l'image ne se prête pas à la mesure sur l'image, la case fait la même mesure qu'au test rapide, forme comprise. Le texte de la case suit la liste : « … : précompensation mesurée sur l'image (environ 12 min) » avec « sur l'image à écrire », « … : niveau de précompensation et état de la surface (environ 1 min) » avec « rapide, au motif ». Cette mesure au motif diffère du test rapide sur trois points :

- sans référence utilisable, elle ne refuse rien : l'image est écrite avec la courbe du lecteur, ou avec le profil d'origine s'il n'en a aucune, et le journal en donne la raison ;
- avant l'écriture, un défaut grossier de la disquette à écrire ouvre la fenêtre « Disquette à écrire défectueuse » ;
- elle ne s'applique qu'à l'écriture lente.

Elle ne s'applique ni à la haute densité, ni à une image qui ne recouvrirait pas les cylindres mesurés. Avec « Test rapide : niveau et forme par disquette », la case est cochée et verrouillée. Sous la case, la liste « Mesure : » choisit, pour une écriture lente, entre « sur l'image à écrire (environ 12 min) », « rapide, au motif (1 à 2 min) » et « complète, au motif (26 à 31 min) » : voir « La mesure sur l'image à écrire » et « La mesure complète de cette disquette ». Voir [La mesure de la disquette avant l'écriture](Écriture-lente#la-mesure-de-la-disquette-avant-lécriture).

### Ce que montre la fenêtre « Courbe »

Après une calibration rapide, la fenêtre « Courbe » superpose à la courbe de référence la courbe de la dernière disquette mesurée avec elle : décalée de son niveau, ou adaptée à sa forme.

![Fenêtre Courbe avec le niveau de la dernière disquette et la tendance lissée](images/courbe-niveau.png)

*La fenêtre « Courbe » après une calibration rapide : courbe décalée en tirets, mesures du niveau en losanges, case « Tendance lissée » cochée (gw simulé).*

La légende donne le niveau, son incertitude et le verdict de forme. « FORME NON CONFORME » s'affiche en rouge à côté du titre si la forme ne correspond pas à la référence. Le tableau commence par une section « Dernière calibration rapide », avec une ligne par cylindre mesuré. Après une nouvelle calibration complète, la courbe s'affiche sans niveau jusqu'à la prochaine calibration rapide. La fenêtre a un bouton « Fermer » ; la touche Échap la ferme aussi.

### Historique des niveaux

Pour chaque référence, l'application garde les 10 derniers niveaux vérifiés dont la forme était conforme ou approximative. Cet historique sert de point de départ à la mesure suivante, ce qui économise souvent une passe. Il permet aussi deux alertes dans le journal :

- `Cette disquette demande … ns de plus que la médiane des … dernières disquettes mesurées avec cette référence : support probablement fatigué, l'écriture y sera moins sûre.` Ne recalibrez pas : c'est cette disquette qui pose problème. Pour une image importante, préférez une autre disquette. Avec une marque mémorisée, l'alerte compare plutôt aux mesures de cette marque. Pour une disquette de forme non conforme, sans marque, la ligne devient : `Cette disquette demande … ns de plus que la médiane des … dernières disquettes mesurées avec cette référence, avec une forme différente : autre type de disquette ou usure, non distingués.`
- `Les … dernières disquettes s'écartent toutes de la référence dans le même sens (de … à … ns) : la référence a peut-être été mesurée sur une disquette atypique. …` Refaites la référence (étape 1 du pas à pas).

Une nouvelle calibration complète abandonne l'historique de la référence qu'elle remplace : `Nouvelle référence de forme (…) : les niveaux mesurés avec la précédente sont abandonnés.` « Effacer les calibrations » l'efface aussi.

### Limites

- **Une hypothèse à confirmer.** La ligne `Forme comparée à la calibration précédente …` des calibrations complètes permet de vérifier sur votre lecteur que la forme ne change pas d'une disquette à l'autre de même marque.
- **La forme vient d'abord de la référence.** Un défaut de la référence se retrouve dans le profil de chaque disquette : faites-la en test fin, sur une disquette sacrifiée en bon état, de la marque de vos disquettes habituelles.
- **Une forme simple.** L'adaptation corrige un niveau, une échelle, une pente et, vers le centre, un terme de centre. Une disquette dont le besoin varie autrement n'est pas corrigée, mais signalée. Un petit défaut localisé de 20 à 25 ns au cylindre 2 peut rester masqué : le contrôle après écriture imposé sert de parade.
- **Un lecteur reconnu à sa lettre.** Chaque lecteur a sa propre référence, rangée sous sa lettre : en alternant deux lecteurs, le test rapide prend celle du lecteur qui écrit, et refuse d'écrire tant que ce lecteur n'a pas la sienne. Un autre lecteur branché sous la même lettre n'est repéré que par le contrôle de forme.
- **Calcul inchangé.** La calibration rapide adaptative ne change pas le calcul des calibrations complètes : vos courbes restent valables.

## La mesure complète de cette disquette

### Principe

La calibration rapide mesure 4 à 9 cylindres par tête et en déduit la courbe de la disquette à partir de la référence du lecteur. Pour une disquette qui s'en écarte nettement, ou pour obtenir la courbe la plus juste d'une disquette précise, la **mesure complète de cette disquette** mesure la précompensation de la disquette à écrire sur **tous ses cylindres**, une courbe par tête, comme une calibration complète en test fin. L'image est ensuite écrite avec cette courbe.

**La référence du lecteur n'est pas modifiée.** Aucune courbe du lecteur n'est remplacée, aucune copie de la configuration n'est faite, et les niveaux mesurés et la mémoire par marque des autres disquettes restent en place. La courbe obtenue ne sert qu'à cette écriture : à la fin de l'écriture, contrôle compris, les champs de précompensation reprennent le profil de la référence. Si vous nommez la marque de la disquette, sa courbe est mémorisée pour cette marque (voir « La mémoire par marque de disquette »). Depuis la version 12.8.1, le facteur du lecteur s'applique aussi à cette courbe ; tant qu'il vaut 1, elle est écrite telle quelle (voir « Le facteur du lecteur »).

La mesure dure 26 à 31 minutes, effacement des pistes compris, préchauffage compris s'il a lieu, et davantage quand des cylindres demandent plus de 300 ns ou restent non convergés (voir « Au-delà de 300 ns et jusqu'à la convergence ») : l'avertissement annonce ce maximum. Elle écrit le motif de test plusieurs fois sur tous les cylindres, avant l'image, 10 fois par piste au plus : elle use davantage la disquette qu'une calibration rapide.

### Où la lancer

- **Liste « Mesure : » de l'onglet « Écriture ».** Sous la case « Mesurer la disquette avant l'écriture lente : … », la liste propose « sur l'image à écrire (environ 12 min) », le choix par défaut (voir « La mesure sur l'image à écrire »), « rapide, au motif (1 à 2 min) » et « complète, au motif (26 à 31 min) ». Avec « complète, au motif », chaque écriture lente mesurée, depuis « ÉCRIRE LA DISQUETTE » ou l'écriture « Soignée » de la page « Écrire », commence par la mesure complète. Le choix est enregistré. La liste n'est active qu'avec « Écriture lente » et une disquette mesurée. Avant une écriture rapide, la calibration rapide reste la règle : « Mesure complète de cette disquette réservée à l'écriture lente (une courbe par tête) : calibration rapide avant cette écriture rapide. ».
- **Fenêtre de décision de la calibration rapide.** Avant une écriture lente, quand la disquette s'écarte nettement de la référence, le bouton « Mesure complète de cette disquette (environ … min) » remplace « Calibration complète » (voir « Les boutons et leur effet »). Le journal note : « Mesure complète de cette disquette demandée : le résultat de la calibration rapide n'est pas conservé. ».
- **Fenêtre « Disquette différente de la marque ».** Quand une disquette ne ressemble pas à la courbe complète de sa marque (voir « La mémoire par marque de disquette »).
- **Restauration.** En copie secteur, la disquette de destination suit la liste « Mesure : » : « Restauration : disquette de destination mesurée sur tous ses cylindres (mesure complète de cette disquette, liste « Mesure » de l'onglet Écriture), la calibration du lecteur n'est pas refaite. ». Les boutons des deux fenêtres ci-dessus n'y sont pas proposés.

La mesure complète demande l'écriture lente et, hors restauration, des courbes par tête à jour pour ce lecteur, qui servent de référence. Sans elles, la disquette n'est pas mesurée, comme avec la calibration rapide, et le journal en donne la raison (voir [Règles de la mesure de la disquette](Écriture-lente#règles-de-la-mesure-de-la-disquette)). Elle n'existe pas en haute densité, ni pour une image flux, jamais mesurée.

### L'avertissement

La fenêtre « Calibration precomp » s'ouvre, avec le bandeau « Mesure complète de cette disquette ». Son texte commence par « Mesure complète de cette disquette sur le lecteur … : la précompensation est mesurée sur ses … cylindres (2 faces), environ … min (… min au plus si des cylindres demandent plus de 300 ns ou restent non convergés), puis l'image est écrite. La référence du lecteur n'est pas modifiée. La courbe obtenue est mémorisée pour la marque choisie ci-dessous ; sans marque, elle ne sert qu'à cette écriture. », puis rappelle l'usure du support : 5 passes prévues, « jusqu'à 10 si la courbe demande un encadrement, une mesure directe au-delà de 300 ns ou de nouveaux essais des cylindres non convergés ». Le maximum compte, en plus de la durée estimée, l'encadrement, la mesure directe et les 3 nouveaux essais, chacun borné par une passe sur tous les cylindres : il est pessimiste.

1. Choisissez ou saisissez la marque dans « Marque de la disquette insérée : ». La liste est celle de la calibration rapide ; « (non précisée) » ne mémorise rien. Depuis la fenêtre « Disquette différente de la marque », le champ part vide : cette disquette ne ressemble pas à la marque choisie.
2. Cochez « Cette disquette sera effacée, puis l'image y sera écrite. ». Le bouton « Lancer la mesure complète » ne s'active qu'une fois la case cochée.
3. Cliquez sur « Lancer la mesure complète ». Il n'y a pas de compte à rebours. « Fermer » ne lance rien : `Écriture annulée : la mesure complète de cette disquette n'a pas été lancée.`

La progression s'affiche sous la ligne de calibration, par exemple `Mesure complète de cette disquette : 40 %, reste environ 12 min (passe 3/5, …)`.

### Ce que dit le journal

```
=== Mesure complète de cette disquette : lecteur A, image … (Standard 2 us, test fin, tous les cylindres) ; référence du lecteur inchangée ===
Marque de la disquette insérée : « … ».
Borne de la courbe de cette disquette : 493 ns, le quart de la cellule de l'image (1973 ns), 500 ns au plus ; au-delà de 400 ns, contrôle après écriture imposé.
…
[tête 0] Écart de cette disquette à la référence du lecteur (…) : +15 ns en moyenne (de +14 à +16 ns).
…
Mesure complète de cette disquette : courbe appliquée à cette écriture ; référence du lecteur inchangée.
[tête 0] Calibration terminée : profil Standard 2 us = …
…
[tête 1] Courbe complète mémorisée pour la marque « … » (80 cylindres ; écarts isolés exclus : aucun).
Mesure complète de cette disquette terminée : écriture de l'image avec la courbe de cette disquette.
```

La ligne « Écart de cette disquette à la référence du lecteur » compare chaque tête à la référence utilisée par la mesure, avec sa date. Les diagnostics du support de calibration, propres aux calibrations complètes sur une disquette sacrifiée, n'y figurent pas. Une tête dont la forme s'explique par un niveau, une échelle et une pente est mémorisée par cette forme : « Forme mémorisée pour la marque « … » : … ». Sans marque : « Mesure complète de cette disquette sans marque : la courbe ne sert qu'à cette écriture, rien n'est mémorisé. ».

### Au-delà de 300 ns et jusqu'à la convergence

Les passes de mesure s'arrêtent à 300 ns, le plafond des passes de mesure. **Un cylindre dont le besoin dépasse 300 ns est mesuré directement autour de son besoin** : après l'encadrement, une passe de mesure directe l'écrit à son besoin estimé, au plus à la borne de la disquette (le quart de la cellule de l'image, 500 ns au plus), et son zéro est recalculé par la corde des deux écritures les plus proches, au lieu d'être déduit par extrapolation. Une disquette dont la réponse s'aplatit quand le besoin monte n'est ainsi plus sous-compensée vers le centre du disque.

Les vérifications reprennent ensuite jusqu'à la convergence, avec **3 nouveaux essais au plus** des cylindres non convergés, contre un seul pour une calibration complète du lecteur. Elles s'arrêtent dès que tous les cylindres sont dans la tolérance, ou quand un nouvel essai ne peut plus progresser : correction sans effet au nouvel essai précédent, ou valeur visée bornée par les cylindres vérifiés voisins. Un cylindre encore sous-compensé à 470 ns reste en réserve « plafond atteint ». Chaque piste reçoit au plus 11 écritures du motif (10 en haute densité, sans conditionnement) : le conditionnement du lecteur, 3 passes de mesure, l'encadrement, la mesure directe, 2 vérifications et 3 nouveaux essais. La disquette mesurée étant celle à écrire, réécrite ensuite par l'image, aucune disquette sacrifiée n'est à épargner. La calibration complète du lecteur et son calcul ne changent pas.

Le journal donne une ligne par passe de plus, par exemple (valeurs d'exemple) :

```
Durée estimée de la mesure : environ 29 min ; 54 min au plus avec la mesure directe des cylindres dont le besoin dépasse 300 ns et 3 nouveaux essais au plus des cylindres non convergés.
Écritures du motif de test par piste : 11 au plus (conditionnement du lecteur, 3 passes de mesure, encadrement, mesure directe, 2 vérifications, 3 nouveaux essais). …
Mesure complète : passe de mesure directe des cylindres 69-81, besoin estimé au-delà de 300 ns (plafond des passes de mesure), écrits à leur estimation, au plus 493 ns : precomp [tête 0] 81=309 ; [tête 1] 69=313:…:79=436:80=462:81=470
[tête 1] Mesure directe : zéro recalculé par la corde des deux écritures les plus proches (valeur écrite -> décalage, ns) : … c79 300 -> +135,5 et 436 -> +18,3 : 457 ns … 
Mesure complète : nouvel essai automatique 1/3 des cylindres non convergés (vérification 3), valeurs écrites (ns, avant -> après) : [tête 1] c76 441 -> 459
Mesure complète : nombre maximal de nouveaux essais atteint (3) ; cylindres encore non convergés : [tête 0] 81.
```

Dans la ligne de la mesure directe, « prolongé » signale un cylindre encore sous-compensé à son estimation, dont le zéro est prolongé sur la même corde, et « borné » un besoin au-delà de la borne de la disquette. Au bilan, la ligne « Besoin au-delà de 300 ns, plafond des passes de mesure, aux cylindres … » précise les cylindres « mesurée directement autour du besoin ».

### Au-delà de 400 ns

Comme la courbe adaptée de la calibration rapide, la courbe de cette disquette peut monter jusqu'au quart de la cellule de la piste écrite, 500 ns au plus, quand son besoin dépasse 400 ns, ou la borne precompMaxNs si vous l'avez réglée plus haut. Au début de la mesure, le journal annonce cette borne, par exemple « Borne de la courbe de cette disquette : 493 ns, le quart de la cellule de l'image (1973 ns), 500 ns au plus » ; pour un IPF ou un HFE dont une piste est plus longue que les autres, il précise « le quart de la cellule de la piste la plus longue de l'image ». Une borne réglée sous 400 ns est respectée. Le journal le dit : « Courbe de cette disquette au-delà de … ns aux cylindres … (jusqu'à … ns) : plafond porté à … ns pour cette disquette seulement ; contrôle après écriture imposé. ». C'est une réserve d'information de la fenêtre de décision, qui n'empêche pas la mémoire de la marque, et toutes les pistes sont contrôlées après l'écriture. La référence du lecteur reste bornée par precompMaxNs.

### Résultat douteux

Une réserve, par exemple des cylindres non convergés, ouvre la fenêtre de décision : « Écrire l'image » ou « Arrêter » (voir « Les boutons et leur effet »). Elle ne propose ni « Refaire sur une autre disquette », ni « Calibration complète ». « Arrêter », la croix ou Échap n'écrivent pas l'image et ne conservent rien : « Mesure complète de cette disquette abandonnée à votre demande : courbe non conservée ; la référence du lecteur, inchangée, reste en place. ». Une tête avec une réserve, autre que la courbe au-delà de 400 ns, n'est pas mémorisée pour la marque.

Un défaut grossier de la surface à la première passe ouvre la fenêtre « Disquette à écrire défectueuse » : « Écrire quand même : la mesure complète se poursuit, puis l'image est écrite sur cette disquette. » ou « Arrêter : rien de plus n'est écrit, l'image n'est pas écrite. ». En restauration, elle dit « … puis la copie est écrite sur cette disquette. » et « Arrêter : la restauration s'arrête ; relancez-la avec une autre disquette de destination. ». Une disquette poursuivie malgré ce défaut n'est jamais mémorisée pour la marque.

**Erreur de gw pendant le nouvel essai.** Si gw échoue pendant le [nouvel essai des cylindres non convergés](#le-nouvel-essai-des-cylindres-non-convergés), l'écriture est annulée et la mesure n'est pas conservée : « Mesure complète de cette disquette non conservée : l'écriture a été annulée. Ni la courbe de cette disquette ni la marque ne sont enregistrées ; la référence du lecteur, inchangée, reste en place. ». Les champs de précompensation et la configuration ne changent pas ; une restauration s'arrête. Relancez l'écriture.

### Limites

- **Une disquette à la fois.** La courbe mesurée ne sert qu'à cette écriture ; la disquette suivante est de nouveau mesurée, en partant de la courbe de sa marque si vous l'avez nommée.
- **Usure.** Le motif est écrit sur tous les cylindres de la disquette à écrire, plusieurs fois : préférez la calibration rapide pour vos disquettes habituelles.
- **Au-delà de 400 ns.** Aucune mesure n'a encore demandé plus de 470 ns : entre 471 et 500 ns, la règle du quart de cellule repose sur une simulation du décodage. Le contrôle après écriture en juge, et le journal conseille d'essayer la disquette sur la machine à laquelle elle est destinée.

## La mesure sur l'image à écrire

### Pourquoi mesurer sur l'image

La calibration du lecteur cherche, cylindre par cylindre, la précompensation qui annule le décalage de pic du motif de test : c'est la courbe du lecteur. Les essais menés pour la version 12.8.1 ont montré que cette courbe précompense trop pour de vrais contenus. Le motif de test ressemble peu à une vraie image, et annuler son décalage ne donne pas la meilleure qualité de lecture. Le meilleur réglage dépend en outre du lecteur qui relit la disquette.

Avant une écriture lente, la **mesure sur l'image à écrire** juge donc la précompensation sur ce qui sera réellement écrit. Elle garde la forme de la courbe du lecteur et cherche, pour chaque tête, le niveau de cette courbe qui convient à cette disquette : le **facteur**. L'image est ensuite écrite avec la courbe du lecteur multipliée par ce facteur.

La mesure sur l'image ne modifie ni les courbes du lecteur ni le calcul de calibration. Elle a sa propre version, 12.11 depuis la 12.11 (12.9 et 12.8.1 auparavant), enregistrée avec chaque facteur. C'est le choix par défaut de la liste « Mesure : » de l'onglet « Écriture », « sur l'image à écrire (environ 12 min) ».

### Déroulé de la mesure

1. **Cylindres mesurés.** 40 cylindres de l'image, en 8 blocs de 5, sont répartis du bord au centre du disque : 0-4, 10-14, 20-24, 30-34, 45-49, 55-59, 65-69 et 75-79 pour une image de 80 cylindres. Une image de 20 à 39 cylindres est mesurée sur tous ses blocs ; en dessous de 20 cylindres, elle n'est pas mesurée. Les cylindres 80 et au-delà ne le sont jamais.
2. **Trois passes.** Si la case « Effacer avant d'écrire » est cochée, chaque passe commence par effacer ces cylindres en haute fréquence. Elle les écrit ensuite avec le contenu de l'image, tête 0 puis tête 1, avec les options de l'écriture lente, puis les relit sur 3 tours. Depuis la 12.11, ces écritures se font toujours sans la vérification de gw : la relecture qui suit est la mesure elle-même, et la durée annoncée baisse d'environ un quart. D'une passe à l'autre, chaque bloc reçoit les trois niveaux : la courbe entière du lecteur (× 1), puis × 0,6 et × 0,25 par défaut. Deux blocs voisins n'ont jamais le même niveau à une même passe.
3. **Asymétrie et marge relues.** Pour chaque piste relue, l'application mesure son asymétrie signée, celle de la colonne « Asym. » de « Qualité & alignement », et sa [marge de lecture](Glossaire#marge-de-lecture) : de combien les intervalles relus restent éloignés des limites où le décodage MFM les confondrait.
4. **Facteur de chaque tête.** Depuis la 12.11, le facteur se règle sur l'asymétrie : elle suit la précompensation écrite en ligne droite, et le facteur retenu est celui où elle s'annule. La marge de lecture, utilisée jusqu'ici, varie peu autour de son meilleur niveau : sur une disquette qui demandait bien plus que la courbe du lecteur, elle restait plate, et le facteur 1 était écrit. Quand l'asymétrie ne donne pas de résultat assez sûr (trop peu de pistes lisibles à deux niveaux, pente trop faible ou anormale, incertitude trop grande, facteur au-delà de 1,5 fois le plus haut niveau mesuré), la marge décide comme avant, puis, depuis la 12.13, le facteur repris de l'autre tête si elle est mesurée (voir « Le facteur du lecteur »), puis le facteur de la marque, puis 1. Quand l'optimum d'une tête est proche du plus haut niveau mesuré, ou au-delà, une quatrième passe, à un niveau plus élevé, s'ajoute, soit environ 3 minutes de plus.
5. **Écriture de l'image.** L'image entière est écrite avec la courbe du lecteur multipliée par le facteur de chaque tête.

Le journal donne, pour chaque tête, le facteur par l'asymétrie et sa précision, celui de la marge, et celui qui est appliqué, par exemple :

```
[tête 0] Facteur par l'asymétrie : k = 1,40 ± 0,05 (jackknife par zone … ; pente … × 2/cellule, t = … ; … cylindres à 2 niveaux au moins, … pistes ; écart-type résiduel …).
[tête 0] Facteur appliqué : k = 1,40, par l'asymétrie.
```

Il signale un écart de plus de 0,3 entre les deux facteurs (« la marge donnait k = …, écart au-delà de 0,3 »), et dit pourquoi l'asymétrie n'a pas décidé : « Facteur par l'asymétrie non déterminé (…) : la marge décide. » La fin de la mesure ne dit « avec le facteur mesuré » que si les deux têtes écrivent un facteur mesuré sur cette disquette ; sinon elle donne le facteur de chaque tête.

Les pistes qui ne se prêtent pas à la mesure en sont écartées, avec leur raison au journal : pistes absentes de l'image, longues ou protégées d'un IPF, depuis la 12.14 pistes d'un IPF qui n'ont pas la longueur des autres pistes de l'image, pistes vides, de longueur hors norme ou qui ne sont pas du MFM. Chaque piste mesurée reçoit 3 écritures de plus que l'image, 4 avec la quatrième passe. La mesure dure environ 12 minutes, effacement compris, préchauffage du lecteur en plus s'il a lieu. La fenêtre de confirmation, la progression et le journal sont décrits dans [La mesure de la disquette avant l'écriture](Écriture-lente#la-mesure-de-la-disquette-avant-lécriture) ; les critères exacts, dans [Calibration : détails techniques](Calibration-détails-techniques#mesure-sur-limage-à-écrire).

### Le facteur du lecteur

Chaque mesure est enregistrée pour le lecteur qui écrit, la famille d'images (standard ou long track), la tête et, depuis la 12.9, la marque choisie dans la liste « Marque » de la fenêtre « Mesure de la disquette », ou, quand cette fenêtre n'est plus affichée parce que votre choix est retenu (12.12), dans « Marque de la disquette : » de la page « Écrire ». Une écriture sans mesure sur l'image applique ensuite le **facteur du lecteur** pour la marque : la médiane des trois dernières mesures de cette marque pour cette famille et cette tête, ou de celles qui existent. La marque est celle de la fenêtre « Mesure de la disquette » qui précède l'écriture, sinon la dernière marque choisie ; la casse et les espaces aux bords du nom ne comptent pas, et « (non précisée) » est une marque à part. Seules comptent les mesures dont le facteur est déterminé, faites avec la version de mesure 12.11 et le calcul de calibration actuel. Dès qu'une mesure de ce lecteur pour cette marque a son facteur par l'asymétrie, les facteurs donnés par la marge ne comptent plus dans le facteur de la marque. Tant qu'il n'en existe aucune pour la marque, le facteur vaut 1 : la courbe est alors écrite telle quelle. Le facteur d'une autre marque n'est jamais emprunté, et le journal nomme la marque à chaque écriture.

Le facteur du lecteur s'applique :

- quand la case « Mesurer la disquette avant l'écriture lente (…) » est décochée ;
- après « Écrire sans mesure » dans la fenêtre de confirmation de la mesure ;
- au « Test rapide » et en restauration, après la calibration rapide au motif ;
- avec « rapide, au motif » ou « complète, au motif » dans la liste « Mesure : » ;
- en écriture rapide, qui écrit les deux têtes ensemble : c'est alors la moyenne des facteurs des deux têtes, appliquée au profil commun. Un lecteur calibré seulement en écriture lente n'a pas de profil commun calibré : l'écriture rapide écrit alors le profil d'origine, sans facteur.

Il s'applique à la courbe que la version 12.8 aurait écrite : courbe du lecteur, courbe adaptée par la calibration rapide, courbe d'une mesure complète ou courbe mémorisée pour une marque. Une tête que la mesure sur l'image n'a pas pu mesurer, faute de pistes exploitables ou de résultat assez sûr, reçoit aussi le facteur du lecteur, sauf, depuis la 12.13, quand l'autre tête de la même disquette a été mesurée : elle reprend alors le facteur de cette tête, multiplié par le rapport habituel entre les deux têtes du lecteur (médiane de ses 5 dernières mesures à deux têtes mesurées, toutes marques ; rapport 1 tant qu'il en compte moins de 3). Deux disquettes d'une même marque peuvent demander des facteurs du simple au double ; les deux têtes d'un même lecteur, elles, restent proches sur une même disquette. Le journal de la mesure et la ligne de l'écriture disent d'où vient le facteur, par exemple « k 1,62 repris de la tête 0, mesurée sur cette disquette ». Une tête ainsi servie n'est pas tenue pour mesurée : elle ne compte pas dans le facteur de la marque et, pour un lecteur cible, ne recale pas la courbe croisée.

Les facteurs mesurés sont gardés après une nouvelle calibration du lecteur. Si la nouvelle courbe a été faite sur une disquette très différente, refaites quelques mesures sur l'image : la médiane suivra. Un changement du calcul de calibration, comme aux versions 12.8.2, 12.9 et 12.10, ou de la version de mesure, comme à la 12.11, fait exception : les facteurs mesurés avant ne sont plus appliqués. Le journal le rappelle à chaque démarrage, jusqu'à une nouvelle mesure sur l'image de ce lecteur (voir « Calibrations d'un autre calcul »). « Effacer les calibrations » efface les facteurs mesurés, et les écritures reprennent alors le facteur 1 ; « Réinitialiser » les garde. La configuration garde au plus 5 mesures par lecteur, famille, tête et marque, 20 d'un ancien calcul et 80 en tout ; à ce dernier plafond, les trois dernières mesures de chaque marque passent avant les autres.

Pour un lecteur déjà mesuré plusieurs fois, décocher la case fait gagner environ 12 minutes par écriture lente : le facteur du lecteur s'applique, mais l'écriture ne s'adapte plus à chaque disquette.

**Conseil de mesure.** Sur un même lecteur, le meilleur facteur peut varier de 0,2 d'une disquette à l'autre d'une même marque : la médiane de la marque peut alors être loin du facteur de la disquette insérée. Depuis la 12.11, quand une écriture applique le facteur du lecteur pour la marque, sans mesurer la disquette sur l'image, et que les mesures qui donnent ce facteur, deux ou trois, s'étendent de plus de 0,15 pour une tête (de la plus petite à la plus grande, arrondies au centième comme au journal), l'application le dit avant l'écriture :

- la ligne « Ce qui va se passer » le signale, par exemple « médiane du facteur de la marque « (non précisée) » appliquée, mesures dispersées (tête 0 : étendue 0,20 sur 3 mesures) : mesurez plutôt cette disquette sur l'image ». Une phrase trop longue ne perd jamais ce passage : elle le ramène au plus à « mesures de la marque dispersées : », suivi du geste ;
- l'infobulle de la case « Mesurer la disquette avant l'écriture lente (…) » commence par la ligne du journal ;
- le journal de l'écriture l'ajoute après la ligne du facteur :

```
Facteur de la marque « (non précisée) » dispersé sur ce lecteur (tête 0 : étendue 0,20 sur 3 mesures) : la médiane appliquée peut être loin du facteur de cette disquette ; pour mesurer celle-ci au lieu d'appliquer la médiane, cochez « Mesurer la disquette avant l'écriture lente », avec la mesure « sur l'image à écrire ».
```

En écriture lente, chaque tête dispersée est citée avec son étendue et son nombre de mesures ; en écriture rapide, qui applique la moyenne des deux têtes, seule la plus grande étendue. Le geste proposé dépend de l'onglet :

| Écriture | Geste proposé |
|---|---|
| Écriture lente, case « Mesurer la disquette avant l'écriture lente (…) » décochée | Cocher la case, avec la mesure « sur l'image à écrire ». |
| Écriture lente, case cochée, « rapide, au motif » ou « complète, au motif » dans la liste « Mesure : » | Choisir la mesure « sur l'image à écrire ». |
| Écriture rapide | Écrire l'image en écriture lente, case cochée, avec la mesure « sur l'image à écrire ». |
| « Test rapide », écriture lente | Choisir le test standard ou fin dans « Calibration précomp », case cochée, avec la mesure « sur l'image à écrire ». |
| « Test rapide », écriture rapide | Écrire l'image en écriture lente, au test standard ou fin, case cochée, avec la mesure « sur l'image à écrire ». |

En écriture rapide et au « Test rapide », la case est grisée et son infobulle ne s'affiche pas : la ligne « Ce qui va se passer » donne alors seule le geste. Le conseil ne change pas le facteur appliqué. Il ne vient qu'en profil « Auto (selon image) », quand le facteur s'applique, y compris pour une écriture destinée à un lecteur cible avec la courbe propre du lecteur qui écrit. Il ne vient pas quand la mesure sur l'image détermine déjà le facteur de cette écriture (écriture lente, case cochée, mesure « sur l'image à écrire »), ni en restauration, ni pour une image qui ne se prête pas à la mesure sur l'image (voir « Limites de la mesure sur l'image »). En 12.10, seul le journal le disait, à partir d'un écart de 0,2, et jamais au « Test rapide » ni case cochée.

Une image long track écrite avec le facteur 1, faute de toute mesure de la marque sur ce lecteur, donne au journal, aux mêmes conditions et avec le même geste : `Aucun facteur mesuré pour la marque « … » sur ce lecteur : en long track, le meilleur facteur s'écarte souvent de 1 ; pour le mesurer, cochez « Mesurer la disquette avant l'écriture lente », avec la mesure « sur l'image à écrire ».`

### En long track

Sur une image long track, la mesure sur l'image donne en général un facteur sous 1 : la courbe entière d'un lecteur au besoin élevé précompense trop en long track. La courbe du lecteur annule le décalage de pic du motif de test, c'est-à-dire la moyenne de deux contextes dont les zéros diffèrent, les intervalles de 2 cellules entre longs et ceux de 3 cellules entre courts : ce zéro n'est pas celui qui centre les intervalles d'un vrai contenu. Sur le lecteur étudié pour la 12.11 (un lecteur, des images long track, une session de mesures), l'asymétrie forte relue en 12.10 n'était pas un biais de lecture : elle suivait la précompensation écrite, positive au-delà du niveau qui centre les intervalles, et retombait avec le facteur mesuré sur l'image. Dans ces mesures, le score désignait le même niveau d'écriture que la marge de lecture neuf fois sur dix. Le facteur varie d'une disquette à l'autre d'une même marque ; seule une mesure de la disquette suit cet écart, et le journal conseille de la faire (voir « Le facteur du lecteur »). Seul un essai sur la machine d'origine confirme le niveau qui lui convient le mieux.

### Pour un autre lecteur

Le facteur mesuré convient au lecteur qui écrit, puisque c'est lui qui relit les pistes de la mesure. Une disquette destinée à un autre lecteur, par exemple celui d'un Amiga, demande une autre précompensation, que mesure la calibration croisée. Depuis la 12.11, avec un lecteur cible choisi dans l'onglet « Écriture », la disquette est mesurée par le lecteur qui écrit comme pour lui-même, puis sa courbe est multipliée, cylindre par cylindre, par le facteur de la calibration croisée (voir « Calibration croisée pour un lecteur cible »). Le facteur de la disquette se reporte ainsi vers le lecteur cible.

### Limites de la mesure sur l'image

- **Images double densité MFM seulement** : ADF, IPF, HFE, images secteur Amiga, PC et Atari ST. Jamais en haute densité, ni pour une image flux, FM ou GCR, ni pour une image à une seule face.
- **Écriture lente seulement**, la case cochée, en test standard ou fin, avec le profil « Auto (selon image) » et la précompensation cochée. Le « Test rapide » et la restauration gardent la calibration rapide au motif.
- **Champ « Pistes : » vide.** Avec `c=`, `h=` ou `step=`, la disquette n'est pas mesurée, comme en version 12.8. Avec `hswap`, `h0.off` ou `h1.off`, la calibration rapide au motif remplace la mesure sur l'image.
- **Courbe du lecteur.** Il faut une courbe du lecteur qui écrit pour la famille de l'image, par tête ou commune, aussi longue que l'image, et 20 cylindres exploitables au moins par tête. Sinon, la calibration rapide au motif remplace la mesure, avec la raison au journal.
- **Pas de contrôle de surface ni de fenêtre de décision.** Les réserves de la mesure, comme un facteur par l'asymétrie non déterminé, une marge trop plate, un facteur trop incertain ou une tête non mesurée, sont notées au journal, et l'écriture suit sans attendre : facteur par la marge, sinon, depuis la 12.13, facteur repris de l'autre tête si elle est mesurée, sinon facteur mémorisé pour la marque, ou courbe du lecteur telle quelle. Le contrôle après écriture juge ensuite la copie. Sur une disquette à faible réponse, dont l'asymétrie réagit trop peu à la précompensation pour déterminer le facteur, la pente mesurée est gardée depuis la 12.13 : le contrôle d'une écriture pour un lecteur cible calcule avec elle l'asymétrie attendue, et le journal de la mesure le dit.
- **Pistes d'une autre longueur.** Depuis la 12.14, les pistes d'un IPF qui n'ont pas la longueur des autres pistes de l'image, le cylindre 0 de longueur standard d'une image à longues pistes par exemple, ne répondent pas à la précompensation comme les autres : elles sont écartées avant les passes et citées au journal sous « longueur hors norme ». La règle est celle de la [précompensation selon la longueur de chaque piste](Écriture#précompensation-selon-la-longueur-de-chaque-piste-images-ipf), avec la même case de la page « Paramètres », et les courbes du lecteur qui écrit pour les deux familles donnent l'échelle. Une image qui en compte beaucoup peut ne plus garder assez de cylindres : la mesure est alors remplacée par la calibration rapide au motif, avec la raison « trop de pistes exclues de l'image (protégées, longues ou vides) ».
- **Un facteur par tête.** La mesure ajuste le niveau de la courbe du lecteur, pas sa forme.
- **Niveaux provisoires.** Les trois niveaux ont été établis sur un petit nombre de lecteurs et de disquettes. Ils ne se règlent que dans le fichier de configuration (voir [Section write](Configuration-et-fichiers#section-write)).

## Courbes par lecteur

Depuis la version 12.10, chaque courbe est rangée sous le lecteur qui l'a mesurée. Chaque lecteur a donc, pour chaque famille, sa courbe commune et ses courbes par tête. Jusqu'à la 12.9, l'application ne gardait qu'une courbe par famille, quel que soit le lecteur.

Le lecteur est le lecteur qui écrit, choisi dans « Lecteur qui écrit les disquettes : » de la page « Lecteurs » et rappelé dans la pastille du bandeau : une connexion, `A`, `B`, `0`, `1`, `2` ou `3`, ou depuis la 12.11 un lecteur que vous avez nommé dans la page ou la fenêtre « Lecteurs » (voir [Lecteurs](Autres-onglets#lecteurs)). Aucun lecteur ne fournit d'identifiant lisible : l'application range et applique les courbes d'après ce choix, pas d'après le lecteur branché. Un lecteur nommé garde ses courbes quelle que soit sa connexion, et plusieurs lecteurs nommés peuvent partager une connexion. Les calibrations faites sans nom de lecteur restent sous le lecteur sans nom de leur connexion, par exemple « A (sans nom) », comme en 12.10.

Le lecteur qui écrit détermine les courbes utilisées partout : profil « Auto (selon image) » de l'onglet « Écriture », fenêtre « Courbe », carte « Calibrer le lecteur » de l'Accueil, calibration rapide, mesure de la disquette avant l'écriture, contrôle après écriture et restauration. Sa liste est inactive pendant une opération : une opération commencée avec un lecteur se termine avec lui.

- **Un lecteur sans calibration** écrit avec le profil d'origine de la famille, jamais avec la courbe d'un autre lecteur. Avec « Test standard » ou « Test fin », la page « Écrire » le calibre à sa première écriture « Rapide » ou « Soignée » d'une image de la famille ; avec « Test rapide », l'écriture est refusée jusqu'à sa première calibration complète.
- **Changer de lecteur qui écrit**, à la souris ou au clavier, ferme la fenêtre « Courbe », qui montrait les courbes de l'autre lecteur, et met à jour tout ce qui en dépend : ses calibrations, le libellé « Lecteur qui écrit », la case « Mesurer la disquette », la ligne « Ce qui va se passer » et le texte gris sous l'image, qui donne alors la courbe du lecteur choisi, ou le profil d'origine.
- **Calibrer un lecteur** ne remplace que ses courbes ; celles des autres lecteurs ne changent pas. Les niveaux de la calibration rapide et la mémoire par marque restent liés à la date de leur courbe de référence : une courbe d'un autre lecteur ne les reprend pas, et une calibration complète n'abandonne que les niveaux du lecteur calibré. La fenêtre de décision d'une calibration nomme le lecteur enregistré qui reçoit la courbe.
- **« Effacer les calibrations »** efface les courbes de tous les lecteurs, courbes croisées comprises, mais garde vos lecteurs nommés. Sa confirmation liste les courbes avec leur lecteur.
- **Un lecteur remplacé sous la même connexion**, sans nom, reprend les courbes de l'ancien. Donnez plutôt un nom à chacun, ou recalibrez le nouveau (voir [Changer de PC ou de lecteur](Configuration-et-fichiers#changer-de-pc-ou-de-lecteur)).

Avec deux lecteurs, par exemple un lecteur de PC en `A` et le lecteur d'un Amiga en `0`, calibrez chacun : choisissez `A` dans « Lecteur qui écrit les disquettes : » et calibrez-le sur une disquette sacrifiée, puis faites de même avec `0`. Chaque lecteur écrit ensuite avec sa propre courbe. S'ils se branchent tour à tour sur la même connexion, nommez-les d'abord dans la page « Lecteurs », puis choisissez celui qui est branché avant chaque calibration ou écriture. Pour écrire avec l'un une disquette destinée à l'autre, voir « Calibration croisée pour un lecteur cible ».

**Configuration d'une version antérieure.** Au premier démarrage de la 12.10, chaque courbe d'une configuration 12.9 est rangée sous le lecteur qu'elle porte, et le journal le dit, par exemple `Configuration d'une version antérieure : 3 courbe(s) de calibration rangée(s) par lecteur (A).` Si vous aviez calibré deux lecteurs en 12.9, seule la dernière courbe de chaque famille existe : l'autre lecteur est à recalibrer. Une 12.10 relancée après la 12.11 garde les calibrations des lecteurs nommés sans les employer (voir [Configuration et fichiers](Configuration-et-fichiers#lecteurs-drives)).

## Calibration croisée pour un lecteur cible

### Principe

Une disquette écrite par un lecteur se relit souvent mal dans un autre. La courbe propre d'un lecteur donne la précompensation dont il a besoin pour relire ses propres écritures ; le lecteur qui relira la disquette en demande une autre. Dans une mesure du 01/11/2026 sur deux lecteurs de marques différentes, le besoin du lecteur qui relisait valait 4 à 8 fois celui du lecteur qui écrivait, selon le cylindre.

Un exemple : vous écrivez avec un lecteur de PC, branché en `A`, des disquettes qui seront lues dans un Amiga. Le lecteur de l'Amiga est branché sur le même Greaseweazle, en `0`, au moins le temps de la calibration croisée. Le lecteur A écrit le motif de test sur une disquette sacrifiée, le lecteur 0 le relit, et vous déplacez la disquette de l'un à l'autre à chaque demande de l'application. La courbe obtenue, dite croisée et notée « A → 0 », mesure cylindre par cylindre le besoin du lecteur 0 à la relecture des écritures du lecteur A. Elle est enregistrée à part, sous la clé « A>0 », pour les écritures du lecteur A destinées au lecteur 0 ; la courbe propre de chaque lecteur n'est pas modifiée.

Pour l'appliquer, laissez `A` comme lecteur qui écrit et choisissez `0` comme lecteur qui lira : « Les disquettes seront lues par : » de la page « Lecteurs », « La disquette sera lue par : » de la page « Écrire » ou la liste « Lecteur cible : » de l'onglet « Écriture », trois vues d'un même choix (voir [Écrire pour un lecteur cible](Écriture#écrire-pour-un-lecteur-cible)). Depuis la 12.11, l'écriture ne reprend pas la courbe croisée telle quelle : elle mesure la disquette avec le lecteur A, comme pour lui-même, puis reporte l'écart entre cette courbe et la courbe propre du lecteur A sur la courbe croisée, cylindre par cylindre (voir « Écrire avec le facteur par cylindre »). L'écriture n'utilise que le lecteur A : le lecteur 0 peut retourner dans l'Amiga.

Le calcul est celui d'une calibration complète, avec les mêmes passes, les mêmes niveaux et les mêmes vérifications : seul le lecteur qui relit change. Les effacements, les écritures et le préchauffage se font sur le lecteur qui écrit, les relectures sur le lecteur cible. Le juge final reste la relecture par le lecteur cible : relisez les premières disquettes écrites dans l'Amiga, ou mesurez-les dans l'onglet « Qualité & alignement » avec le lecteur cible choisi dans « Lecteur qui écrit les disquettes : » ; cette mesure peut aussi recaler la courbe croisée (voir « Recaler la courbe croisée sur une relecture par le lecteur cible »).

### Quand l'utiliser

- **Disquettes écrites par un lecteur, lues par un autre** : celui d'un Amiga, d'un Atari ST ou d'un autre PC. Le lecteur cible doit pouvoir être branché sur le Greaseweazle, sur une autre connexion que le lecteur qui écrit, le temps de la calibration croisée.
- **Double densité seulement** : familles « Standard 2 us » et « Long track 1,89 us ». La calibration croisée n'existe pas en haute densité, et une écriture haute densité pour un lecteur cible est refusée.
- **Un couple de lecteurs, dans un sens.** « A → 0 » sert aux écritures du lecteur A destinées au lecteur 0, pas l'inverse. Une courbe croisée vaut aussi pour une famille : faites une calibration croisée par famille utilisée.
- **Courbe commune ou courbes par tête**, selon la case « Écriture lente » : cochée, une courbe par tête, qui ne sert qu'à l'écriture lente et à la restauration ; décochée, une courbe commune, qui sert à l'écriture rapide, et à l'écriture lente à défaut de courbes par tête à jour.
- **Le lecteur qui écrit calibré lui aussi.** Le facteur par cylindre se rapporte à sa courbe propre de la même famille. Sans elle, l'écriture reprend la courbe croisée telle quelle, sans mesure de la disquette.
- **Pas pour vos propres relectures.** Pour les disquettes que vous relisez avec le lecteur qui les écrit, gardez « (même lecteur) ».

### Pas à pas : la calibration croisée

Il vous faut les deux lecteurs branchés sur le Greaseweazle et une disquette sacrifiée double densité, du type et si possible de la marque de vos disquettes habituelles, jamais l'original. Restez devant l'écran : la calibration attend chaque échange de disquette.

1. Choisissez le lecteur qui écrit dans la page « Lecteurs », `A` dans l'exemple, et insérez-y la disquette sacrifiée.
2. Dans l'onglet « Écriture », choisissez si vous le souhaitez dans « Image : » une image du type à écrire, par exemple un ADF. Pour sa famille, ses cylindres sont ceux de la calibration. Sans image calibrable dans l'onglet, ou pour l'autre famille, la calibration prend 80 cylindres à la densité de la famille choisie.
3. Réglez la case « Écriture lente » : cochée, une courbe croisée par tête ; décochée, une courbe croisée commune. Choisissez le test dans « Calibration précomp : » : la fenêtre suivante le reprend.
4. Cliquez sur le bouton à icône « Calibrer pour un lecteur cible… », entre « Calibrer » et « Courbe ». Son infobulle donne son nom et rappelle le principe. Depuis la 12.12, le bouton « Calibrer pour … » de la page « Lecteurs », au nom du lecteur choisi dans « Les disquettes seront lues par : », lance la même calibration. Depuis la 12.11, la fenêtre de la carte « Calibrer le lecteur » de l'Accueil a aussi un bouton « Calibration croisée pour un lecteur cible… » : il ouvre la même fenêtre de choix, avec le type de disquette, les cylindres et la case « Une courbe par tête » choisis dans la carte, et la progression s'affiche sur la carte. Pendant une opération, ou tant qu'une calibration B est en cours ou attend votre décision, le bouton refuse : « Calibration croisée impossible : … ». Sans module d'analyse SCP, sans `gw.exe`, ou avec la case « Secteurs durs » ou « TG43 » cochée dans les options avancées, il refuse aussi avant la fenêtre suivante, quelle que soit l'image : « Calibration : module d'analyse SCP indisponible (Add-Type). », « gw.exe introuvable : … » ou « Calibration non prise en charge avec secteurs durs ou lecteur 8 pouces (TG43) : … ».
5. La fenêtre « Calibration precomp » s'ouvre, avec le bandeau « Calibration croisée : écrire avec ce lecteur pour un autre lecteur ». Elle rappelle le principe, annonce les échanges de disquette, « 7 échanges au moins, 17 au plus si la courbe demande des passes supplémentaires », et indique l'image retenue et le type de courbes, d'après la case « Écriture lente ». Choisissez :
   - dans « Lecteur cible : », le lecteur qui relira, parmi les autres lecteurs de la liste « Lecteur qui écrit les disquettes : » : `0` dans l'exemple. La liste propose d'abord le lecteur cible choisi dans l'onglet « Écriture » pour ce lecteur ; avec « (même lecteur) », le premier de la liste. Avec des lecteurs nommés, les lecteurs de la connexion du lecteur qui écrit n'y figurent pas : les deux lecteurs sont branchés en même temps ;
   - dans « Famille : », « Standard 2 us » ou « Long track 1,89 us », choisie d'avance d'après l'image de l'onglet ;
   - dans « Test : », « Test standard : 1 cylindre sur 10 » ou « Test fin : tous les cylindres ».

   Cliquez sur « Continuer ». « Annuler », Échap ou la croix ne lancent rien, la touche Entrée non plus, et le journal note `Calibration croisée : fenêtre de choix fermée, rien n'est lancé.`

   ![La fenêtre de choix de la calibration croisée : lecteur cible, famille et test](images/calibration-croisee.png)

   *La fenêtre de choix, une image ADF dans l'onglet « Écriture » et « Écriture lente » cochée : le texte nomme le lecteur qui écrit (« Le lecteur qui écrit, …, écrit… »), puis le lecteur cible, la famille « Standard 2 us », le test et les échanges annoncés (lecteurs fictifs).*

6. L'avertissement de la calibration s'ouvre, avec le bandeau « Calibration croisée : la disquette sacrifiée reçoit le motif de test ». Il résume le rôle des deux lecteurs, les échanges à prévoir pour ce test, de 7 à 13 en test fin et de 7 à 17 en test standard, la durée estimée, qui ne compte pas ces échanges, et l'usure du support. Il n'a pas de compte à rebours et ne démarre jamais seul : cochez « J'ai inséré une disquette sacrifiée (sans valeur, jamais l'original) dans le lecteur A, celui qui écrit », puis cliquez sur « Lancer la calibration ». « Annuler » n'écrit rien. Si le lecteur cible partage sa connexion avec d'autres lecteurs nommés, la fenêtre « Lecteur branché » vous fait d'abord confirmer celui qui est branché.

   ![L'avertissement de la calibration croisée, avec la case obligatoire du lecteur qui écrit](images/calibration-croisee-avertissement.png)

   *L'avertissement d'une calibration croisée en test fin, une courbe par tête : 7 à 13 échanges annoncés, 31 min estimées sans compter les échanges, préchauffage et conditionnement compris, et « Lancer la calibration » inactif tant que la case n'est pas cochée (gw simulé).*

7. Le lecteur A se préchauffe si la case « Préchauffer le lecteur avant la calibration complète (…) » est cochée, puis écrit le conditionnement et la première passe : la disquette reste dans le lecteur A. Avant chaque relecture, la fenêtre « Calibration precomp » s'ouvre, avec le bandeau « Déplacez la disquette vers le lecteur 0 » : « Échange 1 : retirez la disquette du lecteur A et insérez-la dans le lecteur 0, celui qui relit, puis cliquez sur « J'ai déplacé la disquette ». ». Avant l'écriture suivante, elle vous demande de la remettre dans le lecteur A, « celui qui écrit ». Faites l'échange, puis cliquez sur « J'ai déplacé la disquette ». La fenêtre attend votre clic, sans compte à rebours ; pendant l'attente, la ligne de progression affiche `Calibration croisée : déplacez la disquette du lecteur A vers le lecteur 0`.

   ![L'invite d'échange : déplacer la disquette vers le lecteur cible « Lecteur B »](images/calibration-croisee-echange.png)

   *L'invite du premier échange, avant la première relecture par le lecteur cible (gw simulé).*

8. À la fin, la ligne de calibration affiche par exemple `Calibration croisée terminée en …, 7 échange(s) de disquette`, la barre d'état « Calibration terminée : courbe convergée », et la fenêtre « Courbe » montre la courbe croisée, ou les deux courbes par tête. Le texte gris sous l'image le confirme, par exemple « Courbes croisées Standard 2 us par tête calibrées le …, écriture par le lecteur A pour le lecteur 0 : tête 0 de … à … ns, tête 1 de … à … ns ; courbe propre du lecteur A inchangée. ».

   ![La fenêtre Courbe d'une courbe croisée commune « Lecteur A → Lecteur B » (données de simulation)](images/courbe-croisee.png)

   *La fenêtre « Courbe » d'une courbe croisée commune « Standard 2 us » écrite par le « Lecteur A » pour le lecteur cible « Lecteur B » : une seule courbe linéaire, « précompensation retenue par cylindre », de 146 à 232 ns (données de simulation). Le titre de la fenêtre, absent de l'image, se termine par « (croisée : écriture par le lecteur …, relecture par le lecteur …) » : c'est lui qui nomme les deux lecteurs. Une calibration croisée par tête montre deux courbes, comme une calibration par tête du lecteur.*

9. Pour les disquettes destinées au lecteur 0, choisissez `0` dans « Les disquettes seront lues par : » de la page « Lecteurs », qui dit alors « Calibration croisée : faite », ou dans la liste « Lecteur cible : » de l'onglet « Écriture ».

**Le nombre d'échanges.** Chaque passe demande deux échanges, vers le lecteur cible avant sa relecture, puis retour vers le lecteur qui écrit avant l'écriture suivante, sauf après la dernière relecture : la disquette finit dans le lecteur cible. Une calibration qui converge dès la première vérification, sans cylindre à corriger, s'arrête là : trois passes de mesure et une vérification, soit quatre relectures et 7 échanges. Une seconde vérification, un encadrement, les mesures complémentaires du test standard et le nouvel essai des cylindres non convergés ajoutent des passes : jusqu'à 13 échanges en test fin et 17 en test standard. Jusqu'à la 12.10, la fenêtre annonçait 9 échanges au moins ; le déroulement n'a pas changé. Le compte des échanges figure au bilan, avec le lecteur où se trouve la disquette à la fin.

**Pendant la calibration.** L'Accueil affiche par exemple « Calibration croisée en cours : écriture par le lecteur A, relecture par le lecteur 0, Standard 2 us, test fin, une courbe par tête », et la ligne de progression de l'onglet « Écriture » commence par « Calibration croisée : ». Si la fenêtre « Contrôle de surface » s'ouvre après la première passe, elle rappelle que la disquette est dans le lecteur cible : pour changer de disquette, insérez l'autre disquette sacrifiée dans le lecteur qui écrit, cochez « J'ai inséré une autre disquette », puis cliquez sur « Changer de disquette ». La calibration reprend à la première passe, sur le lecteur qui écrit, et le compte des échanges continue.

**Arrêter.** « Annuler », Échap ou la croix de la fenêtre d'échange arrêtent la calibration : rien de plus n'est écrit, et le journal dit où se trouve la disquette, par exemple `Calibration croisée arrêtée à votre demande (échange 2 annulé) ; la disquette est dans le lecteur 0.` « Arrêter », dans la barre du bas, arrête aussi la calibration. Dans les deux cas, aucune courbe croisée n'est enregistrée, et la précédente, s'il y en avait une, reste en place. Depuis la 12.11, les passes déjà faites sont gardées tant que l'application reste ouverte : relancez la même calibration croisée pour la reprendre (voir « Reprendre une calibration interrompue »).

Le journal d'une calibration croisée en test fin, une courbe par tête (valeurs mesurées remplacées par « … ») :

```
Calibration croisée demandée : écriture par le lecteur A, relecture par le lecteur 0, famille Standard 2 us, test fin.
Calibration croisée : lancée (case « disquette sacrifiée dans le lecteur A » cochée).
=== Calibration croisée : écriture par le lecteur A, relecture par le lecteur 0, image exemple.adf (Standard 2 us, test fin, tous les cylindres, une courbe par tête (écriture lente)) ===
…
>>> gw erase --drive=A --hfreq …
>>> gw write --drive=A --no-verify …
…
Calibration croisée, échange 1 : déplacez la disquette du lecteur A vers le lecteur 0 (celui qui relit).
Échange 1 fait : disquette dans le lecteur 0.
>>> gw read --drive=0 --revs=3 …
…
[tête 0] Calibration croisée terminée : courbe Standard 2 us A → 0 = 0=…
[tête 1] Calibration croisée terminée : courbe Standard 2 us A → 0 = 0=…
…
Courbe obtenue avec le calcul de calibration v12.10.
Courbe croisée Standard 2 us enregistrée dans la configuration (clé « A>0 ») pour les écritures du lecteur A destinées au lecteur 0 ; 7 échange(s) de disquette ; la disquette sacrifiée est dans le lecteur 0.
```

### Ce qui est enregistré

- **La courbe croisée**, dans la configuration, sous la clé « A>0 » : une courbe commune, ou une courbe par tête, de la famille choisie. Comme toute courbe, elle porte sa date, son test, son calcul de calibration, ses mesures et le relevé d'asymétrie du motif relu, ici par le lecteur cible. Elle porte aussi ses deux lecteurs : celui qui écrit, `A`, et celui qui relit, `0`. La page et la fenêtre « Lecteurs » la montrent sous les deux lecteurs.
- **Une copie de la configuration** est faite avant de remplacer une courbe croisée existante du même couple, de la même famille et du même type, comme pour toute calibration complète (voir [Revenir à une calibration précédente](Configuration-et-fichiers#revenir-à-une-calibration-précédente)).
- **Le recalage remis à zéro.** Une nouvelle calibration croisée remet à zéro le recalage de la courbe qu'elle remplace.
- **Rien d'autre ne change** : ni les courbes propres des deux lecteurs, ni le profil de leur famille, ni les niveaux de la calibration rapide, ni la mémoire par marque. En cas de résultat douteux, la fenêtre de décision propose « Conserver la courbe » ou « Abandonner la courbe », jamais « Refaire sur une autre disquette » (voir « Les boutons et leur effet »).
- **La fenêtre « Courbe »** des courbes croisées s'ouvre à la fin de la calibration croisée. Ensuite, la carte « Calibrer le lecteur » montre les courbes propres du lecteur qui écrit. Avec un lecteur cible choisi, qui a un effet sur l'écriture, le bouton « Courbe » de l'onglet « Écriture » montre dès la fin de la calibration la courbe croisée que l'écriture applique, grisé quand cette écriture est refusée ; les champs de précompensation de l'onglet restent ceux d'avant la calibration et reçoivent la courbe croisée au lancement de l'écriture, ou dès que le profil de l'image est recalculé (changement de l'image, du format, du profil ou du lecteur cible) ; le bouton « Courbe » du cadre « 2. Calibration du lecteur » de la restauration montre la courbe croisée double densité de la copie secteur.
- **« Effacer les calibrations »** efface aussi les courbes croisées, leurs recalages et la mémoire des écritures ; « Réinitialiser » les garde, comme les autres courbes.

La calibration B n'existe pas en croisé. La mesure de la disquette et la calibration rapide se font toujours avec le lecteur qui écrit, pour lui-même : le facteur par cylindre les reporte ensuite vers le lecteur cible.

### Écrire avec le facteur par cylindre

Depuis la 12.11, une écriture pour un lecteur cible suit le chemin d'une écriture ordinaire du lecteur qui écrit, puis applique le facteur de la calibration croisée :

1. **La disquette est mesurée par le lecteur qui écrit**, comme pour lui-même : mesure sur l'image, test rapide ou mesure complète, avec les mêmes réglages et les mêmes refus. Sans mesure, c'est la courbe du lecteur qui écrit avec son facteur de marque.
2. **Le facteur par cylindre** est le rapport de la courbe croisée à la courbe propre du lecteur qui écrit, pour chaque cylindre.
3. **Une seule règle, depuis la 12.12.** L'écart entre la courbe de cette disquette et la courbe propre du lecteur qui écrit est reporté sur la courbe croisée de deux façons : en proportion, la courbe croisée multipliée par le rapport des deux courbes ; en ns, la différence des deux courbes ajoutée à la courbe croisée. La courbe écrite est la moyenne des deux reports, quel que soit le facteur de la disquette. Une disquette au facteur 1 reçoit la courbe croisée elle-même. Le journal le dit, pour les cylindres concernés : « c… : écart de la disquette à la courbe du lecteur reporté pour moitié en proportion, pour moitié en ns ». Depuis la 12.13, quand la courbe de la disquette est la courbe du lecteur qui écrit multipliée par un seul facteur au-dessus de 1 (mesure sur l'image, facteur de la marque ou facteur repris de l'autre tête), la hausse que ce report ajoute à la courbe croisée est reportée pour un tiers selon le cylindre et pour deux tiers au même niveau sur les cylindres en hausse, sans changer son niveau médian (voir « Une courbe moins pentue » plus bas). Le journal cite ces cylindres : « c… : hausse demandée par la disquette reportée pour un tiers selon le cylindre, pour deux tiers au même niveau sur ces cylindres ».
4. **Sans arrondi intermédiaire.** Depuis la 12.12, le facteur de la disquette est appliqué tel qu'il est mesuré, sur tous les cylindres : la courbe écrite ne s'écarte plus de la valeur visée que du demi-ns de l'arrondi final. Au bord de la disquette, là où le besoin du lecteur qui écrit n'est que de quelques ns, l'arrondi de la 12.11 déplaçait la courbe écrite de 1 à 2 ns, et les cylindres sous 10 ns reprenaient le facteur d'un cylindre voisin ; le journal ne cite plus de « facteur du cylindre repris » pour ces écritures.
5. **Le recalage** éventuel s'ajoute ensuite, puis la borne de précompensation s'applique.

**Pourquoi la règle a changé.** La 12.11 reportait l'écart en proportion quand le facteur de la disquette était sous 1, et en ns au-dessus. Relues par le lecteur cible, les disquettes écrites ont montré que cette règle suivait le facteur trop fort sous 1 et trop peu au-dessus : trop de précompensation pour un facteur proche de 1, pas assez pour un facteur bas. Rejouée sur sept écritures relues par le lecteur cible (une paire de lecteurs, une disquette, double densité standard), la règle unique garde l'écart médian au besoin du lecteur cible sous 5 ns, là où il allait jusqu'à 12 ns. Pour une disquette dont le facteur n'est pas 1, la courbe écrite est donc plus haute que celle de la 12.11, avant recalage, de quelques ns à une vingtaine de ns selon le facteur et le cylindre ; le recalage converti la ramène. Les courbes croisées sont gardées telles quelles.

**Une courbe moins pentue (12.13).** Quand une disquette demande au lecteur qui écrit bien plus de précompensation que sa courbe (facteur de 1,7 à 1,9 sur la disquette essayée), alors que le lecteur cible la lit comme une disquette ordinaire, la hausse ajoutée par la règle unique grandissait avec la courbe, cylindre par cylindre : relue par le lecteur cible, la disquette recevait trop peu de précompensation au début de chaque partie de la courbe et trop à la fin, surtout en fin de disquette. La hausse est désormais reportée pour un tiers selon le cylindre et pour deux tiers au même niveau, sans changer son niveau médian : les recalages déjà appris restent valables. Deux garde-fous : ce report n'ajoute jamais à un cylindre plus de la moitié de ce que le lecteur cible y demande, et la courbe ne descend jamais sous la plus basse de la règle de la 12.12 et de la courbe de la disquette ; le journal cite les cylindres où ils jouent. Une courbe tirée d'une calibration rapide ou d'une mesure complète de la disquette garde la règle de la 12.12 : elle peut ne passer au-dessus de la courbe du lecteur que sur une partie des cylindres, et le report y créerait une marche. Une disquette qui ne demande pas au lecteur qui écrit plus que sa courbe n'est pas concernée. Le constat repose sur une seule image, huit écritures relues par le lecteur cible.

Le journal de l'écriture donne, pour chaque tête, le facteur le plus bas, le plus haut et la médiane. Quand la courbe propre du lecteur qui écrit est plus récente que la courbe croisée, il le note : le facteur se prend alors sur la courbe propre actuelle. Une restauration pour un lecteur cible ne mesure pas la destination : elle écrit la courbe croisée, avec le facteur de marque du lecteur qui écrit quand il a sa courbe.

**Validation.** La règle unique s'appuie sur sept écritures relues par le lecteur cible, une seule paire de lecteurs et une seule disquette, en double densité standard. Elle reste à confirmer avec d'autres lecteurs et en long track. Après une écriture pour un lecteur cible, mesurez la disquette avec lui dans « Qualité & alignement », et signalez un écart médian de plus de 10 ns, avec le journal exporté. Vos courbes croisées restent valables : rien à recalibrer.

### Recaler la courbe croisée sur une relecture par le lecteur cible

La calibration croisée mesure le besoin du lecteur cible sur une disquette sacrifiée. Relues par le lecteur cible, des écritures bien réglées peuvent encore porter quelques ns de trop ou de trop peu pour lui. Depuis la 12.11, une relecture par le lecteur cible peut recaler la courbe croisée.

**La mémoire de l'écriture.** Après une écriture pour un lecteur cible avec le facteur par cylindre, l'application garde cette écriture en mémoire, même après un redémarrage : date, image, courbe écrite par tête, facteur de la disquette, courbe croisée employée et sa date, résultat du contrôle. Elle ne garde que la dernière écriture pour chaque lecteur cible : dès qu'une nouvelle écriture pour lui commence, la précédente est oubliée, et une écriture interrompue n'est pas gardée.

**La relecture.** Branchez le lecteur cible, choisissez-le dans « Lecteur qui écrit les disquettes : » de la page « Lecteurs » et mesurez toute la disquette dans « Qualité & alignement », par une mesure simple, sur les mêmes cylindres et les mêmes têtes que l'écriture. Quand la relecture est « SUPPORT SAIN » et que la règle l'admet, la fenêtre « Recalage de la courbe croisée » s'ouvre : « Recaler la courbe croisée A → 0 sur cette relecture ? ». Elle rappelle l'écriture, montre par tête l'écart relu, le recalage calculé et ce qu'il change à la courbe écrite, en ns et en pourcentage. L'application ne reconnaît pas la disquette relue : cochez « Disquette écrite le … pour le lecteur 0 » seulement si c'est bien celle-là, puis cliquez sur « Recaler la courbe croisée ».

![La fenêtre Recalage de la courbe croisée : rappel de l'écriture, écart relu et recalage par tête, case de la disquette](images/recalage-confirmation.png)

*La fenêtre « Recalage de la courbe croisée » après la relecture d'une disquette par son lecteur cible (lecteurs et relecture fictifs) : rappel de l'écriture, puis, pour chaque tête, l'écart relu, le recalage, borné à ± 32 ns, et son effet sur la courbe écrite. « Recaler la courbe croisée » reste grisé tant que la case n'est pas cochée.*

**Le recalage.** C'est un décalage en ns, une seule valeur par tête, ajouté à la courbe écrite pour ce lecteur cible, arrondi au ns et limité au quart de la valeur de chaque cylindre ; la courbe croisée elle-même n'est jamais modifiée. Il retient une part de l'écart moyen des cinq dernières écritures relues : les trois quarts dès la première écriture relue, puis environ 86 %, 90 %, 92 % et 94 % après deux à cinq. Depuis la 12.12, avec la règle unique, il vaut pour toutes les disquettes, quel que soit leur facteur, et porte tout l'écart constant entre la courbe croisée et le besoin du lecteur cible, relevé entre 9 et 16 ns selon le format.

**Son plafond.** Le recalage d'une tête va jusqu'à ± 32 ns depuis la 12.14 (16 ns en 12.12 et 12.13, 8 ns en 12.11). Une tête dont les relectures successives demandaient plus de 16 ns restait au plafond, et les disquettes suivantes gardaient le reste de l'écart. Un recalage déjà enregistré est recalculé au démarrage avec le nouveau plafond : un recalage arrêté à 16 ns pourra monter à la prochaine relecture. Quand une tête atteint le plafond, la fenêtre et le journal le disent et conseillent de refaire la calibration croisée, par exemple « Tête 0 : recalage au plafond de ± 32 ns, l'écart dépasse ce qu'un recalage corrige : refaites la calibration croisée A → 0 (Standard 2 us). ».

**Proposé seulement s'il change la courbe.** Depuis la 12.14, la fenêtre de recalage n'est proposée que si le nouveau recalage, arrondi au ns, change d'au moins 2 ns la valeur d'une tête au moins. Sinon, une ligne du journal le dit, et rien n'est enregistré : « Recalage de la courbe croisée A → 0 sur cette relecture non proposé : variation inférieure à 2 ns une fois le recalage arrondi au ns (…) ; rien n'est enregistré. ».

Plusieurs relectures d'une même écriture comptent pour une, avec la moyenne de leurs écarts. Il vaut pour la courbe croisée qui a servi : une nouvelle calibration croisée le remet à zéro.

**Recalages d'une version précédente.** Ils ont été appris avec l'ancienne règle d'écriture. Au premier démarrage de la 12.12, chaque écriture relue est convertie à la nouvelle règle d'après le facteur de sa disquette, et une ligne du journal en donne le nombre. Une écriture relue dont le facteur n'est plus connu, ou dont la courbe croisée a été recalibrée depuis, est oubliée : le recalage se complète à la prochaine relecture par le lecteur cible. Les recalages d'origine restent dans le fichier de configuration, où une version précédente les retrouve tels quels. Une disquette écrite pour un lecteur cible avec une version précédente ne recale plus la courbe croisée : le journal dit « écriture faite avec la règle d'une version précédente ». Réécrivez-la avec cette version, puis mesurez-la avec le lecteur cible.

**Quelles écritures apprennent.** Seules les écritures dont le facteur a été mesuré sur la disquette elle-même servent à recaler. Celles faites avec le facteur de la marque appliquent le recalage déjà appris sans l'apprendre : leur relecture n'est pas proposée, et le journal dit pourquoi, par exemple « Recalage de la courbe croisée A → 0 sur cette relecture non proposé : l'écriture du … ne peut pas recaler la courbe croisée (tête 0 : facteur de la disquette repris des mesures du lecteur pour la marque, pas mesuré sur cette disquette ; tête 1 : …). ». Une écriture sans facteur mesuré ni facteur de marque (facteur 1) n'applique ni n'apprend le recalage.

**Quand une relecture n'est pas retenue**, le journal dit pourquoi : `Recalage de la courbe croisée A → 0 sur cette relecture non proposé : ….` Les raisons : relecture qui n'est pas « SUPPORT SAIN », autre lecteur que le lecteur cible, autres pistes, têtes ou famille que l'écriture, relecture antérieure à l'écriture, contrôle de l'écriture qui a jugé l'asymétrie « éloignée de l'attendu », courbe croisée recalibrée depuis, facteur non mesuré sur la disquette, trop peu de pistes retenues, écart relu au-delà de 20 ns (12 ns jusqu'à la 12.11), trop grand pour venir de la courbe croisée, ou écriture faite avec la règle d'une version précédente. Pendant une mesure continue, rien n'est proposé. Une piste relue sans signal empêche aussi le recalage : sur une disquette écrite pour le lecteur cible, elle signale un défaut d'écriture ou de lecture, et le journal la nomme à part des pistes illisibles, marginales, en erreur ou instables.

**Pistes qui ne comptent pas.** Certaines pistes d'une relecture admise n'entrent pas dans l'estimation : les pistes protégées d'une image IPF, depuis la 12.14 les pistes dont la précompensation a été adaptée à leur longueur (voir [Précompensation selon la longueur de chaque piste](Écriture#précompensation-selon-la-longueur-de-chaque-piste-images-ipf)), car elles ne portent pas la courbe de la famille de l'image, et les pistes dont l'asymétrie est « non mesurée » (case « - » de la colonne « Asym. »).

**Ensuite.** Le journal de chaque écriture pour ce lecteur cible le dit, par exemple « recalage du lecteur cible : tête 0 -3,4 ns, tête 1 -2,1 ns (… relecture(s), dernière le …), arrondi au ns et ajouté à la courbe écrite ». Le contrôle après écriture en tient compte dans l'asymétrie attendue et dans la correction par zones. Depuis la 12.12, une zone dont la correction n'a pas été gardée, puis reprise avec la courbe d'origine, compte de nouveau dans le recalage ; seules les zones dont la correction est gardée restent écartées. La page et la fenêtre « Lecteurs » affichent le recalage de la courbe croisée choisie et l'annulent, par « Annuler le recalage… », après une copie de la configuration ; les relectures suivantes repartent alors de zéro. « Effacer les calibrations » efface aussi les recalages et la mémoire des écritures.

**Pour une conversion plus juste**, faites une mesure sur l'image avec le lecteur cible pour cette famille : l'écart relu se convertit en ns avec sa pente mesurée ; sans elle, l'application prend une valeur par défaut qui sous-corrige d'environ 15 %. Les règles chiffrées et la validation sont dans [Calibration : détails techniques](Calibration-détails-techniques#recalage-de-la-courbe-croisée).

### Quand la refaire

- **Après le remplacement de l'un des deux lecteurs**, même sous la même connexion, ou après un réglage de son alignement.
- **Quand le recalage d'une tête atteint son plafond de ± 32 ns** : la fenêtre de recalage et le journal le signalent. L'écart entre la courbe croisée et le besoin du lecteur cible dépasse alors ce qu'un recalage corrige.
- **Quand le lecteur cible relit mal les disquettes écrites pour lui.** Refaites-la de préférence en test fin, sur une disquette sacrifiée en bon état, du type de vos disquettes habituelles : une disquette de calibration fatiguée donne une courbe trop haute, comme pour une calibration ordinaire.
- **Pour un autre cas d'écriture** : courbe commune pour l'écriture rapide, courbes par tête pour l'écriture lente, famille long track, ou autre couple de lecteurs, par exemple l'écriture du lecteur 0 pour le lecteur A.
- **Après un changement du calcul de calibration.** Une courbe croisée d'un autre calcul est mise de côté au démarrage, comme toute courbe, et proposée dans la fenêtre « Calibrations d'un autre calcul » (voir « Calibrations d'un autre calcul »).

## Calibrations d'un autre calcul

### La version du calcul de calibration

Chaque courbe enregistre la version du **calcul de calibration** qui l'a produite : le motif de test, la mesure du décalage, l'ajustement de la courbe et la vérification. La version actuelle est la 12.10 pour les familles double densité, « Standard 2 us » et « Long track 1,89 us ». La famille « Haute densité 1 us » a sa propre version, la 12.7 : un changement de son calcul ne touchera pas vos courbes double densité. Ce numéro ne change que lorsque la méthode change, et non à chaque version de Greaseweazle Studio. Une version suivante qui garde le même calcul reprend donc vos calibrations telles quelles.

**Passage de la 12.9 à la 12.10.** En double densité et en long track, le calcul 12.10 corrige à la vérification l'erreur de modèle aux forts besoins (voir « L'erreur de modèle aux forts besoins ») et, en long track, mesure aux niveaux 0, 60 et 200 ns au lieu de 0, 30 et 100 ns (voir « Les niveaux des passes de mesure »). Les courbes double densité faites avec un autre calcul sont mises de côté au premier démarrage de la 12.10, et la fenêtre « Calibrations d'un autre calcul » vous propose de recalibrer ou de les garder telles quelles ; elle dit ce que change le calcul 12.10. Une courbe gardée écrit comme avant ; une recalibration applique la correction des forts besoins et, en long track, les nouveaux niveaux. Les facteurs mesurés sur l'image avec ces courbes ne sont plus appliqués : ils se remesurent à la première écriture lente d'une disquette de la marque. Les courbes haute densité, calcul 12.7, ne changent pas : rien à refaire. Les courbes sont désormais rangées par lecteur : si vous aviez calibré deux lecteurs en 12.9, seule la dernière courbe de chaque famille existe, et l'autre lecteur est à recalibrer (voir « Courbes par lecteur »). La correction « lecteur cible » réglée à la main en 12.8.1 et 12.9 est retirée, et sa valeur n'est plus lue : pour écrire une disquette destinée à un autre lecteur, faites une calibration croisée, puis choisissez ce lecteur dans la liste « Lecteur cible : » de l'onglet « Écriture » (voir « Calibration croisée pour un lecteur cible »).

**Passage de la 12.8.2 à la 12.9.** En double densité et en long track, le calcul 12.9 change la mesure : le lecteur est conditionné par une écriture du motif avant la première passe ; les passes mesurent à 0, 30 et 100 ns, répartis sur les cylindres, et l'écart propre à chaque passe est retiré ; une baisse locale du besoin propre au lecteur est suivie par la courbe ; le décalage propre à l'écriture de vérification est mesuré et retiré avant le jugement ; le nouvel essai des cylindres non convergés est compté à part dans le nombre d'écritures par piste. Les courbes du calcul 12.8.2 sont mises de côté au premier démarrage de la 12.9, et la fenêtre « Calibrations d'un autre calcul » vous propose de recalibrer ou de les conserver : recalibrez, de préférence en test fin. Les facteurs mesurés sur l'image avant la 12.9 ne sont plus appliqués : refaites la mesure pour chaque marque, après la recalibration. Les courbes haute densité ne changent pas.

**Passage de la 12.8.1 à la 12.8.2.** En double densité et en long track, le calcul 12.8.2 écrit le motif de test comme l'image : après un effacement haute fréquence, sans pré-effacement. Les courbes du calcul 12.6 ont été mesurées avec l'ancien pré-effacement, qui ne correspond plus à l'écriture. Elles sont donc mises de côté au premier démarrage de la 12.8.2, et la fenêtre « Calibrations d'un autre calcul » s'ouvre. Choisissez « Recalibrer (conseillé) » pour le lecteur qui écrit (voir le paragraphe « Quel choix faire ? » de [La fenêtre « Calibrations d'un autre calcul »](#la-fenêtre--calibrations-dun-autre-calcul-)). Les courbes haute densité, calcul 12.7, sont reprises sans question. Quel que soit votre choix, deux réglages sont à refaire : les facteurs mesurés sur l'image et les courbes mémorisées par marque. Le détail est dans [Les calibrations après une mise à jour](Installation#les-calibrations-après-une-mise-à-jour), avec le retour à la 12.8.1.

**Passage de la 12.7 à la 12.8.** La version 12.8 garde les deux calculs, 12.6 en double densité et 12.7 en haute densité : vos courbes sont reprises sans question, et aucune recalibration n'est nécessaire. Le nouvel essai des cylindres non convergés et la calibration rapide adaptative changent le déroulement, pas le calcul. Une version 12.7 qui relit la configuration de la 12.8 ignore les courbes adaptées par la calibration rapide et la mémoire par marque, et les efface à son prochain enregistrement.

**Passage de la 12.6 à la 12.7.** La version 12.7 garde le calcul 12.6 en double densité : vos courbes sont reprises sans question. Une version antérieure qui relit la configuration de la 12.7 ignore les courbes haute densité, et les efface à son prochain enregistrement.

Une courbe faite avant l'enregistrement de ce numéro est identifiée par la version de l'application qui l'a faite. Une courbe de la première 12.3 publiée relève ainsi du calcul 12.3, une courbe de la 12.2 du calcul 12.2. Une courbe plus ancienne, sans version, est notée « antérieur à 12.1 ».

**Passage de la 12.4 à la 12.5.** La version 12.5 garde le calcul 12.4 : pour les mêmes mesures, elle donne la même courbe, et vos courbes sont reprises sans question. Elle juge autrement la dernière vérification, en tenant compte de la dérive du lecteur et des cylindres non reproductibles (voir « Dérive du lecteur et cylindres non reproductibles »). Une courbe déjà marquée « NON CONVERGÉE » garde ce verdict : recalibrez-la pour qu'elle soit jugée avec ces règles.

### Au démarrage

Une courbe d'un autre calcul est mise de côté et n'est pas utilisée en attendant votre choix. Sont mis de côté avec elle le profil de sa famille, s'il s'agit d'une courbe commune, et les niveaux mesurés avec elle par la calibration rapide. Les champs de précompensation de l'onglet « Écriture » reprennent le profil en vigueur, sauf avec le profil « Manuel ». En attendant, la famille reprend son profil d'origine.

Avant tout enregistrement, et quel que soit votre choix, la configuration est copiée une seule fois à côté du fichier `GreaseweazleGUI.json`. Pour des courbes du calcul 12.9, la copie s'appelle `GreaseweazleGUI.json.calib-v12.9-avant-v12.10.bak` ; les autres noms sont expliqués dans [Configuration et fichiers](Configuration-et-fichiers). Le journal note la copie, puis la liste des courbes mises de côté.

Un profil de famille calibré sans courbe, laissé par une version antérieure à 12.1, ne peut pas être proposé. Il est remplacé sans question par le profil d'origine : `Profil de famille calibré sans courbe (version antérieure à 12.1) : profil d'origine rétabli.`

### La fenêtre « Calibrations d'un autre calcul »

Dès l'affichage de la fenêtre principale, la fenêtre « Calibrations d'un autre calcul » s'ouvre avec un son d'avertissement. Elle liste chaque courbe mise de côté, avec sa famille, son type (« commune », « tête 0 » ou « tête 1 »), son calcul, son lecteur et sa date. Par exemple :

```
Ces calibrations ont été faites avec un autre calcul de calibration que le calcul actuel (v12.10) :
  - Standard 2 us (commune) : calcul v12.9, lecteur A, 01/11/2026 20:12
  - Standard 2 us (tête 0) : calcul v12.9, lecteur A, 02/11/2026 18:05
  - Standard 2 us (tête 1) : calcul v12.9, lecteur A, 02/11/2026 18:05
```

Suivent l'effet de chaque choix, ce que change le calcul et, si la copie existe, son nom. Le texte de « Recalibrer (conseillé) » vous demande de recalibrer chaque lecteur concerné depuis la carte « Calibrer le lecteur » de l'Accueil, sur une disquette sacrifiée. La phrase « Une courbe antérieure à la 12.3 ne peut pas servir de référence au test rapide (pente et densité non enregistrées). » ne suit celui de « Conserver ces courbes » que si l'une des courbes listées est antérieure à la 12.3.

Pour des courbes double densité d'un calcul antérieur à 12.10, un paragraphe dit ce que change ce calcul : il commence par « Depuis le calcul 12.10, la vérification corrige l'erreur de modèle d'un lecteur à fort besoin au-delà du plus fort niveau mesuré » et donne les niveaux de mesure du long track, 0, 60 et 200 ns. Pour celles d'un calcul antérieur à 12.9, un autre paragraphe le précède, sur ce que change le calcul 12.9 : il commence par « Depuis le calcul 12.9, la calibration double densité conditionne le lecteur par une écriture avant de mesurer ». Tous deux se terminent par « recalibrer est conseillé ». Des courbes haute densité seules n'en reçoivent aucun.

Une courbe qui atteint le plafond de son calcul, encore sous-compensée, est signalée avant le nom de la copie, par exemple « Courbe au plafond de 300 ns de son calcul : Standard 2 us (commune), lecteur A. Conservée, elle y reste ; le calcul actuel va jusqu'à 400 ns. » Le dernier nombre est la borne de précompensation actuelle, 400 ns par défaut (voir « La borne de précompensation »).

![La fenêtre Calibrations d'un autre calcul, avec deux courbes du calcul 12.8 du lecteur A](images/calibrations-autre-calcul.png)

*La fenêtre « Calibrations d'un autre calcul » avec deux courbes communes du calcul v12.8 du « Lecteur A », « Standard 2 us » et « Long track 1,89 us », du 02/10/2026 : effet de chaque choix, puis les paragraphes des calculs 12.9 et 12.10 (données fictives). Le nom de la copie de la configuration n'y figure pas ; il est donné plus haut.*

| Choix | Effet |
|---|---|
| « Recalibrer (conseillé) », bouton mis en avant | Les courbes, le profil de leur famille et leurs niveaux sont abandonnés, et les profils gardent leurs valeurs d'origine. Les courbes du calcul actuel, haute densité du calcul 12.7, déjà refaites ou croisées, restent ; le journal nomme les unes et les autres (`Calibrations d'un autre calcul abandonnées : …`, puis `Calibrations du calcul actuel gardées : ….`). Ensuite, avec « Test standard » ou « Test fin », la Bibliothèque calibre d'abord le lecteur et « ÉCRIRE LA DISQUETTE » écrit sans calibrer ; avec « Test rapide », l'écriture est refusée sans nouvelle calibration complète ; une restauration secteur par secteur en double densité calibre d'abord chaque tête en test fin (tableau de [Effacer les calibrations](#effacer-les-calibrations)). |
| « Conserver ces courbes » | Les courbes sont utilisées telles quelles, avec le profil de leur famille et leurs niveaux. Chacune est marquée comme conservée pour le calcul actuel, et reprise sans question tant que ce calcul ne change pas. |
| « Fermer », croix de la fenêtre, ou touche Échap | La décision est remise au prochain démarrage, et ces courbes ne sont pas utilisées d'ici là. Les écritures se comportent comme après « Recalibrer (conseillé) » : prévoyez une disquette sacrifiée pour toute calibration. |

Tant que la décision est en attente, une nouvelle calibration de la même courbe remplace la courbe en attente, et « Effacer les calibrations » efface aussi les courbes en attente.

**Quel choix faire ?** Choisissez « Recalibrer (conseillé) » : le calcul ayant changé, une nouvelle calibration peut donner une courbe plus juste. Prévoyez une disquette sacrifiée pour la prochaine calibration : avec « Test standard » ou « Test fin », celle d'une écriture depuis la Bibliothèque ; quel que soit le test, celle d'une restauration secteur par secteur en double densité. Cochez alors la case de l'avertissement pour épargner votre disquette. Vous pouvez aussi calibrer tout de suite avec « Calibrer » ou la carte « Calibrer le lecteur » : avec « Test rapide », c'est nécessaire, car l'écriture est refusée jusque-là. Toute recalibration complète commence par le préchauffage du lecteur (voir « Le préchauffage du lecteur »). Tant qu'aucune nouvelle calibration n'existe, « ÉCRIRE LA DISQUETTE » écrit avec les profils d'origine en test standard ou fin. « Conserver ces courbes » permet de continuer à écrire avec vos courbes en attendant de pouvoir recalibrer.

**Passage de la 12.5 à la 12.6.** Le calcul 12.6 change la valeur de la courbe sur les zones non reproductibles, qui ne comptent plus comme non convergées (voir « Zone non reproductible »). Vos courbes du calcul 12.4, faites avec les versions 12.4 et 12.5, sont donc proposées au premier démarrage de la 12.6. Une courbe conservée garde son verdict, « NON CONVERGÉE » compris : recalibrez en priorité une courbe 12.4 non convergée.

**Passage de la 12.3 à la 12.4.** Le calcul 12.4 change deux règles. La vérification tient compte du bruit de mesure de la disquette : les écarts locaux ne sont plus corrigés ni comptés comme non convergés (voir [Calibration : détails techniques](Calibration-détails-techniques#vérification)). La courbe peut aussi dépasser 300 ns, jusqu'à la borne de précompensation, 400 ns par défaut (voir « Besoin au-delà de 300 ns »). Vos courbes du calcul 12.3 sont donc proposées au premier démarrage de la 12.4.

Une courbe conservée garde son verdict, « NON CONVERGÉE » compris, et son plafond de 300 ns. Recalibrez une courbe 12.3 non convergée, ou signalée au plafond de 300 ns : la nouvelle calibration peut porter ces cylindres au-delà de 300 ns. Une courbe 12.3 sans ces mentions respectait une règle plus stricte et peut être conservée.

### Courbes conservées

Une courbe d'un autre calcul conservée à votre demande reste signalée partout où elle sert :

- **fenêtre « Courbe »** : le titre se termine par exemple par « calcul v12.9, conservé (calcul actuel v12.10) », et le tableau reprend la mention ;
- **« Rapide » ou « Soignée » de la page « Écrire »** : le journal le rappelle avant d'écrire, par exemple `Calibration par tête de la famille Standard 2 us faite avec le calcul v12.6 : écriture avec cette courbe, conservée à votre demande. …` ;
- **restauration** : la réserve « calcul de calibration v12.9, conservé (calcul actuel v12.10) » s'ajoute au journal et à l'étape « Calibrer le lecteur si nécessaire », qui passe en orange, sans recalibration. Une courbe au plafond de son calcul ajoute la réserve « courbe au plafond de … ns de son calcul » ;
- **test rapide** : une courbe antérieure à la 12.3 ne peut pas servir de référence. Une écriture depuis la Bibliothèque ou par « ÉCRIRE LA DISQUETTE » est donc refusée sans nouvelle calibration complète du lecteur, et une restauration écrit avec la courbe conservée, sans mesure du niveau. Une courbe 12.3 qui finit au plafond de 300 ns peut servir de référence : son témoin du plafond mesure la fin de la disquette, que la courbe décalée peut porter jusqu'à la borne actuelle, 400 ns par défaut.

Pour remplacer une courbe conservée, recalibrez avec « Calibrer », ou depuis la carte « Calibrer le lecteur », sur une disquette sacrifiée, ou cliquez sur « Effacer les calibrations » : la section [Effacer les calibrations](#effacer-les-calibrations) indique quelles écritures recalibrent ensuite, selon le test choisi.

### Après la première version 12.3 publiée

La première version 12.3 publiée appliquait encore l'ancienne règle. Elle abandonnait les courbes de la version 12.2, après avoir copié la configuration dans `GreaseweazleGUI.json.calib-v12.2.bak`.

Si la configuration a été enregistrée en dernier par cette version et ne contient plus aucune courbe, la version actuelle relit dans cette copie les courbes 12.2 et les profils de famille. Elle les propose dans la même fenêtre, et le journal note `Courbes de la version 12.2 relues dans la copie faite par la première version 12.3 : …\GreaseweazleGUI.json.calib-v12.2.bak`.

Aucune nouvelle copie n'est faite : la dernière ligne de la fenêtre nomme `GreaseweazleGUI.json.calib-v12.2.bak`. Si vous fermez la fenêtre sans choisir, les courbes 12.2 sont enregistrées dans la configuration. Au démarrage suivant, elles sont traitées comme celles d'une configuration 12.2, avec la copie `GreaseweazleGUI.json.calib-v12.2-avant-v12.10.bak`.

Si vous avez déjà recalibré avec la première version 12.3, vos courbes relèvent du calcul 12.3. Elles sont proposées comme toute courbe de ce calcul, et la copie n'est pas relue.

## Lecteur ou support : comparer deux calibrations

Des calibrations répétées par l'auteur avec un même lecteur réel, sur quelques disquettes, ont montré que la **forme de la courbe est propre au lecteur** : par exemple une marche nette entre deux cylindres, présente sur les deux têtes. Le **niveau dépend du support** : une disquette fatiguée demande davantage de précompensation, parfois plus de 300 ns. Ces observations portent sur un seul lecteur et restent une hypothèse pour les autres. Calibrez donc sur une disquette sacrifiée en bon état, du même type que la disquette à écrire.

Pour vous aider à juger, chaque calibration complète se compare à la calibration précédente du même lecteur, si elle est encore enregistrée. Le journal donne alors ces deux lignes, la seconde seulement si au moins 4 cylindres ont été mesurés par les deux calibrations (valeurs données à titre d'exemple) :

```
Écart avec la calibration précédente du lecteur A (14/10/2026 21:41) : +12 ns en moyenne (de +4 à +25 ns).
Forme comparée à la calibration précédente du lecteur A (14/10/2026 21:41), sur 18 cylindres mesurés par les deux : niveau +12 ns, écart de forme 2,4 ns (au plus +5 ns, à c40).
```

La première ligne donne l'écart entre les deux courbes : positif, la nouvelle applique davantage de précompensation. La seconde sépare le niveau, décalage uniforme entre les deux disquettes, de l'écart de forme. L'application ne juge pas ces écarts. Un écart à peu près uniforme et un écart de forme de quelques nanosecondes sont attendus d'une disquette à l'autre. Un écart net désigne plutôt la disquette de calibration : recalibrez sur une autre disquette sacrifiée en bon état pour trancher. Quand la fenêtre de décision s'ouvre, « Refaire sur une autre disquette » fait cette seconde calibration et compare les deux courbes face par face (voir « Refaire sur une autre disquette »).

**Plafond nouveau.** La nouvelle calibration peut laisser des cylindres au plafond, la borne de précompensation actuelle, alors que la courbe précédente du même lecteur restait sur tous les cylindres communs sous cette borne et sous celle de son calcul. Le journal ajoute alors `Plafond atteint alors que la calibration précédente du même lecteur ne l'atteignait pas : support de calibration probablement fatigué (sinon têtes à nettoyer, ou autre lecteur sous la même lettre).`

**Besoin nouveau au-delà de 300 ns.** Sans laisser de cylindre au plafond, la nouvelle courbe peut dépasser nettement 300 ns alors que la précédente du même lecteur restait sous cette valeur. Le journal ajoute alors `Besoin au-delà de 300 ns alors que la calibration précédente du même lecteur ne dépassait pas cette valeur : …`. Les conditions exactes sont dans [Calibration : détails techniques](Calibration-détails-techniques#besoin-au-delà-de-300-ns).

Dans les deux cas, recalibrez sur une disquette sacrifiée en bon état. Si le plafond ou le besoin au-delà de 300 ns disparaît, la disquette qui l'atteignait était fatiguée. S'il revient, nettoyez les têtes et vérifiez que le lecteur qui écrit est bien celui calibré la fois précédente.

## Asymétrie et précompensation

L'onglet « Qualité & alignement » affiche pour chaque piste une colonne « Asym. », l'asymétrie des intervalles relus. Depuis la 12.11, elle porte un signe quand les intervalles de 3 et de 4 cellules s'écartent dans le même sens : « + » s'ils sont relus trop longs, comme après une écriture au-dessus du niveau de précompensation qui centre les intervalles pour ce lecteur, « - » s'ils sont relus trop courts, comme après une écriture au-dessous. Une valeur sous 0,02, en vert, reste sans signe. Quand quatre pistes lisibles sur cinq au moins portent le même signe et que l'asymétrie médiane atteint 0,02, le journal, l'infobulle de la carte et l'export le disent en une phrase, avec la part de l'asymétrie dans le score moyen.

L'asymétrie ne change ni l'état des pistes ni les réécritures du contrôle après écriture : elle entre seulement dans le score. Elle dépend aussi du contenu de la piste et du lecteur qui relit, et une réécriture avec le même réglage reproduirait le même biais. C'est en revanche la grandeur que règle la mesure sur l'image : le facteur retenu est celui où l'asymétrie relue s'annule (voir « La mesure sur l'image à écrire »). Une asymétrie positive sur la plupart des pistes d'une écriture ordinaire dit donc que la disquette a reçu plus de précompensation que ce lecteur n'en demande : une mesure sur l'image corrige le facteur.

**Écriture pour un lecteur cible.** Une disquette écrite pour un autre lecteur porte exprès une précompensation qui n'est pas celle du lecteur qui l'écrit : relue par lui, elle montre une asymétrie, le plus souvent positive, qui n'est pas un défaut. Le contrôle après écriture la compare à l'asymétrie qu'une telle écriture fait attendre (voir [Contrôle après écriture](Contrôle-après-écriture#écriture-pour-un-lecteur-cible)).

Le détail est sur [Qualité et alignement](Qualité-et-alignement), section « Asymétrie ».

## Quand recalibrer

| Situation | Que faire |
|---|---|
| Nouveau lecteur, ou remplacement de l'ancien | Si vous gardez l'ancien lecteur, donnez un nom à chacun dans la page « Lecteurs » et calibrez le nouveau sous son nom (voir [Lecteurs](Autres-onglets#lecteurs)). Sous une lettre encore sans calibration, le nouveau lecteur écrit avec les profils d'origine : calibrez-le comme tout lecteur (voir « Courbes par lecteur »). Sous la lettre de l'ancien, il reprendrait ses courbes sans rien signaler, car l'application ne reconnaît un lecteur qu'à sa lettre : recalibrez-le avec « Calibrer », « Écriture lente » cochée si vous allez restaurer, ou depuis la carte « Calibrer le lecteur ». Refaites aussi les calibrations croisées où il intervient. « Effacer les calibrations » est l'autre solution, mais efface aussi les courbes des autres lecteurs et les courbes croisées. |
| Utilisation alternée de deux lecteurs, A et B | Depuis la 12.10, chaque lecteur a ses propres courbes : calibrez chacun une fois, avec A puis B comme lecteur qui écrit. Ensuite, le lecteur choisi écrit et restaure avec ses courbes, et le « Test rapide » prend sa référence (voir « Courbes par lecteur »). Pour écrire avec A une disquette destinée à B, voir « Calibration croisée pour un lecteur cible ». Si les deux lecteurs se branchent tour à tour sur la même connexion, nommez-les dans la fenêtre « Lecteurs ». |
| Disquettes écrites pour un lecteur cible mal relues par ce lecteur | Refaites la calibration croisée en test fin, sur une disquette sacrifiée en bon état, du type de vos disquettes habituelles, et vérifiez le lecteur cible choisi dans l'onglet « Écriture » (voir « Calibration croisée pour un lecteur cible »). |
| « NON CONVERGÉE » sur la ligne de calibration ou dans la fenêtre « Courbe » | Refaites une calibration en test fin, ou essayez une autre disquette. |
| « dérive du lecteur de … ns entre deux vérifications (lecteur ou support instable ?) » dans la fenêtre de décision | Recalibrez sur une autre disquette sacrifiée en bon état. Si la dérive revient, nettoyez les têtes, puis vérifiez le lecteur (voir « Dérive du lecteur et cylindres non reproductibles »). |
| « Cylindres non reproductibles d'une vérification à l'autre … » dans le journal | Rien d'obligatoire : ces cylindres ne comptent pas pour la convergence. Si les mêmes reviennent d'une calibration à l'autre, changez de disquette sacrifiée. |
| « vérifications contradictoires aux cylindres … » dans la fenêtre de décision | Recalibrez sur une autre disquette sacrifiée en bon état, de préférence en test fin (voir « Zone non reproductible »). |
| Restauration : réserve « courbe de … cylindres pour une image de … », étape « Calibrer le lecteur si nécessaire » en orange | La courbe a été calibrée sur moins de cylindres que l'image. Une écriture depuis la Bibliothèque la refait d'elle-même. Avant la prochaine restauration, recalibrez avec « Calibrer », « Écriture lente » cochée, et une image du même type que l'original. |
| « Plafond de 400 ns atteint aux cylindres … » ou « Précompensation nulle encore excessive aux cylindres … » dans le journal, « Limite de précompensation atteinte (0 ou 400 ns) : voir le journal. » en tête de la ligne de calibration | Ne recalibrez pas sur la même disquette : une nouvelle calibration n'y changera rien. Calibrez sur une autre disquette sacrifiée en bon état, du même type que la disquette à écrire. Si elle donne le même résultat, le lecteur est en cause ; sinon, c'est le support. Le nombre affiché est la borne de précompensation, 400 ns par défaut : pour un plafond dû au lecteur, vous pouvez la relever avant de recalibrer (voir « La borne de précompensation »). |
| « Besoin au-delà de 300 ns, plafond des passes de mesure, aux cylindres … » dans le journal | Rien d'obligatoire : ces valeurs ont été vérifiées. Pour savoir si le besoin vient du lecteur ou de la disquette sacrifiée, voir « Besoin au-delà de 300 ns ». |
| Le [contrôle après écriture](Contrôle-après-écriture) trouve souvent des pistes faibles sur les derniers cylindres | C'est là que la précompensation compte le plus. Une calibration en test fin peut améliorer le résultat. |
| Asymétrie moyenne dans « Qualité & alignement » sur des pistes saines | Aucune recalibration n'est nécessaire (voir « Asymétrie et précompensation »). |
| Courbe conservée d'un autre calcul | Recalibrez avec « Calibrer », ou depuis la carte « Calibrer le lecteur », dès que possible, sur une disquette sacrifiée, en priorité si elle est signalée au plafond de 300 ns de son calcul. |
| Mise à jour vers les versions 12.12 à 12.14 | Rien à recalibrer : calcul de calibration et version de la mesure sur l'image inchangés. Les calibrations, les facteurs mesurés et les recalages enregistrés restent valables ; un recalage arrêté à 16 ns pourra monter jusqu'à 32 ns à la prochaine relecture par le lecteur cible (voir « Recaler la courbe croisée sur une relecture par le lecteur cible »). |
| Mise à jour vers la version 12.11 | Rien à recalibrer : calcul de calibration inchangé. Refaites une mesure sur l'image pour chaque marque de disquette : les facteurs mesurés avant la 12.11 ne sont plus appliqués (voir « Le facteur du lecteur »). Recalibrez le long track si vous voulez profiter de sa borne de 470 ns (voir « La borne de précompensation »). |
| Mise à jour vers la version 12.10 | Recalibrez le lecteur qui écrit en double densité, long track compris, de préférence en test fin et sur une disquette sacrifiée en bon état ; les facteurs mesurés sur l'image se remesurent ensuite à la première écriture lente de chaque marque. Les courbes haute densité ne changent pas (voir « Calibrations d'un autre calcul »). Si vous utilisez deux lecteurs, calibrez chacun : une configuration 12.9 n'avait qu'une courbe par famille. La correction « lecteur cible » est retirée : pour un autre lecteur, faites une calibration croisée (voir « Calibration croisée pour un lecteur cible »). |
| Mise à jour vers la version 12.9 | Recalibrez le lecteur qui écrit en double densité, de préférence en test fin et sur une disquette sacrifiée en bon état, puis refaites une mesure sur l'image pour chaque marque de disquette (voir « Calibrations d'un autre calcul »). |
| Mise à jour vers la version 12.8.2 | Recalibrez le lecteur qui écrit en double densité, puis refaites une mesure sur l'image (voir « Calibrations d'un autre calcul »). |
| Fenêtre « Contrôle de surface », ou réserve « support : … » dans la fenêtre de décision | La disquette de calibration est douteuse. Changez de disquette sacrifiée : « Changer de disquette » dans la première fenêtre, « Refaire sur une autre disquette » dans la seconde (voir « Le contrôle de surface de la première passe »). |
| « Le lecteur ne tourne pas à la vitesse de ce type de disquette. » | Une autre disquette n'y changera rien. Vérifiez le lecteur qui écrit : tous les types calibrables demandent un lecteur à 300 tr/min, 3,5 pouces ou 5,25 pouces double densité. |
| Comparaison des calibrations A et B : « Écart propre à une disquette (…) », sans courbe conseillée | Une troisième calibration, sur une autre disquette sacrifiée, peut trancher. |
| Calibration rapide : « Forme non conforme à la référence : … » | Si la raison est « marche déplacée ou absente entre c… et c… (autre lecteur sous la même lettre ?) », vérifiez d'abord le lecteur qui écrit. En écriture rapide, essayez l'écriture lente, qui adapte la forme de chaque face. Sinon, choisissez « Calibration complète » dans la fenêtre de décision, ou refaites la référence. |
| Calibration rapide : courbe adaptée sur la plupart de vos disquettes | La référence a peut-être été faite sur une disquette atypique. Refaites-la, en test fin, sur une disquette sacrifiée de la marque de vos disquettes habituelles. |
| Vous voulez revenir à la calibration d'avant | Cliquez sur « Revenir à une calibration précédente… », dans les options avancées de l'onglet « Écriture », et choisissez la calibration à rétablir (voir [Revenir à une calibration précédente](Configuration-et-fichiers#revenir-à-une-calibration-précédente)). |
| Calibration interrompue par une erreur de gw ou par « Arrêter » | Relancez la même calibration avec la même disquette, sans fermer l'application : « Reprendre à l'étape … » garde les passes déjà faites (voir « Reprendre une calibration interrompue »). |

### Effacer les calibrations

Le bouton « Effacer les calibrations », dans les options avancées de l'onglet « Écriture », à droite de « Revenir à une calibration précédente… », supprime toutes les courbes, communes et par tête, de toutes les familles, haute densité comprise, et de tous les lecteurs, courbes croisées comprises. Il efface aussi les niveaux de la calibration rapide et leur historique, la mémoire par marque de disquette, les facteurs mesurés sur l'image, les recalages des courbes croisées et la mémoire des dernières écritures pour un lecteur cible, ainsi que les calibrations d'un autre calcul en attente de votre choix. Depuis la 12.11, il garde vos lecteurs nommés, sans calibration, et la confirmation le dit en tête. Les profils de famille reprennent leurs valeurs d'origine, et le mode Auto les applique aussitôt. Le lecteur cible choisi dans l'onglet « Écriture » est gardé : tant qu'une nouvelle calibration croisée n'est pas faite, les écritures précompensées pour ce lecteur cible, hors profil « Manuel », et les restaurations en copie secteur pour lui sont refusées.

Une fenêtre liste les courbes concernées, avec leur lecteur, et demande confirmation : cliquez sur « Oui ». Elle rappelle que les niveaux de la calibration rapide et la mémoire par marque sont effacés aussi, ainsi que les facteurs mesurés des lecteurs, s'il y en a : « Les … facteur(s) mesuré(s) des lecteurs (mesure de la disquette sur l'image) sont effacés aussi : les écritures suivantes reprennent le facteur 1 jusqu'à une nouvelle mesure. » Elle indique aussi comment revenir en arrière, et ce que font ensuite les écritures (tableau ci-dessous). Si une courbe haute densité en fait partie, elle rappelle aussi qu'en haute densité l'écriture reprend le profil d'origine, sans calibration automatique.

**Revenir en arrière.** S'il y a au moins une courbe, la configuration est d'abord copiée dans `GreaseweazleGUI.json.ref-<famille>-<date>.bak`, à côté de `GreaseweazleGUI.json`. Ensuite, « Revenir à une calibration précédente… » rétablit les courbes de cette copie, une calibration à la fois ; les niveaux, la mémoire par marque et les facteurs mesurés effacés ne reviennent qu'en remettant la copie à la place de `GreaseweazleGUI.json`, application fermée (voir [Revenir à une calibration précédente](Configuration-et-fichiers#revenir-à-une-calibration-précédente)). Le journal confirme, par exemple :

```
Calibrations effacées : 3 courbe(s) (Standard 2 us (commune), lecteur 0 ; Standard 2 us (tête 0), écriture par le lecteur A pour le lecteur 0 ; Standard 2 us (tête 1), écriture par le lecteur A pour le lecteur 0) ; profils standard et long track remis aux valeurs d'origine (0=70:40=100:65=140 ; 0=85:20=110:40=120:65=140).
```

Le bouton est refusé pendant une opération en cours (« Opération en cours : attendre la fin de la calibration ou de l'écriture. »).

Ensuite, le mode Auto applique les profils d'origine. La suite dépend de l'écriture et du test choisi dans la liste « Calibration précomp : » :

| Écriture | « Test standard » ou « Test fin » | « Test rapide » |
|---|---|---|
| « Rapide » ou « Soignée » de la page « Écrire » | Calibration du lecteur, commune ou par tête, avec ce test, puis écriture de l'image. | Écriture refusée, rien n'est écrit ni calibré, par exemple : « Écriture refusée : le test rapide n'a pas de référence utilisable pour cette image (aucune calibration commune pour la famille Standard 2 us). Rien n'a été écrit. » |
| « ÉCRIRE LA DISQUETTE » de l'onglet « Écriture » | Écriture avec les profils d'origine, sans calibration. | Écriture refusée, comme depuis la page « Écrire ». |
| Restauration, copie secteur par secteur en double densité | Calibration de chaque tête en test fin, sur la destination ou sur une disquette sacrifiée, puis écriture de la copie. | Même chose : la restauration ne refuse pas. |
| Image haute densité | Profil d'origine haute densité, jamais de calibration automatique. | Même chose. |

Le refus du « Test rapide » vaut pour les images calibrables en double densité. Calibrez alors le lecteur depuis la carte « Calibrer le lecteur » de l'Accueil, sur une disquette sacrifiée du type à écrire. En haute densité, recalibrez depuis la même carte ou avec « Calibrer ».

Avec un lecteur cible choisi dans l'onglet « Écriture », ce tableau ne s'applique pas : sans courbe croisée, l'écriture et la restauration sont refusées, sans calibration, jusqu'à une nouvelle calibration croisée (voir [Écrire pour un lecteur cible](Écriture#écrire-pour-un-lecteur-cible)).

## En cas de problème

| Situation | Que faire |
|---|---|
| « Choisissez d'abord l'image à écrire : elle fixe la famille (cellule) et le nombre de cylindres de la calibration. » | Choisissez dans « Image : » une image du type à écrire. |
| « Calibration impossible sur un flux (.scp) : … » | Un flux n'indique pas la densité à écrire. Choisissez une image ADF, IPF, HFE ou IMG du même type. |
| « Calibration non prise en charge pour cette image haute densité (…) : … » | Normal : seule la haute densité MFM à 1 µs par cellule et à 300 tr/min se calibre. En profil « Auto (selon image) », l'image est écrite avec le profil d'origine de sa famille (« Auto : image haute densité (…) -> profil d'origine … : calibration non disponible pour cette image »). Voir [Formats et limites](Formats-et-limites). |
| « Image haute densité (…) : pas de calibration … à jour pour la famille Haute densité 1 us (…) : écriture avec le profil … » | Normal : une image haute densité n'est jamais calibrée automatiquement. Pour la calibrer, utilisez une disquette haute densité sacrifiée et la carte « Calibrer le lecteur », ou « Calibrer » (voir « Calibrer en haute densité »). |
| « Haute densité : décalage de plus de … ns à la première passe (précompensation nulle) aux cylindres … » | Le besoin de ces cylindres dépasse probablement la borne haute densité. La courbe peut y rester sous-compensée, et la fenêtre de décision signaler un plafond. Comme en double densité, une autre disquette sacrifiée en bon état dit si le besoin vient du lecteur ou du support. |
| Fenêtre « Contrôle de surface » à la première passe | La disquette de calibration semble défectueuse, ou le lecteur ne convient pas. Voir « Le contrôle de surface de la première passe ». |
| « Calibration B impossible : réglage différent de la calibration A (…). La décision sur la courbe A est rouverte. » | Un réglage a changé depuis la calibration A : lecteur, test, courbe par tête, image, type de disquette ou densité du motif. La calibration B n'est pas lancée, et la fenêtre de décision de A se rouvre. |
| « Calibration precomp : aucune mesure exploitable, profil inchangé. » | Les cylindres de test n'ont pas pu être relus, parfois sur une seule face (disquette simple face). Prenez une autre disquette double face, nettoyez les têtes, puis testez le lecteur dans « Qualité & alignement ». |
| « Calibration : le décalage ne varie pas avec la précompensation écrite, cette face n'a pas été écrite (tête ou circuit d'écriture défaillant ?). », précédé de `[tête 0]` ou `[tête 1]` | Essayez une autre disquette. Si le message persiste, la tête ou le circuit d'écriture du lecteur est en cause. |
| `Disk is Write Protected` dans une ligne de gw, puis « Calibration precomp interrompue. » | Fermez la fenêtre de protection de la disquette, puis relancez. Le message n'apparaît qu'après le préchauffage, au premier effacement ou à la première écriture. En double densité, le journal note aussi « ERREUR : l'effacement a échoué (« Command Failed » de gw, code 0) : … ». |
| « Calibration non prise en charge pour le format … : … » | Normal : la calibration ne sait pas mesurer ce format (FM, GCR, secteurs durs, 360 tr/min…). Les écritures « Rapide » et « Soignée » de la page « Écrire » l'écrivent sans calibration ; un format FM, GCR ou à codage propre est de plus écrit sans précompensation, sauf avec le profil « Manuel » (voir [Images FM, GCR et codages propres](Écriture#images-fm-gcr-et-codages-propres)). Voir [Formats et limites](Formats-et-limites#formats-gw-et-calibration). |
| « Image … en codage … : pas de calibration (elle ne mesure que le MFM), écriture sans précompensation. » | L'image est reconnue FM, GCR ou à codage propre à son extension ou à son en-tête, sans format choisi. Normal : écrivez-la sans calibrer. |
| « Préchauffage du lecteur … arrêté après 2 lectures de suite sans aboutir (Greaseweazle, lecteur ou disquette absent ?) : … » | La calibration a commencé quand même. Si sa première commande échoue, vérifiez le Greaseweazle, le lecteur qui écrit et la disquette insérée. |
| « Calibration : avertissement validé automatiquement après 120 s sans réponse. » | La case « Écriture sans surveillance » était cochée et personne n'a répondu : la disquette à écrire ou de destination a reçu le motif, puis l'image. Pour l'épargner, laissez cette case décochée et cochez celle de la disquette sacrifiée dans l'avertissement, ou calibrez d'abord avec « Calibrer » sur une disquette sacrifiée. |
| « Écriture refusée : le test rapide n'a pas de référence utilisable pour cette image (…). Rien n'a été écrit. » | Le « Test rapide » n'a pas de calibration complète de référence pour ce lecteur et cette famille. Faites-la sur une disquette sacrifiée, par la carte « Calibrer le lecteur » de l'Accueil, puis relancez l'écriture (voir « La calibration rapide »). |
| « Adaptation refusée : …. Courbe de la référence décalée conservée. » | La forme de la disquette n'a pas pu être adaptée de façon sûre : l'image reçoit la courbe de la référence, décalée de son niveau. Si la fenêtre de décision propose « Calibration complète », la référence elle-même est peut-être en cause. |
| « Forme non mémorisée pour la marque « … » : cette disquette s'en écarte (…). … » | La disquette ne ressemble pas à la marque choisie dans l'avertissement. Rien n'est à faire pour cette écriture ; à la prochaine calibration rapide, choisissez la bonne marque, ou « (non précisée) ». |
| « Configuration sauvegardée avant le remplacement de la référence … du … : … » | Information : une copie de la configuration est faite avant chaque nouvelle calibration complète qui remplace une courbe. Voir [Revenir à une calibration précédente](Configuration-et-fichiers#revenir-à-une-calibration-précédente). |
| Restauration : « Remarque sur cette calibration : mesurée sur le lecteur A. … », étape « Calibrer le lecteur si nécessaire » en orange | La restauration utilise la calibration existante malgré la réserve, puis contrôle la copie. Avant la prochaine, recalibrez avec « Calibrer », « Écriture lente » cochée, de préférence en test fin, sur une disquette sacrifiée. |
| « Écriture annulée : résultat de calibration refusé. » | L'image n'a pas été écrite, et la calibration précédente, ou le profil de la référence en calibration rapide, est rétablie. Recalibrez en test fin, ou sur une autre disquette. |
| « Calibration : zone … non complétée (2 zones et 30 cylindres au plus) : test fin conseillé. » | Refaites la calibration en « Test fin : tous les cylindres ». |
| « Calibration faite sur une disquette sacrifiée dont le besoin dépasse 300 ns : … » | L'écriture se poursuit, et le contrôle après écriture juge la copie. Recalibrez ensuite sur une disquette sacrifiée en bon état (voir « Besoin au-delà de 300 ns »). |
| « Calibration rapide : moins de 3 cylindres mesurables, niveau impossible à estimer. », ou « Calibration rapide : une face ne réagit pas à la précompensation (voir le journal). » | L'image n'est pas écrite, et une restauration s'arrête. Nettoyez les têtes, essayez une autre disquette, puis vérifiez le lecteur. |
| « Plafond de … ns atteint aux cylindres … avec le niveau de cette disquette … » | Cette disquette est probablement fatiguée. Pour une image importante, préférez une disquette en meilleur état. |
| « Calibrations d'un autre calcul : décision remise au prochain démarrage ; elles ne sont pas utilisées d'ici là. » | En attendant, les écritures se comportent comme après « Recalibrer (conseillé) » (tableau de [Effacer les calibrations](#effacer-les-calibrations)) : prévoyez une disquette sacrifiée pour toute calibration. La fenêtre se rouvre au prochain démarrage. |
| « Mesure sur l'image non faite (…) : calibration rapide au motif avant cette écriture. » | L'image ou le contexte ne se prête pas à la mesure sur l'image, pour la raison entre parenthèses : la calibration rapide au motif la remplace si elle est possible, puis le facteur du lecteur s'applique. Voir « Limites de la mesure sur l'image ». |
| « [tête …] Optimum à la borne basse du plan (0,25) ou en dessous : k = 0,25 retenu. » | La meilleure marge est au niveau le plus bas, ou au-dessous : cette disquette, sur ce lecteur, se relit mieux avec peu de précompensation. Le facteur retenu est la borne. Rien n'est à faire ; si cela revient sur toutes vos disquettes, vérifiez la courbe du lecteur, peut-être calibrée sur une disquette fatiguée. |
| « Facteurs de précompensation mesurés sur l'image : … mesure(s) du lecteur …, faite(s) avec un autre calcul de calibration, ne sont plus appliquées. … », au démarrage | Le calcul de calibration a changé, par exemple au passage à la version 12.8.2, 12.9 ou 12.10. Recalibrez le lecteur, puis faites une écriture lente avec la mesure « sur l'image à écrire ». D'ici là, une écriture sans mesure utilise le facteur 1. |
| « Vérification … : erreur de modèle aux forts besoins : … : … cylindre(s) corrigé(s) à leur zéro mesuré, même dans la tolérance (…). », ou « … pente du résidu avec la valeur écrite … : aucune correction. », ou « … pas d'erreur de modèle aux forts besoins : … » | Information, calcul 12.10 : au-delà du niveau mesuré par les passes, la vérification mesure la pente du résidu avec la valeur écrite et corrige les cylindres que la droite écarte de plus de 2 ns. Rien à faire : la correction est contrôlée par la vérification suivante (voir « L'erreur de modèle aux forts besoins »). |
| « Facteur de la tête … ramené de … à … (il va de 0 à 4,0). » | Le facteur de cette tête sort de sa plage : il est ramené à la borne la plus proche, et l'écriture se fait avec cette valeur. Rien n'est à faire. |
| « Écriture refusée : Aucune courbe croisée A → 0 pour la famille … : lancez « Calibrer pour un lecteur cible… » … » | Un lecteur cible est choisi dans l'onglet « Écriture », mais aucune courbe croisée n'existe pour ce couple de lecteurs et cette famille. Rien n'a été écrit. Faites la calibration croisée, ou choisissez « (même lecteur) » dans la liste « Lecteur cible : » (voir « Calibration croisée pour un lecteur cible »). |
| « [tête …] Facteur par l'asymétrie non déterminé (…) : la marge décide. » | L'asymétrie relue n'a pas donné de facteur assez sûr, pour la raison entre parenthèses : trop peu de cylindres lisibles à deux niveaux, pente trop faible ou anormale, incertitude trop grande, facteur hors plage. La marge de lecture décide, puis, depuis la 12.13, le facteur repris de l'autre tête si elle est mesurée, puis le facteur de la marque, puis 1. Rien n'est à faire ; si cela revient souvent, nettoyez les têtes ou essayez une disquette en meilleur état. |
| « Facteurs mesurés sur l'image avant la 12.11 : le facteur se règle désormais par l'asymétrie de lecture, ils ne sont plus appliqués. … », au démarrage | Rien à recalibrer : refaites une mesure sur l'image pour chaque marque. D'ici là, une écriture sans mesure prend le facteur 1. |
| « Calibration interrompue à l'étape … (…) : …. Passes faites, gardées en mémoire : …. » | Corrigez la cause, puis relancez la même calibration avec la même disquette, sans fermer l'application : la fenêtre « Reprendre la calibration interrompue ? » propose de reprendre à cette étape (voir « Reprendre une calibration interrompue »). |
| « Écriture pour le lecteur cible … : …, facteur 1,00 ; pas de courbe propre du lecteur … pour cette famille : courbe croisée telle quelle. » | Le lecteur qui écrit n'a pas sa courbe pour la famille de l'image : le facteur par cylindre ne peut pas s'appliquer. Calibrez-le pour cette famille, sur une disquette sacrifiée (voir « Écrire avec le facteur par cylindre »). |
| « Recalage de la courbe croisée … → … sur cette relecture non proposé : …. » | La relecture par le lecteur cible ne remplit pas la règle, pour la raison donnée : mesurez toute la disquette, mêmes cylindres et mêmes têtes que l'écriture, par une mesure simple ; une écriture faite avec le facteur de la marque n'apprend pas le recalage ; depuis la 12.14, une variation de moins de 2 ns n'est pas proposée (voir « Recaler la courbe croisée sur une relecture par le lecteur cible »). |
| « Tête … : recalage au plafond de ± 32 ns, l'écart dépasse ce qu'un recalage corrige : refaites la calibration croisée … → … (…). » | Le recalage de cette tête a atteint son plafond : la courbe croisée ne correspond plus au besoin du lecteur cible. Refaites la calibration croisée, de préférence en test fin, sur une disquette sacrifiée en bon état (voir « Quand la refaire »). |
| « Calibration croisée arrêtée à votre demande (échange … annulé) ; la disquette est dans le lecteur …. » | Vous avez annulé une fenêtre d'échange de disquette. Rien de plus n'a été écrit, et aucune courbe croisée n'est enregistrée. Relancez « Calibrer pour un lecteur cible… » avec la disquette sacrifiée dans le lecteur qui écrit. |

Pour les autres messages, voir [Dépannage](Dépannage).
