# Contrôle après écriture

Le contrôle après écriture relit toute la disquette juste après l'avoir écrite et juge chaque piste avec les critères de l'onglet [Qualité et alignement](Qualité-et-alignement). Une piste à surveiller, critique ou illisible est dite **faible** : le contrôle la réécrit, elle seule, puis la relit, jusqu'au nombre de passes choisi (3 par défaut). À la fin, vous savez piste par piste si la copie est fiable.

gw vérifie déjà chaque piste juste après l'avoir écrite (la « vérification gw »). Le contrôle va plus loin : il mesure la qualité du signal relu et repère les zones qui changent d'un tour de disque à l'autre. Il ne s'applique qu'au [MFM](Glossaire) double densité (Amiga, Atari ST, PC 720 Ko).

## Avant de commencer

- Une image MFM double densité. Une image haute densité, GCR ou FM, ou une écriture avec « Secteurs durs (--hard-sectors) » ou « TG43 lecteur 8 pouces (--gen-tg43) », se fait sans contrôle : voir [Formats et limites](Formats-et-limites#codage-de-limage).
- Un format choisi dans « Format : » qui n'est ni FM ni à piste 0 en FM. Les formats FM, en simple densité (`acorn.dfs.ss`, `thomson.1s80`...), et ceux dont seule la piste 0 est en FM (`tsc.flex.dsdd`, `tsc.flex.ssdd`, `olivetti.m20`) s'écrivent sans contrôle : ses critères MFM jugeraient ces pistes à tort. Depuis la 12.10, une image FM reconnue à son extension ou à son en-tête sans format choisi (Acorn DFS `.ssd` ou `.dsd`, HFE en FM, IMD ou D88 en FM) est bloquée de même, avec la même raison au journal ; jusqu'à la 12.9, ses pistes pouvaient être jugées faibles et réécrites à tort.
- Une disquette de destination non protégée en écriture. Son contenu sera remplacé.
- Le module d'analyse de flux, compilé au démarrage : voir [Installation](Installation).

## Pas à pas

**Depuis la Bibliothèque.** Sélectionnez une image, puis cliquez sur « Écriture lente » : le contrôle est inclus, avec 3 passes de réécriture. Si le lecteur n'est pas encore calibré pour ce type d'image, une calibration précède l'écriture : voir [Précompensation et calibration](Précompensation-et-calibration). « Écriture rapide » écrit sans contrôle complet et décoche la case « Contrôler toutes les pistes ».

**Pendant une restauration.** La [restauration](Restaurer-une-disquette) fait ce contrôle d'office, avec 5 passes au plus, sauf en haute densité. Son bilan s'affiche à l'étape « Contrôler toutes les pistes », par exemple « 160/160 pistes saines » ou « 1 piste(s) faible(s) : 78.0 ». L'onglet « Qualité & alignement » n'est pas affiché pendant ce contrôle.

**Depuis l'onglet « Écriture » :**

1. Choisissez l'image et les réglages d'écriture : voir [Écriture](Écriture).
2. Laissez cochée la case « Contrôler toutes les pistes ». Elle l'est par défaut.
3. Réglez « Passes de réécriture : », de 0 à 10 (3 par défaut). À 0, le contrôle signale les pistes faibles sans les réécrire.
4. Cliquez sur « ÉCRIRE LA DISQUETTE ». L'avancement s'affiche sous la ligne « Calibration précomp : », de `Écriture en cours, contrôle de toutes les pistes ensuite.` jusqu'au verdict. En écriture lente, le [préchauffage du lecteur](Écriture-lente#le-préchauffage-du-lecteur) s'y affiche d'abord. Dès que la relecture commence, l'onglet « Qualité & alignement » s'affiche : sa carte porte la pastille « CONTRÔLE EN COURS » avec l'étape en cours, et les pistes relues apparaissent dans le tableau au fur et à mesure.
5. À la fin, à l'arrêt ou sur une erreur, l'application revient à l'onglet affiché avant le contrôle, sauf si vous en avez choisi un autre entre-temps ; le détail reste dans l'onglet « Qualité & alignement ». Dans l'onglet « Écriture », le verdict reste affiché sous « Calibration précomp : », avec son icône d'état : ✓ en vert, ! en orange, ✗ en rouge. Jusqu'à la 12.9, l'onglet « Qualité & alignement » ne s'ouvrait qu'à la fin du contrôle, et le restait.

**Contrôle imposé après une courbe adaptée.** Quand la [calibration rapide](Précompensation-et-calibration#la-calibration-rapide) vient d'adapter la forme de la courbe à la disquette à écrire, toutes les pistes sont contrôlées, même si « Contrôler toutes les pistes » est décochée. Le journal l'annonce : « Contrôle après écriture imposé : courbe adaptée à cette disquette. ». La règle suit la courbe réellement écrite, y compris après un clic sur « Calibrer » au test rapide suivi d'une écriture.

Le bouton « Arrêter » de la barre inférieure interrompt le contrôle à tout moment, y compris entre deux commandes gw.

## Ce que vous verrez

### Le journal

Exemple : écriture lente de `D:\Amiga\Workbench 1.3.adf` (160 pistes), disquette double densité, dans le lecteur A. Une piste se note `cylindre.tête` : `78.0` est le cylindre 78, tête 0. Seules les lignes du contrôle figurent ici, `…` remplace une valeur variable ou des lignes omises, et les numéros de pistes sont un exemple.

```
Contrôle après écriture : relecture en flux de 160 piste(s) de l'image (3 tours).
>>> gw read --drive=A --revs=3 --tracks=c=0-79:h=0-1 "…\Temp\GreaseweazleGUI\check-r0-0.scp"
Contrôle après écriture : … intervalle(s) hors classe du raccord d'écriture de gw, dans la zone de ± 1 ms autour de l'index (jusqu'à … ms), non compté(s), sur … piste(s) relue(s) en 3 tours.
Contrôle complet : 160 piste(s) mesurée(s), 157 saine(s), 2 à surveiller : 77.1, 79.1, 1 critique(s) ou illisible(s) : 78.0.
Réécriture des pistes faibles, passe 1/3 : 77.1, 78.0, 79.1
Effacement haute fréquence des pistes faibles avant leur réécriture (disquette double densité) : c=78:h=0 ; c=77,79:h=1.
>>> gw erase --drive=A --hfreq --tracks=c=78:h=0
>>> gw write --drive=A --erase-empty --retries=10 --format=amiga.amigados --precomp … --tracks=c=78:h=0 "D:\Amiga\Workbench 1.3.adf"
…
Remesure après réécriture 1/3 : 3 piste(s), 3 saine(s), 0 à surveiller, 0 critique(s) ou illisible(s).
CONTRÔLE APRÈS ÉCRITURE : 160/160 pistes saines, après réécriture de 3 piste(s) en 1 passe(s)
```

Le contrôle relit les 160 pistes sur trois tours, en [flux](Glossaire). La troisième ligne donne le nombre d'intervalles du [raccord d'écriture](Glossaire#raccord-décriture), près de l'index, que le contrôle ne compte pas comme erreurs. Depuis la 12.10, une ligne `Contrôle après écriture : … intervalle(s) hors classe reproductibles d'un tour à l'autre à la même position, sur … piste(s), non compté(s) : raccord d'écriture d'une longue piste ou protection.` peut la suivre, surtout pour une image long track : ces intervalles reviennent à la même position dans tous les tours relus, et ne sont pas comptés non plus, jusqu'à 6 par tour (voir [Pistes faibles](#pistes-faibles)). Trois pistes sont faibles. Avant chaque réécriture, le contrôle efface ses pistes en [haute fréquence](Glossaire#effacement-haute-fréquence), même si la case « Effacer avant d'écrire » est décochée. gw les réécrit ensuite sans pré-effacement. En écriture lente, chaque tête a sa commande et sa précompensation : les lignes omises effacent et réécrivent la tête 1 (`c=77,79:h=1`), puis relisent les trois pistes (fichiers `check-r1-0.scp` et `check-r1-1.scp`). Celles-ci se relisent saines : il ne reste aucune piste faible, et le contrôle s'arrête sur le verdict. Les options de `gw write` sont expliquées dans [Écriture](Écriture).

### Les verdicts

| Verdict | Signification |
|---|---|
| `CONTRÔLE APRÈS ÉCRITURE : …/… pistes saines` | Aucune piste ne reste faible. La suite `, après réécriture de … piste(s) en … passe(s)` compte les réécritures. Les pistes [mises à part](#pistes-non-reproductibles-ou-déjà-critiques) ou [non jugées](#zones-instables-sur-la-copie) sont nommées à la suite. |
| `… piste(s) encore faible(s) après … passe(s) de réécriture : …  ->  autre type de disquette ou usure, non distingués ; essayez une autre disquette` | Des pistes restent faibles. Le verdict ne présume pas la cause : une disquette d'un autre type que celle de la calibration, ou usée à cet endroit, donne le même résultat. Voir [Si des pistes restent faibles](#si-des-pistes-restent-faibles). Jusqu'à la 12.9, le verdict concluait « support fatigué, réécrire sur une autre disquette ». |
| `… (réécriture automatique désactivée)` | « Passes de réécriture : » vaut 0. Indiquez de 1 à 10 passes. |
| `… réécriture automatique non lancée (plus de la moitié des pistes)  ->  vérifier le format, la disquette et le lecteur` | Le garde-fou a bloqué les réécritures : voir [En cas de problème](#en-cas-de-problème). |
| `CONTRÔLE APRÈS ÉCRITURE interrompu par une erreur gw à la passe … : … piste(s) faible(s) ou non remesurée(s) : …  ->  disquette ou lecteur en défaut, non distingués` | gw a échoué pendant une réécriture. Le verdict tient compte des pistes déjà remesurées, et ne dit pas si la disquette ou le lecteur est en cause : lisez l'erreur de gw dans le journal. |
| `… (relu par le lecteur …, pas par le lecteur cible …)` à la fin d'un verdict | L'écriture était destinée à un lecteur cible, choisi dans l'onglet « Écriture » : le contrôle a relu avec le lecteur qui écrit, et les pistes faibles pour lui ont été réécrites comme d'habitude. Il ne juge pas la relecture par le lecteur cible, qui reste le juge final (voir [Écrire pour un lecteur cible](Écriture#écrire-pour-un-lecteur-cible)). |

### Dans l'onglet « Qualité & alignement »

- La carte de résultat affiche le verdict à droite : « COPIE SAINE » avec l'icône ✓ si aucune piste ne reste faible, sinon « n PISTE(S) FAIBLE(S) » avec l'icône ! ou ✗, et le détail du verdict. À gauche, le score moyen, son niveau, et « Contrôle après écriture : sur … piste(s) lisible(s) », complété par « … illisible(s) non comptée(s) » s'il y en a. Voir [À l'écran](Qualité-et-alignement#à-lécran).
- Pendant le contrôle, l'onglet est affiché dès le début de la relecture : la carte garde le résultat précédent en gris, avec la pastille « CONTRÔLE EN COURS » et l'étape en cours, et le tableau se remplit au fur et à mesure ; un contrôle interrompu laisse la carte « PÉRIMÉ ».
- Une ligne orange apparaît si une piste se relit avec une zone instable : voir [Zones instables sur la copie](#zones-instables-sur-la-copie).
- Le tableau donne la dernière mesure de chaque piste contrôlée. Dans la colonne « État », `(réécrite x1)` signale une piste réécrite une fois par le contrôle. Une piste que le contrôle n'a pas réécrite porte `(essais x2)` si gw a dû la réécrire deux fois pendant l'écriture.
- Deux états s'ajoutent à ceux de l'onglet : ABSENTE (piste manquante dans la relecture) et NON JUGÉE (voir [Zones instables sur la copie](#zones-instables-sur-la-copie)). La colonne « vs réf » reste à « - ». Les autres colonnes sont décrites dans [Qualité et alignement](Qualité-et-alignement#à-lécran).

## Pistes faibles

Une piste est **faible** quand elle est À SURVEILLER, CRITIQUE, ILLISIBLE ou ABSENTE. Quatre mesures en décident : les erreurs, les trous de signal, la stabilité d'un tour à l'autre et le [jitter](Glossaire), avec les seuils de l'onglet Qualité (voir [États et seuils](Qualité-et-alignement#états-et-seuils)). Les erreurs ne comptent pas le raccord d'écriture que gw laisse près de l'index : une copie saine ne fait donc pas réécrire de pistes à cause de lui. Depuis la 12.10, elles ne comptent pas non plus les intervalles hors classe présents à la même position dans tous les tours relus : raccord d'écriture d'une longue piste, qui tombe là où l'image le place, souvent loin de l'index, ou protection à intervalles fixes. Comptés comme erreurs, ils faisaient réécrire pour rien 20 à 30 pistes par disquette long track. Le journal en donne le nombre, les trous restent comptés, et un petit défaut fixe du support à la même position passe aussi : une réécriture ne le corrigerait pas davantage. Ce retrait s'arrête à 6 intervalles par tour : une piste qui en a plus, par une écriture ratée ou un défaut du support, n'en voit aucun retiré et est jugée sur toutes ses erreurs, comme en 12.9 ; faible, elle est réécrite. Une erreur d'écriture systématique se reproduit en effet à la même position d'un tour à l'autre, et ce retrait la masquait. Le journal cite ces pistes : `Contrôle après écriture : … piste(s) avec plus de 6 intervalles hors classe reproductibles par tour, tous comptés comme erreurs (au-delà d'un raccord d'écriture ou d'une protection : défaut du support ou écriture à revoir) : ….` (voir [Analyse d'une piste](Qualité-et-alignement#analyse-dune-piste)). Une zone instable relue sur la copie, alors que la source n'en contient pas, rend aussi la piste au moins À SURVEILLER.

Deux sortes de pistes sont traitées à part. Les premières sont les [pistes non reproductibles, déjà critiques ou déjà hors norme](#pistes-non-reproductibles-ou-déjà-critiques) d'une source en flux. Les secondes sont les pistes à [zone instable non jugée](#zones-instables-sur-la-copie).

**Le réglage du jitter compte.** Le contrôle applique les seuils réglés par la carte « Régler le jitter » de l'Accueil (voir [Régler le jitter](Qualité-et-alignement#régler-le-jitter)). Avec « Strict (90 / 180 ns) », une piste à 100 ns de jitter, SAINE en Standard si ses autres critères sont bons, devient À SURVEILLER et elle est réécrite. Un réglage plus strict fait donc réécrire davantage de pistes, et la disquette reçoit davantage d'écritures.

**L'asymétrie ne déclenche pas de réécriture.** Une piste SAINE dont la case « Asym. » est orange n'est pas réécrite. L'asymétrie traduit un biais systématique, qu'une réécriture avec la même précompensation reproduirait : elle userait la disquette sans gain. Voir [Asymétrie](Qualité-et-alignement#asymétrie).

## Si des pistes restent faibles

Repérez d'abord les pistes concernées dans le tableau de « Qualité & alignement » : les cases orange ou rouges désignent le critère en cause.

| Situation | Que faire |
|---|---|
| Quelques pistes faibles, le reste sain. | Disquette usée à cet endroit, ou d'un autre type que celle de la calibration : le contrôle ne les distingue pas. Recopiez l'image sur une autre disquette, ou relancez avec davantage de passes (10 au plus). Pour réécrire ces seules pistes, saisissez-les dans le champ « Pistes : » de l'onglet « Écriture » (par exemple `c=78:h=0`), puis cliquez sur « ÉCRIRE LA DISQUETTE ». |
| Vous venez de calibrer sur cette même disquette, sans disquette sacrifiée, et les pistes faibles tombent sur les cylindres de test (0, 10, 20... et le dernier en test standard, tous en test fin). C'est le cas, par exemple, si l'avertissement s'est validé seul après 120 s en écriture sans surveillance. | La calibration a écrit son motif plusieurs fois sur ces cylindres, ce qui fatigue une disquette ancienne. Recopiez l'image sur une autre disquette : la calibration complète est enregistrée et ne sera pas refaite. La prochaine fois, calibrez sur une disquette sacrifiée : voir [Précompensation et calibration](Précompensation-et-calibration). |
| Les mêmes pistes faibles sur plusieurs disquettes. | Le lecteur est plus probablement en cause. Nettoyez ses têtes, puis vérifiez-le dans [Qualité et alignement](Qualité-et-alignement) avec une [disquette pressée](Glossaire) en bon état. |
| Les pistes faibles se regroupent sur les derniers cylindres. | C'est là que la précompensation compte le plus. Refaites une calibration en « Test fin : tous les cylindres » sur une disquette sacrifiée : bouton « Calibrer » de l'onglet « Écriture », « Écriture lente » cochée si vous écrivez en écriture lente ou si vous restaurez. Une calibration complète à jour n'est jamais refaite d'elle-même. |
| Une image de jeu protégé. | Certaines protections contiennent volontairement des zones instables. Pour une image SCP, le contrôle les met à part sans les réécrire ; pour un IPF, un HFE v3 ou un EDSK, il ne les juge pas. Une telle piste qui dépasse en plus un seuil reste faible, ce qui peut être normal. D'autres protections, comme Copylock, donnent une piste déjà hors norme par ses erreurs : dans une image SCP, elle est mise à part, sans réécriture. Seul un essai sur la machine d'origine dira si la protection fonctionne. |
| Des pistes « À SURVEILLER (zone instable) » sur la copie d'une image sans protection. | La zone vient de la disquette écrite, fatiguée ou abîmée à cet endroit. Si ces pistes restent faibles après les passes, recopiez l'image sur une autre disquette. Plusieurs cylindres voisins touchés sur une même face évoquent une rayure ou une usure. |

## En cas de problème

| Situation | Que faire |
|---|---|
| `Contrôle de toutes les pistes non applicable (…) : l'analyse de flux est calibrée pour le MFM double densité. Écriture sans contrôle.` | Comportement normal pour une image haute densité ou GCR, une image ou un format FM (`image FM .ssd`, `format FM …`) ou à piste 0 en FM (`piste 0 en FM, format …`), ou avec « Secteurs durs (--hard-sectors) » ou « TG43 lecteur 8 pouces (--gen-tg43) ». La raison figure entre parenthèses. Voir [Codage de l'image](Formats-et-limites#codage-de-limage). |
| `Plus de la moitié des pistes sont faibles (…/…) : format non MFM, disquette inadaptée ou lecteur en défaut. Aucune réécriture automatique.` | Vérifiez le format choisi, essayez une autre disquette et testez le lecteur dans « Qualité & alignement ». Pour une image hors MFM que l'application ne reconnaît pas (lecteur 8 pouces sans l'option TG43, flux SCP en GCR ou en FM, HFE dont l'en-tête ne donne pas le codage), décochez « Contrôler toutes les pistes ». |
| `Contrôle après écriture interrompu.` | Clic sur « Arrêter », erreur de gw, effacement refusé avant l'écriture (`ERREUR : l'effacement a échoué …`), écriture que gw a arrêtée sans code d'erreur (disquette protégée en écriture, par exemple) ou fichier de relecture manquant. Lisez le journal juste au-dessus, corrigez la cause, puis relancez l'écriture. |
| `Contrôle après écriture : … intervalle(s) hors classe reproductibles d'un tour à l'autre à la même position, sur … piste(s), non compté(s) : raccord d'écriture d'une longue piste ou protection.` | Information : ces intervalles reviennent à la même position dans tous les tours relus et ne sont pas comptés comme erreurs, jusqu'à 6 par tour. Rien à faire ; un petit défaut fixe du support à la même position y passe aussi, qu'une réécriture ne corrigerait pas davantage. Voir [Pistes faibles](#pistes-faibles). |
| `Contrôle après écriture : … piste(s) avec plus de 6 intervalles hors classe reproductibles par tour, tous comptés comme erreurs (au-delà d'un raccord d'écriture ou d'une protection : défaut du support ou écriture à revoir) : ….` | Ces pistes ont plus d'intervalles hors classe à la même position qu'un raccord d'écriture ou une protection courante n'en laisse : écriture ratée ou défaut du support, le plus souvent. Ils sont tous comptés comme erreurs, comme en 12.9, et une piste faible est réécrite. Si elle le reste après les réécritures, essayez une autre disquette. Une piste déjà hors norme dans l'image ou l'original, protection comme Copylock, n'est ni réécrite ni comptée (voir [Pistes non reproductibles ou déjà critiques](#pistes-non-reproductibles-ou-déjà-critiques)). Voir [Pistes faibles](#pistes-faibles). |
| `Contrôle après écriture : module d'analyse SCP indisponible, contrôle ignoré.` | Le module d'analyse de flux n'a pas pu être compilé au démarrage. Voir [Dépannage](Dépannage). |
| `Écriture annulée : image protégée non écrite.` | Vous avez cliqué sur « Fermer » dans la fenêtre « Protection contre la copie », avant l'écriture d'une image SCP à bits faibles. Rien n'a été écrit. Voir [Écriture lente](Écriture-lente). |
| Le verdict a disparu de l'onglet « Écriture » | Normal : il est retiré dès qu'une disquette est écrite ou effacée sans contrôle, ou qu'une autre opération affiche son avancement. Le résultat de la carte de « Qualité & alignement » est alors marqué « PÉRIMÉ ». |

Pour les autres messages, voir [Dépannage](Dépannage).

## Détails techniques

### Déroulement

1. **Relecture.** Le contrôle relit en flux sur trois tours (`gw read --revs=3`) les pistes que gw a réellement écrites. Une piste vide de l'image, seulement effacée, n'est pas contrôlée. Faute de pistes écrites connues, il prend les pistes de l'image, ou à défaut tous ses cylindres sur les deux têtes (80 si leur nombre est inconnu). Un champ « Pistes : » avec `c=` ou `h=` limite le contrôle à ses pistes, à chacune de ces étapes ; s'il ne retient aucune piste de l'image, le contrôle s'arrête sans verdict : « Contrôle après écriture : aucune piste de l'image dans le champ Pistes (« … ») : rien à relire (…). ». Il utilise le lecteur et le port mémorisés au clic, ainsi que les options flippy (`--reverse`), densel et fake index de l'onglet « Écriture ».
2. **Classement.** Chaque piste est classée avec les critères de l'onglet Qualité et les seuils de jitter réglés dans l'Accueil. Les intervalles hors classe qui reviennent à la même position dans tous les tours ne sont pas comptés comme erreurs, jusqu'à 6 par tour, avec la ligne `Contrôle après écriture : … intervalle(s) hors classe reproductibles d'un tour à l'autre à la même position, sur … piste(s), non compté(s) : …`. Au-delà, la piste compte toutes ses erreurs, avec la ligne `Contrôle après écriture : … piste(s) avec plus de 6 intervalles hors classe reproductibles par tour, tous comptés comme erreurs (…) : ….`. Une zone instable est ensuite jugée d'après la source.
3. **Réécriture.** Seules les pistes faibles sont réécrites, puis remesurées. En double densité, chaque commande de réécriture suit un `gw erase --hfreq` de ses seules pistes, même case « Effacer avant d'écrire » décochée. Cet effacement reprend le lecteur et les éléments du champ « Pistes : » de l'écriture. gw réécrit ensuite sans `--pre-erase`. Avec l'option `--densel`, que `gw erase` ne règle pas, les réécritures gardent le pré-effacement (`--pre-erase`). Les commandes regroupent les cylindres dont les deux faces sont faibles (`h=0-1`), puis la face 0 seule, puis la face 1 seule. En [écriture lente](Écriture-lente), chaque tête a sa commande et sa précompensation. Les autres options d'écriture sont reprises telles quelles, ainsi que les éléments `step`, `h0.off`, `h1.off` et `hswap` du champ « Pistes : ». Le lecteur vient de travailler : aucune réécriture n'est précédée d'un préchauffage.
4. **Répétition.** L'opération se répète tant qu'il reste des pistes faibles, au plus le nombre de « Passes de réécriture : », valeur enregistrée dans la [configuration](Configuration-et-fichiers).

Au lancement, une mesure continue de l'onglet « Qualité & alignement » est arrêtée : elle écraserait le résultat. Les relectures vont dans `%TEMP%\GreaseweazleGUI\check-r<passe>-<n>.scp`, un fichier par commande. La passe 0 est la relecture initiale. Le journal tronque les listes de pistes après 24 entrées (`... (+N)`).

### Pistes non reproductibles ou déjà critiques

gw n'écrit que le premier tour d'un flux (SCP ou KryoFlux) : une zone à bits faibles, qui change d'un tour à l'autre, se retrouve figée sur la copie. Une piste déjà critique, ou déjà hors norme par ses erreurs, est recopiée telle quelle. Réécrire ces pistes userait la disquette sans résultat. Le contrôle les met donc à part dans deux cas.

**Écriture d'une image SCP**, depuis l'onglet « Écriture » ou la Bibliothèque. L'application analyse d'abord l'image (barre d'état : « Analyse de l'image flux... ») et réutilise la dernière analyse si le fichier n'a pas changé.

- Les pistes à zone instable sont non reproductibles ; leur détection suppose une image enregistrée sur plusieurs tours. Le journal les liste (`Image flux : … piste(s) changent d'un tour à l'autre (…) : …`), puis la fenêtre « Protection contre la copie » demande confirmation : il faut cocher « La disquette du lecteur … n'est pas une disquette d'origine », puis cliquer sur « Écrire quand même ». Voir [Écriture lente](Écriture-lente).
- Les pistes déjà critiques ou illisibles dans l'image, jugées aux seuils de jitter Standard, sont seulement signalées : `Image flux : … piste(s) déjà critique(s) ou illisible(s) dans l'image (…) : piste non formatée, protection ou défaut de l'original. gw en écrit le premier tour tel quel : ces pistes ne sont ni réécrites ni comptées par le contrôle.`
- Les pistes **déjà hors norme** ont plus de 2 erreurs par tour dans l'image, sans être critiques ni instables : protection comme Copylock, ou défaut d'origine. Elles sont mises à part de la même façon, sans ligne au journal avant l'écriture.

**Restauration en copie exacte du flux** : la même règle s'applique aux pistes non reproductibles, déjà critiques ou déjà hors norme de l'original. Voir [Restaurer une disquette](Restaurer-une-disquette).

Une piste de cette liste qui se relit SAINE et stable est comptée normalement. Si elle n'est pas SAINE à la relecture, ou si elle s'y relit avec une zone instable, elle n'est ni réécrite, ni comptée parmi les pistes saines, ni prise en compte par le garde-fou. La ligne « Contrôle complet » ne la classe alors dans aucune catégorie, et le tableau garde son état mesuré. Une écriture ratée sur une telle piste n'est donc pas détectée : seul un essai sur la machine d'origine peut le révéler. À la première relecture, le journal annonce celles qui ne sont pas SAINES, sur deux lignes distinctes. Le verdict les nomme à part (numéros d'exemple, 160 pistes contrôlées) :

```
Contrôle : 1 piste(s) non reproductible(s) ou déjà critique(s) dans la source, non comptée(s) : 79.1
Contrôle : 1 piste(s) déjà hors norme dans l'original, non réécrite(s) : 0.1
…
CONTRÔLE APRÈS ÉCRITURE : 158/160 pistes saines, 1 piste(s) non reproductible(s) ou déjà critique(s) non comptée(s) : 79.1, 1 piste(s) déjà hors norme dans l'original non comptée(s) : 0.1
```

La carte affiche « COPIE SAINE » si toutes les autres pistes sont saines. En restauration, l'étape « Contrôler toutes les pistes » affiche alors « 158/160 pistes saines ».

### Zones instables sur la copie

Le contrôle repère les zones instables avec la règle de l'onglet Qualité (voir [Zones instables](Qualité-et-alignement#zones-instables)), puis juge chaque zone d'après la source écrite.

**La règle : une zone instable sur la copie d'une source qui n'en contient pas est un défaut de la copie.** gw écrit une seule version de chaque piste. Si la source ne porte aucune zone instable à cette piste, la zone vient de la disquette écrite : support fatigué ou défaut localisé. La piste devient au moins À SURVEILLER, donc faible, et elle est réécrite. Après chaque relecture, tant que des pistes restent instables, le journal l'annonce : `Contrôle : zone instable d'un tour à l'autre sur la copie, piste(s) … : la source n'en contient pas, défaut probable du support. Ces pistes sont traitées comme faibles.`

**Les cas non jugés.** Quand l'application ne peut pas savoir si la zone vient de la source, une piste SAINE par ailleurs s'affiche `NON JUGÉE (zone instable)`, sur fond vert-jaune. Elle n'est ni réécrite ni comptée parmi les pistes saines. Si elle dépasse en plus un seuil, elle reste faible et elle est réécrite. Le journal annonce ces pistes à la première relecture : `Contrôle : zone instable sur … piste(s) non jugée(s) (…) : la source peut en contenir (protection) sans que l'application puisse le vérifier. Ni réécrites ni comptées comme saines.`

| Source | Zone instable relue sur la copie |
|---|---|
| Image secteur (ADF, IMG, ST...), HFE v1 ou v2, piste stable d'une image SCP analysée ou de l'original lu en flux | Défaut de la copie : piste faible, réécrite. |
| Piste instable, déjà critique ou déjà hors norme d'une image SCP ou de l'original | Mise à part (section précédente). |
| IPF, HFE v3, EDSK | Non jugée. Ces formats décrivent leurs zones faibles ; gw écrit volontairement chacune comme une zone sans flux, avec une transition toutes les 32 cellules, et la protection est reproduite. L'application ne cherche pas où sont ces zones. Un HFE ou un DSK à l'en-tête illisible est traité de même, par prudence. |
| Flux .raw, .kf, .a2r ou .ctr | Non jugée : ces flux ne sont pas analysés avant l'écriture. |
| Image SCP dont l'analyse a échoué | Non jugée, pour toutes les pistes. |
| Piste de l'image SCP ou de l'original dont la stabilité n'a pas pu être mesurée (un seul tour, par exemple), ou dont les blocs instables ne forment pas une zone instable : 2 blocs seulement (raccord d'écriture ou courte protection possible), ou plus du quart de la piste | Non jugée. |

Quand aucune piste ne reste faible, le verdict cite les pistes non jugées à part et la carte affiche « COPIE SAINE », par exemple pour un IPF : `CONTRÔLE APRÈS ÉCRITURE : 159/160 pistes saines, 1 piste(s) à zone instable non jugée(s) : 0.0`. En restauration, seul le cas de la dernière ligne du tableau s'applique, aux pistes de l'original. L'étape « Contrôler toutes les pistes » n'affiche alors que le décompte, par exemple « 159/160 pistes saines ».

**La ligne orange** de « Qualité & alignement » résume les zones instables d'après la dernière mesure de chaque piste. Chaque contrôle la met à jour ; elle disparaît quand plus aucune piste n'est instable. Elle réunit jusqu'à quatre parties, séparées par « | » :

- `Zone instable sur la copie, défaut probable du support (la source n'en contient pas) : …` : pistes faibles, réécrites ;
- `Zone instable de la source (protection probable, non reproductible) : …` : pistes instables dans la source, ni réécrites ni comptées ;
- `Zone instable sur une piste déjà critique dans la source : …` : pistes critiques ou déjà hors norme dans la source, ni réécrites ni comptées ;
- `Zone instable non jugée (la source peut contenir une protection) : …` : les cas non jugés.

**Exemple : une copie de Workbench instable sur quatre cylindres voisins.** L'ADF, sans protection, est écrit en écriture lente. Pendant l'écriture de la tête 1, gw a déjà dû réécrire plusieurs pistes de la zone, premier indice d'un support fatigué. Les numéros de pistes sont un exemple.

```
Pistes ayant nécessité de nouveaux essais : 58.1 (x3), 59.1 (x3), 60.1 (x2)
Contrôle : zone instable d'un tour à l'autre sur la copie, piste(s) 58.1, 59.1, 60.1, 61.1 : la source n'en contient pas, défaut probable du support. Ces pistes sont traitées comme faibles.
Contrôle complet : 160 piste(s) mesurée(s), 156 saine(s), 4 à surveiller : 58.1, 59.1, 60.1, 61.1, 0 critique(s) ou illisible(s).
Réécriture des pistes faibles, passe 1/3 : 58.1, 59.1, 60.1, 61.1
Remesure après réécriture 1/3 : 4 piste(s), 4 saine(s), 0 à surveiller, 0 critique(s) ou illisible(s).
CONTRÔLE APRÈS ÉCRITURE : 160/160 pistes saines, après réécriture de 4 piste(s) en 1 passe(s)
```

Un ADF ne contient que des secteurs décodés, donc aucune zone instable. Les quatre pistes, saines par leurs autres mesures, sont classées À SURVEILLER et réécrites (`--tracks=c=58-61:h=1`). Elles se relisent ensuite stables : le tableau affiche « SAIN (réécrite x1) » et la ligne orange disparaît.

Si la zone résiste aux trois passes, le verdict devient `… piste(s) encore faible(s) après 3 passe(s) de réécriture : …  ->  autre type de disquette ou usure, non distingués ; essayez une autre disquette`. Le tableau affiche alors « À SURVEILLER (zone instable) (réécrite x3) » : recopiez l'image sur une autre disquette. Le contrôle ne signale pas les cylindres voisins touchés ; une mesure en « Complet (0-79) » dans « Qualité & alignement » le fait.

### Garde-fous

- **Plus de la moitié des pistes faibles** au premier contrôle, quand il porte sur au moins 20 pistes : aucune réécriture n'est lancée. Sous 20 pistes, par exemple une sélection dans le champ « Pistes : », les pistes faibles sont réécrites normalement. Ce décompte garde toujours les seuils de jitter Standard (120 / 250 ns) : un réglage strict fait réécrire davantage de pistes, sans bloquer les réécritures à tort. Il ignore les pistes mises à part et celles qui ne sont faibles que par leur zone instable sur la copie. Le message du journal donne ce décompte ; le verdict compte toutes les pistes faibles.
- **Formats non pris en charge** : voir [Formats et limites](Formats-et-limites). Un lecteur 8 pouces utilisé sans l'option « TG43 lecteur 8 pouces (--gen-tg43) » n'est pas détecté : le contrôle reste actif. Il en va de même d'un flux SCP en FM ou en GCR, ou d'un HFE dont l'en-tête ne donne pas le codage : pour le FM et le GCR, le contrôle n'est bloqué que pour un format FM, GCR ou à piste 0 en FM choisi dans « Format : », ou pour une image FM ou GCR reconnue à son extension ou à son en-tête (voir [Codage de l'image](Formats-et-limites#codage-de-limage)).
- **Échec de l'écriture initiale.** Le contrôle ne suit qu'une écriture réussie. Il ne démarre pas non plus après une écriture que gw arrête sans code d'erreur, par exemple sur une disquette protégée en écriture.
- **Erreur gw pendant une passe de réécriture.** Le contrôle s'arrête avec un verdict qui tient compte des pistes déjà remesurées, et qui se termine par « disquette ou lecteur en défaut, non distingués » : l'erreur de gw, dans le journal, en dit davantage. Les autres pistes de la passe y sont comptées comme faibles ou non remesurées. En double densité, une piste effacée que gw n'a pas réécrite est vierge : elle est comptée illisible, et le journal la cite (`Contrôle après écriture : piste(s) effacée(s) en haute fréquence et non réécrite(s) après l'arrêt de gw : …. Elles sont vierges sur la disquette : réécrivez l'image.`). Un effacement refusé par le Greaseweazle compte comme une erreur de gw : la réécriture qui devait suivre n'est pas lancée.
