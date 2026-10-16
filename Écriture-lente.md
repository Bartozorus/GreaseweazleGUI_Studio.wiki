# Écriture lente

## En bref

Une disquette a deux faces, écrites chacune par sa propre tête : la tête 0 et la tête 1. Les deux têtes d'un même lecteur ne se comportent pas toujours exactement de la même façon.

L'écriture lente écrit d'abord toute la face 0, puis toute la face 1, chacune avec sa propre précompensation, une petite correction de synchronisation mesurée pour votre lecteur. Elle relit ensuite tout le disque et réécrit les pistes faibles. Ce mode est plus long, mais c'est le plus sûr. C'est également celui qu'utilise la [restauration](Restaurer-une-disquette).

Pour les termes techniques, voir le [Glossaire](Glossaire).

## Rapide ou lente : que choisir ?

| Votre situation | Choix | Pourquoi |
|---|---|---|
| Vous débutez, ou vous hésitez | « Écriture lente » | Le mode le plus sûr. Son seul inconvénient est la durée. |
| Disquette à conserver (jeu, disquette système) | « Écriture lente » | Chaque piste est relue après l'écriture, et les pistes faibles sont réécrites. |
| Les nouveaux essais ou les pistes faibles touchent surtout une face (par exemple seulement des pistes en `.1` : `12.1`, `41.1`...) | « Écriture lente » | Chaque tête reçoit sa propre précompensation, calibrée pour elle. |
| Lecteur et disquettes en bon état, vous souhaitez aller plus vite | « Écriture rapide » | Un seul passage sur le disque. gw vérifie malgré tout chaque piste. |
| Image haute densité (ADF HD, `ibm.1440`...) ou GCR (`commodore.1541`, `mac.800`, D64...) | « Écriture rapide » | Ni la calibration automatique ni le contrôle de toutes les pistes ne s'y appliquent : l'écriture lente n'ajouterait qu'un second passage. |
| Flux SCP ou RAW, par exemple d'une disquette protégée | Au choix | gw n'applique pas la précompensation à un flux : séparer les têtes n'apporte rien sur ce point. L'écriture lente conserve le contrôle de toutes les pistes. Les pistes à bits faibles d'une image SCP sont repérées avant l'écriture (fenêtre « Protection contre la copie ») et le contrôle ne les réécrit pas ; celles d'un flux RAW ne sont pas analysées : une zone instable relue sur la copie y est « NON JUGÉE », mais une piste peut rester signalée faible pour une autre raison. |
| Copier une disquette d'origine sur une disquette vierge | Onglet « Restauration » | Il lit l'original, puis l'écrit en écriture lente avec des règles encore plus strictes. Voir [Restaurer une disquette](Restaurer-une-disquette). |
| Vous venez de changer de lecteur | Recalibrer d'abord | Les calibrations ne reconnaissent pas le lecteur physique : ni les boutons de la Bibliothèque ni la restauration ne recalibrent d'eux-mêmes après un changement de lecteur. Voir « En cas de problème ». |

Les limites par format sont détaillées dans [Formats et limites](Formats-et-limites).

## Pas à pas

### Depuis la Bibliothèque (le plus simple)

1. Dans l'onglet « Bibliothèque », sélectionnez l'image dans l'arborescence.
2. Insérez la disquette à écrire. Son contenu sera remplacé.
3. Cliquez sur « Écriture lente ». L'application règle automatiquement tout l'onglet Écriture et l'affiche.
4. Si aucune calibration par tête n'existe encore pour ce type d'image, ou si elle est à refaire (cas détaillés dans « Calibration automatique », plus bas), la fenêtre d'avertissement « Calibration precomp » s'ouvre, avec un son d'alerte. La calibration va écrire un motif de test plusieurs fois sur les mêmes pistes, ce qui peut fatiguer la disquette qui la subit. Trois réponses sont possibles :
   - **Calibrer sur la disquette à écrire** : cliquez sur « Lancer la calibration », ou appuyez sur Entrée. La même disquette reçoit d'abord le motif de test, puis l'image : une seconde disquette n'est pas nécessaire.
   - **Épargner la disquette à écrire** : cochez « J'ai inséré une disquette sacrifiée : me redemander la disquette à écrire après la calibration », remplacez-la par une disquette sacrifiée (sans valeur, jamais un original), puis cliquez sur « Lancer la calibration ». À la fin de la calibration, l'application vous demande de remettre la disquette à écrire avant d'y écrire l'image. Restez à proximité : cette demande a elle aussi un compte à rebours de 120 s, au bout duquel l'image est écrite sur la disquette insérée.
   - **Renoncer** : cliquez sur « Annuler », appuyez sur Échap ou fermez la fenêtre. Rien n'est écrit.

   Sans réponse, la calibration démarre d'elle-même au bout de 120 s, sur la disquette insérée. Si son résultat est douteux, par exemple non convergé sur certains cylindres, une fenêtre de décision affiche la courbe et vous demande d'écrire l'image ou d'arrêter, sans compte à rebours. Le détail figure dans l'exemple « Première écriture lente depuis la Bibliothèque » ci-dessous.

   Avec « Test rapide : niveau par disquette » choisi dans « Calibration précomp : » de l'onglet Écriture, « Écriture lente » ne refait pas les courbes par tête existantes : avant chaque écriture, elle mesure le niveau de chacune sur la disquette à écrire, sur 4 à 9 cylindres par tête, avec au plus 3 écritures du motif par piste. La fenêtre d'avertissement de cette mesure n'a pas de case : laissez la disquette à écrire dans le lecteur. Voir « Calibration rapide : niveau par disquette » dans [Précompensation et calibration](Précompensation-et-calibration).

   Après une mise à jour de Greaseweazle Studio, les calibrations faites par la version précédente ne sont plus utilisées : la première écriture lente de chaque famille d'images refait la calibration. Prévoyez une disquette sacrifiée. Voir « Calibration automatique », plus bas.
5. Pour une image SCP dont certaines pistes changent d'un tour à l'autre (bits faibles d'une protection contre la copie), la fenêtre « Protection contre la copie » demande d'abord confirmation : voir l'exemple « Image SCP protégée » ci-dessous.
6. Attendez la fin de l'opération. L'onglet « Qualité & alignement » s'ouvre avec le verdict du contrôle, par exemple « CONTRÔLE APRÈS ÉCRITURE : 160/160 pistes saines ».

### Depuis l'onglet Écriture

1. Choisissez l'image dans « Image : ».
2. Cochez « Écriture lente ». La case « Précompensation (--precomp) : » devient « Précomp. tête 0 (--precomp) : », et le champ « Précomp. tête 1 (--precomp) : » s'active juste en dessous.
3. Avec le profil « Auto (selon image) », les deux champs se remplissent automatiquement : avec les courbes calibrées par tête si elles existent, sinon avec le même profil pour les deux têtes. Le texte gris à droite du bouton « ÉCRIRE LA DISQUETTE » indique lequel des deux.
4. Pour utiliser des profils par tête alors qu'il n'en existe pas encore, lancez d'abord « Calibrer » avec « Écriture lente » cochée. Insérez une disquette sacrifiée avant de cliquer : la fenêtre « Calibration precomp » qui s'ouvre conseille « Insérez de préférence une disquette sacrifiée (vierge ou sans valeur), puis validez. » et lance la calibration d'elle-même au bout de 120 s sans réponse. Voir [Précompensation et calibration](Précompensation-et-calibration). Avec « Test rapide : niveau par disquette », « Calibrer » mesure au contraire le niveau des deux courbes par tête sur la disquette insérée, qui doit être la disquette à écrire, et place les deux profils décalés dans les champs « Précomp. tête 0 » et « Précomp. tête 1 », pour cette disquette seulement.
5. Cliquez sur « ÉCRIRE LA DISQUETTE ». Ce bouton ne lance jamais de calibration automatique.

![Onglet Écriture, écriture lente cochée](images/ecriture.png)

*« Écriture lente » cochée : deux champs de précompensation, un par tête. Chaque profil a une entrée `cylindre=ns` à chaque cylindre où sa valeur change. Capture faite avec un gw simulé : ces valeurs ne sont pas des mesures réelles.*

## Exemple

### Les deux commandes d'une écriture lente

Situation : lecteur A, image `D:\Amiga\Workbench 1.3.adf`, réglages recommandés de la page [Écriture](Écriture), « Écriture lente » et « Contrôler toutes les pistes » cochées, aucune calibration encore faite. Le texte gris à droite du bouton indique :

```
Auto : image secteur (.adf) -> standard 2 us (0=70:40=100:65=140) ; écriture lente : même profil pour les deux têtes (aucune calibration par tête pour cette famille)
```

Sans calibration par tête, les deux têtes reçoivent donc le même profil d'origine. Après un clic sur « ÉCRIRE LA DISQUETTE », le journal affiche :

```
Écriture lente : 2 commande(s) gw write, tête 0 puis tête 1 ; precomp tête 0 : 0=70:40=100:65=140 ; tête 1 : 0=70:40=100:65=140
>>> gw write --drive=A --pre-erase --erase-empty --retries=10 --format=amiga.amigados --precomp 0=70:40=100:65=140 --tracks=h=0 "D:\Amiga\Workbench 1.3.adf"
Format amiga.amigados
Writing c=0-79:h=0
Precomp MFM, 0-:70ns, 40-:100ns, 65-:140ns
T0.0: Erasing Track
T0.0: Writing Track (Flux: …)
T1.0: Erasing Track
T1.0: Writing Track (Flux: …)
…
T79.0: Writing Track (Flux: …)
All tracks verified
Écriture : aucune piste n'a nécessité de nouvel essai.
<<< Terminé (code retour : 0, … s, … ligne(s) reçues)

>>> gw write --drive=A --pre-erase --erase-empty --retries=10 --format=amiga.amigados --precomp 0=70:40=100:65=140 --tracks=h=1 "D:\Amiga\Workbench 1.3.adf"
Format amiga.amigados
Writing c=0-79:h=1
Precomp MFM, 0-:70ns, 40-:100ns, 65-:140ns
T0.1: Erasing Track
T0.1: Writing Track (Flux: …)
…
T79.1: Writing Track (Flux: …)
All tracks verified
Écriture : aucune piste n'a nécessité de nouvel essai.
<<< Terminé (code retour : 0, … s, … ligne(s) reçues)

Contrôle après écriture : relecture en flux de 160 piste(s) de l'image (3 tours).
>>> gw read --drive=A --revs=3 --tracks=c=0-79:h=0-1 "…\GreaseweazleGUI\check-r0-0.scp"
…
Contrôle complet : 160 piste(s) mesurée(s), 160 saine(s), 0 à surveiller, 0 critique(s) ou illisible(s).
CONTRÔLE APRÈS ÉCRITURE : 160/160 pistes saines
```

La première ligne annonce le plan : deux commandes `gw write`, et la précompensation de chaque tête. Les deux commandes sont identiques, sauf `--tracks` et, après une calibration par tête, la valeur de `--precomp` :

| Élément | D'où il vient | Ce qu'il fait |
|---|---|---|
| `gw write` | « ÉCRIRE LA DISQUETTE » ou bouton de la Bibliothèque | Commande d'écriture de gw, lancée deux fois. |
| `--drive=A` | « Lecteur : » du bandeau | Lecteur utilisé. Un port saisi dans « COM : » ajouterait `--device=...`. |
| `--pre-erase` | « Pré-effacer chaque piste » | Efface chaque piste juste avant de l'écrire (lignes `Erasing Track`). |
| `--erase-empty` | « Effacer les pistes vides » | Efface les pistes absentes de l'image au lieu de les sauter. |
| `--retries=10` | « Essais : » | Jusqu'à 10 réécritures d'une piste dont la vérification échoue. |
| `--format=amiga.amigados` | « Format : » | Format AmigaDOS double densité : 80 cylindres, 2 faces, 11 secteurs de 512 octets par piste. |
| `--precomp 0=70:40=100:65=140` | « Précomp. tête 0 » dans la première commande, « Précomp. tête 1 » dans la seconde | 70 ns du cylindre 0 au 39, 100 ns du 40 au 64, 140 ns à partir du 65. |
| `--tracks=h=0`, puis `--tracks=h=1` | Ajouté par l'écriture lente au champ « Pistes : » | Première commande : tête 0 seulement. Seconde : tête 1 seulement. |
| `"D:\Amiga\Workbench 1.3.adf"` | « Image : » | Fichier à écrire. |

Dans la sortie de gw :

- `Writing c=0-79:h=0` : gw confirme qu'il n'écrit que la tête 0, sur les cylindres 0 à 79 du format. La seconde commande annonce `h=1`.
- `Precomp MFM, 0-:70ns, 40-:100ns, 65-:140ns` : le profil compris par gw, palier par palier.
- Les pistes défilent en `T<cylindre>.<tête>` : `T0.0`, `T1.0`... `T79.0` pour la première commande, puis `T0.1`... `T79.1` pour la seconde. Le disque est donc parcouru deux fois.
- `All tracks verified` : toutes les pistes de cette commande ont été relues et reconnues par gw.
- `code retour : 0` : la commande s'est terminée sans erreur. Si la première échoue, la seconde n'est pas lancée.

Vient ensuite le contrôle : les 160 pistes (80 cylindres × 2 têtes) sont relues en une fois, sur trois tours chacune, puis classées saines, à surveiller ou critiques. Le verdict s'affiche dans l'onglet « Qualité & alignement ». Voir [Contrôle après écriture](Contrôle-après-écriture).

### Si une piste est faible au contrôle

Une piste faible est réécrite seule, par la commande de sa tête, avec la précompensation de cette tête. Par exemple, pour la piste 41 de la tête 1 :

```
Réécriture des pistes faibles, passe 1/3 : 41.1
>>> gw write --drive=A --pre-erase --erase-empty --retries=10 --format=amiga.amigados --precomp 0=70:40=100:65=140 --tracks=c=41:h=1 "D:\Amiga\Workbench 1.3.adf"
…
>>> gw read --drive=A --revs=3 --tracks=c=41:h=1 "…\GreaseweazleGUI\check-r1-0.scp"
```

`passe 1/3` : première des 3 « Passes de réécriture » autorisées. `--tracks=c=41:h=1` vise exactement cette piste. La relecture qui suit remesure cette seule piste.

**Zone instable sur la copie.** Une piste peut se relire différemment d'un tour à l'autre sur la copie alors que l'image n'en contient pas à cet endroit : image secteur comme un ADF, HFE v1 ou v2, piste stable d'une image SCP analysée. gw y a écrit un contenu fixe : la zone instable vient donc de la copie, en général d'un support fatigué à cet endroit, et non d'une protection. La piste passe au moins À SURVEILLER, avec la mention « (zone instable) » dans le tableau, et elle est réécrite comme une piste faible, par la commande de sa tête. Par exemple, pour un ADF de Workbench :

```
Contrôle : zone instable d'un tour à l'autre sur la copie, piste(s) 42.1, 58.1, 59.1, 60.1, 61.1, 67.0 : la source n'en contient pas, défaut probable du support. Ces pistes sont traitées comme faibles.
```

Si la zone reste instable après les passes de réécriture, le verdict est celui d'une piste faible, par exemple `CONTRÔLE APRÈS ÉCRITURE : 1 piste(s) encore faible(s) après 3 passe(s) de réécriture : 42.1  ->  support fatigué, réécrire sur une autre disquette`. Recopiez alors l'image sur une autre disquette.

**Zone instable non jugée.** Certaines images peuvent contenir des zones faibles : IPF, HFE v3 et EDSK, dont gw écrit chaque zone faible comme une zone sans flux, relue différemment à chaque tour (la protection est alors reproduite volontairement), et les flux .raw, .kf, .a2r ou .ctr, que l'application n'analyse pas. Il en va de même pour une image SCP dont l'analyse a échoué, et pour une piste qu'une image SCP porte avec une courte zone instable, ou dont la stabilité n'a pas pu être mesurée (un seul tour par piste, par exemple). L'application ne peut alors pas savoir si la zone instable relue sur la copie vient de la source ou d'un défaut. Une telle piste, saine par ailleurs, est « NON JUGÉE (zone instable) » dans le tableau : elle n'est ni réécrite ni comptée parmi les pistes saines. Le journal l'indique, par exemple (pistes données à titre d'exemple) :

```
Contrôle : zone instable sur 2 piste(s) non jugée(s) (0.0, 79.1) : la source peut en contenir (protection) sans que l'application puisse le vérifier. Ni réécrites ni comptées comme saines.
```

Le verdict les cite à part : `CONTRÔLE APRÈS ÉCRITURE : 158/160 pistes saines, 2 piste(s) à zone instable non jugée(s) : 0.0, 79.1`. Une piste non jugée qui serait par ailleurs à surveiller ou critique reste une piste faible, réécrite comme les autres. Le bandeau orange de l'onglet « Qualité & alignement » distingue les deux cas : « Zone instable sur la copie, défaut probable du support (la source n'en contient pas) : … » et « Zone instable non jugée (la source peut contenir une protection) : … ». Le détail est dans [Contrôle après écriture](Contrôle-après-écriture).

### Première écriture lente depuis la Bibliothèque

Même image, cette fois avec le bouton « Écriture lente » de la Bibliothèque, sans calibration existante. Le journal commence ainsi :

```
Image sélectionnée : D:\Amiga\Workbench 1.3.adf
Écriture lente : image entière, profil Auto, pré-effacement, effacement des pistes vides, vérification gw, 10 essais, tête 0 puis tête 1, contrôle de toutes les pistes, 3 passes de réécriture.
Aucune calibration par tête pour la famille Standard 2 us : calibration automatique, puis écriture.
```

- La deuxième ligne liste les réglages appliqués dans l'onglet Écriture. « 10 essais » correspond au champ « Essais : ».
- La troisième indique pourquoi une calibration est nécessaire. « Standard 2 us » est la famille de l'image : celle des disquettes double densité dont la cellule, la durée d'un bit, est d'environ 2 µs. Un ADF en fait toujours partie.

La fenêtre d'avertissement « Calibration precomp » s'ouvre alors, avec un son d'alerte. Rien n'est écrit tant qu'elle est ouverte. De haut en bas, elle affiche :

- « Calibration automatique avant l'écriture : la disquette insérée reçoit d'abord le motif de test, puis l'image. » ;
- la description de la calibration : le lecteur et le mode (« test standard, un cylindre sur 10, une courbe par tête (écriture lente) »), l'image et sa famille, les cylindres de test (`0,10,20,30,40,50,60,70,79`, deux faces, « ÉCRASÉS à chaque passe »), la durée estimée et le nombre de passes (« Durée estimée : 2 min pour 5 passes. ») ;
- l'avertissement « ATTENTION : la calibration écrit le motif de test sur les mêmes pistes à chaque passe (5 passes prévues, jusqu'à 8 si la courbe demande un encadrement ou des mesures complémentaires (30 cylindres au plus)). Ces écritures répétées sollicitent le support magnétique et peuvent le fatiguer. » ;
- la consigne « Pour épargner la disquette à écrire, cochez la case ci-dessous (le compte à rebours s'arrête), remplacez-la par une disquette sacrifiée (sans valeur, jamais l'original), puis cliquez sur « Lancer la calibration » : après la calibration, l'application vous demandera de remettre la disquette à écrire. Sinon, la calibration utilise la disquette insérée. » ;
- la case « J'ai inséré une disquette sacrifiée : me redemander la disquette à écrire après la calibration » ;
- en orange, « Sans réponse, la calibration démarre automatiquement dans 120 s. », dont le nombre diminue chaque seconde ;
- les boutons « Lancer la calibration » (touche Entrée) et « Annuler » (touche Échap, ou la croix de la fenêtre).

![La fenêtre Calibration precomp, avec la case de la disquette sacrifiée et le compte à rebours](images/calibration-avertissement.png)

*La même fenêtre, ouverte ici pendant une restauration (image `Workbench 1.3 - original.adf`, test fin, 5 passes, 19 min) : le texte et la case y parlent de « la disquette de destination ». Depuis la Bibliothèque, ils parlent de « la disquette à écrire », et la calibration suit le test choisi dans « Calibration précomp : », test standard par défaut. Capture faite avec un gw simulé.*

Choisissez selon votre situation :

- **La disquette à écrire est vierge et en bon état** : cliquez sur « Lancer la calibration », sans cocher la case. Elle reçoit les passes de calibration, puis l'image.
- **Vous tenez à ménager la disquette à écrire**, par exemple une disquette ancienne ou rare : cochez la case. Le compte à rebours s'arrête et la ligne orange devient « Compte à rebours arrêté : insérez la disquette sacrifiée, puis cliquez sur « Lancer la calibration ». ». Remplacez la disquette à écrire par une disquette sacrifiée, jamais un original : l'application ne vérifie pas la disquette insérée, et le motif de test écrase les cylindres de test. Cliquez ensuite sur « Lancer la calibration ». Le journal note `Calibration sur une disquette sacrifiée : la disquette à écrire sera redemandée avant l'écriture.`
- **Vous ne voulez pas calibrer maintenant** : cliquez sur « Annuler ». Le journal indique `Écriture annulée : la calibration n'a pas été lancée.` et rien n'est écrit.

Si vous décochez la case après l'avoir cochée, le compte à rebours reste arrêté et la ligne orange devient « Compte à rebours arrêté : cliquez sur « Lancer la calibration » pour calibrer avec la disquette insérée. ». Après un clic sur « Lancer la calibration », la calibration utilise alors la disquette insérée, et la disquette à écrire n'est pas redemandée : l'image est écrite sur la disquette qui a reçu la calibration. Sans aucune réponse, la fenêtre se valide d'elle-même au bout de 120 s, comme un clic sur « Lancer la calibration » case décochée, et le journal l'indique : `Calibration : avertissement validé automatiquement après 120 s sans réponse.` Ce délai permet à une écriture lancée sans surveillance d'aller à son terme.

Pendant la calibration, une barre de progression et le texte « Calibration : passe … » indiquent la passe en cours et le temps restant estimé. Il faut compter quelques minutes en test standard. À la fin, le journal affiche le profil obtenu pour chaque tête, préfixé par `[tête 0]` ou `[tête 1]`, puis :

```
Profils par tête enregistrés dans la configuration et appliqués par le mode Auto en écriture lente à toute image Standard 2 us.
Calibration terminée : écriture de l'image avec le profil obtenu.
```

Deux autres fenêtres « Calibration precomp » peuvent s'ouvrir entre ces deux lignes, chacune avec un son d'alerte : la fenêtre de décision, si le résultat est douteux, puis, si vous avez coché la case, la demande de remise de la disquette à écrire.

**Si le résultat de la calibration est douteux**, par exemple non convergé sur certains cylindres (`Calibration non convergée aux cylindres ...` plus haut dans le journal), le journal ajoute `Calibration : résultat douteux (...) : courbe affichée, décision demandée.` et la fenêtre de décision s'ouvre. Elle apparaît aussi quand une restauration vient de calibrer le lecteur. En haut, « La calibration ne donne pas un bon résultat : », suivi des raisons, par exemple « [tête 1] non convergée aux cylindres ... », puis :

```
Écrire l'image : la courbe est conservée et l'image est écrite avec elle.
Arrêter : l'image n'est pas écrite et cette calibration n'est pas conservée (la calibration précédente est rétablie).
```

En dessous, les deux courbes par tête, puis les boutons « Écrire l'image » et « Arrêter ». Cette fenêtre n'a pas de compte à rebours : elle attend votre décision.

- « Écrire l'image » : `Calibration : résultat accepté malgré les réserves.`, puis l'écriture continue avec ces courbes. Le contrôle après écriture jugera la copie. Les courbes restent enregistrées : un nouveau clic sur « Écriture lente » les utilise directement, sans recalibrer ; le journal le rappelle par `Calibration par tête de la famille Standard 2 us non convergée (...) : écriture avec cette courbe. Pour la refaire, bouton « Calibrer » de l'onglet Écriture, de préférence en test fin.`, avec entre parenthèses la date de la calibration.
- « Arrêter », la touche Échap ou la croix de la fenêtre : rien n'est écrit (`Écriture annulée : résultat de calibration refusé.`), la calibration précédente est rétablie, et une restauration en cours s'arrête. Pour obtenir une meilleure courbe, lancez « Calibrer » dans l'onglet Écriture, « Écriture lente » cochée, de préférence en « Test fin : tous les cylindres » et sur une disquette sacrifiée.

Le détail de cette fenêtre est dans « Résultat douteux : la fenêtre de décision » de [Précompensation et calibration](Précompensation-et-calibration).

**Si vous avez coché la case de la disquette sacrifiée**, la fenêtre suivante redemande la disquette à écrire :

```
Calibration terminée.

Retirez la disquette sacrifiée du lecteur A et insérez la disquette à écrire, puis cliquez sur « Écrire l'image ».
Annuler : l'image n'est pas écrite.
```

Comme l'avertissement, cette fenêtre a un compte à rebours de 120 s, sans case : la ligne orange indique « Sans réponse, l'écriture de l'image démarre automatiquement dans 120 s. », au-dessus des boutons « Écrire l'image » (touche Entrée) et « Annuler » (touche Échap, ou la croix de la fenêtre). Retirez la disquette sacrifiée, insérez la disquette à écrire, puis cliquez sur « Écrire l'image » : la ligne `Calibration terminée : écriture de l'image avec le profil obtenu.` s'affiche et l'écriture démarre. L'application ne vérifie pas la disquette insérée : si la disquette sacrifiée est restée dans le lecteur, c'est elle qui reçoit l'image. « Annuler » n'écrit rien (`Écriture annulée : la disquette à écrire n'a pas été remise après la calibration.`), mais la calibration reste enregistrée.

Sans réponse au bout de 120 s, l'image est écrite sur la disquette insérée, comme après un clic sur « Écrire l'image », et le journal le note : `Calibration : remise de la disquette validée automatiquement après 120 s sans réponse.` Ce délai, le même que celui de l'avertissement, permet à une écriture lancée sans surveillance d'aller à son terme. Si vous n'avez pas changé de disquette à temps, l'image a été écrite sur la disquette sacrifiée : voir « En cas de problème ».

En restauration, cette fenêtre n'apparaît pas : la disquette de destination est redemandée dans l'onglet « Restauration », avec le même délai de 120 s, puis vérifiée avant l'écriture. Voir [Restaurer une disquette](Restaurer-une-disquette).

L'écriture se poursuit comme dans le premier exemple, mais chaque commande reçoit le profil calibré de sa tête. Par la suite, pour toute image de la même famille, le bouton écrit directement, sans recalibrer ni afficher l'avertissement, jusqu'à la prochaine mise à jour de Greaseweazle Studio. Avec « Test rapide : niveau par disquette », il mesure en revanche le niveau de chaque tête sur chaque nouvelle disquette, après l'avertissement de la calibration rapide.

### Image SCP protégée

Certaines protections contre la copie reposent sur des « bits faibles » : une zone de la piste se relit différemment à chaque tour. Une image SCP enregistrée sur plusieurs tours en garde la trace, mais gw n'écrit que le premier tour de chaque piste : sur la disquette écrite, la zone est figée et la protection risque de ne plus fonctionner.

Avant d'écrire une image SCP, depuis la Bibliothèque ou l'onglet Écriture, l'application l'analyse quelques secondes (« Analyse de l'image flux... » dans la barre d'état). Si des pistes changent d'un tour à l'autre, le journal les liste, puis la fenêtre « Protection contre la copie » s'ouvre. Avec une image `Jeu.scp` dont les pistes 0.0 et 79.1 seraient concernées (nom et pistes donnés à titre d'exemple) :

```
L'image Jeu.scp contient 2 piste(s) dont le contenu change d'un tour à l'autre (0.0, 79.1) : bits faibles d'une protection contre la copie probable.

gw n'écrit que le premier tour de chaque piste : ces bits seront figés et la protection risque de ne pas fonctionner sur la disquette écrite.

N'écrivez jamais cette image sur une disquette d'origine. Écrire quand même ?
```

- « Non », le bouton par défaut : rien n'est écrit (`Écriture annulée : image protégée non écrite.`).
- « Oui » : l'image est écrite. Le contrôle de toutes les pistes ne réécrit pas ces pistes ; s'il ne les relit pas saines, ou s'il y relit encore une zone instable, il ne les compte pas parmi les pistes saines et son verdict les nomme à part. Voir « Pistes non reproductibles ou déjà critiques » dans [Contrôle après écriture](Contrôle-après-écriture).

Les pistes déjà critiques ou illisibles dans l'image sont traitées de la même façon au contrôle, sans fenêtre : le journal les signale seulement. Le test déterminant reste l'essai de la disquette écrite sur la machine d'origine.

## En cas de problème

- **« Écriture lente : le champ Pistes ne sélectionne ni la tête 0 ni la tête 1. »** : le champ « Pistes : » contient par exemple `h=2`. Videz-le, ou corrigez `h=`.
- **« Écriture lente : nombre de faces de l'image inconnu (...) »** : pour une image IMG, ST, D64..., l'application ne sait pas si elle a une ou deux faces. Indiquez `h=0-1` (deux faces) ou `h=0` (une face) dans « Pistes : », ou décochez « Effacer les pistes vides ». Le bouton « Écriture lente » de la Bibliothèque la décoche automatiquement dans ce cas.
- **« Écriture annulée : la calibration n'a pas été lancée. »** : dans la fenêtre « Calibration precomp », vous avez cliqué sur « Annuler », appuyé sur Échap ou fermé la fenêtre. Rien n'a été écrit. Une calibration interrompue, ou sans mesure exploitable, annule également l'écriture. Quand vous êtes prêt, cliquez de nouveau sur « Écriture lente », puis sur « Lancer la calibration ».
- **« Calibration : avertissement validé automatiquement après 120 s sans réponse. »** : la fenêtre « Calibration precomp » est restée 120 s sans réponse, par exemple pendant votre absence. La calibration s'est faite sur la disquette insérée, en principe la disquette à écrire, puis l'image y a été écrite (après un clic sur « Calibrer », seule la calibration a lieu). Ce n'est pas une erreur : le contrôle après écriture juge la copie. Si des pistes restent faibles, recopiez l'image sur une autre disquette. Pour épargner la disquette à écrire la prochaine fois, restez devant l'écran au lancement pour cocher la case de la disquette sacrifiée, ou calibrez à l'avance sur une disquette sacrifiée : « Calibrer » dans l'onglet Écriture, « Écriture lente » cochée.
- **« Écriture annulée : la disquette à écrire n'a pas été remise après la calibration. »** : vous aviez coché la case de la disquette sacrifiée, puis cliqué sur « Annuler » (ou appuyé sur Échap, ou fermé la fenêtre) quand la fenêtre « Calibration terminée. » a redemandé la disquette à écrire. La calibration est terminée et enregistrée : seule l'image n'a pas été écrite. Insérez la disquette à écrire et cliquez de nouveau sur « Écriture lente » : l'image est écrite directement, sans nouvelle calibration ni nouvel avertissement.
- **L'image a été écrite sur la disquette sacrifiée** : vous avez cliqué sur « Écrire l'image » sans changer de disquette, ou la fenêtre qui redemandait la disquette à écrire est restée 120 s sans réponse (journal : `Calibration : remise de la disquette validée automatiquement après 120 s sans réponse.`). L'application ne vérifie pas la disquette insérée. Insérez la disquette à écrire et cliquez de nouveau sur « Écriture lente » : la calibration est enregistrée, l'image est écrite sans nouvelle calibration. Pour éviter ce cas, restez devant l'écran jusqu'à la fin de la calibration.
- **« Écriture annulée : résultat de calibration refusé. »** : la calibration a donné un résultat douteux et vous avez cliqué sur « Arrêter » dans la fenêtre de décision, ou l'avez fermée. Rien n'a été écrit, et la calibration précédente est rétablie : un nouveau clic sur « Écriture lente » recalibre si aucune calibration par tête n'existait. Pour obtenir une meilleure courbe, lancez « Calibrer » dans l'onglet Écriture, « Écriture lente » cochée, en test fin ou sur une autre disquette sacrifiée. Voir [Précompensation et calibration](Précompensation-et-calibration).
- **« Calibration : résultat accepté malgré les réserves. »** : vous avez cliqué sur « Écrire l'image » dans la fenêtre de décision. Le verdict du contrôle après écriture indique si la copie est saine. Si des pistes restent faibles sur les cylindres signalés, refaites la calibration comme ci-dessus, puis réécrivez l'image.
- **« Forme non conforme à la référence : ... »**, avec « Test rapide : niveau par disquette » : la forme mesurée sur cette disquette ne correspond pas à celle des courbes par tête du lecteur. Dans la fenêtre de décision, choisissez « Calibration complète » pour refaire la référence, ou « Arrêter » ; « Calibration complète » n'est pas proposée après « Mesurer le niveau et écrire », ni pendant une restauration. Voir « Calibration rapide : niveau par disquette » dans [Précompensation et calibration](Précompensation-et-calibration).
- **« Écriture annulée : image protégée non écrite. »** : vous avez répondu « Non » dans la fenêtre « Protection contre la copie ». Voir l'exemple « Image SCP protégée ».
- **« Calibrations d'une version précédente de Greaseweazle Studio (...) ignorées : courbes et profils calibrés remis aux valeurs d'origine. Le lecteur sera recalibré à la prochaine écriture qui en a besoin. »** : ce message apparaît au premier lancement d'une nouvelle version. Ce n'est pas une erreur : le prochain clic sur « Écriture lente » dans la Bibliothèque refait la calibration, avec l'avertissement habituel. Prévoyez une disquette sacrifiée. L'ancienne configuration est copiée une fois, comme l'indique le message `Configuration sauvegardée avant l'abandon des anciennes calibrations : ...`.
- **Le contrôle réécrit plus de pistes qu'avant** : le réglage du jitter de l'Accueil est peut-être plus strict que « Standard (120 / 250 ns) ». Voir « Réglage du jitter », plus bas.
- **La calibration s'arrête sur « le décalage ne varie pas avec la précompensation écrite, cette face n'a pas été écrite (tête ou circuit d'écriture défaillant ?) »** : une tête n'écrit pas. Rien n'est enregistré. Essayez une autre disquette ; si le message réapparaît, la tête ou le lecteur est en cause.
- **Changement de lecteur** : la calibration note la lettre du lecteur, mais ne peut pas reconnaître le lecteur physique. Cochez « Écriture lente », insérez une disquette sacrifiée, puis cliquez sur « Calibrer » dans l'onglet Écriture pour recalibrer chaque tête. Ni le bouton « Écriture lente » de la Bibliothèque ni la restauration ne le font d'eux-mêmes : la restauration réutilise la calibration existante et signale seulement, à l'étape « Calibrer le lecteur si nécessaire », une calibration faite sous une autre lettre de lecteur (« mesurée sur le lecteur A »).
- **« Contrôle : zone instable d'un tour à l'autre sur la copie, piste(s) … : la source n'en contient pas, défaut probable du support. Ces pistes sont traitées comme faibles. »** : la copie se relit instable à un endroit où l'image est stable, en général sur un support fatigué. Ces pistes sont réécrites ; si elles restent faibles, recopiez l'image sur une autre disquette. Voir « Si une piste est faible au contrôle ».
- **Pistes « NON JUGÉE (zone instable) »** : l'image peut contenir des zones faibles (IPF, HFE v3, EDSK, flux .raw, .kf, .a2r ou .ctr), ou l'application n'a pas pu juger la piste de l'image SCP (analyse en échec, courte zone instable, stabilité non mesurable) ; ces pistes ne sont ni réécrites ni comptées comme saines. L'essai de la disquette sur la machine d'origine tranche. Voir « Si une piste est faible au contrôle ».
- **Des pistes restent faibles après les 3 passes** : voir [Contrôle après écriture](Contrôle-après-écriture).

Autres cas : [Dépannage](Dépannage).

## Détails techniques

### Pourquoi deux commandes

gw n'applique `--precomp` que par cylindre : dans une même commande, les deux faces d'un cylindre reçoivent la même valeur. Écrire chaque tête par sa propre commande `gw write` est le seul moyen de donner à chaque tête sa propre précompensation. Le disque est balayé deux fois, d'où la durée.

### Règles

- Un champ de précompensation vide écrit la tête correspondante sans `--precomp`. La case placée devant le premier champ s'intitule « Précomp. tête 0 (--precomp) : » en écriture lente, mais elle vaut pour les deux têtes : décochée, aucune tête ne reçoit `--precomp`. Pour retirer la précompensation d'une seule tête, videz son champ en profil « Manuel », afin qu'il ne soit pas rempli de nouveau.
- Le champ « Pistes : » est respecté : `c=0-9:h=1` n'écrit que la tête 1. Les éléments `step`, `h0.off`, `h1.off` et `hswap` sont conservés dans les deux commandes. Un champ qui ne retient ni la tête 0 ni la tête 1, comme `h=2`, est refusé.
- Avec `hswap`, la tête logique 0 est écrite par la tête physique 1. Chaque tête logique reçoit donc le profil de la tête physique qui l'écrit : les champs « Précomp. tête 0 » et « Précomp. tête 1 » correspondent aux têtes physiques, celles que mesure la calibration.
- Sans `c=` dans le champ « Pistes : », gw garde ses cylindres par défaut, ceux du format, ou `c=0-81` sans format, comme pour une écriture normale.
- Sans `h=` dans le champ « Pistes : », les têtes écrites sont celles de l'image quand elle les déclare : IPF, HFE et ADF. Pour une image à une seule face, seule la tête de cette face est écrite, et le journal l'annonce (`Écriture lente : image à une seule face, seule la tête 0 est écrite.`). Pour les autres images (IMG, ST, D64...), le nombre de faces dépend du format : si « Effacer les pistes vides » est coché, l'écriture est refusée tant que `h=0-1` ou `h=0` n'est pas indiqué. Sinon gw effacerait toute la tête 1 d'un format simple face, par exemple la face B d'une disquette flippy.
- Si la commande de la tête 0 échoue ou reste incomplète, par exemple sur une disquette protégée en écriture, celle de la tête 1 n'est pas lancée.
- Avec « Contrôler toutes les pistes », le contrôle relit les pistes écrites par les deux commandes, et cumule leurs nouveaux essais. Les réécritures de pistes faibles se font aussi tête par tête, chacune avec sa précompensation. Voir [Contrôle après écriture](Contrôle-après-écriture).

### Réglage du jitter

Le contrôle de toutes les pistes réécrit chaque piste qui n'est pas SAINE, hors pistes non reproductibles d'une image SCP et pistes « NON JUGÉE (zone instable) » (voir « Si une piste est faible au contrôle »). Le jitter maximal d'une piste SAINE se règle dans l'onglet « Accueil », carte « Régler le jitter » : « Standard (120 / 250 ns) » par défaut, « Strict (90 / 180 ns) », « Très strict (70 / 140 ns) » ou valeurs personnalisées. Plus le réglage est strict, plus le contrôle trouve de pistes à réécrire : la copie est plus exigeante, mais la disquette reçoit davantage d'écritures, toujours dans la limite des « Passes de réécriture : » (3 avec le bouton « Écriture lente » de la Bibliothèque). Le garde-fou « plus de la moitié des pistes faibles », qui suspend les réécritures, reste calculé avec les seuils Standard. Le réglage vaut aussi pour le contrôle de la copie en restauration. Détails : « Régler le jitter » dans [Qualité et alignement](Qualité-et-alignement).

L'asymétrie (colonne « Asym. ») n'intervient pas : une piste SAINE dont l'asymétrie est moyenne n'est pas réécrite, car une réécriture avec la même précompensation reproduirait le même biais. Voir « Asymétrie » dans [Qualité et alignement](Qualité-et-alignement).

### Ce que règlent les boutons de la Bibliothèque

- **Réglages appliqués** : image entière, profil « Auto (selon image) », pré-effacement, effacement des pistes vides, vérification gw, 10 essais, précompensation transmise. « Écriture lente » : tête 0 puis tête 1, contrôle de toutes les pistes, 3 passes de réécriture. « Écriture rapide » : une commande pour les deux têtes, sans contrôle complet des pistes.
- **Options conservées** : les options de lecteur de l'onglet Écriture (flippy, densel, fake index, diskdefs, secteurs durs, TG43) décrivent le matériel et sont gardées, comme les éléments `step`, `h0.off`, `h1.off` et `hswap` du champ « Pistes : » ; seuls `c=` et `h=` sont retirés, puisque l'image est écrite entière. Le journal l'annonce : `Champ Pistes : éléments de lecteur conservés (...)`. Les relectures de calibration reprennent les options flippy, densel et fake index.
- **Calibration automatique** : « Écriture lente » calibre chaque tête quand la calibration par tête de la famille de l'image est absente, a été mesurée sur le contenu d'une image avant l'arrivée du motif de test, ou est antérieure à une calibration commune. « Écriture rapide » calibre de la même façon la courbe commune, si elle est absente ou mesurée sur le contenu d'une image. Pour une calibration existante, ni l'un ni l'autre ne vérifient le lecteur ayant servi à la mesurer ; une calibration existante non convergée est réutilisée sans nouvelle confirmation, mais le journal le signale (`Calibration commune de la famille ... non convergée (...) : écriture avec cette courbe. Pour la refaire, bouton « Calibrer » de l'onglet Écriture, de préférence en test fin.`, ou « par tête » en écriture lente). La calibration utilise le test choisi dans « Calibration précomp : » et passe toujours par la fenêtre d'avertissement « Calibration precomp » : validation automatique au bout de 120 s sans réponse, sur la disquette insérée ; case « J'ai inséré une disquette sacrifiée : me redemander la disquette à écrire après la calibration », dont le premier changement arrête le compte à rebours. Résultat douteux (non convergé, plafond ou plancher atteint, courbe éloignée des mesures) : la fenêtre de décision « Écrire l'image » / « Arrêter » affiche la courbe avant l'écriture, sans délai. Case cochée, une fenêtre « Écrire l'image » / « Annuler » redemande la disquette à écrire après une calibration réussie, sans vérifier la disquette insérée, avec le même délai de 120 s : sans réponse, l'image est écrite sur la disquette insérée. L'écriture est annulée par « Annuler » dans l'avertissement, par une calibration interrompue ou sans mesure exploitable, par « Arrêter » dans la fenêtre de décision, qui rétablit la calibration précédente, ou par « Annuler » au lieu de remettre la disquette à écrire, qui conserve la calibration. Avec « Test rapide : niveau par disquette », le bouton mesure seulement le niveau des courbes par tête existantes sur la disquette à écrire, sans case de disquette sacrifiée ; il ne fait une calibration complète en test fin que si aucune courbe par tête utilisable ne peut servir de référence. Calibrations d'une version précédente : une courbe ou un profil calibré n'est utilisé que s'il a été produit par la même version de Greaseweazle Studio et le même algorithme de calibration. Au premier lancement d'une nouvelle version, les anciennes courbes sont abandonnées et les profils reviennent aux valeurs d'origine : la première écriture qui a besoin d'une calibration la refait. Détail : [Précompensation et calibration](Précompensation-et-calibration).
- **Faces inconnues** : si le nombre de faces de l'image est inconnu (IMG, ST, IMD, D64, SCP...), les deux boutons décochent « Effacer les pistes vides » : gw n'écrit alors que les pistes présentes dans l'image. Journal : `Nombre de faces de l'image inconnu : effacement des pistes vides désactivé (seules les pistes présentes dans l'image sont écrites).`
- **Image à une seule face** (IPF ou HFE qui le déclarent ; un ADF a toujours deux faces) : « Écriture rapide » place `h=0` ou `h=1` dans « Pistes : » ; « Écriture lente » n'écrit déjà que les faces de l'image.
- **Format** : un ADF est écrit en `amiga.amigados`, ou en `amiga.amigados_hd` pour un ADF haute densité, reconnu à sa taille. Une image secteur brute, IMG, IMA, ST ou DSK sans signature CPC, n'a pas de géométrie : gw exige son format. Le bouton la refuse avant toute calibration (fenêtre « Format requis ») tant qu'aucun format n'a été choisi pour elle dans l'onglet Écriture, où elle est déjà sélectionnée : choisissez le format, puis cliquez de nouveau sur le bouton. Ce format n'est conservé que pour la même source : deux archives ZIP contenant un fichier de même nom ne le partagent pas. Les autres images (IMD, TD0, D88, D64, MSA, DSK CPC...) repassent en `(auto)` : gw déduit le format.
- **Écriture directe, sans calibration automatique** : flux SCP ou RAW ; image haute densité ; image dont la densité n'est pas établie, c'est-à-dire toute image autre qu'un ADF, un IPF, un HFE ou une image secteur brute avec un format choisi non GCR ; IPF ou HFE dont la cellule sort de 1 700 à 2 300 ns, plage que la calibration sait mesurer (HFE converti d'une image C64, par exemple) ; « Secteurs durs » ou « TG43 » cochés ; module d'analyse de flux indisponible. Le journal en donne la raison, par exemple `Image haute densité (...) : pas de calibration automatique, écriture avec le profil courant.` Liste complète et détail des critères : [Formats et limites](Formats-et-limites).

### Calibration par tête

Lancée avec « Écriture lente » cochée, la calibration mesure chaque tête séparément :

- Les trois passes de mesure restent communes, la même valeur étant écrite sur les deux faces, mais le décalage de pic est analysé face par face. Chaque tête obtient sa valeur interpolée et son incertitude par cylindre testé, puis sa courbe. La passe d'encadrement, si elle a lieu, écrit chaque tête avec ses propres valeurs.
- La passe de vérification écrit la tête 0 puis la tête 1, chacune avec son profil (`Calibration : passe de vérification 1/2, tête 0 puis tête 1, profils … et …`). Chaque courbe est corrigée d'après sa propre mesure. Une nouvelle passe revérifie les deux têtes si l'une a changé.
- Les deux courbes sont enregistrées pour la famille de l'image, sans toucher au profil commun. Le profil Auto les applique en écriture lente, tant qu'aucune calibration commune plus récente n'a été faite. Après un changement de lecteur suivi d'une calibration commune, l'écriture lente reprend le profil commun pour les deux têtes, et le texte gris à droite du bouton l'indique (`écriture lente : courbes par tête antérieures au profil commun, profil commun pour les deux têtes`).
- Une tête illisible, ou une tête dont le décalage ne suit pas la précompensation écrite, signe d'une tête ou d'un circuit d'écriture défaillant, interrompt la calibration sans rien enregistrer. Le motif de test ayant toujours deux faces, une image simple face peut servir à calibrer les deux têtes.
- Les calibrations ne sont pas liées à un lecteur physique : la courbe note la lettre du lecteur, mais aucun lecteur de disquette n'expose d'identifiant lisible. Après un changement de lecteur, recalibrer avec « Écriture lente » cochée : ni la Bibliothèque ni la restauration ne le font d'elles-mêmes.
- Une calibration produite par une version précédente de Greaseweazle Studio n'est jamais réutilisée. Après une mise à jour, la première « Écriture lente » de la Bibliothèque recalibre chaque tête, et la première restauration calibre par tête en test fin, faute de calibration existante.
- La restauration ne refait jamais une calibration existante, et n'affiche alors aucune fenêtre d'avertissement. Elle retient celle qu'appliquerait l'écriture lente : les courbes par tête si elles sont à jour, sinon la courbe commune, pour les deux têtes. Le journal l'annonce (`Restauration : calibration existante utilisée (par tête), le lecteur n'est pas recalibré.`, ou « (commune aux deux têtes) »), et l'étape « Calibrer le lecteur si nécessaire » affiche « calibration existante (par tête), pas de recalibration » ou « calibration existante (commune aux deux têtes), pas de recalibration ». Une courbe mesurée sur un autre lecteur (autre lettre), non convergée, ou mesurée sur le contenu d'une image avant le motif de test, est tout de même utilisée. La réserve est seulement signalée : l'étape passe en orange (!), par exemple « calibration existante (par tête), pas de recalibration ; mesurée sur le lecteur A », et le journal ajoute `Remarque sur cette calibration : mesurée sur le lecteur A. Pour la refaire, lancez « Calibrer » dans l'onglet Écriture, « Écriture lente » cochée, avant la restauration.` Seule une famille sans calibration existante, c'est-à-dire sans courbe commune ni courbes des deux têtes, est calibrée, par tête et en test fin (`Restauration : calibration par tête en test fin (aucune calibration existante).`), après la fenêtre d'avertissement « Calibration precomp », dont le texte et la case parlent alors de « la disquette de destination ». La restauration écrit avec 20 essais par piste et 5 passes de réécriture au plus. Si « Test rapide : niveau par disquette » était choisi avant son lancement, elle mesure en plus le niveau de chaque tête sur la disquette de destination, sans recalibrer, et l'étape « Calibrer le lecteur si nécessaire » se termine par « niveau mesuré sur la destination : ... ». Voir [Restaurer une disquette](Restaurer-une-disquette).

Le principe de la calibration est détaillé dans [Précompensation et calibration](Précompensation-et-calibration).

### Courbe par tête

Quand « Écriture lente » est cochée et que les courbes par tête de la famille sont à jour, le bouton « Courbe » affiche les deux courbes, tête 0 en bleu et tête 1 en orange, avec le tableau des valeurs de chacune. Sinon, il affiche la courbe commune, s'il en existe une.

![Courbe par tête, données de simulation](images/courbe-par-tete.png)

*Exemple issu d'une calibration simulée : têtes identiques sauf un écart local de 10 ns sur la tête 0 au cylindre 40, en test standard.*
