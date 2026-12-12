# Installation

Greaseweazle Studio est une interface graphique pour `gw.exe`, le programme officiel de la carte Greaseweazle. Il n'y a rien à installer au sens Windows : vous branchez la carte et le lecteur, vous copiez `GreaseweazleGUI.exe` à côté de `gw.exe`, puis vous le lancez. Cette page va du câblage au premier test de la carte, puis décrit la mise à jour. Les termes techniques sont définis dans le [Glossaire](Glossaire).

## Avant de commencer

- Un PC sous Windows 10 ou 11.
- Une carte Greaseweazle et un câble USB de données (certains câbles ne servent qu'à la charge).
- Un lecteur de disquette, par exemple un lecteur 3,5" de PC ou d'Amiga, et de quoi l'alimenter.
- Une nappe 34 fils, le câble plat entre la carte et le lecteur : nappe de PC avec torsade, ou nappe droite.
- Les « host tools » Greaseweazle (`gw.exe`) et Greaseweazle Studio, téléchargés à l'étape 3.

## Pas à pas

### 1. Brancher le lecteur sur la carte

1. Travaillez hors tension : câble USB débranché, alimentation du lecteur coupée.
2. Reliez la carte au lecteur avec la nappe, en respectant la broche 1 des deux côtés. Sur la nappe, c'est en général le fil de couleur. Sur une carte V4.1, la broche 1 est du côté opposé au connecteur d'alimentation de la carte (page [V4.1 Setup](https://github.com/keirf/greaseweazle/wiki/V4.1-Setup) du wiki Greaseweazle, ou page de votre modèle).
3. Notez si le lecteur est branché avant ou après la torsade de la nappe : ce détail fixe la connexion du lecteur (étape 2).
4. Alimentez le lecteur. Un lecteur 3,5" n'a en général besoin que du 5 V : le connecteur d'alimentation d'une V4.1 suffit le plus souvent. Un lecteur 5,25" demande en général aussi du 12 V, donc une alimentation séparée. Si une même alimentation externe, branchée sur la carte, alimente la carte et le lecteur, retirez le cavalier « USB 5V ENABLE » de la V4.1. Ordre recommandé par la page V4.1 Setup : le lecteur, puis l'USB, et seulement ensuite l'alimentation séparée du lecteur.
5. Branchez le câble USB sur le PC. Windows installe le pilote seul : la carte apparaît comme un port COM (par exemple `COM3`) dans le Gestionnaire de périphériques, rubrique « Ports (COM et LPT) ».

### 2. Repérer la bonne connexion du lecteur

La connexion dépend de la nappe et du lecteur, pas du type de disquette.

| Votre montage | Connexion à choisir |
|---|---|
| Lecteur de PC **après la torsade** d'une nappe de PC | `A` |
| Lecteur de PC **avant la torsade**, ou sur une nappe droite | `B` |
| Lecteur Amiga ou autre lecteur « Shugart » sur une **nappe droite** | `0` à `3`, selon son cavalier de sélection (DS0 à DS3) |

Un lecteur 3,5" de PC seul au bout d'une nappe de PC correspond à `A`, la valeur par défaut. Il lit et écrit aussi les disquettes Amiga double densité, car gw fait le codage sur le PC. Le détail figure sur la page [Drive Select](https://github.com/keirf/greaseweazle/wiki/Drive-Select) du wiki Greaseweazle. Un mauvais choix n'endommage rien : le lecteur ne répond pas, simplement.

Depuis la 12.11, l'application ne cherche pas le lecteur branché au démarrage : elle reprend la connexion choisie à la session précédente, `A` au premier lancement. Choisissez donc vous-même votre lecteur dans la page « Lecteurs » (étape 4). La carte « Tester le Greaseweazle » de l'Accueil dit quelles connexions répondent (étape 7), mais elle ne distingue pas `A` de `2`, ni `B` de `1`, qui partagent une ligne de sélection, et cite en général `A` ou `B` : pour un lecteur Amiga ou Shugart réglé en DS2 ou DS1, choisissez `2` ou `1`.

### 3. Mettre les fichiers au bon endroit

1. Téléchargez l'archive Windows des host tools depuis les [releases Greaseweazle](https://github.com/keirf/greaseweazle/releases). Greaseweazle Studio a été développé et testé avec la version 1.23.
2. Extrayez l'archive, par exemple dans `C:\greaseweazle-1.23\`. Choisissez un dossier accessible en écriture, pas `C:\Program Files` : l'application y enregistre ses réglages.
3. Téléchargez `GreaseweazleGUI.exe` depuis la page [Releases](https://github.com/Bartozorus/GreaseweazleGUI_Studio/releases) de Greaseweazle Studio.
4. Copiez-le dans le dossier de `gw.exe`, à côté de lui. Laissez `gw.exe` avec les fichiers extraits en même temps que lui.

L'application cherche `gw.exe` uniquement dans son propre dossier. Elle y crée aussi son fichier de réglages `GreaseweazleGUI.json` (voir [Configuration et fichiers](Configuration-et-fichiers)).

### 4. Lancer l'application

Branchez la carte et alimentez le lecteur avant de lancer l'application.

1. Double-cliquez sur `GreaseweazleGUI.exe`. Si Windows affiche « Windows a protégé votre ordinateur », suivez l'étape 5.
2. La fenêtre s'ouvre sur la page « Accueil », tant que le dossier de la Bibliothèque n'est pas réglé, puis sur la Bibliothèque. À gauche, le rail mène aux cinq rubriques : « Accueil », « Bibliothèque », « Disquettes », « Lecteurs » et « Paramètres » (voir [Se repérer dans la fenêtre](Premiers-pas#se-repérer-dans-la-fenêtre)). Le journal, en bas de la fenêtre, affiche la version et les dossiers utilisés (voir « Ce que vous verrez »).
3. Choisissez votre lecteur : cliquez sur « Changer », à droite du bandeau, puis choisissez-le dans « Lecteur qui écrit les disquettes : », en haut de la page « Lecteurs », d'après le tableau de l'étape 2 : depuis la 12.11, l'application ne le cherche plus au démarrage, et reprend ensuite celui que vous avez choisi ; sur une connexion qui porte des lecteurs nommés, le dernier lecteur nommé choisi sur elle, à défaut le premier enregistré.

### 5. Si Windows bloque le lancement (SmartScreen)

SmartScreen, le filtre de Windows, avertit avant de lancer un programme téléchargé qu'il ne connaît pas. Il réagit presque toujours à `GreaseweazleGUI.exe`, et c'est attendu (voir [Signature, SmartScreen et antivirus](#signature-smartscreen-et-antivirus)).

1. Dans la fenêtre « Windows a protégé votre ordinateur », cliquez sur « Informations complémentaires ».
2. Vérifiez que l'application indiquée est bien `GreaseweazleGUI.exe`.
3. Cliquez sur « Exécuter quand même ».

Avant le premier lancement, vous pouvez aussi cocher « Débloquer » dans les « Propriétés » du fichier, onglet « Général », ou lancer `Unblock-File -Path .\GreaseweazleGUI.exe` dans PowerShell, depuis le dossier.

Si l'antivirus met le fichier en quarantaine, ou si Windows ne propose pas « Exécuter quand même », utilisez le script `GreaseweazleGUI.ps1` publié avec chaque release. Il offre les mêmes fonctions et se lit dans un éditeur de texte (voir [Lancer le script plutôt que l'exécutable](#lancer-le-script-plutôt-que-lexécutable)). Sur un poste d'entreprise, consultez d'abord son administrateur.

### 6. Lire le bandeau

Le bandeau est la bande bleue en haut de la fenêtre. Depuis la 12.12, sa partie droite porte, de gauche à droite, le bouton « Aide », une pastille qui résume le matériel et le bouton « Changer ».

![La page « Accueil » et le bandeau au premier lancement](images/accueil.png)

*La page « Accueil », le rail de gauche et, en haut à droite du bandeau, la pastille entre les boutons « Aide » et « Changer ».*

| Élément | Ce qu'il indique |
|---|---|
| « gw.exe prêt », précédé d'un point vert | `gw.exe` est trouvé. Un point rouge et « gw.exe introuvable » : reprenez l'étape 3. |
| « Écrit : … » | Le lecteur qui lit et écrit : `A` au premier lancement, puis le dernier choisi ; sur une connexion qui porte des lecteurs nommés, le dernier lecteur nommé choisi sur elle, à défaut le premier enregistré. L'application ne reconnaît pas le lecteur branché : choisissez-le d'après le tableau de l'étape 2. |
| « Lu par : … » | Le lecteur qui relira vos disquettes : « Lu par : le même lecteur » tant que vous n'en choisissez pas un autre (voir [Lecteurs](Autres-onglets#lecteurs)). |
| « Changer » | Ouvre la page « Lecteurs », comme un clic sur la pastille. L'infobulle de la pastille et du bouton donne le lecteur qui écrit, le lecteur qui lira et le port du Greaseweazle. |
| « Aide » | Ouvre la page de ce wiki qui correspond à la page affichée. La touche F1 a le même effet. |

Les réglages du bandeau des versions précédentes ont changé de place :

- **Le lecteur** se choisit dans la page « Lecteurs », liste « Lecteur qui écrit les disquettes : », qui propose les six connexions puis vos lecteurs nommés. À côté, « Les disquettes seront lues par : » choisit le lecteur cible. Cette page permet aussi de nommer vos lecteurs, par exemple quand plusieurs se branchent tour à tour sur la même connexion.
- **Le port** se règle dans la même page, cadre « Greaseweazle », champ « Port COM : ». Laissez-le vide (texte gris « auto ») : la carte est trouvée automatiquement. Saisissez un port, par exemple `COM3`, seulement si la détection échoue ou si plusieurs cartes sont branchées.
- **« Mode expert »** est dans la page « Paramètres », thème « Général ». La case est décochée à la première installation : les pages « Délais » et « Commande libre » ne sont pas proposées ; elles cochent la case d'elles-mêmes quand vous les ouvrez. Toutes les autres pages le sont, sans le mode expert. Cochée, la case affiche aussi les options avancées de l'onglet « Écriture ».
- **« Chrono »** devient « Afficher les durées dans le journal », dans le même thème. Facultative : elle affiche le temps écoulé à la fin de chaque commande gw et, depuis la 12.12, les durées de l'application au journal.

### 7. Tester la carte

Dans la page « Lecteurs », cliquez sur le bouton « Tester le Greaseweazle », dans le cadre « Greaseweazle », ou, dans la page « Accueil », sur la carte du même nom, sur la quatrième ligne à gauche (faites défiler la page si besoin). Ce test n'a pas besoin de disquette et ne fait pas tourner le moteur. Il vérifie que la carte répond (`gw info`), puis essaie les six connexions et dit lesquelles répondent. Il ne change pas le lecteur qui écrit.

Si la carte et le lecteur répondent, l'installation est terminée. La page [Premiers pas](Premiers-pas) décrit ensuite deux opérations complètes : écrire un jeu Amiga sur une disquette, puis sauvegarder une disquette dans un fichier.

## Ce que vous verrez

### Au démarrage

Exemple avec une carte V4.1 et un lecteur 3,5" de PC au bout d'une nappe de PC, les deux programmes étant dans `C:\greaseweazle-1.23\` :

```
Greaseweazle Studio v12.14
Répertoire  : C:\greaseweazle-1.23
gw.exe      : trouvé
Config      : aucune, valeurs par défaut
Extraction  : C:\…\AppData\Local\Temp\GreaseweazleGUI
Index       : C:\…\AppData\Local\GreaseweazleGUI
```

Si `gw.exe` manque, la troisième ligne devient `gw.exe      : ABSENT - placez ce script dans le répertoire de gw.exe`. Aux lancements suivants, la quatrième devient `Config      : chargée depuis GreaseweazleGUI.json`. Depuis la 12.11, le démarrage ne cherche plus les lecteurs : « Tester le Greaseweazle » le fait à la demande (étape 7). Depuis la 12.12, une ligne peut s'ajouter quand le démarrage supprime les images extraites des archives ZIP lors des séances précédentes : `Dossier temporaire : … dossier(s) d'archives extraites lors de séances précédentes supprimé(s).`

### Au test de la carte

Extrait du journal, sans les lignes `MCU:`, `Serial:` et `USB:` de gw. Les valeurs `...` dépendent de votre carte.

```
>>> gw info
Host Tools: 1.23
Device:
  Port:     COM3
  Model:    Greaseweazle V4.1
  Firmware: ...
<<< Terminé (code retour : 0, ...)

Détection des lecteurs : recherche de la piste 0 sur A, B, 0, 1, 2, 3 …
A et 2 utilisent la même ligne de sélection : …
Connexions qui répondent : A.
```

`Host Tools` est la version de `gw.exe`. Suivent le port, le modèle et le firmware de la carte. `(Bootloader)` après le firmware signifie que la carte est en mode mise à jour. `code retour : 0` signifie que gw a terminé sans erreur.

La ligne `A et 2 …` rappelle que ces deux réglages ne se distinguent pas (étape 2). `Connexions qui répondent` liste les connexions où un lecteur a répondu. Le test ne change pas le lecteur qui écrit ; il signale seulement quand la connexion de ce lecteur ne répond pas. La recherche peut aussi se terminer ainsi :

| Ligne | Signification |
|---|---|
| `La connexion 0 du lecteur choisi ne répond pas. Le lecteur choisi reste « 0 » : …` | Un lecteur répond ailleurs, mais pas sur la connexion du lecteur qui écrit. Choisissez le lecteur réellement branché dans « Lecteur qui écrit les disquettes : » de la page « Lecteurs » ; le message garde l'ancien nom de cette liste. |
| `Aucun lecteur détecté : …` | Voir « En cas de problème ». |
| `Lecteur 3 : non pris en charge par cette carte (ligne de sélection absente).` | Votre carte ne câble pas cette ligne de sélection, et ce lecteur est sauté. Certains modèles de carte n'en câblent qu'une partie. Sans conséquence si votre lecteur utilise une autre ligne. |
| `Détection des lecteurs interrompue : …` | gw a renvoyé une erreur sans rapport avec un lecteur, le plus souvent parce que la carte n'est pas branchée ou que le port saisi dans « Port COM : » est faux. |

Si gw affiche `*** New firmware version ... is available`, un firmware plus récent existe. Cette mise à jour n'est pas nécessaire pour commencer. Elle se fait dans la page « Outils », que le lien « Outils de la carte et du lecteur… » de la page « Lecteurs » ouvre, bouton « Mise à jour firmware ».

### Vérifier la rotation du lecteur (facultatif)

Insérez une disquette quelconque, puis cliquez sur « Mesurer la vitesse (rpm) » dans la page « Outils » (Lecteurs, lien « Outils de la carte et du lecteur… »). Pour un lecteur 3,5", la valeur `Rate` doit être proche de 300 tours par minute. Une ligne `Command Failed:` contenant `No Index` signifie que le lecteur n'a vu aucun tour : disquette absente, mauvais lecteur choisi ou lecteur non alimenté (voir [Outils](Autres-onglets#outils)).

## Changer la langue

L'interface suit la langue d'affichage de Windows : français si elle est française, anglais sinon. Pour forcer une langue, lancez l'application avec `-Language fr` ou `-Language en` :

1. Faites un clic droit sur `GreaseweazleGUI.exe`, puis « Créer un raccourci » (sous Windows 11, dans « Afficher d'autres options »).
2. Ouvrez les « Propriétés » du raccourci.
3. Dans le champ « Cible », ajoutez ` -Language en` après le chemin, par exemple `C:\greaseweazle-1.23\GreaseweazleGUI.exe -Language en`, puis « OK ».
4. Lancez l'application par ce raccourci.

## Mettre à jour l'application

1. Fermez Greaseweazle Studio.
2. Remplacez `GreaseweazleGUI.exe` par celui de la nouvelle release, dans le même dossier. Gardez `GreaseweazleGUI.json`, qui contient vos réglages.
3. Lancez l'application. Vos réglages sont repris. « Mode expert » garde son état ; il est coché si vos réglages viennent d'une version qui n'enregistrait pas ce choix.

### Les calibrations après une mise à jour

Chaque courbe de calibration enregistre la version du calcul qui l'a produite. Ce calcul ne change pas à chaque version de l'application : tant qu'il reste le même, vos calibrations sont reprises sans question.

**Mise à jour vers la 12.14.** Le calcul de calibration ne change pas : vos courbes, courbes croisées et recalages compris, sont reprises sans question, et rien n'est à recalibrer. Tenez compte de ces points :

- Une image IPF dont une piste n'a pas la longueur des autres, souvent le cylindre 0 d'une image à longues pistes ou la longue piste d'une protection, est maintenant écrite avec, pour cette piste, la précompensation de sa propre longueur. Les autres pistes ne changent pas. Pour écrire comme la 12.13, décochez « Adapter la précompensation à la longueur de chaque piste (images IPF) » dans la page « Paramètres », thème « Écriture » (voir [Écrire une image](Écriture)).
- Le recalage d'une courbe croisée va maintenant jusqu'à 32 ns par tête, au lieu de 16 ns : un recalage enregistré à 16 ns peut augmenter à la prochaine relecture d'une disquette par le lecteur cible. Quand il atteint ce plafond, la fenêtre et le journal conseillent de refaire la calibration croisée (voir [Recaler la courbe croisée](Précompensation-et-calibration#recaler-la-courbe-croisée-sur-une-relecture-par-le-lecteur-cible)).
- Dans l'onglet « Qualité & alignement », une piste sans aucun signal reconnaissable, le plus souvent une piste jamais formatée, est affichée « SANS SIGNAL » et n'est plus jugée : une disquette jugée « SUPPORT CRITIQUE » par la 12.13 pour cette seule raison ne l'est plus. Au-delà de 4 pistes sans signal, ou d'un quart des pistes lues, l'état devient « SUPPORT À SURVEILLER ». Une piste presque vide montre « - » dans la colonne « Asym. » : son asymétrie n'est plus mesurée, et son score peut baisser par rapport à la 12.13 (voir [Qualité et alignement](Qualité-et-alignement)).
- La mesure d'une disquette, dans l'onglet « Qualité & alignement », ne compte plus le trou de signal que le duplicateur d'un original laisse parfois près de l'index, au même endroit à chaque tour : une piste d'original jugée « À SURVEILLER » par la 12.13 pour cette seule raison peut maintenant être SAINE. La restauration et le contrôle après écriture comptent ce trou comme avant : le bilan de l'original d'une restauration peut donc montrer « à surveiller » une piste que la mesure dit saine (voir [Analyse d'une piste](Qualité-et-alignement#analyse-dune-piste)). Dans la colonne « vs réf », une piste restée sans score dans la référence montre « - » au lieu de « -99 % ».
- Une nouvelle page, « Assistant d'alignement », dans la rubrique « Lecteurs », aide à régler le capteur de piste 0 d'un lecteur démonté (voir [Assistant d'alignement](Assistant-d'alignement)).

La case de la précompensation par piste s'enregistre sous une nouvelle clé, `trackLenFix`, qu'une version précédente ignore (voir [Section `write`](Configuration-et-fichiers#section-write)).

**Mise à jour vers la 12.13.** Le calcul de calibration ne change pas : vos courbes et vos recalages sont repris, et rien n'est à recalibrer. Tenez compte de ces points :

- Au premier lancement, la case « Corriger les zones écartées de l'attendu (lecteur cible) » est cochée une fois, même si elle était décochée, et une ligne du journal le dit ; votre choix suivant est gardé. La nouvelle case « Corriger une tête écartée de l'attendu (lecteur cible) » de la page « Paramètres » est cochée par défaut. Ces deux corrections n'agissent qu'avec le contrôle après écriture et 2 passes de réécriture au moins, et peuvent ajouter des passes, donc du temps, à une écriture pour un lecteur cible (voir [Contrôle après écriture](Contrôle-après-écriture)).
- Le score d'un contrôle ou d'une mesure jugés pour un lecteur cible ne se compare pas à celui de la 12.12. Pour une disquette qui demande au lecteur qui écrit plus de précompensation que d'habitude, la courbe écrite pour le lecteur cible est moins pentue qu'en 12.12, à niveau médian égal.
- Avec une liste de référence, le tri de la Bibliothèque par « État » identifie d'abord tous les fichiers de la liste affichée : sur une grande collection, la première fois peut durer.

**Mise à jour vers la 12.12.** Le calcul de calibration ne change pas : vos courbes, courbes croisées comprises, sont reprises sans question, et rien n'est à recalibrer. Tenez compte de ces points :

- La rangée d'onglets disparaît : un rail, à gauche, mène aux rubriques, et chaque ancienne page a sa place dans l'une d'elles (voir [Où sont passés les onglets ?](Premiers-pas#où-sont-passés-les-onglets-)). Dans la Bibliothèque, « Écriture rapide » et « Écriture lente » deviennent un seul bouton, « Écrire sur disquette », qui ouvre la page « Écrire » : « Rapide » y correspond à l'ancienne écriture rapide, « Soignée » à l'écriture lente.
- Le bandeau ne porte plus que le bouton « Aide », une pastille qui rappelle l'état de `gw.exe`, le lecteur qui écrit et le lecteur cible, et le bouton « Changer », qui ouvre la page « Lecteurs ». Le lecteur et le port se choisissent dans cette page ; « Mode expert » et « Afficher les durées dans le journal », l'ancienne case « Chrono », sont dans la page « Paramètres », thème « Général » (voir [Lire le bandeau](#6-lire-le-bandeau)).
- Une recherche vide de la Bibliothèque montre tous les jeux ; l'arborescence des dossiers est l'affichage « Dossiers » de la liste « Affichage : ».
- Les recalages des courbes croisées appris par une version précédente sont convertis à la nouvelle règle d'écriture pour un lecteur cible au premier démarrage, et une ligne du journal en donne le nombre. Une disquette écrite pour un lecteur cible avec une version précédente ne recale plus la courbe croisée : réécrivez-la, puis mesurez-la avec le lecteur cible (voir [Recaler la courbe croisée](Précompensation-et-calibration#recaler-la-courbe-croisée-sur-une-relecture-par-le-lecteur-cible)).
- La case « Corriger les zones écartées de l'attendu (lecteur cible) » est décochée une fois, même si elle était cochée ; une ligne du journal le dit. Vous pouvez la recocher : votre choix est ensuite gardé.
- Le score d'une mesure est celui de la pire piste : une disquette « BON » avec la version précédente peut apparaître « MOYEN » sans avoir changé (voir [Qualité et alignement](Qualité-et-alignement#à-lécran)).
- L'écriture lente avec contrôle d'une image ADF, ou IPF sans protection, ne demande plus la vérification de gw : la case « Sans vérification » n'y a plus d'effet. Pour une écriture vérifiée par gw seul, décochez « Contrôler toutes les pistes » (voir [Vérification du contenu](Contrôle-après-écriture#vérification-du-contenu)).
- Après une écriture depuis la Bibliothèque, l'onglet « Écriture » garde l'image et les réglages de l'opération, et les enregistre : vos réglages d'avant ne reviennent plus.

Les nouveaux réglages s'enregistrent sous de nouvelles clés, qu'une version précédente ignore (voir [Configuration et fichiers](Configuration-et-fichiers#section-write)).

**Mise à jour vers la 12.11.** Le calcul de calibration ne change pas : vos courbes 12.10, courbes croisées comprises, sont reprises sans question, et rien n'est à recalibrer. Tenez compte de ces points :

- La mesure sur l'image règle désormais le facteur de la disquette sur l'asymétrie relue. Les facteurs de marque mesurés avant la 12.11 ne sont plus appliqués, et le journal le rappelle au démarrage : refaites une mesure sur l'image pour chaque marque. D'ici là, une écriture sans mesure prend le facteur 1 (voir [La mesure sur l'image à écrire](Précompensation-et-calibration#la-mesure-sur-limage-à-écrire)).
- L'application ne cherche plus le lecteur au démarrage : choisissez vous-même le lecteur branché, dans la liste « Lecteur : » du bandeau en 12.11, dans « Lecteur qui écrit les disquettes : » de la page « Lecteurs » depuis la 12.12. Vous pouvez nommer vos lecteurs dans la fenêtre « Lecteurs » ; vos calibrations restent sous le lecteur sans nom de leur connexion (voir [Lecteurs](Autres-onglets#lecteurs)).
- L'onglet « Écriture » est réorganisé en trois étapes : les options rarement changées sont dans ses options avancées, que le lien « Options avancées… » affiche (voir [Écriture](Écriture#les-trois-étapes-de-longlet)).

Tant que vous n'enregistrez aucun lecteur, le fichier de configuration n'a pas de bloc de lecteurs : une 12.10 le relit en ignorant les clés propres à la 12.11, et le retour à la 12.10 se fait sans précaution. Avec des lecteurs enregistrés, une 12.10 garde leurs calibrations sans les employer : voir [Configuration et fichiers](Configuration-et-fichiers#lecteurs-drives).

**Mise à jour vers la 12.10.** Le calcul de calibration de la double densité, long track compris, passe à la version 12.10 : au premier démarrage, vos courbes double densité sont mises de côté, et la fenêtre « Calibrations d'un autre calcul » s'ouvre. Recalibrez le lecteur qui écrit, de préférence en test fin, sur une disquette sacrifiée en bon état. Les facteurs mesurés sur l'image avec les anciennes courbes ne sont plus appliqués : ils se remesurent à la première écriture lente d'une disquette de la marque. Les courbes haute densité ne changent pas (voir [Calibrations d'un autre calcul](Précompensation-et-calibration#calibrations-dun-autre-calcul)). Tenez compte aussi de ces points :

- Chaque lecteur a désormais ses propres courbes. Celles de la 12.9 sont rangées sous le lecteur qu'elles portent ; si vous aviez calibré deux lecteurs, seule la dernière courbe de chaque famille existait : calibrez aussi l'autre lecteur (voir [Courbes par lecteur](Précompensation-et-calibration#courbes-par-lecteur)).
- La correction « lecteur cible » de la 12.8.1 et de la 12.9 est retirée, et sa valeur n'est pas reprise. Pour écrire une disquette destinée à un autre lecteur, faites une calibration croisée, puis choisissez ce lecteur dans la liste « Lecteur cible : » de l'onglet « Écriture » (voir [Calibration croisée pour un lecteur cible](Précompensation-et-calibration#calibration-croisée-pour-un-lecteur-cible)).

Si vous revenez à la 12.9, elle propose au démarrage de garder ou de mettre de côté les courbes du calcul 12.10. Elle ne voit que les courbes du lecteur qui écrivait au dernier enregistrement, ignore la liste « Lecteur cible » et les courbes croisées, et les perd dès qu'elle enregistre la configuration ; sa correction « lecteur cible » y vaut 0.

**Mise à jour vers la 12.9.** Le calcul de calibration de la double densité, long track compris, passe à la version 12.9 : la calibration complète conditionne d'abord le lecteur par une écriture, et ses passes de mesure changent (voir [La version du calcul de calibration](Précompensation-et-calibration#la-version-du-calcul-de-calibration)). Au premier démarrage, vos courbes double densité sont mises de côté, et la fenêtre « Calibrations d'un autre calcul » s'ouvre : choisissez « Recalibrer (conseillé) », de préférence en test fin, et prévoyez une disquette sacrifiée. Les courbes haute densité, calcul 12.7, sont reprises sans question. Tenez compte aussi de ces points :

- Les facteurs mesurés sur l'image avant la 12.9 ne sont plus appliqués, et le journal le rappelle au démarrage. Le facteur est désormais mémorisé pour chaque marque de disquette : après la recalibration, refaites la mesure sur l'image pour chaque marque, choisie dans la liste « Marque » de la fenêtre « Mesure de la disquette ». D'ici là, une écriture sans mesure utilise le facteur 1 (voir [Le facteur du lecteur](Précompensation-et-calibration#le-facteur-du-lecteur)).
- Une calibration ne démarre plus d'elle-même : l'avertissement de calibration attend votre réponse, que la calibration soit seule ou avant une écriture. Seule exception : la disquette à écrire, quand la case « Écriture sans surveillance » de l'onglet « Écriture » est cochée (voir [Écriture sans surveillance](Écriture#écriture-sans-surveillance)).
- Une calibration complète double densité dure environ 2 minutes de plus : l'écriture qui prépare le lecteur écrit une fois de plus toutes les pistes de la disquette. Avec le nouvel essai des cylindres non convergés, une piste reçoit au plus 8 écritures en test fin, 10 en test standard et 11 pour la mesure complète d'une disquette, au lieu de 6, 8 et 10.
- Les relectures des 5 dernières mesures sur l'image sont gardées, pour améliorer le calcul : environ 330 Mo dans le dossier temporaire de Windows. Pour ne rien garder, réglez `contentKeepMeasures` à 0 dans la section `write` du fichier de configuration (voir [Section `write`](Configuration-et-fichiers#section-write)).

Si vous revenez à la 12.8.2, elle met de côté les courbes calibrées en 12.9 et vous propose de les conserver ou de recalibrer. Elle n'applique pas les facteurs mesurés par la 12.9 et, dès qu'elle enregistre la configuration, au plus tard à sa fermeture, efface ceux qu'elle ne sait pas lire, en particulier les facteurs supérieurs à 1, et retire la marque des autres. De retour en 12.9, refaites donc les mesures sur l'image, marque par marque.

**Mise à jour vers la 12.8.2.** Cette version efface autrement une disquette double densité avant de l'écrire : elle efface d'abord ses pistes en haute fréquence, puis écrit l'image sans pré-effacement (voir [L'effacement avant l'écriture](Écriture#leffacement-avant-lécriture)). Chaque passe d'une calibration double densité ou long track fait de même, et le calcul de calibration de ces familles passe donc à la version 12.8.2. Au premier démarrage, vos courbes double densité et long track sont mises de côté, et la fenêtre « Calibrations d'un autre calcul » s'ouvre (voir ci-dessous). Choisissez « Recalibrer (conseillé) », car ces courbes ont été mesurées avec l'ancienne méthode d'écriture, et prévoyez une disquette sacrifiée. Les courbes haute densité, calcul 12.7, sont reprises sans question. Après la mise à jour, tenez compte aussi de ces points :

- Les facteurs mesurés sur l'image par la 12.8.1 ne sont plus appliqués, et le journal le rappelle à chaque démarrage. Après la recalibration, la prochaine écriture lente mesurée « sur l'image à écrire » refait la mesure. D'ici là, une écriture sans mesure utilise le facteur 1.
- Les courbes mémorisées par marque de disquette lors d'une mesure complète sont à remesurer.
- Si vous aviez décoché « Pré-effacer chaque piste », cette case, devenue « Effacer avant d'écrire », est recochée une seule fois, et le journal l'indique. Décochez-la de nouveau si vous ne voulez aucun effacement avant l'écriture.
- Le contrôle après écriture et l'onglet « Qualité & alignement » calculent autrement les erreurs et la stabilité : pour une même disquette, ils trouvent moins d'erreurs et un score plus bas, donc meilleur. Le nombre d'erreurs admis pour une piste SAINE est abaissé en conséquence (voir [États et seuils](Qualité-et-alignement#états-et-seuils)). Une référence de l'onglet Qualité fixée avec une version précédente garde ses anciens scores : après une nouvelle mesure, cliquez sur « Fixer comme référence ».
- Le contrôle après écriture ne réécrit plus une [piste déjà hors norme](Glossaire#piste-déjà-hors-norme) dans l'original ou l'image SCP, protection comme Copylock ou défaut d'origine. Une écriture ratée sur cette piste n'est donc pas détectée.
- N'effacez plus une disquette double densité en continu juste avant de l'écrire, avec un aimant ou le bouton « EFFACER » d'une version précédente : vous perdriez le gain de la nouvelle méthode. L'écriture efface elle-même ses pistes.
- Les calibrations et les mesures durent un peu plus longtemps, l'effacement compris : la mesure « sur l'image à écrire » prend par exemple environ 12 minutes.

Si vous revenez à la 12.8.1, elle met de côté les calibrations faites avec la 12.8.2, comme celles d'un autre calcul, et n'applique pas les facteurs mesurés par la 12.8.2. Elle rétablit aussi le pré-effacement en continu de la case.

**Mise à jour vers la 12.8.1.** Aucun calcul de calibration ne change : 12.6 en double densité, 12.7 en haute densité. Vos courbes sont reprises sans question, rien n'est à recalibrer, et les courbes et mesures mémorisées par marque restent valables. Au premier démarrage, la liste « Mesure : » de l'onglet « Écriture » passe de « rapide » à « sur l'image à écrire », et le journal l'indique ; un choix « complète » est gardé. Chaque écriture lente mesurée dure donc environ 10 minutes de plus : pour revenir à la calibration rapide, choisissez « rapide, au motif » (voir [La mesure sur l'image à écrire](Précompensation-et-calibration#la-mesure-sur-limage-à-écrire)). Tant qu'aucune mesure sur l'image n'est faite, le facteur de chaque lecteur vaut 1 et les écritures sont celles de la 12.8. Si vous revenez à la 12.8, la liste repasse à « rapide », et les facteurs mesurés disparaissent à son premier enregistrement.

**Mise à jour vers la 12.8.** Aucun calcul de calibration ne change : 12.6 en double densité, 12.7 en haute densité. Vos courbes sont reprises sans question, et aucune recalibration n'est nécessaire. Avec « Test rapide : niveau et forme par disquette », l'écriture est désormais refusée sans calibration complète de référence : faites-la d'abord sur une disquette sacrifiée (voir [Activer le test rapide](Précompensation-et-calibration#activer-le-test-rapide)). Si vous revenez à la 12.7, elle repart du format `amiga.amigados` pour la restauration et la comparaison, et du lecteur A pour la restauration. Elle ignore aussi les courbes adaptées par la calibration rapide et la mémoire par marque, qu'elle efface à son prochain enregistrement. Les autres changements à connaître sont dans le [CHANGELOG](https://github.com/Bartozorus/GreaseweazleGUI_Studio/blob/main/CHANGELOG.md), rubrique « À savoir pour la mise à jour ».

**Mise à jour vers la 12.7.** Le calcul de calibration double densité reste en version 12.6 : vos courbes sont reprises sans question. La haute densité MFM à 300 tr/min se calibre désormais, avec son propre calcul, en version 12.7 (voir [Calibrer en haute densité](Précompensation-et-calibration#calibrer-en-haute-densité)). Si vous revenez à une version antérieure, elle ignore les courbes haute densité et les efface à son prochain enregistrement.

**Mise à jour vers la 12.6.** Le calcul de calibration passe à la version 12.6 : il change la valeur de la courbe sur les zones non reproductibles (voir [Précompensation et calibration](Précompensation-et-calibration#zone-non-reproductible)). Au premier démarrage, toutes vos courbes sont donc mises de côté, celles du calcul 12.4, faites avec les versions 12.4 et 12.5, comme celles d'un calcul plus ancien que vous aviez conservées. La fenêtre « Calibrations d'un autre calcul » s'ouvre : choisissez « Recalibrer (conseillé) » ou « Conserver ces courbes » (voir ci-dessous). Une calibration complète commence désormais par le préchauffage du lecteur, jusqu'à 5 minutes de lecture sans écriture : pour recalibrer, prévoyez une disquette sacrifiée et ce temps en plus.

**Mise à jour vers la 12.5.** Le calcul de calibration reste en version 12.4 : vos courbes sont reprises sans question, avec leur verdict. Une courbe marquée « NON CONVERGÉE » dans la fenêtre « Courbe » le reste : elle a été jugée sans mesure de la dérive du lecteur et sans mise à part des cylindres non reproductibles. Pour lui appliquer les nouvelles règles de vérification, refaites la calibration avec le bouton « Calibrer » de l'onglet « Écriture » (voir [Précompensation et calibration](Précompensation-et-calibration#pas-à-pas--calibrer-manuellement)).

Si la nouvelle version utilise un autre calcul, l'application met les anciennes courbes de côté. Elle copie d'abord votre configuration dans un fichier voisin, par exemple `GreaseweazleGUI.json.calib-v12.9-avant-v12.10.bak`. Le journal le signale en tête, puis la fenêtre « Calibrations d'un autre calcul » s'ouvre et liste ces courbes :

- **« Recalibrer (conseillé) »**, le bouton mis en avant, abandonne les courbes listées, dont les profils reviennent à leurs valeurs d'origine. Le calcul ayant changé, une nouvelle calibration peut donner une courbe plus juste. Les courbes du calcul actuel restent : courbes haute densité du calcul 12.7, courbes déjà refaites ou croisées, sur ce lecteur ou un autre. Le journal nomme les unes et les autres, par exemple `Calibrations d'un autre calcul abandonnées : Standard 2 us (commune), lecteur A, calcul v12.9 ; Long track 1,89 us (commune), lecteur A, calcul v12.9. Ces courbes sont retirées et leurs profils reviennent aux valeurs d'origine ; recalibrez chaque lecteur concerné depuis la carte « Calibrer le lecteur » de l'Accueil (en « Test rapide », l'écriture d'une image calibrable est refusée d'ici là).`, puis, s'il en reste, `Calibrations du calcul actuel gardées : Haute densité 1 us (commune), lecteur A.`
- **« Conserver ces courbes »** les garde telles quelles, sans plus vous les proposer tant que le calcul ne change pas. Une courbe conservée garde aussi son verdict et le plafond de son calcul : 300 ns jusqu'au calcul 12.3, puis la borne réglée lors de la calibration, 400 ns par défaut. La fenêtre signale une courbe qui atteint un plafond inférieur à la borne actuelle, par exemple par « Courbe au plafond de 300 ns de son calcul : … ». Une courbe antérieure à la 12.3 ne peut pas servir de référence au « Test rapide : niveau et forme par disquette ». Avec ce test, l'écriture est donc refusée tant qu'une calibration complète n'a pas été refaite.
- **« Fermer », la croix ou Échap** remettent la décision au prochain démarrage. D'ici là, ces courbes ne servent pas.

Après « Recalibrer » comme après la croix, le mode Auto applique les profils d'origine. Une restauration secteur par secteur en double densité calibre d'abord chaque tête en test fin. Avec « Test standard » ou « Test fin », l'écriture « Rapide » ou « Soignée » de la page « Écrire » calibre aussi d'abord le lecteur, et « ÉCRIRE LA DISQUETTE » écrit sans calibrer. Avec « Test rapide », l'écriture d'une image calibrable en double densité est refusée sans nouvelle calibration complète du lecteur. La calibration écrit un motif de test sur la disquette insérée : gardez une [disquette sacrifiée](Glossaire) à portée de main, jamais un original. Vous pouvez aussi recalibrer tout de suite avec le bouton « Calibrer » de l'onglet « Écriture », ou avec la carte « Calibrer le lecteur » de l'Accueil.

Si vous aviez la première version 12.3 publiée et n'avez fait aucune calibration depuis, vos courbes de la 12.2 sont relues dans la copie qu'elle avait faite, `GreaseweazleGUI.json.calib-v12.2.bak`, et proposées dans la même fenêtre.

Le détail des choix et des cas particuliers figure dans [Précompensation et calibration](Précompensation-et-calibration) ; les copies `.bak`, dans [Configuration et fichiers](Configuration-et-fichiers).

## En cas de problème

| Situation | Que faire |
|---|---|
| « gw.exe introuvable », avec un point rouge, dans la pastille du bandeau | Déplacez `GreaseweazleGUI.exe` à côté de `gw.exe` (étape 3) et relancez-le. |
| `Device:` suivi de `  Not found` au test de la carte | La carte n'est pas détectée, même si le code retour vaut 0. Essayez un autre câble USB de données et un autre port, directement sur le PC. Laissez vide « Port COM : », dans la page « Lecteurs ». Vérifiez la carte dans le Gestionnaire de périphériques. |
| `** FATAL ERROR:` après les lignes de la carte, puis `Séquence interrompue : gw a retourné une erreur.` | gw n'a pas pu vérifier en ligne la version du firmware (PC sans Internet, par exemple). Si `Model:` et `Firmware:` s'affichent, la carte répond. La recherche des lecteurs n'est pas lancée : vérifiez vous-même le lecteur qui écrit (étape 2). |
| `Aucun lecteur détecté : …` | Vérifiez l'alimentation du lecteur, la nappe (enfoncée des deux côtés, broche 1 respectée) et son type (étapes 1 et 2), puis cliquez de nouveau sur « Tester le Greaseweazle ». |
| `La connexion … du lecteur choisi ne répond pas. …` | Le lecteur qui écrit n'est pas celui qui est branché : choisissez la connexion qui répond dans « Lecteur qui écrit les disquettes : » de la page « Lecteurs » (étape 2). |
| Windows ou l'antivirus empêche le lancement | Suivez l'étape 5, ou utilisez le script `GreaseweazleGUI.ps1`. |
| L'interface est en anglais | Lancez l'application avec `-Language fr` (voir « Changer la langue »). |
| La fenêtre « Calibrations d'un autre calcul » revient à chaque démarrage | Vous l'avez fermée sans choisir : cliquez sur l'un de ses deux boutons. |
| `Facteurs de précompensation mesurés sur l'image : … ne sont plus appliquées. …` à chaque démarrage | Ces mesures ont été faites avec un autre calcul de calibration. Recalibrez le lecteur, puis faites une écriture lente mesurée « sur l'image à écrire » : la ligne disparaît après cette nouvelle mesure. |
| `Facteurs mesurés sur l'image avant la 12.11 : le facteur se règle désormais par l'asymétrie de lecture, ils ne sont plus appliqués. …` | Rien à recalibrer : refaites une mesure sur l'image pour chaque marque de disquette. D'ici là, une écriture sans mesure prend le facteur 1. |

Les autres cas sont classés par situation dans la page [Dépannage](Dépannage).

## Détails techniques

### Prérequis logiciels

- Windows 10 ou 11, avec Windows PowerShell 5.1 et .NET Framework 4.x, inclus dans Windows. L'exécutable, produit par PS2EXE, s'appuie sur Windows PowerShell 5.1 ; le script fonctionne aussi sous PowerShell 7.
- `gw.exe`, tiré de l'archive Windows d'une [release Greaseweazle](https://github.com/keirf/greaseweazle/releases). La liste des extensions d'images reconnues suit `gw write --help` de la version 1.23.

### Détection des lecteurs

Depuis la 12.11, seule la carte « Tester le Greaseweazle » cherche les lecteurs, après `gw info`. Chaque connexion est essayée par `gw seek --drive=<connexion> 0` (avec `--device=<port>` si « Port COM : » est rempli), celle du lecteur qui écrit en premier. Ces essais n'apparaissent pas un par un dans le journal. La recherche n'a lieu que si `gw.exe` est présent et qu'aucune opération n'est en cours.

Un lecteur répond si gw rend le code 0 sans `Command Failed`, `FATAL` ni `Track 0` dans sa sortie. `Track 0 not found` ou `Track0 signal` désignent un lecteur absent, `Invalid unit number` une ligne de sélection non câblée. Toute autre erreur arrête la recherche.

Pour chaque paire `A`/`2` et `B`/`1`, la liste des connexions qui répondent garde la lettre, sauf si le lecteur qui écrit est sur `2` ou `1`. Un lecteur absent prend environ 2,6 s, le temps que le firmware renonce à trouver la piste 0. « Arrêter » abandonne la recherche. Le résultat est un diagnostic : le lecteur qui écrit ne change pas, car `gw seek` ne reconnaît pas le lecteur branché.

### Recherche de `gw.exe`

L'application cherche `gw.exe` dans le dossier du script ou de l'exécutable, jamais dans le répertoire courant. Cela fonctionne aussi depuis un partage réseau (`\\serveur\partage\...`). Sans `gw.exe`, toute commande gw est refusée par le message « gw.exe introuvable : … Placez ce script dans le même répertoire que gw.exe. ». gw est lancé sans `cmd.exe`, avec le dossier de l'application comme répertoire de travail.

### Lancer le script plutôt que l'exécutable

Copiez `GreaseweazleGUI.ps1`, tiré d'une release ou du dossier `src/` du dépôt, dans le dossier de `gw.exe`, puis lancez-le depuis ce dossier :

```powershell
powershell -ExecutionPolicy Bypass -File .\GreaseweazleGUI.ps1 -Language fr
```

`-ExecutionPolicy Bypass` autorise ce script pour cette seule session, sans changer la stratégie d'exécution de Windows. `-Language` est facultatif.

### Modules compilés au démarrage

La comparaison de secteurs, l'analyse de flux SCP et l'index de la Bibliothèque sont écrits en C# et compilés au démarrage. Chacun est compilé séparément ; un échec n'empêche pas l'application de démarrer.

- **Comparaison** : elle passe par une boucle PowerShell, plus lente.
- **Index** : la recherche se fait directement sur le disque, et le journal affiche `Index       : module indisponible, recherche directe`.
- **Analyse de flux SCP**, sans équivalent : la mesure de « Qualité & alignement », la calibration et la restauration sont refusées, et le contrôle après écriture est ignoré. Les écritures « Rapide » et « Soignée » de la page « Écrire » écrivent sans calibration automatique, avec le profil courant. Le profil Auto traite tout flux SCP comme une image standard 2 µs.

Les textes indicatifs gris des champs vides passent par un appel à Windows déclaré au démarrage. S'il échoue, ils ne s'affichent pas, sans autre effet.

### Signature, SmartScreen et antivirus

PS2EXE embarque le script dans un hôte .NET, un type de binaire qui déclenche souvent SmartScreen et des faux positifs antivirus. L'exécutable de la dernière release est signé avec le certificat auto-signé du projet, `CN=Greaseweazle Studio`. Cette signature atteste que le fichier n'a pas été modifié, mais elle n'est pas reconnue sur un autre poste et ne prouve pas l'auteur : n'importe qui peut créer un certificat au même nom. SmartScreen avertit donc quand même. Des releases plus anciennes peuvent contenir un exécutable non signé.

Sur un poste d'entreprise, déclarer ce certificat de confiance contournerait la politique de sécurité : ne le faites pas sans l'accord de l'administrateur. Le script `.ps1`, lisible et identique, reste l'alternative. Voir aussi [Compilation et publication](Compilation-et-publication).
