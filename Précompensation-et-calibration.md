# Précompensation et calibration

## En bref

Sur une disquette, les données sont de minuscules changements d'aimantation, alignés le long de chaque piste. Ces changements s'appellent des transitions. Comme des aimants posés trop près les uns des autres, deux transitions voisines se repoussent légèrement : à la relecture, elles ne sont plus exactement à leur place. Ce phénomène s'appelle le décalage de pic.

La **précompensation** corrige ce défaut au moment de l'écriture. Elle décale très légèrement certaines transitions, à la manière d'un archer qui vise un peu contre le vent, pour qu'elles retombent au bon endroit. Le « vent » souffle plus fort vers le centre de la disquette, où les pistes sont plus courtes et les bits plus serrés. Il faut donc davantage de précompensation sur les derniers cylindres, c'est-à-dire les pistes les plus proches du centre (voir le [Glossaire](Glossaire)).

La bonne valeur dépend de votre lecteur. La **calibration** la mesure : l'application écrit un motif de test sur une disquette, le relit, mesure le décalage et en déduit une valeur pour chaque cylindre. Comme elle réécrit ce motif plusieurs fois sur les mêmes pistes, utilisez de préférence une **disquette sacrifiée**, c'est-à-dire une disquette sans valeur pour vous (voir « Quelle disquette utiliser » ci-dessous).

## Faut-il intervenir ?

En général, non.

- **Bibliothèque.** Les boutons « Écriture rapide » et « Écriture lente » vérifient qu'une calibration existe pour ce type d'image. S'il n'y en a pas, ils la lancent automatiquement, après un avertissement (voir « L'avertissement avant chaque calibration » ci-dessous). Par défaut, la disquette à écrire reçoit d'abord le motif de test, puis l'image : aucune disquette supplémentaire n'est nécessaire. Pour l'épargner, vous pouvez faire la calibration sur une disquette sacrifiée : l'application vous demande ensuite de remettre la disquette à écrire.
- **Restauration.** Pour une copie secteur en double densité, l'onglet « Restauration » utilise la calibration existante du lecteur et ne la refait jamais : les courbes par tête si elles sont à jour, sinon la courbe commune aux deux têtes. Il ne lance une calibration par tête, en test fin, que si aucune calibration n'existe pour ce type d'image. Une réserve sur la calibration utilisée, par exemple une mesure faite sur un autre lecteur que celui de destination, est seulement signalée : dans le journal et sur l'étape « Calibrer le lecteur si nécessaire ». Voir [Restaurer une disquette](Restaurer-une-disquette).
- **Ensuite.** Une calibration est enregistrée. Le profil « Auto (selon image) » de l'onglet « Écriture » la réutilise à chaque écriture d'une image du même type.

Le bouton « ÉCRIRE LA DISQUETTE » de l'onglet « Écriture » ne lance jamais de calibration de lui-même. Il écrit avec le profil affiché dans les champs de précompensation, comme « Précompensation (--precomp) : ». Sans calibration, ce profil contient les valeurs d'origine, mesurées par l'auteur sur un autre lecteur (celui d'un Amiga 600) : elles ne tiennent pas compte du vôtre.

Une intervention n'est nécessaire que dans les cas ci-dessous.

## Quand recalibrer

| Situation | Que faire |
|---|---|
| Installation d'un nouveau lecteur, ou remplacement de l'ancien. | Cliquez sur « Effacer les calibrations » dans l'onglet « Écriture ». La prochaine « Écriture rapide » ou « Écriture lente », ou la prochaine restauration, recalibrera automatiquement le lecteur. L'application ne peut pas reconnaître un lecteur : aucun lecteur de disquette ne fournit d'identifiant lisible. Sans cet effacement, la restauration utiliserait la calibration de l'ancien lecteur, sans rien signaler s'il portait la même lettre. |
| Utilisation alternée de deux lecteurs, par exemple A et B. | Les calibrations sont enregistrées une seule fois par type d'image, pas par lecteur : la dernière mesurée s'applique à tous. Ni les boutons de la Bibliothèque ni la restauration ne recalibrent dans ce cas. La restauration le signale seulement, par une remarque « mesurée sur le lecteur A » (voir « En cas de problème »). Avant d'écrire ou de restaurer avec l'autre lecteur, recalibrez-le avec « Calibrer » (voir le pas à pas ci-dessous), « Écriture lente » cochée si vous allez restaurer. |
| Le journal affiche « Calibration non convergée aux cylindres … », ou la ligne de calibration et la fenêtre « Courbe » affichent « NON CONVERGÉE ». | Refaites une calibration avec « Test fin : tous les cylindres », ou essayez une autre disquette. |
| Le [contrôle après écriture](Contrôle-après-écriture) trouve souvent des pistes faibles sur les derniers cylindres. | C'est sur ces cylindres que la précompensation compte le plus. Une calibration en test fin peut améliorer le résultat. |

## Quelle disquette utiliser

Une calibration écrit le motif de test quatre à six fois sur les mêmes pistes, sur les deux faces. Ces écritures répétées sollicitent la couche magnétique de la disquette et peuvent la fatiguer. Utilisez donc de préférence une **disquette sacrifiée** : une disquette vierge ou sans valeur pour vous, dont tout le contenu sera perdu. N'utilisez jamais l'original que vous voulez copier : l'application ne contrôle pas la disquette sacrifiée, et la calibration écraserait l'original.

- **Avec le bouton « Calibrer »**, insérez une disquette sacrifiée double densité (DD), double face. Considérez tout son contenu comme perdu : les cylindres de test sont écrasés sur les deux faces à chaque passe, et le test fin les écrit tous.
- **Avec la Bibliothèque ou la restauration**, la calibration a lieu juste avant l'écriture, et la fenêtre d'avertissement vous laisse le choix :
  - laisser la disquette insérée, c'est-à-dire la disquette à écrire ou la disquette de destination. Elle reçoit d'abord le motif de test, puis l'image : aucune disquette supplémentaire n'est nécessaire ;
  - l'épargner : cochez la case « J'ai inséré une disquette sacrifiée … », remplacez-la par une disquette sacrifiée, puis lancez la calibration. À la fin, l'application vous demande de remettre la disquette à écrire ou la disquette de destination.
- Choisissez-la du même type que les disquettes que vous écrirez ensuite. La calibration mesure le lecteur avec cette disquette : plus elle leur ressemble, plus le résultat est représentatif.
- Évitez une disquette abîmée. Si les cylindres de test sont illisibles, la calibration n'obtient aucune mesure et le profil reste inchangé.
- Retirez la protection en écriture. Sur une 3,5", la fenêtre doit être fermée.

## L'avertissement avant chaque calibration

Avant toute calibration, qu'elle soit lancée par le bouton « Calibrer », par les boutons « Écriture rapide » et « Écriture lente » de la Bibliothèque ou par une restauration, la fenêtre « Calibration precomp » s'ouvre avec un son d'avertissement. Rien n'est écrit tant qu'elle est ouverte.

![Fenêtre d'avertissement Calibration precomp pendant une restauration](images/calibration-avertissement.png)

*La fenêtre « Calibration precomp » pendant une restauration de `Workbench 1.3 - original.adf` : calibration par tête en test fin, 5 passes prévues, durée estimée 19 min, avec la case de la disquette sacrifiée. Capture faite avec un gw simulé.*

De haut en bas, la fenêtre contient :

| Zone | Ce qu'elle indique |
|---|---|
| « Calibration automatique avant l'écriture : la disquette insérée reçoit d'abord le motif de test, puis l'image. » | Seulement quand une écriture suit la calibration (Bibliothèque ou restauration). |
| « Calibration de la précompensation sur le lecteur … » et les trois lignes suivantes | Le lecteur, le type de test, l'image, sa famille, les cylindres de test et la durée estimée. Le détail ligne par ligne est dans l'exemple 2 ci-dessous. |
| « ATTENTION : la calibration écrit le motif de test sur les mêmes pistes à chaque passe (5 passes prévues). Ces écritures répétées sollicitent le support magnétique et peuvent le fatiguer. » | La raison pour laquelle une disquette sacrifiée est préférable. |
| La consigne | Bouton « Calibrer » : « Insère de préférence une disquette sacrifiée (vierge ou sans valeur), puis valide. ». Avant une écriture : « Pour épargner la disquette à écrire, coche la case ci-dessous (le compte à rebours s'arrête), remplace-la par une disquette sacrifiée (sans valeur, jamais l'original), puis clique « Lancer la calibration » : … ». Pendant une restauration, le texte parle de « la disquette de destination ». |
| La case « J'ai inséré une disquette sacrifiée : me redemander la disquette à écrire après la calibration » | Seulement avant une écriture. Pendant une restauration, elle se termine par « me redemander la disquette de destination après la calibration ». |
| La ligne orange « Sans réponse, la calibration démarre automatiquement dans 120 s. » | Le compte à rebours, mis à jour chaque seconde. |
| Les boutons « Lancer la calibration » et « Annuler » | La touche Entrée équivaut à « Lancer la calibration ». La touche Échap et la croix de la fenêtre équivalent à « Annuler ». |

**Le compte à rebours.** Sans réponse au bout de 120 secondes, la calibration démarre comme si vous aviez cliqué sur « Lancer la calibration », avec la disquette insérée. Le journal le note : `Calibration : avertissement validé automatiquement après 120 s sans réponse.` Ainsi, une écriture ou une restauration lancée sans surveillance ne reste pas bloquée. Cocher la case arrête le compte à rebours : la ligne orange devient « Compte à rebours arrêté : insère la disquette sacrifiée, puis clique « Lancer la calibration ». », et la fenêtre attend votre clic sans limite de temps. Avec le bouton « Calibrer », la fenêtre n'a pas de case et le compte à rebours ne s'arrête pas : insérez la disquette sacrifiée avant de cliquer sur « Calibrer ».

**« Annuler ».** Rien n'est écrit. Avant une écriture, le journal indique `Écriture annulée : la calibration n'a pas été lancée.` Depuis la Bibliothèque, l'image n'est pas écrite. Pendant une restauration, celle-ci s'arrête à l'étape « Calibrer le lecteur si nécessaire », avant toute écriture de l'image : l'étape est marquée en échec (✗) avec « l'écriture n'a pas démarré (calibration refusée ou annulée ? voir le journal) », et la disquette de destination n'est pas modifiée. Pour reprendre, relancez la restauration.

### Pas à pas : épargner la disquette à écrire (Bibliothèque)

Situation : vous écrivez une image depuis la Bibliothèque, aucune calibration n'existe encore pour ce type d'image, et la disquette à écrire est déjà dans le lecteur A.

1. La fenêtre « Calibration precomp » s'ouvre. Avant la fin du compte à rebours de 120 secondes, cochez « J'ai inséré une disquette sacrifiée : me redemander la disquette à écrire après la calibration ». Le compte à rebours s'arrête.
2. Retirez la disquette à écrire et insérez une disquette sacrifiée, jamais l'original.
3. Cliquez sur « Lancer la calibration ». Le journal confirme : `Calibration sur une disquette sacrifiée : la disquette à écrire sera redemandée avant l'écriture.`
4. À la fin de la calibration, une fenêtre « Calibration precomp » affiche :

   ```
   Calibration terminée.

   Retire la disquette sacrifiée du lecteur A et insère la disquette à écrire, puis clique OK pour écrire l'image.
   Annuler : l'image n'est pas écrite.
   ```

   Cette fenêtre n'a pas de compte à rebours : elle attend votre retour.
5. Échangez les disquettes, puis cliquez sur « OK ». Le journal écrit `Calibration terminée : écriture de l'image avec le profil obtenu.` et l'écriture démarre.

Si vous cliquez sur « Annuler » à l'étape 4, le journal indique `Écriture annulée : la disquette à écrire n'a pas été remise après la calibration.` La calibration reste enregistrée : insérez la disquette à écrire et relancez l'écriture avec le même bouton de la Bibliothèque. Elle démarre alors sans nouvelle calibration.

### Pendant une restauration

La case porte sur la disquette de destination. Si vous la cochez et insérez une disquette sacrifiée, la restauration revient, une fois la calibration terminée, à l'étape « Changer de disquette ». Le journal note `Restauration : calibration terminée sur la disquette sacrifiée.` et l'onglet affiche :

```
Calibration terminée. Retire la disquette sacrifiée du lecteur A et insère la disquette de DESTINATION : tout son contenu sera remplacé. Elle sera de nouveau vérifiée avant l'écriture. Puis clique « Continuer ».
```

Après « Continuer », l'application relit le cylindre 0 de la disquette insérée et refuse d'écrire s'il s'agit de l'original. Elle écrit ensuite l'image sans recalibrer. Le détail est dans [Restaurer une disquette](Restaurer-une-disquette).

## Pas à pas : calibrer manuellement

1. Ouvrez l'onglet « Écriture ».
2. Dans « Image : », choisissez avec le bouton « ... » une image du type que vous allez écrire, par exemple un ADF d'Amiga. Son contenu n'est pas écrit : elle fixe seulement la densité et le nombre de cylindres.
3. Choisissez le type de courbe avec la case « Écriture lente » :
   - **décochée** : une courbe commune aux deux têtes, celle qu'utilisent « Écriture rapide », et « ÉCRIRE LA DISQUETTE » quand « Écriture lente » est décochée ;
   - **cochée** : une courbe par tête, celle qu'utilisent « Écriture lente » et la restauration. Voir [Écriture lente](Écriture-lente).
4. Dans la liste « Calibration précomp : », choisissez :
   - « Test standard : 1 cylindre sur 10 » : quelques minutes ;
   - « Test fin : tous les cylindres » : un quart d'heure environ, plus précis.
5. Vérifiez le lecteur choisi dans la liste « Lecteur : » du bandeau supérieur, puis insérez la disquette sacrifiée dans ce lecteur. Faites-le avant l'étape suivante : la fenêtre d'avertissement lance la calibration d'elle-même au bout de 120 secondes.
6. Cliquez sur « Calibrer ». La fenêtre « Calibration precomp » résume l'opération et rappelle l'usure du support. Cliquez sur « Lancer la calibration » pour la lancer, ou sur « Annuler » pour y renoncer.
7. Suivez la progression sous la ligne de calibration : une barre et un texte du type `Calibration : passe 1/5, 0 ns, écriture  -  0 %  -  reste environ …`.
8. À la fin, le texte devient `Calibration terminée en …` et la fenêtre « Courbe » s'ouvre. Vérifiez-la à l'aide des trois critères de l'exemple ci-dessous.

Aucune autre action n'est nécessaire. Le profil est enregistré, et le profil « Auto (selon image) » l'appliquera aux prochaines écritures.

Pour interrompre l'opération, cliquez sur « Arrêter » dans la barre inférieure. Le profil n'est alors pas modifié.

## Exemple 1 : après un changement de lecteur

Un nouveau lecteur vient d'être branché en A, et l'image à écrire est `D:\Amiga\Workbench 1.3.adf`.

1. Dans l'onglet « Écriture », cliquez sur « Effacer les calibrations ». Une fenêtre liste les courbes enregistrées et les profils d'origine, puis demande confirmation : cliquez sur « Oui ». Le journal confirme, par exemple :

   ```
   Calibrations effacées : 3 courbe(s) (Standard 2 us (commune), Standard 2 us (tête 0), Standard 2 us (tête 1)) ; profils standard et long track remis aux valeurs d'origine (0=70:40=100:65=140 ; 0=85:20=110:40=120:65=140).
   ```

   - « Standard 2 us (commune) » : la courbe commune aux deux têtes.
   - « (tête 0) », « (tête 1) » : les courbes par tête de l'écriture lente.
   - Les deux profils entre parenthèses sont les valeurs d'origine, réappliquées en attendant une nouvelle calibration.

2. Dans l'onglet « Bibliothèque », sélectionnez l'image et cliquez sur « Écriture lente ». Le journal annonce :

   ```
   Aucune calibration par tête pour la famille Standard 2 us : calibration automatique, puis écriture.
   ```

3. La fenêtre « Calibration precomp » commence par `Calibration automatique avant l'écriture : la disquette insérée reçoit d'abord le motif de test, puis l'image.` Pour calibrer sur la disquette à écrire, cliquez sur « Lancer la calibration ». Pour l'épargner, suivez plutôt « Pas à pas : épargner la disquette à écrire (Bibliothèque) » ci-dessus.
4. À la fin de la calibration, le journal écrit `Calibration terminée : écriture de l'image avec le profil obtenu.` et l'écriture démarre aussitôt, sur la même disquette. La fenêtre « Courbe » ne s'ouvre pas : cliquez sur « Courbe » dans l'onglet « Écriture » pour l'afficher.

## Exemple 2 : une calibration manuelle, ligne par ligne

Lecteur A, image `Workbench 1.3.adf`, « Écriture lente » décochée, « Test standard : 1 cylindre sur 10 ». Après un clic sur « Calibrer », la fenêtre d'avertissement affiche :

```
Calibration de la précompensation sur le lecteur A (test standard, un cylindre sur 10).

Image : Workbench 1.3.adf, famille Standard 2 us, 80 cylindres d'après l'image.
Motif de test : données pseudo-aléatoires générées à la densité de l'image, son contenu n'est pas écrit.
Cylindres de test : 0,10,20,30,40,50,60,70,79 (2 faces), ÉCRASÉS à chaque passe. Durée estimée : 2 min pour 5 passes.

ATTENTION : la calibration écrit le motif de test sur les mêmes pistes à chaque passe (5 passes prévues). Ces écritures répétées sollicitent le support magnétique et peuvent le fatiguer.

Insère de préférence une disquette sacrifiée (vierge ou sans valeur), puis valide.

Sans réponse, la calibration démarre automatiquement dans 120 s.
```

- « lecteur A » : le lecteur choisi dans le bandeau.
- « famille Standard 2 us » : le type d'image. Un ADF utilise des cellules de 2 µs, la durée d'un bit sur la disquette. Certains IPF ou HFE à cellules plus courtes relèvent de la famille « Long track 1,89 us ». Chaque famille a sa propre calibration.
- « 80 cylindres d'après l'image » : déduit de la taille de l'ADF, 901 120 octets.
- « Cylindres de test » : de 0 à 70 de dix en dix, plus le dernier, le 79. En test fin, ce serait 0-79.
- « Durée estimée » et « 5 passes prévues » : la première estimation de l'application, trois passes de mesure et deux de vérification. La barre de progression la corrige ensuite avec les durées réellement mesurées. Selon les mesures, la calibration compte de quatre à six passes.
- « ATTENTION … » et « Insère de préférence une disquette sacrifiée … » : voir « Quelle disquette utiliser ». Lancée par « Calibrer », la calibration n'est suivie d'aucune écriture : la fenêtre ne propose donc pas la case de la disquette sacrifiée.
- « Sans réponse, la calibration démarre automatiquement dans 120 s. » : la ligne orange du compte à rebours, sous le texte, au-dessus des boutons « Lancer la calibration » et « Annuler ».

Le journal affiche ensuite (les valeurs mesurées sont remplacées par « … ») :

```
=== Calibration precomp : lecteur A, image Workbench 1.3.adf (Standard 2 us, test standard, un cylindre sur 10) ===
Cylindres de test : 0,10,20,30,40,50,60,70,79 (80 cylindres d'après l'image)
Motif de test : HFE de données pseudo-aléatoires généré, 80 cylindres, 101344 cellules par piste (ADF, horloge AmigaDOS de gw), soit 1973.5 ns par cellule à 300 tr/min. L'image ne fixe que la densité et le nombre de cylindres, son contenu n'est pas écrit.
Calibration : passe de mesure 1/3, precomp 0 ns
>>> gw write --drive=A --pre-erase --no-verify --tracks=c=0,10,20,30,40,50,60,70,79:h=0-1 --precomp 0=0 "…\Temp\GreaseweazleGUI\precomp-pattern.hfe"
>>> gw read --drive=A --revs=3 --tracks=c=0,10,20,30,40,50,60,70,79:h=0-1 "…\Temp\GreaseweazleGUI\precomp-calib.scp"
  0 ns : décalage résiduel moyen … ns (de … à …), score jitter moyen …, 9 cylindre(s)
Calibration : passe de mesure 2/3, precomp 100 ns
…
Pente moyenne : … ns de décalage par ns de precomp ; estimation par cylindre : c0=… c10=… … c79=…
Courbe ajustée : … (écart réduit …), de … ns au cylindre 0 à … ns au cylindre 79 ; profil : 0=…
Calibration : passe de vérification 1/2, profil 0=…
…
Résidu après vérification (ns, tolérance 4, élargie à 3 erreurs-types si la mesure est plus bruitée) : c0=… c10=… …
Calibration terminée : profil Standard 2 us = 0=…
  Précomp cylindres 0-9 : … ns
…
Profil enregistré dans la configuration et appliqué par le mode Auto à toute image Standard 2 us.
```

| Ligne | Signification |
|---|---|
| `=== Calibration precomp : … ===`, `Cylindres de test : …` | Le rappel de la fenêtre d'avertissement : lecteur, image, famille, type de test, puis les cylindres testés. |
| `Motif de test : …` | Le fichier écrit n'est pas votre image, mais un motif généré à la même densité (101 344 cellules par piste pour un ADF). |
| `passe de mesure 1/3, precomp 0 ns` | Trois passes écrivent le motif avec 0, puis 100, puis 200 ns de précompensation. |
| `gw write …` | `--drive=A` : le lecteur. `--pre-erase` : chaque piste est effacée avant d'être écrite. `--no-verify` : pas de vérification par gw, puisque la calibration relit juste après. `--tracks=c=…:h=0-1` : seulement les cylindres de test, sur les deux têtes. `--precomp 0=0` : 0 ns à partir du cylindre 0, donc sur toutes les pistes écrites. |
| `gw read --revs=3 …` | Relit chaque piste testée sur trois tours de disque, en flux brut, dans un fichier temporaire. |
| `0 ns : décalage résiduel moyen …` | Le décalage mesuré à cette valeur. Positif : précompensation insuffisante. Négatif : excessive. Zéro : idéal. « 9 cylindre(s) » : les cylindres mesurés. Une mention `, illisibles : …` liste ceux qui n'ont pas pu l'être. |
| `Pente moyenne : … ; estimation par cylindre : c0=…` | La pente indique de combien le décalage varie quand la précompensation augmente de 1 ns. Elle est négative : davantage de précompensation réduit le décalage. Suit, pour chaque cylindre testé, la valeur qui annule le décalage. Un `*` signale une valeur extrapolée, un `^` une valeur plafonnée à 0 ou 300 ns : elles sont moins fiables. |
| `Courbe ajustée : …` | La courbe qui relie ces valeurs, et le profil `--precomp` qui en découle. |
| `passe de vérification` | Le profil obtenu est écrit puis relu pour contrôler le résultat. Une seconde vérification a lieu si des cylindres ont dû être corrigés. |
| `Résidu après vérification` | Le décalage restant. Une valeur proche de zéro indique un bon résultat. |
| `Calibration terminée : profil …` | Le profil final, puis la valeur retenue pour chaque cylindre, dix par ligne. La dernière ligne confirme que le profil est enregistré et que le mode Auto l'appliquera. |

Si le journal contient aussi `Calibration non convergée aux cylindres …`, `Écart à la courbe de plus de 15 ns …` ou `Valeurs peu fiables : …`, consultez l'exemple suivant.

## Exemple 3 : lire la fenêtre « Courbe » en trois critères

La fenêtre, intitulée par exemple « Courbe de précompensation - Standard 2 us » pour un ADF (suivi de « , une courbe par tête » en écriture lente), s'ouvre à la fin d'une calibration lancée par « Calibrer ». Elle peut être rouverte à tout moment avec le bouton « Courbe » de l'onglet « Écriture » : celui-ci affiche la courbe du type de l'image choisie.

![Fenêtre Courbe en écriture lente, données de simulation](images/courbe-par-tete.png)

*Données de simulation, capture d'une version précédente. La version actuelle ajoute à la légende les symboles « mesure encadrée », « extrapolée », « plafonnée », « écart > 15 ns et > 3 incertitudes » et « au-delà des mesures ».*

En haut, le titre rappelle la famille, le lecteur et la date de la calibration, par exemple « Standard 2 us : lecteur A, 14/10/2026 21:41, une courbe par tête ». Le graphique montre la précompensation en ns (axe vertical) pour chaque cylindre (axe horizontal). Chaque point est une mesure, avec une barre d'incertitude. La ligne est la valeur retenue, cylindre par cylindre. En écriture lente, la tête 0 est en bleu et la tête 1 en orange.

Une calibration est bonne si les trois critères sont remplis :

1. **Le titre ne contient pas « NON CONVERGÉE » en rouge.** Sinon, après la dernière vérification, le décalage restait trop grand sur au moins un cylindre, ou ce cylindre n'a pas pu être relu. Refaites un test fin, ou essayez une autre disquette. Vérifiez également que le lecteur et la date indiqués correspondent bien à votre lecteur actuel.
2. **Aucun point n'est entouré d'un anneau rouge.** Un anneau rouge signale un cylindre dont la mesure s'écarte de la courbe de plus de 15 ns et de plus de trois incertitudes. La courbe monte toujours vers le centre du disque : elle lisse un besoin qui ne suit pas cette règle. Un test fin mesure chaque cylindre et permet de vérifier.
3. **Les points sont surtout pleins, et la courbe reste hors de la zone hachurée.** Un point plein est une valeur encadrée par deux mesures, donc fiable. Un rond creux est une valeur extrapolée, un carré une valeur plafonnée à 0 ou 300 ns. La zone hachurée couvre les valeurs au-dessus de la plus forte précompensation essayée : là, la courbe n'est qu'extrapolée.

Sous le graphique, le tableau donne le profil `--precomp`, la valeur retenue pour chaque cylindre et, pour chaque mesure, son origine, son écart à la courbe et le résidu de vérification. Ce texte peut être sélectionné et copié.

## En cas de problème

| Message ou symptôme | Cause | Que faire |
|---|---|---|
| « Choisis d'abord l'image à écrire : elle fixe la famille (cellule) et le nombre de cylindres de la calibration. » | Aucune image dans le champ « Image : ». | Choisissez une image du type à écrire. |
| « Calibration impossible sur un flux (.scp) : … » | Un flux SCP ou RAW n'indique pas à quelle densité écrire. | Choisissez une image ADF, IPF, HFE ou IMG du même type. |
| « Calibration non prise en charge pour une image haute densité (…) » | La calibration ne traite que la double densité. | Ce comportement est normal. Une image haute densité s'écrit avec le profil courant. Voir [Formats et limites](Formats-et-limites). |
| « Calibration precomp : aucune mesure exploitable, profil inchangé. » | Les cylindres de test n'ont pas pu être relus. En calibration par tête, une ligne `[tête 1] Calibration : aucune mesure exploitable pour estimer la précompensation.` la précède souvent : la face 1 est illisible, par exemple sur une disquette simple face. | Utilisez une autre disquette, double face, et nettoyez les têtes du lecteur. Testez le lecteur avec l'onglet « Qualité & alignement ». |
| « [tête 1] Calibration : le décalage ne varie pas avec la précompensation écrite, cette face n'a pas été écrite (tête ou circuit d'écriture défaillant ?). » | La face relue n'a pas changé d'une passe à l'autre : elle n'a pas été écrite. | Essayez une autre disquette pour confirmer. Si le message persiste, la tête ou le circuit d'écriture du lecteur est en cause. |
| Une ligne de gw qui finit par `Disk is Write Protected`, puis « ERREUR : opération incomplète, … » et « Calibration precomp interrompue. » | La disquette est protégée en écriture. | Fermez la fenêtre de protection, puis relancez l'opération. |
| « Écriture annulée : la calibration n'a pas été lancée. » | Clic sur « Annuler », touche Échap ou croix dans la fenêtre d'avertissement ouverte depuis la Bibliothèque ou pendant une restauration. Une restauration échoue alors à l'étape « Calibrer le lecteur si nécessaire ». | Rien n'a été écrit. Relancez l'écriture ou la restauration, puis cliquez sur « Lancer la calibration ». |
| « Écriture annulée : la disquette à écrire n'a pas été remise après la calibration. » | Après une calibration sur une disquette sacrifiée, clic sur « Annuler » dans la fenêtre « Calibration terminée. … ». | L'image n'a pas été écrite, mais la calibration est enregistrée. Insérez la disquette à écrire et relancez l'écriture avec le même bouton de la Bibliothèque : elle démarre sans nouvelle calibration. |
| « Calibration : avertissement validé automatiquement après 120 s sans réponse. » | Personne n'a répondu à la fenêtre d'avertissement pendant 120 secondes, par exemple pendant votre absence : la calibration a démarré avec la disquette insérée. | Rien d'anormal si cette disquette pouvait recevoir le motif de test. Avant une écriture, c'était la disquette à écrire ou la disquette de destination : elle a reçu le motif de test, puis l'image, comme sans case cochée. Pour l'épargner la prochaine fois, restez devant l'écran au lancement de l'écriture pour cocher la case, ou calibrez au préalable avec « Calibrer » sur une disquette sacrifiée. |
| La fenêtre d'avertissement ne propose pas la case « J'ai inséré une disquette sacrifiée … » | La calibration a été lancée par « Calibrer » : aucune écriture ne la suit, la disquette insérée sert seulement au test. | Insérez une disquette sacrifiée avant de cliquer sur « Calibrer ». |
| Journal d'une restauration : « Remarque sur cette calibration : mesurée sur le lecteur A. Pour la refaire, lance « Calibrer » dans l'onglet Écriture, « Écriture lente » cochée, avant la restauration. » ; étape « Calibrer le lecteur si nécessaire » en orange (!) | La restauration utilise la calibration existante sans la refaire, même avec une réserve : ici, elle a été mesurée sur un autre lecteur que celui de destination. Les autres réserves possibles sont « mesurée sur le contenu d'une image, avant le motif de test » et « non convergée ». | La restauration continue, et la copie est contrôlée puis comparée à l'original. Si le résultat vous convient, rien ne presse. Sinon, et avant la prochaine restauration, recalibrez avec « Calibrer », « Écriture lente » cochée et de préférence « Test fin : tous les cylindres », sur une disquette sacrifiée. |
| « Calibration non convergée aux cylindres … » dans le journal, « NON CONVERGÉE » sur la ligne de calibration ou dans la fenêtre « Courbe » | Le décalage reste hors tolérance sur certains cylindres. | Refaites un test fin, ou essayez une autre disquette. |

Pour les autres messages, voir [Dépannage](Dépannage).

## Détails techniques

### Le phénomène

À la lecture d'une disquette MFM, une transition magnétique est repoussée par sa voisine la plus proche. Un intervalle court encadré par deux longs est lu trop long. Un intervalle de trois cellules encadré par deux courts est lu trop court. C'est le décalage de pic. La précompensation, `--precomp` de `gw write`, décale à l'écriture les transitions concernées pour le compenser. Le besoin croît vers les cylindres intérieurs, où la densité linéaire des bits est la plus forte.

### Le profil `--precomp`

Un profil s'écrit `cylindre=nanosecondes`, avec des entrées séparées par `:`. Chaque entrée vaut pour son cylindre et les suivants : `0=70:40=100:65=140` applique 70 ns aux cylindres 0 à 39, 100 ns de 40 à 64, puis 140 ns. Au début de l'écriture, gw affiche le profil reçu sous la forme `Precomp MFM, 0-:70ns, 40-:100ns, 65-:140ns`.

gw n'applique la précompensation qu'aux pistes à bits : images à bits ou à secteurs, et flux SCP ou RAW seulement s'ils sont décodés avec un `--format`. Un flux écrit tel quel ne la reçoit pas. Dans une même commande, la valeur est commune aux deux faces. Pour une valeur par tête, voir [Écriture lente](Écriture-lente).

### Familles et profils d'origine

Une image appartient à l'une des deux familles :

- **Standard 2 µs** : ADF, formats IBM et Atari, et toute image à secteurs ;
- **Long track 1,89 µs** : IPF ou HFE dont la cellule mesurée est inférieure à 1 950 ns, typiquement des formats propriétaires à pistes longues. Pour choisir le profil à appliquer, le mode Auto mesure aussi la cellule d'un flux SCP.

Chaque famille a son profil. Sans calibration, ce sont les valeurs d'origine, mesurées avec un lecteur d'Amiga 600 en écriture et en relecture : `0=70:40=100:65=140` en standard et `0=85:20=110:40=120:65=140` en long track.

### Calibration : conditions

La ligne « Calibration précomp : » de l'onglet « Écriture » détermine le profil adapté au lecteur d'écriture, sans réglage manuel.

1. **Choisir l'image à écrire.** Elle fixe la famille, la densité du motif de test et le nombre de cylindres, lu dans le fichier : taille d'un ADF, enregistrements d'un IPF, en-tête d'un HFE, 80 à défaut. Le nombre retenu est borné de 2 à 84. Son contenu n'est pas écrit, voir « Motif de test » ci-dessous. La calibration est refusée :
   - sans image ;
   - pour un flux SCP, RAW, KF, A2R ou CTR : la calibration ne détermine la densité que d'une image à bits ou à secteurs ;
   - pour une image haute densité : format gw à 500 ou 1 000 kbit/s comme `_hd`, `.1440` ou `raw.500`, format implicite d'un HDM, XDF, FDI, DIM, DCP, D2M ou D4M, ADF HD, IMD à 500 kbit/s, image secteur brute d'au moins 1 200 000 octets, IPF ou HFE à cellule courte. La liste de référence est sur [Formats et limites](Formats-et-limites) ;
   - avec « Secteurs durs (--hard-sectors) » ou « TG43 lecteur 8 pouces (--gen-tg43) » cochés ;
   - pour un IPF ou un HFE dont la cellule sort de 1 700 à 2 300 ns, plage que l'analyse sait mesurer ;
   - si le module d'analyse SCP n'a pas pu être compilé.
2. **Choisir le test.**
   - **Standard** : un cylindre sur dix, plus le dernier, en quelques minutes.
   - **Fin** : tous les cylindres, en un quart d'heure environ.
3. **Insérer une disquette sacrifiée**, vierge ou sans valeur, cliquer sur « Calibrer » et valider l'avertissement, voir ci-dessous. Les cylindres de test, deux faces, sont écrasés à chaque passe.

### Avertissement avant calibration

Toute calibration passe par la fenêtre d'avertissement « Calibration precomp » : bouton « Calibrer », calibration automatique des boutons de la Bibliothèque, calibration d'une restauration. Le nombre de passes annoncé (« 5 passes prévues ») est l'estimation de départ : trois passes de mesure et deux de vérification. La calibration réelle en compte quatre à six.

- **Délai.** 120 secondes. À zéro, la fenêtre se valide comme un clic sur « Lancer la calibration », et le journal le note. Le premier changement de la case arrête le compte à rebours pour de bon : la décocher ensuite ne le relance pas.
- **Case de la disquette sacrifiée.** Présente seulement quand une écriture suit la calibration : Bibliothèque ou restauration. Si elle est cochée au moment de valider, le journal le note (`Calibration sur une disquette sacrifiée : la disquette à écrire sera redemandée avant l'écriture.`, ou « la disquette de destination » en restauration). À la fin d'une calibration réussie :
  - Bibliothèque : une boîte « Calibration precomp » OK/Annuler, sans délai, demande de remettre la disquette à écrire. « OK » écrit l'image avec le profil obtenu, « Annuler » n'écrit rien ;
  - restauration : l'étape « Calibrer le lecteur si nécessaire » est marquée « faite sur une disquette sacrifiée (aucune calibration existante) », ou « faite, non convergée sur une tête : voir le journal ». Le journal note `Restauration : calibration terminée sur la disquette sacrifiée.`, puis la restauration revient à l'étape « Changer de disquette ». « Continuer » relance la vérification du cylindre 0 de la destination, puis l'écriture, sans recalibrer.
- **Aucune vérification de la disquette sacrifiée.** L'application ne contrôle ni la disquette insérée pour le bouton « Calibrer », ni la disquette sacrifiée insérée après avoir coché la case. Seule la disquette de destination d'une restauration est comparée à l'original sur son cylindre 0 : avant la calibration, puis de nouveau après l'échange. Une calibration lancée sur l'original l'écraserait.
- **Échec de la calibration** (interruption, aucune mesure exploitable) : l'écriture est annulée, que la case soit cochée ou non. La disquette à écrire n'est pas redemandée.

### Déroulement

Chaque passe écrit le motif de test sur les cylindres de test avec `gw write --pre-erase --no-verify`, puis les relit en flux sur trois tours avec `gw read --revs=3`.

- **Passes de mesure.** Trois passes écrivent les cylindres de test avec une précompensation unique de 0, 100 puis 200 ns. L'analyse mesure le décalage de pic résiduel, signé. Positif, la précompensation est insuffisante. Négatif, elle est excessive. Nul, elle est idéale.
- **Valeur par cylindre.** Pour chaque cylindre testé, la valeur qui annule le décalage est interpolée entre les deux mesures de signes opposés qui l'encadrent, avec la pente locale. Elle est accompagnée de son incertitude. Faute d'encadrement, la valeur est extrapolée depuis les deux mesures les plus proches de zéro. On utilise la pente locale si elle est nettement négative, sinon la pente commune : la médiane des pentes nettement négatives, ou −2 à défaut.
- **Passe d'encadrement.** Un cylindre encore sous-compensé à 200 ns, dont la valeur ne serait qu'extrapolée, est écrit à son estimation plus 80 ns, et au moins 40 ns au-dessus de 200 ns, sans dépasser 300 ns. Il est ensuite remesuré : sa valeur est alors interpolée elle aussi. Une valeur qui reste extrapolée reçoit une incertitude élargie de 25 % de la distance extrapolée. Une valeur hors de 0 à 300 ns est plafonnée.
- **Courbe.** Une courbe croissante vers l'intérieur est ajustée sur ces valeurs, pondérées par leur incertitude. Trois formes sont essayées : linéaire en cylindre, en 1/rayon et en 1/rayon². Le rayon relatif va de 1 au cylindre 0 à 0,625 au dernier cylindre de l'image : sur une 3,5", la piste passe de 39,5 à 24,7 mm du centre. La forme dont l'écart pondéré est le plus faible est retenue. Si elle n'explique pas les mesures (écart réduit supérieur à 4, avec au moins quatre cylindres mesurés), par exemple pour un lecteur au comportement en coude, les mesures lissées sont interpolées de façon monotone. La courbe est évaluée pour chaque cylindre de l'image : une valeur entière en nanosecondes par cylindre, y compris entre les cylindres testés. Le profil `--precomp` contient une entrée à chaque changement de valeur.
- **Vérification.** Une passe écrit le profil obtenu et mesure le résidu. Chaque mesure de vérification devient un point de plus pour son cylindre, et l'estimation est recalculée. La tolérance est de 4 ns, élargie à trois erreurs-types quand la mesure est plus bruitée. Aux cylindres hors tolérance, la courbe est corrigée localement : la correction est interpolée entre cylindres vérifiés, puis lissée pour rester croissante. Une dernière passe vérifie alors le résultat. Il y a deux passes de vérification au plus.
- **Bilan.** Le journal signale trois choses :
  - les cylindres non convergés : leur résidu reste hors tolérance après la dernière vérification, ou celle-ci n'a pas pu les relire ;
  - les écarts entre la courbe et la mesure supérieurs à la fois à 15 ns et à trois incertitudes, typiquement un besoin non croissant lissé par la courbe ;
  - les valeurs extrapolées ou plafonnées.

  Une calibration non convergée est signalée dans le journal ; par « NON CONVERGÉE » sur la ligne de calibration et dans le texte gris à droite de « ÉCRIRE LA DISQUETTE », tant qu'une autre opération ne remplace pas ces textes ; et par « NON CONVERGÉE » en rouge dans le titre de la fenêtre « Courbe ». Il faut alors refaire un test fin sur la zone, ou essayer une autre disquette.

La calibration compte quatre à six passes, passe d'encadrement comprise. Les écritures et les relectures reprennent les options de lecteur de l'onglet « Écriture » : flippy, densel et fake index. Une barre de progression globale affiche la passe en cours, la phase (écriture ou relecture) et le temps restant estimé, recalculé avec les durées des passes déjà effectuées.

Le profil obtenu remplace celui de la famille de l'image, standard 2 µs ou long track 1,89 µs. Il est enregistré dans la configuration (voir [Configuration et fichiers](Configuration-et-fichiers)), et le profil Auto l'applique ensuite à toute image de la même famille. Le bouton « Arrêter » interrompt la calibration sans modifier le profil.

### Calibration par tête

Si la case « Écriture lente » est cochée, la calibration enregistre à la place une courbe par tête et laisse le profil commun inchangé. Cette case est conservée d'une session à l'autre. Les trois passes de mesure restent communes, mais le décalage est analysé face par face. La vérification écrit la tête 0 puis la tête 1, chacune avec son profil.

Une tête dont le décalage ne varie pas avec la précompensation écrite interrompt la calibration sans rien enregistrer : cette face n'a pas été écrite. Les détails sont sur [Écriture lente](Écriture-lente).

### Calibration automatique

Les boutons « Écriture rapide » et « Écriture lente » de la Bibliothèque calibrent avant d'écrire si la calibration requise manque :

- une courbe commune pour « Écriture rapide » ;
- deux courbes par tête pour « Écriture lente ».

Ils recalibrent aussi une calibration mesurée sur le contenu d'une image, avant l'arrivée du motif de test. En écriture lente, ils refont de même des courbes par tête antérieures à une calibration commune.

Le test utilisé est celui choisi dans la liste « Calibration précomp : » de l'onglet « Écriture ». Ces boutons ne vérifient ni le lecteur ayant servi à la calibration, ni sa convergence.

Refuser la calibration (« Annuler » dans l'avertissement), l'interrompre, n'obtenir aucune mesure exploitable ou, après une calibration sur une disquette sacrifiée, ne pas remettre la disquette à écrire annule l'écriture. Les cas où ces boutons écrivent sans calibrer sont détaillés sur [Écriture lente](Écriture-lente) et [Formats et limites](Formats-et-limites).

La restauration, en mode secteur et double densité, ne refait jamais une calibration existante. Elle retient celle qu'appliquerait l'écriture lente : les deux courbes par tête si elles sont à jour, sinon la courbe commune, appliquée aux deux têtes. Des courbes par tête antérieures à la calibration commune sont donc écartées au profit de celle-ci, sans recalibration. Le journal l'annonce : `Restauration : calibration existante utilisée (par tête), le lecteur n'est pas recalibré.`, ou « (commune aux deux têtes) ». L'étape « Calibrer le lecteur si nécessaire » est alors cochée (✓) avec « calibration existante (par tête), pas de recalibration », ou « calibration existante (commune aux deux têtes), pas de recalibration ».

Les réserves sur la ou les courbes retenues sont signalées, sans recalibration :

- « mesurée sur le contenu d'une image, avant le motif de test » ;
- « mesurée sur le lecteur A », quand ce lecteur n'est pas celui de destination ;
- « non convergée ».

Le journal ajoute alors, par exemple, `Remarque sur cette calibration : mesurée sur le lecteur A. Pour la refaire, lance « Calibrer » dans l'onglet Écriture, « Écriture lente » cochée, avant la restauration.` L'étape passe en orange (!) avec le détail « calibration existante (par tête), pas de recalibration ; mesurée sur le lecteur A », repris dans le rapport de restauration.

La restauration ne calibre que si la famille de l'image n'a aucune calibration, ni commune ni par tête. Elle impose alors une calibration par tête en test fin, annoncée par `Restauration : calibration par tête en test fin (aucune calibration existante).` L'étape devient « faite (aucune calibration existante) », ou « faite sur une disquette sacrifiée (aucune calibration existante) ». Refuser l'avertissement arrête la restauration avant toute écriture de l'image.

### Motif de test

La calibration n'écrit pas les pistes de l'image. Chaque passe écrit un motif généré, à la densité de l'image : un HFE de données pseudo-aléatoires codées MFM, produit à partir d'une graine fixe, donc reproductible. Le nombre de cellules par piste dépend de l'image :

- **ADF** : 101 344 cellules, soit 1 973,5 ns par cellule, comme gw l'écrit avec l'horloge AmigaDOS ;
- **IPF ou HFE** : le nombre de bits par piste, lu dans sa table des pistes (400 × débit pour un HFE v3), retenu s'il est compris entre 50 000 et 260 000 ;
- **autres formats à secteurs** : 2 µs par cellule, soit 100 000 cellules. Un IPF ou un HFE long track dont le nombre de bits par piste sort de la plage ci-dessus reçoit 1,89 µs par cellule.

gw cale chaque piste sur un tour du lecteur : c'est ce nombre de cellules qui fixe la densité écrite. Toutes les pistes du motif ont la même richesse de motifs, de l'ordre de 3 000 occurrences de chaque contexte mesuré par piste.

La mesure compare des intervalles selon leurs voisins. Une piste de l'image peut être pauvre, faite surtout d'intervalles courts, comme des secteurs vides. La mesure ne s'appuie alors plus que sur quelques dizaines d'en-têtes et de marques de synchronisation. Le résultat est plus bruité, et biaisé de quelques nanosecondes, jusqu'à une quinzaine selon deux simulations indépendantes. Le motif rend la calibration indépendante de l'image choisie : seules comptent sa densité, sa famille et son nombre de cylindres. Le fichier `precomp-pattern.hfe` est créé dans `%TEMP%\GreaseweazleGUI\`, et la relecture dans `precomp-calib.scp`.

L'analyse cale la cellule sur le motif : durée du tour divisée par son nombre de cellules connu. La médiane des intervalles, utilisée pour une image quelconque, dérive quand le décalage résiduel est grand. Une piste n'est retenue que si les quatre contextes comparés comptent chacun au moins 30 occurrences. L'incertitude de la mesure vient de la dispersion mesurée dans ces contextes.

### Fenêtre « Courbe »

Le bouton « Courbe » affiche la courbe de la famille de l'image courante. Il est grisé tant qu'aucune courbe n'existe pour cette famille, ainsi que pour un flux. Quand « Écriture lente » est cochée et que les courbes par tête sont à jour, il affiche les deux courbes. Sinon, il affiche la courbe commune.

La fenêtre s'ouvre aussi en fin de calibration lancée par « Calibrer ». Après une calibration automatique depuis la Bibliothèque, l'écriture enchaîne, après l'échange de disquette si la calibration a été faite sur une disquette sacrifiée, et la courbe reste accessible par ce bouton. La fenêtre présente :

- les mesures par cylindre testé, avec leur incertitude et leur origine :
  - point plein pour une valeur encadrée ;
  - rond creux pour une valeur extrapolée ;
  - carré pour une valeur plafonnée ;
  - anneau rouge pour un écart à la courbe supérieur à la fois à 15 ns et à trois incertitudes ;
- la courbe retenue, une valeur par cylindre ;
- une zone hachurée au-dessus de la plus forte précompensation mesurée, où les valeurs ne sont qu'extrapolées ;
- « NON CONVERGÉE » en rouge dans le titre si le résidu reste hors tolérance après la dernière vérification, ou si un cylindre mesuré n'a pas pu y être relu ;
- le profil `--precomp` correspondant ;
- le tableau des valeurs par cylindre, copiable, avec pour chaque mesure son origine, l'écart à la courbe et le résidu de vérification.

Le nom de la forme retenue apparaît dans le titre pour une courbe commune, dans la légende et le tableau pour des courbes par tête : « linéaire », « 1/rayon », « 1/rayon² » ou « monotone interpolée », suivi de « + corrections locales » si la vérification a corrigé la courbe.

### Effacer les calibrations

Le bouton « Effacer les calibrations », à droite de « Calibrer », supprime après confirmation toutes les courbes, communes et par tête, des familles standard et long track. Les profils de famille reprennent leurs valeurs d'origine, et le mode Auto les applique aussitôt. L'opération est irréversible.

Le bouton est refusé pendant toute opération en cours : commande gw, calibration, contrôle ou restauration (« Opération en cours : attendre la fin de la calibration ou de l'écriture. »). S'il n'y a rien à effacer, il l'indique (« Aucune calibration enregistrée : les profils sont déjà ceux d'origine. »). Une écriture rapide ou lente, ou une restauration, recalibre ensuite automatiquement le lecteur.

### Limites

- **Anomalie d'un seul cylindre.** En test standard, une anomalie située sur un cylindre non testé passe inaperçue. Sur un cylindre testé, elle est mesurée, mais sa correction est interpolée sur les cylindres voisins non testés. Seul le test fin mesure chaque cylindre. Dans les deux cas, la courbe reste croissante : une anomalie ponctuelle est lissée sur ses voisins, pas reproduite telle quelle.
- **Format.** La mesure est calibrée pour le MFM double densité.
- **Lisibilité.** Une disquette illisible sur les cylindres de test ne donne aucune mesure exploitable. Le profil reste alors inchangé.
- **Lecteur.** Les calibrations ne sont pas liées à un lecteur physique : seule la lettre ou le numéro de lecteur choisi dans le bandeau est enregistré avec la courbe. La restauration compare cette lettre à celle du lecteur de destination pour signaler une courbe mesurée ailleurs. Un lecteur remplacé sous la même lettre passe inaperçu : effacez alors les calibrations.
