# Restaurer une disquette

L'onglet « Restauration » copie une disquette d'origine sur une disquette vierge, avec les contrôles les plus stricts de l'application. Sur cet onglet, la touche F1 ou le bouton « Aide » du bandeau ouvrent cette page.

![Onglet Restauration réglé pour une disquette Amiga, avant de lancer](images/restauration.png)

## En bref

Cet onglet fait une copie fidèle d'une disquette qui compte pour toi : un jeu, une disquette système, tes données. Il lit l'original et en garde une sauvegarde sur ton PC. Il écrit ensuite la copie sur une disquette vierge, la relit et la compare à l'original : tu n'as qu'à changer de disquette quand il te le demande. Le verdict final est net, « RESTAURATION RÉUSSIE » ou « RESTAURATION ÉCHOUÉE » avec la raison, et l'opération dure de quelques minutes à plus d'une demi-heure selon la calibration et l'état des disquettes.

## Pas à pas

### Ce qu'il te faut

- Ta carte Greaseweazle branchée, et « gw.exe prêt » en haut à droite de la fenêtre : l'application a trouvé gw.exe. La carte « Tester le Greaseweazle » de l'onglet « Accueil » vérifie que la carte répond. Sinon, voir [Installation](Installation) et [Premiers pas](Premiers-pas).
- Un lecteur de disquette, ou deux :
  - **un seul lecteur** : il lit l'original, puis tu mets la disquette vierge à sa place quand l'application te le demande ;
  - **deux lecteurs sur la même nappe**, le câble plat qui les relie à la carte (A et B, ou 0 et 1) : l'un lit l'original, l'autre écrit la copie.
- La disquette d'origine.
- Une disquette de destination, vierge ou « à sacrifier » : tout son contenu sera remplacé. Prends-la de préférence du même type que l'original, par exemple une double densité (DD) pour une disquette Amiga standard.

Les mots techniques de cette page (piste, secteur, flux, précompensation...) sont expliqués à leur première apparition, et tous sont repris dans le [Glossaire](Glossaire).

### Protège l'original

Avant de commencer, protège la disquette d'origine en écriture : même une erreur de manipulation ne pourra plus l'effacer.

- **Disquette 3,5"** : fais glisser le petit volet du coin pour que la fenêtre de protection soit **ouverte** (on voit à travers).
- **Disquette 5,25"** : **couvre** l'encoche sur le côté avec un adhésif.

À l'inverse, la disquette de destination ne doit **pas** être protégée : sinon l'écriture échoue.

### 1. Règle les trois cadres

Ouvre l'onglet « Restauration », directement ou par la carte « Restaurer une disquette » de l'onglet « Accueil ». Il est toujours visible, même sans « Mode expert ».

**Cadre « 1. Disquette d'origine »**

- « Lecteur : » : le lecteur qui lit l'original.
  - `A` ou `B` : lecteur branché sur une nappe PC avec twist, la nappe dont quelques fils sont croisés.
  - `0`, `1` ou `2` : nappe droite, typique d'un lecteur Amiga.

  C'est la même convention que le choix « Lecteur » du bandeau.
- « Format : » : la façon de lire l'original.
  - **Un format de la liste** : `amiga.amigados` (choisi par défaut), `amiga.amigados_hd`, `atarist.720`, `atarist.800`, `atarist.880`, `ibm.360`, `ibm.720` ou `ibm.1440`. Chaque **secteur**, un petit bloc de 512 octets de données, est lu et vérifié. C'est le choix le plus sûr pour une disquette ordinaire.
  - **« Copie exacte du flux (disquette protégée ou format inconnu) »** : le **flux**, c'est-à-dire le signal magnétique brut, est recopié tel quel. Réserve ce choix aux disquettes protégées contre la copie et aux formats absents de la liste. Voir « Secteur par secteur ou copie exacte du flux ? » plus bas.

  Le texte gris « Conseil : protège-la en écriture avant de commencer. » te le rappelle ; son infobulle explique comment faire.

**Cadre « 2. Disquette de destination »**

- « Lecteur : » : le lecteur qui écrit la copie. Avec un seul lecteur, choisis la même lettre que pour l'origine : l'application te demandera de changer de disquette entre la lecture et l'écriture.

**Cadre « 3. Sauvegarde de l'original »**

- « Dossier : » : où enregistrer la lecture de l'original, la relecture de la copie et le rapport. Laissé vide, c'est `Documents\Greaseweazle Studio\Restaurations`, créé au besoin. Le bouton à droite ouvre un sélecteur de dossier.
- « Nom : » : le nom des fichiers, par exemple « Workbench 1.3 ». Laissé vide, c'est la date et l'heure, par exemple « disquette 2026-10-15 14h05 ».

Le texte gris à droite, « Règles appliquées à la copie : ... », résume les contrôles. Ils sont expliqués plus bas, avec le tableau des règles strictes.

L'application retient d'une session à l'autre les deux lecteurs, le format et le dossier. Le nom, lui, n'est pas retenu.

### 2. Lance la restauration

1. Insère la disquette d'origine, protégée, dans le lecteur d'origine. Avec deux lecteurs, insère aussi la disquette vierge dans le lecteur de destination.
2. Clique « RESTAURER LA DISQUETTE ».
3. Une fenêtre « Restauration » résume ce qui va se passer :
   - le mode, par exemple « secteur par secteur, format amiga.amigados » ;
   - le rôle de chaque lecteur ;
   - le dossier où la lecture sera enregistrée ;
   - le rappel « La disquette de destination sera entièrement effacée puis écrite. ».
4. Clique « OK » pour commencer la lecture, ou « Annuler » pour revenir aux réglages.

Pendant toute la restauration, les autres onglets, les trois cadres, le choix « Lecteur » du bandeau et la case « Mode expert » sont verrouillés. L'application place elle-même le lecteur du bandeau sur le lecteur qui travaille.

### 3. Suis les étapes

À droite, la liste « Étapes » avance toute seule. Chaque ligne commence par un symbole.

| Symbole | Signification |
|---|---|
| ○ | à faire |
| ▶ | en cours, en gras |
| ✓ | réussie |
| ✗ | échec |
| – | non applicable dans ce cas |
| ! | à surveiller : l'étape est passée, lis son détail |

Après le nom de l'étape s'affiche un court détail, par exemple « 1760/1760 secteurs lus ». Survole la ligne pour lire un détail coupé. Sous la liste, une ligne bleue montre ce qui se passe : l'opération et la **piste** en cours, c'est-à-dire l'anneau de données lu ou écrit sur une face, ou l'avancement de la calibration.

Les huit étapes :

1. « Lire la disquette d'origine » : la disquette est lue et enregistrée dans le dossier de sauvegarde.
2. « Vérifier la lecture » : avec un format, tous les secteurs doivent avoir été lus, sinon la restauration s'arrête avant d'écrire quoi que ce soit. En copie de flux, l'application mesure la qualité de chaque piste.
3. « Changer de disquette » : pause, l'application attend ton feu vert.
4. « Vérifier la disquette de destination » : l'application s'assure que tu n'as pas laissé l'original dans le lecteur.
5. « Calibrer le lecteur, tête par tête » : seulement si c'est nécessaire. Chaque face de la disquette a sa propre **tête** de lecture-écriture, numérotées 0 et 1. L'application mesure pour chacune la **précompensation** idéale, un léger décalage appliqué à l'écriture pour que les bits se relisent bien.
6. « Écrire la tête 0 puis la tête 1 » : la copie est écrite face par face.
7. « Contrôler toutes les pistes » : chaque piste est relue et notée. Les pistes faibles sont réécrites.
8. « Comparer la copie à l'original » : la copie est relue et comparée, secteur par secteur, à la sauvegarde de l'original.

### 4. Change de disquette

Après la lecture, la restauration se met en pause. Un son d'alerte retentit, l'onglet « Restauration » s'affiche, et un encadré jaune apparaît à droite.

![Pause du changement de disquette, un seul lecteur](images/restauration-attente.png)

- **Un seul lecteur.** L'encadré dit : « Retire l'ORIGINAL du lecteur A et range-le. Insère la disquette de DESTINATION : tout son contenu sera remplacé. Puis clique « Continuer ». » Fais exactement cela.
- **Deux lecteurs.** L'encadré dit : « Vérifie que la disquette de DESTINATION est dans le lecteur B : tout son contenu sera remplacé. Puis clique « Continuer ». »

La lettre est celle de ton lecteur de destination. La barre d'état, en bas, rappelle : « Restauration : change de disquette, puis clique « Continuer » dans l'onglet Restauration. ».

Clique « Continuer » quand la bonne disquette est en place. « Annuler » arrête tout : à ce stade, rien n'a été écrit.

### 5. Laisse l'application écrire

**Vérification de la destination (avec un format seulement).** Avant d'écrire, l'application relit le **cylindre** 0 de la disquette insérée. Un cylindre regroupe les deux pistes situées à la même distance du centre, une par face ; le cylindre 0 est le plus à l'extérieur. Si les secteurs qu'elle arrive à y relire sont identiques à ceux de l'original, c'est très probablement l'original :

- l'écriture est refusée ;
- l'étape 4 passe en ✗ avec « la disquette insérée semble être l'original » ;
- l'encadré jaune revient avec : « ATTENTION : la disquette insérée a le même contenu que l'original sur le cylindre 0, c'est probablement l'ORIGINAL. Change de disquette. S'il s'agit bien d'une copie à remplacer, clique « Écraser quand même ». ». Le bouton rouge « Écraser quand même » apparaît sous « Continuer » et « Annuler ».

Que faire ?

- **C'est bien l'original** : retire-le, insère la disquette vierge et clique « Continuer ». La vérification est refaite.
- **C'est une ancienne copie de la même disquette, que tu veux refaire** : clique « Écraser quand même ». L'étape 4 affiche alors « ! » avec « contrôle ignoré à ta demande ».

Une disquette vierge, ou dont le contenu est différent, passe ce contrôle : l'étape 4 affiche ✓ « ce n'est pas l'original ». Si aucune disquette n'est lisible dans le lecteur de destination, par exemple s'il est vide, l'encadré revient avec « Aucune disquette lisible n'a été détectée dans le lecteur de destination. ». Insère la disquette et clique « Continuer ».

**En copie de flux**, cette vérification n'est pas possible : l'étape 4 affiche « – ». Avec un seul lecteur, « Continuer » ouvre donc une question : « Copie de flux : l'application ne peut pas vérifier que la disquette insérée n'est pas l'original. As-tu bien retiré l'ORIGINAL et inséré la disquette de DESTINATION ? ». Le bouton « Non » est proposé par défaut et te ramène à la pause ; réponds « Oui » seulement quand l'original est rangé.

**Confirmation de la calibration.** Si ton lecteur n'a pas encore de calibration par tête à jour, une fenêtre « Calibration precomp » s'affiche.

- Elle commence par « Calibration automatique avant l'écriture : la disquette insérée reçoit d'abord le motif de test, puis l'image. ».
- Elle indique le lecteur, les cylindres de test, « ÉCRASÉS à chaque passe », et une durée estimée. Le test fin utilisé ici prend de l'ordre d'un quart d'heure.
- Le motif de test est écrit sur la disquette insérée, c'est-à-dire ta disquette de destination : l'original n'est pas concerné. Clique « OK ».
- Si tu cliques « Annuler », la restauration s'arrête avant d'écrire l'image. L'étape 5 passe en ✗.

La calibration n'est demandée que si elle manque ou n'est plus à jour, voir « Détails techniques ». Les fois suivantes, l'étape 5 affiche directement ✓ « calibration existante, à jour ».

**Écriture et contrôle.** Ensuite, tout est automatique : écriture de la tête 0, puis de la tête 1, contrôle de toutes les pistes, réécriture des pistes faibles, relecture et comparaison.

### 6. Lis le verdict

À la fin, un encadré prend la place de l'encadré jaune :

- **vert** : « RESTAURATION RÉUSSIE », suivi d'une phrase d'explication ;
- **rouge** : « RESTAURATION ÉCHOUÉE : » suivi de la raison, puis d'un conseil.

![Verdict RESTAURATION RÉUSSIE après une restauration Amiga](images/restauration-resultat.png)

*Captures réalisées avec un Greaseweazle simulé : l'écran est celui de l'application, les valeurs sont celles d'une restauration Amiga réussie.*

Le verdict est aussi écrit dans le journal et dans le rapport, enregistré dans le dossier de sauvegarde. Le tableau piste par piste du contrôle reste visible dans l'onglet « Qualité & alignement ». L'onglet « Écriture » et le lecteur du bandeau retrouvent leurs réglages d'avant la restauration.

### Interrompre une restauration

- **Pendant une commande gw** (lecture, calibration, écriture, contrôle) : clique « Arrêter » dans la barre du bas. Le verdict devient « RESTAURATION ÉCHOUÉE : interrompue par l'utilisateur ».
- **Pendant la pause du changement de disquette** : clique « Annuler » dans l'encadré jaune. Le verdict devient « RESTAURATION ÉCHOUÉE : annulée par l'utilisateur ».
- **Fermer la fenêtre** pendant une restauration demande confirmation : « Une restauration est en cours. Quitter quand même ? La disquette de destination restera incomplète. ». Si tu réponds « Oui », la restauration s'arrête avec « fenêtre fermée pendant la restauration ».

Le rapport est enregistré dans tous les cas. Si l'écriture avait commencé, la disquette de destination est incomplète : relance une restauration, ou garde-la comme disquette à sacrifier.

### Secteur par secteur ou copie exacte du flux ?

| | Avec un format (secteur par secteur) | « Copie exacte du flux » |
|---|---|---|
| Pour quelles disquettes | disquettes ordinaires, non protégées, d'un format de la liste | disquettes protégées contre la copie, formats absents de la liste |
| Lecture de l'original | chaque secteur décodé et vérifié, avec des relectures en cas d'échec | signal brut enregistré tel quel, 5 tours par piste, sans relecture |
| Secteur illisible sur l'original | arrêt avant toute écriture | pas de vérification par secteur : la zone est recopiée telle quelle |
| Lecture sans données exploitables | arrêt avant toute écriture | arrêt avant toute écriture, si aucune piste n'est saine ou si plus de la moitié sont critiques |
| Vérification de la destination (étape 4) | oui | non ; avec un seul lecteur, l'application te demande de confirmer que l'original est retiré |
| Calibration et précompensation | oui ; en haute densité, précompensation du profil courant, sans calibration | non : gw ne l'applique pas à un flux recopié tel quel |
| Vérification par gw juste après chaque piste | oui | non : gw ne sait pas vérifier un flux |
| Contrôle de toutes les pistes (étape 7) | oui, sauf en haute densité | oui ; les pistes déjà critiques sur l'original ne sont pas comptées |
| Comparaison finale (étape 8) | secteur par secteur, aucune différence admise | non : essaie la copie sur la machine d'origine |
| Disquette haute densité | oui, avec `amiga.amigados_hd` ou `ibm.1440` | refusée : la copie ne pourrait pas être contrôlée |
| Fichiers enregistrés | `.adf`, `.st` ou `.img` | `.scp` |

Règle simple : commence toujours avec le format de ta disquette. Si la restauration s'arrête à l'étape 2 sur des secteurs illisibles alors que la disquette fonctionne très bien sur sa machine, c'est peut-être une protection contre la copie : relance avec « Copie exacte du flux ».

### Ce que veut dire « le plus strict »

« Le plus strict » ne veut pas dire « essayer à l'infini ». Cela veut dire deux choses :

- des critères d'acceptation sévères : aucun secteur manquant, toutes les pistes saines, une copie qui se relit du premier coup et identique à l'original ;
- plus d'essais qu'en temps normal, mais un nombre **limité**. Quand une limite est atteinte, la restauration s'arrête et dit pourquoi.

| Règle | Valeur | Pourquoi |
|---|---|---|
| Tours lus par piste, original | 5 | le disque passe 5 fois sous la tête : gw a plusieurs chances de décoder chaque secteur |
| Relectures d'une piste incomplète, original | 10 par série, 3 séries | un secteur difficile peut passer à une nouvelle tentative ; entre deux séries, la tête repart au cylindre 0 puis revient, ce qui la repositionne |
| Secteurs manquants acceptés | 0 | s'il manque un secteur, la copie ne peut pas être fidèle : arrêt avant toute écriture |
| Vérification de la destination | cylindre 0, lu sur 3 tours, 2 relectures au plus | évite d'écraser l'original par erreur |
| Calibration | par tête, sur tous les cylindres (test fin), si elle manque ou n'est plus à jour | chaque tête reçoit la précompensation mesurée sur ton lecteur |
| Écriture | tête 0 puis tête 1, chacune avec sa précompensation | dans une commande, gw applique la même précompensation aux deux faces : une commande par tête donne à chacune sa valeur |
| Pré-effacement | chaque piste effacée juste avant d'être écrite | l'ancien contenu est effacé avant la nouvelle écriture |
| Vérification par gw | chaque piste relue par gw juste après son écriture | une piste mal écrite est détectée tout de suite |
| Essais d'écriture par piste | 20 | si la vérification échoue, gw réécrit la piste, 20 fois au plus |
| Contrôle de toutes les pistes | chaque piste relue sur 3 tours et notée saine, à surveiller ou critique | une piste lisible mais fragile est repérée |
| Passes de réécriture | 5 au plus | seules les pistes faibles sont réécrites, puis remesurées |
| Relecture finale | sans aucun nouvel essai | une bonne copie doit se relire du premier coup |
| Différences acceptées à la comparaison | 0 secteur | la copie doit être identique à l'original |

Pour comparaison : l'onglet « Lecture / Dump » lit par défaut avec 5 tours et 10 essais, en une seule série. Le bouton « Écriture lente » de la Bibliothèque écrit avec 10 essais par piste et 3 passes de réécriture, sans relecture finale ni comparaison.

## Exemple 1 : disquette Amiga, un seul lecteur

Tu as une disquette Amiga « Workbench 1.3 » d'origine et un seul lecteur 3,5", branché en A sur une nappe PC avec twist. C'est la première restauration sur ce lecteur.

**Réglages**

1. Ouvre la fenêtre de protection de l'original et insère-le dans le lecteur.
2. Dans l'onglet « Restauration » :
   - « 1. Disquette d'origine » : « Lecteur : » `A`, « Format : » `amiga.amigados` ;
   - « 2. Disquette de destination » : « Lecteur : » `A` ;
   - « 3. Sauvegarde de l'original » : « Dossier : » vide, « Nom : » `Workbench 1.3`.
3. Clique « RESTAURER LA DISQUETTE ». La fenêtre de confirmation affiche :

```
Restauration (secteur par secteur, format amiga.amigados).

Le lecteur A lit l'original, puis tu changes de disquette quand l'application te le demande.

1. Insère maintenant la disquette d'ORIGINE dans le lecteur A, de préférence protégée en écriture.
2. Sa lecture est enregistrée dans :
   C:\Users\<ton compte>\Documents\Greaseweazle Studio\Restaurations
3. La disquette de destination sera entièrement effacée puis écrite.

Commencer la lecture ?
```

4. Clique « OK ». Le champ « Dossier : » se remplit avec ce chemin complet.

**Lecture de l'original (étapes 1 et 2)**

Le journal, en bas, affiche les lignes suivantes. Dans les extraits de cette page, `…` remplace une partie d'un chemin, une valeur variable ou des lignes omises.

```
=== RESTAURATION : Workbench 1.3 (secteur par secteur, format amiga.amigados) ===
Original : lecteur A -> C:\Users\<ton compte>\Documents\Greaseweazle Studio\Restaurations\Workbench 1.3 - original.adf
Copie    : lecteur A
>>> gw read --drive=A --format=amiga.amigados --revs=5 --retries=10 --seek-retries=2 "C:\…\Workbench 1.3 - original.adf"
Reading c=0-79:h=0-1 revs=5
Format amiga.amigados
T0.0: AmigaDOS (11/11 sectors) from Raw Flux (… flux in …ms)
T0.1: AmigaDOS (11/11 sectors) from Raw Flux (… flux in …ms)
…
Found 1760 sectors of 1760 (100%)
<<< Terminé (code retour : 0, … s, … ligne(s) reçues)
Restauration : original lu en entier, 1760/1760 secteurs.
Restauration : en attente de la disquette de destination dans le lecteur A.
```

Ligne par ligne :

- `=== RESTAURATION : ... ===` : le nom choisi et le mode.
- `Original : lecteur A -> ...` : le lecteur qui lit et le fichier qui reçoit la lecture. `Copie : lecteur A` : le lecteur qui écrira.
- `>>> gw read ...` : la commande envoyée à gw.
  - `--drive=A` : lecteur A.
  - `--format=amiga.amigados` : décoder chaque piste comme une disquette AmigaDOS, 11 secteurs de 512 octets par piste.
  - `--revs=5` : lire 5 tours de disque par piste.
  - `--retries=10` : relire jusqu'à 10 fois une piste à laquelle il manque des secteurs.
  - `--seek-retries=2` : recommencer 2 fois cette série, après avoir renvoyé la tête au cylindre 0 puis l'avoir ramenée sur la piste ; soit 3 séries au total.
  - le fichier `.adf` à créer.
- `Reading c=0-79:h=0-1 revs=5` : gw annonce les cylindres 0 à 79, les têtes 0 et 1, et 5 tours. `Format amiga.amigados` rappelle le format de décodage.
- `T0.0: AmigaDOS (11/11 sectors) from Raw Flux (...)` : piste `T0.0`, soit cylindre 0, tête 0. Ses 11 secteurs sur 11 ont été décodés à partir du flux lu ; les nombres entre parenthèses donnent le nombre de transitions magnétiques et la durée lue.
- Si une piste est incomplète, sa ligne se répète avec ` (Retry #1.1)`, ` (Retry #1.2)`... : série 1, relecture 1, 2... Si gw abandonne, il écrit `Giving up: N sectors missing`. Ici, ce n'est pas arrivé.
- gw imprime ensuite une grille, un point par secteur lu, un `X` par secteur manquant, puis `Found 1760 sectors of 1760 (100%)` : 1 760 secteurs trouvés sur 1 760, soit 80 cylindres × 2 têtes × 11 secteurs.
- `<<< Terminé (code retour : 0, ...)` : gw a fini sans erreur.
- `Restauration : original lu en entier, 1760/1760 secteurs.` : la vérification de l'étape 2 est réussie.
- `Restauration : en attente de la disquette de destination dans le lecteur A.` : la pause du changement de disquette, l'étape 3, commence.

À l'écran : ✓ « Lire la disquette d'origine - Workbench 1.3 - original.adf » et ✓ « Vérifier la lecture - 1760/1760 secteurs lus ». Le fichier `Workbench 1.3 - original.adf` fait 901 120 octets, soit 1 760 × 512.

**Changement de disquette (étapes 3 et 4)**

1. Le son d'alerte retentit et l'encadré jaune demande de retirer l'original. Retire-le et range-le.
2. Insère la disquette vierge, fenêtre de protection fermée.
3. Clique « Continuer ».

L'application lit le cylindre 0 de la disquette vierge avec `gw read --drive=A --format=amiga.amigados --tracks=c=0:h=0-1 --revs=3 --retries=2`, dans un fichier temporaire. Ses secteurs ne correspondent pas à ceux de l'original : l'étape 4 affiche ✓ « ce n'est pas l'original ».

**Calibration (étape 5)**

Le journal annonce :

```
Écriture lente : image entière, profil Auto, pré-effacement, effacement des pistes vides, vérification gw, 10 retries, tête 0 puis tête 1, contrôle de toutes les pistes, 3 passes de réécriture.
Restauration : calibration par tête en test fin (aucune calibration par tête).
Restauration : écriture tête par tête, 20 essais par piste, contrôle de toutes les pistes (5 passes au plus).
Aucune calibration par tête pour la famille Standard 2 us : calibration automatique, puis écriture.
```

- La première ligne décrit les réglages habituels du bouton « Écriture lente ». La troisième montre les valeurs plus strictes de la restauration, qui les remplacent : 20 essais au lieu de 10, 5 passes au lieu de 3.
- `aucune calibration par tête` : c'est la première fois, la calibration est donc nécessaire.
- `famille Standard 2 us` : la famille de densité des disquettes Amiga ordinaires, celle de l'ADF.

La fenêtre « Calibration precomp » s'affiche. Clique « OK » : la disquette vierge reçoit plusieurs passes du motif de test sur les cylindres 0 à 79. À la fin, l'étape 5 affiche ✓ « refaite (aucune calibration par tête) ».

**Écriture (étape 6)**

Le journal montre deux commandes, une par tête :

```
>>> gw write --drive=A --pre-erase --erase-empty --retries=20 --format=amiga.amigados --precomp <profil tête 0> --tracks=h=0 "C:\…\Workbench 1.3 - original.adf"
…
>>> gw write --drive=A --pre-erase --erase-empty --retries=20 --format=amiga.amigados --precomp <profil tête 1> --tracks=h=1 "C:\…\Workbench 1.3 - original.adf"
```

- `--pre-erase` : effacer chaque piste juste avant de l'écrire.
- `--erase-empty` : effacer aussi les pistes absentes de l'image. Un ADF les contient toutes : rien de plus n'est effacé.
- `--retries=20` : si gw n'arrive pas à relire correctement une piste qu'il vient d'écrire, il la réécrit, 20 fois au plus.
- `--format=amiga.amigados` : l'image est un ADF Amiga.
- `--precomp <profil>` : la précompensation de cette tête, une valeur en nanosecondes par cylindre, issue de la calibration.
- `--tracks=h=0`, puis `--tracks=h=1` : toute la tête 0, puis toute la tête 1.

Chaque commande se termine par `All tracks verified` : gw a relu et validé chaque piste juste après l'avoir écrite. L'application ajoute « Écriture : aucune piste n'a nécessité de retry. », ou « Pistes ayant nécessité des retries : » suivi des pistes réécrites par gw.

**Contrôle et comparaison (étapes 7 et 8)**

```
Contrôle après écriture : relecture en flux de 160 piste(s) de l'image (3 tours).
…
Contrôle complet : 160 piste(s) mesurée(s), 160 saine(s), 0 à surveiller, 0 critique(s) ou illisible(s).
CONTRÔLE APRÈS ÉCRITURE : 160/160 pistes saines
>>> gw read --drive=A --format=amiga.amigados --retries=0 "C:\…\Workbench 1.3 - copie relue.adf"
…
Restauration : copie IDENTIQUE à l'original, 1760 secteurs relus du premier coup.
RESTAURATION RÉUSSIE
Rapport     : C:\…\Workbench 1.3 - rapport.txt
```

- Les 160 pistes écrites, 80 cylindres × 2 têtes, sont relues par des commandes `gw read --revs=3`, dont la sortie est remplacée ici par `…`. Elles sont toutes saines : aucune réécriture n'a été nécessaire.
- La copie est relue une dernière fois, sans aucun nouvel essai (`--retries=0`), puis comparée à l'original : identique.

À l'écran, les huit étapes sont en ✓ et l'encadré vert affiche « RESTAURATION RÉUSSIE » puis « La copie a été écrite tête par tête, toutes ses pistes sont saines et elle est identique à l'original, secteur par secteur. ».

**Les fichiers obtenus**, dans `Documents\Greaseweazle Studio\Restaurations` :

```
Workbench 1.3 - original.adf      la sauvegarde de ton original (901 120 octets)
Workbench 1.3 - copie relue.adf   la copie, relue après écriture
Workbench 1.3 - rapport.txt       le rapport
```

`Workbench 1.3 - original.adf` est une image Amiga standard : tu peux l'ouvrir dans un émulateur, ou l'écrire plus tard sur une autre disquette. Le rapport est décrit dans « Détails techniques ».

**La fois suivante**, l'étape 5 affiche ✓ « calibration existante, à jour » et la restauration passe directement à l'écriture.

## Exemple 2 : jeu protégé contre la copie, deux lecteurs

Tu as un jeu sur disquette protégée contre la copie. Deux lecteurs 3,5" sont branchés sur la même nappe PC avec twist : A pour l'original, B pour la copie.

**Réglages**

1. Protège l'original et insère-le dans le lecteur A. Insère la disquette vierge, non protégée, dans le lecteur B.
2. Dans l'onglet « Restauration » :
   - « 1. Disquette d'origine » : « Lecteur : » `A`, « Format : » « Copie exacte du flux (disquette protégée ou format inconnu) » ;
   - « 2. Disquette de destination » : « Lecteur : » `B` ;
   - « 3. Sauvegarde de l'original » : « Nom : » `Jeu protégé`.
3. Clique « RESTAURER LA DISQUETTE ». La confirmation commence par « Restauration (copie exacte du flux, sans précompensation ni comparaison par secteur). » puis « Le lecteur A lit l'original et le lecteur B écrit la copie. ». Clique « OK ».

**Lecture (étapes 1 et 2)**

```
=== RESTAURATION : Jeu protégé (copie exacte du flux, sans précompensation ni comparaison par secteur) ===
Original : lecteur A -> C:\…\Jeu protégé - original.scp
Copie    : lecteur B
>>> gw read --drive=A --revs=5 "C:\…\Jeu protégé - original.scp"
Reading c=0-81:h=0-1 revs=5
T0.0: Raw Flux (… flux in …ms)
…
Restauration : flux de l'original, 164 pistes : … saines, … à surveiller, … critiques.
```

- Pas de `--format` : gw n'essaie pas de décoder les secteurs. Il enregistre le flux de chaque piste, sur 5 tours, dans un fichier `.scp`, le format de référence pour archiver une disquette.
- `Reading c=0-81:h=0-1` : sans format, gw lit les cylindres 0 à 81, deux de plus qu'une disquette standard, soit 164 pistes.
- `T0.0: Raw Flux (...)` : la piste a été lue telle quelle, sans décodage, donc sans relecture.
- La dernière ligne classe chaque piste selon la qualité du signal, avec les mêmes critères que l'onglet « Qualité & alignement » : saine, à surveiller ou critique.

À l'écran, l'étape 2 affiche ✓ si aucune piste n'est critique, sinon « ! » avec ces chiffres. Quelques pistes critiques ne sont pas forcément un problème : ce peuvent être les pistes de la protection, ou les cylindres 80 et 81, qu'une disquette de 80 cylindres n'utilise pas.

La restauration s'arrête à cette étape, sans rien écrire, si aucune piste n'est saine ou si plus de la moitié des pistes sont critiques : « lecture sans données exploitables : N piste(s) critique(s) sur M. Disquette vierge, lecteurs inversés ou têtes sales ? ».

**Changement de disquette (étape 3)**

Il n'y a rien à échanger, mais la pause a lieu quand même. L'encadré jaune dit : « Vérifie que la disquette de DESTINATION est dans le lecteur B : tout son contenu sera remplacé. Puis clique « Continuer ». ». S'il y a des pistes critiques, il commence par « N piste(s) critique(s) dans la lecture : normal pour une protection, sinon nettoie le lecteur et relance. ».

- Si la disquette n'est pas protégée contre la copie et que des pistes sont critiques, ton lecteur est peut-être sale : clique « Annuler », nettoie les têtes et relance.
- Sinon, clique « Continuer ». Avec deux lecteurs, aucune question n'est posée : l'original reste dans le lecteur A, qui n'est plus utilisé.

**Écriture et contrôle (étapes 4 à 8)**

- Étape 4 : « – » « non applicable à une copie de flux ». La vérification du cylindre 0 a besoin d'un format.
- Étape 5 : « – » « non applicable à une copie de flux ». gw n'applique pas de précompensation à un flux recopié tel quel : la calibration ne servirait à rien.
- Étape 6 : deux commandes `gw write --drive=B --pre-erase --retries=20 ... --tracks=h=0` puis `--tracks=h=1`, sur le fichier `.scp`.
  - Pas de `--erase-empty` : seules les pistes présentes dans le flux sont écrites, comme l'annonce la ligne « Nombre de faces de l'image inconnu : effacement des pistes vides désactivé (seules les pistes présentes dans l'image sont écrites). ».
  - Chaque commande se termine par `No tracks verified (Reason: Verify unavailable)` : gw ne sait pas vérifier un flux, c'est normal.
- Étape 7 : toutes les pistes écrites sont relues sur 3 tours et notées. Les pistes faibles sont réécrites, 5 passes au plus. C'est le seul contrôle de qualité de la copie.
  - Les pistes déjà critiques sur l'original ne sont ni réécrites ni comptées : une copie ne peut pas être meilleure que son modèle. Le journal les cite : « Contrôle : N piste(s) déjà critique(s) sur l'original, non comptée(s) : ... ».
- Étape 8 : « – » « non applicable à une copie de flux ». Sans format, il n'y a pas de secteurs à comparer.

**Les deux issues possibles**

- « RESTAURATION RÉUSSIE », suivie de : « Le flux a été recopié et toutes les pistes de la copie sont saines. Sans format, la copie n'est pas comparée secteur par secteur : essaie-la sur la machine d'origine. ». Fais-le : c'est le seul vrai test d'une disquette protégée.
- « RESTAURATION ÉCHOUÉE : N piste(s) faible(s) : ... », avec la liste des pistes. Ce sont des pistes saines ou « à surveiller » sur l'original, mais faibles sur la copie.
  - Essaie une autre disquette de destination.
  - Une piste de protection volontairement instable, classée « à surveiller » sur l'original, peut rester faible quoi qu'il arrive : essaie quand même la copie sur la machine d'origine avant de conclure.

Les fichiers obtenus sont `Jeu protégé - original.scp` et `Jeu protégé - rapport.txt` : pas de « copie relue » en copie de flux. Le `.scp` est une archive complète de ton original, protection comprise.

## Si ça ne marche pas

**L'original est illisible.** Le verdict est « RESTAURATION ÉCHOUÉE : N secteur(s) illisible(s) sur l'original (pistes ...) : une copie fidèle est impossible. Nettoie les têtes du lecteur et relance, ou choisis « Copie exacte du flux » si la disquette est protégée contre la copie. ». Il est suivi de « Rien n'a été écrit : la disquette de destination n'a pas été touchée. ».

- Nettoie les têtes du lecteur, puis relance. Un autre lecteur lit parfois mieux une disquette difficile.
- Si presque tous les secteurs sont illisibles, vérifie le « Format : » : une disquette PC lue en `amiga.amigados` donne ce résultat.
- Si la disquette est protégée, relance avec « Copie exacte du flux ».
- Le message « gw n'a imprimé aucun bilan de secteurs : format incorrect, ou disquette illisible ? » a les mêmes causes.
- En copie de flux, l'équivalent est « lecture sans données exploitables : N piste(s) critique(s) sur M. Disquette vierge, lecteurs inversés ou têtes sales ? ». Vérifie que l'original est dans le lecteur choisi en « 1. Disquette d'origine » et la disquette vierge dans l'autre, puis nettoie les têtes.
- « flux haute densité : une copie de flux ne pourrait pas être contrôlée. Choisis un format haute densité (amiga.amigados_hd, ibm.1440) pour une copie vérifiée secteur par secteur. » : relance avec l'un de ces deux formats.

**La copie est différente de l'original.** L'étape 8 passe en ✗ et le verdict dit « RESTAURATION ÉCHOUÉE : N secteur(s) différent(s) sur 1760, dont M non relu(s) du premier coup ; pistes ... ».

- Le conseil affiché s'applique : « Essaie une autre disquette de destination ; si le problème persiste, nettoie les têtes du lecteur. ».
- Ta sauvegarde `... - original.adf` est complète et vérifiée. Tu peux l'écrire sur une autre disquette avec le bouton « Écriture lente » de la Bibliothèque sans relire l'original, mais avec des règles moins strictes et sans comparaison finale, voir [Écriture lente](Écriture-lente). Pour garder les règles strictes, relance une restauration.

**Des pistes restent faibles.** L'étape 7 passe en ✗ et le verdict dit « RESTAURATION ÉCHOUÉE : N piste(s) faible(s) : ... ».

- Avec un format : la disquette de destination est probablement fatiguée. Recommence avec une autre.
- En copie de flux : voir les « deux issues possibles » de l'exemple 2. Les pistes déjà critiques sur l'original ne figurent pas dans cette liste.
- Le détail de chaque piste est dans l'onglet « Qualité & alignement », voir [Contrôle après écriture](Contrôle-après-écriture).

**La calibration a été refusée ou n'a pas abouti.** L'étape 5 passe en ✗.

- « l'écriture n'a pas démarré (calibration refusée ou annulée ? voir le journal) » : le plus souvent, tu as cliqué « Annuler » dans la fenêtre « Calibration precomp ». Le journal indique alors « Écriture annulée : la calibration n'a pas été lancée. ». Rien n'a été écrit : relance et accepte la calibration.
- « calibration interrompue » ou « calibration sans mesure exploitable » : essaie une autre disquette de destination, puis voir [Précompensation et calibration](Précompensation-et-calibration).
- Si l'étape 5 affiche « ! » avec « faite, non convergée sur une tête : voir le journal », la restauration continue. Le verdict final dit si la copie est bonne.

**La disquette est protégée en écriture, absente, ou ce n'est pas le bon lecteur.** Le verdict est souvent « RESTAURATION ÉCHOUÉE : opération gw incomplète : disquette protégée en écriture, absente, ou lecteur en défaut ? Voir le journal ».

- Destination protégée en écriture : le journal contient une ligne de gw qui commence par `Command Failed:` et se termine par `Disk is Write Protected`. Ferme la fenêtre de protection de la disquette 3,5", ou découvre l'encoche d'une 5,25", puis relance. La relance relit l'original et enregistre de nouveaux fichiers, suffixés « (2) » si tu gardes le même « Nom : ».
- Dans le lecteur de destination, avec un format : l'encadré jaune revient avec « Aucune disquette lisible n'a été détectée dans le lecteur de destination. ». Insère la disquette et clique « Continuer ».
- Dans le lecteur d'origine : le verdict est « RESTAURATION ÉCHOUÉE : la lecture n'a produit aucun fichier (disquette absente ou lecteur incorrect ?) » ou « ... : opération gw incomplète : ... ». Vérifie la disquette et la lettre du lecteur (A/B ou 0/1/2 selon la nappe), puis relance.
- En copie de flux, une destination vide arrête la restauration à l'écriture avec « opération gw incomplète : ... » ou « gw a retourné le code N, voir le journal ».

Pour les autres messages, voir [Dépannage](Dépannage).

## Détails techniques

### Commandes gw

Ordre des options d'une lecture : `--drive` (et `--device` si le champ « COM : » est rempli), puis les options de lecteur de l'onglet « Écriture », puis celles de l'étape. Une écriture place `--pre-erase`, `--erase-empty` et `--retries` juste après `--drive`, puis les options de lecteur et `--format`, puis `--precomp` et `--tracks`. Si le champ « Pistes : » de l'onglet « Écriture » contient des éléments de géométrie du lecteur (`step`, `hswap`, `h0.off`, `h1.off`), ils sont ajoutés en `--tracks=` aux lectures de l'original, de la sonde et de la relecture finale, et conservés par l'écriture.

| Étape | Commande, mode secteur | Commande, copie de flux |
|---|---|---|
| 1. Lecture de l'original | `gw read --format=F --revs=5 --retries=10 --seek-retries=2 "<nom> - original.<ext>"` | `gw read --revs=5 "<nom> - original.scp"` |
| 4. Sonde de la destination | `gw read --format=F --tracks=c=0:h=0-1 --revs=3 --retries=2 "%TEMP%\GreaseweazleGUI\restore-probe-<date>.<ext>"` | aucune |
| 5. Calibration | celle de l'[Écriture lente](Écriture-lente), test fin | aucune |
| 6. Écriture | `gw write --pre-erase [--erase-empty] --retries=20 --format=F --precomp <tête h> --tracks=h=0`, puis `h=1` | `gw write --pre-erase --retries=20 [--precomp ...] --tracks=h=0`, puis `h=1` |
| 7. Contrôle | `gw read --revs=3 --tracks=<pistes écrites> "%TEMP%\GreaseweazleGUI\check-r<passe>-<n>.scp"`, puis réécritures ciblées avec `--pre-erase` | idem |
| 8. Relecture finale | `gw read --format=F --retries=0 "<nom> - copie relue.<ext>"` | aucune |

- Avec `--retries=10 --seek-retries=2`, gw fait jusqu'à 3 séries de 10 relectures d'une piste incomplète. Entre deux séries, il ramène la tête au cylindre 0 puis sur la piste. Chaque relecture porte sur au moins 3 tours. Le rapport l'écrit « 10 essais x 3 séries ».
- `--retries` de `gw write` est le nombre de réécritures après un échec de la vérification gw. Sans vérification, en copie de flux, il ne sert pas : seul le contrôle de toutes les pistes rattrape une piste faible.
- Extension selon le format : `.adf` pour `amiga.*`, `.st` pour `atarist.*`, `.img` pour `ibm.*`, `.scp` en copie de flux.
- Si `--precomp` figure dans une écriture de flux (profil Auto), gw ne l'applique pas à un flux écrit tel quel.

### Réglages appliqués pendant la restauration

L'écriture passe par l'onglet « Écriture », réglé le temps de la restauration :

- image : le fichier `... - original` ;
- format : celui de la restauration (`(auto)` en copie de flux) ;
- « Écriture lente », « Pré-effacer chaque piste » et « Contrôler toutes les pistes » cochés ;
- « Effacer les pistes vides » coché seulement si le nombre de faces de l'image est connu (ADF) ;
- « Sans vérification » décoché ;
- « Essais : » 20, « Passes de réécriture : » 5 ;
- précompensation cochée, profil Auto ;
- « Calibration précomp : » sur « Test fin : tous les cylindres ».

À la fin, succès ou échec, l'onglet « Écriture » et le lecteur du bandeau retrouvent leur état d'avant. Les calibrations obtenues restent enregistrées.

Les options de lecteur de l'onglet « Écriture » s'appliquent à toutes les lectures et écritures de la restauration : « Flippy (--reverse) », « Densel : » et « Fake index : ». Le champ « Diskdefs : » n'est transmis qu'aux écritures. Avec « Secteurs durs (--hard-sectors) » ou « TG43 lecteur 8 pouces (--gen-tg43) » cochés, la restauration est refusée, voir plus bas.

### Lecture et vérification en mode secteur

- L'application lit les lignes de gw `Tc.h: ... (n/m sectors) ...`, `Tc.h: Giving up: N sectors missing` et `Found X sectors of Y (Z%)`.
- Elle cherche aussi dans le fichier lu les blocs de 512 octets que gw remplit du motif `-=[BAD SECTOR]=-` à la place d'un secteur manquant.
- Le nombre de secteurs illisibles retenu est le plus grand des deux comptes : un seul suffit pour arrêter la restauration avant toute écriture.
- La liste des pistes (`cylindre.tête`) est tronquée au-delà de 24 entrées, avec ` ... (+N)`.
- Sans ligne `Found`, la restauration s'arrête avec « gw n'a imprimé aucun bilan de secteurs : format incorrect, ou disquette illisible ? ».
- Le fichier de l'original reste enregistré même après un échec, motifs `BAD SECTOR` compris.

### Lecture en copie de flux

- Chaque piste du `.scp` est analysée comme dans l'onglet « Qualité & alignement » :
  - saine : erreurs hors classe ≤ 3, aucun trou de signal, stabilité entre tours ≤ 2, jitter < 120 ns ;
  - à surveiller : erreurs ≤ 20, trous ≤ 1, stabilité ≤ 10, jitter < 250 ns ;
  - critique : au-delà, ou piste illisible.
- Aucune piste saine, ou plus de la moitié de pistes critiques : arrêt avant toute écriture, « lecture sans données exploitables : ... ».
- Sinon, la décision de continuer revient à l'utilisateur, au changement de disquette. Les pistes critiques sont mémorisées pour le contrôle de l'étape 7.
- Un flux haute densité est refusé à l'étape 2 : sans précompensation, sans vérification gw et sans contrôle des pistes, rien ne serait vérifié. Le message conseille `amiga.amigados_hd` ou `ibm.1440`.
- « flux illisible : ... » ou « aucune piste dans le flux lu. » arrêtent aussi la restauration.
- Avec un seul lecteur, « Continuer » demande une confirmation Oui / Non, « Non » par défaut, puisqu'aucune sonde ne peut reconnaître l'original.

### Sonde de la destination

- Lecture des deux pistes du cylindre 0, 3 tours, 2 relectures au plus, dans un fichier temporaire.
- Comparaison secteur par secteur avec le début de l'original, sur 2 × secteurs par piste × 512 octets, soit 11 264 octets pour `amiga.amigados`.
- Un secteur que la sonde n'a pas pu relire, rempli par gw du motif `-=[BAD SECTOR]=-`, est ignoré.
- La disquette est prise pour l'original si au moins un secteur a été relu et que tous les secteurs relus sont identiques, même si l'original est abîmé ailleurs. Une disquette vierge, dont aucun secteur n'est lisible, passe donc.
- Original détecté : l'écriture est refusée et le bouton « Écraser quand même » apparaît, sur une seconde ligne. Il disparaît dès que l'on clique « Continuer ».
- Pas de fichier, erreur gw ou lecture incomplète : retour à la pause, sans échec.

### Calibration

La calibration par tête est refaite, en test fin, si les courbes par tête de la famille de l'image (Standard 2 µs pour les formats double densité de la liste) sont dans l'un de ces cas. Le motif est inscrit dans le journal et dans le détail de l'étape 5 :

- « aucune calibration par tête » ;
- « calibration mesurée sur le contenu d'une image » : ancienne calibration, antérieure au motif de test ;
- « courbes par tête antérieures à la calibration commune » ;
- « courbes mesurées sur le lecteur X » : mesurées sur une autre lettre ou un autre numéro de lecteur que la destination ;
- « calibration précédente non convergée ».

L'application ne reconnaît un lecteur qu'à sa lettre ou à son numéro. Après avoir remplacé le lecteur physique, efface les calibrations, voir [Précompensation et calibration](Précompensation-et-calibration).

Calibration interrompue, sans mesure exploitable, ou écriture qui ne démarre pas après elle : la restauration s'arrête avec « calibration interrompue », « calibration sans mesure exploitable » ou « l'écriture n'a pas démarré après la calibration, voir le journal ».

### Contrôle et comparaison

- Le contrôle est celui de [Contrôle après écriture](Contrôle-après-écriture), avec 5 passes de réécriture au plus.
- En copie de flux, les pistes critiques sur l'original sont mesurées mais ni comptées comme faibles ni réécrites. Le journal les liste : « Contrôle : N piste(s) déjà critique(s) sur l'original, non comptée(s) : ... ». Le total du bilan « CONTRÔLE APRÈS ÉCRITURE : n/n pistes saines » les inclut.
- Si plus de la moitié des pistes sont faibles au premier contrôle, à partir de 20 pistes, aucune réécriture n'est lancée.
- La comparaison finale porte sur chaque bloc de 512 octets de la copie relue et de l'original.
- « non relu(s) du premier coup » compte les secteurs manquants à la relecture, remplis du motif `-=[BAD SECTOR]=-`.
- « relecture de la copie impossible » : gw n'a produit aucun fichier.

### Haute densité

Avec `amiga.amigados_hd` (ADF de 1 802 240 octets, 22 secteurs par piste) ou `ibm.1440` :

- la calibration est marquée « – » avec « non applicable : format haute densité ... » ; l'écriture se fait avec le profil de précompensation courant ;
- le contrôle de toutes les pistes est marqué « – » avec « non applicable à ce format » : l'analyse de flux est calibrée pour le MFM double densité ;
- la sonde, la vérification gw et la comparaison finale sont faites.

Le verdict « RESTAURATION RÉUSSIE » repose alors sur la vérification gw et sur la comparaison. Son texte le dit : « La copie a été écrite tête par tête et elle est identique à l'original, secteur par secteur. Le contrôle des pistes ne s'applique pas à ce format (haute densité). ».

En copie de flux, une disquette haute densité est refusée à l'étape 2, voir « Lecture en copie de flux ».

La liste des formats et des limites de chaque fonction est dans [Formats et limites](Formats-et-limites).

### Fichiers et rapport

| Fichier | Contenu |
|---|---|
| `<nom> - original.<ext>` | lecture de l'original : `.adf`, `.st`, `.img`, ou `.scp` en copie de flux |
| `<nom> - copie relue.<ext>` | relecture finale de la copie, mode secteur seulement |
| `<nom> - rapport.txt` | rapport texte, UTF-8 |

- Un « Dossier : » relatif est pris par rapport au dossier de l'application.
- Les caractères interdits dans un nom de fichier sont remplacés par `_`.
- Rien n'est jamais écrasé : si `<nom> - original.<ext>` existe déjà, le nom devient `<nom> (2)`, puis `<nom> (3)`...
- Le rapport est écrit en fin de restauration, réussie ou non.

Rapport de l'exemple 1 :

```
Greaseweazle Studio v12.0 - rapport de restauration
Date        : 15/10/2026 14:52, durée … min
Disquette   : Workbench 1.3
Mode        : secteur par secteur, format amiga.amigados
Lecteurs    : origine A, destination A
Original lu : C:\Users\<ton compte>\Documents\Greaseweazle Studio\Restaurations\Workbench 1.3 - original.adf
Copie relue : C:\Users\<ton compte>\Documents\Greaseweazle Studio\Restaurations\Workbench 1.3 - copie relue.adf
Règles      : lecture 5 tours, 10 essais x 3 séries ; écriture tête par tête, calibration par tête en test fin si besoin, pré-effacement, vérification gw, 20 essais par piste ; contrôle de toutes les pistes, 5 passes de réécriture au plus ; relecture finale sans nouvel essai.

Étapes :
  [OK]    Lire la disquette d'origine : Workbench 1.3 - original.adf
  [OK]    Vérifier la lecture : 1760/1760 secteurs lus
  [OK]    Changer de disquette
  [OK]    Vérifier la disquette de destination : ce n'est pas l'original
  [OK]    Calibrer le lecteur, tête par tête : refaite (aucune calibration par tête)
  [OK]    Écrire la tête 0 puis la tête 1
  [OK]    Contrôler toutes les pistes : 160/160 pistes saines
  [OK]    Comparer la copie à l'original : identique, 1760 secteurs

CONTRÔLE APRÈS ÉCRITURE : 160/160 pistes saines

Verdict     : RESTAURATION RÉUSSIE
```

- `Date` : date et heure de fin. `durée` : en minutes, avec une décimale.
- `Copie relue` : absente en copie de flux.
- `Règles` : texte identique dans les deux modes. Il décrit aussi la calibration, la vérification gw et la relecture finale, qui ne s'appliquent pas à une copie de flux.
- `Étapes` : une ligne par étape, avec son détail.
  - `[OK]` réussie, `[ECHEC]` échec, `[-]` non applicable, `[!]` à surveiller ;
  - `[ ]` non atteinte ;
  - `[>]` en cours au moment du rapport.
- La ligne `CONTRÔLE APRÈS ÉCRITURE` n'apparaît que si le contrôle a eu lieu.
- `Verdict` : celui de l'écran, sans la phrase d'explication.

Le texte gris « Règles appliquées à la copie : ... » de l'onglet est lui aussi le même dans les deux modes.

### Verdicts

**Réussite.** La restauration est réussie si le contrôle de toutes les pistes, quand il a eu lieu, n'a laissé aucune piste faible. En mode secteur, la comparaison doit en plus avoir trouvé une copie identique.

**Échec en fin de parcours.** Sinon, le verdict est « RESTAURATION ÉCHOUÉE : » suivi des raisons, séparées par « ; ». Il est complété par « Essaie une autre disquette de destination ; si le problème persiste, nettoie les têtes du lecteur. Le détail est dans le rapport. ».

**Arrêt en cours de route.** Un arrêt avant la fin donne « RESTAURATION ÉCHOUÉE : » suivi de la cause, complété par :

- « Rien n'a été écrit : la disquette de destination n'a pas été touchée. » si l'arrêt a lieu aux étapes 1 ou 2 ;
- « Le détail est dans le journal et dans le rapport. » sinon. Un arrêt pendant la pause du changement de disquette, ou au refus de la calibration, laisse aussi la destination intacte : l'écriture n'avait pas commencé.

Autres causes possibles :

- « gw a retourné le code N, voir le journal » ;
- « gw n'a pas pu être lancé » ;
- « contrôle des pistes indisponible » ;
- « erreur gw pendant le contrôle des pistes » ;
- « contrôle des pistes interrompu » ;
- « erreur interne : ... » ;
- « fenêtre fermée pendant la restauration » ;
- « séquence arrêtée sans suite, voir le journal » : un chien de garde arrête la restauration si plus aucune commande, étape, calibration ou contrôle n'est en cours pendant plus de 5 secondes hors de la pause.

### Refus au départ et verrouillage

Le bouton « RESTAURER LA DISQUETTE » refuse de démarrer, avec un message :

- si une opération est déjà en cours : « Une opération est déjà en cours : attends sa fin ou clique « Arrêter ». » ;
- si `gw.exe` est introuvable ;
- si le module d'analyse de flux n'a pas pu être compilé : « Restauration impossible : le module d'analyse de flux n'a pas pu être compilé, le contrôle strict des pistes n'est donc pas disponible. » ;
- si « Secteurs durs » ou « TG43 » sont cochés dans l'onglet « Écriture » ;
- si le dossier de sauvegarde ne peut pas être créé : « Dossier de sauvegarde inaccessible : ... ».

Pendant la restauration :

- les autres onglets, les trois cadres, le bouton « RESTAURER LA DISQUETTE », le choix « Lecteur » du bandeau et la case « Mode expert » sont désactivés ;
- « Enregistrer » et « Réinitialiser » sont désactivés, et les réglages temporaires de l'onglet « Écriture » ne sont pas enregistrés dans la configuration ;
- pendant une commande gw, tout l'onglet est inactif : « Arrêter » est alors le seul moyen d'interrompre ;
- pendant la pause, « Arrêter » est inactif : on interrompt avec « Annuler ».
