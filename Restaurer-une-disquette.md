# Restaurer une disquette

L'onglet « Restauration » copie une disquette d'origine sur une disquette vierge, avec les contrôles les plus stricts de l'application. Sur cet onglet, la touche F1 ou le bouton « Aide » du bandeau ouvrent cette page.

![Onglet Restauration réglé pour une disquette Amiga, avant de lancer](images/restauration.png)

*L'onglet « Restauration » réglé pour une disquette Amiga, avant le lancement : à droite, les huit étapes, dont « Calibrer le lecteur si nécessaire », puis le texte gris des règles appliquées à la copie. Capture faite avec un gw simulé.*

## En bref

Cet onglet réalise une copie fidèle d'une disquette importante pour vous : un jeu, une disquette système, vos données. Il lit l'original et en conserve une sauvegarde sur votre PC. Il écrit ensuite la copie sur une disquette vierge, la relit et la compare à l'original : il vous suffit de changer de disquette lorsqu'il vous le demande. Le verdict final est sans ambiguïté, « RESTAURATION RÉUSSIE » ou « RESTAURATION ÉCHOUÉE » avec la raison, et l'opération dure de quelques minutes à plus d'une demi-heure selon la calibration et l'état des disquettes. Si aucune calibration n'existe encore pour ce type de disquette, l'application calibre le lecteur de destination avant la première écriture ; les restaurations suivantes réutilisent cette calibration et ne la refont jamais. Seule exception : après une mise à jour de Greaseweazle Studio, les calibrations faites par la version précédente sont abandonnées, et la première restauration recalibre donc le lecteur. Certaines protections contre la copie, dites à « bits faibles », ne peuvent pas être reproduites par une restauration : l'application les détecte en copie exacte du flux, vous prévient et le précise dans le verdict.

## Pas à pas

### Ce qu'il vous faut

- Votre carte Greaseweazle branchée, et « gw.exe prêt » en haut à droite de la fenêtre : l'application a trouvé gw.exe. La carte « Tester le Greaseweazle » de l'onglet « Accueil » vérifie que la carte répond. Sinon, consultez [Installation](Installation) et [Premiers pas](Premiers-pas).
- Un lecteur de disquette, ou deux :
  - **un seul lecteur** : il lit l'original, puis vous insérez la disquette vierge à sa place lorsque l'application vous le demande ;
  - **deux lecteurs sur la même nappe**, le câble plat qui les relie à la carte (A et B, ou 0 et 1) : l'un lit l'original, l'autre écrit la copie.
- La disquette d'origine.
- Une disquette de destination, vierge ou « à sacrifier » : tout son contenu sera remplacé. Choisissez-la de préférence du même type que l'original, par exemple une double densité (DD) pour une disquette Amiga standard.
- Facultatif, si aucune calibration n'existe encore, par exemple pour une toute première restauration ou pour la première après une mise à jour de l'application : une **disquette sacrifiée**, c'est-à-dire une disquette sans valeur que vous acceptez d'user, du même type que la destination. La calibration écrit plusieurs fois un motif de test sur les mêmes pistes ; cette disquette peut le recevoir à la place de votre disquette de destination, voir la section « 5. Laissez l'application écrire ». Ce ne doit jamais être l'original.

Les termes techniques de cette page (piste, secteur, flux, précompensation...) sont expliqués à leur première apparition, et tous sont repris dans le [Glossaire](Glossaire).

### Protégez l'original

Avant de commencer, protégez la disquette d'origine en écriture : même une erreur de manipulation ne pourra plus l'effacer.

- **Disquette 3,5"** : faites glisser le petit volet du coin pour que la fenêtre de protection soit **ouverte**, c'est-à-dire que l'on voit à travers.
- **Disquette 5,25"** : **couvrez** l'encoche sur le côté avec un adhésif.

À l'inverse, la disquette de destination ne doit **pas** être protégée, faute de quoi l'écriture échoue.

### 1. Réglez les trois cadres

Ouvrez l'onglet « Restauration », directement ou par la carte « Restaurer une disquette » de l'onglet « Accueil ». Il est toujours visible, même sans « Mode expert ».

**Cadre « 1. Disquette d'origine »**

- « Lecteur : » : le lecteur qui lit l'original.
  - `A` ou `B` : lecteur branché sur une nappe PC avec twist, la nappe dont quelques fils sont croisés.
  - `0`, `1`, `2` ou `3` : nappe droite, typique d'un lecteur Amiga.

  Il s'agit de la même convention que le choix « Lecteur » du bandeau.
- « Format : » : le mode de lecture de l'original.
  - **Un format de la liste** : `amiga.amigados` (choisi par défaut), `amiga.amigados_hd`, `atarist.720`, `atarist.800`, `atarist.880`, `ibm.360`, `ibm.720` ou `ibm.1440`. Chaque **secteur**, un bloc de 512 octets de données, est lu et vérifié. C'est le choix le plus sûr pour une disquette ordinaire.
  - **« Copie exacte du flux (disquette protégée ou format inconnu) »** : le **flux**, c'est-à-dire le signal magnétique brut, est recopié tel quel. Réservez ce choix aux disquettes protégées contre la copie et aux formats absents de la liste. Voir « Secteur par secteur ou copie exacte du flux ? » plus bas.

  Le texte gris « Conseil : protégez-la en écriture avant de commencer. » vous le rappelle ; son infobulle explique la marche à suivre.

**Cadre « 2. Disquette de destination »**

- « Lecteur : » : le lecteur qui écrit la copie. Avec un seul lecteur, choisissez la même lettre que pour l'origine : l'application vous demandera de changer de disquette entre la lecture et l'écriture.

**Cadre « 3. Sauvegarde de l'original »**

- « Dossier : » : l'emplacement où enregistrer la lecture de l'original, la relecture de la copie et le rapport. S'il est laissé vide, l'application utilise `Documents\Greaseweazle Studio\Restaurations`, créé au besoin. Le bouton à droite ouvre un sélecteur de dossier.
- « Nom : » : le nom des fichiers, par exemple « Workbench 1.3 ». S'il est laissé vide, l'application utilise la date et l'heure, par exemple « disquette 2026-10-15 14h05 ».

Le texte gris à droite résume les contrôles. Il commence par « Règles appliquées à la copie : écriture tête par tête avec la calibration existante du lecteur (calibration par tête si aucune n'existe), ... » : la restauration réutilise la calibration déjà enregistrée, et ne calibre le lecteur que s'il n'en existe aucune. Ces règles sont expliquées plus bas, avec le tableau des règles strictes.

L'application conserve d'une session à l'autre les deux lecteurs, le format et le dossier. Le nom n'est pas conservé. Lorsque la détection des lecteurs, au démarrage ou par la carte « Tester le Greaseweazle » de l'onglet « Accueil », sélectionne un autre lecteur que celui du bandeau, une origine et une destination qui valaient toutes deux l'ancien lecteur passent sur le nouveau, par exemple « Restauration : lecteur A remplacé par 0 (origine et destination). » dans le journal. Avec deux lecteurs différents, l'origine et la destination ne sont jamais modifiées.

### 2. Lancez la restauration

1. Insérez la disquette d'origine, protégée, dans le lecteur d'origine. Avec deux lecteurs, insérez aussi la disquette vierge dans le lecteur de destination.
2. Cliquez sur « RESTAURER LA DISQUETTE ».
3. Une fenêtre « Restauration » résume les opérations à venir :
   - le mode, par exemple « secteur par secteur, format amiga.amigados » ;
   - le rôle de chaque lecteur ;
   - le dossier où la lecture sera enregistrée ;
   - le rappel « La disquette de destination sera entièrement effacée puis écrite. ».
4. Cliquez sur « OK » pour commencer la lecture, ou sur « Annuler » pour revenir aux réglages.

Pendant toute la restauration, les autres onglets, les trois cadres, le choix « Lecteur » du bandeau et la case « Mode expert » sont verrouillés. L'application positionne automatiquement le choix « Lecteur » du bandeau sur le lecteur en cours d'utilisation.

### 3. Suivez les étapes

À droite, la liste « Étapes » progresse automatiquement. Chaque ligne commence par un symbole.

| Symbole | Signification |
|---|---|
| ○ | à faire |
| ▶ | en cours, en gras |
| ✓ | réussie |
| ✗ | échec |
| – | non applicable dans ce cas |
| ! | à surveiller : l'étape est passée, consultez son détail |

Après le nom de l'étape s'affiche un court détail, par exemple « 1760/1760 secteurs lus ». Survolez la ligne pour afficher en entier un détail tronqué. Sous la liste, une ligne bleue indique ce qui se déroule : l'opération et la **piste** en cours, c'est-à-dire l'anneau de données lu ou écrit sur une face, ou l'avancement de la calibration.

Les huit étapes :

1. « Lire la disquette d'origine » : la disquette est lue et enregistrée dans le dossier de sauvegarde.
2. « Vérifier la lecture » : avec un format, tous les secteurs doivent avoir été lus, sinon la restauration s'arrête avant d'écrire quoi que ce soit. En copie de flux, l'application mesure la qualité de chaque piste et repère les pistes qui changent d'un tour à l'autre, signe probable d'une protection contre la copie (voir « Disquettes protégées : pistes non reproductibles » plus bas).
3. « Changer de disquette » : pause, l'application attend votre confirmation.
4. « Vérifier la disquette de destination » : l'application s'assure que vous n'avez pas laissé l'original dans le lecteur.
5. « Calibrer le lecteur si nécessaire » : chaque face de la disquette a sa propre **tête** de lecture-écriture ; les têtes sont numérotées 0 et 1. La **précompensation** est un léger décalage appliqué à l'écriture pour que les bits se relisent correctement, et la **calibration** mesure celle qui convient à votre lecteur. Si une calibration existe déjà pour ce type de disquette, elle est réutilisée telle quelle, jamais refaite. Sinon, après un avertissement, l'application mesure la précompensation de chaque tête.
6. « Écrire la tête 0 puis la tête 1 » : la copie est écrite face par face.
7. « Contrôler toutes les pistes » : chaque piste est relue et notée. Les pistes faibles sont réécrites.
8. « Comparer la copie à l'original » : la copie est relue et comparée, secteur par secteur, à la sauvegarde de l'original.

### 4. Changez de disquette

Après la lecture, la restauration se met en pause. Un son d'alerte retentit, l'onglet « Restauration » s'affiche, et un encadré jaune apparaît à droite.

![Pause du changement de disquette, un seul lecteur](images/restauration-attente.png)

- **Un seul lecteur.** L'encadré indique : « Retirez l'ORIGINAL du lecteur A et rangez-le. Insérez la disquette de DESTINATION : tout son contenu sera remplacé. Puis cliquez sur « Continuer ». » Suivez exactement ces instructions.
- **Deux lecteurs.** L'encadré indique : « Vérifiez que la disquette de DESTINATION est dans le lecteur B : tout son contenu sera remplacé. Puis cliquez sur « Continuer ». »

La lettre est celle de votre lecteur de destination. La barre d'état, en bas, rappelle : « Restauration : changez de disquette, puis cliquez sur « Continuer » dans l'onglet Restauration. ».

En copie exacte du flux, l'encadré peut commencer par un ou deux avertissements sur l'original :

- « N piste(s) critique(s) dans la lecture : normal pour une protection, sinon nettoyez le lecteur et relancez. » ;
- « PROTECTION PROBABLE : N piste(s) de l'original changent d'un tour à l'autre (bits faibles) : une copie ne peut pas les reproduire et risque de ne pas fonctionner. ». Voir « Disquettes protégées : pistes non reproductibles » plus bas.

Cliquez sur « Continuer » lorsque la bonne disquette est en place. « Annuler » interrompt la restauration : à ce stade, rien n'a été écrit.

Cette pause revient aussi après une calibration sur une disquette sacrifiée (voir la section « 5. Laissez l'application écrire »). L'encadré indique alors : « Calibration terminée. Retirez la disquette sacrifiée du lecteur A et insérez la disquette de DESTINATION : tout son contenu sera remplacé. Elle sera de nouveau vérifiée avant l'écriture. Puis cliquez sur « Continuer ». » Cette pause-là a un compte à rebours : sous la liste des étapes, la ligne bleue affiche « Sans réponse, reprise automatique dans 120 s. », mis à jour chaque seconde. Sans clic au bout de 120 s, la restauration reprend seule, comme décrit dans « Calibrer sur une disquette sacrifiée ».

### 5. Laissez l'application écrire

**Vérification de la destination, avec un format.** Avant d'écrire, l'application relit le **cylindre** 0 de la disquette insérée. Un cylindre regroupe les deux pistes situées à la même distance du centre, une par face ; le cylindre 0 est le plus à l'extérieur. Si les secteurs qu'elle parvient à y relire sont identiques à ceux de l'original, il s'agit très probablement de l'original :

- l'écriture est refusée ;
- l'étape 4 passe en ✗ avec « la disquette insérée semble être l'original » ;
- l'encadré jaune revient avec : « ATTENTION : la disquette insérée a le même contenu que l'original sur le cylindre 0, c'est probablement l'ORIGINAL. Changez de disquette. S'il s'agit bien d'une copie à remplacer, cliquez sur « Écraser quand même ». ». Le bouton rouge « Écraser quand même » apparaît sous « Continuer » et « Annuler ».

Deux cas se présentent :

- **Il s'agit bien de l'original** : retirez-le, insérez la disquette vierge et cliquez sur « Continuer ». La vérification est refaite.
- **Il s'agit d'une ancienne copie de la même disquette, à refaire** : cliquez sur « Écraser quand même ». Une confirmation s'affiche, avec « Non » proposé par défaut : « La disquette insérée a le même contenu que l'original : c'est peut-être l'ORIGINAL lui-même. En mode secteur, chaque piste est réécrite au format standard : si la disquette porte une protection contre la copie (piste non standard, bits faibles), elle sera définitivement détruite. Pour une disquette protégée, utilisez « Copie exacte du flux ». Écraser quand même cette disquette ? ». « Oui » lance l'écriture : l'étape 4 affiche alors « ! » avec « contrôle ignoré à votre demande ». « Non » vous ramène à la pause.

Une disquette vierge, ou dont le contenu est différent, passe ce contrôle : l'étape 4 affiche ✓ « ce n'est pas l'original ». Si aucune disquette n'est lisible dans le lecteur de destination, par exemple s'il est vide, l'encadré revient avec « Aucune disquette lisible n'a été détectée dans le lecteur de destination. ». Insérez la disquette et cliquez sur « Continuer ».

**Vérification de la destination, en copie de flux.** Sans format, il n'y a pas de secteurs à comparer. Pendant la lecture de l'original, l'application prend donc une **empreinte** : sur la piste stable la plus riche en données, elle retient 8 courts fragments du signal, chacun présent une seule fois sur la piste. Le journal l'annonce : « Restauration : empreinte de l'original prise sur la piste … (8 blocs de référence) : la disquette de destination y sera comparée. ». Au clic sur « Continuer », l'application relit cette seule piste sur la disquette insérée, sur 2 tours, et y cherche ces fragments. Le journal donne le résultat, par exemple « Restauration : empreinte de la piste … retrouvée 0 fois sur 8 sur la disquette insérée. ».

- **Moins des trois quarts des fragments retrouvés** : la disquette n'est pas l'original. L'étape 4 affiche ✓ « ce n'est pas l'original » et l'écriture commence.
- **Au moins les trois quarts retrouvés** : la disquette porte les mêmes données que l'original, c'est probablement l'original lui-même. L'écriture est refusée, l'étape 4 passe en ✗ avec « la disquette insérée semble être l'original », et l'encadré jaune revient avec : « ATTENTION : la disquette insérée porte les mêmes données que l'original, c'est probablement l'ORIGINAL. Changez de disquette. S'il s'agit d'une ancienne copie à remplacer entièrement, cliquez sur « Annuler », effacez-la (case « Mode expert », onglet Outils, bouton « EFFACER »), puis relancez la restauration. « Écraser quand même » sert à rafraîchir l'original : les cylindres non reproductibles ou critiques ne sont ni réécrits ni contrôlés. ». Le bouton rouge « Écraser quand même » apparaît.

Trois cas se présentent alors :

- **Il s'agit bien de l'original** : retirez-le, insérez la disquette de destination et cliquez sur « Continuer ». La vérification est refaite.
- **Il s'agit d'une ancienne copie, à remplacer entièrement** : elle doit d'abord être effacée, comme l'indique l'encadré. Pendant la restauration, les autres onglets et la case « Mode expert » sont verrouillés : cliquez sur « Annuler », cochez « Mode expert », effacez la disquette avec le bouton « EFFACER » de l'onglet « Outils », puis relancez la restauration depuis le début. Une fois effacée, la disquette ne porte plus l'empreinte de l'original. Ne cliquez pas sur « Écraser quand même » : les cylindres préservés, décrits ci-dessous, garderaient l'ancien contenu et la copie serait incomplète.
- **Vous voulez rafraîchir l'original lui-même**, c'est-à-dire réécrire son contenu sur la même disquette : retirez sa protection en écriture et cliquez sur « Écraser quand même ». Les **cylindres préservés**, ceux qui portent une piste non reproductible ou déjà critique sur l'original, ne seront pas réécrits, pour ne pas détruire une protection : ils restent tels quels et ne sont pas contrôlés. Une confirmation s'affiche, avec « Non » par défaut : « La disquette insérée a le même contenu que l'original : c'est peut-être l'ORIGINAL lui-même. Les cylindres qui portent des pistes non reproductibles ou déjà critiques sur l'original (...) ne seront pas réécrits : leur protection éventuelle est préservée. Les autres pistes seront effacées puis réécrites à partir de la lecture. Écraser quand même cette disquette ? ». Si l'original n'a aucune piste à préserver, la deuxième phrase devient « Aucune piste non reproductible n'a été détectée : toutes les pistes seront effacées puis réécrites à partir de la lecture. ». Si au contraire chaque cylindre devrait être préservé, rien ne peut être écrit et l'écrasement est refusé : « La disquette insérée a le même contenu que l'original. Chaque cylindre (...) porte une piste non reproductible ou critique : aucun cylindre ne peut être réécrit sans détruire la protection. Écriture refusée : insérez une autre disquette. ».

Après « Oui », l'étape 4 affiche « ! » avec « contrôle ignoré à votre demande », et le journal liste les cylindres préservés : « Restauration : écriture sur une disquette identique à l'original : cylindres ... non réécrits (pistes non reproductibles, protection préservée). ». Le rapport les reprend sur la ligne `Préservés`, et un verdict favorable porte la mention « avec réserve », voir « Disquettes protégées : pistes non reproductibles ».

Si aucune piste de l'original ne permet d'empreinte, par exemple parce que ses pistes stables ne contiennent qu'un motif de remplissage répété, le journal l'indique : « Restauration : aucune piste de l'original ne permet une empreinte fiable : la disquette de destination ne pourra pas être comparée à l'original. ». Dans ce cas :

- avec un seul lecteur, « Continuer » affiche une question : « Copie de flux : l'application ne peut pas vérifier que la disquette insérée n'est pas l'original. Avez-vous bien retiré l'ORIGINAL et inséré la disquette de DESTINATION ? ». Le bouton « Non » est proposé par défaut et vous ramène à la pause ; répondez « Oui » uniquement lorsque l'original est rangé ;
- avec deux lecteurs, aucune question n'est posée.

L'étape 4 affiche alors « – » avec « non vérifiable : aucune empreinte exploitable sur l'original ».

**Calibration du lecteur, si nécessaire.** Avant d'écrire, l'application regarde si une calibration existe déjà pour la famille de densité de l'image : « Standard 2 us » pour tous les formats double densité de la liste.

- **Une calibration existe** : elle est réutilisée telle quelle, jamais refaite, et, sauf avec le test rapide décrit ci-dessous, aucune fenêtre ne s'affiche. Peu importe qu'elle provienne d'une restauration précédente, d'une écriture rapide ou lente de la Bibliothèque, ou du bouton « Calibrer » de l'onglet « Écriture ». Une calibration faite sur un autre lecteur est elle aussi réutilisée, avec une réserve signalée, voir plus bas. Sans réserve, l'étape 5 affiche ✓ « calibration existante (par tête), pas de recalibration », ou ✓ « calibration existante (commune aux deux têtes), pas de recalibration » lorsque la calibration utilisée est une calibration commune, appliquée alors aux deux têtes (voir « Détails techniques »). Si l'étape affiche « ! » en orange, voir « Si l'étape 5 affiche « ! » » plus bas.
- **Aucune calibration n'existe**, en général lors de la toute première restauration, ou de la première après une mise à jour de l'application (voir « Après une mise à jour de l'application » plus bas) : l'application calibre chaque tête en test fin, sur tous les cylindres. Auparavant, elle affiche la fenêtre « Calibration precomp », avec un son d'alerte.
- **« Test rapide : niveau par disquette » était choisi** dans la liste « Calibration précomp : » de l'onglet « Écriture » avant le lancement : la calibration existante n'est toujours pas refaite, mais le niveau de sa courbe est mesuré sur la disquette de destination, tête par tête, juste avant l'écriture. Voir « Avec le test rapide » plus bas.

![Fenêtre Calibration precomp pendant une restauration, avec la case de la disquette sacrifiée](images/calibration-avertissement.png)

*La fenêtre « Calibration precomp » pendant une restauration : image `Workbench 1.3 - original.adf`, test fin, 5 passes, durée estimée 19 min. Capture faite avec un gw simulé.*

De haut en bas, la fenêtre indique :

1. ce qui va se passer : « Calibration automatique avant l'écriture : la disquette insérée reçoit d'abord le motif de test, puis l'image. » ;
2. la description de la calibration : le lecteur, l'image et sa famille, le **motif de test**, c'est-à-dire des données générées pour la mesure et non le contenu de votre disquette, les cylindres de test, « ÉCRASÉS à chaque passe », et la durée estimée, 19 min pour 5 passes sur une disquette de 80 cylindres ;
3. un avertissement : « ATTENTION : la calibration écrit le motif de test sur les mêmes pistes à chaque passe (5 passes prévues, jusqu'à 6 si la courbe demande un encadrement). Ces écritures répétées sollicitent le support magnétique et peuvent le fatiguer. » ;
4. le choix de la disquette : « Pour épargner la disquette de destination, cochez la case ci-dessous (le compte à rebours s'arrête), remplacez-la par une disquette sacrifiée (sans valeur, jamais l'original), puis cliquez sur « Lancer la calibration » : après la calibration, l'application vous demandera de remettre la disquette de destination. Sinon, la calibration utilise la disquette insérée. » ;
5. la case « J'ai inséré une disquette sacrifiée : me redemander la disquette de destination après la calibration » ;
6. en orange, un compte à rebours : « Sans réponse, la calibration démarre automatiquement dans 120 s. » ;
7. les boutons « Lancer la calibration », que la touche Entrée actionne aussi, et « Annuler », équivalent à la touche Échap ou à la croix de la fenêtre.

Trois réponses sont possibles.

- **Calibrer sur la disquette de destination.** Laissez la case décochée et cliquez sur « Lancer la calibration ». C'est le plus simple : la disquette de destination reçoit les passes du motif de test, puis la copie. Cette solution convient si vous disposez d'autres disquettes du même type : le contrôle de toutes les pistes et la comparaison finale signalent de toute façon une copie fragile.
- **Calibrer sur une disquette sacrifiée**, pour épargner une disquette de destination rare ou précieuse :
  1. Cochez la case. Le compte à rebours s'arrête et la ligne orange devient « Compte à rebours arrêté : insérez la disquette sacrifiée, puis cliquez sur « Lancer la calibration ». ». La fenêtre attend alors votre réponse aussi longtemps que nécessaire. Si vous décochez ensuite la case, le compte à rebours reste arrêté, et la calibration se fera sur la disquette insérée, sans que la disquette de destination vous soit redemandée.
  2. Retirez la disquette de destination du lecteur de destination, mettez-la de côté et insérez la disquette sacrifiée. N'utilisez **jamais** l'original : l'application ne vérifie pas la disquette sacrifiée avant la calibration, et le motif de test écraserait son contenu.
  3. Cliquez sur « Lancer la calibration ». Le journal note « Calibration sur une disquette sacrifiée : la disquette de destination sera redemandée avant l'écriture. ».
  4. À la fin de la calibration, l'étape 5 affiche ✓ « faite sur une disquette sacrifiée (aucune calibration existante) » et le journal indique « Restauration : calibration terminée sur la disquette sacrifiée. ». La pause de l'étape 3 revient, avec le son d'alerte et l'encadré jaune : « Calibration terminée. Retirez la disquette sacrifiée du lecteur A et insérez la disquette de DESTINATION : tout son contenu sera remplacé. Elle sera de nouveau vérifiée avant l'écriture. Puis cliquez sur « Continuer ». ». L'étape 4 repasse à ○, et la ligne bleue sous les étapes affiche le compte à rebours « Sans réponse, reprise automatique dans 120 s. ».
  5. Retirez la disquette sacrifiée, réinsérez la disquette de destination et cliquez sur « Continuer ». L'application relit de nouveau le cylindre 0 et refuse l'écriture s'il s'agit de l'original, comme décrit plus haut. L'écriture commence ensuite, sans nouvelle calibration.

  Sans clic sur « Continuer » ni « Annuler » au bout de 120 s, la restauration reprend seule : l'étape 3 passe en « ! » avec « reprise automatique après 120 s sans réponse : changement de disquette non confirmé », le journal note « Restauration : reprise automatique après 120 s sans réponse. », puis la disquette insérée est vérifiée et écrite. L'original reste refusé par cette vérification ; en revanche, si la disquette sacrifiée est restée dans le lecteur, c'est elle qui reçoit la copie. Ce délai évite qu'une restauration laissée sans surveillance reste bloquée : restez donc devant l'écran à la fin de la calibration.
- **Ne pas calibrer.** Cliquez sur « Annuler », appuyez sur Échap ou fermez la fenêtre. La restauration s'arrête avant d'écrire l'image : le journal indique « Écriture annulée : la calibration n'a pas été lancée. » et l'étape 5 passe en ✗ avec « l'écriture n'a pas démarré (calibration refusée ou annulée ? voir le journal) ». Rien n'a été écrit sur la disquette de destination.

**Sans réponse pendant 120 s**, la calibration démarre comme si vous aviez cliqué sur « Lancer la calibration » sans cocher la case : elle utilise la disquette insérée, c'est-à-dire la disquette de destination vérifiée à l'étape 4. Le journal l'indique : « Calibration : avertissement validé automatiquement après 120 s sans réponse. ». Ce délai évite qu'une restauration laissée sans surveillance reste bloquée sur cette fenêtre. Pour calibrer sur une disquette sacrifiée, restez donc devant l'écran lorsque l'écriture approche, ou calibrez le lecteur à l'avance.

**Si le résultat de la calibration est douteux.** Il arrive que la courbe obtenue ne suive pas la mesure sur certains cylindres, malgré les passes de vérification, ou qu'elle atteigne le plafond de 300 ns. Dans ce cas, avant toute écriture de l'image, une seconde fenêtre « Calibration precomp » s'affiche, avec un son d'alerte. Elle commence par « La calibration ne donne pas un bon résultat : », suivi des raisons, par exemple « [tête 0] non convergée aux cylindres … », puis explique les deux boutons :

```
Écrire l'image : la courbe est conservée et l'image est écrite avec elle.
Arrêter : l'image n'est pas écrite et cette calibration n'est pas conservée (la calibration précédente est rétablie).
```

La courbe obtenue s'affiche en dessous. Cette fenêtre n'a pas de compte à rebours : la restauration attend votre décision, sans que son garde-fou ne l'arrête.

- « Écrire l'image » : la restauration continue avec cette courbe, et l'étape 5 affiche « ! » avec « faite, non convergée sur une tête : voir le journal » si une tête n'a pas convergé. Après une calibration sur une disquette sacrifiée, la pause du changement de disquette vient ensuite, comme décrit ci-dessus.
- « Arrêter », ou la fermeture de la fenêtre (croix ou touche Échap) : l'image n'est pas écrite et la restauration s'arrête ; si la calibration a eu lieu sur la disquette de destination, celle-ci porte seulement le motif de test. Le journal indique « Écriture annulée : résultat de calibration refusé. » et le verdict est « RESTAURATION ÉCHOUÉE : résultat de calibration refusé ». La courbe n'est pas conservée : la famille retrouve sa calibration précédente, ou n'en a toujours aucune, et la restauration suivante calibrera de nouveau. Pour l'éviter, calibrez à l'avance, voir « Calibrer à l'avance » ci-dessous.

Le détail de cette fenêtre est dans « Résultat douteux : la fenêtre de décision » de [Précompensation et calibration](Précompensation-et-calibration).

**Avec le test rapide.** Si « Test rapide : niveau par disquette » était choisi dans l'onglet « Écriture » avant le lancement de la restauration, celle-ci ne refait toujours pas la calibration du lecteur, mais mesure le niveau de sa courbe sur la disquette de destination, juste avant l'écriture. La forme de la courbe vient de la calibration existante ; seul un décalage uniforme est mesuré, pour chaque tête, sur 4 à 9 cylindres de cette tête, avec au plus 3 écritures du motif par piste.

1. Le journal annonce « Restauration : niveau mesuré sur la disquette de destination (test rapide), la calibration du lecteur n'est pas refaite. ».
2. La fenêtre « Calibration precomp » de la calibration rapide s'ouvre. Elle commence par « Calibration rapide avant l'écriture : la disquette de destination reçoit le motif de test sur ces seuls cylindres, au plus 3 fois, puis l'image. » et rappelle « Le niveau dépend du support : il doit être mesuré sur la disquette qui recevra l'image. N'insérez pas de disquette sacrifiée. … ». Elle n'a pas de case, et garde le compte à rebours de 120 s. « Annuler » arrête la restauration à l'étape 5, comme pour une calibration complète.
3. La mesure fait 1 à 3 passes. Si son résultat est douteux, par exemple « forme non conforme à la référence : … », la fenêtre de décision s'ouvre, avec seulement « Écrire l'image » et « Arrêter » :

   ```
   Écrire l'image : l'image est écrite avec le niveau mesuré.
   Arrêter : l'image n'est pas écrite ; le niveau n'est pas conservé et les profils de la référence sont rétablis.
   ```

4. L'image est écrite avec la courbe décalée. L'étape 5 affiche alors, par exemple, ✓ « calibration existante (par tête), pas de recalibration ; niveau mesuré sur la destination : tête 0 … ns, tête 1 … ns (2 passe(s)) », suivi de « ; forme approximative » si la forme est approximative. Si la fenêtre de décision s'est ouverte et que vous avez choisi « Écrire l'image », l'étape passe en « ! » et son détail se termine par les réserves que la fenêtre affichait, par exemple « ; [tête 0] forme non conforme à la référence : ... ». Elle passe aussi en « ! » si la calibration existante porte une réserve, par exemple « non convergée », placée avant « niveau mesuré » : « calibration existante (par tête), pas de recalibration ; non convergée ; niveau mesuré sur la destination : ... ».

Si aucune calibration n'existe, la restauration calibre d'abord chaque tête en test fin, comme sans le test rapide. Avec la case de la disquette sacrifiée, le niveau est ensuite mesuré sur la disquette de destination, une fois celle-ci remise et vérifiée : l'étape 5 affiche alors « faite sur une disquette sacrifiée (aucune calibration existante) ; niveau mesuré sur la destination : ... », ou, en « ! », « faite, non convergée sur une tête : voir le journal ; niveau mesuré sur la destination : ... » si une tête n'a pas convergé lors de cette calibration. Sans la case, la calibration a eu lieu sur la disquette de destination elle-même, et l'image y est écrite aussitôt. Si la calibration existante ne peut pas servir de référence, par exemple parce qu'elle a été mesurée sur un autre lecteur, le niveau n'est pas mesuré : le journal indique « Restauration : niveau non mesuré (...) : écriture avec la calibration existante. », et l'étape 5 passe en « ! » avec « ... ; niveau non mesuré : ... ». Après une calibration sur une disquette sacrifiée, l'étape garde dans ce cas son détail, « faite sur une disquette sacrifiée (...) » ou « faite, non convergée sur une tête : voir le journal », et y ajoute « ; niveau non mesuré : ... ». Le fonctionnement complet est décrit dans « Calibration rapide : niveau par disquette » de [Précompensation et calibration](Précompensation-et-calibration).

**Après une mise à jour de l'application.** Une calibration n'est réutilisée que si elle a été faite par la même version de Greaseweazle Studio, avec la même méthode de mesure. Au premier lancement d'une nouvelle version, les calibrations de la version précédente sont donc abandonnées, et le journal l'indique. Après le passage de la version 12.0 à la 12.1, par exemple : « Calibrations d'une version précédente de Greaseweazle Studio (antérieure à 12.1) ignorées : courbes et profils calibrés remis aux valeurs d'origine. Le lecteur sera recalibré à la prochaine écriture qui en a besoin. ». Pour les mises à jour suivantes, la parenthèse donne le numéro de l'ancienne version, par exemple « (v12.2) » au premier lancement de la version 12.3. La première restauration qui suit calibre donc le lecteur, comme une toute première restauration : prévoyez une disquette sacrifiée, ou calibrez à l'avance comme indiqué ci-dessous. Avant cet abandon, l'application enregistre une fois une copie de l'ancienne configuration, à côté du fichier `GreaseweazleGUI.json` : `GreaseweazleGUI.json.calib-ancienne.bak` en venant de la 12.0 ou d'une version antérieure, `GreaseweazleGUI.json.calib-v12.2.bak` en venant de la 12.2, et ainsi de suite. Le journal en donne le chemin : « Configuration sauvegardée avant l'abandon des anciennes calibrations : ... ».

**Calibrer à l'avance (facultatif).** Pour qu'aucune calibration n'ait lieu pendant la restauration, calibrez votre lecteur auparavant sur une disquette sacrifiée :

1. Insérez la disquette sacrifiée dans le lecteur qui servira de destination, et sélectionnez ce lecteur dans le choix « Lecteur » du bandeau.
2. Dans l'onglet « Écriture », choisissez dans « Image : » une image du même type, par exemple une image Amiga `.adf`. Cochez « Écriture lente » et réglez « Calibration précomp : » sur « Test fin : tous les cylindres ».
3. Cliquez sur « Calibrer ». La fenêtre « Calibration precomp » s'affiche, sans case à cocher ; elle se termine par « Insérez de préférence une disquette sacrifiée (vierge ou sans valeur), puis validez. ». Cliquez sur « Lancer la calibration ». Cette fenêtre a aussi son compte à rebours de 120 s, qu'aucune case ne permet d'arrêter : insérez donc la disquette sacrifiée avant de cliquer sur « Calibrer ».

Les restaurations suivantes vers ce lecteur réutiliseront cette calibration. La marche à suivre complète est dans [Précompensation et calibration](Précompensation-et-calibration).

**Si l'étape 5 affiche « ! ».** La calibration existante a été utilisée, mais elle appelle une réserve. Le détail de l'étape la précise ; par exemple, pour une restauration vers le lecteur B : « calibration existante (par tête), pas de recalibration ; mesurée sur le lecteur A ». Le journal ajoute : « Remarque sur cette calibration : mesurée sur le lecteur A. Pour la refaire, lancez « Calibrer » dans l'onglet Écriture, « Écriture lente » cochée, avant la restauration. ». Les réserves possibles :

| Réserve | Signification |
|---|---|
| « mesurée sur le lecteur X » | la calibration a été faite sur une autre lettre ou un autre numéro de lecteur que votre lecteur de destination |
| « non convergée » | lors de cette calibration, la courbe n'a pas atteint sa tolérance sur certains cylindres |
| « mesurée sur le contenu d'une image, avant le motif de test » | ancienne calibration, antérieure au motif de test |
| « niveau non mesuré : ... » | test rapide seulement : la calibration existante, ou celle qui vient d'être faite sur une disquette sacrifiée, ne peut pas servir de référence à la mesure du niveau, pour la raison indiquée ; l'image est écrite avec cette calibration |

Avec le test rapide, l'étape passe aussi en « ! » quand la mesure du niveau a ouvert la fenêtre de décision et que vous avez choisi « Écrire l'image » : son détail se termine alors par le niveau mesuré, suivi des réserves de la fenêtre de décision, par exemple « ... ; niveau mesuré sur la destination : tête 0 ... ns, tête 1 ... ns (3 passe(s)) ; [tête 0] forme non conforme à la référence : ... ».

La restauration continue avec cette calibration, et le contrôle de toutes les pistes et la comparaison finale jugent la copie. Si le verdict est « RESTAURATION RÉUSSIE », aucune action n'est nécessaire. Sinon, refaites la calibration comme indiqué dans « Calibrer à l'avance » ci-dessus, puis relancez la restauration.

**Écriture et contrôle.** Ensuite, tout est automatique : écriture de la tête 0, puis de la tête 1, contrôle de toutes les pistes, réécriture des pistes faibles, relecture et comparaison.

### 6. Lisez le verdict

À la fin, un encadré remplace l'encadré jaune :

- **vert** : « RESTAURATION RÉUSSIE », suivi d'une phrase d'explication ;
- **rouge** : « RESTAURATION ÉCHOUÉE : » suivi de la raison, puis d'un conseil.

En copie exacte du flux, le verdict vert peut devenir « RESTAURATION RÉUSSIE (avec réserve : protection non reproductible) » : la copie est saine, mais l'original porte une protection qu'elle ne reproduit pas, ou certains cylindres n'ont pas été réécrits. Voir « Disquettes protégées : pistes non reproductibles » plus bas.

![Verdict RESTAURATION RÉUSSIE après une restauration Amiga](images/restauration-resultat.png)

*Verdict d'une première restauration Amiga sur un seul lecteur : l'étape 5 affiche « faite (aucune calibration existante) », tronqué à l'écran ; survolez la ligne pour lire le détail en entier. Capture faite avec un gw simulé : l'écran est celui de l'application, les valeurs sont celles d'une restauration Amiga réussie.*

Le verdict est aussi écrit dans le journal et dans le rapport, enregistré dans le dossier de sauvegarde. Le tableau piste par piste du contrôle reste visible dans l'onglet « Qualité & alignement ». L'onglet « Écriture » et le lecteur du bandeau retrouvent leurs réglages d'avant la restauration, puis la configuration est enregistrée, avec les calibrations et les niveaux obtenus pendant la restauration.

### Interrompre une restauration

- **Pendant une commande gw** (lecture, calibration, écriture, contrôle) : cliquez sur « Arrêter » dans la barre du bas. Le verdict devient « RESTAURATION ÉCHOUÉE : interrompue par l'utilisateur ».
- **Pendant la pause du changement de disquette** : cliquez sur « Annuler » dans l'encadré jaune. Le verdict devient « RESTAURATION ÉCHOUÉE : annulée par l'utilisateur ». Si cette pause suit une calibration sur une disquette sacrifiée, la calibration reste enregistrée : la restauration suivante la réutilisera.
- **Dans la fenêtre « Calibration precomp »** : cliquez sur « Annuler ». Le verdict devient « RESTAURATION ÉCHOUÉE : l'écriture n'a pas démarré (calibration refusée ou annulée ? voir le journal) ». Dans la fenêtre de décision qui suit une calibration au résultat douteux, « Arrêter », la touche Échap ou la croix donnent « RESTAURATION ÉCHOUÉE : résultat de calibration refusé ».
- **Fermer la fenêtre** pendant une restauration demande confirmation : « Une restauration est en cours. Quitter quand même ? La disquette de destination restera incomplète. ». Si vous répondez « Oui », la restauration s'arrête avec « fenêtre fermée pendant la restauration ».

Le rapport est enregistré dans tous les cas. Si l'écriture avait commencé, la disquette de destination est incomplète : relancez une restauration, ou conservez-la comme disquette sacrifiée, par exemple pour une prochaine calibration.

### Secteur par secteur ou copie exacte du flux ?

| | Avec un format (secteur par secteur) | « Copie exacte du flux » |
|---|---|---|
| Pour quelles disquettes | disquettes ordinaires, non protégées, d'un format de la liste | disquettes protégées contre la copie, formats absents de la liste |
| Lecture de l'original | chaque secteur décodé et vérifié, avec des relectures en cas d'échec | signal brut enregistré tel quel, 5 tours par piste, sans relecture |
| Secteur illisible sur l'original | arrêt avant toute écriture ; si les secteurs illisibles sont regroupés sur une ou deux pistes, le message évoque une protection et conseille la copie exacte du flux | pas de vérification par secteur : la zone est recopiée telle quelle |
| Protection à bits faibles (zone qui change d'un tour à l'autre) | non détectée, non recopiée | détectée et signalée ; la copie n'en reçoit qu'un tour figé |
| Lecture sans données exploitables | arrêt avant toute écriture | arrêt avant toute écriture, si aucune piste n'est saine ou si plus de la moitié sont critiques |
| Vérification de la destination (étape 4) | oui, sur le cylindre 0 | oui, par l'empreinte d'une piste de l'original ; si aucune piste ne s'y prête, non, et avec un seul lecteur l'application vous demande de confirmer que l'original est retiré |
| Calibration et précompensation | oui : calibration existante réutilisée, calibration par tête seulement si aucune n'existe ; en haute densité, précompensation du profil courant, sans calibration | non : gw ne l'applique pas à un flux recopié tel quel |
| Vérification par gw juste après chaque piste | oui | non : gw ne sait pas vérifier un flux |
| Contrôle de toutes les pistes (étape 7) | oui, sauf en haute densité | oui ; les pistes déjà critiques ou non reproductibles sur l'original ne sont pas comptées |
| Comparaison finale (étape 8) | secteur par secteur, aucune différence admise | non : essayez la copie sur la machine d'origine |
| Disquette haute densité | oui, avec `amiga.amigados_hd` ou `ibm.1440` | refusée : la copie ne pourrait pas être contrôlée |
| Fichiers enregistrés | `.adf`, `.st` ou `.img` | `.scp` |

Règle générale : commencez toujours par le format de votre disquette. Si la restauration s'arrête à l'étape 2 sur des secteurs illisibles alors que la disquette fonctionne correctement sur sa machine, il s'agit peut-être d'une protection contre la copie : relancez avec « Copie exacte du flux ».

### Disquettes protégées : pistes non reproductibles

Certaines protections contre la copie reposent sur des **bits faibles** : une petite zone d'une piste se relit différemment à chaque tour de disque. Le logiciel protégé peut vérifier que cette zone change d'une lecture à l'autre ; sur une copie ordinaire, elle ne change pas, et le logiciel risque de refuser de démarrer.

gw n'écrit que le premier tour d'un flux : sur la copie, cette zone est figée. Aucune copie faite à partir de ce flux ne peut donc reproduire fidèlement une telle piste, qualifiée de **non reproductible**. L'application ne contourne pas cette limite, mais elle la détecte et vous prévient.

**Détection.** En copie exacte du flux, chaque piste de l'original est lue sur 5 tours. L'application compare ces tours entre eux : un court fragment du signal introuvable dans au moins deux autres tours est instable, et une suite de fragments instables forme une **zone instable**. Une piste qui compte au moins trois fragments instables consécutifs, sans que ses fragments instables dépassent le quart de la piste, est non reproductible : bits faibles d'une protection probable, ou défaut localisé du support. Cette analyse ne porte que sur les disquettes double densité, voir « Lecture en copie de flux » dans les détails techniques ; en mode secteur, aucune analyse du flux n'a lieu et une telle protection n'est ni détectée ni recopiée.

**Ce que vous voyez**, quand l'original porte de telles pistes :

- étape 2 en « ! », avec un détail qui se termine par « ..., N à zone instable » ;
- dans le journal : « Restauration : N piste(s) non reproductible(s) sur l'original, zone instable d'un tour à l'autre (...) : bits faibles d'une protection contre la copie probable, ou défaut localisé. La copie n'en recevra qu'un tour figé : la protection risque de ne pas fonctionner. Ces pistes ne sont jamais réécrites sur une disquette identique à l'original. » ;
- dans l'encadré jaune du changement de disquette : « PROTECTION PROBABLE : N piste(s) de l'original changent d'un tour à l'autre (bits faibles) : une copie ne peut pas les reproduire et risque de ne pas fonctionner. » ;
- au contrôle de toutes les pistes, ces pistes sont relues, mais une piste faible ou instable sur la copie n'est ni réécrite ni comptée : une nouvelle écriture ne la rendrait pas plus fidèle. Relue instable, elle est citée dans le bandeau orange de l'onglet « Qualité & alignement » : « Zone instable de la source (protection probable, non reproductible) : ... » ;
- dans le rapport, la ligne `Instables` les liste ;
- un verdict favorable devient « RESTAURATION RÉUSSIE (avec réserve : protection non reproductible) », suivi de « Attention : N piste(s) de l'original non reproductible(s) (zone instable, protection contre la copie probable) : la copie n'en a reçu qu'un tour figé et risque de ne pas fonctionner. ».

**Que faire.** Essayez la copie sur la machine d'origine : c'est le seul test qui vaille. Si elle ne démarre pas, la protection en est probablement la cause, et aucune nouvelle restauration n'y changera rien. Conservez le fichier `... - original.scp` : il contient les 5 tours lus, protection comprise, et constitue l'archive de référence de votre disquette.

Une zone instable plus courte, de deux fragments seulement, peut provenir d'un raccord d'écriture ou d'une courte protection. Elle ne déclenche aucun avertissement, mais le journal la signale : « Restauration : N piste(s) avec une courte zone instable (...) : raccord d'écriture ou protection possible. Elles ne seront jamais réécrites sur une disquette identique à l'original. ». Si la copie se relit instable sur une telle piste, cette zone n'est pas jugée par le contrôle, voir « Contrôle et comparaison » dans les détails techniques.

**Rafraîchir l'original.** « Écraser quand même », décrit dans la section « 5. Laissez l'application écrire », ne réécrit jamais un cylindre qui porte une piste non reproductible, même courte, ou une piste déjà critique sur l'original : ces cylindres sont préservés tels quels. Le rapport les liste sur la ligne `Préservés`, et un verdict favorable porte la même réserve, complétée par :

- « N piste(s) non reproductible(s) de l'original préservée(s), non réécrite(s) : protection d'origine intacte. » ;
- « Cylindres ... ni réécrits ni contrôlés (disquette reconnue comme l'original) : s'il s'agissait d'une copie, elle est incomplète ; effacez-la puis relancez la restauration. ».

**En mode secteur**, des secteurs illisibles regroupés sur une ou deux pistes sont souvent la marque d'une protection : des secteurs volontairement illisibles. La restauration s'arrête avant d'écrire, avec « RESTAURATION ÉCHOUÉE : N secteur(s) illisible(s), regroupés sur la ou les pistes ... : c'est souvent une protection contre la copie (secteurs volontairement illisibles), qu'une copie secteur par secteur ne peut pas reproduire. Relancez avec « Copie exacte du flux ». ». Suivez ce conseil.

### Ce que veut dire « le plus strict »

« Le plus strict » ne signifie pas « essayer à l'infini ». Cela signifie deux choses :

- des critères d'acceptation sévères : aucun secteur manquant, toutes les pistes saines, une copie qui se relit du premier coup et identique à l'original ;
- plus d'essais qu'en temps normal, mais un nombre **limité**. Quand une limite est atteinte, la restauration s'arrête et en indique la raison.

| Règle | Valeur | Pourquoi |
|---|---|---|
| Tours lus par piste, original | 5 | le disque passe 5 fois sous la tête : gw a plusieurs chances de décoder chaque secteur |
| Relectures d'une piste incomplète, original | 10 par série, 3 séries | un secteur difficile peut passer à une nouvelle tentative ; entre deux séries, la tête repart au cylindre 0 puis revient, ce qui la repositionne |
| Secteurs manquants acceptés | 0 | s'il manque un secteur, la copie ne peut pas être fidèle : arrêt avant toute écriture |
| Vérification de la destination | avec un format : cylindre 0, lu sur 3 tours, 2 relectures au plus ; en copie de flux : piste de l'empreinte, lue sur 2 tours | évite d'écraser l'original par erreur |
| Calibration | calibration existante du lecteur réutilisée, jamais refaite ; si aucune n'existe, y compris après une mise à jour de l'application, calibration par tête sur tous les cylindres (test fin), après un avertissement | chaque calibration écrit plusieurs passes du motif de test sur la disquette insérée : une calibration faite une fois, puis réutilisée, ménage les disquettes ; les réserves d'une calibration existante sont signalées |
| Écriture | tête 0 puis tête 1, chacune avec sa précompensation ; la même pour les deux têtes si la calibration utilisée est commune | dans une commande, gw applique la même précompensation aux deux faces : une commande par tête donne à chacune sa valeur |
| Pré-effacement | chaque piste effacée juste avant d'être écrite | l'ancien contenu est effacé avant la nouvelle écriture |
| Vérification par gw | chaque piste relue par gw juste après son écriture | une piste mal écrite est détectée immédiatement |
| Essais d'écriture par piste | 20 | si la vérification échoue, gw réécrit la piste, 20 fois au plus |
| Contrôle de toutes les pistes | chaque piste relue sur 3 tours et notée saine, à surveiller ou critique, avec les seuils de jitter de la carte « Régler le jitter » de l'onglet « Accueil » | une piste lisible mais fragile est repérée |
| Passes de réécriture | 5 au plus | seules les pistes faibles sont réécrites, puis remesurées |
| Relecture finale | sans aucun nouvel essai | une bonne copie doit se relire du premier coup |
| Différences acceptées à la comparaison | 0 secteur | la copie doit être identique à l'original |

Pour comparaison : l'onglet « Lecture / Dump » lit par défaut avec 5 tours et 10 essais, en une seule série. Le bouton « Écriture lente » de la Bibliothèque écrit avec 10 essais par piste et 3 passes de réécriture, sans relecture finale ni comparaison.

## Exemple 1 : disquette Amiga, un seul lecteur

Vous disposez d'une disquette Amiga « Workbench 1.3 » d'origine et d'un seul lecteur 3,5", branché en A sur une nappe PC avec twist. Il s'agit de la première restauration sur ce lecteur.

**Réglages**

1. Ouvrez la fenêtre de protection de l'original et insérez-le dans le lecteur.
2. Dans l'onglet « Restauration » :
   - « 1. Disquette d'origine » : « Lecteur : » `A`, « Format : » `amiga.amigados` ;
   - « 2. Disquette de destination » : « Lecteur : » `A` ;
   - « 3. Sauvegarde de l'original » : « Dossier : » vide, « Nom : » `Workbench 1.3`.
3. Cliquez sur « RESTAURER LA DISQUETTE ». La fenêtre de confirmation affiche :

```
Restauration (secteur par secteur, format amiga.amigados).

Le lecteur A lit l'original, puis vous changez de disquette quand l'application vous le demande.

1. Insérez maintenant la disquette d'ORIGINE dans le lecteur A, de préférence protégée en écriture.
2. Sa lecture est enregistrée dans :
   C:\Users\<utilisateur>\Documents\Greaseweazle Studio\Restaurations
3. La disquette de destination sera entièrement effacée puis écrite.

Commencer la lecture ?
```

4. Cliquez sur « OK ». Le champ « Dossier : » se remplit avec ce chemin complet.

**Lecture de l'original (étapes 1 et 2)**

Le journal, en bas, affiche les lignes suivantes. Dans les extraits de cette page, `…` remplace une partie d'un chemin, une valeur variable ou des lignes omises.

```
=== RESTAURATION : Workbench 1.3 (secteur par secteur, format amiga.amigados) ===
Original : lecteur A -> C:\Users\<utilisateur>\Documents\Greaseweazle Studio\Restaurations\Workbench 1.3 - original.adf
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

Détail ligne par ligne :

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
- Si une piste est incomplète, sa ligne se répète avec ` (Retry #1.1)`, ` (Retry #1.2)`... : série 1, relecture 1, 2... Si gw abandonne, il écrit `Giving up: N sectors missing`. Ce cas ne s'est pas produit ici.
- gw imprime ensuite une grille, un point par secteur lu, un `X` par secteur manquant, puis `Found 1760 sectors of 1760 (100%)` : 1 760 secteurs trouvés sur 1 760, soit 80 cylindres × 2 têtes × 11 secteurs.
- `<<< Terminé (code retour : 0, ...)` : gw a terminé sans erreur.
- `Restauration : original lu en entier, 1760/1760 secteurs.` : la vérification de l'étape 2 est réussie.
- `Restauration : en attente de la disquette de destination dans le lecteur A.` : la pause du changement de disquette, l'étape 3, commence.

À l'écran : ✓ « Lire la disquette d'origine - Workbench 1.3 - original.adf » et ✓ « Vérifier la lecture - 1760/1760 secteurs lus ». Le fichier `Workbench 1.3 - original.adf` fait 901 120 octets, soit 1 760 × 512.

**Changement de disquette (étapes 3 et 4)**

1. Le son d'alerte retentit et l'encadré jaune demande de retirer l'original. Retirez-le et rangez-le.
2. Insérez la disquette vierge, fenêtre de protection fermée.
3. Cliquez sur « Continuer ».

L'application lit le cylindre 0 de la disquette vierge avec `gw read --drive=A --format=amiga.amigados --tracks=c=0:h=0-1 --revs=3 --retries=2`, dans un fichier temporaire. Ses secteurs ne correspondent pas à ceux de l'original : l'étape 4 affiche ✓ « ce n'est pas l'original ».

**Calibration (étape 5)**

Le journal annonce :

```
Écriture lente : image entière, profil Auto, pré-effacement, effacement des pistes vides, vérification gw, 10 essais, tête 0 puis tête 1, contrôle de toutes les pistes, 3 passes de réécriture.
Restauration : calibration par tête en test fin (aucune calibration existante).
Restauration : écriture tête par tête, 20 essais par piste, contrôle de toutes les pistes (5 passes au plus).
Aucune calibration par tête pour la famille Standard 2 us : calibration automatique, puis écriture.
```

- La première ligne décrit les réglages habituels du bouton « Écriture lente ». La troisième montre les valeurs plus strictes de la restauration, qui les remplacent : 20 essais au lieu de 10, 5 passes au lieu de 3.
- `aucune calibration existante` : il s'agit de la première restauration sur ce lecteur, et aucune calibration n'a été faite auparavant pour ce type de disquette ; la calibration est donc nécessaire.
- `famille Standard 2 us` : la famille de densité des disquettes Amiga ordinaires, celle de l'ADF.

La fenêtre « Calibration precomp » s'affiche, avec un son d'alerte : c'est celle de la capture de la section « 5. Laissez l'application écrire », plus haut. Votre disquette vierge est neuve et vous en avez d'autres : laissez la case décochée et cliquez sur « Lancer la calibration ». La disquette vierge reçoit le motif de test sur les cylindres 0 à 79, en 5 passes prévues, 6 au plus si la courbe demande un encadrement, puis la copie. À la fin, l'étape 5 affiche ✓ « faite (aucune calibration existante) ».

**Variante : calibration sur une disquette sacrifiée.** Si votre disquette de destination est précieuse, cochez la case « J'ai inséré une disquette sacrifiée : me redemander la disquette de destination après la calibration ». Remplacez la disquette de destination par une disquette sans valeur, jamais l'original, puis cliquez sur « Lancer la calibration ». Le journal montre alors, entre autres :

```
Calibration sur une disquette sacrifiée : la disquette de destination sera redemandée avant l'écriture.
…
Restauration : calibration terminée sur la disquette sacrifiée.
Restauration : en attente de la disquette de destination dans le lecteur A.
```

L'encadré jaune revient avec « Calibration terminée. Retirez la disquette sacrifiée du lecteur A ... ». Remettez la disquette de destination et cliquez sur « Continuer » avant la fin du compte à rebours de 120 s ; sans clic, la restauration reprendrait seule avec la disquette insérée. Le cylindre 0 est relu une nouvelle fois et l'étape 4 affiche de nouveau ✓ « ce n'est pas l'original », puis l'écriture commence sans nouvelle calibration. L'étape 5 affiche ✓ « faite sur une disquette sacrifiée (aucune calibration existante) ».

**Écriture (étape 6)**

Le journal montre deux commandes, une par tête :

```
>>> gw write --drive=A --pre-erase --erase-empty --retries=20 --format=amiga.amigados --precomp <profil tête 0> --tracks=h=0 "C:\…\Workbench 1.3 - original.adf"
…
>>> gw write --drive=A --pre-erase --erase-empty --retries=20 --format=amiga.amigados --precomp <profil tête 1> --tracks=h=1 "C:\…\Workbench 1.3 - original.adf"
```

- `--pre-erase` : effacer chaque piste juste avant de l'écrire.
- `--erase-empty` : effacer aussi les pistes absentes de l'image. Un ADF les contient toutes : rien de plus n'est effacé.
- `--retries=20` : si gw ne parvient pas à relire correctement une piste qu'il vient d'écrire, il la réécrit, 20 fois au plus.
- `--format=amiga.amigados` : l'image est un ADF Amiga.
- `--precomp <profil>` : la précompensation de cette tête, une valeur en nanosecondes par cylindre, issue de la calibration.
- `--tracks=h=0`, puis `--tracks=h=1` : toute la tête 0, puis toute la tête 1.

Chaque commande se termine par `All tracks verified` : gw a relu et validé chaque piste juste après l'avoir écrite. L'application ajoute « Écriture : aucune piste n'a nécessité de nouvel essai. », ou « Pistes ayant nécessité de nouveaux essais : » suivi des pistes réécrites par gw.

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
Workbench 1.3 - original.adf      la sauvegarde de votre original (901 120 octets)
Workbench 1.3 - copie relue.adf   la copie, relue après écriture
Workbench 1.3 - rapport.txt       le rapport
```

`Workbench 1.3 - original.adf` est une image Amiga standard : vous pouvez l'ouvrir dans un émulateur, ou l'écrire ultérieurement sur une autre disquette. Le rapport est décrit dans « Détails techniques ».

**Lors de la restauration suivante**, la calibration enregistrée est réutilisée : la fenêtre « Calibration precomp » ne s'affiche pas et la restauration passe directement à l'écriture. Le journal l'indique :

```
Restauration : calibration existante utilisée (par tête), le lecteur n'est pas recalibré.
Restauration : écriture tête par tête, 20 essais par piste, contrôle de toutes les pistes (5 passes au plus).
```

L'étape 5 affiche ✓ « calibration existante (par tête), pas de recalibration ».

## Exemple 2 : jeu protégé contre la copie, deux lecteurs

Vous disposez d'un jeu sur disquette protégée contre la copie. Deux lecteurs 3,5" sont branchés sur la même nappe PC avec twist : A pour l'original, B pour la copie.

**Réglages**

1. Protégez l'original et insérez-le dans le lecteur A. Insérez la disquette vierge, non protégée, dans le lecteur B.
2. Dans l'onglet « Restauration » :
   - « 1. Disquette d'origine » : « Lecteur : » `A`, « Format : » « Copie exacte du flux (disquette protégée ou format inconnu) » ;
   - « 2. Disquette de destination » : « Lecteur : » `B` ;
   - « 3. Sauvegarde de l'original » : « Nom : » `Jeu protégé`.
3. Cliquez sur « RESTAURER LA DISQUETTE ». La confirmation commence par « Restauration (copie exacte du flux, sans précompensation ni comparaison par secteur). » puis « Le lecteur A lit l'original et le lecteur B écrit la copie. ». Cliquez sur « OK ».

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
Restauration : empreinte de l'original prise sur la piste … (8 blocs de référence) : la disquette de destination y sera comparée.
```

- Pas de `--format` : gw n'essaie pas de décoder les secteurs. Il enregistre le flux de chaque piste, sur 5 tours, dans un fichier `.scp`, le format de référence pour archiver une disquette.
- `Reading c=0-81:h=0-1` : sans format, gw lit les cylindres 0 à 81, deux de plus qu'une disquette standard, soit 164 pistes.
- `T0.0: Raw Flux (...)` : la piste a été lue telle quelle, sans décodage, donc sans relecture.
- `Restauration : flux de l'original, ...` classe chaque piste selon la qualité du signal, avec les critères de l'onglet « Qualité & alignement » aux seuils Standard : saine, à surveiller ou critique. Si des pistes changent d'un tour à l'autre, la ligne se termine par « …, … à zone instable », et une ligne « Restauration : … piste(s) non reproductible(s) sur l'original, ... » la suit : voir « Disquettes protégées : pistes non reproductibles ».
- La dernière ligne annonce l'empreinte qui servira à reconnaître l'original à l'étape 4.

À l'écran, l'étape 2 affiche ✓ si aucune piste n'est critique ni à zone instable, sinon « ! » avec ces chiffres. Quelques pistes critiques ne constituent pas forcément un problème : il peut s'agir des pistes de la protection, ou des cylindres 80 et 81, qu'une disquette de 80 cylindres n'utilise pas.

La restauration s'arrête à cette étape, sans rien écrire, si aucune piste n'est saine ou si plus de la moitié des pistes sont critiques : « lecture sans données exploitables : N piste(s) critique(s) sur M. Disquette vierge, lecteurs inversés ou têtes sales ? ».

**Changement de disquette (étape 3)**

Aucun échange n'est nécessaire, mais la pause a tout de même lieu. L'encadré jaune indique : « Vérifiez que la disquette de DESTINATION est dans le lecteur B : tout son contenu sera remplacé. Puis cliquez sur « Continuer ». ». S'il y a des pistes critiques, il commence par « N piste(s) critique(s) dans la lecture : normal pour une protection, sinon nettoyez le lecteur et relancez. ». S'il y a des pistes à zone instable, il contient aussi « PROTECTION PROBABLE : N piste(s) de l'original changent d'un tour à l'autre (bits faibles) : ... ».

- Si la disquette n'est pas protégée contre la copie et que des pistes sont critiques, votre lecteur est peut-être sale : cliquez sur « Annuler », nettoyez les têtes et relancez.
- Sinon, cliquez sur « Continuer ». Avec deux lecteurs, aucune question n'est posée : l'original reste dans le lecteur A, qui n'est plus utilisé.

**Écriture et contrôle (étapes 4 à 8)**

- Étape 4 : l'application relit dans le lecteur B la piste de l'empreinte, avec `gw read --drive=B --tracks=c=…:h=… --revs=2`, et y cherche les fragments de l'original. Une disquette vierge ne les contient pas : ✓ « ce n'est pas l'original ». Si l'original n'avait fourni aucune empreinte, l'étape affiche « – » avec « non vérifiable : aucune empreinte exploitable sur l'original ».
- Étape 5 : « – » « non applicable à une copie de flux ». gw n'applique pas de précompensation à un flux recopié tel quel : la calibration serait sans effet.
- Étape 6 : deux commandes `gw write --drive=B --pre-erase --retries=20 ... --tracks=h=0` puis `--tracks=h=1`, sur le fichier `.scp`.
  - Pas de `--erase-empty` : seules les pistes présentes dans le flux sont écrites, comme l'annonce la ligne « Nombre de faces de l'image inconnu : effacement des pistes vides désactivé (seules les pistes présentes dans l'image sont écrites). ».
  - Chaque commande se termine par `No tracks verified (Reason: Verify unavailable)` : gw ne sait pas vérifier un flux, ce comportement est normal.
- Étape 7 : toutes les pistes écrites sont relues sur 3 tours et notées. Les pistes faibles sont réécrites, 5 passes au plus. C'est le seul contrôle de qualité de la copie.
  - Les pistes déjà critiques ou non reproductibles sur l'original ne sont ni réécrites ni comptées si elles se relisent faibles ou instables sur la copie : une nouvelle écriture ne rendrait pas la copie plus fidèle que son modèle. Le journal cite celles qui sont faibles sur la copie : « Contrôle : N piste(s) non reproductible(s) ou déjà critique(s) dans la source, non comptée(s) : ... ».
  - Une piste stable sur l'original qui se relit différemment d'un tour à l'autre sur la copie est un défaut de la copie : elle passe au moins « À SURVEILLER » et elle est réécrite comme une piste faible. Journal : « Contrôle : zone instable d'un tour à l'autre sur la copie, piste(s) ... : la source n'en contient pas, défaut probable du support. Ces pistes sont traitées comme faibles. ».
  - Une piste que l'original porte avec une courte zone instable, ou dont la stabilité n'a pas pu être mesurée, et qui se relit instable sur la copie, n'est pas jugée : « NON JUGÉE (zone instable) » dans le tableau, ni réécrite ni comptée parmi les pistes saines.
- Étape 8 : « – » « non applicable à une copie de flux ». Sans format, il n'y a pas de secteurs à comparer.

**Les issues possibles**

- « RESTAURATION RÉUSSIE », suivie de : « Le flux a été recopié et toutes les pistes de la copie sont saines. Sans format, la copie n'est pas comparée secteur par secteur : essayez-la sur la machine d'origine. ». Faites-le : c'est le seul véritable test d'une disquette protégée.
- « RESTAURATION RÉUSSIE (avec réserve : protection non reproductible) », suivie de la même phrase, puis de « Attention : N piste(s) de l'original non reproductible(s) ... ». La copie est saine, mais elle ne reproduit pas la protection à bits faibles de l'original. Essayez-la sur la machine d'origine ; si elle ne démarre pas, la protection en est probablement la cause.
- « RESTAURATION ÉCHOUÉE : N piste(s) faible(s) : ... », avec la liste des pistes. Ce sont des pistes saines ou « à surveiller » sur l'original, mais faibles sur la copie, par exemple restées instables d'un tour à l'autre alors que l'original ne l'était pas.
  - Essayez une autre disquette de destination.
  - Une piste de protection instable que l'application n'a pas reconnue comme telle, classée « à surveiller » sur l'original, peut rester faible en tout état de cause : essayez néanmoins la copie sur la machine d'origine avant de conclure.

Les fichiers obtenus sont `Jeu protégé - original.scp` et `Jeu protégé - rapport.txt` : pas de « copie relue » en copie de flux. Le `.scp` est une archive complète de votre original, protection comprise.

## En cas de problème

**L'original est illisible.** Le verdict est « RESTAURATION ÉCHOUÉE : N secteur(s) illisible(s) sur l'original (pistes ...) : une copie fidèle est impossible. Nettoyez les têtes du lecteur et relancez, ou choisissez « Copie exacte du flux » si la disquette est protégée contre la copie. ». Il est suivi de « Rien n'a été écrit : la disquette de destination n'a pas été touchée. ».

- Nettoyez les têtes du lecteur, puis relancez. Un autre lecteur lit parfois mieux une disquette difficile.
- Si presque tous les secteurs sont illisibles, vérifiez le « Format : » : une disquette PC lue en `amiga.amigados` produit ce résultat.
- Si la disquette est protégée, relancez avec « Copie exacte du flux ».
- Si les secteurs illisibles sont regroupés sur une ou deux pistes, le verdict le dit : « RESTAURATION ÉCHOUÉE : N secteur(s) illisible(s), regroupés sur la ou les pistes ... : c'est souvent une protection contre la copie (secteurs volontairement illisibles), qu'une copie secteur par secteur ne peut pas reproduire. Relancez avec « Copie exacte du flux ». ». Suivez ce conseil.
- Le message « gw n'a imprimé aucun bilan de secteurs : format incorrect, ou disquette illisible ? » a les mêmes causes.
- En copie de flux, l'équivalent est « lecture sans données exploitables : N piste(s) critique(s) sur M. Disquette vierge, lecteurs inversés ou têtes sales ? ». Vérifiez que l'original est dans le lecteur choisi en « 1. Disquette d'origine » et la disquette vierge dans l'autre, puis nettoyez les têtes.
- « flux haute densité : une copie de flux ne pourrait pas être contrôlée. Choisissez un format haute densité (amiga.amigados_hd, ibm.1440) pour une copie vérifiée secteur par secteur. » : relancez avec l'un de ces deux formats.

**La copie est différente de l'original.** L'étape 8 passe en ✗ et le verdict indique « RESTAURATION ÉCHOUÉE : N secteur(s) différent(s) sur 1760, dont M non relu(s) du premier coup ; pistes ... ».

- Le conseil affiché s'applique : « Essayez une autre disquette de destination ; si le problème persiste, nettoyez les têtes du lecteur. Le détail est dans le rapport. ».
- Votre sauvegarde `... - original.adf` est complète et vérifiée. Vous pouvez l'écrire sur une autre disquette avec le bouton « Écriture lente » de la Bibliothèque sans relire l'original, mais avec des règles moins strictes et sans comparaison finale, voir [Écriture lente](Écriture-lente). Pour conserver les règles strictes, relancez une restauration.

**Des pistes restent faibles.** L'étape 7 passe en ✗ et le verdict indique « RESTAURATION ÉCHOUÉE : N piste(s) faible(s) : ... ».

- Avec un format : la disquette de destination est probablement usée. Recommencez avec une autre.
- En copie de flux : voir « Les issues possibles » de l'exemple 2. Les pistes déjà critiques ou non reproductibles sur l'original ne figurent pas dans cette liste.
- Le détail de chaque piste est dans l'onglet « Qualité & alignement », voir [Contrôle après écriture](Contrôle-après-écriture).

**La calibration a été refusée ou n'a pas abouti.** L'étape 5 passe en ✗.

- « l'écriture n'a pas démarré (calibration refusée ou annulée ? voir le journal) » : le plus souvent, vous avez cliqué sur « Annuler » dans la fenêtre « Calibration precomp », appuyé sur Échap ou fermé cette fenêtre. Le journal indique alors « Écriture annulée : la calibration n'a pas été lancée. ». Rien n'a été écrit : relancez la restauration et, dans la fenêtre, cliquez sur « Lancer la calibration », après avoir inséré une disquette sacrifiée si vous voulez épargner la disquette de destination. Avec le test rapide, le journal indique « Écriture annulée : la calibration rapide n'a pas été lancée. » : relancez la restauration, la disquette de destination dans le lecteur, et cliquez sur « Lancer la calibration » ; n'insérez pas de disquette sacrifiée, le niveau se mesure sur la destination.
- « calibration interrompue » ou « calibration sans mesure exploitable » : essayez une autre disquette, de destination ou sacrifiée, puis consultez [Précompensation et calibration](Précompensation-et-calibration).
- « résultat de calibration refusé » : la calibration, complète ou rapide, a abouti à un résultat douteux, et vous avez cliqué sur « Arrêter » dans la fenêtre de décision, ou l'avez fermée (voir « Si le résultat de la calibration est douteux »). Le journal indique « Écriture annulée : résultat de calibration refusé. ». L'image n'a pas été écrite, et la calibration précédente est rétablie. Refaites la calibration à l'avance sur une disquette sacrifiée, voir « Calibrer à l'avance », puis relancez la restauration.
- « calibration rapide sans mesure exploitable » : avec le test rapide, les cylindres mesurés n'ont pas pu être relus sur la disquette de destination (journal : « Calibration rapide : moins de 3 cylindres mesurables, niveau impossible à estimer. »). Essayez une autre disquette de destination.
- Si l'étape 5 affiche « ! » avec « faite, non convergée sur une tête : voir le journal », vous avez cliqué sur « Écrire l'image » dans la fenêtre de décision : la restauration continue, et le verdict final indique si la copie est bonne. Cette calibration est enregistrée telle quelle : lors des restaurations suivantes, l'étape 5 affichera « ! » avec la réserve « non convergée ». Pour lever cette réserve, refaites la calibration sur une disquette sacrifiée, voir « Calibrer à l'avance ».

**La calibration a démarré sans que vous ayez répondu.** Le journal contient « Calibration : avertissement validé automatiquement après 120 s sans réponse. ». Personne n'a répondu à la fenêtre « Calibration precomp » dans les 120 s : la calibration a utilisé la disquette insérée, c'est-à-dire la disquette de destination vérifiée à l'étape 4, qui a reçu le motif de test avant la copie.

- Ce n'est pas une erreur : la restauration continue normalement, et le contrôle de toutes les pistes et la comparaison finale jugent la copie.
- La calibration ainsi obtenue est enregistrée et sera réutilisée : la situation ne se reproduira pas lors des restaurations suivantes vers ce lecteur.
- Pour garder la main lors d'une première restauration, restez devant l'écran au moment où l'écriture approche, ou calibrez le lecteur à l'avance, voir « Calibrer à l'avance » dans la section « 5. Laissez l'application écrire ».

**La disquette de destination n'a pas été remise après une calibration sur une disquette sacrifiée.** Après la calibration, l'encadré jaune vous demande de remettre la disquette de destination, puis l'application relit son cylindre 0.

- Si vous avez inséré l'original par erreur, l'écriture est refusée comme à la première vérification : retirez-le, insérez la disquette de destination et cliquez sur « Continuer ».
- Cette vérification ne reconnaît que l'original : elle ne vous empêche pas d'écrire la copie sur la disquette sacrifiée si vous l'avez laissée dans le lecteur. Vérifiez donc la disquette avant de cliquer sur « Continuer ».
- Sans clic au bout de 120 s, la restauration a repris seule : l'étape 3 affiche « ! » avec « reprise automatique après 120 s sans réponse : changement de disquette non confirmé », et le journal contient « Restauration : reprise automatique après 120 s sans réponse. ». La copie a été écrite sur la disquette qui se trouvait dans le lecteur, peut-être la disquette sacrifiée. Si c'est le cas, insérez la disquette de destination et relancez la restauration : la calibration enregistrée est réutilisée, sans recalibrer.
- Si la disquette de destination n'est plus disponible, cliquez sur « Annuler » : le verdict est « RESTAURATION ÉCHOUÉE : annulée par l'utilisateur », mais la calibration reste enregistrée. Relancez la restauration plus tard : elle la réutilisera sans recalibrer.

**L'étape 5 affiche « ! » avec une remarque sur la calibration existante.** Par exemple « calibration existante (par tête), pas de recalibration ; mesurée sur le lecteur A ». La calibration existante a été utilisée malgré sa réserve, voir « Si l'étape 5 affiche « ! » » dans la section « 5. Laissez l'application écrire ».

- Si le verdict est « RESTAURATION RÉUSSIE », aucune action n'est nécessaire.
- Sinon, refaites la calibration sur une disquette sacrifiée, comme l'indique le journal : « Pour la refaire, lancez « Calibrer » dans l'onglet Écriture, « Écriture lente » cochée, avant la restauration. ». La marche à suivre est détaillée dans « Calibrer à l'avance », dans la section « 5. Laissez l'application écrire ».

**Vous avez remplacé votre lecteur.** L'application ne reconnaît un lecteur qu'à sa lettre ou à son numéro : si le nouveau lecteur est branché à la même place, la restauration réutilise la calibration de l'ancien, sans réserve ni avertissement. Avant la prochaine restauration, calibrez le nouveau lecteur sur une disquette sacrifiée, comme indiqué dans « Calibrer à l'avance », dans la section « 5. Laissez l'application écrire » : ses courbes par tête, plus récentes, remplacent celles de l'ancien lecteur pour ce type de disquette, et la restauration les utilise. Autre solution : effacer toutes les calibrations, voir [Précompensation et calibration](Précompensation-et-calibration) ; cette opération est irréversible et concerne tous les types de disquettes. La restauration suivante calibrera alors le nouveau lecteur.

**La disquette est protégée en écriture, absente, ou le lecteur sélectionné est incorrect.** Le verdict est souvent « RESTAURATION ÉCHOUÉE : opération gw incomplète : disquette protégée en écriture, absente, ou lecteur en défaut ? Voir le journal ».

- Destination protégée en écriture : le journal contient une ligne de gw qui commence par `Command Failed:` et se termine par `Disk is Write Protected`. Fermez la fenêtre de protection de la disquette 3,5", ou découvrez l'encoche d'une 5,25", puis relancez. La relance relit l'original et enregistre de nouveaux fichiers, suffixés « (2) » si vous conservez le même « Nom : ».
- Dans le lecteur de destination, avec un format, ou en copie de flux quand l'original a fourni une empreinte : l'encadré jaune revient avec « Aucune disquette lisible n'a été détectée dans le lecteur de destination. ». Insérez la disquette et cliquez sur « Continuer ».
- Dans le lecteur d'origine : le verdict est « RESTAURATION ÉCHOUÉE : la lecture n'a produit aucun fichier (disquette absente ou lecteur incorrect ?) » ou « ... : opération gw incomplète : ... ». Vérifiez la disquette et la lettre du lecteur (A/B ou 0 à 3 selon la nappe), puis relancez.
- En copie de flux sans empreinte, aucune sonde n'a lieu : une destination vide arrête la restauration à l'écriture avec « opération gw incomplète : ... » ou « gw a retourné le code N, voir le journal ».

**L'écriture est refusée : « la disquette insérée semble être l'original ».** La vérification de l'étape 4 a reconnu le contenu de l'original. Si c'est bien l'original, remplacez-le par la disquette de destination et cliquez sur « Continuer ». Si c'est une ancienne copie que vous voulez refaire :

- avec un format, cliquez sur « Écraser quand même » et confirmez ;
- en copie de flux, cliquez sur « Annuler », effacez-la entièrement (case « Mode expert », onglet « Outils », bouton « EFFACER »), puis relancez la restauration. « Écraser quand même » ne réécrit pas les cylindres préservés : il convient pour rafraîchir l'original, pas pour refaire une copie.

Le détail figure dans la section « 5. Laissez l'application écrire ».

**« Écraser quand même » est refusé.** Le message « La disquette insérée a le même contenu que l'original. Chaque cylindre (...) porte une piste non reproductible ou critique : aucun cylindre ne peut être réécrit sans détruire la protection. Écriture refusée : insérez une autre disquette. » signifie que tous les cylindres de l'original seraient à préserver : rien ne pourrait être écrit. Insérez une autre disquette, ou effacez celle-ci si c'est une ancienne copie.

**La copie d'une disquette protégée ne fonctionne pas.** Si le verdict était « RESTAURATION RÉUSSIE (avec réserve : protection non reproductible) », l'original porte des bits faibles que gw ne peut pas reproduire depuis un flux : aucune nouvelle restauration n'y changera rien. Conservez l'original et le fichier `... - original.scp`, voir « Disquettes protégées : pistes non reproductibles ».

Pour les autres messages, consultez [Dépannage](Dépannage).

## Détails techniques

### Commandes gw

Ordre des options d'une lecture : `--drive` (et `--device` si le champ « COM : » est rempli), puis les options de lecteur de l'onglet « Écriture », puis celles de l'étape. Une écriture place `--pre-erase`, `--erase-empty` et `--retries` juste après `--drive`, puis les options de lecteur et `--format`, puis `--precomp` et `--tracks`. Si le champ « Pistes : » de l'onglet « Écriture » contient des éléments de géométrie du lecteur (`step`, `hswap`, `h0.off`, `h1.off`), ils sont ajoutés en `--tracks=` aux lectures de l'original, de la sonde et de la relecture finale, et conservés par l'écriture.

| Étape | Commande, mode secteur | Commande, copie de flux |
|---|---|---|
| 1. Lecture de l'original | `gw read --format=F --revs=5 --retries=10 --seek-retries=2 "<nom> - original.<ext>"` | `gw read --revs=5 "<nom> - original.scp"` |
| 4. Sonde de la destination | `gw read --format=F --tracks=c=0:h=0-1 --revs=3 --retries=2 "%TEMP%\GreaseweazleGUI\restore-probe-<date>.<ext>"` | si l'original a fourni une empreinte : `gw read --tracks=c=C:h=H --revs=2 "%TEMP%\GreaseweazleGUI\restore-probe-<date>.scp"`, C.H étant la piste de l'empreinte ; sinon aucune |
| 5. Calibration | seulement si aucune calibration n'existe : celle de l'[Écriture lente](Écriture-lente), test fin | aucune |
| 6. Écriture | `gw write --pre-erase [--erase-empty] --retries=20 --format=F --precomp <tête h> --tracks=h=0`, puis `h=1` | `gw write --pre-erase --retries=20 [--precomp ...] --tracks=h=0`, puis `h=1` ; après « Écraser quand même » sur un original à cylindres préservés, `--tracks=c=<cylindres réécrits>:h=0`, puis `h=1` |
| 7. Contrôle | `gw read --revs=3 --tracks=<pistes écrites> "%TEMP%\GreaseweazleGUI\check-r<passe>-<n>.scp"`, puis réécritures ciblées avec `--pre-erase` | idem |
| 8. Relecture finale | `gw read --format=F --retries=0 "<nom> - copie relue.<ext>"` | aucune |

- Avec `--retries=10 --seek-retries=2`, gw effectue jusqu'à 3 séries de 10 relectures d'une piste incomplète. Entre deux séries, il ramène la tête au cylindre 0 puis sur la piste. Chaque relecture porte sur au moins 3 tours. Le rapport l'indique sous la forme « 10 essais x 3 séries ».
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

À la fin, en cas de succès comme d'échec, l'onglet « Écriture » et le lecteur du bandeau retrouvent leur état d'avant. Les calibrations obtenues restent enregistrées.

Les options de lecteur de l'onglet « Écriture » s'appliquent à toutes les lectures et écritures de la restauration : « Flippy (--reverse) », « Densel : » et « Fake index : ». Le champ « Diskdefs : » n'est transmis qu'aux écritures. Avec « Secteurs durs (--hard-sectors) » ou « TG43 lecteur 8 pouces (--gen-tg43) » cochés, la restauration est refusée, voir plus bas.

### Lecture et vérification en mode secteur

- L'application lit les lignes de gw `Tc.h: ... (n/m sectors) ...`, `Tc.h: Giving up: N sectors missing` et `Found X sectors of Y (Z%)`.
- Elle recherche aussi dans le fichier lu les blocs de 512 octets que gw remplit du motif `-=[BAD SECTOR]=-` à la place d'un secteur manquant.
- Le nombre de secteurs illisibles retenu est le plus grand des deux comptes : un seul suffit pour arrêter la restauration avant toute écriture.
- Si les secteurs illisibles se trouvent sur une ou deux pistes seulement, le message d'arrêt évoque une protection contre la copie et conseille « Copie exacte du flux » ; au-delà, il conseille de nettoyer les têtes.
- La liste des pistes (`cylindre.tête`) est tronquée au-delà de 24 entrées, avec ` ... (+N)`.
- Sans ligne `Found`, la restauration s'arrête avec « gw n'a imprimé aucun bilan de secteurs : format incorrect, ou disquette illisible ? ».
- Le fichier de l'original reste enregistré même après un échec, motifs `BAD SECTOR` compris.

### Lecture en copie de flux

- Chaque piste du `.scp` est analysée comme dans l'onglet « Qualité & alignement », toujours aux seuils Standard, quel que soit le réglage de la carte « Régler le jitter » de l'onglet « Accueil » : un réglage plus strict fait réécrire davantage de pistes de la copie, mais ne fait pas rejeter un original lisible.
  - saine : erreurs hors classe ≤ 3, aucun trou de signal, stabilité entre tours ≤ 2, jitter < 120 ns ;
  - à surveiller : erreurs ≤ 20, trous ≤ 1, stabilité ≤ 10, jitter < 250 ns ;
  - critique : au-delà, ou piste illisible.
- Aucune piste saine, ou plus de la moitié de pistes critiques : arrêt avant toute écriture, « lecture sans données exploitables : ... ».
- Sinon, la décision de continuer revient à l'utilisateur, au changement de disquette. Les pistes critiques, les pistes à zone instable ou à courte zone instable sont mémorisées pour le contrôle de l'étape 7 et pour « Écraser quand même ». Les pistes dont la stabilité n'a pas pu être mesurée le sont aussi, pour le seul contrôle.
- Un flux haute densité est refusé à l'étape 2 : sans précompensation, sans vérification gw et sans contrôle des pistes, rien ne serait vérifié. Le message conseille `amiga.amigados_hd` ou `ibm.1440`.
- « flux illisible : ... » ou « aucune piste dans le flux lu. » arrêtent aussi la restauration.
- Avec un seul lecteur et sans empreinte exploitable, « Continuer » demande une confirmation Oui / Non, « Non » par défaut, puisqu'aucune sonde ne peut reconnaître l'original.

**Zones instables.** L'analyse ne porte que sur les pistes double densité, dont la cellule du premier tour mesure de 1 700 à 2 300 ns, lues sur au moins deux tours :

- chaque tour est converti en une suite de classes d'intervalles (2, 3, 4 ou 5 cellules, ou hors classe) ;
- le tour de référence est découpé en blocs de 32 intervalles, et chaque bloc est cherché dans les autres tours, près de sa position attendue ; le premier et le dernier bloc sont ignorés, et une piste de moins de 8 blocs n'est pas analysée ;
- un bloc est instable s'il manque dans au moins deux autres tours : une erreur de lecture aléatoire ne touche qu'un tour, des bits faibles changent à chaque tour. Avec deux tours seulement, un seul tour suffit ;
- à partir de trois tours, le calcul est fait avec le premier tour, puis avec le deuxième comme référence ; le résultat le moins instable est retenu, pour qu'une erreur de lecture du tour de référence ne se fasse pas passer pour une zone instable ;
- au moins 3 blocs instables consécutifs, avec au plus un quart de blocs instables sur la piste : piste **non reproductible**. La même règle marque « (zone instable) » une piste mesurée dans l'onglet « Qualité & alignement » ;
- sinon, au moins 2 blocs instables consécutifs : **courte zone instable**, raccord d'écriture ou courte protection possible, sans avertissement. Une telle piste n'est retenue que si elle n'est pas déjà critique.

**Empreinte de l'original.** Sur le premier tour de chaque piste ni critique ni non reproductible, l'application cherche des blocs de 64 intervalles « riches », sans intervalle hors classe et sans qu'une classe dépasse 60 % du bloc, et présents une seule fois dans le tour : cela écarte les remplissages répétitifs et les en-têtes communs à toutes les disquettes d'un même format. Une piste qui en compte au moins 24 fournit une empreinte de 8 blocs répartis sur la piste. La piste qui compte le plus de blocs riches est retenue.

### Sonde de la destination

**Avec un format :**

- Lecture des deux pistes du cylindre 0, 3 tours, 2 relectures au plus, dans un fichier temporaire.
- Comparaison secteur par secteur avec le début de l'original, sur 2 × secteurs par piste × 512 octets, soit 11 264 octets pour `amiga.amigados`.
- Un secteur que la sonde n'a pas pu relire, rempli par gw du motif `-=[BAD SECTOR]=-`, est ignoré.
- La disquette est prise pour l'original si au moins un secteur a été relu et que tous les secteurs relus sont identiques, même si l'original est abîmé ailleurs. Une disquette vierge, dont aucun secteur n'est lisible, passe donc.
- Original détecté : l'écriture est refusée et le bouton « Écraser quand même » apparaît, sur une seconde ligne. Il disparaît dès que l'on clique sur « Continuer ».
- « Écraser quand même » demande une confirmation Oui / Non, « Non » par défaut, qui rappelle qu'une protection hors secteurs serait détruite.
- Pas de fichier, erreur gw ou lecture incomplète : retour à la pause, sans échec.

**En copie de flux, si l'original a fourni une empreinte :**

- Lecture de la seule piste de l'empreinte, 2 tours, dans un fichier temporaire `.scp`. Avec deux lecteurs, cette sonde a lieu aussi, dans le lecteur de destination.
- Chaque tour est converti en classes d'intervalles deux fois, avec la cellule de l'original et avec sa propre cellule, pour tolérer un lecteur de destination d'une autre vitesse de rotation. Les 8 blocs de l'empreinte y sont cherchés.
- Au moins les trois quarts retrouvés, soit 6 sur 8 : la disquette porte les mêmes données que l'original ; écriture refusée et bouton « Écraser quand même ».
- Pas de fichier, erreur gw ou piste absente de la lecture : retour à la pause avec « Aucune disquette lisible n'a été détectée dans le lecteur de destination. », sans échec.
- Sans empreinte, aucune sonde : confirmation Oui / Non avec un seul lecteur, étape 4 en « – » avec « non vérifiable : aucune empreinte exploitable sur l'original ».

**« Écraser quand même » en copie de flux.** Les cylindres préservés sont ceux qui portent, sur l'une ou l'autre face, une piste critique, non reproductible ou à courte zone instable sur l'original. L'écriture se limite aux autres cylindres, de 0 au dernier cylindre lu, par `--tracks=c=...` ; les cylindres préservés ne sont ni écrits ni relus par le contrôle. Si aucun cylindre ne reste à écrire, l'écrasement est refusé dès la confirmation, et une seconde garde arrête la restauration avec « aucun cylindre réécrivable sans toucher aux pistes non reproductibles : rien n'a été écrit » si ce cas se présentait au moment d'écrire.

### Calibration

Une calibration existante n'est jamais refaite par la restauration. Une calibration n'existe toutefois, pour l'application, que si elle a été produite par la même version de Greaseweazle Studio et par le même algorithme de calibration : au premier lancement d'une nouvelle version, les courbes et profils calibrés des versions précédentes sont abandonnés, voir « Après une mise à jour de l'application » dans la section « 5. Laissez l'application écrire ». Pour la famille de l'image (Standard 2 µs pour les formats double densité de la liste), l'écriture utilise, comme l'écriture lente :

- les courbes par tête, si les deux existent et ne sont pas antérieures à la courbe commune de la famille ;
- sinon la courbe commune, pour les deux têtes ;
- si la famille n'a aucune courbe, une calibration par tête en test fin, précédée de la fenêtre « Calibration precomp ».

Chaque courbe utilisée est examinée, et ses réserves sont signalées sans provoquer de recalibration :

- « mesurée sur le contenu d'une image, avant le motif de test » : ancienne calibration, antérieure au motif de test ;
- « mesurée sur le lecteur X » : courbe mesurée sur une autre lettre ou un autre numéro de lecteur que la destination ;
- « non convergée » : calibration qui n'a pas atteint sa tolérance.

| Situation | Journal | Étape 5 |
|---|---|---|
| Aucune calibration | « Restauration : calibration par tête en test fin (aucune calibration existante). » | ✓ « faite (aucune calibration existante) » ou ✓ « faite sur une disquette sacrifiée (aucune calibration existante) » ; ! « faite, non convergée sur une tête : voir le journal » |
| Calibration existante, sans réserve | « Restauration : calibration existante utilisée (par tête), le lecteur n'est pas recalibré. », ou « (commune aux deux têtes) » | ✓ « calibration existante (par tête), pas de recalibration » ou ✓ « calibration existante (commune aux deux têtes), pas de recalibration » |
| Calibration existante, avec réserve | la même ligne, puis « Remarque sur cette calibration : ... Pour la refaire, lancez « Calibrer » dans l'onglet Écriture, « Écriture lente » cochée, avant la restauration. » | ! le même détail, suivi des réserves séparées par « ; », par exemple « calibration existante (par tête), pas de recalibration ; mesurée sur le lecteur A » |
| Calibration existante, test rapide choisi avant le lancement | la ligne de calibration existante, puis « Restauration : niveau mesuré sur la disquette de destination (test rapide), la calibration du lecteur n'est pas refaite. » et les lignes de la calibration rapide | ✓ « calibration existante (par tête), pas de recalibration ; niveau mesuré sur la destination : tête 0 ... ns, tête 1 ... ns (... passe(s)) », suivi de « ; forme approximative » si la forme est approximative, ou des réserves de la fenêtre de décision (« ; [tête N] forme non conforme à la référence : ... », « ; [tête N] niveau non vérifié par une écriture du motif (3 passe(s)) »...) ; ! si la fenêtre de décision s'est ouverte ou si la calibration existante porte une réserve (« ; non convergée » avant « niveau mesuré ») |
| Test rapide, calibration existante inutilisable comme référence | « Restauration : niveau non mesuré (...) : écriture avec la calibration existante. » | ! « calibration existante (...), pas de recalibration ; ... ; niveau non mesuré : ... » |
| Test rapide, aucune calibration, calibration sur une disquette sacrifiée | les lignes de la calibration, puis, après la remise de la destination, « Restauration : niveau mesuré sur la disquette de destination (test rapide), la calibration du lecteur n'est pas refaite. » et les lignes de la calibration rapide, ou « Restauration : niveau non mesuré (...) : écriture avec la calibration existante. » | ✓ « faite sur une disquette sacrifiée (aucune calibration existante) ; niveau mesuré sur la destination : ... », avec les mêmes compléments que ci-dessus ; ! « faite, non convergée sur une tête : voir le journal ; niveau mesuré sur la destination : ... » si une tête n'a pas convergé ; ! le détail de la calibration suivi de « ; niveau non mesuré : ... » si le niveau n'a pas pu être mesuré |

Le détail de l'étape 5 est repris dans le rapport ; avec le test rapide, le rapport ajoute aussi la ligne `Niveau` (voir « Fichiers et rapport »).

L'application ne reconnaît un lecteur qu'à sa lettre ou à son numéro. Après le remplacement du lecteur physique, branché à la même place, la calibration de l'ancien lecteur serait réutilisée sans réserve : calibrez le nouveau lecteur avec « Calibrer », « Écriture lente » cochée, ce qui remplace les courbes par tête de l'ancien lecteur par des courbes plus récentes ; ou effacez toutes les calibrations, opération irréversible, voir [Précompensation et calibration](Précompensation-et-calibration).

**Avertissement avant la calibration.** La fenêtre « Calibration precomp », décrite dans la section « 5. Laissez l'application écrire », est la même que pour une calibration avant une écriture depuis la Bibliothèque, avec la case de la disquette sacrifiée ; le texte et la case y nomment « la disquette de destination » au lieu de « la disquette à écrire ».

- Compte à rebours de 120 s, affiché en orange et mis à jour chaque seconde. À zéro, la calibration démarre comme sur un clic sur « Lancer la calibration », case décochée, et le journal note « Calibration : avertissement validé automatiquement après 120 s sans réponse. ».
- Cocher ou décocher la case arrête le compte à rebours, définitivement : la ligne orange commence alors par « Compte à rebours arrêté : ... », et la fenêtre attend un clic. C'est l'état de la case au moment du clic sur « Lancer la calibration » qui compte : décochée, la calibration se fait sur la disquette insérée, sans redemande de la destination.
- « Annuler », Échap ou la croix : aucune calibration, aucune écriture ; « Écriture annulée : la calibration n'a pas été lancée. », puis arrêt de la restauration à l'étape 5.

**Disquette sacrifiée.** Case cochée, le journal note « Calibration sur une disquette sacrifiée : la disquette de destination sera redemandée avant l'écriture. ». À la fin de la calibration, conservée comme toute autre et enregistrée dans la configuration à la fin de la restauration :

- l'étape 5 passe en ✓ « faite sur une disquette sacrifiée (aucune calibration existante) », ou en « ! » si une tête n'a pas convergé ;
- l'étape 4 repasse à ○ et l'étape 3 « Changer de disquette » reprend, avec le message « Calibration terminée. Retirez la disquette sacrifiée du lecteur X ... » et la ligne de journal « Restauration : calibration terminée sur la disquette sacrifiée. » ;
- « Continuer » relance la sonde du cylindre 0, qui refuse l'original, puis l'écriture, sans nouvelle calibration ;
- « Annuler » arrête la restauration ; la calibration reste enregistrée ;
- sans clic, la pause prend fin au bout de 120 s, décomptés sur la ligne bleue (« Sans réponse, reprise automatique dans ... s. ») : le journal note « Restauration : reprise automatique après 120 s sans réponse. », l'étape 3 passe en « ! » avec « reprise automatique après 120 s sans réponse : changement de disquette non confirmé », puis la sonde et l'écriture s'enchaînent comme après « Continuer ». Si la sonde refuse l'original ou ne lit aucune disquette, la pause qui suit n'a plus de compte à rebours.

La disquette sacrifiée elle-même n'est pas vérifiée avant la calibration : ne jamais y employer l'original.

**Résultat douteux.** Si une courbe n'a pas convergé, atteint le plafond ou le plancher, ou s'écarte des mesures, ou, en test rapide, si la forme ne correspond pas à la référence, si le niveau n'a pas été vérifié, si trop peu de cylindres de niveau ont été mesurés ou si le témoin du plafond n'est pas résolu, la fenêtre de décision s'affiche avant l'écriture, et avant la pause de la disquette sacrifiée s'il y a lieu (`Show-CalibReview`). Boutons « Écrire l'image » et « Arrêter », sans « Calibration complète » ; pas de compte à rebours. Pendant cette fenêtre, la restauration est marquée occupée : le chien de garde ne l'arrête pas.

- « Écrire l'image » : « Calibration : résultat accepté malgré les réserves. », la restauration continue ; étape 5 en « ! » avec « faite, non convergée sur une tête : voir le journal » si une tête n'a pas convergé, ou, en test rapide, avec le niveau mesuré suivi des réserves de la fenêtre.
- « Arrêter », la touche Échap ou la croix de la fenêtre : « Écriture annulée : résultat de calibration refusé. », arrêt de la restauration à l'étape 5 avec « résultat de calibration refusé ». L'image n'est pas écrite. Une calibration complète n'est pas conservée : la famille retrouve ses courbes précédentes, ou aucune. En test rapide, le niveau n'est pas conservé.

**Test rapide.** Le choix « Test rapide : niveau par disquette » de l'onglet « Écriture », tel qu'il était au lancement, est retenu, puis le test fin est imposé pour la durée de la restauration. Si une calibration existe, ou après une calibration sur une disquette sacrifiée et la remise de la destination, la restauration mesure le niveau de chaque tête sur la destination (`Start-LevelBeforeWrite`), sur la courbe que l'écriture lente appliquerait : courbes par tête à jour, ou courbe commune décalée séparément pour chaque tête. La calibration du lecteur n'est jamais refaite : si la courbe ne peut pas servir de référence, ou si l'image est hors de son domaine, le niveau n'est pas mesuré et l'écriture se fait avec la calibration existante. La mesure passe par la fenêtre d'avertissement de la calibration rapide, avec son compte à rebours de 120 s ; « Annuler » arrête la restauration à l'étape 5 avec « l'écriture n'a pas démarré (calibration refusée ou annulée ? voir le journal) », après la ligne de journal « Écriture annulée : la calibration rapide n'a pas été lancée. ». Le détail de la mesure est dans « Calibration rapide : niveau par disquette » de [Précompensation et calibration](Précompensation-et-calibration).

Détail de l'étape 5 après la mesure (`Complete-LevelCalib`) : le texte de la calibration (« calibration existante (...), pas de recalibration », suivi de ses réserves séparées par « ; », ou « faite sur une disquette sacrifiée (...) », ou « faite, non convergée sur une tête : voir le journal »), puis « ; niveau mesuré sur la destination : ... (n passe(s)) », « ; forme approximative » seulement si la forme est approximative, et enfin « ; » suivi des réserves de la fenêtre de décision, par exemple « [tête 0] forme non conforme à la référence : ... ». L'étape est en « ! » s'il y a des réserves de la fenêtre de décision, si la calibration existante porte une réserve, ou si la calibration faite sur une disquette sacrifiée pendant cette restauration n'a pas convergé. Si le niveau n'est pas mesuré après une calibration sur une disquette sacrifiée (`Start-RestoreWrite`), l'étape garde son détail précédent et y ajoute « ; niveau non mesuré : ... ». La ligne `Niveau` du rapport reprend le texte à partir de « niveau mesuré sur la destination ».

Calibration interrompue, sans mesure exploitable, ou écriture qui ne démarre pas après elle : la restauration s'arrête avec « calibration interrompue », « calibration sans mesure exploitable », « calibration rapide sans mesure exploitable », « une face ne réagit pas à la précompensation » ou « l'écriture n'a pas démarré après la calibration, voir le journal ».

Pendant la restauration, la configuration n'est pas enregistrée, même à la fin d'une calibration complète ou d'une calibration rapide : elle l'est à la fin de la restauration, réussie ou non (`Close-Restore`), une fois l'onglet « Écriture » remis dans son état d'avant, avec les calibrations et les niveaux obtenus.

### Contrôle et comparaison

- Le contrôle est celui de [Contrôle après écriture](Contrôle-après-écriture), avec 5 passes de réécriture au plus. Les pistes de la copie y sont jugées avec les seuils de jitter de la carte « Régler le jitter » de l'onglet « Accueil », alors que l'original est toujours jugé aux seuils Standard.
- En copie de flux, les pistes critiques ou non reproductibles sur l'original sont mesurées, mais celles qui sont faibles sur la copie ne sont ni comptées comme faibles ni réécrites. Le journal les liste au premier contrôle : « Contrôle : N piste(s) non reproductible(s) ou déjà critique(s) dans la source, non comptée(s) : ... ». Le bilan les met à part : « CONTRÔLE APRÈS ÉCRITURE : n/m pistes saines, N piste(s) non reproductible(s) ou déjà critique(s) non comptée(s) : ... », où m compte toutes les pistes mesurées et n les seules pistes saines. Une piste non reproductible ou déjà critique sur l'original qui se relit instable sur la copie est mise à part de la même façon, même si son état est SAIN ; le bandeau orange de l'onglet « Qualité & alignement » la cite : « Zone instable de la source (protection probable, non reproductible) : ... », ou « Zone instable sur une piste déjà critique dans la source : ... ».
- Une zone instable relue sur une autre piste de la copie est jugée selon l'original :
  - piste stable sur l'original, en copie de flux, ou n'importe quelle piste en mode secteur, l'image secteur ne contenant aucune zone instable : défaut de la copie. La piste passe au moins « À SURVEILLER » et elle est réécrite comme une piste faible. Journal : « Contrôle : zone instable d'un tour à l'autre sur la copie, piste(s) ... : la source n'en contient pas, défaut probable du support. Ces pistes sont traitées comme faibles. » ; bandeau : « Zone instable sur la copie, défaut probable du support (la source n'en contient pas) : ... ». Restée instable après les 5 passes, elle fait échouer la restauration avec « N piste(s) faible(s) : ... ».
  - piste à courte zone instable sur l'original, ou dont la stabilité n'a pas pu être mesurée, en copie de flux : zone non jugée. Tableau : « NON JUGÉE (zone instable) » ; journal : « Contrôle : zone instable sur N piste(s) non jugée(s) (...) : la source peut en contenir (protection) sans que l'application puisse le vérifier. Ni réécrites ni comptées comme saines. » ; bandeau : « Zone instable non jugée (la source peut contenir une protection) : ... ». Ces pistes ne sont ni réécrites ni comptées parmi les pistes saines, et elles ne font pas échouer la restauration : l'étape 7 affiche « n/m pistes saines », et la ligne `CONTRÔLE APRÈS ÉCRITURE` du rapport les cite : « ..., N piste(s) à zone instable non jugée(s) : ... ». Une telle piste qui dépasse par ailleurs les seuils de qualité reste traitée comme faible.
- Si plus de la moitié des pistes sont faibles au premier contrôle, à partir de 20 pistes, aucune réécriture n'est lancée. Ce garde-fou est calculé aux seuils Standard, quel que soit le réglage du jitter.
- La comparaison finale porte sur chaque bloc de 512 octets de la copie relue et de l'original.
- « non relu(s) du premier coup » compte les secteurs manquants à la relecture, remplis du motif `-=[BAD SECTOR]=-`.
- « relecture de la copie impossible » : gw n'a produit aucun fichier.

### Haute densité

Avec `amiga.amigados_hd` (ADF de 1 802 240 octets, 22 secteurs par piste) ou `ibm.1440` :

- la calibration est marquée « – » avec « non applicable : format haute densité ... » ; l'écriture se fait avec le profil de précompensation courant ;
- le contrôle de toutes les pistes est marqué « – » avec « non applicable à ce format » : l'analyse de flux est calibrée pour le MFM double densité ;
- la sonde, la vérification gw et la comparaison finale sont effectuées.

Le verdict « RESTAURATION RÉUSSIE » repose alors sur la vérification gw et sur la comparaison. Son texte le précise : « La copie a été écrite tête par tête et elle est identique à l'original, secteur par secteur. Le contrôle des pistes ne s'applique pas à ce format (haute densité). ».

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
Greaseweazle Studio v12.1 - rapport de restauration
Date        : 15/10/2026 14:52, durée … min
Disquette   : Workbench 1.3
Mode        : secteur par secteur, format amiga.amigados
Lecteurs    : origine A, destination A
Original lu : C:\Users\<utilisateur>\Documents\Greaseweazle Studio\Restaurations\Workbench 1.3 - original.adf
Copie relue : C:\Users\<utilisateur>\Documents\Greaseweazle Studio\Restaurations\Workbench 1.3 - copie relue.adf
Règles      : lecture 5 tours, 10 essais x 3 séries ; écriture tête par tête, calibration existante conservée (calibration par tête en test fin si aucune n'existe), pré-effacement, vérification gw, 20 essais par piste ; contrôle de toutes les pistes, 5 passes de réécriture au plus ; relecture finale sans nouvel essai.

Étapes :
  [OK]    Lire la disquette d'origine : Workbench 1.3 - original.adf
  [OK]    Vérifier la lecture : 1760/1760 secteurs lus
  [OK]    Changer de disquette
  [OK]    Vérifier la disquette de destination : ce n'est pas l'original
  [OK]    Calibrer le lecteur si nécessaire : faite (aucune calibration existante)
  [OK]    Écrire la tête 0 puis la tête 1
  [OK]    Contrôler toutes les pistes : 160/160 pistes saines
  [OK]    Comparer la copie à l'original : identique, 1760 secteurs

CONTRÔLE APRÈS ÉCRITURE : 160/160 pistes saines

Verdict     : RESTAURATION RÉUSSIE
```

- `Date` : date et heure de fin. `durée` : en minutes, avec une décimale.
- `Copie relue` : absente en copie de flux.
- En copie de flux seulement, deux lignes peuvent suivre `Original lu` :
  - `Instables   : <pistes> (zone instable d'un tour à l'autre : protection contre la copie probable, non reproductible)`, si l'original porte des pistes non reproductibles ;
  - `Préservés   : cylindres <liste>, non réécrits sur la disquette identique à l'original`, après « Écraser quand même » sur un original à cylindres préservés.
- Avec le test rapide, en mode secteur, une ligne `Niveau` suit `Original lu` et `Copie relue`, par exemple `Niveau      : niveau mesuré sur la destination : tête 0 ... ns, tête 1 ... ns (2 passe(s))`, complétée par « ; forme approximative » si la forme est approximative, puis par les réserves de la fenêtre de décision si elle s'est ouverte, par exemple « ; [tête 0] forme non conforme à la référence : ... ». Elle n'apparaît que si le niveau a été mesuré et conservé.
- `Règles` : texte identique dans les deux modes. Il décrit aussi la calibration, la vérification gw et la relecture finale, qui ne s'appliquent pas à une copie de flux.
- `Étapes` : une ligne par étape, avec son détail.
  - `[OK]` réussie, `[ECHEC]` échec, `[-]` non applicable, `[!]` à surveiller ;
  - `[ ]` non atteinte ;
  - `[>]` en cours au moment du rapport.
- La ligne `CONTRÔLE APRÈS ÉCRITURE` n'apparaît que si le contrôle a eu lieu.
- `Verdict` : celui de l'écran, sans la phrase d'explication.

Lors d'une restauration suivante, la ligne de l'étape 5 indique la calibration réutilisée. Elle passe en `[!]` si cette calibration appelle une réserve, ici une calibration faite sur le lecteur A et une restauration vers le lecteur B :

```
  [OK]    Calibrer le lecteur si nécessaire : calibration existante (par tête), pas de recalibration
  [!]     Calibrer le lecteur si nécessaire : calibration existante (par tête), pas de recalibration ; mesurée sur le lecteur A
```

Le texte gris « Règles appliquées à la copie : ... » de l'onglet est lui aussi identique dans les deux modes.

### Verdicts

**Réussite.** La restauration est réussie si le contrôle de toutes les pistes, quand il a eu lieu, n'a laissé aucune piste faible. En mode secteur, la comparaison doit en outre avoir trouvé une copie identique.

**Réussite avec réserve.** En copie de flux, le verdict devient « RESTAURATION RÉUSSIE (avec réserve : protection non reproductible) » dès que la copie a reçu au moins une piste non reproductible de l'original, ou qu'au moins un cylindre a été préservé par « Écraser quand même ». La phrase d'explication est alors complétée, selon le cas, par :

- « Attention : N piste(s) de l'original non reproductible(s) (zone instable, protection contre la copie probable) : la copie n'en a reçu qu'un tour figé et risque de ne pas fonctionner. » : pistes non reproductibles réellement écrites ;
- « N piste(s) non reproductible(s) de l'original préservée(s), non réécrite(s) : protection d'origine intacte. » : pistes non reproductibles situées sur des cylindres préservés ;
- « Cylindres ... ni réécrits ni contrôlés (disquette reconnue comme l'original) : s'il s'agissait d'une copie, elle est incomplète ; effacez-la puis relancez la restauration. ».

**Échec en fin de parcours.** Sinon, le verdict est « RESTAURATION ÉCHOUÉE : » suivi des raisons, séparées par « ; ». Il est complété par « Essayez une autre disquette de destination ; si le problème persiste, nettoyez les têtes du lecteur. Le détail est dans le rapport. ».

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
- « résultat de calibration refusé » : « Arrêter » dans la fenêtre de décision qui suit une calibration au résultat douteux ;
- « calibration rapide sans mesure exploitable » : test rapide dont les cylindres mesurés n'ont pas pu être relus ;
- « une face ne réagit pas à la précompensation » : test rapide, à partir de la deuxième passe, le décalage d'une tête ne varie pas avec la précompensation écrite, alors que la pente de la référence prévoyait une variation d'au moins 4 ns (journal : « [tête N] Calibration : le décalage ne varie pas avec la précompensation écrite, cette face n'a pas été écrite (tête ou circuit d'écriture défaillant ?). ») ; essayez une autre disquette, puis faites contrôler la tête et le lecteur ;
- « aucun cylindre réécrivable sans toucher aux pistes non reproductibles : rien n'a été écrit » : garde de l'écriture sur une disquette identique à l'original, voir « Sonde de la destination » ;
- « séquence arrêtée sans suite, voir le journal » : un chien de garde arrête la restauration si plus aucune commande, étape, calibration ou contrôle n'est en cours pendant plus de 5 secondes hors de la pause.

### Refus au départ et verrouillage

Le bouton « RESTAURER LA DISQUETTE » refuse de démarrer, avec un message :

- si une opération est déjà en cours : « Une opération est déjà en cours : attendez sa fin ou cliquez sur « Arrêter ». » ;
- si `gw.exe` est introuvable ;
- si le module d'analyse de flux n'a pas pu être compilé : « Restauration impossible : le module d'analyse de flux n'a pas pu être compilé, le contrôle strict des pistes n'est donc pas disponible. » ;
- si « Secteurs durs » ou « TG43 » sont cochés dans l'onglet « Écriture » ;
- si le dossier de sauvegarde ne peut pas être créé : « Dossier de sauvegarde inaccessible : ... ».

Pendant la restauration :

- les autres onglets, les trois cadres, le bouton « RESTAURER LA DISQUETTE », le choix « Lecteur » du bandeau et la case « Mode expert » sont désactivés ;
- « Enregistrer » et « Réinitialiser » sont désactivés, et les réglages temporaires de l'onglet « Écriture » ne sont pas enregistrés dans la configuration : celle-ci n'est enregistrée qu'à la fin de la restauration, onglet « Écriture » rétabli, avec les calibrations et les niveaux obtenus ;
- pendant une commande gw, tout l'onglet est inactif : « Arrêter » est alors le seul moyen d'interrompre ;
- pendant la pause, « Arrêter » est inactif : l'interruption se fait avec « Annuler ».
