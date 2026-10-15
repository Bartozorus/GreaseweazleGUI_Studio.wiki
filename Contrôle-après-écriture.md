# Contrôle après écriture

## En bref

Le contrôle après écriture joue le rôle d'un relecteur. Une fois la disquette écrite, il repasse sur toutes les pistes, les anneaux de données de chaque face (voir le [Glossaire](Glossaire)), comme un correcteur relit une copie, et mesure la qualité de chacune.

Une piste peut être lisible aujourd'hui mais fragile, ou nettement mauvaise. Le contrôle la juge alors **faible**, la réécrit, elle seule, puis la relit. Il recommence tant qu'il reste des pistes faibles, 3 fois au plus par défaut. À la fin, vous savez, piste par piste, si votre copie est saine.

gw vérifie déjà chaque piste juste après l'avoir écrite : c'est la « vérification gw ». Le contrôle va plus loin. Il mesure la qualité du signal relu, avec les mêmes critères que l'onglet « Qualité & alignement » (voir [Qualité et alignement](Qualité-et-alignement)). Il repère aussi les zones qui se relisent différemment d'un tour à l'autre : sur la copie d'une image qui n'en contient pas, une telle zone est un défaut de la disquette écrite, et la piste est réécrite.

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
- **une ligne orange**, sous la précédente, seulement si une piste se relit avec une zone qui change d'un tour à l'autre : elle indique l'origine probable de chaque zone (voir « Zones instables sur la copie ») ;
- **les barres de score**, une par piste contrôlée ;
- **le tableau**, une ligne par piste contrôlée, avec sa dernière mesure :

| Colonne | Contenu |
|---|---|
| Piste | La piste, `cylindre.tête`. |
| État | SAIN, À SURVEILLER, CRITIQUE, ILLISIBLE, ABSENTE ou NON JUGÉE. `(réécrite x1)` signale une piste réécrite une fois par le contrôle. `(essais x2)` signale une piste que gw a dû réécrire deux fois pendant l'écriture. `(zone instable)` signale une zone qui change d'un tour à l'autre à la relecture. `NON JUGÉE (zone instable)` désigne une piste saine par ses mesures, dont la zone instable peut venir de la source. Voir « Zones instables sur la copie ». |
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

Une piste À SURVEILLER, CRITIQUE, ILLISIBLE ou ABSENTE est **faible** : le contrôle la réécrit. Une zone instable relue sur la copie, alors que la source n'en contient pas, rend aussi la piste au moins À SURVEILLER, donc faible. Deux exceptions, décrites plus bas : les pistes non reproductibles ou déjà critiques d'une image SCP, ou d'un original restauré en flux, et les zones instables non jugées.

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
6. **Une image de jeu protégé.** Certaines protections contiennent volontairement des zones instables, dites à bits faibles. Pour une image SCP, l'application les repère avant l'écriture et le contrôle ne les réécrit pas : voir « Pistes non reproductibles ou déjà critiques » plus bas. Pour un IPF, un HFE v3 ou un EDSK, gw écrit ces zones volontairement instables, et le contrôle ne les juge pas : « NON JUGÉE (zone instable) », voir « Zones instables sur la copie ». Une telle piste qui dépasse en plus l'un des seuils (erreurs, trous, stabilité, jitter) reste faible, ce qui peut être normal : le nombre de passes limite alors les réécritures inutiles. Le test déterminant reste la machine d'origine.
7. **Des pistes « À SURVEILLER (zone instable) » sur la copie d'une image sans protection.** La ligne orange affiche « Zone instable sur la copie, défaut probable du support (la source n'en contient pas) : ... ». L'image ne porte aucune zone instable : la zone vient de la disquette écrite, fatiguée ou abîmée à cet endroit. Si ces pistes restent faibles après les passes de réécriture, recopiez l'image sur une autre disquette. Plusieurs cylindres voisins d'une même face touchés évoquent une rayure ou une usure. Voir l'exemple de « Zones instables sur la copie ».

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
| `Contrôle : zone instable d'un tour à l'autre sur la copie, piste(s) … : la source n'en contient pas, défaut probable du support. Ces pistes sont traitées comme faibles.` | La copie se relit différemment d'un tour à l'autre sur ces pistes, alors que la source n'a pas de zone instable à cet endroit : support fatigué ou défaut localisé de la disquette écrite. | Rien à faire pendant le contrôle : ces pistes sont réécrites. Si elles restent faibles, recopiez l'image sur une autre disquette. Voir « Zones instables sur la copie ». |
| `Contrôle : zone instable sur … piste(s) non jugée(s) (…) : la source peut en contenir (protection) sans que l'application puisse le vérifier. Ni réécrites ni comptées comme saines.` | Source IPF, HFE v3, EDSK, flux .raw, .kf, .a2r ou .ctr, image SCP non analysable, ou pistes que la source porte avec une courte zone instable. | Comportement normal. Seule la machine d'origine dira si la protection fonctionne. Voir « Zones instables sur la copie ». |
| `Écriture annulée : image protégée non écrite.` | Réponse « Non » dans la fenêtre « Protection contre la copie », avant l'écriture d'une image SCP à bits faibles. | Rien n'a été écrit. Voir [Écriture lente](Écriture-lente). |

Pour les autres messages, voir [Dépannage](Dépannage).

## Détails techniques

### Déroulement

1. **Relecture.** Les pistes que gw a réellement écrites sont relues en flux, sur trois tours (`gw read --revs=3`). La relecture utilise le lecteur et le port mémorisés au clic, ainsi que les options de lecteur de l'onglet « Écriture » : flippy (`--reverse`), densel et fake index. Une piste vide de l'image, seulement effacée, n'est pas contrôlée : gw n'affiche pas de ligne `Writing Track` pour elle. Si le champ « Pistes : » est rempli, seules ces pistes sont concernées. À défaut de pistes écrites connues, le contrôle prend les pistes de l'image, ou à défaut tous ses cylindres (80 si leur nombre est inconnu) sur les deux têtes.
2. **Classement.** Chaque piste est classée avec les critères de l'onglet [Qualité et alignement](Qualité-et-alignement) : erreurs hors classe, trous de signal, stabilité entre tours et jitter. Les seuils sont ceux du tableau plus haut, avec les seuils de jitter réglés dans l'Accueil. Une zone instable relue sur la copie est ensuite jugée d'après la source (voir « Zones instables sur la copie »). Une piste À SURVEILLER, CRITIQUE, illisible ou absente de la relecture est faible, sauf si elle est mise à part comme non reproductible ou déjà critique (voir plus bas).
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

Quand aucune piste ne reste faible, le verdict nomme aussi les pistes mises à part, qui ne comptent pas parmi les pistes saines : pistes non reproductibles ou déjà critiques dans la source, et pistes à zone instable non jugée.

Chaque piste porte le nombre de réécritures faites par le contrôle ou, à défaut, le nombre de nouveaux essais de gw pendant l'écriture. Une zone instable relue sur la copie est jugée d'après la source : voir « Zones instables sur la copie ».

Pendant une restauration, le contrôle n'ouvre pas l'onglet « Qualité & alignement ». Son bilan s'affiche à l'étape « Contrôler toutes les pistes », par exemple « 160/160 pistes saines » ou « 1 piste(s) faible(s) : 78.0 ».

### Pistes non reproductibles ou déjà critiques

Une copie ne peut pas reproduire certaines pistes : gw n'écrit que le premier tour d'un flux (SCP ou KryoFlux), et une zone à bits faibles, qui change d'un tour à l'autre, se retrouve figée. Réécrire ces pistes userait la disquette sans résultat. Le contrôle les met donc à part dans deux cas.

**Écriture d'une image SCP** (bouton « ÉCRIRE LA DISQUETTE » de l'onglet « Écriture », ou boutons de la Bibliothèque) :

1. Avant l'écriture, l'application analyse l'image ; la barre d'état affiche « Analyse de l'image flux... ». La dernière analyse est réutilisée pour le même fichier, inchangé.
2. Les pistes à zone instable (voir « Zones instables » dans [Qualité et alignement](Qualité-et-alignement)) sont non reproductibles. Leur détection suppose une image enregistrée sur plusieurs tours. Le journal les liste (`Image flux : <n> piste(s) changent d'un tour à l'autre (<pistes>) : ...`), puis la fenêtre « Protection contre la copie » demande confirmation, « Non » par défaut : voir [Écriture lente](Écriture-lente).
3. Les autres pistes déjà critiques ou illisibles dans l'image, jugées avec les seuils de jitter Standard, sont seulement signalées : `Image flux : <n> piste(s) déjà critique(s) ou illisible(s) dans l'image (<pistes>) : piste non formatée, protection ou défaut de l'original. gw en écrit le premier tour tel quel : ces pistes ne sont ni réécrites ni comptées par le contrôle.`

**Restauration en copie exacte du flux** : la même règle s'applique aux pistes non reproductibles ou déjà critiques de l'original. Voir [Restaurer une disquette](Restaurer-une-disquette).

Pendant le contrôle, une piste de cette liste qui n'est pas SAINE à la relecture, ou qui s'y relit avec une zone instable, n'est **ni réécrite ni comptée parmi les pistes saines**. Elle ne compte pas non plus parmi les pistes faibles du garde-fou « plus de la moitié ». Le journal annonce celles qui ne sont pas SAINES dès la première relecture, avant la ligne « Contrôle complet » qui ne les classe dans aucune catégorie :

```
Contrôle : 2 piste(s) non reproductible(s) ou déjà critique(s) dans la source, non comptée(s) : 0.0, 79.1
```

Le verdict compte toutes les pistes contrôlées, mais seulement les pistes saines au numérateur, et nomme les pistes mises à part. Par exemple, avec 160 pistes contrôlées et deux pistes mises à part :

```
CONTRÔLE APRÈS ÉCRITURE : 158/160 pistes saines, 2 piste(s) non reproductible(s) ou déjà critique(s) non comptée(s) : 0.0, 79.1
```

Les numéros de pistes sont un exemple. Le bandeau est vert si toutes les autres pistes sont saines ; en restauration, l'étape « Contrôler toutes les pistes » affiche alors « 158/160 pistes saines ». Dans le tableau de « Qualité & alignement », ces pistes gardent leur état mesuré. Une piste de la liste qui se relit SAINE, sans zone instable, est comptée normalement. Une piste de la liste qui se relit SAINE avec une zone instable n'est comptée ni parmi les saines de la ligne « Contrôle complet » ni au numérateur du verdict, qui la range parmi les pistes non comptées.

### Zones instables sur la copie

Le contrôle mesure aussi la stabilité de chaque piste d'un tour à l'autre, avec la règle de l'onglet « Qualité & alignement » : une zone instable est une suite d'au moins 3 blocs consécutifs de 32 intervalles qui changent d'un tour à l'autre, sur au plus le quart de la piste (voir « Zones instables » dans [Qualité et alignement](Qualité-et-alignement)). Une zone instable relue sur la copie est jugée d'après la source écrite.

**La règle : une zone instable sur la copie d'une source qui n'en contient pas est un défaut de la copie.** gw écrit une seule version de chaque piste. Si la source ne porte aucune zone instable à cette piste, la zone relue ne vient pas de la source, mais de la disquette écrite : support fatigué ou défaut localisé. Ce n'est pas une protection. La piste devient au moins À SURVEILLER, donc faible, et elle est réécrite comme toute piste faible. La règle s'applique à :

- une image secteur (ADF, IMG, ST...) ;
- un HFE v1 ou v2 ;
- une piste stable d'une image SCP analysée avant l'écriture, ou de l'original lu en flux par une restauration.

Le journal l'annonce après chaque relecture, tant que des pistes restent instables :

```
Contrôle : zone instable d'un tour à l'autre sur la copie, piste(s) 58.1, 59.1, 60.1, 61.1 : la source n'en contient pas, défaut probable du support. Ces pistes sont traitées comme faibles.
```

Si une piste reste instable après la dernière passe, le verdict est celui d'une piste faible : `CONTRÔLE APRÈS ÉCRITURE : … piste(s) encore faible(s) après … passe(s) de réécriture : …  ->  support fatigué, réécrire sur une autre disquette`.

**Les cas non jugés.** Dans les cas suivants, l'application ne peut pas savoir si la zone vient de la source :

- **IPF, HFE v3 ou EDSK.** Ces formats peuvent décrire des zones faibles : l'IPF les décrit dans l'image, lue par la bibliothèque CAPS ; le HFE v3 les code par son opcode Rand ; l'EDSK stocke le secteur concerné en plusieurs copies. gw écrit volontairement chaque zone faible comme une zone sans flux, avec une transition toutes les 32 cellules, que le lecteur relit différemment à chaque tour : la protection est reproduite. L'application n'analyse pas ces images pour savoir où elles décrivent des zones faibles. Un fichier HFE ou DSK dont l'en-tête ne peut pas être lu est traité de même, par prudence.
- **Flux .raw, .kf, .a2r ou .ctr.** Ces flux ne sont pas analysés avant l'écriture.
- **Image SCP non analysable.** Avec un seul tour par piste, la stabilité ne se mesure pas ; l'analyse de l'image peut aussi échouer. Rien n'est alors jugé.
- **Courtes zones de la source.** Une piste que la source (image SCP, ou original lu en flux par une restauration) porte avec une courte zone instable, de 2 blocs seulement (raccord d'écriture ou courte protection possible), ou dont la stabilité n'a pas pu être mesurée.

Une piste non jugée qui est SAINE par ailleurs s'affiche `NON JUGÉE (zone instable)` dans le tableau, sur fond vert-jaune : elle n'est **ni réécrite ni comptée parmi les pistes saines**. Si elle dépasse en plus l'un des seuils (erreurs, trous, stabilité, jitter), elle reste faible et elle est réécrite comme les autres. Le journal annonce les pistes non jugées à la première relecture :

```
Contrôle : zone instable sur 1 piste(s) non jugée(s) (0.0) : la source peut en contenir (protection) sans que l'application puisse le vérifier. Ni réécrites ni comptées comme saines.
```

Quand aucune piste ne reste faible, le verdict les cite à part, et le bandeau reste vert. Par exemple, pour un IPF de 160 pistes :

```
CONTRÔLE APRÈS ÉCRITURE : 159/160 pistes saines, 1 piste(s) à zone instable non jugée(s) : 0.0
```

Les numéros de pistes sont un exemple. Seul un essai sur la machine d'origine dira si la protection fonctionne. En restauration, seules les courtes zones de l'original et ses pistes non mesurables sont concernées, et l'étape « Contrôler toutes les pistes » n'affiche que le décompte, par exemple « 159/160 pistes saines ».

**La ligne orange des zones instables.** Dans « Qualité & alignement », sous la ligne du score, une ligne orange résume les zones instables d'après la dernière mesure de chaque piste. Chaque contrôle la met à jour : elle ne reste pas affichée d'une mesure précédente, et elle disparaît si plus aucune piste n'est instable. Elle réunit jusqu'à quatre parties, séparées par « | » :

| Partie | Pistes concernées |
|---|---|
| `Zone instable sur la copie, défaut probable du support (la source n'en contient pas) : …` | La règle ci-dessus : pistes traitées comme faibles et réécrites. |
| `Zone instable de la source (protection probable, non reproductible) : …` | Pistes à zone instable dans l'image SCP ou dans l'original lu en flux, relues instables : ni réécrites ni comptées. |
| `Zone instable sur une piste déjà critique dans la source : …` | Pistes déjà critiques ou illisibles dans la source, relues avec une zone instable : ni réécrites ni comptées. |
| `Zone instable non jugée (la source peut contenir une protection) : …` | Les cas non jugés ci-dessus. |

**Exemple : une copie de Workbench instable sur quatre cylindres voisins.** L'image `D:\Amiga\Workbench 1.3.adf`, sans protection, est écrite avec « Écriture lente », comme dans l'exemple du début de la page. Pendant l'écriture de la tête 1, gw a déjà dû réécrire plusieurs pistes de la même zone. Les numéros de pistes et les nombres d'essais sont un exemple.

```
>>> gw write --drive=A --pre-erase --erase-empty --retries=10 --format=amiga.amigados --precomp … --tracks=h=1 "D:\Amiga\Workbench 1.3.adf"
…
T59.1: Writing Track (Verify Failure: Retry #1)
…
All tracks verified
Pistes ayant nécessité de nouveaux essais : 58.1 (x3), 59.1 (x3), 60.1 (x2)
<<< Terminé (code retour : 0, … s, … ligne(s) reçues)
Contrôle après écriture : relecture en flux de 160 piste(s) de l'image (3 tours).
>>> gw read --drive=A --revs=3 --tracks=c=0-79:h=0-1 "…\Temp\GreaseweazleGUI\check-r0-0.scp"
…
Contrôle : zone instable d'un tour à l'autre sur la copie, piste(s) 58.1, 59.1, 60.1, 61.1 : la source n'en contient pas, défaut probable du support. Ces pistes sont traitées comme faibles.
Contrôle complet : 160 piste(s) mesurée(s), 156 saine(s), 4 à surveiller : 58.1, 59.1, 60.1, 61.1, 0 critique(s) ou illisible(s).
Réécriture des pistes faibles, passe 1/3 : 58.1, 59.1, 60.1, 61.1
>>> gw write --drive=A --pre-erase --erase-empty --retries=10 --format=amiga.amigados --precomp … --tracks=c=58-61:h=1 "D:\Amiga\Workbench 1.3.adf"
…
>>> gw read --drive=A --revs=3 --tracks=c=58-61:h=1 "…\Temp\GreaseweazleGUI\check-r1-0.scp"
…
Remesure après réécriture 1/3 : 4 piste(s), 4 saine(s), 0 à surveiller, 0 critique(s) ou illisible(s).
CONTRÔLE APRÈS ÉCRITURE : 160/160 pistes saines, après réécriture de 4 piste(s) en 1 passe(s)
```

| Ligne | Signification |
|---|---|
| `Pistes ayant nécessité de nouveaux essais : …` | La vérification de gw a échoué plusieurs fois sur ces pistes avant de réussir : premier indice d'un support fatigué dans cette zone. |
| `Contrôle : zone instable d'un tour à l'autre sur la copie, …` | Quatre pistes de la copie se relisent différemment d'un tour à l'autre. Un ADF ne contient que des secteurs décodés : il ne porte aucune zone instable. La zone vient donc de la disquette écrite, pas d'une protection. |
| `Contrôle complet : … 4 à surveiller : 58.1, 59.1, 60.1, 61.1 …` | Ces pistes, saines par leurs autres mesures, sont classées À SURVEILLER à cause de leur zone instable : elles sont faibles. |
| `Réécriture des pistes faibles, passe 1/3 : …` puis `--tracks=c=58-61:h=1` | Les quatre pistes sont réécrites, avec pré-effacement et la précompensation de la tête 1, puis relues. |
| `Remesure après réécriture 1/3 : 4 piste(s), 4 saine(s), …` | Réécrites, elles se relisent stables. Le tableau les affiche « SAIN (réécrite x1) », sans ligne orange, puisque plus aucune piste n'est instable. |

Si la zone résiste aux trois passes, le journal se termine par exemple ainsi :

```
Contrôle : zone instable d'un tour à l'autre sur la copie, piste(s) 59.1, 60.1 : la source n'en contient pas, défaut probable du support. Ces pistes sont traitées comme faibles.
Remesure après réécriture 3/3 : 2 piste(s), 0 saine(s), 2 à surveiller : 59.1, 60.1, 0 critique(s) ou illisible(s).
CONTRÔLE APRÈS ÉCRITURE : 2 piste(s) encore faible(s) après 3 passe(s) de réécriture : 59.1, 60.1  ->  support fatigué, réécrire sur une autre disquette
```

Le tableau affiche alors « À SURVEILLER (zone instable) (réécrite x3) » pour ces pistes, et la ligne orange `Zone instable sur la copie, défaut probable du support (la source n'en contient pas) : 59.1, 60.1`. Recopiez l'image sur une autre disquette. Quatre cylindres voisins d'une même face touchés à la première relecture évoquent une rayure ou une usure ; le contrôle ne fait pas ce repérage, mais une mesure de la disquette en « Complet (0-79) » dans « Qualité & alignement » signale « cylindres voisins » à partir de trois cylindres consécutifs instables sur une même face.

### Garde-fous

- **Plus de la moitié des pistes faibles** au premier contrôle, quand celui-ci porte sur au moins 20 pistes : aucune réécriture n'est lancée. C'est le signe d'un format non MFM, d'une disquette inadaptée ou d'un lecteur en défaut. En deçà de 20 pistes contrôlées, par exemple une sélection réduite dans le champ « Pistes : », les pistes faibles sont réécrites normalement. Ce garde-fou est toujours calculé avec les seuils de jitter Standard (120 / 250 ns), quel que soit le réglage de l'Accueil : il ne compte que les pistes faibles qui le seraient aussi en Standard, et le message indique ce nombre. Les pistes mises à part comme non reproductibles ou déjà critiques n'y sont pas comptées comme faibles, ni une piste faible à cause de sa seule zone instable sur la copie : le garde-fou ne tient compte que des erreurs, des trous, de la stabilité et du jitter.
- **Formats non pris en charge.** L'analyse de flux est calibrée pour le MFM double densité. Le contrôle est désactivé, avec un message, pour :
  - les images haute densité : format gw à 500 ou 1 000 kbit/s comme `_hd`, `.1440` ou `raw.500`, format implicite d'un HDM, XDF, FDI, DIM, DCP, D2M ou D4M, ADF HD, IMD à 500 kbit/s, image secteur brute d'au moins 1 200 000 octets, IPF ou HFE à cellule courte, flux SCP haute densité ;
  - les formats GCR : Commodore 1541 et 1571, Apple II, Mac, et les images D64, D71, G64, NIB, WOZ, DO et PO ;
  - les secteurs durs et l'option « TG43 lecteur 8 pouces (--gen-tg43) ». Un lecteur 8 pouces utilisé sans cette option n'est pas détecté : le contrôle reste actif.

  L'écriture se fait alors sans contrôle. La liste de référence est sur [Formats et limites](Formats-et-limites).
- **Module d'analyse absent.** Si le module d'analyse SCP n'a pas pu être compilé, le contrôle est ignoré après l'écriture.
- **Échec de l'écriture initiale.** Le contrôle ne démarre pas : il ne suit qu'une écriture réussie. Cela vaut aussi pour une écriture que gw arrête sans code d'erreur, par exemple sur une disquette protégée en écriture.
- **Erreur gw pendant une passe de réécriture.** Le contrôle s'arrête avec un verdict qui tient compte des pistes déjà remesurées. Les autres restent « faibles ou non remesurées ».
- **Arrêt.** Le bouton « Arrêter » interrompt le contrôle à tout moment, y compris entre deux commandes.
