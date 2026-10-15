# Contrôle après écriture

## En bref

Le contrôle après écriture joue le rôle d'un relecteur. Une fois la disquette écrite, il repasse sur toutes les pistes, les anneaux de données de chaque face (voir le [Glossaire](Glossaire)), comme un correcteur relit une copie, et mesure la qualité de chacune.

Une piste peut être lisible aujourd'hui mais fragile, ou nettement mauvaise. Le contrôle la juge alors **faible**, la réécrit, elle seule, puis la relit. Il recommence tant qu'il reste des pistes faibles, 3 fois au plus par défaut. À la fin, vous savez, piste par piste, si votre copie est saine.

gw vérifie déjà chaque piste juste après l'avoir écrite : c'est la « vérification gw ». Le contrôle va plus loin. Il mesure la qualité du signal relu, avec les mêmes critères que l'onglet « Qualité & alignement » (voir [Qualité et alignement](Qualité-et-alignement)).

## Pas à pas

**Le plus simple : depuis la Bibliothèque.** Sélectionnez une image et cliquez sur « Écriture lente » : le contrôle est inclus, avec 3 passes de réécriture. Le bouton « Écriture rapide », lui, écrit sans contrôle complet et décoche la case « Contrôler toutes les pistes ».

**La restauration** effectue ce contrôle d'office, sauf en haute densité, avec 5 passes de réécriture au plus. Voir [Restaurer une disquette](Restaurer-une-disquette).

**Depuis l'onglet « Écriture » :**

1. Choisissez l'image et les réglages d'écriture (voir [Écriture](Écriture)).
2. Cochez « Contrôler toutes les pistes ». Cette case est cochée par défaut.
3. Réglez « Passes de réécriture : ». La valeur par défaut est 3, de 0 à 10. À 0, le contrôle signale les pistes faibles sans rien réécrire.
4. Cliquez sur « ÉCRIRE LA DISQUETTE ».
5. Suivez l'avancement sur la ligne d'état, juste sous la ligne « Calibration précomp : » :
   - `Écriture en cours, contrôle de toutes les pistes ensuite.`
   - `Contrôle après écriture : relecture de toutes les pistes...`
   - `Contrôle après écriture : réécriture 1/3 de 3 piste(s) faible(s)...`
   - `Contrôle après écriture : remesure 1/3 de 3 piste(s)...`
6. À la fin, l'onglet « Qualité & alignement » s'ouvre automatiquement et affiche le verdict.

Pour interrompre le contrôle, cliquez sur « Arrêter » dans la barre inférieure.

## Exemple : le journal d'une écriture lente contrôlée

Lecteur A, image `D:\Amiga\Workbench 1.3.adf` (80 cylindres, 2 faces, donc 160 pistes), bouton « Écriture lente » de la Bibliothèque. Une piste se note `cylindre.tête` : `78.0` est le cylindre 78, tête 0. Les numéros de pistes faibles ci-dessous sont un exemple. Les lignes « … » résument la sortie de gw. Le lecteur est ici déjà calibré pour ce type d'image. Sinon, une calibration a lieu avant l'écriture, précédée de la fenêtre d'avertissement « Calibration precomp » : voir [Écriture lente](Écriture-lente).

```
Image sélectionnée : D:\Amiga\Workbench 1.3.adf
Écriture lente : image entière, profil Auto, pré-effacement, effacement des pistes vides, vérification gw, 10 essais, tête 0 puis tête 1, contrôle de toutes les pistes, 3 passes de réécriture.
Écriture lente : 2 commande(s) gw write, tête 0 puis tête 1 ; precomp tête 0 : … ; tête 1 : …
>>> gw write --drive=A --pre-erase --erase-empty --retries=10 --format=amiga.amigados --precomp … --tracks=h=0 "D:\Amiga\Workbench 1.3.adf"
…
T0.0: Erasing Track
T0.0: Writing Track (...)
…
All tracks verified
Écriture : aucune piste n'a nécessité de nouvel essai.
<<< Terminé (code retour : 0, … s, … ligne(s) reçues)
>>> gw write --drive=A --pre-erase --erase-empty --retries=10 --format=amiga.amigados --precomp … --tracks=h=1 "D:\Amiga\Workbench 1.3.adf"
…
Contrôle après écriture : relecture en flux de 160 piste(s) de l'image (3 tours).
>>> gw read --drive=A --revs=3 --tracks=c=0-79:h=0-1 "…\Temp\GreaseweazleGUI\check-r0-0.scp"
…
Contrôle complet : 160 piste(s) mesurée(s), 157 saine(s), 2 à surveiller : 77.1, 79.1, 1 critique(s) ou illisible(s) : 78.0.
Réécriture des pistes faibles, passe 1/3 : 77.1, 78.0, 79.1
>>> gw write --drive=A --pre-erase --erase-empty --retries=10 --format=amiga.amigados --precomp … --tracks=c=78:h=0 "D:\Amiga\Workbench 1.3.adf"
…
>>> gw write --drive=A --pre-erase --erase-empty --retries=10 --format=amiga.amigados --precomp … --tracks=c=77,79:h=1 "D:\Amiga\Workbench 1.3.adf"
…
>>> gw read --drive=A --revs=3 --tracks=c=78:h=0 "…\Temp\GreaseweazleGUI\check-r1-0.scp"
…
>>> gw read --drive=A --revs=3 --tracks=c=77,79:h=1 "…\Temp\GreaseweazleGUI\check-r1-1.scp"
…
Remesure après réécriture 1/3 : 3 piste(s), 3 saine(s), 0 à surveiller, 0 critique(s) ou illisible(s).
CONTRÔLE APRÈS ÉCRITURE : 160/160 pistes saines, après réécriture de 3 piste(s) en 1 passe(s)
```

| Ligne | Signification |
|---|---|
| `Image sélectionnée : …`, `Écriture lente : image entière, …` | L'image choisie dans la Bibliothèque, puis les réglages que le bouton « Écriture lente » applique dans l'onglet « Écriture ». |
| `Écriture lente : 2 commande(s) gw write, …` | Une commande gw par tête, avec la précompensation de chacune : le profil calibré pour cette tête, ou le profil commun s'il n'y en a pas. |
| `gw write … --tracks=h=0` puis `--tracks=h=1` | L'écriture lente écrit toute la tête 0, puis toute la tête 1, chacune avec sa précompensation. Voir [Écriture lente](Écriture-lente). `--drive=A` : le lecteur. `--pre-erase` : chaque piste est effacée juste avant d'être écrite. `--erase-empty` : les pistes vides de l'image sont effacées au lieu d'être sautées. `--retries=10` : gw réécrit une piste jusqu'à 10 fois si sa vérification échoue. `--format=amiga.amigados` : le format de l'image. `--precomp …` : la précompensation de cette tête. |
| `T0.0: Erasing Track`, `T0.0: Writing Track (...)` | gw efface puis écrit la piste 0.0. Après un échec de sa vérification, gw réécrit la piste et ajoute `(Verify Failure: Retry #1)`. |
| `All tracks verified` | gw a vérifié toutes les pistes de cette commande. |
| `Écriture : aucune piste n'a nécessité de nouvel essai.` | Aucune piste n'a dû être réécrite par gw. Dans le cas contraire, la ligne affichée est `Pistes ayant nécessité de nouveaux essais : ` suivie de la liste, par exemple `12.1 (x2)`. |
| `<<< Terminé (code retour : 0, … s, … ligne(s) reçues)` | La commande gw est terminée. Le code 0 indique que gw n'a pas signalé d'erreur. Suivent sa durée et le nombre de lignes affichées par gw. |
| `relecture en flux de 160 piste(s) de l'image (3 tours)` | Le contrôle commence : les 160 pistes écrites sont relues sur trois tours de disque, en flux brut, c'est-à-dire le signal magnétique tel que le lecteur le capte (voir le [Glossaire](Glossaire)). |
| `gw read --revs=3 --tracks=c=0-79:h=0-1 "…check-r0-0.scp"` | `--drive=A` : le même lecteur. `--revs=3` : trois tours. `--tracks=c=0-79:h=0-1` : cylindres 0 à 79, têtes 0 et 1. Le fichier SCP est temporaire. |
| `Contrôle complet : 160 piste(s) mesurée(s), 157 saine(s), …` | Le bilan de la première relecture. 157 pistes sont saines. Deux sont « à surveiller » (77.1 et 79.1) et une est critique (78.0). Ces trois pistes sont faibles. |
| `Réécriture des pistes faibles, passe 1/3 : 77.1, 78.0, 79.1` | Première passe de réécriture sur 3 possibles. Seules les pistes faibles sont visées. |
| `gw write … --tracks=c=78:h=0` et `--tracks=c=77,79:h=1` | Une commande par tête, chacune avec sa précompensation, limitée aux pistes faibles. Le pré-effacement (`--pre-erase`) est toujours actif. |
| `gw read … check-r1-0.scp`, `check-r1-1.scp` | Seules ces pistes sont relues (`r1` : passe 1). |
| `Remesure après réécriture 1/3 : 3 piste(s), 3 saine(s), …` | Les trois pistes réécrites sont maintenant saines. Il ne reste aucune piste faible : le contrôle s'arrête. |
| `CONTRÔLE APRÈS ÉCRITURE : 160/160 pistes saines, après réécriture de 3 piste(s) en 1 passe(s)` | Le verdict final. Il s'affiche aussi sur la ligne d'état et dans l'onglet « Qualité & alignement ». |

Si des pistes restent faibles après la dernière passe, le verdict devient par exemple :

```
CONTRÔLE APRÈS ÉCRITURE : 1 piste(s) encore faible(s) après 3 passe(s) de réécriture : 78.0  ->  support fatigué, réécrire sur une autre disquette
```

Voir plus bas « Si des pistes restent faibles ».

## Exemple : le résultat dans « Qualité & alignement »

À la fin du contrôle, l'onglet « Qualité & alignement » s'ouvre. Il affiche :

- **le bandeau en gros caractères** : le verdict du contrôle, en vert si toutes les pistes sont saines, sinon en orange ou en rouge ;
- **la ligne en dessous** : `Contrôle après écriture : score moyen … (…) sur 160 piste(s) lisible(s)`. Le score mesure la qualité de lecture : plus il est bas, meilleure est la lecture. Il est classé EXCELLENT, BON, MOYEN ou MAUVAIS ;
- **les barres de score**, une par piste contrôlée ;
- **le tableau**, une ligne par piste contrôlée, avec sa dernière mesure :

| Colonne | Contenu |
|---|---|
| Piste | La piste, `cylindre.tête`. |
| État | SAIN, À SURVEILLER, CRITIQUE, ILLISIBLE ou ABSENTE. `(réécrite x1)` signale une piste réécrite une fois par le contrôle. `(essais x2)` signale une piste que gw a dû réécrire deux fois pendant l'écriture. `(zone instable)` signale une zone qui change d'un tour à l'autre à la relecture, sans changer l'état (voir [Qualité et alignement](Qualité-et-alignement)). |
| Erreurs, Trous, Stab, Jitter ns | Les quatre critères qui déterminent l'état, détaillés ci-dessous. |
| Score, Asym., Cell ns | Le score de lecture, l'asymétrie et la durée de cellule mesurée. Voir [Qualité et alignement](Qualité-et-alignement). |
| vs réf | Toujours « - » ici : le contrôle ne compare pas à une référence. |

## Quand une piste est-elle « faible » ?

Chaque piste est relue sur trois tours. Quatre mesures déterminent son état :

- **Erreurs** : en moyenne par tour, les intervalles entre deux transitions qui ne valent ni 2, 3 ou 4 cellules (les seules durées du codage MFM), ni un marqueur de 5 cellules.
- **Trous** : en moyenne par tour, les absences de signal d'au moins 20 µs.
- **Stabilité** (colonne « Stab ») : l'écart entre le tour qui compte le plus de transitions et celui qui en compte le moins.
- **Jitter** : la dispersion, en ns, des intervalles de deux cellules. Plus il est bas, plus le signal est net.

| État | Erreurs par tour | Trous par tour | Stabilité | Jitter (préréglage Standard) |
|---|---|---|---|---|
| SAIN (les quatre conditions) | 3 au plus | 0 | 2 au plus | moins de 120 ns |
| À SURVEILLER (les quatre conditions, sans être SAIN) | 20 au plus | 1 au plus | 10 au plus | moins de 250 ns |
| CRITIQUE (une seule condition suffit) | plus de 20 | plus de 1 | plus de 10 | 250 ns ou plus |

Deux autres états existent :

- **ILLISIBLE** : le flux relu est inexploitable, faute d'assez d'intervalles de deux cellules pour mesurer la piste ;
- **ABSENTE** : la piste manque dans la relecture.

Une piste À SURVEILLER, CRITIQUE, ILLISIBLE ou ABSENTE est **faible** : le contrôle la réécrit. Seule exception : les pistes non reproductibles ou déjà critiques d'une image SCP, ou d'un original restauré en flux, décrites plus bas.

### Seuils de jitter réglables

Les deux seuils de jitter du tableau se règlent dans l'onglet « Accueil », carte « Régler le jitter » : « Standard (120 / 250 ns) » par défaut, « Strict (90 / 180 ns) », « Très strict (70 / 140 ns) » ou valeurs personnalisées. Voir « Régler le jitter » dans [Qualité et alignement](Qualité-et-alignement).

Le contrôle applique le réglage en vigueur au lancement de l'écriture pour choisir les pistes à réécrire. Avec un réglage plus strict, une piste à 100 ns de jitter, SAINE en Standard si ses autres critères sont bons, devient À SURVEILLER en « Strict » : elle est réécrite. Plus de pistes sont donc réécrites, dans la limite des « Passes de réécriture : », et la disquette reçoit davantage d'écritures.

Le garde-fou « plus de la moitié des pistes faibles » (voir « Garde-fous ») reste calculé avec les seuils Standard : un réglage strict fait réécrire davantage de pistes, mais ne bloque pas les réécritures à tort.

### L'asymétrie ne déclenche pas de réécriture

L'asymétrie (colonne « Asym. ») et le score ne font pas partie des critères : une piste SAINE dont l'asymétrie est moyenne (case orange) n'est pas réécrite. L'asymétrie traduit un biais systématique, sans signe, qui dépend aussi du contenu de la piste et du lecteur qui la relit : une réécriture avec la même précompensation reproduirait le même biais et userait la disquette sans gain attendu. Le jitter, lui, mesure la part aléatoire du signal, qu'une réécriture peut corriger. Explication complète et conseils : « Asymétrie » dans [Qualité et alignement](Qualité-et-alignement), et la section « Asymétrie et précompensation » de [Précompensation et calibration](Précompensation-et-calibration).

## Si des pistes restent faibles

1. **Identifiez les pistes concernées et la cause.** Dans le tableau de « Qualité & alignement », les colonnes en orange ou en rouge indiquent le critère en cause.
2. **Quelques pistes sur une disquette, le reste sain.** La disquette est probablement usée à cet endroit : c'est le sens du conseil « support fatigué, réécrire sur une autre disquette ». Recopiez l'image sur une autre disquette. Vous pouvez aussi relancer avec davantage de « Passes de réécriture : » (10 au plus). Autre possibilité : réécrire seulement ces pistes. Dans l'onglet « Écriture », saisissez-les dans le champ « Pistes : », par exemple `c=78:h=0`, puis cliquez sur « ÉCRIRE LA DISQUETTE ». Le contrôle ne porte alors que sur elles.
3. **La calibration vient d'être faite sur cette même disquette.** C'est le cas si vous avez cliqué sur « Lancer la calibration » sans cocher la case de la disquette sacrifiée, ou si l'avertissement s'est validé seul au bout de 120 s (journal : `Calibration : avertissement validé automatiquement après 120 s sans réponse.`). La calibration a écrit son motif de test plusieurs fois sur les mêmes cylindres de test, ce qui peut avoir fatigué une disquette ancienne. Si les pistes faibles tombent sur ces cylindres (test standard : 0, 10, 20... 70 et le dernier ; test fin, imposé par la restauration : tous), recopiez l'image sur une autre disquette. La calibration étant enregistrée, elle ne sera pas refaite. Lors d'une prochaine calibration, cochez la case « J'ai inséré une disquette sacrifiée ... » de l'avertissement pour calibrer sur une disquette sans valeur.
4. **Les mêmes pistes faibles sur plusieurs disquettes.** Le lecteur est plus probablement en cause. Nettoyez ses têtes. Vérifiez-le dans « Qualité & alignement » avec une disquette en bon état, de préférence une disquette pressée d'origine.
5. **Les pistes faibles se regroupent sur les derniers cylindres.** C'est là que la précompensation compte le plus. Refaites une calibration en « Test fin : tous les cylindres », sur une disquette sacrifiée : bouton « Calibrer » de l'onglet « Écriture », « Écriture lente » cochée si vous écrivez en écriture lente ou si vous restaurez. Une calibration à jour n'est refaite d'elle-même ni par les boutons de la Bibliothèque ni par la restauration, qui ne refait jamais une calibration existante : c'est à vous de la relancer. Voir [Précompensation et calibration](Précompensation-et-calibration).
6. **Une image de jeu protégé.** Certaines protections contiennent volontairement des pistes instables, dites à bits faibles. Pour une image SCP, l'application les repère avant l'écriture et le contrôle ne les réécrit pas : voir « Pistes non reproductibles ou déjà critiques » plus bas. Pour une autre image (IPF par exemple), aucune analyse préalable n'a lieu : ces pistes peuvent rester signalées faibles, ce qui est normal, et le nombre de passes limite alors les réécritures inutiles. Le test déterminant reste la machine d'origine.

## En cas de problème

| Message affiché | Cause | Que faire |
|---|---|---|
| `Contrôle de toutes les pistes non applicable (…) : l'analyse de flux est calibrée pour le MFM double densité. Écriture sans contrôle.` | Image haute densité, format GCR (Commodore, Apple, Mac), secteurs durs ou TG43. | Comportement normal : l'écriture a lieu, sans contrôle. Voir [Formats et limites](Formats-et-limites). |
| `Plus de la moitié des pistes sont faibles (…/…) : format non MFM, disquette inadaptée ou lecteur en défaut. Aucune réécriture automatique.` | Un tel nombre de pistes faibles ne s'explique pas par une usure locale : le format, la disquette ou le lecteur ne conviennent pas. | Vérifiez le format choisi. Essayez une autre disquette. Testez le lecteur dans « Qualité & alignement ». |
| `Contrôle après écriture : module d'analyse SCP indisponible, contrôle ignoré.` | Le module d'analyse de flux n'a pas pu être compilé au démarrage. | Voir [Dépannage](Dépannage). |
| `Contrôle après écriture interrompu.` | Clic sur « Arrêter », erreur de gw pendant l'écriture ou la relecture, ou fichier de relecture manquant. | Lisez le journal juste au-dessus. Corrigez la cause (disquette protégée, lecteur), puis relancez l'écriture. |
| `CONTRÔLE APRÈS ÉCRITURE interrompu par une erreur gw à la passe …` | gw a échoué pendant une passe de réécriture. | Le verdict tient compte des pistes déjà remesurées. Lisez l'erreur de gw dans le journal. |
| `CONTRÔLE APRÈS ÉCRITURE : …/… piste(s) faible(s) : …  (réécriture automatique désactivée)` | « Passes de réécriture : » vaut 0. | Indiquez une valeur de 1 à 10 pour que les pistes faibles soient réécrites. |
| `Contrôle : … piste(s) non reproductible(s) ou déjà critique(s) dans la source, non comptée(s) : …` | Image SCP ou restauration en flux : ces pistes sont déjà critiques ou à zone instable dans la source. | Comportement normal : elles ne sont ni réécrites ni comptées. Voir « Pistes non reproductibles ou déjà critiques ». |
| `Écriture annulée : image protégée non écrite.` | Réponse « Non » dans la fenêtre « Protection contre la copie », avant l'écriture d'une image SCP à bits faibles. | Rien n'a été écrit. Voir [Écriture lente](Écriture-lente). |

Pour les autres messages, voir [Dépannage](Dépannage).

## Détails techniques

### Déroulement

1. **Relecture.** Les pistes que gw a réellement écrites sont relues en flux, sur trois tours (`gw read --revs=3`). La relecture utilise le lecteur et le port mémorisés au clic, ainsi que les options de lecteur de l'onglet « Écriture » : flippy (`--reverse`), densel et fake index. Une piste vide de l'image, seulement effacée, n'est pas contrôlée : gw n'affiche pas de ligne `Writing Track` pour elle. Si le champ « Pistes : » est rempli, seules ces pistes sont concernées. À défaut de pistes écrites connues, le contrôle prend les pistes de l'image, ou à défaut tous ses cylindres (80 si leur nombre est inconnu) sur les deux têtes.
2. **Classement.** Chaque piste est classée avec les critères de l'onglet [Qualité et alignement](Qualité-et-alignement) : erreurs hors classe, trous de signal, stabilité entre tours et jitter. Les seuils sont ceux du tableau plus haut, avec les seuils de jitter réglés dans l'Accueil. Une piste À SURVEILLER, CRITIQUE, illisible ou absente de la relecture est faible, sauf si elle est mise à part comme non reproductible ou déjà critique (voir plus bas).
3. **Réécriture.** Les pistes faibles, et elles seules, sont réécrites avec pré-effacement, puis seules remesurées. Les commandes visent exactement ces pistes :
   - les cylindres dont les deux faces sont faibles, en `h=0-1` ;
   - puis la face 0 seule, puis la face 1 seule.

   En [écriture lente](Écriture-lente), chaque tête est réécrite par sa propre commande, avec sa précompensation. Les éléments `step`, `h0.off`, `h1.off` et `hswap` du champ « Pistes : » sont conservés dans les réécritures et les relectures, pour viser les mêmes pistes physiques. Les autres options d'écriture sont reprises telles quelles : nombre d'essais (`--retries`), format, précompensation.
4. **Répétition.** L'opération se répète tant qu'il reste des pistes faibles, au plus le nombre de « Passes de réécriture : ». La valeur par défaut est 3, de 0 à 10, et elle est enregistrée dans la configuration. À 0, le contrôle signale les pistes faibles sans rien réécrire.

Au lancement, une mesure continue de l'onglet « Qualité & alignement » est arrêtée : elle écraserait le résultat du contrôle. Les relectures sont enregistrées dans `%TEMP%\GreaseweazleGUI\check-r<passe>-<n>.scp`, un fichier par commande. La passe 0 est la relecture initiale.

### Résultat

Le journal détaille chaque passe. Les listes de pistes y sont tronquées après 24 entrées, sous la forme `... (+N)`. À la fin, l'onglet « Qualité & alignement » affiche l'état final de chaque piste et le verdict :

- toutes les pistes saines, éventuellement après réécriture ;
- pistes encore faibles : support fatigué, à recopier sur une autre disquette.

Chaque piste porte le nombre de réécritures faites par le contrôle ou, à défaut, le nombre de nouveaux essais de gw pendant l'écriture. Hors image SCP et restauration en flux, une piste volontairement instable, comme une protection à bits faibles, peut rester signalée faible : le nombre de passes borne alors les réécritures inutiles.

Pendant une restauration, le contrôle n'ouvre pas l'onglet « Qualité & alignement ». Son bilan s'affiche à l'étape « Contrôler toutes les pistes », par exemple « 160/160 pistes saines » ou « 1 piste(s) faible(s) : 78.0 ».

### Pistes non reproductibles ou déjà critiques

Une copie ne peut pas reproduire certaines pistes : gw n'écrit que le premier tour d'un flux, et une zone à bits faibles, qui change d'un tour à l'autre, se retrouve figée. Réécrire ces pistes userait la disquette sans résultat. Le contrôle les met donc à part dans deux cas.

**Écriture d'une image SCP** (bouton « ÉCRIRE LA DISQUETTE » de l'onglet « Écriture », ou boutons de la Bibliothèque) :

1. Avant l'écriture, l'application analyse l'image ; la barre d'état affiche « Analyse de l'image flux... ». La dernière analyse est réutilisée pour le même fichier, inchangé.
2. Les pistes à zone instable (voir « Zones instables » dans [Qualité et alignement](Qualité-et-alignement)) sont non reproductibles. Leur détection suppose une image enregistrée sur plusieurs tours. Le journal les liste (`Image flux : <n> piste(s) changent d'un tour à l'autre (<pistes>) : ...`), puis la fenêtre « Protection contre la copie » demande confirmation, « Non » par défaut : voir [Écriture lente](Écriture-lente).
3. Les autres pistes déjà critiques ou illisibles dans l'image, jugées avec les seuils de jitter Standard, sont seulement signalées : `Image flux : <n> piste(s) déjà critique(s) ou illisible(s) dans l'image (<pistes>) : piste non formatée, protection ou défaut de l'original. gw en écrit le premier tour tel quel : ces pistes ne sont ni réécrites ni comptées par le contrôle.`

**Restauration en copie exacte du flux** : la même règle s'applique aux pistes non reproductibles ou déjà critiques de l'original. Voir [Restaurer une disquette](Restaurer-une-disquette).

Pendant le contrôle, une piste de cette liste qui n'est pas SAINE à la relecture n'est **ni réécrite ni comptée parmi les pistes saines**. Elle ne compte pas non plus parmi les pistes faibles du garde-fou « plus de la moitié ». Le journal l'annonce dès la première relecture, avant la ligne « Contrôle complet » qui ne la classe dans aucune catégorie :

```
Contrôle : 2 piste(s) non reproductible(s) ou déjà critique(s) dans la source, non comptée(s) : 0.0, 79.1
```

Le verdict compte toutes les pistes contrôlées, mais seulement les pistes saines au numérateur, et nomme les pistes mises à part. Par exemple, avec 160 pistes contrôlées et deux pistes mises à part :

```
CONTRÔLE APRÈS ÉCRITURE : 158/160 pistes saines, 2 piste(s) non reproductible(s) ou déjà critique(s) non comptée(s) : 0.0, 79.1
```

Les numéros de pistes sont un exemple. Le bandeau est vert si toutes les autres pistes sont saines ; en restauration, l'étape « Contrôler toutes les pistes » affiche alors « 158/160 pistes saines ». Dans le tableau de « Qualité & alignement », ces pistes gardent leur état mesuré. Une piste de la liste qui se relit SAINE est comptée normalement.

### Garde-fous

- **Plus de la moitié des pistes faibles** au premier contrôle, quand celui-ci porte sur au moins 20 pistes : aucune réécriture n'est lancée. C'est le signe d'un format non MFM, d'une disquette inadaptée ou d'un lecteur en défaut. En deçà de 20 pistes contrôlées, par exemple une sélection réduite dans le champ « Pistes : », les pistes faibles sont réécrites normalement. Ce garde-fou est toujours calculé avec les seuils de jitter Standard (120 / 250 ns), quel que soit le réglage de l'Accueil : il ne compte que les pistes faibles qui le seraient aussi en Standard, et le message indique ce nombre. Les pistes mises à part comme non reproductibles ou déjà critiques n'y sont pas comptées comme faibles.
- **Formats non pris en charge.** L'analyse de flux est calibrée pour le MFM double densité. Le contrôle est désactivé, avec un message, pour :
  - les images haute densité : format gw à 500 ou 1 000 kbit/s comme `_hd`, `.1440` ou `raw.500`, format implicite d'un HDM, XDF, FDI, DIM, DCP, D2M ou D4M, ADF HD, IMD à 500 kbit/s, image secteur brute d'au moins 1 200 000 octets, IPF ou HFE à cellule courte, flux SCP haute densité ;
  - les formats GCR : Commodore 1541 et 1571, Apple II, Mac, et les images D64, D71, G64, NIB, WOZ, DO et PO ;
  - les secteurs durs et l'option « TG43 lecteur 8 pouces (--gen-tg43) ». Un lecteur 8 pouces utilisé sans cette option n'est pas détecté : le contrôle reste actif.

  L'écriture se fait alors sans contrôle. La liste de référence est sur [Formats et limites](Formats-et-limites).
- **Module d'analyse absent.** Si le module d'analyse SCP n'a pas pu être compilé, le contrôle est ignoré après l'écriture.
- **Échec de l'écriture initiale.** Le contrôle ne démarre pas : il ne suit qu'une écriture réussie. Cela vaut aussi pour une écriture que gw arrête sans code d'erreur, par exemple sur une disquette protégée en écriture.
- **Erreur gw pendant une passe de réécriture.** Le contrôle s'arrête avec un verdict qui tient compte des pistes déjà remesurées. Les autres restent « faibles ou non remesurées ».
- **Arrêt.** Le bouton « Arrêter » interrompt le contrôle à tout moment, y compris entre deux commandes.
