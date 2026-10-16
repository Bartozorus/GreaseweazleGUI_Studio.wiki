# Formats et limites

## En bref

Greaseweazle Studio écrit presque toutes les images que gw connaît. En revanche, ses mesures sont conçues pour un seul type de disquette : le [MFM](Glossaire) double densité, le codage des disquettes Amiga, Atari ST et PC 720 Ko. Cela concerne la calibration de la précompensation, le contrôle de toutes les pistes, l'onglet « Qualité & alignement » et la restauration.

Pour les autres disquettes (haute densité, GCR, secteurs durs ou lecteur 8 pouces), l'application écrit tout de même, mais elle ignore ou refuse ces mesures, et le journal ou un message en indique la raison. Enfin, une protection à « bits faibles », une zone qui se relit différemment à chaque tour, n'est reproduite que depuis certaines images : gw la recrée à partir d'un IPF, d'un HFE v3 ou d'un EDSK, mais il n'écrit que le premier tour d'un flux, où elle reste figée. L'application repère ces pistes dans le flux d'une disquette double densité et vous prévient. Cette page rassemble toutes ces règles. Les termes techniques sont expliqués dans le [Glossaire](Glossaire).

## Pas à pas

Pour savoir ce qui s'applique à votre image ou à votre disquette :

1. Relevez l'extension et la taille du fichier. Dans l'onglet « Bibliothèque », cliquez sur l'image : le cadre de droite affiche par exemple « Image disquette (.adf) » et « Taille : 880 Ko ».
2. Cherchez la ligne correspondante dans le premier tableau si vous écrivez une image, dans le second si vous copiez ou mesurez une disquette.
3. Lancez l'opération. Quand une fonction ne s'applique pas, une ligne du journal l'indique, avec la raison entre parenthèses. Elle commence, par exemple, par « Image haute densité », « Densité de l'image non établie » ou « Contrôle de toutes les pistes non applicable ».

### Écrire une image

| Image | Bouton « Calibrer » | « Écriture rapide » et « Écriture lente » | « Contrôler toutes les pistes » |
|---|---|---|---|
| ADF double densité (880 Ko) | accepté | calibrent si besoin, puis écrivent | fait |
| IPF ou HFE en MFM double densité, long track compris | accepté | calibrent si besoin, puis écrivent | fait |
| IMG, IMA, ST, DSK sans signature Amstrad CPC | accepté | avec un format choisi : calibrent si besoin, puis écrivent ; sans format : refusent (« Format requis ») | fait |
| Autres images double densité : IMD, TD0, D88, MSA, DSK CPC... | accepté | écrivent sans calibration | fait |
| Flux : SCP, RAW, A2R, CTR | refusé | écrivent sans calibration | fait, sauf pour un SCP haute densité |
| Image haute densité | refusé | écrivent sans calibration | désactivé |
| Image ou format GCR : D64, D71, DO, PO, `commodore.1541`, `mac.800`... | accepté, mais inutile : le motif de test reste du MFM à 2 µs | écrivent sans calibration | désactivé |
| IPF ou HFE dont la cellule sort de 1 700 à 2 300 ns sans être haute densité | refusé | écrivent sans calibration | fait : non détecté |
| N'importe quelle image avec « Secteurs durs » ou « TG43 » cochés | refusé | écrivent sans calibration | désactivé |

Si le module d'analyse de flux n'a pas pu être compilé au démarrage (voir [Installation](Installation)), « Calibrer » est refusé, les deux boutons écrivent sans calibration et le contrôle des pistes est ignoré.

Une image `.scp` est d'abord analysée à la recherche de pistes protégées par des « bits faibles », que gw ne peut pas reproduire depuis un flux ; si elle en contient, l'application demande confirmation avant d'écrire. Voir « Protections à bits faibles » dans les détails techniques.

### Copier ou mesurer une disquette

| Disquette | Choix de « Format : » dans « Restauration » | Ce que fait la restauration | Onglet « Qualité & alignement » |
|---|---|---|---|
| Amiga double densité | `amiga.amigados` | les huit étapes | mesure valable |
| Atari ST | `atarist.720`, `atarist.800` ou `atarist.880` | les huit étapes | mesure valable |
| PC double densité | `ibm.360` ou `ibm.720` | les huit étapes | mesure valable |
| Amiga ou PC haute densité | `amiga.amigados_hd` ou `ibm.1440` | calibration et contrôle des pistes marqués –, comparaison faite | résultat sans valeur |
| Protégée contre la copie, ou format MFM double densité absent de la liste | « Copie exacte du flux (disquette protégée ou format inconnu) » | sonde par empreinte si une piste de l'original s'y prête ; ni calibration, ni comparaison ; contrôle des pistes fait ; pistes à bits faibles signalées, non reproductibles | mesure valable ; les pistes de protection peuvent ressortir CRITIQUE ou suivies de « (zone instable) » |
| Protégée et haute densité | aucun choix ne convient | la copie exacte du flux s'arrête à l'étape 2 | résultat sans valeur |
| GCR : Commodore 64, Apple II, Mac | aucun choix ne convient | la copie exacte du flux juge le GCR comme du MFM : résultat sans valeur | résultat sans valeur |
| Secteurs durs, lecteur 8 pouces | aucun choix ne convient | refusée si « Secteurs durs » ou « TG43 » est coché | non prévu |

L'onglet « Comparaison », visible en « Mode expert », accepte tous les formats de sa liste. Il ne compare que les pistes que ce format sait décoder : les pistes de protection d'un IPF n'y apparaissent pas, et deux lectures d'un même flux ne sont jamais identiques bit à bit.

## Exemple : un ADF haute densité en « Écriture lente »

Dans la « Bibliothèque », vous sélectionnez `D:\Amiga\Disque HD.adf`. Le cadre de droite affiche « Image disquette (.adf) » et « Taille : 1,7 Mo ». Vous cliquez sur « Écriture lente ». Le journal affiche :

```
Image sélectionnée : D:\Amiga\Disque HD.adf
Écriture lente : image entière, profil Auto, pré-effacement, effacement des pistes vides, vérification gw, 10 essais, tête 0 puis tête 1, contrôle de toutes les pistes, 3 passes de réécriture.
Image haute densité (format haute densité amiga.amigados_hd) : pas de calibration automatique, écriture avec le profil courant.
Écriture lente : 2 commande(s) gw write, tête 0 puis tête 1 ; precomp tête 0 : 0=70:40=100:65=140 ; tête 1 : 0=70:40=100:65=140
Contrôle de toutes les pistes non applicable (format haute densité amiga.amigados_hd) : l'analyse de flux est calibrée pour le MFM double densité. Écriture sans contrôle.
>>> gw write --drive=A --pre-erase --erase-empty --retries=10 --format=amiga.amigados_hd --precomp 0=70:40=100:65=140 --tracks=h=0 "D:\Amiga\Disque HD.adf"
...
All tracks verified
Écriture : aucune piste n'a nécessité de nouvel essai.
<<< Terminé (code retour : 0, ...)
```

Ligne par ligne :

- **« Écriture lente : image entière... »** : les réglages que le bouton a appliqués dans l'onglet « Écriture ».
- **« Image haute densité (...) »** : le fichier fait 1 802 240 octets, l'application a donc choisi automatiquement le format `amiga.amigados_hd`, et ce format est reconnu comme haute densité. Aucune calibration n'a lieu : les profils calibrés sont ceux des disquettes double densité.
- **« Écriture lente : 2 commande(s) gw write »** : une commande pour la tête 0, une pour la tête 1. Ici, les deux têtes reçoivent la même précompensation, celle du profil standard d'origine ; si vous avez déjà calibré votre lecteur, vous verrez vos propres valeurs.
- **« Contrôle de toutes les pistes non applicable »** : la relecture complète n'est pas effectuée ; la raison figure entre parenthèses.
- **La commande `>>> gw write`** : `--drive=A` est le lecteur choisi dans le bandeau, `--pre-erase` efface chaque piste avant de l'écrire, `--erase-empty` efface les pistes absentes de l'image, `--retries=10` autorise 10 réécritures d'une piste mal vérifiée. `--format=amiga.amigados_hd` indique le format, `--precomp` la précompensation de cette tête, `--tracks=h=0` limite la commande à la tête 0. La seconde commande est identique, avec `--tracks=h=1` et la précompensation de la tête 1.
- **`All tracks verified`** : gw a relu chaque piste juste après l'avoir écrite, et toutes étaient correctes. Pour une image haute densité, c'est le seul contrôle effectué.

## Exemple : une image PC `.img` sans format

Dans la « Bibliothèque », vous sélectionnez `D:\PC\Utilitaires.img` (« Taille : 720 Ko ») et vous cliquez sur « Écriture rapide ». Le journal affiche :

```
Image sélectionnée : D:\PC\Utilitaires.img
Écriture rapide : image entière, profil Auto, pré-effacement, effacement des pistes vides, vérification gw, 10 essais, les deux têtes ensemble, sans contrôle complet des pistes.
Nombre de faces de l'image inconnu : effacement des pistes vides désactivé (seules les pistes présentes dans l'image sont écrites).
```

Une fenêtre « Format requis » s'ouvre ensuite : « Image secteur sans géométrie (.img) : gw exige le format. Choisir le format dans l'onglet Écriture, puis relancer l'écriture. »

Explication : un `.img` contient les secteurs bout à bout, sans indiquer combien il y en a par piste. gw ne peut donc pas l'écrire sans format. L'application a déjà ouvert l'onglet « Écriture » avec votre image. Choisissez `ibm.720` dans « Format : », revenez à la « Bibliothèque » et cliquez de nouveau sur « Écriture rapide » : pour le même fichier, le format choisi est conservé.

Si votre lecteur n'a pas encore de calibration commune pour la famille standard, le journal annonce « Aucune calibration commune pour la famille Standard 2 us : calibration automatique, puis écriture. » et la fenêtre d'avertissement « Calibration precomp » s'ouvre. Elle rappelle que la calibration écrit plusieurs fois sur les mêmes pistes, ce qui peut fatiguer la disquette, et vous propose de la faire sur une disquette sacrifiée : cochez la case, remplacez votre disquette par une disquette sans valeur, puis cliquez sur « Lancer la calibration » ; à la fin de la calibration, une fenêtre vous demande de remettre votre disquette, puis de cliquer sur « Écrire l'image ». Sans réponse, la calibration démarre d'elle-même au bout de 120 s, sur la disquette insérée ; de même, la fenêtre de fin de calibration écrit l'image sur la disquette insérée au bout de 120 s sans réponse. Le détail figure dans [Précompensation et calibration](Précompensation-et-calibration).

Si la calibration existe déjà, ou une fois qu'elle est terminée, l'écriture démarre :

```
>>> gw write --drive=A --pre-erase --retries=10 --precomp 0=70:40=100:65=140 --format=ibm.720 "D:\PC\Utilitaires.img"
```

`--erase-empty` est absent : l'application ne connaît pas le nombre de faces d'un `.img`, et cette option effacerait toute la face 1 d'une image simple face. La valeur de `--precomp` est celle du profil standard, d'origine ou calibré.

## Exemple : restaurer une disquette Amiga haute densité

Dans l'onglet « Restauration », vous choisissez A dans « Lecteur : » et `amiga.amigados_hd` dans « Format : » du cadre « 1. Disquette d'origine », A dans « Lecteur : » du cadre « 2. Disquette de destination », puis vous saisissez « Disque HD » dans « Nom : ». Vous cliquez sur « RESTAURER LA DISQUETTE ». En fin de restauration, la liste des étapes affiche :

```
✓  Lire la disquette d'origine  -  Disque HD - original.adf
✓  Vérifier la lecture  -  3520/3520 secteurs lus
✓  Changer de disquette
✓  Vérifier la disquette de destination  -  ce n'est pas l'original
–  Calibrer le lecteur si nécessaire  -  non applicable : format haute densité amiga.amigados_hd
✓  Écrire la tête 0 puis la tête 1
–  Contrôler toutes les pistes  -  non applicable à ce format
✓  Comparer la copie à l'original  -  identique, 3520 secteurs
```

- **3520/3520 secteurs** : 80 cylindres × 2 têtes × 22 secteurs. gw les a tous lus sur l'original.
- **Les deux –** : la calibration et le contrôle des pistes ne s'appliquent pas à la haute densité. L'écriture s'est faite avec le profil de précompensation courant, et gw a vérifié chaque piste juste après l'avoir écrite.
- **« identique, 3520 secteurs »** : la copie, relue sans nouvel essai, est identique à l'original secteur par secteur.

Le verdict affiche « RESTAURATION RÉUSSIE », suivi de : « La copie a été écrite tête par tête et elle est identique à l'original, secteur par secteur. Le contrôle des pistes ne s'applique pas à ce format (haute densité). » Dans le rapport, les deux étapes non applicables sont marquées `[-]`.

## En cas de problème

- **« Calibration non prise en charge pour une image haute densité (...) »** : ce comportement est normal. « Écriture rapide » et « Écriture lente » écrivent une image haute densité sans calibration.
- **« Calibration impossible sur un flux (.scp) »** : pour calibrer, choisissez une image à bits ou à secteurs de la même famille, par exemple un ADF pour une disquette Amiga. Un flux écrit tel quel ne reçoit d'ailleurs aucune précompensation.
- **Fenêtre « Format requis »** : choisissez le format dans « Format : » de l'onglet « Écriture », puis cliquez de nouveau sur le bouton.
- **Fenêtre « Protection contre la copie »** avant l'écriture d'une image `.scp` : l'image contient des pistes à bits faibles, que gw ne peut écrire que figées. Répondez « Oui » pour écrire sur une disquette vierge ou sans valeur, en sachant que la protection risque de ne pas fonctionner ; n'écrivez jamais cette image sur une disquette d'origine. Voir « Protections à bits faibles » ci-dessous.
- **« Plus de la moitié des pistes sont faibles »** avec une image que l'application n'a pas reconnue comme hors MFM, par exemple un lecteur 8 pouces sans « TG43 », un HFE converti d'une image C64 ou un flux GCR : décochez « Contrôler toutes les pistes » pour cette image.
- **La restauration refuse de démarrer avec « Secteurs durs » ou « TG43 »** : décochez ces cases dans les « Options avancées » de l'onglet « Écriture ».

Les autres messages sont décrits dans [Dépannage](Dépannage).

## Détails techniques

Les règles ci-dessous sont celles du code de l'application. Le texte entre parenthèses dans le journal reprend la raison exacte.

### Détection de la haute densité

Elle sert à la calibration, aux deux boutons de la « Bibliothèque », au contrôle des pistes et à la restauration. Les familles calibrées, standard 2 µs et long track 1,89 µs, sont double densité : une calibration haute densité écraserait la courbe standard, appliquée ensuite aux disquettes double densité. Une image est haute densité dès que l'une de ces règles s'applique, dans cet ordre :

1. **Format.** Avec `(auto)`, l'application prend le format implicite de gw pour l'extension : `pc98.2hd` pour HDM, XDF, FDI, DIM et DCP, `commodore.cmd.fd2000.hd` pour D2M, `commodore.cmd.fd4000.ed` pour D4M. Un format est haute densité si son nom finit par `_hd`, `dshd_` suivi d'un nombre, `.1200`, `.1440`, `.1600`, `.1680`, `.dmf`, `.2880`, `.2hd`, `.2hs`, `.hd` ou `.ed`. Il l'est aussi s'il commence par `luxor.1000.` ou `hp.mmfm.`, ou s'il vaut `raw.500` ou `raw.1000`. Raison affichée : `format haute densité <format>`.
2. **ADF** dont la taille est un multiple de 22 528 octets (2 têtes × 22 secteurs × 512) et dépasse 84 cylindres double densité, soit 946 176 octets : `ADF haute densité`. Un ADF HD standard fait 1 802 240 octets.
3. **Image secteur brute** IMG, IMA, ST, DSK ou MSA de 1 200 000 octets ou plus : `image secteur de <taille> octets`. Une image PC de 1,44 Mo (1 474 560 octets) est donc haute densité, une de 720 Ko (737 280 octets) ne l'est pas.
4. **IMD** dont la première piste est enregistrée à 500 kbit/s, mode 0 ou 3 de l'en-tête de piste : `image IMD à 500 kbit/s`.
5. **IPF ou HFE** dont la cellule est inférieure à 1 500 ns : `image haute densité, cellule <n> ns`.
6. **Flux SCP**, pour le contrôle des pistes et la restauration seulement : la première piste d'au moins 1 000 intervalles, premier tour, compte plus de 20 % d'intervalles entre 0,5 et 2,6 µs : `flux SCP haute densité`.

Le profil Auto ne connaît que les deux familles double densité. Une image haute densité reçoit donc le profil de la famille déduite : standard pour un ADF ou une image secteur, long track pour un IPF ou un HFE, dont la cellule est alors sous le seuil de 1 950 ns. Choisissez « Manuel » dans « Profil précomp. : » pour transmettre une autre valeur.

### Détection du GCR

- Format dont le nom commence par `commodore.1541`, `commodore.1571`, `mac.` ou `apple2.` : `format GCR <format>`.
- Image d'extension `.d64`, `.d71`, `.g64`, `.nib`, `.woz`, `.do` ou `.po` : `image GCR <extension>`.

Ces règles désactivent le contrôle des pistes. Un format GCR rend aussi la densité « non établie » pour les deux boutons de la « Bibliothèque », qui écrivent alors sans calibration. Le bouton « Calibrer » ne les applique pas : il accepte une image GCR et génère un motif MFM à 2 µs par cellule, enregistré pour la famille standard. Rien ne détecte le GCR dans un flux SCP.

### Secteurs durs et TG43

Les cases « Secteurs durs (--hard-sectors) » et « TG43 lecteur 8 pouces (--gen-tg43) » des « Options avancées » de l'onglet « Écriture » décrivent un matériel que l'analyse de flux ne sait pas mesurer. Lorsqu'elles sont cochées, elles ont les effets suivants :

- « Calibrer » refuse : « Calibration non prise en charge avec secteurs durs ou lecteur 8 pouces (TG43) : l'analyse de flux est calibrée pour le MFM double densité. »
- Les deux boutons écrivent sans calibration : « Secteurs durs ou lecteur 8 pouces (TG43) : pas de calibration automatique, écriture avec le profil courant. »
- Le contrôle est désactivé, raison `secteurs durs` ou `lecteur 8 pouces (TG43)`.
- La restauration refuse de démarrer.

Un lecteur 8 pouces utilisé sans la case « TG43 » n'est pas détecté : le contrôle reste actif.

### Plage de cellule mesurable

L'analyse de flux estime la cellule à partir des intervalles de 2 cellules compris entre 3 et 5 µs, soit une cellule de 1,5 à 2,5 µs ; l'application retient une marge de 1 700 à 2 300 ns. Pour un IPF, la cellule vaut 200 ms divisés par la médiane des bits par piste des enregistrements `IMGE`. Pour un HFE, elle se calcule à partir de la médiane des longueurs de sa table des pistes, ou de 400 × débit pour un HFE v3 ou une table inexploitable.

- Cellule sous 1 500 ns : image haute densité, voir plus haut.
- Cellule hors de 1 700 à 2 300 ns : « Calibrer » refuse (« cellule de l'image de `<n>` ns, hors de la plage mesurable »), les deux boutons écrivent sans calibration. Le contrôle des pistes n'utilise pas cette règle.
- Cellule sous 1 950 ns : famille long track. Le seuil est la clé `precompThresholdNs` de la configuration, voir [Configuration et fichiers](Configuration-et-fichiers).

### Protections à bits faibles

Certaines protections contre la copie reposent sur des **bits faibles** : une zone d'une piste se relit différemment à chaque tour de disque. Ce que gw en écrit dépend de la source, et la détection de l'application a ses limites :

- **IPF, HFE v3 et EDSK : zone reproduite.** Ces images décrivent leurs zones faibles : l'IPF dans ses données, lues par la bibliothèque CAPS, le HFE v3 par un code dédié (opcode `Rand`), l'EDSK par un secteur stocké en plusieurs copies. gw écrit chaque zone faible comme une zone sans flux, une transition toutes les 32 cellules, que le lecteur relit différemment à chaque tour : la protection est reproduite volontairement.
- **Flux SCP ou KryoFlux : zone figée.** gw n'écrit que le premier tour d'un flux. Une image SCP de plusieurs tours conserve la zone instable de l'original, mais l'écriture la fige : sur la disquette écrite, la zone ne change plus d'un tour à l'autre, et la protection risque de ne pas fonctionner. Ni l'écriture d'un flux ni la restauration, qui recopie le flux de l'original en copie de flux, ne peuvent contourner cette limite.
- **La détection est limitée.** L'application ne repère ces pistes, dites **non reproductibles**, que dans un flux lu ou enregistré sur plusieurs tours, et seulement sur les pistes double densité, dont la cellule estimée mesure de 1 700 à 2 300 ns. Pour l'écriture d'une image, seuls les fichiers `.scp` sont analysés : un flux RAW, A2R ou CTR, une image IPF, HFE ou ADF n'est pas examiné, et un SCP d'un seul tour ne permet aucune détection.

**Principe de la détection.** Les tours d'une piste sont comparés entre eux par blocs de 32 intervalles. Un bloc est instable s'il manque dans au moins deux autres tours. Une piste qui compte au moins 3 blocs instables consécutifs, avec au plus un quart de blocs instables, est non reproductible : bits faibles d'une protection probable, ou défaut localisé du support. Le détail est dans [Restaurer une disquette](Restaurer-une-disquette), section « Lecture en copie de flux ».

**Onglet « Qualité & alignement ».** L'état d'une telle piste est suivi de « (zone instable) », et la piste est au moins À SURVEILLER : sur une disquette inconnue, la mesure ne peut pas distinguer une protection d'un défaut du support. L'onglet affiche en orange « Zone instable d'un tour à l'autre (protection contre la copie ou défaut du support) : ... ». Si au moins trois cylindres consécutifs d'une même face sont touchés, la ligne se termine par « ; cylindres voisins c58-c61 tête 1 : défaut du support probable », et le journal ajoute « Mesure : pistes instables sur des cylindres voisins d'une même face (...) : défaut du support probable (rayure, usure) plutôt qu'une protection. ». C'est une heuristique : une protection à bits faibles tient en général sur une piste isolée, une rayure ou une usure touche des pistes voisines.

**Écriture d'une image SCP** avec le bouton « ÉCRIRE LA DISQUETTE » de l'onglet « Écriture », ou avec « Écriture rapide » ou « Écriture lente » de la Bibliothèque :

1. L'image est analysée avant l'écriture ; la barre d'état affiche « Analyse de l'image flux... ». L'analyse dure quelques secondes pour un flux complet, et son résultat est réutilisé tant que le fichier, sa taille et sa date ne changent pas.
2. Si des pistes changent d'un tour à l'autre, le journal les liste (« Image flux : N piste(s) changent d'un tour à l'autre (...) : bits faibles d'une protection contre la copie probable. gw n'en écrit que le premier tour : la protection risque de ne pas fonctionner sur la disquette écrite. Ces pistes ne sont pas réécrites par le contrôle. »), puis la fenêtre « Protection contre la copie » demande confirmation, avec « Non » par défaut : « L'image ... contient N piste(s) dont le contenu change d'un tour à l'autre (...) : bits faibles d'une protection contre la copie probable. gw n'écrit que le premier tour de chaque piste : ces bits seront figés et la protection risque de ne pas fonctionner sur la disquette écrite. N'écrivez jamais cette image sur une disquette d'origine. Écrire quand même ? ». « Non » n'écrit rien : « Écriture annulée : image protégée non écrite. ».
3. Les pistes déjà critiques ou illisibles dans l'image, jugées aux seuils Standard, sont signalées sans question : « Image flux : N piste(s) déjà critique(s) ou illisible(s) dans l'image (...) : piste non formatée, protection ou défaut de l'original. gw en écrit le premier tour tel quel : ces pistes ne sont ni réécrites ni comptées par le contrôle. ».
4. Si « Contrôler toutes les pistes » est coché, ces deux sortes de pistes sont relues, mais celles qui sont faibles, ou instables, sur la disquette écrite ne sont ni réécrites ni comptées parmi les pistes saines. Le bilan les met à part : « CONTRÔLE APRÈS ÉCRITURE : n/m pistes saines, N piste(s) non reproductible(s) ou déjà critique(s) non comptée(s) : ... ».

**Zone instable relue sur la copie.** Le contrôle après écriture applique la même règle de détection à la disquette écrite, lue sur 3 tours. Une piste qui y change d'un tour à l'autre est jugée selon ce que la source peut contenir :

| Source de la piste | Ce que signifie la zone instable | Traitement par le contrôle |
|---|---|---|
| Image sans zone faible : image secteur (ADF, IMG, ST...), HFE v1 ou v2 ; piste stable d'une image SCP analysée ; en restauration, piste stable de l'original en copie de flux, ou toute piste en mode secteur | défaut de la copie : support fatigué ou défaut localisé, pas une protection | au moins À SURVEILLER, réécrite comme une piste faible. Journal : « Contrôle : zone instable d'un tour à l'autre sur la copie, piste(s) ... : la source n'en contient pas, défaut probable du support. Ces pistes sont traitées comme faibles. ». Restée instable après les passes de réécriture : « ... encore faible(s) après N passe(s) de réécriture : ...  ->  support fatigué, réécrire sur une autre disquette » |
| Source qui peut porter des zones faibles : IPF, HFE v3, EDSK ; flux RAW, KF, A2R ou CTR, non analysés ; image SCP non analysable (un seul tour par piste, analyse en échec) ; piste qu'une image SCP, ou l'original d'une copie de flux, porte avec une courte zone instable ou dont la stabilité n'a pas pu être mesurée | protection reproduite ou défaut de la copie : l'application ne peut pas le vérifier | « NON JUGÉE (zone instable) » dans le tableau ; ni réécrite ni comptée parmi les pistes saines. Journal : « Contrôle : zone instable sur N piste(s) non jugée(s) (...) : la source peut en contenir (protection) sans que l'application puisse le vérifier. Ni réécrites ni comptées comme saines. ». Bilan, quand les autres pistes sont saines : « ..., N piste(s) à zone instable non jugée(s) : ... » |
| Piste non reproductible ou déjà critique dans l'image SCP, ou dans l'original d'une copie de flux | zone déjà présente dans la source, ou piste déjà critique | ni réécrite ni comptée, même si son état est SAIN ; bilan « ..., N piste(s) non reproductible(s) ou déjà critique(s) non comptée(s) : ... » |

Le type d'un HFE ou d'un DSK se lit dans l'en-tête du fichier : `HXCHFEV3` pour un HFE v3, `EXTENDED CPC DSK` pour un EDSK, en `.dsk` comme en `.edsk`. Un HFE ou un DSK dont l'en-tête ne peut pas être lu est traité, par prudence, comme une source qui peut porter des zones faibles. Seule la zone instable échappe au jugement : une piste qui dépasse par ailleurs les seuils d'erreurs, de trous, de stabilité ou de jitter est À SURVEILLER ou CRITIQUE et réécrite comme d'habitude, sauf si elle est non reproductible ou déjà critique dans la source.

Le bandeau orange de l'onglet « Qualité & alignement » est recalculé à chaque contrôle, d'après la dernière mesure de chaque piste. Il réunit jusqu'à quatre parties, séparées par « | » : « Zone instable sur la copie, défaut probable du support (la source n'en contient pas) : ... », « Zone instable de la source (protection probable, non reproductible) : ... », « Zone instable sur une piste déjà critique dans la source : ... » et « Zone instable non jugée (la source peut contenir une protection) : ... ».

**Restauration.** En copie exacte du flux, l'original, lu sur 5 tours, est analysé de la même façon. Les pistes non reproductibles sont signalées à l'étape 2, dans le journal et dans l'encadré du changement de disquette (« PROTECTION PROBABLE : ... ») ; le contrôle de la copie ne les compte pas, et juge les autres zones instables selon le tableau ci-dessus ; le rapport les liste sur la ligne `Instables` ; un verdict favorable devient « RESTAURATION RÉUSSIE (avec réserve : protection non reproductible) ». « Écraser quand même », qui sert à rafraîchir l'original, ne réécrit jamais un cylindre portant une piste non reproductible ou déjà critique : ces cylindres sont préservés tels quels (ligne `Préservés` du rapport), et l'écrasement est refusé si tous les cylindres devraient l'être. En mode secteur, aucune analyse du flux n'a lieu : une protection à bits faibles n'est ni détectée ni recopiée, et la confirmation de « Écraser quand même » prévient qu'une protection hors secteurs serait détruite ; des secteurs illisibles regroupés sur une ou deux pistes déclenchent un message de protection probable, qui conseille la copie exacte du flux. Le détail est dans [Restaurer une disquette](Restaurer-une-disquette), section « Disquettes protégées : pistes non reproductibles ».

### Image secteur sans géométrie

Les fichiers `.img`, `.ima` et `.st`, et un `.dsk` qui ne commence ni par `MV - CPC` ni par `EXTENDED CPC DSK`, n'ont pas de géométrie : gw exige `--format`, sinon il répond `Sector image requires a disk format to be specified`. Les deux boutons de la « Bibliothèque » refusent l'écriture, avant toute calibration, tant qu'aucun format n'est choisi. Le format n'est conservé que pour la même source : le même fichier, ou la même entrée de la même archive ZIP. Deux archives qui contiennent un fichier du même nom ne partagent pas le format.

### Ce que chaque fonction vérifie, dans l'ordre

**Bouton « Calibrer »**

1. Module d'analyse de flux compilé, sinon « Calibration : module d'analyse SCP indisponible (Add-Type). »
2. `gw.exe` présent.
3. Image choisie, sinon « Choisissez d'abord l'image à écrire : elle fixe la famille (cellule) et le nombre de cylindres de la calibration. »
4. Pas un flux `.scp`, `.raw`, `.kf`, `.a2r` ou `.ctr`, sinon « Calibration impossible sur un flux (...) ».
5. Pas haute densité, sinon « Calibration non prise en charge pour une image haute densité (...) : les profils calibrés sont ceux des familles double densité (standard 2 µs, long track 1,89 µs). »
6. Ni « Secteurs durs » ni « TG43 ».
7. Pour un IPF ou un HFE, cellule de 1 700 à 2 300 ns.

Tout le reste est accepté. Le motif de test prend la densité de l'image pour un ADF, un IPF ou un HFE, et 2 µs par cellule pour toute autre image. Le nombre de cylindres est lu dans un ADF, un IPF ou un HFE, sinon il vaut 80, et il est borné de 2 à 84.

**« Écriture rapide » et « Écriture lente »**

Le bouton règle d'abord l'onglet « Écriture » : format `amiga.amigados` ou `amiga.amigados_hd` pour un ADF selon sa taille, format conservé pour une image secteur sans géométrie de la même source, `(auto)` pour toute autre image. Il vérifie ensuite, dans cet ordre :

1. Image secteur sans géométrie et sans format : fenêtre « Format requis », rien n'est écrit.
2. Flux `.scp`, `.raw`, `.kf`, `.a2r`, `.ctr` : écriture directe, sans ligne de journal particulière.
3. Haute densité : « Image haute densité (...) : pas de calibration automatique, écriture avec le profil courant. »
4. « Secteurs durs » ou « TG43 » cochés : écriture sans calibration.
5. Densité établie seulement pour un ADF, un IPF, un HFE, ou une image avec un format choisi qui n'est pas GCR. Sinon : « Densité de l'image non établie (`<extension>`, format déduit par gw) : pas de calibration automatique, écriture avec le profil courant. » C'est le cas des IMD, TD0, D88, D64, MSA, DSK CPC, dont le bouton remet le format à `(auto)`.
6. IPF ou HFE à cellule hors de 1 700 à 2 300 ns : « Cellule de l'image hors de la plage mesurable (...) : pas de calibration automatique, écriture avec le profil courant. »
7. Module d'analyse indisponible : « Module d'analyse SCP indisponible : pas de calibration automatique, écriture avec le profil courant. »
8. Calibration de la famille, commune pour « Écriture rapide », par tête pour « Écriture lente ». Si elle manque, a été mesurée sur le contenu d'une image avant le motif de test, ou, par tête, est antérieure à une calibration commune, le lecteur est d'abord calibré. Une calibration faite par une version précédente de l'application compte comme manquante : elle est abandonnée au premier lancement de la nouvelle version. La fenêtre d'avertissement « Calibration precomp » s'ouvre avant : « Lancer la calibration » ou validation automatique au bout de 120 s sans réponse (« Calibration : avertissement validé automatiquement après 120 s sans réponse. »), « Annuler » pour ne rien écrire (« Écriture annulée : la calibration n'a pas été lancée. »). À la fin de la calibration :
   - si le résultat est douteux, par exemple une courbe non convergée sur certains cylindres, la fenêtre de décision « Calibration precomp » affiche la courbe, sans compte à rebours : « Écrire l'image » écrit l'image avec cette courbe (« Calibration : résultat accepté malgré les réserves. ») ; « Arrêter » ne l'écrit pas (« Écriture annulée : résultat de calibration refusé. ») et rétablit la calibration précédente ;
   - si la case « J'ai inséré une disquette sacrifiée : me redemander la disquette à écrire après la calibration » était cochée, une fenêtre « Calibration precomp » demande de remettre la disquette à écrire, avec le même compte à rebours de 120 s : « Écrire l'image », ou validation automatique (« Calibration : remise de la disquette validée automatiquement après 120 s sans réponse. »), écrit l'image sur la disquette insérée ; « Annuler » ne l'écrit pas (« Écriture annulée : la disquette à écrire n'a pas été remise après la calibration. »).

   La calibration est enregistrée, sauf après « Arrêter » dans la fenêtre de décision. Sans « Test rapide », une calibration existante non convergée n'est pas refaite : elle est utilisée sans nouvelle confirmation, après le message « Calibration … de la famille … non convergée (…) : écriture avec cette courbe. Pour la refaire, bouton « Calibrer » de l'onglet Écriture, de préférence en test fin. ». Avec « Test rapide : niveau par disquette » choisi dans l'onglet « Écriture », l'étape 8 ne refait pas une calibration existante : elle mesure son niveau sur la disquette à écrire (une référence non convergée est signalée par « Référence non convergée : ses cylindres hors tolérance sont exclus de la mesure ; une calibration complète en test fin est conseillée. »), et l'image hors du domaine de la référence (plus de 4 cylindres d'écart, densité différente de plus de 5 %) est écrite avec la courbe du lecteur, sans mesure du niveau.

Le bouton « ÉCRIRE LA DISQUETTE » de l'onglet « Écriture » ne fait aucune de ces vérifications et ne calibre jamais : il écrit avec les réglages de l'onglet. Seul le contrôle des pistes, s'il est coché, suit les règles ci-dessous.

**Contrôle de toutes les pistes**

Il est désactivé, avec la ligne « Contrôle de toutes les pistes non applicable (`<raison>`) : l'analyse de flux est calibrée pour le MFM double densité. Écriture sans contrôle. », pour les raisons suivantes, dans cet ordre : secteurs durs, TG43, haute densité (règles 1 à 5), format GCR, extension GCR, flux SCP haute densité. Sans module d'analyse, il est ignoré : « Contrôle après écriture : module d'analyse SCP indisponible, contrôle ignoré. »

Au premier contrôle, s'il porte sur au moins 20 pistes et que plus de la moitié sont faibles, aucune réécriture n'est lancée : « Plus de la moitié des pistes sont faibles (...) : format non MFM, disquette inadaptée ou lecteur en défaut. Aucune réécriture automatique. » Ce garde-fou couvre les cas non détectés : lecteur 8 pouces sans TG43, IPF ou HFE non MFM dont la cellule dépasse 1 500 ns, flux GCR. Il est calculé aux seuils de jitter Standard, quel que soit le réglage de la carte « Régler le jitter » de l'Accueil.

Pour une image `.scp`, les pistes non reproductibles ou déjà critiques dans l'image ne sont ni réécrites ni comptées comme faibles. Une zone instable relue sur la disquette écrite est jugée selon la source : défaut de la copie, réécrit, si la source n'en contient pas ; non jugée si elle peut en contenir (IPF, HFE v3, EDSK, flux non analysé). Voir « Protections à bits faibles » plus haut.

**Restauration**

Refus au départ : opération déjà en cours, `gw.exe` introuvable, module d'analyse non compilé (« Restauration impossible : le module d'analyse de flux n'a pas pu être compilé, le contrôle strict des pistes n'est donc pas disponible. »), « Secteurs durs » ou « TG43 » cochés. Les options « Flippy (--reverse) », « Densel : » et « Fake index : » de l'onglet « Écriture » s'appliquent aux lectures et aux écritures, ainsi que les éléments `step`, `hswap`, `h0.off` et `h1.off` du champ « Pistes : ».

| Étape | Format double densité | Format haute densité | Copie exacte du flux |
|---|---|---|---|
| 1. Lire la disquette d'origine | `gw read --format=<format> --revs=5 --retries=10 --seek-retries=2` | idem | `gw read --revs=5`, fichier `.scp` |
| 2. Vérifier la lecture | tous les secteurs, sinon arrêt avant toute écriture ; secteurs illisibles regroupés sur une ou deux pistes : message de protection probable | idem | qualité de chaque piste aux seuils Standard et recherche des zones instables ; arrêt pour un flux haute densité, ou si aucune piste n'est saine ou si plus de la moitié sont critiques |
| 3. Changer de disquette | pause ; de nouveau après une calibration sur une disquette sacrifiée, avec reprise automatique au bout de 120 s | pause | pause ; avec un seul lecteur et sans empreinte de l'original, confirmation que l'original est retiré |
| 4. Vérifier la disquette de destination | sonde du cylindre 0 ; refaite après une calibration sur une disquette sacrifiée | sonde du cylindre 0 | sonde de la piste de l'empreinte ; sans empreinte, – « non vérifiable : aucune empreinte exploitable sur l'original » |
| 5. Calibrer le lecteur si nécessaire | calibration existante conservée, jamais refaite ; calibration par tête en test fin seulement si la famille n'en a aucune (voir ci-dessous) | – « non applicable : format haute densité ... » | – « non applicable à une copie de flux » |
| 6. Écrire la tête 0 puis la tête 1 | 20 essais par piste, pré-effacement, vérification gw | idem | idem, mais un SCP sans format ne reçoit ni précompensation ni vérification gw |
| 7. Contrôler toutes les pistes | 5 passes de réécriture au plus | – « non applicable à ce format » | fait ; les pistes déjà critiques ou non reproductibles sur l'original ne sont pas comptées |
| 8. Comparer la copie à l'original | relecture `--retries=0`, comparaison secteur par secteur | idem | – « non applicable à une copie de flux » |

Étape 5 avec un format double densité : une calibration existante de la famille de l'image n'est jamais refaite. La restauration applique les courbes par tête si elles sont à jour, sinon la courbe commune aux deux têtes, et l'étape affiche « calibration existante (par tête), pas de recalibration » ou « calibration existante (commune aux deux têtes), pas de recalibration ». Une calibration mesurée sur un autre lecteur que celui de la destination, non convergée, ou mesurée sur le contenu d'une image avant le motif de test est tout de même utilisée : l'étape passe en orange (!), par exemple « calibration existante (par tête), pas de recalibration ; mesurée sur le lecteur A », et le journal indique comment la refaire avant la restauration. Seule une famille sans aucune calibration est calibrée, par tête et en test fin, après la fenêtre d'avertissement « Calibration precomp » ; les calibrations d'une version précédente de l'application, abandonnées au premier lancement de la nouvelle version, ne comptent pas. L'étape affiche alors « faite (aucune calibration existante) », ou « faite sur une disquette sacrifiée (aucune calibration existante) » si vous avez coché la case de la disquette sacrifiée, et « faite, non convergée sur une tête : voir le journal » en orange si une courbe n'a pas convergé ; dans ce dernier cas, la fenêtre de décision s'ouvre d'abord, et « Arrêter » arrête la restauration (« résultat de calibration refusé »). Si « Test rapide : niveau par disquette » était choisi avant le lancement, le niveau d'une calibration existante, ou de celle qui vient d'être faite sur une disquette sacrifiée, est en plus mesuré sur la disquette de destination, sans recalibrer ; l'étape garde alors les réserves de la calibration et y ajoute le niveau mesuré. Avec la case cochée, les étapes 3 et 4 sont refaites après la calibration : la disquette de destination est redemandée, de nouveau sondée après un clic sur « Continuer », ou d'elle-même au bout de 120 s sans réponse, puis écrite sans recalibrer. La disquette sacrifiée, elle, n'est pas sondée : n'utilisez jamais l'original à sa place. Le détail figure dans [Restaurer une disquette](Restaurer-une-disquette).

Le fichier de l'original est un `.adf` pour `amiga.*`, un `.st` pour `atarist.*`, un `.img` pour `ibm.*`, et un `.scp` en copie exacte du flux. En copie de flux, l'analyse de l'étape 2 et le contrôle de l'étape 7 utilisent les critères du MFM double densité. Une disquette GCR y est jugée comme du MFM : son résultat n'a pas de sens, et la restauration peut s'arrêter à l'étape 2 avec « lecture sans données exploitables ». La recherche des zones instables et l'empreinte de l'original ne portent que sur les pistes dont la cellule estimée mesure de 1 700 à 2 300 ns : une piste hors de cette plage n'est jamais reconnue comme non reproductible, ni retenue pour l'empreinte.

**Comparaison**

Le format est obligatoire : tous ceux de la liste « Format : », sauf `(auto)`. La référence est convertie par `gw convert --format=<format>`, ou simplement copiée si son extension est déjà celle du fichier décodé : `.adf` pour `amiga.*`, `.st` pour `atarist.*`, `.img` pour les autres. La disquette est lue par `gw read --retries=<essais> --format=<format>`, avec le lecteur et le port du bandeau seulement. Les secteurs en écart sont regroupés par piste pour `amiga.amigados` (11 secteurs par piste), `amiga.amigados_hd` (22), `ibm.360` et `ibm.720` (9), `ibm.1440` (18), `atarist.720` (9), `atarist.800` (10) et `atarist.880` (11). Pour les autres formats, la liste donne des numéros de secteur logique, 40 au plus.

**Lecture / Dump**

- Sortie `.scp` ou `.raw` avec un format choisi : « Flux brut (--raw) » reste à votre choix, rien n'est ajouté d'office. Sans cette case, gw enregistre un flux reconstitué à partir des secteurs décodés, sans conserver telles quelles les pistes protégées ou illisibles, et une ligne du journal vous en avertit. Avec la case cochée, le flux réel est conservé et le format sert seulement à contrôler les secteurs et à relire les pistes incomplètes ; gw ajoute alors au flux enregistré les tours relus à chaque essai, mais la plupart des logiciels ne lisent que les premiers tours.
- Sortie `.adf`, `.img`, `.ima`, `.st` ou `.dsk` : `--raw` est ignoré, car gw le refuse pour une image secteur. Sans format, gw prend `amiga.amigados` pour un `.adf` et refuse un `.img`, `.ima` ou `.st`.
- Sortie `.raw` (KryoFlux) : le nom doit avoir la forme `nom00.0.raw`, et gw crée un fichier par piste.
- gw ne sait pas créer d'image IPF, CTR, A2R, D88, DCP, DIM, DMK, FDI, NFD ni TD0 : il répond `Cannot create ... image files`.

Dans l'onglet « Conversion », le format est nécessaire pour passer d'un flux, SCP ou RAW, à une image secteur comme un ADF.

**Onglet « Qualité & alignement »**

Il ne vérifie pas le format, mais il exige le module d'analyse (« Le module d'analyse SCP n'a pas pu être compilé (Add-Type). »). Pour chaque tour, l'analyse estime la cellule à partir des intervalles compris entre 3 et 5 µs, ceux de 2 cellules en double densité ; s'il y en a moins de 50, la piste est ILLISIBLE. Les intervalles sont ensuite classés en 2, 3 ou 4 cellules MFM, ou en marqueur de 5 cellules toléré ; tout le reste compte comme erreur, et un silence de 20 µs ou plus compte comme trou. Ces critères supposent une cellule de 1,5 à 2,5 µs : sur une disquette haute densité, dont les intervalles de 2 cellules durent 2 µs, ou sur une disquette GCR, le résultat n'a pas de sens.

### Formats de la liste « Format : »

| Format | Disquette | Pour l'application |
|---|---|---|
| `amiga.amigados` | Amiga, 80 cylindres × 2 têtes × 11 secteurs | MFM double densité |
| `amiga.amigados_hd` | Amiga, 22 secteurs par piste | haute densité |
| `atarist.720`, `atarist.800`, `atarist.880` | Atari ST, 9, 10 ou 11 secteurs par piste | MFM double densité |
| `ibm.360` | PC 5,25", 40 cylindres × 2 têtes × 9 secteurs | MFM double densité |
| `ibm.720` | PC 3,5", 80 cylindres × 2 têtes × 9 secteurs, 250 kbit/s | MFM double densité |
| `ibm.1440` | PC 3,5", 80 cylindres × 2 têtes × 18 secteurs, 500 kbit/s | haute densité |
| `ibm.scan` | PC : gw cherche lui-même les secteurs IBM de chaque piste | traité comme double densité, rien ne le signale haute densité |
| `commodore.1541` | Commodore 64, 40 cylindres, une face, cellule de 3,25 à 4 µs | GCR |
| `mac.800` | Macintosh 800 Ko | GCR |
| `raw.250` | piste brute, cellule de 2 µs | double densité |
| `raw.500` | piste brute, cellule de 1 µs | haute densité |
