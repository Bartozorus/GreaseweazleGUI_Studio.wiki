# Précompensation et calibration

## En bref

Sur une disquette, les données sont de minuscules changements d'aimantation, alignés le long de chaque piste. Ces changements s'appellent des transitions. Comme des aimants posés trop près les uns des autres, deux transitions voisines se repoussent légèrement : à la relecture, elles ne sont plus exactement à leur place. Ce phénomène s'appelle le décalage de pic.

La **précompensation** corrige ce défaut au moment de l'écriture. Elle décale très légèrement certaines transitions, à la manière d'un archer qui vise un peu contre le vent, pour qu'elles retombent au bon endroit. Le « vent » souffle plus fort vers le centre de la disquette, où les pistes sont plus courtes et les bits plus serrés. Il faut donc davantage de précompensation sur les derniers cylindres, c'est-à-dire les pistes les plus proches du centre (voir le [Glossaire](Glossaire)). C'est la règle générale : sur certains lecteurs, le besoin redescend par endroits, et la calibration en tient compte (voir l'exemple 4 ci-dessous).

La bonne valeur dépend de votre lecteur. La **calibration** la mesure : l'application écrit un motif de test sur une disquette, le relit, mesure le décalage et en déduit une valeur pour chaque cylindre. Comme elle réécrit ce motif plusieurs fois sur les mêmes pistes, utilisez de préférence une **disquette sacrifiée**, c'est-à-dire une disquette sans valeur pour vous (voir « Quelle disquette utiliser » ci-dessous).

Depuis la version 12.3, une **calibration rapide**, en option, reprend la courbe de cette calibration complète et mesure seulement son niveau sur la disquette qui va recevoir l'image, avec au plus trois écritures du motif par piste : voir « Calibration rapide : niveau par disquette » ci-dessous.

## Faut-il intervenir ?

En général, non.

- **Bibliothèque.** Les boutons « Écriture rapide » et « Écriture lente » vérifient qu'une calibration existe pour ce type d'image. S'il n'y en a pas, ils la lancent automatiquement, après un avertissement (voir « L'avertissement avant chaque calibration » ci-dessous). Par défaut, la disquette à écrire reçoit d'abord le motif de test, puis l'image : aucune disquette supplémentaire n'est nécessaire. Pour l'épargner, vous pouvez faire la calibration sur une disquette sacrifiée : l'application vous demande ensuite de remettre la disquette à écrire.
- **Restauration.** Pour une copie secteur en double densité, l'onglet « Restauration » utilise la calibration existante du lecteur et ne la refait jamais : les courbes par tête si elles sont à jour, sinon la courbe commune aux deux têtes. Il ne lance une calibration par tête, en test fin, que si aucune calibration n'existe pour ce type d'image. Une réserve sur la calibration utilisée, par exemple une mesure faite sur un autre lecteur que celui de destination, est seulement signalée : dans le journal et sur l'étape « Calibrer le lecteur si nécessaire ». Si « Test rapide : niveau par disquette » était choisi au lancement, le niveau de la courbe est en plus mesuré sur la disquette de destination, toujours sans recalibrer le lecteur. Voir [Restaurer une disquette](Restaurer-une-disquette).
- **Ensuite.** Une calibration est enregistrée. Le profil « Auto (selon image) » de l'onglet « Écriture » la réutilise à chaque écriture d'une image du même type.
- **Test rapide, en option.** Avec « Test rapide : niveau par disquette » choisi dans la liste « Calibration précomp : », les boutons de la Bibliothèque reprennent la dernière calibration complète du lecteur et mesurent, avant chaque écriture, le seul niveau de sa courbe sur la disquette à écrire : 4 à 9 cylindres par tête, au plus 3 écritures du motif par piste. Voir « Calibration rapide : niveau par disquette » ci-dessous.
- **Résultat douteux.** Si une calibration se termine sur un résultat douteux, une fenêtre affiche la courbe et vous demande de décider, sans compte à rebours : voir « Résultat douteux : la fenêtre de décision » ci-dessous.
- **Après une mise à jour de Greaseweazle Studio.** Les calibrations faites par une version précédente ne sont pas réutilisées. La première écriture depuis la Bibliothèque, ou la première restauration, qui a besoin d'une calibration la refait : prévoyez une disquette sacrifiée. Voir « Calibrations d'une version précédente » ci-dessous.

Le bouton « ÉCRIRE LA DISQUETTE » de l'onglet « Écriture » ne lance jamais de calibration de lui-même. Il écrit avec le profil affiché dans les champs de précompensation, comme « Précompensation (--precomp) : ». Sans calibration, ce profil contient les valeurs d'origine, mesurées par l'auteur sur un autre lecteur (celui d'un Amiga 600) : elles ne tiennent pas compte du vôtre.

Une intervention n'est nécessaire que dans les cas ci-dessous.

## Quand recalibrer

| Situation | Que faire |
|---|---|
| Installation d'un nouveau lecteur, ou remplacement de l'ancien. | Cliquez sur « Effacer les calibrations » dans l'onglet « Écriture ». La prochaine « Écriture rapide » ou « Écriture lente », ou la prochaine restauration, recalibrera automatiquement le lecteur. L'application ne peut pas reconnaître un lecteur : aucun lecteur de disquette ne fournit d'identifiant lisible. Sans cet effacement, la restauration utiliserait la calibration de l'ancien lecteur, sans rien signaler s'il portait la même lettre. |
| Utilisation alternée de deux lecteurs, par exemple A et B. | Les calibrations sont enregistrées une seule fois par type d'image, pas par lecteur : la dernière mesurée s'applique à tous. Ni les boutons de la Bibliothèque ni la restauration ne recalibrent dans ce cas. La restauration le signale seulement, par une remarque « mesurée sur le lecteur A » (voir « En cas de problème »). Avant d'écrire ou de restaurer avec l'autre lecteur, recalibrez-le avec « Calibrer » (voir le pas à pas ci-dessous), « Écriture lente » cochée si vous allez restaurer. |
| Le journal affiche « Calibration non convergée aux cylindres … », ou la ligne de calibration et la fenêtre « Courbe » affichent « NON CONVERGÉE ». | Refaites une calibration avec « Test fin : tous les cylindres », ou essayez une autre disquette. À la fin de cette calibration, la fenêtre de décision vous a montré la courbe et laissé la conserver ou l'abandonner (voir « Résultat douteux : la fenêtre de décision » ci-dessous). |
| Le journal affiche « Plafond de 300 ns atteint aux cylindres … ». | Ne recalibrez pas sur la même disquette : le besoin dépasse la précompensation maximale, et une nouvelle calibration n'y changera rien. Le message se termine par « Si une disquette en bon état sature aussi, c'est le lecteur ; sinon, c'est le support, probablement fatigué. » Calibrez donc plutôt sur une disquette sacrifiée en bon état, du même type que la disquette à écrire : voir « Lecteur ou support : comparer deux calibrations » ci-dessous. Pour le cas inverse, « Précompensation nulle encore excessive aux cylindres … : la courbe reste à 0 ns et une nouvelle calibration n'y changera rien. La même mesure sur une autre disquette désigne le lecteur, sinon le support. », essayez de même une autre disquette. Ces deux cas ouvrent aussi la fenêtre de décision à la fin de la calibration. |
| Le journal affiche « Plafond atteint alors que la calibration précédente du même lecteur ne l'atteignait pas : … ». | La disquette de calibration est probablement fatiguée. Recalibrez sur une disquette sacrifiée en bon état : voir « Lecteur ou support : comparer deux calibrations » ci-dessous. |
| Le [contrôle après écriture](Contrôle-après-écriture) trouve souvent des pistes faibles sur les derniers cylindres. | C'est sur ces cylindres que la précompensation compte le plus. Une calibration en test fin peut améliorer le résultat. |
| L'onglet « Qualité & alignement » montre une asymétrie moyenne (colonne « Asym. ») sur des pistes saines. | Aucune recalibration n'est nécessaire : voir « Asymétrie et précompensation » ci-dessous. |
| Vous venez d'installer une nouvelle version de Greaseweazle Studio. | Rien à faire : la prochaine « Écriture rapide », « Écriture lente » ou restauration recalibre le lecteur. Vous pouvez aussi le recalibrer tout de suite avec « Calibrer », sur une disquette sacrifiée. Voir « Calibrations d'une version précédente » ci-dessous. |
| Calibration rapide : le journal affiche « Forme non conforme à la référence : … », la fenêtre « Courbe » affiche « FORME NON CONFORME ». | La courbe de cette disquette n'a pas la forme de la référence. Si la raison est « marche déplacée ou absente entre c… et c… (autre lecteur sous la même lettre ?) », vérifiez d'abord le lecteur choisi dans « Lecteur : ». Sinon, choisissez « Calibration complète » dans la fenêtre de décision, ou refaites la référence (dernière ligne de ce tableau). Voir « Calibration rapide : niveau par disquette » ci-dessous. |
| Calibration rapide : « Cette disquette demande … ns de plus que la médiane des … dernières disquettes mesurées avec cette référence : support probablement fatigué, l'écriture y sera moins sûre. » | Ne recalibrez pas : c'est cette disquette qui demande davantage de précompensation que les précédentes. Pour une image importante, préférez une autre disquette ; sinon, le contrôle après écriture jugera la copie. |
| Calibration rapide : « Les … dernières disquettes s'écartent toutes de la référence dans le même sens (de … à … ns) : la référence a peut-être été mesurée sur une disquette atypique. Une nouvelle calibration complète en test fin, sur une disquette sacrifiée en bon état, est conseillée. » | Refaites la référence (ligne suivante). |
| Refaire la référence de la calibration rapide. | Insérez une disquette sacrifiée en bon état, du même type que les disquettes à écrire. Dans l'onglet « Écriture », choisissez une image du même type, cochez « Écriture lente » si vous écrivez en écriture lente ou si vous restaurez, choisissez « Test fin : tous les cylindres » dans « Calibration précomp : », puis cliquez sur « Calibrer ». Revenez ensuite à « Test rapide : niveau par disquette ». La nouvelle courbe devient la référence ; si des niveaux avaient été mesurés avec l'ancienne, le journal l'indique : « Nouvelle référence de forme (…) : les niveaux mesurés avec la précédente sont abandonnés. » |

## Afficher la courbe de calibration

La courbe obtenue par la dernière calibration s'affiche de deux façons.

- **Depuis l'onglet « Accueil » : carte « Courbe de calibration »** (« Afficher la courbe de précompensation mesurée par la dernière calibration. »). Elle ouvre, quelle que soit l'image choisie, la courbe de la famille calibrée en dernier, standard ou long track : les deux courbes par tête si elles sont à jour, sinon la courbe commune. Si aucune calibration n'existe, une fenêtre « Courbe de calibration » l'indique :

  ```
  Aucune calibration enregistrée.

  La courbe apparaît après une première calibration : bouton « Calibrer » de l'onglet Écriture, ou première écriture depuis la Bibliothèque.
  ```

- **Depuis l'onglet « Écriture » : bouton « Courbe »**, dans le cadre « Image à écrire », à droite de la liste « Profil précomp. : ». Il affiche la courbe de la famille de l'image choisie dans « Image : ». Il est grisé tant qu'aucune courbe n'existe pour cette famille, et pour un flux (SCP, RAW…). Avec « Écriture lente » cochée, il affiche les deux courbes par tête si elles sont à jour ; sinon, la courbe commune.

La fenêtre « Courbe » s'ouvre aussi d'elle-même à la fin d'une calibration lancée par « Calibrer », après la fenêtre de décision si le résultat était douteux et que vous l'avez conservé. Après une calibration automatique, depuis la Bibliothèque ou pendant une restauration, l'écriture enchaîne et la fenêtre ne s'ouvre pas : utilisez alors l'un des deux accès ci-dessus. Pour lire la fenêtre, voir l'exemple 3 ci-dessous.

Après une calibration rapide, les deux accès montrent en plus, sur la courbe de référence, la courbe décalée de la dernière disquette mesurée avec elle, en tirets, ses mesures en losanges, et une section « Dernière calibration rapide » dans le tableau : voir « Ce que montre la fenêtre « Courbe » » dans « Calibration rapide : niveau par disquette ».

## Calibrations d'une version précédente

Une courbe ou un profil calibré n'est utilisé que s'il a été produit par la même version de Greaseweazle Studio et par le même algorithme de calibration. La façon de mesurer et d'ajuster la courbe peut changer d'une version à l'autre : la version 12.1, par exemple, introduit la courbe monotone par segments (voir l'exemple 4 ci-dessous), et la version 12.3 réajuste autrement une courbe par segments pendant la vérification et enregistre avec chaque courbe ce dont la calibration rapide a besoin. Une calibration plus ancienne n'est donc jamais réutilisée.

Au premier lancement d'une nouvelle version, si la configuration contient des calibrations d'une version précédente :

- les anciennes courbes, communes et par tête, sont abandonnées ;
- les profils standard et long track reprennent leurs valeurs d'origine, `0=70:40=100:65=140` et `0=85:20=110:40=120:65=140` ;
- les champs de précompensation de l'onglet « Écriture » reprennent le profil d'origine, sauf si le profil « Manuel » est choisi : vos valeurs manuelles sont alors conservées ;
- les niveaux mesurés par la calibration rapide sont abandonnés avec leurs courbes ;
- la configuration est copiée une seule fois, avant que le prochain enregistrement n'efface les anciennes courbes. La copie est placée à côté du fichier `GreaseweazleGUI.json` et porte la version d'origine dans son nom : `GreaseweazleGUI.json.calib-v12.2.bak` pour une configuration de la version 12.2, par exemple. Une configuration qui n'indique pas sa version, comme celle de la version 12.0, donne `GreaseweazleGUI.json.calib-ancienne.bak`. L'application ne relit jamais cette copie ;
- le journal l'indique, par exemple après une mise à jour depuis la version 12.0 :

  ```
  Configuration sauvegardée avant l'abandon des anciennes calibrations : …\GreaseweazleGUI.json.calib-ancienne.bak
  Calibrations d'une version précédente de Greaseweazle Studio (antérieure à 12.1) ignorées : courbes et profils calibrés remis aux valeurs d'origine. Le lecteur sera recalibré à la prochaine écriture qui en a besoin.
  ```

  Pour une configuration qui indique sa version, la parenthèse donne cette version, par exemple « (v12.2) » au premier lancement de la version 12.3.

Si la configuration porte déjà la version et l'algorithme de l'application, mais qu'une courbe a été produite par un autre algorithme, cette courbe seule est écartée, sans copie de la configuration ni message ; les champs de précompensation reviennent alors aussi au profil d'origine, sauf profil « Manuel ».

**En pratique.** Après une mise à jour, la première « Écriture rapide » ou « Écriture lente » de la Bibliothèque, ou la première restauration en mode secteur, refait la calibration avant d'écrire, après l'avertissement habituel. Prévoyez une disquette sacrifiée, et cochez la case de l'avertissement pour épargner votre disquette (voir « Pas à pas : épargner la disquette à écrire (Bibliothèque) » ci-dessous). Vous pouvez aussi calibrer tout de suite avec « Calibrer ». Le bouton « ÉCRIRE LA DISQUETTE » de l'onglet « Écriture » ne calibre jamais : tant qu'aucune nouvelle calibration n'existe, il écrit avec les profils d'origine.

Dans le fichier de configuration, la section `write` porte `calibVersion` et `calibAlgo`, la version et l'algorithme qui ont produit les calibrations enregistrées (`seg1` depuis la version 12.1). Chaque courbe de `precompCurves` porte aussi `version`, `algo` et `breaks`, les cylindres de ses changements de sens, et, depuis la version 12.3, `slope`, `bits` et `test` : la pente mesurée, le nombre de cellules par piste du motif et le type de test, dont la calibration rapide a besoin. La même section porte `levelAlgo` et `levelShifts`, les niveaux mesurés par la calibration rapide : ils ne sont repris qu'avec la courbe de référence qui les a produits. Voir [Configuration et fichiers](Configuration-et-fichiers).

## Quelle disquette utiliser

Une calibration complète écrit le motif de test quatre à huit fois sur les mêmes pistes, sur les deux faces. Ces écritures répétées sollicitent la couche magnétique de la disquette et peuvent la fatiguer. Utilisez donc de préférence une **disquette sacrifiée** : une disquette vierge ou sans valeur pour vous, dont tout le contenu sera perdu. N'utilisez jamais l'original que vous voulez copier : l'application ne contrôle pas la disquette sacrifiée, et la calibration écraserait l'original.

La calibration rapide fait exception : le niveau qu'elle mesure dépend du support, et il doit donc être mesuré sur la disquette qui recevra l'image, jamais sur une disquette sacrifiée. Seule sa référence, une calibration complète, se fait de préférence sur une disquette sacrifiée. Voir « Calibration rapide : niveau par disquette » ci-dessous.

- **Avec le bouton « Calibrer »**, insérez une disquette sacrifiée double densité (DD), double face. Considérez tout son contenu comme perdu : les cylindres de test sont écrasés sur les deux faces à chaque passe, des cylindres voisins peuvent s'y ajouter en test standard (mesures complémentaires), et le test fin les écrit tous.
- **Avec la Bibliothèque ou la restauration**, la calibration a lieu juste avant l'écriture, et la fenêtre d'avertissement vous laisse le choix :
  - laisser la disquette insérée, c'est-à-dire la disquette à écrire ou la disquette de destination. Elle reçoit d'abord le motif de test, puis l'image : aucune disquette supplémentaire n'est nécessaire ;
  - l'épargner : cochez la case « J'ai inséré une disquette sacrifiée … », remplacez-la par une disquette sacrifiée, puis lancez la calibration. À la fin, l'application vous demande de remettre la disquette à écrire ou la disquette de destination. Restez à proximité : cette demande a elle aussi un compte à rebours de 120 secondes, au terme duquel l'application poursuit avec la disquette insérée, quelle qu'elle soit.
- Choisissez-la en bon état et du même type que la disquette à écrire. La calibration mesure le lecteur avec cette disquette : plus elle lui ressemble, plus le résultat est représentatif. Une disquette fatiguée demande davantage de précompensation et peut atteindre le plafond de 300 ns : la courbe surestime alors le besoin d'une disquette en bon état. Voir « Lecteur ou support : comparer deux calibrations » ci-dessous.
- Évitez une disquette abîmée. Si les cylindres de test sont illisibles, la calibration n'obtient aucune mesure et le profil reste inchangé.
- Retirez la protection en écriture. Sur une 3,5", la fenêtre doit être fermée.

Avant une écriture ou une restauration, si la case de la disquette sacrifiée est cochée et que la calibration atteint le plafond, le journal le rappelle :

```
Calibration faite sur une disquette sacrifiée qui atteint le plafond : si elle est fatiguée, la courbe surestime le besoin de la disquette à écrire. Préférez une disquette sacrifiée en bon état.
```

L'écriture se poursuit avec cette courbe, et le contrôle après écriture juge la copie. Si la disquette sacrifiée était fatiguée, recalibrez ensuite avec « Calibrer », sur une disquette sacrifiée en bon état.

## L'avertissement avant chaque calibration

Avant toute calibration, qu'elle soit lancée par le bouton « Calibrer », par les boutons « Écriture rapide » et « Écriture lente » de la Bibliothèque ou par une restauration, la fenêtre « Calibration precomp » s'ouvre avec un son d'avertissement. Rien n'est écrit tant qu'elle est ouverte. Cette section décrit la fenêtre d'une calibration complète ; celle de la calibration rapide a d'autres textes et pas de case : voir « Calibration rapide : niveau par disquette ».

![Fenêtre d'avertissement Calibration precomp pendant une restauration](images/calibration-avertissement.png)

*La fenêtre « Calibration precomp » pendant une restauration de `Workbench 1.3 - original.adf` : calibration par tête en test fin, 5 passes prévues, durée estimée 19 min, avec la case de la disquette sacrifiée. Capture faite avec un gw simulé.*

De haut en bas, la fenêtre contient :

| Zone | Ce qu'elle indique |
|---|---|
| « Calibration automatique avant l'écriture : la disquette insérée reçoit d'abord le motif de test, puis l'image. » | Seulement quand une écriture suit la calibration (Bibliothèque ou restauration). |
| « Calibration de la précompensation sur le lecteur … » et les trois lignes suivantes | Le lecteur, le type de test, l'image, sa famille, les cylindres de test et la durée estimée. Le détail ligne par ligne est dans l'exemple 2 ci-dessous. |
| « ATTENTION : la calibration écrit le motif de test sur les mêmes pistes à chaque passe (5 passes prévues, jusqu'à 8 si la courbe demande un encadrement ou des mesures complémentaires (30 cylindres au plus)). Ces écritures répétées sollicitent le support magnétique et peuvent le fatiguer. » | La raison pour laquelle une disquette sacrifiée est préférable. Ce texte est celui du test standard ; en test fin, comme sur la capture, la parenthèse devient « (5 passes prévues, jusqu'à 6 si la courbe demande un encadrement) ». |
| La consigne | Bouton « Calibrer » : « Insérez de préférence une disquette sacrifiée (vierge ou sans valeur), puis validez. ». Avant une écriture : « Pour épargner la disquette à écrire, cochez la case ci-dessous (le compte à rebours s'arrête), remplacez-la par une disquette sacrifiée (sans valeur, jamais l'original), puis cliquez sur « Lancer la calibration » : … ». Pendant une restauration, le texte parle de « la disquette de destination ». |
| La case « J'ai inséré une disquette sacrifiée : me redemander la disquette à écrire après la calibration » | Seulement avant une écriture. Pendant une restauration, elle se termine par « me redemander la disquette de destination après la calibration ». |
| La ligne orange « Sans réponse, la calibration démarre automatiquement dans 120 s. » | Le compte à rebours, mis à jour chaque seconde. |
| Les boutons « Lancer la calibration » et « Annuler » | La touche Entrée équivaut à « Lancer la calibration ». La touche Échap et la croix de la fenêtre équivalent à « Annuler ». |

**Le compte à rebours.** Sans réponse au bout de 120 secondes, la calibration démarre comme si vous aviez cliqué sur « Lancer la calibration », avec la disquette insérée. Le journal le note : `Calibration : avertissement validé automatiquement après 120 s sans réponse.` Ainsi, une écriture ou une restauration lancée sans surveillance ne reste pas bloquée. Cocher la case arrête le compte à rebours : la ligne orange devient « Compte à rebours arrêté : insérez la disquette sacrifiée, puis cliquez sur « Lancer la calibration ». », et la fenêtre attend votre clic sans limite de temps. Avec le bouton « Calibrer », la fenêtre n'a pas de case et le compte à rebours ne s'arrête pas : insérez la disquette sacrifiée avant de cliquer sur « Calibrer ».

**« Annuler ».** Rien n'est écrit. Avant une écriture, le journal indique `Écriture annulée : la calibration n'a pas été lancée.` Depuis la Bibliothèque, l'image n'est pas écrite. Pendant une restauration, celle-ci s'arrête à l'étape « Calibrer le lecteur si nécessaire », avant toute écriture de l'image : l'étape est marquée en échec (✗) avec « l'écriture n'a pas démarré (calibration refusée ou annulée ? voir le journal) », et la disquette de destination n'est pas modifiée. Pour reprendre, relancez la restauration.

### Pas à pas : épargner la disquette à écrire (Bibliothèque)

Situation : vous écrivez une image depuis la Bibliothèque, aucune calibration n'existe encore pour ce type d'image, et la disquette à écrire est déjà dans le lecteur A.

1. La fenêtre « Calibration precomp » s'ouvre. Avant la fin du compte à rebours de 120 secondes, cochez « J'ai inséré une disquette sacrifiée : me redemander la disquette à écrire après la calibration ». Le compte à rebours s'arrête.
2. Retirez la disquette à écrire et insérez une disquette sacrifiée, jamais l'original.
3. Cliquez sur « Lancer la calibration ». Le journal confirme : `Calibration sur une disquette sacrifiée : la disquette à écrire sera redemandée avant l'écriture.`
4. À la fin de la calibration, une fenêtre « Calibration precomp » affiche :

   ```
   Calibration terminée.

   Retirez la disquette sacrifiée du lecteur A et insérez la disquette à écrire, puis cliquez sur « Écrire l'image ».
   Annuler : l'image n'est pas écrite.
   ```

   La fenêtre s'ouvre avec un son d'avertissement. En dessous, la ligne orange « Sans réponse, l'écriture de l'image démarre automatiquement dans 120 s. » décompte les secondes, au-dessus des boutons « Écrire l'image » et « Annuler ».
5. Échangez les disquettes, puis cliquez sur « Écrire l'image ». Le journal écrit `Calibration terminée : écriture de l'image avec le profil obtenu.` et l'écriture démarre.

**Sans réponse.** Au bout de 120 secondes, la fenêtre se valide comme un clic sur « Écrire l'image », et le journal note `Calibration : remise de la disquette validée automatiquement après 120 s sans réponse.` L'image est alors écrite sur la disquette insérée, quelle qu'elle soit : si vous n'avez pas encore échangé les disquettes, c'est la disquette sacrifiée qui la reçoit. Ainsi, une écriture lancée sans surveillance ne reste pas bloquée. La fenêtre n'a pas de case pour arrêter ce compte à rebours : restez à proximité pendant la calibration.

**« Annuler ».** À l'étape 4, « Annuler », la touche Échap ou la croix de la fenêtre n'écrivent rien. Le journal indique `Écriture annulée : la disquette à écrire n'a pas été remise après la calibration.` La calibration reste enregistrée : insérez la disquette à écrire et relancez l'écriture avec le même bouton de la Bibliothèque. Elle démarre alors sans nouvelle calibration.

Si le résultat de la calibration est douteux, la fenêtre de décision précède celle de l'étape 4 : voir « Résultat douteux : la fenêtre de décision » ci-dessous. Avec « Test rapide : niveau par disquette », la fenêtre de l'étape 4 est différente : elle propose « Mesurer le niveau et écrire » (voir « Calibration rapide : niveau par disquette »).

### Pendant une restauration

La case porte sur la disquette de destination. Si vous la cochez et insérez une disquette sacrifiée, la restauration revient, une fois la calibration terminée, à l'étape « Changer de disquette ». Le journal note `Restauration : calibration terminée sur la disquette sacrifiée.` et l'onglet affiche :

```
Calibration terminée. Retirez la disquette sacrifiée du lecteur A et insérez la disquette de DESTINATION : tout son contenu sera remplacé. Elle sera de nouveau vérifiée avant l'écriture. Puis cliquez sur « Continuer ».
```

Après « Continuer », l'application relit le cylindre 0 de la disquette insérée et refuse d'écrire s'il s'agit de l'original. Elle écrit ensuite l'image sans recalibrer. Le détail est dans [Restaurer une disquette](Restaurer-une-disquette).

Cette attente a, elle aussi, un compte à rebours de 120 secondes, affiché sous les étapes : « Sans réponse, reprise automatique dans 120 s. ». Sans réponse, la restauration reprend seule, comme après un clic sur « Continuer ». Le journal note `Restauration : reprise automatique après 120 s sans réponse.` et l'étape « Changer de disquette » passe en orange (!) avec « reprise automatique après 120 s sans réponse : changement de disquette non confirmé ». La disquette insérée est ensuite vérifiée comme d'habitude : l'original reste refusé, mais une autre disquette reçoit l'image, y compris la disquette sacrifiée si elle est encore dans le lecteur.

## Résultat douteux : la fenêtre de décision

À la fin d'une calibration, complète ou rapide, l'application examine le résultat. S'il est douteux, elle ne poursuit pas d'elle-même : le journal note `Calibration : résultat douteux (…) : courbe affichée, décision demandée.`, avec les raisons entre parenthèses, puis une fenêtre « Calibration precomp » s'ouvre avec un son d'avertissement. En haut, en orange, elle donne les raisons et l'effet de chaque bouton ; au centre, la courbe obtenue, tracée comme dans la fenêtre « Courbe », avec, pour une calibration rapide, la courbe décalée et les mesures du niveau ; en bas, les boutons.

![Fenêtre de décision après une calibration rapide dont la forme ne correspond pas à la référence](images/calibration-decision.png)

*La fenêtre de décision après une calibration rapide lancée par « Calibrer », dont la forme ne correspond pas à la référence : écart de forme de 11,4 ns, et marche de c43 plus haute de 19 ns sur cette disquette que sur la référence. Boutons « Calibration complète », « Conserver le niveau » et « Abandonner le niveau ». Capture faite avec un gw simulé.*

Cette fenêtre n'a pas de compte à rebours : décider demande de regarder la courbe, et la fenêtre attend votre réponse aussi longtemps que nécessaire. Jusqu'à la version 12.2, une calibration non convergée suivie d'une écriture ouvrait à la place une confirmation qui se validait seule au bout de 120 secondes ; elle n'existe plus.

### Les raisons

Le texte commence par « La calibration ne donne pas un bon résultat : », suivi d'une raison par ligne. En calibration par tête, chaque raison commence par `[tête 0]` ou `[tête 1]`.

| Raison | Calibration | Signification |
|---|---|---|
| « non convergée aux cylindres … » | complète | Après la dernière vérification, le résidu reste hors tolérance à ces cylindres, ou ils n'ont pas pu être relus (« non relu »). Chaque cylindre est suivi de son résidu entre parenthèses. |
| « plafond de 300 ns atteint aux cylindres … (support fatigué ?) » | complète ou rapide | Complète : ces cylindres restent sous-compensés alors que la courbe y vaut déjà 300 ns. Rapide : la référence décalée du niveau de cette disquette dépasserait 300 ns ; ces cylindres restent à 300 ns, sous-compensés. |
| « précompensation nulle encore excessive aux cylindres … » | complète ou rapide | Le cas inverse, à 0 ns. |
| « courbe éloignée des mesures (courbe moins mesure) : … » | complète | La courbe s'écarte d'une mesure de plus de 15 ns et de trois incertitudes : ce sont les anneaux rouges de la fenêtre « Courbe ». |
| « forme non conforme à la référence : … » | rapide | La forme mesurée sur cette disquette ne correspond pas à celle de la référence. Les motifs possibles sont détaillés dans « Calibration rapide » des détails techniques, paragraphe « Contrôle de la forme ». |
| « niveau non vérifié par une écriture du motif (… passe(s)) » | rapide | Aucune passe n'a confirmé le niveau dans la tolérance : le niveau retenu, estimé ou dernier écrit, n'a pas été vérifié par une relecture dans la tolérance. |
| « besoin au-delà de 300 ns sur la plupart des cylindres mesurés (support fatigué ?) » | rapide | Moins de trois cylindres de niveau ont un zéro entre 0 et 300 ns, et plus de la moitié des cylindres de niveau mesurés sont au plafond : le niveau retenu est celui estimé sur les cylindres restants (le niveau en cours s'il n'en reste aucun), sans vérification. |
| « précompensation nulle encore excessive sur la plupart des cylindres mesurés » | rapide | Le cas inverse : moins de trois cylindres de niveau ont un zéro entre 0 et 300 ns, et plus de la moitié des cylindres de niveau mesurés ont leur zéro sous 0 ns. Le niveau retenu est celui estimé sur les cylindres restants, sans vérification. |
| « niveau estimé sur … cylindre(s) de niveau seulement (… au plafond ou au plancher) » | rapide | Moins de trois cylindres de niveau ont un zéro entre 0 et 300 ns, sans majorité au plafond ni au plancher : le niveau retenu est celui estimé sur ces seuls cylindres (le niveau en cours s'il n'en reste aucun), sans vérification, et la forme n'est pas vérifiée. |
| « besoin hors de 0 à 300 ns aux cylindres de niveau …, loin du niveau de cette disquette : écartés du niveau » | rapide | Ces cylindres de niveau ont leur zéro au-delà de 300 ns ou sous 0 ns, alors que la référence décalée du niveau retenu y reste à plus de 15 ns de la borne : ils sont écartés du niveau. |
| « témoin du plafond c… non résolu : zone de c… à c… laissée à 300 ns » | rapide | Le témoin du plafond n'a pas donné de zéro confirmé, malgré l'éventuelle passe de plus sur ce seul cylindre : la zone plafonnée de la référence reste à 300 ns. |

### Les boutons

Les boutons, et l'explication affichée sous les raisons, dépendent de la calibration et de ce qui la suit.

**Avant une écriture, calibration complète** (Bibliothèque ou restauration) : boutons « Écrire l'image » et « Arrêter ».

```
Écrire l'image : la courbe est conservée et l'image est écrite avec elle.
Arrêter : l'image n'est pas écrite et cette calibration n'est pas conservée (la calibration précédente est rétablie).
```

**Avant une écriture, calibration rapide** : boutons « Écrire l'image » et « Arrêter », et aussi « Calibration complète » depuis la Bibliothèque.

```
Écrire l'image : l'image est écrite avec le niveau mesuré.
Arrêter : l'image n'est pas écrite ; le niveau n'est pas conservé et les profils de la référence sont rétablis.
```

**Après « Calibrer », calibration complète** : boutons « Conserver la courbe » et « Abandonner la courbe ».

```
Conserver la courbe : elle est enregistrée et appliquée aux prochaines écritures.
Abandonner la courbe : la calibration précédente est rétablie.
```

**Après « Calibrer », calibration rapide** : boutons « Conserver le niveau », « Abandonner le niveau » et « Calibration complète ».

```
Conserver le niveau : le profil décalé reste dans les champs --precomp, pour cette disquette seulement.
Abandonner le niveau : les champs --precomp reprennent leurs valeurs d'avant la calibration rapide.
```

Quand le bouton « Calibration complète » est proposé, une ligne de plus l'explique :

```
Calibration complète : la courbe du lecteur est mesurée de nouveau en test fin, après un avertissement ; elle devient la nouvelle référence de forme.
```

Ce bouton n'existe que pour une calibration rapide, après « Calibrer » ou avant une écriture depuis la Bibliothèque. Il n'est proposé ni pendant une restauration, qui ne refait jamais une calibration, ni quand la référence vient d'être mesurée sur une disquette sacrifiée (voir « Calibration rapide : niveau par disquette »).

**Fermer la fenêtre**, par sa croix ou la touche Échap, équivaut à « Arrêter » avant une écriture, et à « Conserver » sinon.

### Ce que fait chaque choix

| Choix | Journal | Effet |
|---|---|---|
| « Écrire l'image », « Conserver la courbe » ou « Conserver le niveau » | `Calibration : résultat accepté malgré les réserves.` | Le résultat est gardé tel quel ; une courbe non convergée garde sa mention « NON CONVERGÉE ». Avant une écriture, l'image est écrite, après la demande de remise de la disquette si la calibration a été faite sur une disquette sacrifiée. Après « Calibrer », la fenêtre « Courbe » s'ouvre. |
| « Arrêter » ou « Abandonner la courbe », calibration complète | `Calibration abandonnée à votre demande : courbe non conservée, calibration précédente rétablie.` | Les courbes et les profils d'avant cette calibration sont rétablis, ainsi que les niveaux de calibration rapide mesurés avec la référence précédente ; si la famille n'avait aucune calibration, elle n'en a toujours pas. La ligne de calibration affiche « Calibration abandonnée : la calibration précédente est rétablie. » |
| « Arrêter » ou « Abandonner le niveau », calibration rapide | `Calibration rapide abandonnée à votre demande : niveau non conservé, champs --precomp rétablis.` | Les niveaux enregistrés, les champs `--precomp` et le choix « Profil précomp. : », « Manuel » compris, reviennent exactement à leur état d'avant la calibration rapide. La ligne de calibration affiche « Calibration rapide abandonnée : champs --precomp rétablis. » |
| « Arrêter », avant une écriture | en plus : `Écriture annulée : résultat de calibration refusé.` | L'image n'est pas écrite ; la disquette insérée garde le motif de test sur les cylindres calibrés. Une restauration s'arrête : « RESTAURATION ÉCHOUÉE : résultat de calibration refusé ». |
| « Calibration complète » | `Calibration complète demandée après la calibration rapide (…).` | Voir ci-dessous. |

**« Calibration complète ».** Le niveau mesuré reste dans les champs `--precomp`, et une calibration complète du lecteur, en test fin, est proposée. Sa fenêtre d'avertissement habituelle commence par :

```
La calibration rapide ne convient pas à cette disquette (…).
Calibration complète en test fin ci-dessous : elle devient la nouvelle référence de forme du lecteur A. Annuler : rien de plus n'est écrit ; le profil décalé reste dans les champs --precomp.
```

Avant une écriture, cette fenêtre propose la case de la disquette sacrifiée. Cochée, la calibration complète se fait sur la disquette sacrifiée, puis la disquette à écrire est redemandée, son niveau mesuré et l'image écrite (« Mesurer le niveau et écrire », voir « Calibration rapide : niveau par disquette ») ; décochée, la calibration complète se fait sur la disquette à écrire, qui reçoit ensuite l'image avec la nouvelle courbe. « Annuler » n'écrit rien de plus : avant une écriture, le journal indique `Écriture annulée : la calibration n'a pas été lancée.`

**Ordre des fenêtres.** Après une calibration sur une disquette sacrifiée, la fenêtre de décision vient d'abord, pendant que la disquette sacrifiée est encore dans le lecteur ; la demande de remettre votre disquette ne s'affiche qu'ensuite. Pendant une restauration, la fenêtre de décision suspend le chien de garde de la séquence : la restauration attend votre réponse sans s'arrêter.

**Courbe conservée.** Une courbe complète conservée malgré sa non-convergence est réutilisée par l'écriture rapide ou lente suivante de la Bibliothèque, sans nouvelle fenêtre ; le journal le rappelle alors : `Calibration … de la famille … non convergée (…) : écriture avec cette courbe. Pour la refaire, bouton « Calibrer » de l'onglet Écriture, de préférence en test fin.`, avec « commune » ou « par tête », la famille de l'image et la date de la calibration. Une restauration l'utilise de même, avec la réserve « non convergée ».

**Exemple : un lecteur long track.** Sur un lecteur long track réel dont le besoin chute nettement entre les cylindres 45 et 46, les versions précédentes ne parvenaient jamais à faire converger la calibration : elles aboutissaient à un même palier quelle que soit la disquette, environ 193 ns de c40 à c45 sur la tête 0. Depuis la version 12.3, la vérification réajuste une courbe par segments sur les zéros qu'elle mesure elle-même (voir « Déroulement » dans les détails techniques). Avec les mesures réelles transmises à l'auteur, deux cylindres restent toutefois hors tolérance de 5 à 7 ns, c40 sur la tête 0 et c41 sur la tête 1 : la fenêtre de décision les montre dans « non convergée aux cylindres … », et c'est à vous de juger, courbe à l'appui, s'il faut écrire.

## Pas à pas : calibrer manuellement

1. Ouvrez l'onglet « Écriture ».
2. Dans « Image : », choisissez avec le bouton « ... » une image du type que vous allez écrire, par exemple un ADF d'Amiga. Son contenu n'est pas écrit : elle fixe seulement la densité et le nombre de cylindres.
3. Choisissez le type de courbe avec la case « Écriture lente » :
   - **décochée** : une courbe commune aux deux têtes, celle qu'utilisent « Écriture rapide », et « ÉCRIRE LA DISQUETTE » quand « Écriture lente » est décochée ;
   - **cochée** : une courbe par tête, celle qu'utilisent « Écriture lente » et la restauration. Voir [Écriture lente](Écriture-lente).
4. Dans la liste « Calibration précomp : », choisissez :
   - « Test standard : 1 cylindre sur 10 » : quelques minutes ;
   - « Test fin : tous les cylindres » : un quart d'heure environ, plus précis.

   Le troisième choix, « Test rapide : niveau par disquette », ne fait pas de calibration complète : il mesure seulement le niveau de la disquette insérée, sur la courbe d'une calibration complète existante. Voir « Calibration rapide : niveau par disquette » ci-dessous.
5. Vérifiez le lecteur choisi dans la liste « Lecteur : » du bandeau supérieur, puis insérez la disquette sacrifiée dans ce lecteur. Faites-le avant l'étape suivante : la fenêtre d'avertissement lance la calibration d'elle-même au bout de 120 secondes.
6. Cliquez sur « Calibrer ». La fenêtre « Calibration precomp » résume l'opération et rappelle l'usure du support. Cliquez sur « Lancer la calibration » pour la lancer, ou sur « Annuler » pour y renoncer.
7. Suivez la progression sous la ligne de calibration : une barre et un texte du type `Calibration : passe 1/5, 0 ns, écriture  -  0 %  -  reste environ …`.
8. À la fin, le texte devient `Calibration terminée en …` et la fenêtre « Courbe » s'ouvre. Vérifiez-la à l'aide des trois critères de l'exemple 3 ci-dessous. Si le résultat est douteux, la fenêtre de décision s'ouvre d'abord : « Conserver la courbe » ouvre ensuite la fenêtre « Courbe », « Abandonner la courbe » rétablit la calibration précédente (voir « Résultat douteux : la fenêtre de décision »).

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
4. À la fin de la calibration, le journal écrit `Calibration terminée : écriture de l'image avec le profil obtenu.` et l'écriture démarre aussitôt, sur la même disquette. La fenêtre « Courbe » ne s'ouvre pas : pour l'afficher, cliquez sur « Courbe » dans l'onglet « Écriture », ou sur la carte « Courbe de calibration » de l'onglet « Accueil ».

## Exemple 2 : une calibration manuelle, ligne par ligne

Lecteur A, image `Workbench 1.3.adf`, « Écriture lente » décochée, « Test standard : 1 cylindre sur 10 ». Après un clic sur « Calibrer », la fenêtre d'avertissement affiche :

```
Calibration de la précompensation sur le lecteur A (test standard, un cylindre sur 10).

Image : Workbench 1.3.adf, famille Standard 2 us, 80 cylindres d'après l'image.
Motif de test : données pseudo-aléatoires générées à la densité de l'image, son contenu n'est pas écrit.
Cylindres de test : 0,10,20,30,40,50,60,70,79 (2 faces), ÉCRASÉS à chaque passe. Durée estimée : 2 min pour 5 passes.

ATTENTION : la calibration écrit le motif de test sur les mêmes pistes à chaque passe (5 passes prévues, jusqu'à 8 si la courbe demande un encadrement ou des mesures complémentaires (30 cylindres au plus)). Ces écritures répétées sollicitent le support magnétique et peuvent le fatiguer.

Insérez de préférence une disquette sacrifiée (vierge ou sans valeur), puis validez.

Sans réponse, la calibration démarre automatiquement dans 120 s.
```

- « lecteur A » : le lecteur choisi dans le bandeau.
- « famille Standard 2 us » : le type d'image. Un ADF utilise des cellules de 2 µs, la durée d'un bit sur la disquette. Certains IPF ou HFE à cellules plus courtes relèvent de la famille « Long track 1,89 us ». Chaque famille a sa propre calibration.
- « 80 cylindres d'après l'image » : déduit de la taille de l'ADF, 901 120 octets.
- « Cylindres de test » : de 0 à 70 de dix en dix, plus le dernier, le 79. En test fin, ce serait 0-79.
- « Durée estimée » et « 5 passes prévues » : la première estimation de l'application, trois passes de mesure et deux de vérification. La barre de progression la corrige ensuite avec les durées réellement mesurées. « jusqu'à 8 » : selon les mesures, une passe d'encadrement peut s'ajouter, si des cylindres restent sous-compensés à la plus forte valeur essayée, et, en test standard seulement, deux passes de mesures complémentaires (30 cylindres au plus). La calibration compte ainsi de quatre à huit passes en test standard, de quatre à six en test fin, où l'avertissement indique « jusqu'à 6 si la courbe demande un encadrement ».
- « ATTENTION … » et « Insérez de préférence une disquette sacrifiée … » : voir « Quelle disquette utiliser ». Lancée par « Calibrer », la calibration n'est suivie d'aucune écriture : la fenêtre ne propose donc pas la case de la disquette sacrifiée.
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
| `Pente moyenne : … ; estimation par cylindre : c0=…` | La pente indique de combien le décalage varie quand la précompensation augmente de 1 ns. Elle est négative : davantage de précompensation réduit le décalage. Suit, pour chaque cylindre testé, la valeur qui annule le décalage. Un `*` signale une valeur extrapolée, un `^` une valeur plafonnée à 0 ou 300 ns : elles sont moins fiables. Sur les lignes recalculées après l'ajustement, un `!` signale un point isolé, écarté de la courbe. |
| `Courbe ajustée : …` | La courbe qui relie ces valeurs, son type (« linéaire », « 1/rayon », « 1/rayon² », « monotone interpolée » ou « monotone par segments ») et le profil `--precomp` qui en découle. |
| `passe de vérification` | Le profil obtenu est écrit puis relu pour contrôler le résultat. Une seconde vérification a lieu si des cylindres ont dû être corrigés : elle ne réécrit et ne relit que les cylindres dont la valeur a changé, et le journal l'annonce par `Calibration : passe de vérification 2/2 ciblée sur les cylindres modifiés : …`. |
| `Résidu après vérification` | Le décalage restant. Une valeur proche de zéro indique un bon résultat. Le résidu d'un point isolé est suivi de « (isolée) » : il ne compte pas pour la convergence. |
| `Calibration terminée : profil …` | Le profil final, puis la valeur retenue pour chaque cylindre, dix par ligne. La dernière ligne confirme que le profil est enregistré et que le mode Auto l'appliquera. |

En test standard, le journal peut aussi annoncer des mesures complémentaires, par `Calibration : anomalie de la courbe (…) : mesures complémentaires des cylindres …` puis deux lignes `Calibration : mesure complémentaire A des cylindres …` et `… B …` : voir l'exemple 4.

Si le journal contient aussi `Calibration non convergée aux cylindres …`, `Écart à la courbe de plus de 15 ns …`, `Valeurs peu fiables : …`, `Point(s) isolé(s) écarté(s) de la courbe : …`, `Changement de sens du besoin …`, `Le besoin redescend à partir de …`, `Plafond de 300 ns atteint …`, `Précompensation nulle encore excessive …`, `Plafond atteint alors que la calibration précédente …` ou `Calibration faite sur une disquette sacrifiée qui atteint le plafond …`, consultez les exemples suivants et « En cas de problème ». Une ligne `Écart avec la calibration précédente du lecteur …` compare la nouvelle courbe à celle de la calibration précédente, et une ligne `Forme comparée à la calibration précédente du lecteur …` compare leurs mesures : voir « Lecteur ou support : comparer deux calibrations ». Une ligne `Vérification : … cylindre(s) hors tolérance, courbe réajustée sur les zéros mesurés par la vérification (…) : …` signale qu'une courbe par segments a été réajustée pendant la vérification : voir « Déroulement » dans les détails techniques. Si la calibration remplace la référence d'une calibration rapide, le journal ajoute `Nouvelle référence de forme (…) : les niveaux mesurés avec la précédente sont abandonnés.`

## Exemple 3 : lire la fenêtre « Courbe » en trois critères

La fenêtre, intitulée par exemple « Courbe de précompensation - Standard 2 us » pour un ADF (suivi de « , une courbe par tête » en écriture lente), s'ouvre à la fin d'une calibration lancée par « Calibrer ». Elle peut être rouverte à tout moment avec le bouton « Courbe » de l'onglet « Écriture », qui affiche la courbe du type de l'image choisie, ou avec la carte « Courbe de calibration » de l'onglet « Accueil », qui affiche la dernière calibration (voir « Afficher la courbe de calibration »).

![Fenêtre Courbe en écriture lente, données de simulation](images/courbe-par-tete.png)

*Données de simulation, capture d'une version précédente. La version actuelle ajoute à la légende les symboles « mesure encadrée », « extrapolée », « plafonnée », « écart > 15 ns et > 3 incertitudes » et « au-delà des mesures », ainsi que « isolée » et « changement de sens » quand la courbe comporte un point isolé ou un changement de sens.*

En haut, le titre rappelle la famille, le lecteur et la date de la calibration, par exemple « Standard 2 us : lecteur A, 14/10/2026 21:41, une courbe par tête ». Pour une courbe commune, il donne aussi le type de courbe, par exemple « courbe monotone par segments », et ses valeurs au premier et au dernier cylindre. Le graphique montre la précompensation en ns (axe vertical) pour chaque cylindre (axe horizontal). Chaque point est une mesure, avec une barre d'incertitude. La ligne est la valeur retenue, cylindre par cylindre. En écriture lente, la tête 0 est en bleu et la tête 1 en orange. Un trait vertical en pointillés marque un changement de sens du besoin, et une croix un point isolé : voir l'exemple 4.

Une calibration est bonne si les trois critères sont remplis :

1. **Le titre ne contient pas « NON CONVERGÉE » en rouge.** Sinon, après la dernière vérification, le décalage restait trop grand sur au moins un cylindre, ou ce cylindre n'a pas pu être relu. Refaites un test fin, ou essayez une autre disquette. Vérifiez également que le lecteur et la date indiqués correspondent bien à votre lecteur actuel.
2. **Aucun point n'est entouré d'un anneau rouge.** Un anneau rouge signale un cylindre dont la mesure s'écarte de la courbe de plus de 15 ns et de plus de trois incertitudes : à cet endroit, la courbe ne suit pas le besoin mesuré. C'est le cas, par exemple, d'une baisse du besoin que la courbe n'a pas retenue comme changement de sens, faute d'être assez nette ou appuyée sur des mesures encadrées. Un test fin mesure chaque cylindre et permet de trancher. Une croix n'a pas d'anneau rouge : c'est un point isolé, écarté volontairement de la courbe.
3. **Les points sont surtout pleins, et la courbe reste hors de la zone hachurée.** Un point plein est une valeur encadrée par deux mesures, donc fiable. Un rond creux est une valeur extrapolée, un carré une valeur plafonnée à 0 ou 300 ns. La zone hachurée couvre les valeurs au-dessus de la plus forte précompensation essayée : là, la courbe n'est qu'extrapolée.

Sous le graphique, le tableau donne le profil `--precomp`, la valeur retenue pour chaque cylindre et, pour chaque mesure, son origine (« encadrée », « extrapolée », « plafonnée » ou « isolée »), son écart à la courbe et le résidu de vérification. Ce texte peut être sélectionné et copié.

## Exemple 4 : quand le besoin redescend

Cas réel, observé sur un lecteur d'Amiga : la calibration estime le besoin à 212 ns au cylindre 40, puis à 154 ns au cylindre 50. Le besoin monte jusqu'au cylindre 40, puis redescend : sur cette zone, la règle générale, davantage de précompensation vers le centre, ne s'applique pas à ce lecteur.

**Avant la version 12.1.** La courbe devait monter avec le cylindre. Ne pouvant pas redescendre de 212 à 154 ns, elle remplaçait le pic et le creux par un palier unique, situé entre les deux valeurs : trop bas pour le cylindre 40, trop haut pour le cylindre 50. La correction appliquée après la vérification devait, elle aussi, rester croissante et ne pouvait pas défaire ce palier. La calibration se terminait « NON CONVERGÉE », avec un anneau rouge sur c40 et sur c50.

**Depuis la version 12.1**, la calibration procède ainsi :

1. **Mesures complémentaires.** En test standard, une chute du besoin de plus de 15 ns, et de plus de trois incertitudes, entre deux cylindres testés voisins déclenche deux passes supplémentaires. Elles portent sur les cylindres situés entre les deux, et sur le cylindre situé deux crans avant la zone et celui situé deux crans après. Ici, les cylindres 38, 41 à 49 et 52 sont ajoutés ; les cylindres 40 et 50, qui bordent la zone, sont remesurés. La passe A écrit chaque cylindre ajouté à la valeur interpolée entre les cylindres testés qui l'entourent, la passe B de l'autre côté du zéro que la passe A laisse prévoir, pour que la valeur de chaque cylindre ajouté soit encadrée par deux mesures. Le journal l'annonce par une ligne `Calibration : anomalie de la courbe (chute entre c40 et c50) : mesures complémentaires des cylindres …, en deux passes, pour distinguer une marche, une rampe ou un point isolé.` En test fin, tous les cylindres sont déjà mesurés : cette étape n'a pas lieu.
2. **Courbe monotone par segments.** Si la chute est nette et confirmée par des mesures encadrées, la courbe n'est plus contrainte de monter partout : elle monte jusqu'au pic, redescend jusqu'au creux, puis remonte si les mesures le demandent. Si les mesures complémentaires confirment les deux valeurs, elle passe près de 212 ns vers le cylindre 40 et de 154 ns vers le cylindre 50, au lieu d'un palier. Son type est « monotone par segments ».
3. **Journal.** Le bilan signale la forme retenue : `Le besoin redescend à partir de c… : courbe monotone par segments. La même signature sur une autre disquette désigne le lecteur, sinon le support.` Si le besoin remonte ensuite, la ligne devient `Changement de sens du besoin entre c… et c… : …`, avec le dernier cylindre de la montée et le dernier cylindre de la descente. Ces cylindres dépendent des mesures complémentaires.
4. **Fenêtre « Courbe ».** Un trait vertical en pointillés marque chaque changement de sens, avec la légende « changement de sens ».

![Fenêtre Courbe d'une courbe monotone par segments](images/courbe-segments.png)

*Une courbe monotone par segments : le changement de sens du besoin est marqué par un trait vertical en pointillés.*

Si les mesures complémentaires montrent au contraire un seul cylindre écarté de ses voisins, alors que ceux-ci s'accordent de part et d'autre, ce cylindre est traité comme un point isolé : un défaut ponctuel probable de la disquette de calibration. Il est marqué d'une croix, et la courbe ne le suit pas.

**Que faire ?** Rien, si la calibration a convergé : la courbe suit votre lecteur. Pour savoir si la forme vient du lecteur ou de la disquette de calibration, refaites une calibration sur une autre disquette sacrifiée : si la même forme revient, elle vient du lecteur. Voir aussi la section suivante.

## Lecteur ou support : comparer deux calibrations

Des calibrations répétées par l'auteur avec un même lecteur réel, sur quelques disquettes, ont montré deux choses :

- **La forme de la courbe est propre au lecteur.** D'une disquette à l'autre, elle reste la même, par exemple une marche nette entre deux cylindres, présente sur les deux têtes. Seul son niveau varie un peu.
- **Le niveau dépend du support.** Une disquette fatiguée demande davantage de précompensation et peut atteindre le plafond de 300 ns. Un plafond atteint sur une disquette, mais pas sur une autre en bon état avec le même lecteur, indique donc un support dégradé.

Ces deux observations portent sur un seul lecteur : elles restent une hypothèse pour les autres. La calibration rapide s'appuie sur elles (voir « Calibration rapide : niveau par disquette »), et chaque calibration complète compare désormais sa forme à celle de la calibration précédente du même lecteur, pour la vérifier sur votre matériel (voir « Forme comparée à la calibration précédente » ci-dessous).

**En pratique**, calibrez sur une disquette sacrifiée en bon état, du même type que la disquette à écrire (voir « Quelle disquette utiliser »). Calibrée sur une disquette fatiguée, la courbe surestime le besoin d'une disquette en bon état.

### Écart avec la calibration précédente

À la fin d'une calibration, si une calibration précédente du même lecteur est encore enregistrée, le journal compare les deux courbes dans le bilan, avant le profil final. Par exemple (valeurs données à titre d'exemple) :

```
Écart avec la calibration précédente du lecteur A (14/10/2026 21:41) : +12 ns en moyenne (de +4 à +25 ns).
```

- « lecteur A » : le lecteur choisi dans le bandeau. Entre parenthèses, la date de la calibration précédente.
- L'écart : la nouvelle courbe moins la précédente, cylindre par cylindre, sur les cylindres communs aux deux courbes. La ligne donne sa moyenne, puis sa plus petite et sa plus grande valeur. Positif, la nouvelle courbe applique davantage de précompensation.
- La comparaison porte sur la même famille d'images et sur la même courbe : la courbe commune avec la courbe commune, chaque tête avec la même tête. En écriture lente, la ligne est préfixée par `[tête 0]` ou `[tête 1]`.
- Elle n'a pas lieu si la calibration précédente a été faite sous une autre lettre de lecteur, ni si aucune n'est enregistrée : première calibration, calibrations effacées, ou mise à jour de Greaseweazle Studio (voir « Calibrations d'une version précédente »).

L'application ne juge pas cet écart : elle le donne pour comparaison. Un petit écart, à peu près le même sur tous les cylindres, est attendu d'une disquette à l'autre : seul le niveau a changé. Un écart net désigne plutôt la disquette de calibration : pour trancher, recalibrez sur une autre disquette sacrifiée en bon état.

### Forme comparée à la calibration précédente

Dans les mêmes conditions, le journal sépare ensuite le niveau de la forme, à partir des mesures elles-mêmes plutôt que des courbes. Par exemple (valeurs données à titre d'exemple) :

```
Forme comparée à la calibration précédente du lecteur A (14/10/2026 21:41), sur 18 cylindres mesurés par les deux : niveau +12 ns, écart de forme 2,4 ns (au plus +5 ns, à c40).
```

- « sur 18 cylindres mesurés par les deux » : les cylindres dont la valeur est encadrée par la mesure dans les deux calibrations. Il en faut au moins 4 ; sinon, la ligne n'apparaît pas.
- « niveau » : la moyenne des différences, nouvelle mesure moins ancienne, sur ces cylindres : le décalage uniforme entre les deux disquettes.
- « écart de forme » : l'écart-type de ces différences autour de leur moyenne. Une forme propre au lecteur donne un écart de forme de quelques nanosecondes, proche du bruit de mesure. Entre parenthèses, le plus grand écart à la moyenne et son cylindre.

Comme la ligne d'écart, elle n'est qu'informative et n'a lieu qu'avec une calibration précédente du même lecteur, encore enregistrée. Elle sert à vérifier sur votre matériel l'hypothèse « forme du lecteur, niveau du support » sur laquelle repose la calibration rapide : un écart de forme qui reste faible d'une disquette à l'autre la conforte. Les seuils du contrôle de forme de la calibration rapide pourront être ajustés d'après ces mesures.

### Plafond nouveau

Si la nouvelle calibration laisse des cylindres au plafond, encore sous-compensés à 300 ns, alors que la courbe précédente du même lecteur n'atteignait 300 ns sur aucun cylindre commun, le journal ajoute, après la ligne d'écart :

```
Plafond atteint alors que la calibration précédente du même lecteur ne l'atteignait pas : support de calibration probablement fatigué (sinon têtes à nettoyer, ou autre lecteur sous la même lettre).
```

Recalibrez sur une disquette sacrifiée en bon état. Si le plafond disparaît, la disquette qui l'atteignait était fatiguée. S'il revient sur une disquette en bon état, le lecteur est en cause : nettoyez ses têtes, et vérifiez que la lettre choisie dans « Lecteur : » désigne bien le lecteur calibré la fois précédente.

## Calibration rapide : niveau par disquette

### Principe

La calibration rapide, ajoutée en version 12.3, part de l'observation décrite dans « Lecteur ou support : comparer deux calibrations » : la forme de la courbe tient au lecteur, son niveau au support. Elle reprend telle quelle la courbe de la dernière calibration complète du lecteur, appelée **référence de forme**, et ne mesure, sur la disquette qui va recevoir l'image, qu'un **niveau** : un décalage uniforme, en nanosecondes, ajouté à toute la courbe. Le profil obtenu, la référence décalée, sert à écrire cette disquette, et elle seule.

Cette observation a été faite par l'auteur sur un lecteur et quelques disquettes. La calibration rapide vérifie donc à chaque mesure que la forme de la disquette correspond à celle de la référence, et vous laisse décider si ce n'est pas le cas. Ses seuils pourront être ajustés quand d'autres lecteurs auront été mesurés (voir « Forme comparée à la calibration précédente »).

### Quand l'utiliser

| Situation | Conseil |
|---|---|
| Vous écrivez des disquettes d'âges ou d'états différents | Test rapide : chaque disquette reçoit le niveau qui lui convient, au lieu de celui de la disquette de calibration. |
| La disquette à écrire est rare et vous ne voulez pas la solliciter | Test rapide, avec une référence faite une fois pour toutes sur une disquette sacrifiée : au plus 3 écritures du motif par piste, sur 4 à 9 cylindres par tête, contre 4 à 8 passes pour une calibration complète. |
| Aucune calibration complète n'existe pour ce type d'image | Le premier test rapide fait d'abord une calibration complète en test fin, qui devient la référence : prévoyez une disquette sacrifiée en bon état. |
| Vous alternez deux lecteurs | À éviter : voir « Limites » ci-dessous. |
| Image haute densité, flux SCP ou RAW, secteurs durs, TG43 | Sans effet : ces écritures se font sans calibration (voir [Formats et limites](Formats-et-limites)). |

### Activer le test rapide

Dans l'onglet « Écriture », choisissez « Test rapide : niveau par disquette », le troisième choix de la liste « Calibration précomp : ». Le choix est enregistré dans la configuration. L'infobulle de la liste résume la différence :

```
Test standard (un cylindre sur 10) ou test fin (tous les cylindres) : calibration complète, qui mesure la courbe de précompensation du lecteur ; elle est faite une fois, puis réutilisée.
Test rapide : la forme de la courbe vient de la dernière calibration complète du lecteur (la référence). Avant chaque écriture depuis la Bibliothèque ou une restauration, et avec « Calibrer », seul son niveau est mesuré sur la disquette insérée : 4 à 9 cylindres par tête, 1 à 3 écritures du motif par piste. Sans référence utilisable, une calibration complète en test fin est faite d'abord ; elle devient la référence.
```

Ce choix modifie :

- **« Écriture rapide » et « Écriture lente » de la Bibliothèque** : le niveau est mesuré avant chaque écriture, sur la courbe commune en écriture rapide, sur les courbes par tête en écriture lente. Leur infobulle le rappelle : « Test rapide choisi dans l'onglet Écriture : avant l'écriture, le niveau de la courbe est mesuré sur la disquette à écrire (4 à 9 cylindres par tête, 1 à 3 écritures du motif par piste). »
- **« Calibrer »** : le niveau de la disquette insérée est mesuré, sans écrire d'image. Infobulle : « Test rapide : mesure seulement le niveau de la disquette insérée, sur la forme de la dernière calibration complète du lecteur ; le profil obtenu est placé dans les champs --precomp, pour cette disquette. »
- **La restauration**, si ce choix est fait avant de la lancer : voir « Pendant une restauration » ci-dessous.

**Les champs `--precomp`.** Le profil obtenu est placé dans les champs de précompensation, ceux des deux têtes en écriture lente, et ne vaut que pour la disquette mesurée : il n'est pas enregistré comme profil de la famille. À la fin de la mesure, le choix « Profil précomp. : » passe à « Auto (selon image) » s'il ne l'était pas : le profil décalé est ainsi remplacé par le profil de la référence au prochain changement d'image, de profil ou de la case « Écriture lente », et au début de chaque écriture depuis la Bibliothèque. Après une écriture depuis la Bibliothèque, il est aussi remplacé dès la fin de l'écriture, contrôle après écriture et réécritures compris, si « Auto (selon image) » est toujours choisi ; le journal note `Calibration rapide : écriture terminée, champs --precomp remis au profil de la référence (le profil décalé ne valait que pour la disquette écrite).` Ainsi, « ÉCRIRE LA DISQUETTE » n'écrit jamais une autre disquette avec ce niveau. En restauration, l'onglet « Écriture » est remis dans son état d'avant à la fin. Si vous abandonnez le niveau dans la fenêtre de décision, les champs et le choix du profil, « Manuel » compris, reviennent à leur état d'avant la mesure. Le texte gris à droite de « ÉCRIRE LA DISQUETTE » le rappelle : « Profil Standard 2 us de cette disquette (calibration rapide du …, lecteur A) : référence du … décalée de …. À n'utiliser que pour cette disquette (bouton Courbe). ». « ÉCRIRE LA DISQUETTE » ne calibre jamais : après « Calibrer », le profil décalé reste dans les champs et ce bouton écrit avec lui.

### Pas à pas : de la référence à chaque disquette

1. **Faites la référence, une fois.** Insérez une disquette sacrifiée en bon état, du même type que les disquettes à écrire. Dans l'onglet « Écriture », choisissez une image du type à écrire, cochez « Écriture lente » si vous écrivez en écriture lente ou si vous restaurez, choisissez « Test fin : tous les cylindres », puis cliquez sur « Calibrer » (voir « Pas à pas : calibrer manuellement »). Une référence en test standard est acceptée, mais le journal conseille le test fin.
2. **Choisissez « Test rapide : niveau par disquette »** dans « Calibration précomp : ».
3. **Pour chaque disquette**, dans l'onglet « Bibliothèque », sélectionnez l'image, insérez la disquette à écrire, jamais une disquette sacrifiée, puis cliquez sur « Écriture lente » ou « Écriture rapide ».
4. La fenêtre « Calibration precomp » de la calibration rapide s'ouvre, avec un son d'avertissement (texte ci-dessous). Cliquez sur « Lancer la calibration ». Sans réponse, la mesure démarre d'elle-même au bout de 120 secondes, sur la disquette insérée ; « Annuler » n'écrit rien (`Écriture annulée : la calibration rapide n'a pas été lancée.`).
5. Suivez la progression sous la ligne de calibration, par exemple `Calibration rapide : passe 1/2, niveau +6 ns, écriture  -  0 %  -  reste environ …`. Il faut 1 à 3 passes, 2 en général.
6. Si le résultat est bon, la ligne de calibration indique `Calibration rapide terminée en … : niveau …, forme conforme.` et l'image est écrite aussitôt. La ligne peut aussi se terminer par « forme approximative. » (l'image est alors écrite aussitôt, sauf autre réserve), « forme NON CONFORME. », « forme non vérifiée (limite de 0 ou 300 ns atteinte). » ou « forme non vérifiée (trop peu de cylindres mesurés). » ; dans ces trois derniers cas, comme pour toute autre réserve, la fenêtre de décision s'ouvre d'abord (voir « Résultat douteux : la fenêtre de décision »).

Pour la disquette suivante, reprenez à l'étape 3 : seule la référence est réutilisée, le niveau est mesuré de nouveau.

### La fenêtre d'avertissement

Avant une écriture depuis la Bibliothèque, avec une référence en test fin dont le besoin chute nettement entre c45 et c46, la fenêtre affiche par exemple :

```
Calibration rapide avant l'écriture : la disquette à écrire reçoit le motif de test sur ces seuls cylindres, au plus 3 fois, puis l'image.

Calibration rapide de la précompensation sur le lecteur A : seul le niveau de la courbe est mesuré, sur la disquette insérée.

Référence : calibration complète du 14/10/2026 21:41 (test fin), dont la forme est reprise telle quelle.
Image : Workbench 1.3.adf, famille Standard 2 us.
Cylindres mesurés : 2,22,43,45,46,48,63,79 (2 faces), ÉCRASÉS à chaque passe ; 1 à 3 passes, 2 en général. Durée estimée : 1 min.

Le niveau dépend du support : il doit être mesuré sur la disquette qui recevra l'image. N'insérez pas de disquette sacrifiée. Une calibration complète écrit le motif 4 à 8 fois sur ses cylindres de test ; la calibration rapide, 3 fois au plus.

Sans réponse, la calibration démarre automatiquement dans 120 s.
```

- Pas de case de disquette sacrifiée : la mesure n'a de sens que sur la disquette à écrire.
- « Cylindres mesurés » : les cylindres de niveau et, ici, les deux témoins de la marche, c45 et c46. En écriture lente, si les deux têtes n'ont pas les mêmes cylindres, la ligne les donne tête par tête.
- Pendant une restauration, « la disquette à écrire » devient « la disquette de destination ».
- Après « Calibrer », la première phrase est absente, et la consigne finale devient : « Aucune image n'est écrite. Insérez la disquette que vous allez écrire : le profil obtenu est placé dans les champs --precomp et ne vaut que pour elle. »
- La ligne orange décompte les 120 secondes au-dessus des boutons « Lancer la calibration » (touche Entrée) et « Annuler » (touche Échap ou croix de la fenêtre).

### Ce qui est écrit

- **Les seuls cylindres de mesure, sur les deux faces** : 6 cylindres de niveau, 2 témoins de marche si la référence a une marche nette, 1 témoin du plafond si la référence atteint 300 ns en fin de disquette, soit 6 à 9 cylindres par tête en général. Si la référence n'offre que 4 ou 5 cylindres fiables, la mesure se fait sur ceux-là ; en dessous de 4, elle est impossible. Aucune autre piste n'est touchée avant l'écriture de l'image.
- **1 à 3 passes.** Chaque passe écrit la référence décalée du niveau en cours sur ces cylindres (le témoin du plafond, lui, est écrit à son zéro estimé dès qu'il est connu ; une éventuelle passe de plus n'écrit que ce témoin), avec le motif de test de la calibration complète, puis les relit sur trois tours. Chaque piste reçoit donc le motif 3 fois au plus.
- **Le niveau retenu** est celui d'une passe écrite et vérifiée : le décalage résiduel moyen relu reste dans la tolérance. Sinon, après 3 passes, ou dès qu'une passe ne change plus le niveau, le niveau estimé ou le dernier écrit est retenu sans vérification, et signalé.
- L'image écrite ensuite remplace le motif sur ces cylindres.

### Ce que montre le journal

Pour l'exemple de la fenêtre ci-dessus, en écriture rapide, avec un niveau vérifié à la deuxième passe (les valeurs mesurées sont remplacées par « … ») :

```
=== Calibration rapide : lecteur A, image Workbench 1.3.adf (Standard 2 us, courbe commune) ===
Référence de forme : calibration complète (test fin) du 14/10/2026 21:41, lecteur A ; cylindres de niveau : 2,22,43,48,63,79.
Témoins de marche : c45 et c46 (contrôle de la forme, hors calcul du niveau).
Niveau de départ : … ns (médiane de la référence et des 4 derniers niveaux mesurés avec elle).
Cylindres de niveau choisis parmi les cylindres mesurés et vérifiés de la référence ; exclus : cylindres 0 et 1, changements de sens et leurs voisins, pentes raides, valeurs hors de 20 à 260 ns, points isolés ou hors tolérance.
Calibration rapide : passe 1/3, niveau … ns
>>> gw write --drive=A --pre-erase --no-verify --tracks=c=2,22,43,45,46,48,63,79:h=0-1 --precomp 2=…:22=…:43=…:45=…:46=…:48=…:63=…:79=… "…\Temp\GreaseweazleGUI\precomp-pattern.hfe"
>>> gw read --drive=A --revs=3 --tracks=c=2,22,43,45,46,48,63,79:h=0-1 "…\Temp\GreaseweazleGUI\precomp-calib.scp"
  niveau … ns : décalage résiduel moyen … ns (de … à …), score jitter moyen …, 8 cylindre(s)
Niveau estimé : … ns ± … (6 cylindres ; écarts à la forme de … à … ns ; écart de forme … ns).
Niveau hors tolérance (décalage résiduel moyen … ns, tolérance …) : passe suivante à … ns.
Calibration rapide : passe 2/3, niveau … ns
…
Niveau estimé : … ns ± … (6 cylindres ; écarts à la forme de … à … ns ; écart de forme … ns).
Niveau vérifié à la passe 2 : décalage résiduel moyen … ns (tolérance …) : niveau retenu … ns.
Forme conforme à la référence (écart de forme … ns).
Calibration rapide terminée en … : 2 passe(s), 32 écritures de piste sur 8 cylindres (2 faces), aucune ailleurs.
Niveau retenu : … ns.
Profil Standard 2 us de cette disquette : 0=…
Calibration rapide terminée : écriture de l'image avec le niveau mesuré.
```

| Ligne | Signification |
|---|---|
| `=== Calibration rapide : … ===` | Le lecteur, l'image, la famille et le type de courbe : « courbe commune », « une courbe par tête », ou « forme commune, niveau mesuré par tête » quand une restauration applique la courbe commune aux deux têtes. |
| `Référence de forme : …` | La calibration complète reprise, son type de test, sa date et son lecteur, puis les cylindres de niveau. En écriture lente, une ligne par tête, préfixée par `[tête 0]` ou `[tête 1]`. |
| `Témoins de marche : …`, `Témoin du plafond : …` | Les cylindres de contrôle, présents seulement si la référence a une marche nette ou atteint 300 ns en fin de disquette. Ils ne comptent pas dans le niveau. |
| `Niveau de départ : …` | Seulement si des niveaux ont déjà été mesurés avec cette référence et que la médiane de 0 ns (la référence) et des 4 derniers d'entre eux, arrondie à la nanoseconde, n'est pas nulle : la première passe part de cette médiane, ce qui économise souvent une passe. Sinon, la première passe écrit la référence telle quelle. |
| `Niveau estimé : …` | Après chaque passe : le niveau calculé, son incertitude, le nombre de cylindres retenus, l'étendue de leurs écarts à la forme et l'écart de forme (voir les détails techniques). |
| `Niveau hors tolérance … : passe suivante à … ns.` | La passe écrite ne s'annule pas encore à la relecture : la suivante écrit la référence décalée du niveau estimé. |
| `Niveau vérifié à la passe … : … niveau retenu … ns.` | Le niveau écrit à cette passe s'annule à la relecture, dans la tolérance : c'est lui qui est retenu. |
| `Forme conforme à la référence (…)` | Le contrôle de la forme. Les autres verdicts sont `Forme approximative (écart de forme … ns) : courbe décalée appliquée ; une calibration complète de cette disquette serait plus précise.` et `Forme non conforme à la référence : ….` |
| `Calibration rapide terminée en … : … écritures de piste sur … cylindres (2 faces), aucune ailleurs.` | Le bilan des écritures : ici 2 passes de 8 cylindres sur 2 faces, soit 32 écritures de piste. |
| `Profil … de cette disquette : …` | Le profil `--precomp` placé dans les champs : la référence décalée du niveau retenu, bornée entre 0 et 300 ns. |

Selon la référence et la disquette, d'autres lignes peuvent apparaître : les notes `Référence en test standard : …`, `Référence non convergée : …`, `Densité de l'image différente de celle de la référence de … %.` ou `Trop peu de cylindres de mesure selon les règles habituelles : règles élargies (…).` au début ; `Niveau non vérifié après 3 passes (…) : niveau estimé … ns retenu.` ou `Niveau stable mais non vérifié à la passe … (…) : niveau … ns retenu.` ; `Écart isolé à c… (… ns par rapport à la forme) : défaut ponctuel probable de cette disquette, écarté du niveau.` ; `besoin hors de 0 à 300 ns aux cylindres de niveau …, loin du niveau de cette disquette : écartés du niveau.` ; `témoin du plafond c… non résolu : zone de c… à c… laissée à 300 ns.` ; les lignes du plafond, du plancher, du témoin du plafond et de l'historique, décrites dans les détails techniques.

### Variante : référence faite sur une disquette sacrifiée

Si aucune référence utilisable n'existe, par exemple à la première écriture après une mise à jour, une écriture depuis la Bibliothèque commence par une calibration complète en test fin. Le journal l'annonce par `Calibration rapide impossible : … Calibration complète en test fin d'abord : elle devient la référence de forme du lecteur.`

1. La fenêtre d'avertissement de la calibration complète commence par :

   ```
   Calibration rapide impossible : aucune calibration commune pour la famille Standard 2 us.
   Calibration complète en test fin ci-dessous : elle devient la référence de forme du lecteur A, reprise ensuite par la calibration rapide de chaque disquette. Une disquette sacrifiée en bon état, du même type que la disquette à écrire, donne la meilleure référence.
   ```

   La suite est celle de toute calibration complète avant une écriture (voir « L'avertissement avant chaque calibration »).
2. Cochez « J'ai inséré une disquette sacrifiée : me redemander la disquette à écrire après la calibration », remplacez la disquette à écrire par une disquette sacrifiée en bon état, puis cliquez sur « Lancer la calibration ».
3. À la fin, après la fenêtre de décision si le résultat est douteux, une fenêtre « Calibration precomp » affiche :

   ```
   Calibration terminée : elle devient la référence de forme du lecteur A.

   Retirez la disquette sacrifiée et insérez la disquette à écrire, puis cliquez sur « Mesurer le niveau et écrire » : son niveau de précompensation est mesuré sur les cylindres … (2 faces, 1 à 3 écritures du motif par piste), puis l'image est écrite.
   Annuler : l'image n'est pas écrite.
   ```

   En dessous, la ligne orange « Sans réponse, la mesure du niveau puis l'écriture démarrent automatiquement dans 120 s. » décompte les secondes, au-dessus des boutons « Mesurer le niveau et écrire » et « Annuler ».
4. Échangez les disquettes, puis cliquez sur « Mesurer le niveau et écrire ». La calibration rapide démarre sans nouvel avertissement, puis l'image est écrite. Sa fenêtre de décision, si elle s'ouvre, ne propose pas « Calibration complète ».

« Annuler » n'écrit rien (`Écriture annulée : la disquette à écrire n'a pas été remise après la calibration.`), mais la référence reste enregistrée. Sans réponse, comme pour toute demande de remise de disquette, la mesure puis l'écriture se font sur la disquette insérée, quelle qu'elle soit, et le journal note `Calibration : remise de la disquette validée automatiquement après 120 s sans réponse.` Si le niveau ne peut pas être mesuré sur la nouvelle référence, le journal indique `Calibration rapide impossible : … Écriture avec la nouvelle calibration complète.`

Si vous ne cochez pas la case, la référence est mesurée sur la disquette à écrire elle-même : l'image y est écrite aussitôt avec la nouvelle courbe, sans mesure du niveau, puisque la courbe a été mesurée sur cette disquette.

Les raisons qui imposent une nouvelle référence sont listées dans les détails techniques. Une image hors du domaine de la référence, par sa géométrie ou sa densité, ne la refait pas : elle est écrite avec la courbe du lecteur, sans mesure du niveau, et le journal indique `Calibration rapide non applicable à cette image : … Écriture avec la courbe du lecteur, sans mesure du niveau.`

### Avec le bouton « Calibrer »

- **Référence utilisable** : la fenêtre d'avertissement de la calibration rapide s'ouvre, puis le niveau de la disquette insérée est mesuré. À la fin, la fenêtre « Courbe » s'ouvre avec la courbe décalée. Si le résultat est douteux, la fenêtre de décision s'ouvre d'abord et propose « Conserver le niveau », « Abandonner le niveau » et « Calibration complète » : la fenêtre « Courbe » ne suit que « Conserver le niveau ». Le profil reste dans les champs `--precomp` : écrivez ensuite la disquette avec « ÉCRIRE LA DISQUETTE », sans changer d'image.
- **Pas de référence utilisable** : une fenêtre « Calibration precomp » propose de la faire :

  ```
  Calibration rapide impossible : ….

  La calibration rapide reprend la forme d'une calibration complète de ce lecteur. Lancer maintenant une calibration complète en test fin ? Elle devient la référence de forme du lecteur.
  ```

  « OK » lance la calibration complète en test fin, après son avertissement habituel ; « Annuler » ne fait rien.
- **Image hors du domaine de la référence** : une fenêtre l'indique, « Calibration rapide non applicable à cette image : …. », et rien n'est mesuré.

### Pendant une restauration

La restauration impose le test fin à ses propres calibrations, mais elle retient le choix fait avant son lancement. Si « Test rapide : niveau par disquette » était choisi :

- **une calibration existe** : elle n'est jamais refaite, et le niveau de chaque tête est mesuré sur la disquette de destination, juste avant l'écriture. Le journal l'annonce par `Restauration : niveau mesuré sur la disquette de destination (test rapide), la calibration du lecteur n'est pas refaite.` La fenêtre d'avertissement de la calibration rapide s'ouvre, puis la mesure se fait comme ci-dessus ; la fenêtre de décision, si elle s'ouvre, propose seulement « Écrire l'image » et « Arrêter ». Si la restauration utilise la courbe commune (pas de courbes par tête à jour), ses deux têtes sont décalées séparément (« forme commune, niveau mesuré par tête ») ;
- **aucune calibration n'existe** : la restauration calibre chaque tête en test fin, comme d'habitude. Sur une disquette sacrifiée, le niveau est ensuite mesuré sur la disquette de destination, une fois remise et vérifiée ; sur la disquette de destination elle-même, l'image est écrite aussitôt ;
- **la calibration existante ne peut pas servir de référence** (mesurée sur un autre lecteur, par exemple) : le niveau n'est pas mesuré, et l'image est écrite avec la calibration existante. Le journal indique `Restauration : niveau non mesuré (…) : écriture avec la calibration existante.`

Le détail de l'étape « Calibrer le lecteur si nécessaire » et la ligne `Niveau` du rapport sont décrits dans [Restaurer une disquette](Restaurer-une-disquette).

### Ce que montre la fenêtre « Courbe »

Après une calibration rapide, la fenêtre « Courbe », ouverte par « Calibrer », par le bouton « Courbe » ou par la carte « Courbe de calibration » de l'Accueil, superpose à la courbe de référence le niveau de la dernière disquette mesurée avec elle.

![Fenêtre Courbe avec le niveau de la dernière disquette](images/courbe-niveau.png)

*La fenêtre « Courbe » après une calibration rapide : en tirets, la courbe décalée de la dernière disquette ; en losanges, ses mesures du niveau. Capture faite avec un gw simulé.*

- **Courbe décalée**, en tirets, de la couleur de la courbe : le profil appliqué à la dernière disquette.
- **Mesures du niveau**, en losanges, avec leur barre d'incertitude : le zéro mesuré à chaque cylindre de niveau et à chaque témoin. Une croix marque un écart isolé, écarté du niveau ; un carré, une mesure au plafond ou au plancher.
- **Troisième ligne de légende** : « courbe décalée (dernière disquette) », « mesure du niveau », puis « niveau de la dernière disquette : … ns ± …, forme … (…) », ou une indication par tête, « tête 0 : niveau … ns ± …, forme … (…) » ; avec une indication par tête, celle de la seconde tête occupe sa propre ligne, sous la troisième. La forme y est « conforme », « approximative », « NON CONFORME », « non vérifiée, plafond atteint », « non vérifiée, plancher atteint » ou « non vérifiée, trop peu de cylindres mesurés » ; entre parenthèses, la date de la mesure. Les nombres de la légende et du tableau utilisent la virgule décimale, par exemple « ± 1,4 ».
- **« FORME NON CONFORME »** en rouge à côté du titre, si la forme de la dernière disquette ne correspond pas à la référence.
- **Tableau** : avant les valeurs de la courbe, une section par courbe décalée, par exemple :

  ```
  Dernière calibration rapide (15/10/2026 10:12, lecteur A) : niveau … ns ± … ; écart de forme … ns ; forme conforme ; 2 passe(s) ; profil appliqué : 0=…
    c2   zéro    … ±   …  écart à la forme      …  encadrée
    c45  zéro    … ±   …  écart à la forme      …  témoin de marche
  Niveaux mesurés avec cette référence : médiane … ns, de … à … ns, … disquette(s).
  ```

  Une ligne par cylindre mesuré : son zéro, son incertitude, son écart à la forme, c'est-à-dire à la référence décalée du niveau, et sa nature (« encadrée », « extrapolée », « plafonnée », « isolée », « témoin de marche » ou « témoin du plafond »). La dernière ligne résume l'historique des niveaux mesurés avec cette référence ; elle n'apparaît que s'il en existe.

Seule la dernière calibration rapide faite avec la courbe affichée, même date de référence et même lecteur, est superposée. Après une nouvelle calibration complète, la courbe s'affiche sans niveau jusqu'à la prochaine calibration rapide.

### Historique des niveaux

Pour chaque référence, et pour chaque tête en écriture lente, l'application garde les 10 derniers niveaux mesurés, seulement ceux qui ont été vérifiés et dont la forme était conforme ou approximative. Cet historique sert à :

- **choisir le niveau de départ** : la médiane de la référence elle-même, c'est-à-dire 0 ns, et des 4 derniers niveaux ;
- **repérer une disquette fatiguée** : à partir de 3 niveaux dans l'historique, une disquette dont le niveau dépasse de plus de 25 ns la médiane des 5 derniers niveaux au plus est signalée : `Cette disquette demande … ns de plus que la médiane des … dernières disquettes mesurées avec cette référence : support probablement fatigué, l'écriture y sera moins sûre.` ;
- **repérer une référence atypique** : si les 5 dernières disquettes, celle-ci comprise, s'écartent toutes de plus de 25 ns de la référence, dans le même sens, le journal conseille de refaire la référence : `Les … dernières disquettes s'écartent toutes de la référence dans le même sens (de … à … ns) : la référence a peut-être été mesurée sur une disquette atypique. Une nouvelle calibration complète en test fin, sur une disquette sacrifiée en bon état, est conseillée.`

Une nouvelle calibration complète du lecteur abandonne l'historique de la référence qu'elle remplace : `Nouvelle référence de forme (…) : les niveaux mesurés avec la précédente sont abandonnés.` « Effacer les calibrations » l'efface aussi.

### Limites

- **Une hypothèse à confirmer.** La séparation entre forme et niveau n'a été observée que sur le matériel de l'auteur. Les seuils du contrôle de forme sont provisoires ; la ligne `Forme comparée à la calibration précédente …` des calibrations complètes permet de les vérifier sur votre lecteur.
- **La forme vient de la référence.** Un défaut de la référence, par exemple une calibration faite sur une disquette fatiguée ou atypique, se retrouve dans le profil de chaque disquette. Faites la référence en test fin, sur une disquette sacrifiée en bon état.
- **Un niveau uniforme.** Une disquette dont le besoin varie autrement que la référence d'un bord à l'autre n'est pas corrigée : elle est signalée (forme approximative ou non conforme), et une calibration complète de cette disquette est alors plus précise.
- **Un lecteur reconnu à sa lettre.** Une référence mesurée sous une autre lettre n'est pas utilisée. Depuis la Bibliothèque, une nouvelle calibration complète la remplace alors, car les courbes sont enregistrées par famille d'images et non par lecteur : en alternant deux lecteurs, chaque changement refait une calibration complète. Un autre lecteur branché sous la même lettre n'est repéré que par le contrôle de forme, en particulier par les témoins de marche.
- **La disquette à écrire est sollicitée.** Elle reçoit le motif de test au plus 3 fois sur 4 à 9 cylindres par tête avant l'image, ce qui reste bien moins qu'une calibration complète.

## Asymétrie et précompensation

L'onglet « Qualité & alignement » affiche pour chaque piste une colonne « Asym. », l'asymétrie : |R3 − 1,5| + |R4 − 2,0|. R3 et R4 sont les durées moyennes des intervalles de 3 et de 4 cellules, divisées par celle des intervalles de 2 cellules ; l'idéal est 1,5 et 2,0. La case est vert franc sous 0,02, vert-jaune sous 0,05, orange sous 0,10, rouge au-delà. Une asymétrie moyenne, une case orange par exemple, ne déclenche pourtant ni réécriture de la piste ni recalibration du lecteur. C'est voulu :

- **L'asymétrie n'a pas de signe.** Les deux écarts sont comptés en valeur absolue : elle ne dit pas s'il faudrait plus ou moins de précompensation.
- **Elle mêle plusieurs causes.** Elle fait la moyenne de tous les intervalles, sans tenir compte de leurs voisins. Elle dépend donc du contenu de la piste et du lecteur qui relit, pas seulement de la façon dont la piste a été écrite.
- **Une réécriture ne la corrigerait pas.** Réécrite avec le même réglage, la piste reproduit le même biais : c'est un effet systématique, pas un accident. La réécrire userait la disquette sans gain attendu. Le jitter, lui, reflète surtout la part aléatoire du signal, celle qu'une réécriture peut améliorer : c'est lui qui décide, avec les erreurs, les trous et la stabilité, de l'état SAIN, À SURVEILLER ou CRITIQUE, et donc des réécritures du [contrôle après écriture](Contrôle-après-écriture).
- **La calibration mesure déjà la bonne grandeur.** Elle ne s'appuie pas sur l'asymétrie, mais sur le décalage de pic : un écart signé, mesuré selon les voisins de chaque intervalle (voir « Le phénomène » dans les détails techniques). Elle l'annule cylindre par cylindre, avec une tolérance de 4 ns.

L'infobulle du tableau le rappelle : « Asymétrie : <0,02 / <0,05 / <0,10 (couleur et score seulement, sans effet sur l'état). »

Une piste SAINE avec une asymétrie moyenne est donc normale. Pour aller plus loin :

1. Vérifiez que la calibration a convergé : pas de « NON CONVERGÉE » dans la fenêtre « Courbe » (voir « Afficher la courbe de calibration »).
2. Refaites la calibration avec « Test fin : tous les cylindres », sur une disquette sacrifiée.
3. Essayez une autre disquette. Si l'asymétrie reste moyenne sur plusieurs disquettes, c'est la signature du lecteur, pas un défaut de l'écriture.

Le détail des colonnes est sur [Qualité et alignement](Qualité-et-alignement).

## En cas de problème

| Message ou symptôme | Cause | Que faire |
|---|---|---|
| « Choisissez d'abord l'image à écrire : elle fixe la famille (cellule) et le nombre de cylindres de la calibration. » | Aucune image dans le champ « Image : ». | Choisissez une image du type à écrire. |
| « Calibration impossible sur un flux (.scp) : … » | Un flux SCP ou RAW n'indique pas à quelle densité écrire. | Choisissez une image ADF, IPF, HFE ou IMG du même type. |
| « Calibration non prise en charge pour une image haute densité (…) » | La calibration ne traite que la double densité. | Ce comportement est normal. Une image haute densité s'écrit avec le profil courant. Voir [Formats et limites](Formats-et-limites). |
| « Calibration precomp : aucune mesure exploitable, profil inchangé. » | Les cylindres de test n'ont pas pu être relus. En calibration par tête, une ligne `[tête 1] Calibration : aucune mesure exploitable pour estimer la précompensation.` la précède souvent : la face 1 est illisible, par exemple sur une disquette simple face. | Utilisez une autre disquette, double face, et nettoyez les têtes du lecteur. Testez le lecteur avec l'onglet « Qualité & alignement ». |
| « [tête 1] Calibration : le décalage ne varie pas avec la précompensation écrite, cette face n'a pas été écrite (tête ou circuit d'écriture défaillant ?). » | La face relue n'a pas changé d'une passe à l'autre : elle n'a pas été écrite. | Essayez une autre disquette pour confirmer. Si le message persiste, la tête ou le circuit d'écriture du lecteur est en cause. |
| Une ligne de gw qui finit par `Disk is Write Protected`, puis « ERREUR : opération incomplète, … » et « Calibration precomp interrompue. » | La disquette est protégée en écriture. | Fermez la fenêtre de protection, puis relancez l'opération. |
| « Écriture annulée : la calibration n'a pas été lancée. » | Clic sur « Annuler », touche Échap ou croix dans la fenêtre d'avertissement ouverte depuis la Bibliothèque ou pendant une restauration. Une restauration échoue alors à l'étape « Calibrer le lecteur si nécessaire ». | Rien n'a été écrit. Relancez l'écriture ou la restauration, puis cliquez sur « Lancer la calibration ». |
| « Écriture annulée : la disquette à écrire n'a pas été remise après la calibration. » | Après une calibration sur une disquette sacrifiée, clic sur « Annuler » dans la fenêtre « Calibration terminée. … ». | L'image n'a pas été écrite, mais la calibration est enregistrée. Insérez la disquette à écrire et relancez l'écriture avec le même bouton de la Bibliothèque : elle démarre sans nouvelle calibration. |
| « Calibration : avertissement validé automatiquement après 120 s sans réponse. » | Personne n'a répondu à la fenêtre d'avertissement pendant 120 secondes, par exemple pendant votre absence : la calibration a démarré avec la disquette insérée. | Rien d'anormal si cette disquette pouvait recevoir le motif de test. Avant une écriture, c'était la disquette à écrire ou la disquette de destination : elle a reçu le motif de test, puis l'image, comme sans case cochée. Pour l'épargner la prochaine fois, restez devant l'écran au lancement de l'écriture pour cocher la case, ou calibrez au préalable avec « Calibrer » sur une disquette sacrifiée. |
| La fenêtre d'avertissement ne propose pas la case « J'ai inséré une disquette sacrifiée … » | La calibration a été lancée par « Calibrer » : aucune écriture ne la suit, la disquette insérée sert seulement au test. | Insérez une disquette sacrifiée avant de cliquer sur « Calibrer ». |
| Journal d'une restauration : « Remarque sur cette calibration : mesurée sur le lecteur A. Pour la refaire, lancez « Calibrer » dans l'onglet Écriture, « Écriture lente » cochée, avant la restauration. » ; étape « Calibrer le lecteur si nécessaire » en orange (!) | La restauration utilise la calibration existante sans la refaire, même avec une réserve : ici, elle a été mesurée sur un autre lecteur que celui de destination. Les autres réserves possibles sont « mesurée sur le contenu d'une image, avant le motif de test » et « non convergée ». | La restauration continue, et la copie est contrôlée puis comparée à l'original. Si le résultat vous convient, rien ne presse. Sinon, et avant la prochaine restauration, recalibrez avec « Calibrer », « Écriture lente » cochée et de préférence « Test fin : tous les cylindres », sur une disquette sacrifiée. |
| « Calibration non convergée aux cylindres … » dans le journal, « NON CONVERGÉE » sur la ligne de calibration ou dans la fenêtre « Courbe » | Le décalage reste hors tolérance sur certains cylindres. | Refaites un test fin, ou essayez une autre disquette. |
| Fenêtre « Calibration precomp » : « La calibration ne donne pas un bon résultat : », la courbe, et des boutons comme « Écrire l'image » et « Arrêter » | Le résultat de la calibration, complète ou rapide, est douteux : non convergée, plafond ou plancher atteint, courbe éloignée des mesures, ou, en calibration rapide, forme non conforme, niveau non vérifié, cylindres de niveau hors de 0 à 300 ns ou témoin du plafond non résolu. | Regardez la courbe et les raisons, puis décidez : la fenêtre n'a pas de compte à rebours. Voir « Résultat douteux : la fenêtre de décision ». |
| « Écriture annulée : résultat de calibration refusé. » | Clic sur « Arrêter » dans la fenêtre de décision, ou fermeture de cette fenêtre. Une restauration s'arrête alors avant toute écriture de l'image. | Rien n'a été écrit, et la calibration précédente, ou le profil de la référence en calibration rapide, est rétabli. Refaites la calibration en test fin, ou sur une autre disquette, avant de relancer l'écriture. |
| « Calibration : résultat accepté malgré les réserves. » | Vous avez choisi de continuer dans la fenêtre de décision. | Rien à faire : le contrôle après écriture jugera la copie. Une courbe complète non convergée ainsi conservée est réutilisée par les écritures suivantes, avec un rappel dans le journal (« Calibration … de la famille … non convergée (…) : écriture avec cette courbe. … »). |
| « Calibration rapide impossible : … Calibration complète en test fin d'abord : elle devient la référence de forme du lecteur. » | « Test rapide » est choisi, mais aucune calibration complète utilisable ne peut servir de référence (raisons dans « Calibration rapide » des détails techniques). | Suivez la fenêtre d'avertissement : de préférence, cochez la case et calibrez sur une disquette sacrifiée en bon état. Voir « Variante : référence faite sur une disquette sacrifiée ». |
| « Calibration rapide non applicable à cette image : … » | L'image n'a pas la géométrie ou la densité de la référence : plus de 4 cylindres d'écart, ou densité différente de plus de 5 %. | Depuis la Bibliothèque, l'image est écrite avec la courbe du lecteur, sans mesure du niveau. Pour mesurer un niveau sur ce type d'image, faites une référence avec une image du même type. |
| « Écriture annulée : la calibration rapide n'a pas été lancée. » | Clic sur « Annuler » dans la fenêtre d'avertissement de la calibration rapide. | Rien n'a été écrit. Relancez l'écriture quand la disquette à écrire est dans le lecteur. |
| « Calibration rapide : moins de 3 cylindres mesurables, niveau impossible à estimer. », puis « Écriture annulée : calibration rapide sans mesure exploitable. » | Les cylindres de mesure n'ont pas pu être relus sur cette disquette. | Seuls ces cylindres ont reçu le motif de test ; l'image n'est pas écrite. Nettoyez les têtes, ou essayez une autre disquette. |
| « Calibration rapide : une face ne réagit pas à la précompensation (voir le journal). » sur la ligne de calibration, puis « Écriture annulée : une face ne réagit pas à la précompensation. » | En écriture lente ou en restauration, à partir de la deuxième passe, le décalage relu sur une tête ne varie pas avec la précompensation écrite (journal : « [tête 1] Calibration : le décalage ne varie pas avec la précompensation écrite, cette face n'a pas été écrite (tête ou circuit d'écriture défaillant ?). »). | L'image n'est pas écrite ; une restauration s'arrête (« RESTAURATION ÉCHOUÉE : une face ne réagit pas à la précompensation »). Nettoyez les têtes, essayez une autre disquette, puis vérifiez le lecteur. |
| « Plafond de 300 ns atteint aux cylindres … avec le niveau de cette disquette (… ns par rapport à la référence) : support probablement fatigué, ces cylindres resteront sous-compensés. » | Cette disquette demande tant de précompensation que la référence décalée dépasse 300 ns à ces cylindres. | La fenêtre de décision s'ouvre. Pour une image importante, préférez une disquette en meilleur état. |
| « Calibration : remise de la disquette validée automatiquement après 120 s sans réponse. » | Après une calibration sur une disquette sacrifiée, personne n'a répondu à la fenêtre « Calibration terminée. … » pendant 120 secondes. | L'image a été écrite sur la disquette insérée à ce moment, peut-être la disquette sacrifiée. Vérifiez la disquette présente dans le lecteur. Au besoin, insérez la disquette à écrire et relancez l'écriture : elle démarre sans nouvelle calibration. |
| Journal d'une restauration : « Restauration : reprise automatique après 120 s sans réponse. » | Après une calibration sur une disquette sacrifiée, personne n'a cliqué sur « Continuer » pendant 120 secondes. | La disquette insérée a été vérifiée puis écrite, sauf s'il s'agissait de l'original. Si la disquette sacrifiée était encore dans le lecteur, c'est elle qui a reçu la copie : relancez la restauration avec la bonne disquette de destination. |
| « Plafond de 300 ns atteint aux cylindres … » dans le journal, « Limite de précompensation atteinte (0 ou 300 ns) : voir le journal. » sur la ligne de calibration | Ces cylindres restent sous-compensés alors que la courbe y est déjà à 300 ns, la valeur maximale. Ils ne sont pas comptés comme non convergés. La même fin de ligne accompagne le cas inverse, « Précompensation nulle encore excessive aux cylindres … » : la courbe y est déjà à 0 ns et reste trop forte. | Une nouvelle calibration sur la même disquette n'y changera rien. Au plafond, le message conclut : « Si une disquette en bon état sature aussi, c'est le lecteur ; sinon, c'est le support, probablement fatigué. » Calibrez sur une disquette sacrifiée en bon état, du même type que la disquette à écrire : voir « Lecteur ou support : comparer deux calibrations ». Au plancher, essayez une autre disquette : la même mesure désigne le lecteur, sinon le support. |
| « Plafond atteint alors que la calibration précédente du même lecteur ne l'atteignait pas : support de calibration probablement fatigué (sinon têtes à nettoyer, ou autre lecteur sous la même lettre). » | La calibration laisse des cylindres au plafond de 300 ns, alors que la courbe précédente du même lecteur, pour la même famille et la même courbe, n'atteignait 300 ns sur aucun cylindre commun. | Recalibrez sur une disquette sacrifiée en bon état. Si le plafond revient, nettoyez les têtes et vérifiez le lecteur choisi dans « Lecteur : ». Voir « Plafond nouveau ». |
| « Calibration faite sur une disquette sacrifiée qui atteint le plafond : si elle est fatiguée, la courbe surestime le besoin de la disquette à écrire. Préférez une disquette sacrifiée en bon état. » | Calibration avant une écriture ou une restauration, case de la disquette sacrifiée cochée, avec des cylindres au plafond de 300 ns. | L'écriture se poursuit avec cette courbe, et le contrôle après écriture juge la copie. Si la disquette sacrifiée était fatiguée, recalibrez ensuite avec « Calibrer », sur une disquette sacrifiée en bon état. |
| « Le besoin redescend à partir de c… » ou « Changement de sens du besoin entre c… et c… » | Le besoin ne croît pas partout avec le cylindre ; la courbe monotone par segments le suit. | Rien à faire si la calibration a convergé. Pour savoir si la forme vient du lecteur ou de la disquette, calibrez sur une autre disquette sacrifiée : voir l'exemple 4. |
| « Point(s) isolé(s) écarté(s) de la courbe : … » | Un cylindre s'écarte nettement de ses voisins, qui s'accordent entre eux : défaut ponctuel probable de la disquette de calibration. La courbe ne le suit pas, et il ne compte pas pour la convergence. | Rien à faire. Si plusieurs calibrations sur la même disquette en signalent, utilisez une autre disquette sacrifiée. |
| « Calibration : zone … non complétée (2 zones et 30 cylindres au plus) : test fin conseillé. » | En test standard, plus de deux zones demandaient des mesures complémentaires, ou elles dépassaient 30 cylindres. | Refaites la calibration avec « Test fin : tous les cylindres ». |
| « Calibrations d'une version précédente de Greaseweazle Studio (…) ignorées : … » | Premier lancement d'une nouvelle version : les anciennes calibrations ne sont pas réutilisées. | Rien à faire : prévoyez une disquette sacrifiée pour la prochaine écriture qui recalibrera. Voir « Calibrations d'une version précédente ». |

Pour les autres messages, voir [Dépannage](Dépannage).

## Détails techniques

### Le phénomène

À la lecture d'une disquette MFM, une transition magnétique est repoussée par sa voisine la plus proche. Un intervalle court encadré par deux longs est lu trop long. Un intervalle de trois cellules encadré par deux courts est lu trop court. C'est le décalage de pic. La précompensation, `--precomp` de `gw write`, décale à l'écriture les transitions concernées pour le compenser. Le besoin croît en général vers les cylindres intérieurs, où la densité linéaire des bits est la plus forte. Sur certains lecteurs, il redescend localement : la courbe le suit alors par segments, voir « Déroulement » ci-dessous.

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
   - **Rapide** : pas de calibration complète, seulement le niveau de la disquette insérée sur la dernière calibration complète ; mêmes refus que ci-dessus, voir « Calibration rapide » ci-dessous.
3. **Insérer une disquette sacrifiée**, vierge ou sans valeur, cliquer sur « Calibrer » et valider l'avertissement, voir ci-dessous. Les cylindres de test, deux faces, sont écrasés à chaque passe.

### Avertissement avant calibration

Toute calibration passe par la fenêtre d'avertissement « Calibration precomp » : bouton « Calibrer », calibration automatique des boutons de la Bibliothèque, calibration d'une restauration. Le nombre de passes annoncé (« 5 passes prévues ») est l'estimation de départ : trois passes de mesure et deux de vérification. L'avertissement indique aussi le maximum : « jusqu'à 8 si la courbe demande un encadrement ou des mesures complémentaires (30 cylindres au plus) » en test standard, « jusqu'à 6 si la courbe demande un encadrement » en test fin. Une passe d'encadrement peut en effet s'ajouter, et, en test standard seulement, deux passes de mesures complémentaires. La calibration réelle en compte quatre à huit en test standard, quatre à six en test fin.

- **Délai.** 120 secondes. À zéro, la fenêtre se valide comme un clic sur « Lancer la calibration », et le journal le note. Le premier changement de la case arrête le compte à rebours pour de bon : la décocher ensuite ne le relance pas.
- **Case de la disquette sacrifiée.** Présente seulement quand une écriture suit la calibration : Bibliothèque ou restauration. Si elle est cochée au moment de valider, le journal le note (`Calibration sur une disquette sacrifiée : la disquette à écrire sera redemandée avant l'écriture.`, ou « la disquette de destination » en restauration). À la fin d'une calibration réussie :
  - Bibliothèque : une fenêtre « Calibration precomp », boutons « Écrire l'image » et « Annuler », demande de remettre la disquette à écrire, avec le même délai de 120 secondes (« Sans réponse, l'écriture de l'image démarre automatiquement dans 120 s. »). « Écrire l'image » écrit l'image avec le profil obtenu, « Annuler » n'écrit rien. À zéro, l'image est écrite sur la disquette insérée, et le journal note `Calibration : remise de la disquette validée automatiquement après 120 s sans réponse.` ;
  - restauration : l'étape « Calibrer le lecteur si nécessaire » est marquée « faite sur une disquette sacrifiée (aucune calibration existante) », ou « faite, non convergée sur une tête : voir le journal ». Le journal note `Restauration : calibration terminée sur la disquette sacrifiée.`, puis la restauration revient à l'étape « Changer de disquette ». « Continuer » relance la vérification du cylindre 0 de la destination, puis l'écriture, sans recalibrer. Sans clic au bout de 120 secondes (« Sans réponse, reprise automatique dans 120 s. » sous les étapes), la restauration reprend seule de la même façon, et le journal note `Restauration : reprise automatique après 120 s sans réponse.`
- **Résultat douteux.** Après toute calibration, complète ou rapide, suivie ou non d'une écriture, un résultat douteux ouvre la fenêtre de décision (`Show-CalibReview`), avant la demande de remise de la disquette si la case était cochée. Elle n'a pas de délai. Avant une écriture, « Arrêter » n'écrit rien, rétablit la calibration précédente et arrête une restauration. Voir « Résultat douteux : la fenêtre de décision ».
- **Calibration rapide.** Son avertissement passe par la même fenêtre, avec le même délai de 120 secondes, mais sans case : le niveau se mesure sur la disquette à écrire. Après une référence faite sur une disquette sacrifiée, la demande de remise de la disquette propose « Mesurer le niveau et écrire » au lieu de « Écrire l'image », et la mesure du niveau démarre ensuite sans nouvel avertissement. Voir « Calibration rapide : niveau par disquette ».
- **Aucune vérification de la disquette sacrifiée.** L'application ne contrôle ni la disquette insérée pour le bouton « Calibrer », ni la disquette sacrifiée insérée après avoir coché la case. Seule la disquette de destination d'une restauration est comparée à l'original sur son cylindre 0 : avant la calibration, puis de nouveau après l'échange. Une calibration lancée sur l'original l'écraserait.
- **Échec de la calibration** (interruption, aucune mesure exploitable) : l'écriture est annulée, que la case soit cochée ou non. La disquette à écrire n'est pas redemandée.

### Déroulement

Chaque passe écrit le motif de test sur les cylindres de test avec `gw write --pre-erase --no-verify`, puis les relit en flux sur trois tours avec `gw read --revs=3`.

- **Passes de mesure.** Trois passes écrivent les cylindres de test avec une précompensation unique de 0, 100 puis 200 ns. L'analyse mesure le décalage de pic résiduel, signé. Positif, la précompensation est insuffisante. Négatif, elle est excessive. Nul, elle est idéale.
- **Valeur par cylindre.** Pour chaque cylindre testé, la valeur qui annule le décalage est interpolée entre les deux mesures de signes opposés qui l'encadrent, avec la pente locale. Elle est accompagnée de son incertitude. Faute d'encadrement, la valeur est extrapolée depuis les deux mesures les plus proches de zéro. On utilise la pente locale si elle est nettement négative, sinon la pente commune : la médiane des pentes nettement négatives, ou −2 à défaut. Si la mesure la plus proche de zéro y est déjà, c'est-à-dire si son décalage reste dans deux erreurs-types, le zéro est mesuré et non extrapolé : la valeur est comptée comme encadrée.
- **Passe d'encadrement.** Un cylindre encore sous-compensé à 200 ns, dont la valeur ne serait qu'extrapolée, est écrit à son estimation plus 80 ns, et au moins 40 ns au-dessus de 200 ns, sans dépasser 300 ns. Il est ensuite remesuré : sa valeur est alors interpolée elle aussi. Une valeur qui reste extrapolée reçoit une incertitude élargie de 25 % de la distance extrapolée. Une valeur hors de 0 à 300 ns est plafonnée.
- **Mesures complémentaires** (test standard seulement). Deux signes déclenchent des mesures sur des cylindres non testés :
  - une chute du besoin entre deux cylindres testés voisins, de plus de 15 ns et de plus de trois incertitudes combinées. Sont ajoutés les cylindres situés entre les deux, et ceux situés deux crans avant et après la zone ;
  - une estimation éloignée de plus de 15 ns, et de plus de trois incertitudes, d'une courbe provisoire ajustée sur les mesures. Sont ajoutés les cylindres situés à 1, 2 et 4 crans de part et d'autre.

  Deux passes suivent. La passe A écrit chaque cylindre ajouté à la valeur interpolée entre ses voisins testés ; la passe B l'écrit de l'autre côté du zéro que laisse prévoir la passe A, avec la pente commune, à 15 ns au moins de la valeur A. Les cylindres testés qui bordent une zone de chute sont remesurés à leur estimation, aux deux passes. Ces mesures permettent de distinguer une marche, une rampe ou un point isolé. Il y a 2 zones et 30 cylindres ajoutés au plus ; une zone qui n'a pas pu être couverte est signalée par `Calibration : zone … non complétée (2 zones et 30 cylindres au plus) : test fin conseillé.` Les estimations recalculées sont notées dans le journal, précédées de `Après mesures complémentaires : `.
- **Points isolés.** Sur des mesures denses, en test fin ou après des mesures complémentaires, un cylindre est écarté de la courbe s'il s'écarte de ses voisins, jusqu'à 3 cylindres de part et d'autre, de plus de 15 ns et de plus de quatre incertitudes, alors que les voisins des deux côtés s'accordent entre eux. C'est un défaut ponctuel probable de la disquette de calibration. Au plus 10 % des points, et 4, sont écartés ; jamais le premier ni le dernier cylindre mesuré. Un point isolé est marqué d'une croix dans la fenêtre « Courbe », signalé dans le journal (`Point(s) isolé(s) écarté(s) de la courbe : …`), annoté « (isolée) » sur la ligne `Résidu après vérification`, et exclu du critère de convergence.
- **Courbe.** Une courbe est ajustée sur ces valeurs, pondérées par leur incertitude. Trois formes croissantes vers l'intérieur sont essayées d'abord : linéaire en cylindre, en 1/rayon et en 1/rayon². Le rayon relatif va de 1 au cylindre 0 à 0,625 au dernier cylindre de l'image : sur une 3,5", la piste passe de 39,5 à 24,7 mm du centre. La forme dont l'écart pondéré est le plus faible est retenue. Si elle n'explique pas les mesures (écart réduit supérieur à 4, avec au moins quatre cylindres mesurés), une courbe **monotone par segments** est essayée : elle admet au plus deux changements de sens du besoin, soit une montée, une descente, puis une remontée. Un changement de sens n'est retenu qu'à trois conditions :
  - la chute est nette : au moins 15 ns, et au moins 3·√2 fois l'incertitude médiane des mesures ;
  - il améliore l'ajustement plus que sa pénalité, qui croît avec le nombre de cylindres mesurés ;
  - il repose sur des cylindres encadrés par la mesure : le sommet de la montée, et le creux ou le dernier cylindre mesuré.

  Sinon, la courbe reste croissante : les mesures lissées sont interpolées de façon monotone (« monotone interpolée »), par exemple pour un lecteur au comportement en coude. C'est aussi le cas si le module d'ajustement par segments n'a pas pu être compilé au démarrage. Une courbe par segments, ou monotone interpolée, est linéaire entre les cylindres mesurés. Dans tous les cas, la courbe est évaluée pour chaque cylindre de l'image : une valeur entière en nanosecondes par cylindre, de 0 à 300 ns. Le profil `--precomp` contient une entrée à chaque changement de valeur.
- **Vérification.** Une passe écrit le profil obtenu et mesure le résidu. Chaque mesure de vérification devient un point de plus pour son cylindre, et l'estimation est recalculée. La tolérance est de 4 ns, élargie à trois erreurs-types quand la mesure est plus bruitée. Aux cylindres hors tolérance, sauf aux points isolés, la courbe est corrigée localement : la correction est interpolée entre cylindres vérifiés, puis lissée dans le sens de chaque segment, sans jamais traverser un changement de sens. Une dernière passe vérifie alors le résultat : elle ne réécrit et ne relit que les cylindres dont la valeur a changé d'au moins 1 ns, ce qui limite les écritures sur la disquette. Il y a deux passes de vérification au plus.
- **Réajustement d'une courbe par segments** (depuis la version 12.3). Près d'un changement de sens, les mesures des premières passes, où les cylindres de test sont écrits à une valeur unique, loin de leur zéro, et celles de la vérification, où le profil complet est écrit comme le sera l'image, peuvent différer bien au-delà de leur incertitude. Corriger la courbe à partir de l'estimation combinée, dans des segments figés, fondait alors le sommet et ses voisins en un palier : sur un lecteur long track dont le besoin chute entre c45 et c46, la calibration ne convergeait jamais, avec le même palier quelle que soit la disquette. Désormais, quand la courbe comporte au moins un changement de sens et que des cylindres sont hors tolérance, la vérification calcule pour chaque cylindre relu son zéro local : la précompensation écrite moins le résidu divisé par la pente, borné entre 0 et 300 ns. Avec au moins quatre zéros, points isolés exclus, la courbe par segments est réajustée sur ces seuls zéros, et ses changements de sens peuvent se déplacer. Les cylindres dans la tolérance gardent la valeur écrite, ceux qui sont hors tolérance prennent leur zéro mesuré, puis la correction est répartie dans les nouveaux segments. Le journal l'indique par `Vérification : … cylindre(s) hors tolérance, courbe réajustée sur les zéros mesurés par la vérification (…) : …`, avec entre parenthèses « changement de sens déplacé de … à … » ou « changements de sens … », puis le nouveau profil. La seconde vérification ne porte que sur les cylindres dont la valeur a changé. Si le réajustement ne retrouve aucun changement de sens, la correction locale décrite au point précédent s'applique. Avec les mesures réelles transmises à l'auteur, deux cylindres restent hors tolérance de 5 à 7 ns : la fenêtre de décision les montre.
- **Bilan.** Le journal signale :
  - les cylindres non convergés : leur résidu reste hors tolérance après la dernière vérification, ou celle-ci n'a pas pu les relire ;
  - les cylindres au plafond : encore sous-compensés alors que la courbe y vaut déjà 300 ns. Le besoin dépasse la précompensation maximale ; ils ne sont pas comptés comme non convergés, et un message distinct indique qu'une nouvelle calibration n'y changera rien, puis que la saturation d'une disquette en bon état désigne le lecteur, sinon le support, probablement fatigué. Les cylindres au plancher, encore sur-compensés alors que la courbe y vaut déjà 0 ns, sont traités de même (« Précompensation nulle encore excessive aux cylindres … ») ;
  - les changements de sens retenus par la courbe ;
  - les écarts entre la courbe et la mesure supérieurs à la fois à 15 ns et à trois incertitudes, points isolés exclus : un besoin que la courbe ne suit pas ;
  - l'écart avec la calibration précédente du même lecteur, si elle est encore enregistrée : même famille, même courbe (commune, ou même tête) et même lettre de lecteur. C'est la différence des deux courbes, cylindre par cylindre, sur leurs cylindres communs : moyenne, minimum et maximum. Si la nouvelle courbe a des cylindres au plafond alors que la précédente n'atteignait 300 ns sur aucun de ces cylindres, un message désigne le support de calibration, probablement fatigué ;
  - les valeurs extrapolées ou plafonnées ;
  - après une calibration sur une disquette sacrifiée (case cochée avant une écriture ou une restauration) qui laisse des cylindres au plafond, le conseil de préférer une disquette sacrifiée en bon état ;
  - la comparaison de forme avec la calibration précédente du même lecteur (voir « Forme comparée à la calibration précédente ») ;
  - si la courbe remplace la référence d'une calibration rapide, l'abandon des niveaux mesurés avec l'ancienne.

  Des cylindres non convergés, au plafond, au plancher ou éloignés de la courbe de plus de 15 ns et de trois incertitudes ouvrent ensuite la fenêtre de décision, avant toute écriture (voir « Résultat douteux : la fenêtre de décision »). La courbe est enregistrée avant cette fenêtre, sauf pendant une restauration (voir ci-dessous), et rétablie à la précédente si vous l'abandonnez.

  Une calibration non convergée est signalée dans le journal ; par « NON CONVERGÉE » sur la ligne de calibration et dans le texte gris à droite de « ÉCRIRE LA DISQUETTE », tant qu'une autre opération ne remplace pas ces textes ; et par « NON CONVERGÉE » en rouge dans le titre de la fenêtre « Courbe ». Il faut alors refaire un test fin sur la zone, ou essayer une autre disquette. Si tous les cylindres ont convergé mais que certains sont au plafond ou au plancher, ces deux textes se terminent à la place par « Limite de précompensation atteinte (0 ou 300 ns) : voir le journal. »

La calibration compte quatre à huit passes : trois de mesure, éventuellement une d'encadrement et, en test standard, deux de mesures complémentaires, puis une ou deux de vérification. Les écritures et les relectures reprennent les options de lecteur de l'onglet « Écriture » : flippy, densel et fake index. Une barre de progression globale affiche la passe en cours, la phase (écriture ou relecture) et le temps restant estimé, recalculé avec les durées des passes déjà effectuées.

Le profil obtenu remplace celui de la famille de l'image, standard 2 µs ou long track 1,89 µs. Il est enregistré dans la configuration (voir [Configuration et fichiers](Configuration-et-fichiers)), et le profil Auto l'applique ensuite à toute image de la même famille. Pendant une restauration, la configuration n'est écrite qu'à la fin de celle-ci, une fois les réglages de l'onglet « Écriture » rétablis : la courbe y est enregistrée à ce moment, même si le journal l'annonce dès la fin de la calibration. Le bouton « Arrêter » interrompt la calibration sans modifier le profil.

### Calibration par tête

Si la case « Écriture lente » est cochée, la calibration enregistre à la place une courbe par tête et laisse le profil commun inchangé. Cette case est conservée d'une session à l'autre. Les trois passes de mesure restent communes, mais le décalage est analysé face par face. La vérification écrit la tête 0 puis la tête 1, chacune avec son profil.

Une tête dont le décalage ne varie pas avec la précompensation écrite interrompt la calibration sans rien enregistrer : cette face n'a pas été écrite. Les détails sont sur [Écriture lente](Écriture-lente).

### Calibration automatique

Les boutons « Écriture rapide » et « Écriture lente » de la Bibliothèque calibrent avant d'écrire si la calibration requise manque :

- une courbe commune pour « Écriture rapide » ;
- deux courbes par tête pour « Écriture lente ».

Ils recalibrent aussi une calibration mesurée sur le contenu d'une image, avant l'arrivée du motif de test. En écriture lente, ils refont de même des courbes par tête antérieures à une calibration commune.

Le test utilisé est celui choisi dans la liste « Calibration précomp : » de l'onglet « Écriture ». Pour une calibration existante, ces boutons ne vérifient pas le lecteur qui a servi à la mesurer. Une calibration existante non convergée est réutilisée sans nouvelle confirmation, mais le journal le signale : `Calibration … de la famille … non convergée (…) : écriture avec cette courbe. Pour la refaire, bouton « Calibrer » de l'onglet Écriture, de préférence en test fin.` (« commune » ou « par tête », famille, date de la calibration). Une calibration qu'ils viennent de faire, en revanche, ouvre la fenêtre de décision avant l'écriture si son résultat est douteux (voir « Résultat douteux : la fenêtre de décision »). Une calibration d'une version précédente de Greaseweazle Studio a déjà été abandonnée au démarrage : elle compte comme absente.

Avec « Test rapide : niveau par disquette », ces boutons ne refont pas la calibration complète : ils mesurent le niveau de la disquette à écrire sur la dernière calibration complète du lecteur, et ne font une calibration complète en test fin que si aucune ne peut servir de référence. Voir « Calibration rapide » ci-dessous.

Refuser la calibration (« Annuler » dans l'avertissement), l'interrompre, n'obtenir aucune mesure exploitable, choisir « Arrêter » dans la fenêtre de décision ou, après une calibration sur une disquette sacrifiée, cliquer sur « Annuler » au lieu de remettre la disquette à écrire annule l'écriture. Sans réponse, en revanche, l'avertissement et la demande de remise de la disquette se valident seuls au bout de 120 secondes, et la séquence continue ; la fenêtre de décision, elle, attend toujours votre réponse. Les cas où ces boutons écrivent sans calibrer sont détaillés sur [Écriture lente](Écriture-lente) et [Formats et limites](Formats-et-limites).

La restauration, en mode secteur et double densité, ne refait jamais une calibration existante. Elle retient celle qu'appliquerait l'écriture lente : les deux courbes par tête si elles sont à jour, sinon la courbe commune, appliquée aux deux têtes. Des courbes par tête antérieures à la calibration commune sont donc écartées au profit de celle-ci, sans recalibration. Le journal l'annonce : `Restauration : calibration existante utilisée (par tête), le lecteur n'est pas recalibré.`, ou « (commune aux deux têtes) ». L'étape « Calibrer le lecteur si nécessaire » est alors cochée (✓) avec « calibration existante (par tête), pas de recalibration », ou « calibration existante (commune aux deux têtes), pas de recalibration ».

Les réserves sur la ou les courbes retenues sont signalées, sans recalibration :

- « mesurée sur le contenu d'une image, avant le motif de test » ;
- « mesurée sur le lecteur A », quand ce lecteur n'est pas celui de destination ;
- « non convergée ».

Le journal ajoute alors, par exemple, `Remarque sur cette calibration : mesurée sur le lecteur A. Pour la refaire, lancez « Calibrer » dans l'onglet Écriture, « Écriture lente » cochée, avant la restauration.` L'étape passe en orange (!) avec le détail « calibration existante (par tête), pas de recalibration ; mesurée sur le lecteur A », repris dans le rapport de restauration.

La restauration ne calibre que si la famille de l'image n'a aucune calibration, ni commune ni par tête. Elle impose alors une calibration par tête en test fin, annoncée par `Restauration : calibration par tête en test fin (aucune calibration existante).` L'étape devient « faite (aucune calibration existante) », ou « faite sur une disquette sacrifiée (aucune calibration existante) » ; si une tête n'a pas convergé, elle passe en orange (!) avec « faite, non convergée sur une tête : voir le journal ». Refuser l'avertissement arrête la restauration avant toute écriture de l'image. Si « Test rapide : niveau par disquette » était choisi avant son lancement, la restauration mesure en plus le niveau de chaque tête sur la disquette de destination, sans jamais refaire la calibration du lecteur : voir « Pendant une restauration » dans « Calibration rapide : niveau par disquette ».

### Calibration rapide

**Référence.** La référence est la courbe que l'écriture utiliserait : la courbe commune pour « Écriture rapide » ou pour « Calibrer » avec « Écriture lente » décochée ; les deux courbes par tête, si elles sont à jour, pour « Écriture lente » ou pour « Calibrer » avec « Écriture lente » cochée. Une restauration accepte en plus la courbe commune, décalée séparément pour chaque tête. La calibration rapide est impossible, et une calibration complète en test fin est faite d'abord depuis la Bibliothèque, ou proposée par « Calibrer », dans ces cas :

- « aucune calibration commune pour la famille … » ou « aucune calibration par tête à jour pour la famille … » ;
- « référence mesurée sur le contenu d'une image, avant le motif de test » ;
- « référence mesurée sur le lecteur …, et non … » : la lettre du lecteur diffère ;
- « référence antérieure à la calibration rapide (pente ou densité non enregistrée) » : la courbe ne porte pas `slope` ou `bits` ;
- « trop peu de cylindres de mesure fiables dans la référence (…, 4 au moins) ».

L'image est hors du domaine de la référence, et écrite sans mesure du niveau avec la courbe du lecteur, si son nombre de cylindres diffère de plus de 4 de celui de la référence (« image de … cylindres, référence de … »), ou si la densité de son motif de test, en cellules par piste, diffère de plus de 5 % de celle de la référence (« densité de l'image différente de celle de la référence de … % (5 % au plus) »). Entre 2 et 5 %, la mesure a lieu, avec la note `Densité de l'image différente de celle de la référence de … %.` Une référence non convergée ou en test standard est acceptée, avec une note qui conseille une nouvelle référence en test fin. Pendant une restauration, aucune de ces raisons ne déclenche de calibration : l'image est écrite avec la calibration existante, et la raison est notée.

**Cylindres de niveau.** Ils sont choisis parmi les cylindres mesurés de la référence, sans écrire quoi que ce soit, selon ces règles :

- valeur encadrée par la mesure, ni extrapolée, ni plafonnée, ni isolée, et sans anneau rouge (écart à la courbe de plus de 15 ns et de trois incertitudes) ;
- résidu de vérification connu et dans la tolérance de 4 ns ;
- valeur de la référence comprise entre 20 et 260 ns, ce qui laisse 40 ns de marge sous le plafond ;
- pas de pente raide : 15 ns d'écart au plus avec la valeur de la référence au cylindre précédent et au cylindre suivant ;
- à plus d'un cylindre de chaque changement de sens et du cylindre qui le suit ;
- pas les cylindres 0 et 1, ni la zone terminale où la référence vaut 300 ns.

Si moins de 4 cylindres remplissent ces règles, elles sont élargies : cylindres 0 et 1 admis, valeurs de 5 à 290 ns, résidu de 12 ns au plus. Parmi les candidats, 6 sont retenus de façon déterministe : le premier et le dernier, pour le bras de levier, le dernier candidat avant chaque changement de sens et le premier après, puis, tour à tour, le candidat le plus éloigné de ceux déjà retenus. En écriture lente, les mêmes cylindres servent aux deux têtes si au moins 4 sont candidats sur les deux ; sinon chaque tête a les siens.

**Témoins.** Ils sont écrits et relus avec les cylindres de niveau, mais n'entrent pas dans le calcul du niveau :

- **témoins de marche** : le sommet du premier changement de sens et le cylindre mesuré suivant, s'il est à 3 cylindres au plus et que la référence y chute d'au moins 30 ns, deux valeurs encadrées et sans anneau rouge. Ils vérifient que la marche est toujours au même endroit ;
- **témoin du plafond** : le dernier cylindre de l'image, si la référence vaut 300 ns sur une zone terminale. Écrit d'abord à la référence décalée, puis à son zéro estimé, il mesure le besoin réel dans cette zone. Si le niveau est vérifié à la première ou à la deuxième passe alors que ce témoin n'est pas encore résolu, une passe de plus écrit et relit ce seul cylindre, à son zéro estimé ; le niveau n'en change pas.

**Passes.** Le niveau de départ vaut 0 ns, ou la médiane de 0 et des 4 derniers niveaux de l'historique. Chaque passe écrit, sur chaque cylindre de mesure, la valeur de la référence plus le niveau en cours, bornée entre 0 et 300 ns, avec une seule commande `gw write` en écriture rapide et une par tête en écriture lente, puis relit ces cylindres sur trois tours. Pour chaque cylindre de niveau, le zéro est calculé à partir de toutes ses mesures, comme dans une calibration complète : interpolé entre deux mesures de signes opposés, sinon extrapolé. La pente commune sert au zéro d'un cylindre qui n'a qu'une mesure, ou dont la pente propre n'est pas inférieure à -0,2 (sinon le cylindre garde sa pente propre, comme dans une calibration complète) ; elle sert aussi à la tolérance. C'est celle de la référence, en valeur absolue bornée entre 0,3 et 3 ns de décalage par ns de précompensation. À partir de la deuxième passe, elle est remplacée par la pente médiane mesurée sur la disquette, si celle-ci est inférieure à -0,2, avec les mêmes bornes. Après une seule passe, une mesure dont le décalage reste dans deux erreurs-types est comptée comme encadrée. L'écart du zéro à la référence donne un niveau par cylindre.

**Niveau estimé.** C'est la moyenne pondérée de ces écarts, chacun pesé par 1/(σ² + 3²), σ étant son incertitude en ns : le plancher de 3 ns limite le poids des mesures les plus précises. Son incertitude est élargie quand les écarts sont plus dispersés que leurs incertitudes ne l'expliquent. Un seul écart qui s'éloigne de la médiane pondérée de plus de max(15 ns ; 4 incertitudes), sur 5 cylindres ou plus, est écarté du niveau comme un défaut ponctuel de la disquette (`Écart isolé à c… (…) : défaut ponctuel probable de cette disquette, écarté du niveau.`) ; deux écarts ou plus sont comptés comme une dispersion. L'**écart de forme** est la dispersion des écarts au-delà du bruit de mesure : la racine de leur variance moins la moyenne des variances de mesure.

**Vérification et arrêt.** Après chaque passe, le décalage résiduel moyen relu sur les cylindres de niveau, à la valeur écrite, est comparé à la tolérance : 4 ns multipliés par min(1 ; pente / 2), soit 4 ns pour une pente de 2 ou plus et, pour une pente plus faible, l'équivalent de 2 ns de précompensation ; elle est élargie à deux erreurs-types du décalage moyen quand les mesures sont plus dispersées. La mesure s'arrête :

- **niveau vérifié** : le décalage moyen est dans la tolérance ; le niveau écrit à cette passe est retenu (avec, si besoin, une dernière passe sur le seul témoin du plafond, voir « Témoins ») ;
- **niveau stable** : à partir de la deuxième passe, si le niveau estimé, arrondi, est celui qui vient d'être écrit alors que le décalage résiduel moyen reste hors tolérance, ce niveau est retenu, mais non vérifié (`Niveau stable mais non vérifié à la passe … (décalage résiduel moyen … ns, tolérance …) : niveau … ns retenu.`) ; la fenêtre de décision s'ouvre ;
- **3 passes** : le niveau estimé est retenu, non vérifié (`Niveau non vérifié après 3 passes (…) : niveau estimé … ns retenu.`) ;
- **forme très différente dès la première passe** : depuis la Bibliothèque, avant une écriture, sauf juste après une référence faite sur une disquette sacrifiée, si le contrôle de forme échoue déjà avec des seuils doublés, la mesure s'arrête : le niveau estimé est retenu, non vérifié, et la fenêtre de décision propose une calibration complète, sans passes inutiles ;
- **échec** : moins de 3 cylindres mesurables ; ou, en écriture lente ou pendant une restauration, à partir de la deuxième passe, une tête dont le décalage ne varie pas avec la précompensation écrite (`Calibration : le décalage ne varie pas avec la précompensation écrite, cette face n'a pas été écrite (tête ou circuit d'écriture défaillant ?).`). Ce dernier cas n'est conclu que si la pente mesurée sur la disquette reste supérieure à max(-0,2 ; -0,5 × p), p étant la pente de la référence en valeur absolue, alors que l'écart médian des précompensations écrites sur un même cylindre, multiplié par p, devait faire varier le décalage d'au moins 4 ns. L'écriture est annulée (`Écriture annulée : calibration rapide sans mesure exploitable.` ou `Écriture annulée : une face ne réagit pas à la précompensation.`), et une restauration s'arrête ;
- **plafond, plancher ou trop peu de cylindres** : moins de 3 cylindres de niveau ont un zéro entre 0 et 300 ns, les autres étant au plafond ou au plancher. Le niveau estimé sur les cylindres restants est retenu, non vérifié (le niveau en cours s'il n'en reste aucun), avec la réserve « besoin au-delà de 300 ns sur la plupart des cylindres mesurés (support fatigué ?) » si plus de la moitié des cylindres de niveau mesurés sont au plafond, « précompensation nulle encore excessive sur la plupart des cylindres mesurés » si plus de la moitié sont au plancher, sinon « niveau estimé sur … cylindre(s) de niveau seulement (… au plafond ou au plancher) ». Sauf forme non conforme, la forme devient « non vérifiée, plafond atteint », « non vérifiée, plancher atteint » ou « non vérifiée, trop peu de cylindres mesurés » dans la fenêtre « Courbe », et la ligne de calibration se termine par « forme non vérifiée (limite de 0 ou 300 ns atteinte). » ou « forme non vérifiée (trop peu de cylindres mesurés). ».

Sinon, la passe suivante écrit le niveau estimé, arrondi à la nanoseconde : `Niveau hors tolérance (…) : passe suivante à … ns.` Après la première passe, le niveau change d'au moins max(4 ; 4 / p) ns, arrondi à la nanoseconde supérieure, p étant la pente de la référence en valeur absolue : le décalage attendu varie ainsi d'au moins 4 ns, pour que chaque cylindre ait deux mesures assez éloignées pour une pente.

**Contrôle de la forme.** À la fin de la mesure, la forme de la disquette est comparée à la référence. Chaque test ajoute une raison à « Forme non conforme à la référence : … » :

| Raison | Test |
|---|---|
| « écarts dispersés (… cylindres hors de la forme) » | Au moins deux cylindres s'écartent de la médiane pondérée de plus de max(15 ns ; 4 incertitudes). |
| « écart de forme … ns » | L'écart de forme dépasse 8 ns. |
| « le niveau varie avec le cylindre (… ns de c… à c…) » | Avec au moins 4 cylindres couvrant la moitié de la disquette ou plus, la droite pondérée des écarts en fonction du cylindre varie de plus de max(15 ns ; 3 erreurs-types) d'un bout à l'autre. |
| « la marche de c… n'a pas la même hauteur (… ns d'écart de part et d'autre) » | La référence a un changement de sens, avec au moins deux cylindres de niveau de chaque côté : le niveau moyen d'un côté diffère de celui de l'autre de plus de max(15 ns ; 3 erreurs-types). |
| « marche déplacée ou absente entre c… et c… (autre lecteur sous la même lettre ?) » | Un témoin de marche s'écarte du niveau de plus de max(15 ns ; 4 incertitudes). |

Sans raison, la forme est « conforme » si l'écart de forme est de 4 ns au plus, « approximative » au-delà : la courbe décalée est appliquée, et le journal note qu'une calibration complète de cette disquette serait plus précise. Pour l'arrêt anticipé de la première passe, les seuils de 8 ns (écart de forme) et de 15 ns (inclinaison, marche, témoins de marche) sont doublés ; celui des écarts dispersés ne l'est pas. Ces seuils sont provisoires : ils pourront être ajustés d'après des mesures sur d'autres lecteurs réels.

**Courbe appliquée.** Chaque valeur de la référence reçoit le niveau, bornée entre 0 et 300 ns. Une valeur de la référence déjà à 300 ns y reste, comme une valeur à 0 ns. Les cylindres où la référence décalée dépasserait 300 ns, ou descendrait sous 0 ns, sont signalés : `Plafond de 300 ns atteint aux cylindres … avec le niveau de cette disquette (… ns par rapport à la référence) : support probablement fatigué, ces cylindres resteront sous-compensés.`, ou `Précompensation nulle encore excessive aux cylindres … avec le niveau de cette disquette : ces cylindres resteront sur-compensés.` Si un témoin du plafond a mesuré un zéro sous 300 ns, la zone plafonnée de la référence est interpolée jusqu'à ce zéro (`Zone plafonnée de la référence (c… à c…) : besoin mesuré au témoin c… : … ns ; zone interpolée jusqu'à cette valeur.`) ; sinon, elle reste à 300 ns (`Zone plafonnée de la référence (c… à c…) : le besoin dépasse encore 300 ns au témoin c…, la zone reste à 300 ns.`). Si le témoin n'a pas donné de zéro confirmé, la zone reste aussi à 300 ns, et la réserve « témoin du plafond c… non résolu : zone de c… à c… laissée à 300 ns » ouvre la fenêtre de décision.

**Résultat.** Le résultat de chaque mesure, par courbe et par tête, est enregistré dans la configuration, avec ses mesures, son verdict (`verdict`), sa forme (`shape` : `ok`, `approx` ou `mismatch`, gardée à part car le verdict vaut `sat`, `low` ou `few` quand le niveau touche le plafond, le plancher ou repose sur trop peu de cylindres) et l'historique de la référence : voir [Configuration et fichiers](Configuration-et-fichiers). Pendant une restauration, il n'est écrit dans le fichier de configuration qu'à la fin de celle-ci. Il n'est repris au démarrage qu'avec la courbe de référence qui l'a produit, même date et même lecteur, et seulement s'il a été produit par la même version de Greaseweazle Studio, le même algorithme de calibration et le même algorithme de niveau (`lvl1`). Une forme non conforme, un niveau non vérifié, un plafond ou un plancher, des cylindres de niveau dont le besoin sort de 0 à 300 ns loin du niveau retenu, ou un témoin du plafond non résolu ouvrent la fenêtre de décision (voir « Résultat douteux : la fenêtre de décision »). Pendant la mesure, puis à sa fin, le journal, y compris la ligne « … : décalage résiduel moyen … » de chaque passe, la légende de la fenêtre « Courbe » et son tableau écrivent les nombres décimaux avec la virgule.

### Motif de test

La calibration n'écrit pas les pistes de l'image. Chaque passe écrit un motif généré, à la densité de l'image : un HFE de données pseudo-aléatoires codées MFM, produit à partir d'une graine fixe, donc reproductible. Le nombre de cellules par piste dépend de l'image :

- **ADF** : 101 344 cellules, soit 1 973,5 ns par cellule, comme gw l'écrit avec l'horloge AmigaDOS ;
- **IPF ou HFE** : le nombre de bits par piste, lu dans sa table des pistes (400 × débit pour un HFE v3), retenu s'il est compris entre 50 000 et 260 000 ;
- **autres formats à secteurs** : 2 µs par cellule, soit 100 000 cellules. Un IPF ou un HFE long track dont le nombre de bits par piste sort de la plage ci-dessus reçoit 1,89 µs par cellule.

gw cale chaque piste sur un tour du lecteur : c'est ce nombre de cellules qui fixe la densité écrite. Toutes les pistes du motif ont la même richesse de motifs, de l'ordre de 3 000 occurrences de chaque contexte mesuré par piste.

La mesure compare des intervalles selon leurs voisins. Une piste de l'image peut être pauvre, faite surtout d'intervalles courts, comme des secteurs vides. La mesure ne s'appuie alors plus que sur quelques dizaines d'en-têtes et de marques de synchronisation. Le résultat est plus bruité, et biaisé de quelques nanosecondes, jusqu'à une quinzaine selon deux simulations indépendantes. Le motif rend la calibration indépendante de l'image choisie : seules comptent sa densité, sa famille et son nombre de cylindres. Le fichier `precomp-pattern.hfe` est créé dans `%TEMP%\GreaseweazleGUI\`, et la relecture dans `precomp-calib.scp`.

L'analyse cale la cellule sur le motif : durée du tour divisée par son nombre de cellules connu. La médiane des intervalles, utilisée pour une image quelconque, dérive quand le décalage résiduel est grand. Une piste n'est retenue que si les quatre contextes comparés comptent chacun au moins 30 occurrences. L'incertitude de la mesure vient de la dispersion mesurée dans ces contextes.

### Fenêtre « Courbe »

Le bouton « Courbe » de l'onglet « Écriture » affiche la courbe de la famille de l'image courante. Il est grisé tant qu'aucune courbe n'existe pour cette famille, ainsi que pour un flux. Quand « Écriture lente » est cochée et que les courbes par tête sont à jour, il affiche les deux courbes. Sinon, il affiche la courbe commune. La carte « Courbe de calibration » de l'onglet « Accueil » affiche la courbe de la famille calibrée le plus récemment, par tête si les courbes par tête sont à jour, sinon commune.

La fenêtre s'ouvre aussi en fin de calibration lancée par « Calibrer ». Après une calibration automatique depuis la Bibliothèque, l'écriture enchaîne, après l'échange de disquette si la calibration a été faite sur une disquette sacrifiée, et la courbe reste accessible par ce bouton ou par la carte de l'Accueil. La fenêtre présente :

- les mesures par cylindre, avec leur incertitude et leur origine :
  - point plein pour une valeur encadrée ;
  - rond creux pour une valeur extrapolée ;
  - carré pour une valeur plafonnée ;
  - croix pour un point isolé, écarté de la courbe ;
  - anneau rouge pour un écart à la courbe supérieur à la fois à 15 ns et à trois incertitudes, jamais sur un point isolé ;
- la courbe retenue, une valeur par cylindre ;
- un trait vertical en pointillés à chaque changement de sens d'une courbe monotone par segments ;
- une zone hachurée au-dessus de la plus forte précompensation mesurée, où les valeurs ne sont qu'extrapolées ;
- « NON CONVERGÉE » en rouge dans le titre si le résidu reste hors tolérance après la dernière vérification, ou si un cylindre mesuré n'a pas pu y être relu ;
- le profil `--precomp` correspondant ;
- le tableau des valeurs par cylindre, copiable, avec pour chaque mesure son origine, l'écart à la courbe et le résidu de vérification ;
- après une calibration rapide faite avec cette courbe, même date et même lecteur : la courbe décalée de la dernière disquette en tirets, ses mesures du niveau en losanges avec leur incertitude (croix pour un écart isolé, carré pour une mesure au plafond ou au plancher), « FORME NON CONFORME » en rouge dans le titre si sa forme ne correspond pas, et, en tête du tableau, la section « Dernière calibration rapide (…) » avec une ligne par cylindre mesuré et l'historique des niveaux (voir « Ce que montre la fenêtre « Courbe » » dans « Calibration rapide : niveau par disquette »).

La légende, au-dessus du graphique, reprend ces symboles : « mesure encadrée », « extrapolée », « plafonnée », « isolée », « changement de sens », « écart > 15 ns et > 3 incertitudes » et « au-delà des mesures ». « isolée » et « changement de sens » n'y figurent que si la courbe affichée en comporte. Une troisième ligne s'ajoute quand un niveau est superposé : « courbe décalée (dernière disquette) », « mesure du niveau », puis le niveau, son incertitude, le verdict de forme et la date de chaque courbe décalée ; avec une indication par tête, celle de la seconde tête occupe sa propre ligne.

La même représentation sert à la fenêtre de décision, qui affiche la courbe que la calibration vient de produire.

Le nom de la forme retenue apparaît dans le titre pour une courbe commune, dans la légende et le tableau pour des courbes par tête : « linéaire », « 1/rayon », « 1/rayon² », « monotone interpolée » ou « monotone par segments », suivi de « + corrections locales » si la vérification a corrigé la courbe.

### Effacer les calibrations

Le bouton « Effacer les calibrations », à droite de « Calibrer », supprime après confirmation toutes les courbes, communes et par tête, des familles standard et long track, ainsi que les niveaux mesurés par la calibration rapide et leur historique. Les profils de famille reprennent leurs valeurs d'origine, et le mode Auto les applique aussitôt. L'opération est irréversible.

Le bouton est refusé pendant toute opération en cours : commande gw, calibration, contrôle ou restauration (« Opération en cours : attendre la fin de la calibration ou de l'écriture. »). S'il n'y a rien à effacer, il l'indique (« Aucune calibration enregistrée : les profils sont déjà ceux d'origine. »). Une écriture rapide ou lente, ou une restauration, recalibre ensuite automatiquement le lecteur.

### Limites

- **Anomalie d'un seul cylindre.** En test standard, une anomalie située sur un cylindre non testé passe inaperçue. Sur un cylindre testé, une chute nette du besoin ou un écart à la courbe provisoire déclenche des mesures complémentaires sur les cylindres voisins, dans la limite de 2 zones et 30 cylindres ; au-delà, la zone est seulement signalée. Seul le test fin mesure chaque cylindre. Sur des mesures denses, un cylindre qui s'écarte seul de voisins concordants est traité comme un point isolé : la courbe ne le suit pas. Une baisse du besoin n'est suivie que si elle remplit les conditions d'un changement de sens ; sinon, la courbe reste croissante et la lisse sur ses voisins.
- **Changements de sens.** La courbe en admet deux au plus : une montée, une descente, puis une remontée. Un besoin plus irrégulier est lissé, et les écarts restants sont signalés dans le journal et par des anneaux rouges.
- **Plafond.** La courbe ne dépasse pas 300 ns. Un besoin plus élevé reste sous-compensé, quelle que soit la calibration. Une disquette de calibration fatiguée peut y conduire : voir « Lecteur ou support : comparer deux calibrations ». À l'inverse, elle ne descend pas sous 0 ns : une précompensation nulle encore excessive est signalée par « Précompensation nulle encore excessive aux cylindres … », et une nouvelle calibration n'y change rien non plus.
- **Format.** La mesure est calibrée pour le MFM double densité.
- **Lisibilité.** Une disquette illisible sur les cylindres de test ne donne aucune mesure exploitable. Le profil reste alors inchangé.
- **Lecteur.** Les calibrations ne sont pas liées à un lecteur physique : seule la lettre ou le numéro de lecteur choisi dans le bandeau est enregistré avec la courbe. La restauration compare cette lettre à celle du lecteur de destination pour signaler une courbe mesurée ailleurs. Un lecteur remplacé sous la même lettre passe inaperçu : effacez alors les calibrations. La comparaison avec la calibration précédente du « même lecteur » repose, elle aussi, sur cette seule lettre.
- **Version.** Une calibration ne vaut que pour la version de Greaseweazle Studio et l'algorithme qui l'ont produite : voir « Calibrations d'une version précédente ».
- **Calibration rapide.** Elle suppose que la forme de la courbe tient au lecteur, ce qui n'a été observé que sur le matériel de l'auteur ; ses autres limites sont décrites dans « Calibration rapide : niveau par disquette ».
- **Fenêtre de décision.** Elle signale un résultat douteux, mais ne juge pas à votre place : sur un lecteur long track réel, deux cylindres peuvent rester hors tolérance de 5 à 7 ns après le réajustement de la vérification. La décision d'écrire reste la vôtre, courbe à l'appui.
