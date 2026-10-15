# Précompensation et calibration

## En bref

Sur une disquette, les données sont de minuscules changements d'aimantation, alignés le long de chaque piste. Ces changements s'appellent des transitions. Comme des aimants posés trop près les uns des autres, deux transitions voisines se repoussent légèrement : à la relecture, elles ne sont plus exactement à leur place. Ce phénomène s'appelle le décalage de pic.

La **précompensation** corrige ce défaut au moment de l'écriture. Elle décale très légèrement certaines transitions, à la manière d'un archer qui vise un peu contre le vent, pour qu'elles retombent au bon endroit. Le « vent » souffle plus fort vers le centre de la disquette, où les pistes sont plus courtes et les bits plus serrés. Il faut donc davantage de précompensation sur les derniers cylindres, c'est-à-dire les pistes les plus proches du centre (voir le [Glossaire](Glossaire)). C'est la règle générale : sur certains lecteurs, le besoin redescend par endroits, et la calibration en tient compte (voir l'exemple 4 ci-dessous).

La bonne valeur dépend de votre lecteur. La **calibration** la mesure : l'application écrit un motif de test sur une disquette, le relit, mesure le décalage et en déduit une valeur pour chaque cylindre. Comme elle réécrit ce motif plusieurs fois sur les mêmes pistes, utilisez de préférence une **disquette sacrifiée**, c'est-à-dire une disquette sans valeur pour vous (voir « Quelle disquette utiliser » ci-dessous).

## Faut-il intervenir ?

En général, non.

- **Bibliothèque.** Les boutons « Écriture rapide » et « Écriture lente » vérifient qu'une calibration existe pour ce type d'image. S'il n'y en a pas, ils la lancent automatiquement, après un avertissement (voir « L'avertissement avant chaque calibration » ci-dessous). Par défaut, la disquette à écrire reçoit d'abord le motif de test, puis l'image : aucune disquette supplémentaire n'est nécessaire. Pour l'épargner, vous pouvez faire la calibration sur une disquette sacrifiée : l'application vous demande ensuite de remettre la disquette à écrire.
- **Restauration.** Pour une copie secteur en double densité, l'onglet « Restauration » utilise la calibration existante du lecteur et ne la refait jamais : les courbes par tête si elles sont à jour, sinon la courbe commune aux deux têtes. Il ne lance une calibration par tête, en test fin, que si aucune calibration n'existe pour ce type d'image. Une réserve sur la calibration utilisée, par exemple une mesure faite sur un autre lecteur que celui de destination, est seulement signalée : dans le journal et sur l'étape « Calibrer le lecteur si nécessaire ». Voir [Restaurer une disquette](Restaurer-une-disquette).
- **Ensuite.** Une calibration est enregistrée. Le profil « Auto (selon image) » de l'onglet « Écriture » la réutilise à chaque écriture d'une image du même type.
- **Après une mise à jour de Greaseweazle Studio.** Les calibrations faites par une version précédente ne sont pas réutilisées. La première écriture depuis la Bibliothèque, ou la première restauration, qui a besoin d'une calibration la refait : prévoyez une disquette sacrifiée. Voir « Calibrations d'une version précédente » ci-dessous.

Le bouton « ÉCRIRE LA DISQUETTE » de l'onglet « Écriture » ne lance jamais de calibration de lui-même. Il écrit avec le profil affiché dans les champs de précompensation, comme « Précompensation (--precomp) : ». Sans calibration, ce profil contient les valeurs d'origine, mesurées par l'auteur sur un autre lecteur (celui d'un Amiga 600) : elles ne tiennent pas compte du vôtre.

Une intervention n'est nécessaire que dans les cas ci-dessous.

## Quand recalibrer

| Situation | Que faire |
|---|---|
| Installation d'un nouveau lecteur, ou remplacement de l'ancien. | Cliquez sur « Effacer les calibrations » dans l'onglet « Écriture ». La prochaine « Écriture rapide » ou « Écriture lente », ou la prochaine restauration, recalibrera automatiquement le lecteur. L'application ne peut pas reconnaître un lecteur : aucun lecteur de disquette ne fournit d'identifiant lisible. Sans cet effacement, la restauration utiliserait la calibration de l'ancien lecteur, sans rien signaler s'il portait la même lettre. |
| Utilisation alternée de deux lecteurs, par exemple A et B. | Les calibrations sont enregistrées une seule fois par type d'image, pas par lecteur : la dernière mesurée s'applique à tous. Ni les boutons de la Bibliothèque ni la restauration ne recalibrent dans ce cas. La restauration le signale seulement, par une remarque « mesurée sur le lecteur A » (voir « En cas de problème »). Avant d'écrire ou de restaurer avec l'autre lecteur, recalibrez-le avec « Calibrer » (voir le pas à pas ci-dessous), « Écriture lente » cochée si vous allez restaurer. |
| Le journal affiche « Calibration non convergée aux cylindres … », ou la ligne de calibration et la fenêtre « Courbe » affichent « NON CONVERGÉE ». | Refaites une calibration avec « Test fin : tous les cylindres », ou essayez une autre disquette. Si une écriture suivait la calibration, l'application vous a d'abord demandé s'il fallait écrire quand même (voir « Après une calibration non convergée » ci-dessous). |
| Le journal affiche « Plafond de 300 ns atteint aux cylindres … ». | Ne recalibrez pas sur la même disquette : le besoin dépasse la précompensation maximale, et une nouvelle calibration n'y changera rien. Le message se termine par « Si une disquette en bon état sature aussi, c'est le lecteur ; sinon, c'est le support, probablement fatigué. » Calibrez donc plutôt sur une disquette sacrifiée en bon état, du même type que la disquette à écrire : voir « Lecteur ou support : comparer deux calibrations » ci-dessous. Pour le cas inverse, « Précompensation nulle encore excessive aux cylindres … : la courbe reste à 0 ns et une nouvelle calibration n'y changera rien. La même mesure sur une autre disquette désigne le lecteur, sinon le support. », essayez de même une autre disquette. |
| Le journal affiche « Plafond atteint alors que la calibration précédente du même lecteur ne l'atteignait pas : … ». | La disquette de calibration est probablement fatiguée. Recalibrez sur une disquette sacrifiée en bon état : voir « Lecteur ou support : comparer deux calibrations » ci-dessous. |
| Le [contrôle après écriture](Contrôle-après-écriture) trouve souvent des pistes faibles sur les derniers cylindres. | C'est sur ces cylindres que la précompensation compte le plus. Une calibration en test fin peut améliorer le résultat. |
| L'onglet « Qualité & alignement » montre une asymétrie moyenne (colonne « Asym. ») sur des pistes saines. | Aucune recalibration n'est nécessaire : voir « Asymétrie et précompensation » ci-dessous. |
| Vous venez d'installer une nouvelle version de Greaseweazle Studio. | Rien à faire : la prochaine « Écriture rapide », « Écriture lente » ou restauration recalibre le lecteur. Vous pouvez aussi le recalibrer tout de suite avec « Calibrer », sur une disquette sacrifiée. Voir « Calibrations d'une version précédente » ci-dessous. |

## Afficher la courbe de calibration

La courbe obtenue par la dernière calibration s'affiche de deux façons.

- **Depuis l'onglet « Accueil » : carte « Courbe de calibration »** (« Afficher la courbe de précompensation mesurée par la dernière calibration. »). Elle ouvre, quelle que soit l'image choisie, la courbe de la famille calibrée en dernier, standard ou long track : les deux courbes par tête si elles sont à jour, sinon la courbe commune. Si aucune calibration n'existe, une fenêtre « Courbe de calibration » l'indique :

  ```
  Aucune calibration enregistrée.

  La courbe apparaît après une première calibration : bouton « Calibrer » de l'onglet Écriture, ou première écriture depuis la Bibliothèque.
  ```

- **Depuis l'onglet « Écriture » : bouton « Courbe »**, dans le cadre « Image à écrire », à droite de la liste « Profil précomp. : ». Il affiche la courbe de la famille de l'image choisie dans « Image : ». Il est grisé tant qu'aucune courbe n'existe pour cette famille, et pour un flux (SCP, RAW…). Avec « Écriture lente » cochée, il affiche les deux courbes par tête si elles sont à jour ; sinon, la courbe commune.

La fenêtre « Courbe » s'ouvre aussi d'elle-même à la fin d'une calibration lancée par « Calibrer ». Après une calibration automatique, depuis la Bibliothèque ou pendant une restauration, l'écriture enchaîne et la fenêtre ne s'ouvre pas : utilisez alors l'un des deux accès ci-dessus. Pour lire la fenêtre, voir l'exemple 3 ci-dessous.

## Calibrations d'une version précédente

Une courbe ou un profil calibré n'est utilisé que s'il a été produit par la même version de Greaseweazle Studio et par le même algorithme de calibration. La façon de mesurer et d'ajuster la courbe peut changer d'une version à l'autre : la version 12.1, par exemple, introduit la courbe monotone par segments (voir l'exemple 4 ci-dessous). Une calibration plus ancienne n'est donc jamais réutilisée.

Au premier lancement d'une nouvelle version, si la configuration contient des calibrations d'une version précédente :

- les anciennes courbes, communes et par tête, sont abandonnées ;
- les profils standard et long track reprennent leurs valeurs d'origine, `0=70:40=100:65=140` et `0=85:20=110:40=120:65=140` ;
- les champs de précompensation de l'onglet « Écriture » reprennent le profil d'origine, sauf si le profil « Manuel » est choisi : vos valeurs manuelles sont alors conservées ;
- la configuration est copiée une seule fois, avant que le prochain enregistrement n'efface les anciennes courbes. La copie est placée à côté du fichier `GreaseweazleGUI.json` et porte la version d'origine dans son nom : `GreaseweazleGUI.json.calib-v12.1.bak` pour une configuration de la version 12.1, par exemple. Une configuration qui n'indique pas sa version, comme celle de la version 12.0, donne `GreaseweazleGUI.json.calib-ancienne.bak`. L'application ne relit jamais cette copie ;
- le journal l'indique, par exemple après une mise à jour depuis la version 12.0 :

  ```
  Configuration sauvegardée avant l'abandon des anciennes calibrations : …\GreaseweazleGUI.json.calib-ancienne.bak
  Calibrations d'une version précédente de Greaseweazle Studio (antérieure à 12.1) ignorées : courbes et profils calibrés remis aux valeurs d'origine. Le lecteur sera recalibré à la prochaine écriture qui en a besoin.
  ```

  Pour une configuration qui indique sa version, la parenthèse donne cette version, par exemple « (v12.1) ».

Si la configuration porte déjà la version et l'algorithme de l'application, mais qu'une courbe a été produite par un autre algorithme, cette courbe seule est écartée, sans copie de la configuration ni message ; les champs de précompensation reviennent alors aussi au profil d'origine, sauf profil « Manuel ».

**En pratique.** Après une mise à jour, la première « Écriture rapide » ou « Écriture lente » de la Bibliothèque, ou la première restauration en mode secteur, refait la calibration avant d'écrire, après l'avertissement habituel. Prévoyez une disquette sacrifiée, et cochez la case de l'avertissement pour épargner votre disquette (voir « Pas à pas : épargner la disquette à écrire (Bibliothèque) » ci-dessous). Vous pouvez aussi calibrer tout de suite avec « Calibrer ». Le bouton « ÉCRIRE LA DISQUETTE » de l'onglet « Écriture » ne calibre jamais : tant qu'aucune nouvelle calibration n'existe, il écrit avec les profils d'origine.

Dans le fichier de configuration, la section `write` porte `calibVersion` et `calibAlgo`, la version et l'algorithme qui ont produit les calibrations enregistrées (`seg1` en version 12.1). Chaque courbe de `precompCurves` porte aussi `version`, `algo` et `breaks`, les cylindres de ses changements de sens. Voir [Configuration et fichiers](Configuration-et-fichiers).

## Quelle disquette utiliser

Une calibration écrit le motif de test quatre à huit fois sur les mêmes pistes, sur les deux faces. Ces écritures répétées sollicitent la couche magnétique de la disquette et peuvent la fatiguer. Utilisez donc de préférence une **disquette sacrifiée** : une disquette vierge ou sans valeur pour vous, dont tout le contenu sera perdu. N'utilisez jamais l'original que vous voulez copier : l'application ne contrôle pas la disquette sacrifiée, et la calibration écraserait l'original.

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

Avant toute calibration, qu'elle soit lancée par le bouton « Calibrer », par les boutons « Écriture rapide » et « Écriture lente » de la Bibliothèque ou par une restauration, la fenêtre « Calibration precomp » s'ouvre avec un son d'avertissement. Rien n'est écrit tant qu'elle est ouverte.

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

Si la calibration n'a pas convergé, une autre fenêtre précède celle de l'étape 4 : voir « Après une calibration non convergée » ci-dessous.

### Pendant une restauration

La case porte sur la disquette de destination. Si vous la cochez et insérez une disquette sacrifiée, la restauration revient, une fois la calibration terminée, à l'étape « Changer de disquette ». Le journal note `Restauration : calibration terminée sur la disquette sacrifiée.` et l'onglet affiche :

```
Calibration terminée. Retirez la disquette sacrifiée du lecteur A et insérez la disquette de DESTINATION : tout son contenu sera remplacé. Elle sera de nouveau vérifiée avant l'écriture. Puis cliquez sur « Continuer ».
```

Après « Continuer », l'application relit le cylindre 0 de la disquette insérée et refuse d'écrire s'il s'agit de l'original. Elle écrit ensuite l'image sans recalibrer. Le détail est dans [Restaurer une disquette](Restaurer-une-disquette).

Cette attente a, elle aussi, un compte à rebours de 120 secondes, affiché sous les étapes : « Sans réponse, reprise automatique dans 120 s. ». Sans réponse, la restauration reprend seule, comme après un clic sur « Continuer ». Le journal note `Restauration : reprise automatique après 120 s sans réponse.` et l'étape « Changer de disquette » passe en orange (!) avec « reprise automatique après 120 s sans réponse : changement de disquette non confirmé ». La disquette insérée est ensuite vérifiée comme d'habitude : l'original reste refusé, mais une autre disquette reçoit l'image, y compris la disquette sacrifiée si elle est encore dans le lecteur.

### Après une calibration non convergée

Quand une écriture suit la calibration, depuis la Bibliothèque ou pendant une restauration, et que la calibration n'a pas convergé, l'écriture ne démarre pas d'elle-même. Une fenêtre « Calibration precomp » s'ouvre, avec un son d'avertissement :

```
La calibration n'a pas convergé aux cylindres … : la courbe ne suit pas la mesure à ces cylindres, l'écriture risque d'y être moins bonne.

Écrire quand même l'image avec cette courbe ?
Annuler : l'image n'est pas écrite (la courbe reste enregistrée, visible avec « Courbe »).
```

Les cylindres sont listés avec leur résidu, ou la mention « non relu ». En dessous, la ligne orange « Sans réponse, l'écriture démarre automatiquement avec cette courbe dans 120 s. » décompte les secondes, au-dessus des boutons « Écrire l'image » et « Annuler ».

- **« Écrire l'image »** : l'image est écrite avec cette courbe.
- **Sans réponse pendant 120 secondes** : même effet, et le journal note `Calibration non convergée : écriture validée automatiquement après 120 s sans réponse.`
- **« Annuler »**, la touche Échap ou la croix : rien n'est écrit, et le journal indique `Écriture annulée : calibration non convergée.` La courbe reste enregistrée. Pendant une restauration, celle-ci s'arrête avant toute écriture de l'image.

Si la calibration a été faite sur une disquette sacrifiée, cette fenêtre vient d'abord ; la demande de remettre votre disquette ne s'affiche qu'ensuite. Avant d'écrire de nouveau, affichez la courbe (voir « Afficher la courbe de calibration ») et refaites de préférence une calibration en test fin, ou sur une autre disquette sacrifiée. Un cylindre limité par le plafond de 300 ns, ou par le plancher de 0 ns, ne compte pas comme non convergé : il ne déclenche pas cette fenêtre (voir « Détails techniques »).

Une courbe non convergée reste enregistrée, quelle que soit la réponse. Une écriture rapide ou lente suivante de la Bibliothèque la réutilise sans nouvelle confirmation ; le journal le rappelle alors : `Calibration … de la famille … non convergée (…) : écriture avec cette courbe. Pour la refaire, bouton « Calibrer » de l'onglet Écriture, de préférence en test fin.`, avec « commune » ou « par tête », la famille de l'image et la date de la calibration.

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
8. À la fin, le texte devient `Calibration terminée en …` et la fenêtre « Courbe » s'ouvre. Vérifiez-la à l'aide des trois critères de l'exemple 3 ci-dessous.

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

Si le journal contient aussi `Calibration non convergée aux cylindres …`, `Écart à la courbe de plus de 15 ns …`, `Valeurs peu fiables : …`, `Point(s) isolé(s) écarté(s) de la courbe : …`, `Changement de sens du besoin …`, `Le besoin redescend à partir de …`, `Plafond de 300 ns atteint …`, `Précompensation nulle encore excessive …`, `Plafond atteint alors que la calibration précédente …` ou `Calibration faite sur une disquette sacrifiée qui atteint le plafond …`, consultez les exemples suivants et « En cas de problème ». Une ligne `Écart avec la calibration précédente du lecteur …` compare la nouvelle courbe à celle de la calibration précédente : voir « Lecteur ou support : comparer deux calibrations ».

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

Des calibrations répétées avec un même lecteur réel, sur plusieurs disquettes, montrent deux choses :

- **La forme de la courbe est propre au lecteur.** D'une disquette à l'autre, elle reste la même, par exemple une marche nette entre deux cylindres, présente sur les deux têtes. Seul son niveau varie un peu.
- **Le niveau dépend du support.** Une disquette fatiguée demande davantage de précompensation et peut atteindre le plafond de 300 ns. Un plafond atteint sur une disquette, mais pas sur une autre en bon état avec le même lecteur, indique donc un support dégradé.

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

### Plafond nouveau

Si la nouvelle calibration laisse des cylindres au plafond, encore sous-compensés à 300 ns, alors que la courbe précédente du même lecteur n'atteignait 300 ns sur aucun cylindre commun, le journal ajoute, après la ligne d'écart :

```
Plafond atteint alors que la calibration précédente du même lecteur ne l'atteignait pas : support de calibration probablement fatigué (sinon têtes à nettoyer, ou autre lecteur sous la même lettre).
```

Recalibrez sur une disquette sacrifiée en bon état. Si le plafond disparaît, la disquette qui l'atteignait était fatiguée. S'il revient sur une disquette en bon état, le lecteur est en cause : nettoyez ses têtes, et vérifiez que la lettre choisie dans « Lecteur : » désigne bien le lecteur calibré la fois précédente.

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
| Fenêtre « Calibration precomp » : « La calibration n'a pas convergé aux cylindres … », boutons « Écrire l'image » et « Annuler » | Une calibration lancée avant une écriture, depuis la Bibliothèque ou pendant une restauration, n'a pas convergé. | « Écrire l'image » écrit avec cette courbe, « Annuler » n'écrit rien. Sans réponse pendant 120 secondes, l'écriture démarre. Voir « Après une calibration non convergée ». |
| « Écriture annulée : calibration non convergée. » | Clic sur « Annuler » dans la fenêtre ci-dessus. Une restauration s'arrête alors avant toute écriture de l'image. | Rien n'a été écrit, mais la courbe est enregistrée : relancer l'écriture l'utilise sans recalibrer ni redemander confirmation, avec un rappel dans le journal (« Calibration … de la famille … non convergée (…) : écriture avec cette courbe. … »). Pour obtenir une meilleure courbe, recalibrez d'abord avec « Calibrer » et « Test fin : tous les cylindres », sur une disquette sacrifiée. |
| « Calibration non convergée : écriture validée automatiquement après 120 s sans réponse. » | Personne n'a répondu à la fenêtre ci-dessus pendant 120 secondes. | L'image a été écrite avec la courbe non convergée. Consultez le résultat du contrôle après écriture, puis recalibrez si besoin. |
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
3. **Insérer une disquette sacrifiée**, vierge ou sans valeur, cliquer sur « Calibrer » et valider l'avertissement, voir ci-dessous. Les cylindres de test, deux faces, sont écrasés à chaque passe.

### Avertissement avant calibration

Toute calibration passe par la fenêtre d'avertissement « Calibration precomp » : bouton « Calibrer », calibration automatique des boutons de la Bibliothèque, calibration d'une restauration. Le nombre de passes annoncé (« 5 passes prévues ») est l'estimation de départ : trois passes de mesure et deux de vérification. L'avertissement indique aussi le maximum : « jusqu'à 8 si la courbe demande un encadrement ou des mesures complémentaires (30 cylindres au plus) » en test standard, « jusqu'à 6 si la courbe demande un encadrement » en test fin. Une passe d'encadrement peut en effet s'ajouter, et, en test standard seulement, deux passes de mesures complémentaires. La calibration réelle en compte quatre à huit en test standard, quatre à six en test fin.

- **Délai.** 120 secondes. À zéro, la fenêtre se valide comme un clic sur « Lancer la calibration », et le journal le note. Le premier changement de la case arrête le compte à rebours pour de bon : la décocher ensuite ne le relance pas.
- **Case de la disquette sacrifiée.** Présente seulement quand une écriture suit la calibration : Bibliothèque ou restauration. Si elle est cochée au moment de valider, le journal le note (`Calibration sur une disquette sacrifiée : la disquette à écrire sera redemandée avant l'écriture.`, ou « la disquette de destination » en restauration). À la fin d'une calibration réussie :
  - Bibliothèque : une fenêtre « Calibration precomp », boutons « Écrire l'image » et « Annuler », demande de remettre la disquette à écrire, avec le même délai de 120 secondes (« Sans réponse, l'écriture de l'image démarre automatiquement dans 120 s. »). « Écrire l'image » écrit l'image avec le profil obtenu, « Annuler » n'écrit rien. À zéro, l'image est écrite sur la disquette insérée, et le journal note `Calibration : remise de la disquette validée automatiquement après 120 s sans réponse.` ;
  - restauration : l'étape « Calibrer le lecteur si nécessaire » est marquée « faite sur une disquette sacrifiée (aucune calibration existante) », ou « faite, non convergée sur une tête : voir le journal ». Le journal note `Restauration : calibration terminée sur la disquette sacrifiée.`, puis la restauration revient à l'étape « Changer de disquette ». « Continuer » relance la vérification du cylindre 0 de la destination, puis l'écriture, sans recalibrer. Sans clic au bout de 120 secondes (« Sans réponse, reprise automatique dans 120 s. » sous les étapes), la restauration reprend seule de la même façon, et le journal note `Restauration : reprise automatique après 120 s sans réponse.`
- **Calibration non convergée avant une écriture.** Bibliothèque ou restauration : avant l'écriture, et avant la demande de remise de la disquette si la case était cochée, une fenêtre « Calibration precomp » demande s'il faut écrire l'image avec cette courbe. Elle a le même délai de 120 secondes ; à zéro, l'écriture démarre et le journal le note. « Annuler » n'écrit rien et arrête une restauration ; la courbe reste enregistrée. Voir « Après une calibration non convergée ».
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
- **Bilan.** Le journal signale :
  - les cylindres non convergés : leur résidu reste hors tolérance après la dernière vérification, ou celle-ci n'a pas pu les relire ;
  - les cylindres au plafond : encore sous-compensés alors que la courbe y vaut déjà 300 ns. Le besoin dépasse la précompensation maximale ; ils ne sont pas comptés comme non convergés, et un message distinct indique qu'une nouvelle calibration n'y changera rien, puis que la saturation d'une disquette en bon état désigne le lecteur, sinon le support, probablement fatigué. Les cylindres au plancher, encore sur-compensés alors que la courbe y vaut déjà 0 ns, sont traités de même (« Précompensation nulle encore excessive aux cylindres … ») ;
  - les changements de sens retenus par la courbe ;
  - les écarts entre la courbe et la mesure supérieurs à la fois à 15 ns et à trois incertitudes, points isolés exclus : un besoin que la courbe ne suit pas ;
  - l'écart avec la calibration précédente du même lecteur, si elle est encore enregistrée : même famille, même courbe (commune, ou même tête) et même lettre de lecteur. C'est la différence des deux courbes, cylindre par cylindre, sur leurs cylindres communs : moyenne, minimum et maximum. Si la nouvelle courbe a des cylindres au plafond alors que la précédente n'atteignait 300 ns sur aucun de ces cylindres, un message désigne le support de calibration, probablement fatigué ;
  - les valeurs extrapolées ou plafonnées ;
  - après une calibration sur une disquette sacrifiée (case cochée avant une écriture ou une restauration) qui laisse des cylindres au plafond, le conseil de préférer une disquette sacrifiée en bon état.

  Une calibration non convergée est signalée dans le journal ; par « NON CONVERGÉE » sur la ligne de calibration et dans le texte gris à droite de « ÉCRIRE LA DISQUETTE », tant qu'une autre opération ne remplace pas ces textes ; et par « NON CONVERGÉE » en rouge dans le titre de la fenêtre « Courbe ». Il faut alors refaire un test fin sur la zone, ou essayer une autre disquette. Si tous les cylindres ont convergé mais que certains sont au plafond ou au plancher, ces deux textes se terminent à la place par « Limite de précompensation atteinte (0 ou 300 ns) : voir le journal. »

La calibration compte quatre à huit passes : trois de mesure, éventuellement une d'encadrement et, en test standard, deux de mesures complémentaires, puis une ou deux de vérification. Les écritures et les relectures reprennent les options de lecteur de l'onglet « Écriture » : flippy, densel et fake index. Une barre de progression globale affiche la passe en cours, la phase (écriture ou relecture) et le temps restant estimé, recalculé avec les durées des passes déjà effectuées.

Le profil obtenu remplace celui de la famille de l'image, standard 2 µs ou long track 1,89 µs. Il est enregistré dans la configuration (voir [Configuration et fichiers](Configuration-et-fichiers)), et le profil Auto l'applique ensuite à toute image de la même famille. Le bouton « Arrêter » interrompt la calibration sans modifier le profil.

### Calibration par tête

Si la case « Écriture lente » est cochée, la calibration enregistre à la place une courbe par tête et laisse le profil commun inchangé. Cette case est conservée d'une session à l'autre. Les trois passes de mesure restent communes, mais le décalage est analysé face par face. La vérification écrit la tête 0 puis la tête 1, chacune avec son profil.

Une tête dont le décalage ne varie pas avec la précompensation écrite interrompt la calibration sans rien enregistrer : cette face n'a pas été écrite. Les détails sont sur [Écriture lente](Écriture-lente).

### Calibration automatique

Les boutons « Écriture rapide » et « Écriture lente » de la Bibliothèque calibrent avant d'écrire si la calibration requise manque :

- une courbe commune pour « Écriture rapide » ;
- deux courbes par tête pour « Écriture lente ».

Ils recalibrent aussi une calibration mesurée sur le contenu d'une image, avant l'arrivée du motif de test. En écriture lente, ils refont de même des courbes par tête antérieures à une calibration commune.

Le test utilisé est celui choisi dans la liste « Calibration précomp : » de l'onglet « Écriture ». Pour une calibration existante, ces boutons ne vérifient pas le lecteur qui a servi à la mesurer. Une calibration existante non convergée est réutilisée sans nouvelle confirmation, mais le journal le signale : `Calibration … de la famille … non convergée (…) : écriture avec cette courbe. Pour la refaire, bouton « Calibrer » de l'onglet Écriture, de préférence en test fin.` (« commune » ou « par tête », famille, date de la calibration). Une calibration qu'ils viennent de faire, en revanche, demande confirmation avant l'écriture si elle n'a pas convergé (voir « Après une calibration non convergée »). Une calibration d'une version précédente de Greaseweazle Studio a déjà été abandonnée au démarrage : elle compte comme absente.

Refuser la calibration (« Annuler » dans l'avertissement), l'interrompre, n'obtenir aucune mesure exploitable, refuser l'écriture après une calibration non convergée ou, après une calibration sur une disquette sacrifiée, cliquer sur « Annuler » au lieu de remettre la disquette à écrire annule l'écriture. Sans réponse, en revanche, chacune de ces fenêtres se valide seule au bout de 120 secondes, et la séquence continue. Les cas où ces boutons écrivent sans calibrer sont détaillés sur [Écriture lente](Écriture-lente) et [Formats et limites](Formats-et-limites).

La restauration, en mode secteur et double densité, ne refait jamais une calibration existante. Elle retient celle qu'appliquerait l'écriture lente : les deux courbes par tête si elles sont à jour, sinon la courbe commune, appliquée aux deux têtes. Des courbes par tête antérieures à la calibration commune sont donc écartées au profit de celle-ci, sans recalibration. Le journal l'annonce : `Restauration : calibration existante utilisée (par tête), le lecteur n'est pas recalibré.`, ou « (commune aux deux têtes) ». L'étape « Calibrer le lecteur si nécessaire » est alors cochée (✓) avec « calibration existante (par tête), pas de recalibration », ou « calibration existante (commune aux deux têtes), pas de recalibration ».

Les réserves sur la ou les courbes retenues sont signalées, sans recalibration :

- « mesurée sur le contenu d'une image, avant le motif de test » ;
- « mesurée sur le lecteur A », quand ce lecteur n'est pas celui de destination ;
- « non convergée ».

Le journal ajoute alors, par exemple, `Remarque sur cette calibration : mesurée sur le lecteur A. Pour la refaire, lancez « Calibrer » dans l'onglet Écriture, « Écriture lente » cochée, avant la restauration.` L'étape passe en orange (!) avec le détail « calibration existante (par tête), pas de recalibration ; mesurée sur le lecteur A », repris dans le rapport de restauration.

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
- le tableau des valeurs par cylindre, copiable, avec pour chaque mesure son origine, l'écart à la courbe et le résidu de vérification.

La légende, au-dessus du graphique, reprend ces symboles : « mesure encadrée », « extrapolée », « plafonnée », « isolée », « changement de sens », « écart > 15 ns et > 3 incertitudes » et « au-delà des mesures ». « isolée » et « changement de sens » n'y figurent que si la courbe affichée en comporte.

Le nom de la forme retenue apparaît dans le titre pour une courbe commune, dans la légende et le tableau pour des courbes par tête : « linéaire », « 1/rayon », « 1/rayon² », « monotone interpolée » ou « monotone par segments », suivi de « + corrections locales » si la vérification a corrigé la courbe.

### Effacer les calibrations

Le bouton « Effacer les calibrations », à droite de « Calibrer », supprime après confirmation toutes les courbes, communes et par tête, des familles standard et long track. Les profils de famille reprennent leurs valeurs d'origine, et le mode Auto les applique aussitôt. L'opération est irréversible.

Le bouton est refusé pendant toute opération en cours : commande gw, calibration, contrôle ou restauration (« Opération en cours : attendre la fin de la calibration ou de l'écriture. »). S'il n'y a rien à effacer, il l'indique (« Aucune calibration enregistrée : les profils sont déjà ceux d'origine. »). Une écriture rapide ou lente, ou une restauration, recalibre ensuite automatiquement le lecteur.

### Limites

- **Anomalie d'un seul cylindre.** En test standard, une anomalie située sur un cylindre non testé passe inaperçue. Sur un cylindre testé, une chute nette du besoin ou un écart à la courbe provisoire déclenche des mesures complémentaires sur les cylindres voisins, dans la limite de 2 zones et 30 cylindres ; au-delà, la zone est seulement signalée. Seul le test fin mesure chaque cylindre. Sur des mesures denses, un cylindre qui s'écarte seul de voisins concordants est traité comme un point isolé : la courbe ne le suit pas. Une baisse du besoin n'est suivie que si elle remplit les conditions d'un changement de sens ; sinon, la courbe reste croissante et la lisse sur ses voisins.
- **Changements de sens.** La courbe en admet deux au plus : une montée, une descente, puis une remontée. Un besoin plus irrégulier est lissé, et les écarts restants sont signalés dans le journal et par des anneaux rouges.
- **Plafond.** La courbe ne dépasse pas 300 ns. Un besoin plus élevé reste sous-compensé, quelle que soit la calibration. Une disquette de calibration fatiguée peut y conduire : voir « Lecteur ou support : comparer deux calibrations ». À l'inverse, elle ne descend pas sous 0 ns : une précompensation nulle encore excessive est signalée par « Précompensation nulle encore excessive aux cylindres … », et une nouvelle calibration n'y change rien non plus.
- **Format.** La mesure est calibrée pour le MFM double densité.
- **Lisibilité.** Une disquette illisible sur les cylindres de test ne donne aucune mesure exploitable. Le profil reste alors inchangé.
- **Lecteur.** Les calibrations ne sont pas liées à un lecteur physique : seule la lettre ou le numéro de lecteur choisi dans le bandeau est enregistré avec la courbe. La restauration compare cette lettre à celle du lecteur de destination pour signaler une courbe mesurée ailleurs. Un lecteur remplacé sous la même lettre passe inaperçu : effacez alors les calibrations. La comparaison avec la calibration précédente du « même lecteur » repose, elle aussi, sur cette seule lettre.
- **Version.** Une calibration ne vaut que pour la version de Greaseweazle Studio et l'algorithme qui l'ont produite : voir « Calibrations d'une version précédente ».
