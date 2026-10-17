# Formats et limites

Greaseweazle Studio écrit presque toutes les images que gw connaît. Ses mesures, en revanche, sont conçues pour un seul type de disquette : le [MFM](Glossaire#mfm) double densité des disquettes Amiga, Atari ST et PC 720 Ko. La calibration, le contrôle de toutes les pistes, l'onglet « Qualité & alignement » et une partie de la restauration ne valent que pour lui.

Pour une autre disquette (haute densité, GCR, secteurs durs, lecteur 8 pouces), l'application écrit quand même. Elle saute ou refuse alors ces mesures, et le journal ou un message en donne la raison. Une protection à [bits faibles](Glossaire#bits-faibles-et-zone-instable) n'est reproduite que depuis un IPF, un HFE v3 ou un EDSK : depuis un flux, gw la fige.

## Savoir ce qui s'applique

1. Dans l'onglet « Bibliothèque », cliquez sur l'image. Le cadre de droite affiche son type et sa taille, par exemple « Image disquette (.adf) » et « Taille : 880 Ko ».
2. Cherchez sa ligne dans le tableau [Écrire une image](#écrire-une-image), ou dans [Copier ou mesurer une disquette](#copier-ou-mesurer-une-disquette) pour une restauration ou une mesure.
3. Lancez l'opération. Une fonction qui ne s'applique pas est annoncée au journal, avec la raison entre parenthèses : « Image haute densité (…) », « Densité de l'image non établie (…) » ou « Contrôle de toutes les pistes non applicable (…) ».

### Écrire une image

| Image | « Calibrer » | « Écriture rapide » et « Écriture lente » | « Contrôler toutes les pistes » |
|---|---|---|---|
| ADF double densité (880 Ko) | accepté | calibrent si besoin, puis écrivent | fait |
| IPF ou HFE en MFM double densité, long track compris | accepté | calibrent si besoin, puis écrivent | fait |
| IMG, IMA, ST, DSK sans signature Amstrad CPC | accepté | format choisi : calibrent si besoin, puis écrivent ; sans format : refusent (« Format requis ») | fait |
| Autres images double densité : IMD, TD0, D88, MSA, DSK CPC… | accepté | écrivent sans calibration | fait |
| Flux : SCP, RAW, A2R, CTR | refusé | écrivent sans calibration | fait, sauf SCP haute densité |
| Image haute densité | refusé | écrivent sans calibration, avec le profil d'origine en profil Auto | désactivé |
| Image ou format GCR : D64, D71, DO, PO, `commodore.1541`, `mac.800`… | accepté, mais inutile (motif MFM à 2 µs) | écrivent sans calibration | désactivé |
| IPF ou HFE à cellule hors de 1 700 à 2 300 ns, sans être haute densité | refusé | écrivent sans calibration | fait (non détecté) |
| Toute image avec « Secteurs durs » ou « TG43 » cochés | refusé | écrivent sans calibration | désactivé |

Si le module d'analyse de flux n'a pas pu être compilé au démarrage (voir [Installation](Installation)), « Calibrer » est refusé, les deux boutons écrivent sans calibration et le contrôle des pistes est ignoré.

Avant d'écrire une image `.scp`, l'application y cherche des pistes à bits faibles. Si elle en trouve, elle demande confirmation (voir [Protections à bits faibles](#protections-à-bits-faibles)).

### Copier ou mesurer une disquette

| Disquette | « Format : » de l'onglet « Restauration » | Restauration | « Qualité & alignement » |
|---|---|---|---|
| Amiga double densité | `amiga.amigados` | les huit étapes | mesure valable |
| Atari ST | `atarist.720`, `atarist.800` ou `atarist.880` | les huit étapes | mesure valable |
| PC double densité | `ibm.360` ou `ibm.720` | les huit étapes | mesure valable |
| Amiga ou PC haute densité | `amiga.amigados_hd` ou `ibm.1440` | calibration et contrôle des pistes non applicables, comparaison faite | résultat sans valeur |
| Protégée, ou format MFM double densité absent de la liste | « Copie exacte du flux (disquette protégée ou format inconnu) » | sonde par empreinte si une piste de l'original s'y prête, contrôle des pistes ; ni calibration ni comparaison ; pistes à bits faibles signalées, non reproductibles | mesure valable ; pistes de protection possibles en CRITIQUE ou « (zone instable) » |
| Protégée et haute densité | aucun choix ne convient | la copie de flux s'arrête à l'étape 2 | résultat sans valeur |
| GCR : Commodore 64, Apple II, Mac | aucun choix ne convient | la copie de flux juge le GCR comme du MFM : résultat sans valeur | résultat sans valeur |
| Secteurs durs, lecteur 8 pouces | aucun choix ne convient | refusée si « Secteurs durs » ou « TG43 » est coché | non prévu |

L'onglet « Comparaison » (« Mode expert ») accepte tous les formats de sa liste. Il ne compare que les pistes que ce format sait décoder : les pistes de protection d'un IPF n'y figurent pas. La comparaison porte sur les secteurs décodés, car deux lectures d'un même flux ne sont jamais identiques bit à bit.

## Exemples

### Un ADF haute densité en « Écriture lente »

Vous sélectionnez `D:\Amiga\Disque HD.adf` (« Taille : 1,7 Mo ») dans la « Bibliothèque », puis cliquez sur « Écriture lente ». Extrait du journal :

```
Écriture lente : image entière, profil Auto, pré-effacement, effacement des pistes vides, vérification gw, 10 essais, tête 0 puis tête 1, contrôle de toutes les pistes, 3 passes de réécriture.
Profil precomp : Auto : image haute densité (format haute densité amiga.amigados_hd) -> profil d'origine Standard 2 us (0=70:40=100:65=140) : un profil calibré (double densité) ne s'applique pas à une image haute densité
Image haute densité (format haute densité amiga.amigados_hd) : pas de calibration automatique, écriture avec le profil courant.
Écriture lente : 2 commande(s) gw write, tête 0 puis tête 1 ; precomp tête 0 : 0=70:40=100:65=140 ; tête 1 : 0=70:40=100:65=140
Contrôle de toutes les pistes non applicable (format haute densité amiga.amigados_hd) : l'analyse de flux est calibrée pour le MFM double densité. Écriture sans contrôle.
>>> gw write --drive=A --pre-erase --erase-empty --retries=10 --format=amiga.amigados_hd --precomp 0=70:40=100:65=140 --tracks=h=0 "D:\Amiga\Disque HD.adf"
...
All tracks verified
```

- Le fichier fait 1 802 240 octets : l'application choisit `amiga.amigados_hd`, reconnu comme haute densité. Aucune calibration n'a lieu.
- Les deux têtes reçoivent le profil d'origine de la famille standard, même si le lecteur est calibré. Le « profil courant » de la ligne `Image haute densité (…)` est donc ce profil d'origine (voir [Détection de la haute densité](#détection-de-la-haute-densité)).
- Le contrôle de toutes les pistes est sauté. `All tracks verified` signale la [vérification gw](Glossaire#vérification-gw), seul contrôle d'une image haute densité.

### Une image PC `.img` sans format

Vous cliquez sur « Écriture rapide » pour `D:\PC\Utilitaires.img` (« Taille : 720 Ko »). Le journal affiche « Nombre de faces de l'image inconnu : effacement des pistes vides désactivé (seules les pistes présentes dans l'image sont écrites). », puis la fenêtre « Format requis » s'ouvre :

```
Image secteur sans géométrie (.img) : gw exige le format.
Choisir le format dans l'onglet Écriture, puis relancer l'écriture.
```

Un `.img` contient les secteurs bout à bout, sans dire combien il y en a par piste. L'application a déjà ouvert l'onglet « Écriture » avec votre image. Choisissez `ibm.720` dans « Format : », revenez à la « Bibliothèque » et cliquez de nouveau sur « Écriture rapide » : le format est conservé pour ce fichier.

Si le lecteur n'a pas encore de calibration commune pour cette famille, le journal annonce « Aucune calibration commune pour la famille Standard 2 us : calibration automatique, puis écriture. ». L'avertissement « Calibration precomp » vous propose alors de calibrer sur une [disquette sacrifiée](Glossaire#disquette-sacrifiée). Sans réponse, la calibration démarre au bout de 120 s sur la disquette insérée. De même, la fenêtre de fin de calibration écrit l'image sur la disquette insérée au bout de 120 s. La marche à suivre est dans [Précompensation et calibration](Précompensation-et-calibration).

La commande finale ne contient pas `--erase-empty`, qui effacerait la face 1 d'une image simple face. `--precomp` reçoit le profil standard, d'origine ou calibré :

```
>>> gw write --drive=A --pre-erase --retries=10 --precomp 0=70:40=100:65=140 --format=ibm.720 "D:\PC\Utilitaires.img"
```

### Restaurer une disquette Amiga haute densité

Dans l'onglet « Restauration », vous choisissez `amiga.amigados_hd` dans « Format : » et le lecteur A pour l'origine et la destination. Vous saisissez « Disque HD » dans « Nom : », puis cliquez sur « RESTAURER LA DISQUETTE ». En fin de restauration :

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

- 3520 secteurs : 80 cylindres × 2 têtes × 22 secteurs, tous lus sur l'original.
- Les deux étapes marquées « – » ne s'appliquent pas à la haute densité, et le rapport les marque `[-]`. La copie est écrite avec le profil d'origine de la famille standard, jamais avec une courbe calibrée, et gw vérifie chaque piste juste après l'avoir écrite.
- « identique, 3520 secteurs » : la copie, relue sans nouvel essai, est identique à l'original secteur par secteur.

Le verdict « RESTAURATION RÉUSSIE » précise que le contrôle des pistes ne s'applique pas à ce format.

## En cas de problème

| Situation | Que faire |
|---|---|
| « Calibration non prise en charge pour une image haute densité (…) » | Rien : « Écriture rapide » et « Écriture lente » écrivent une image haute densité sans calibration. |
| « Auto : image haute densité (…) -> profil d'origine … » dans le texte gris de l'onglet « Écriture » | Rien : une image haute densité ne reçoit jamais une courbe calibrée. Pour une autre valeur, choisissez « Manuel » dans « Profil précomp. : » et saisissez-la. |
| « Calibration impossible sur un flux (.scp) : … » | Calibrez avec une image à bits ou à secteurs de la même famille, par exemple un ADF pour une disquette Amiga. |
| Fenêtre « Format requis » | Choisissez le format dans « Format : » de l'onglet « Écriture », puis relancez. |
| Fenêtre « Protection contre la copie » avant d'écrire un `.scp` | L'image contient des bits faibles que gw figera : la protection risque de ne pas fonctionner sur la copie. Répondez « Oui » seulement pour une disquette vierge ou sans valeur, jamais pour un original. |
| « Plus de la moitié des pistes sont faibles (…) » sur une image non MFM non détectée (lecteur 8 pouces sans « TG43 », HFE issu d'une image C64, flux GCR) | Décochez « Contrôler toutes les pistes » pour cette image. |
| La restauration refuse de démarrer avec « Secteurs durs » ou « TG43 » | Décochez ces cases dans les « Options avancées » de l'onglet « Écriture ». |

Les autres messages sont décrits dans [Dépannage](Dépannage).

## Détails techniques

Le texte entre parenthèses dans le journal reprend la raison exacte retenue par l'application.

### Détection de la haute densité

Les familles calibrées, standard 2 µs et long track 1,89 µs, sont double densité : une calibration haute densité écraserait la courbe standard. La détection sert donc à la calibration, au profil Auto, aux deux boutons de la « Bibliothèque », au contrôle des pistes et à la restauration. Une image est haute densité dès qu'une de ces règles s'applique, dans cet ordre :

1. **Format.** Avec `(auto)`, l'application prend le format implicite de gw pour l'extension : `pc98.2hd` pour HDM, XDF, FDI, DIM et DCP, `commodore.cmd.fd2000.hd` pour D2M, `commodore.cmd.fd4000.ed` pour D4M. Un format est haute densité si son nom finit par `_hd`, `dshd_` suivi d'un nombre, `.1200`, `.1440`, `.1600`, `.1680`, `.dmf`, `.2880`, `.2hd`, `.2hs`, `.hd` ou `.ed`, s'il commence par `luxor.1000.` ou `hp.mmfm.`, ou s'il vaut `raw.500` ou `raw.1000`. Raison : `format haute densité <format>`.
2. **ADF** dont la taille est un multiple de 22 528 octets (2 têtes × 22 secteurs × 512) et dépasse 946 176 octets (84 cylindres double densité) : `ADF haute densité`. Un ADF HD standard fait 1 802 240 octets.
3. **Image secteur brute** IMG, IMA, ST, DSK ou MSA d'au moins 1 200 000 octets : `image secteur de <taille> octets`. Une image PC de 1,44 Mo (1 474 560 octets) est haute densité, une de 720 Ko (737 280 octets) ne l'est pas.
4. **IMD** dont la première piste est à 500 kbit/s (mode 0 ou 3 de l'en-tête de piste) : `image IMD à 500 kbit/s`.
5. **IPF ou HFE** à cellule inférieure à 1 500 ns : `image haute densité, cellule <n> ns`.
6. **Flux SCP**, pour le contrôle des pistes et la restauration seulement : la première piste d'au moins 1 000 intervalles compte, au premier tour, plus de 20 % d'intervalles entre 0,5 et 2,6 µs : `flux SCP haute densité`.

**Profil Auto.** Il ne connaît que les deux familles double densité. Une image haute densité (règles 1 à 5) reçoit toujours le profil d'origine de sa famille, jamais un profil calibré. En standard, c'est `0=70:40=100:65=140`. En long track, c'est `0=85:20=110:40=120:65=140`, pour un IPF ou un HFE à cellule inférieure à 1 950 ns, donc pour toute cellule haute densité (règle 5). Les courbes calibrées sont mesurées en double densité. Elles peuvent atteindre la borne de précompensation, 400 ns par défaut et jusqu'à 470 ns si vous la relevez, bien trop pour une cellule de 1 µs ([Configuration et fichiers](Configuration-et-fichiers#régler-la-borne-de-précompensation)).

- Le profil d'origine vaut pour les deux têtes, écriture lente et restauration comprises. Le texte gris de l'onglet « Écriture » et le journal l'annoncent : « Auto : image haute densité (…) -> profil d'origine … ».
- Un format haute densité choisi après l'image est pris en compte au lancement de l'écriture : le profil calibré des champs est alors remplacé par le profil d'origine. Revenu en double densité, le format rétablit le profil calibré.
- « Standard 2 us » et « Long track 1,89 us » forcent le profil de la famille, calibré compris, même pour une image haute densité. « Manuel » ne modifie jamais les champs : choisissez-le pour une autre valeur.

### Détection du GCR

- Format dont le nom commence par `commodore.1541`, `commodore.1571`, `mac.` ou `apple2.` : `format GCR <format>`.
- Extension `.d64`, `.d71`, `.g64`, `.nib`, `.woz`, `.do` ou `.po` : `image GCR <extension>`.

Ces règles désactivent le contrôle des pistes. Un format GCR rend aussi la densité « non établie » pour les deux boutons de la « Bibliothèque », qui écrivent sans calibration. « Calibrer » ne les applique pas : il accepte une image GCR et enregistre pour la famille standard une courbe mesurée sur un motif MFM à 2 µs. Rien ne détecte le GCR dans un flux SCP.

### Secteurs durs et TG43

Les cases « Secteurs durs (--hard-sectors) » et « TG43 lecteur 8 pouces (--gen-tg43) » des « Options avancées » de l'onglet « Écriture » décrivent un matériel que l'analyse de flux ne sait pas mesurer. Cochées, elles ont ces effets :

- « Calibrer » refuse : « Calibration non prise en charge avec secteurs durs ou lecteur 8 pouces (TG43) : l'analyse de flux est calibrée pour le MFM double densité. »
- Les deux boutons de la « Bibliothèque » écrivent sans calibration : « Secteurs durs ou lecteur 8 pouces (TG43) : pas de calibration automatique, écriture avec le profil courant. »
- Le contrôle est désactivé, avec la raison `secteurs durs` ou `lecteur 8 pouces (TG43)`.
- La restauration refuse de démarrer.

Un lecteur 8 pouces utilisé sans la case « TG43 » n'est pas détecté : le contrôle reste actif.

### Plage de cellule mesurable

L'analyse de flux estime la cellule à partir des intervalles de 2 cellules compris entre 3 et 5 µs, soit une cellule de 1,5 à 2,5 µs. L'application retient une marge de 1 700 à 2 300 ns. Pour un IPF, la cellule vaut 200 ms divisés par la médiane des bits par piste des enregistrements `IMGE`. Pour un HFE, elle se déduit de la médiane des longueurs de sa table des pistes, ou de 400 × débit pour un HFE v3 ou une table inexploitable.

| Cellule de l'IPF ou du HFE | Conséquence |
|---|---|
| sous 1 500 ns | image haute densité (voir plus haut) |
| hors de 1 700 à 2 300 ns | « Calibrer » refuse (« Calibration non prise en charge : cellule de l'image de … ns, hors de la plage mesurable … ») ; les deux boutons écrivent sans calibration ; le contrôle des pistes n'utilise pas cette règle |
| sous 1 950 ns | famille long track ; seuil réglé par la clé `precompThresholdNs` (voir [Configuration et fichiers](Configuration-et-fichiers)) |

### Protections à bits faibles

Certaines protections reposent sur des **bits faibles** : une zone de la piste se relit différemment à chaque tour. Ce que gw en écrit dépend de la source :

| Source | Ce que gw écrit |
|---|---|
| IPF, HFE v3, EDSK | Zone reproduite. Ces images décrivent leurs zones faibles (bibliothèque CAPS pour l'IPF, opcode `Rand` du HFE v3, secteur en plusieurs copies de l'EDSK). gw écrit chaque zone sans flux, une transition toutes les 32 cellules, et le lecteur la relit différemment à chaque tour. |
| Flux SCP ou KryoFlux | Zone figée. gw n'écrit que le premier tour : la zone ne change plus sur la copie, et la protection risque de ne pas fonctionner. La restauration en copie de flux a la même limite. |

**Détection.** L'application compare les tours d'une piste par blocs de 32 intervalles. Un bloc est instable s'il manque dans au moins deux autres tours. Une piste qui compte au moins 3 blocs instables consécutifs, avec au plus un quart de blocs instables, est dite **non reproductible** : bits faibles d'une protection probable, ou défaut localisé du support.

Cette détection a des limites. Elle ne porte que sur un flux lu ou enregistré sur plusieurs tours, et seulement sur les pistes à cellule estimée de 1 700 à 2 300 ns. À l'écriture d'une image, seuls les fichiers `.scp` sont analysés : un flux RAW, A2R ou CTR, une image IPF, HFE ou ADF n'est pas examiné, et un SCP d'un seul tour ne permet aucune détection.

**Dans l'onglet « Qualité & alignement ».** Une piste à zone instable est au moins À SURVEILLER, avec la mention « (zone instable) » : sur une disquette inconnue, la mesure ne distingue pas une protection d'un défaut. Des pistes touchées sur au moins trois cylindres consécutifs d'une même face désignent plutôt un défaut du support. Le détail est dans [Qualité et alignement](Qualité-et-alignement).

**Écriture d'une image SCP**, par « ÉCRIRE LA DISQUETTE », « Écriture rapide » ou « Écriture lente ». L'image est d'abord analysée en quelques secondes (« Analyse de l'image flux... » dans la barre d'état), et le résultat sert tant que le fichier ne change pas. Si des pistes changent d'un tour à l'autre, la fenêtre « Protection contre la copie » demande confirmation, « Non » par défaut ; « Non » n'écrit rien. Les pistes déjà critiques ou illisibles dans l'image, jugées aux seuils Standard, sont signalées au journal sans question. Le contrôle après écriture relit ces deux sortes de pistes, mais ne les réécrit pas et ne les compte pas parmi les pistes saines. Le détail est dans [Écriture](Écriture).

**Zone instable relue sur la copie.** Le contrôle après écriture applique la même détection à la disquette écrite, lue sur 3 tours. Il juge chaque zone instable d'après ce que la source peut contenir :

| Source de la piste | Zone instable sur la copie |
|---|---|
| Source sans zone faible : image secteur (ADF, IMG, ST…), HFE v1 ou v2, piste stable d'un SCP analysé ; en restauration, piste stable de l'original en flux, ou toute piste en mode secteur | défaut de la copie : piste au moins À SURVEILLER, réécrite comme une piste faible |
| Source qui peut en porter : IPF, HFE v3, EDSK, flux RAW, KF, A2R ou CTR, SCP non analysable ; piste à courte zone instable ou à stabilité non mesurée dans la source | « NON JUGÉE (zone instable) » : ni réécrite ni comptée parmi les pistes saines |
| Piste non reproductible ou déjà critique dans le SCP ou dans l'original | ni réécrite ni comptée, même SAINE |

Le type d'un HFE ou d'un DSK se lit dans l'en-tête (`HXCHFEV3` pour un HFE v3, `EXTENDED CPC DSK` pour un EDSK). Un en-tête illisible fait traiter le fichier, par prudence, comme une source qui peut porter des zones faibles. Seule la zone instable échappe au jugement : une piste qui dépasse par ailleurs un seuil d'erreurs, de trous, de stabilité ou de jitter est réécrite comme d'habitude, sauf si elle est non reproductible ou déjà critique dans la source. Voir [Contrôle après écriture](Contrôle-après-écriture).

**Restauration.** En copie exacte du flux, l'original est lu sur 5 tours et analysé de la même façon. Ses pistes non reproductibles sont signalées à l'étape 2, puis listées sur la ligne `Instables` du rapport. Le contrôle ne les compte pas, et un verdict favorable devient « RESTAURATION RÉUSSIE (avec réserve : protection non reproductible) ». « Écraser quand même » ne réécrit jamais un cylindre qui porte une piste non reproductible ou déjà critique : ces cylindres sont préservés (ligne `Préservés` du rapport), et l'écrasement est refusé si tous devaient l'être. En mode secteur, aucune analyse du flux n'a lieu : une protection à bits faibles n'est ni détectée ni recopiée, et la confirmation d'« Écraser quand même » prévient qu'une protection de la disquette insérée serait définitivement détruite. Des secteurs illisibles regroupés sur une ou deux pistes déclenchent toutefois un message de protection probable, qui conseille la copie exacte du flux. Voir [Restaurer une disquette](Restaurer-une-disquette).

### Image secteur sans géométrie

Les fichiers `.img`, `.ima` et `.st`, et un `.dsk` qui ne commence ni par `MV - CPC` ni par `EXTENDED CPC DSK`, n'ont pas de géométrie. gw exige alors `--format`, sinon il répond `Sector image requires a disk format to be specified`. Les deux boutons de la « Bibliothèque » refusent l'écriture, avant toute calibration, tant qu'aucun format n'est choisi. Le format n'est conservé que pour la même source : le même fichier, ou la même entrée de la même archive ZIP.

### Ce que chaque fonction vérifie

**Bouton « Calibrer »**. Il vérifie, dans cet ordre : module d'analyse de flux compilé, `gw.exe` présent, image choisie, image qui n'est pas un flux (`.scp`, `.raw`, `.kf`, `.a2r`, `.ctr`), pas haute densité, ni « Secteurs durs » ni « TG43 », et pour un IPF ou un HFE, cellule de 1 700 à 2 300 ns. Sans image, il répond « Choisissez d'abord l'image à écrire : elle fixe la famille (cellule) et le nombre de cylindres de la calibration. » Tout le reste est accepté. Le motif de test prend la densité de l'image pour un ADF, un IPF ou un HFE, et 2 µs par cellule pour les autres. Le nombre de cylindres est lu dans un ADF, un IPF ou un HFE, sinon il vaut 80 ; il est borné de 2 à 84.

**« Écriture rapide » et « Écriture lente »**

Le bouton règle d'abord l'onglet « Écriture » : `amiga.amigados` ou `amiga.amigados_hd` pour un ADF selon sa taille, format conservé pour une image secteur sans géométrie de la même source, `(auto)` pour toute autre image. Il vérifie ensuite, dans cet ordre :

1. Image secteur sans géométrie et sans format : fenêtre « Format requis », rien n'est écrit.
2. Flux `.scp`, `.raw`, `.kf`, `.a2r`, `.ctr` : écriture directe.
3. Image haute densité, « Secteurs durs » ou « TG43 » cochés, densité non établie, IPF ou HFE à cellule hors plage, module d'analyse indisponible : écriture sans calibration, avec une ligne de journal qui donne la raison. La densité n'est établie que pour un ADF, un IPF, un HFE ou une image avec un format choisi non GCR. Pour un IMD, TD0, D88, D64, MSA ou DSK CPC, le bouton remet le format à `(auto)`.
4. Sinon, calibration si besoin, puis écriture.

Pour l'étape 4, « Écriture rapide » cherche la calibration commune, « Écriture lente » la calibration par tête. Le lecteur est calibré si elle manque, si elle a été mesurée sur le contenu d'une image avant le motif de test, ou, par tête, si elle est antérieure à la calibration commune. Une calibration d'un autre calcul compte comme manquante, sauf si vous l'avez conservée au démarrage. Une calibration existante non convergée, ou conservée d'un autre calcul, est utilisée telle quelle, avec un rappel au journal.

Avec « Test rapide : niveau par disquette », une calibration existante n'est pas refaite : son niveau est mesuré sur la disquette à écrire. Une image hors du domaine de la référence est écrite avec la courbe du lecteur, sans mesure du niveau. L'avertissement, la fenêtre de décision et le test rapide sont décrits dans [Précompensation et calibration](Précompensation-et-calibration).

Le bouton « ÉCRIRE LA DISQUETTE » de l'onglet « Écriture » ne fait aucune de ces vérifications et ne calibre jamais. Seul le contrôle des pistes, s'il est coché, suit les règles ci-dessous.

**Contrôle de toutes les pistes**

Il est désactivé, avec « Contrôle de toutes les pistes non applicable (…) : l'analyse de flux est calibrée pour le MFM double densité. Écriture sans contrôle. », pour ces raisons, dans cet ordre : secteurs durs, TG43, haute densité (règles 1 à 5), format GCR, extension GCR, flux SCP haute densité. Sans module d'analyse, il est ignoré : « Contrôle après écriture : module d'analyse SCP indisponible, contrôle ignoré. »

Au premier contrôle d'au moins 20 pistes, si plus de la moitié sont faibles, aucune réécriture n'est lancée (« Plus de la moitié des pistes sont faibles (…) : … »). Ce garde-fou couvre les cas non détectés : lecteur 8 pouces sans TG43, IPF ou HFE non MFM à cellule de plus de 1 500 ns, flux GCR. Il utilise les seuils de jitter Standard, quel que soit le [réglage du jitter](Glossaire#réglage-du-jitter).

**Restauration**

Elle refuse de démarrer si une opération est en cours, si `gw.exe` est introuvable, si le module d'analyse n'est pas compilé, ou si « Secteurs durs » ou « TG43 » est coché. Les options « Flippy (--reverse) », « Densel : » et « Fake index : » de l'onglet « Écriture » s'appliquent à ses lectures et écritures, de même que `step`, `hswap`, `h0.off` et `h1.off` du champ « Pistes : ».

Avec un format haute densité, les étapes « Calibrer le lecteur si nécessaire » et « Contrôler toutes les pistes » sont non applicables : la copie est écrite avec le profil d'origine de sa famille, vérifiée par gw, puis comparée à l'original. En copie exacte du flux, l'original est lu sans format en `.scp` de 5 tours. La calibration et la comparaison sont alors non applicables, la copie ne reçoit ni précompensation ni vérification gw, et la destination est sondée par l'[empreinte](Glossaire#empreinte-dune-piste) d'une piste, si une piste de l'original s'y prête. Comme la recherche des zones instables, l'empreinte ne retient qu'une piste à cellule estimée de 1 700 à 2 300 ns. L'étape 2 juge chaque piste aux critères du MFM double densité. Elle s'arrête sur un flux haute densité, si aucune piste n'est saine ou si plus de la moitié sont critiques : une disquette GCR, jugée comme du MFM, peut ainsi arrêter la restauration avec « lecture sans données exploitables : … ». Le déroulement complet est dans [Restaurer une disquette](Restaurer-une-disquette).

**Comparaison**

Le format est obligatoire : tous ceux de la liste « Format : », sauf `(auto)`. La référence est convertie par `gw convert --format=<format>`, ou copiée si elle a déjà l'extension du fichier décodé (`.adf` pour `amiga.*`, `.st` pour `atarist.*`, `.img` pour les autres). Les secteurs en écart sont regroupés par piste pour `amiga.amigados`, `amiga.amigados_hd`, `ibm.360`, `ibm.720`, `ibm.1440` et les trois formats `atarist`. Pour les autres formats, la liste donne au plus 40 numéros de secteur logique.

**Lecture / Dump**

- Sortie `.scp` ou `.raw` avec un format : sans « Flux brut (--raw) », gw enregistre un flux reconstitué à partir des secteurs décodés, sans conserver telles quelles les pistes protégées ou illisibles. L'application ne coche jamais cette case d'elle-même.
- Sortie `.adf`, `.img`, `.ima`, `.st` ou `.dsk` : `--raw` est ignoré, car gw le refuse pour une image secteur. Sans format, gw prend `amiga.amigados` pour un `.adf` et refuse un `.img`, `.ima` ou `.st`.
- Sortie `.raw` (KryoFlux) : nom de la forme `nom00.0.raw`, un fichier par piste.
- gw ne sait pas créer d'image IPF, CTR, A2R, D88, DCP, DIM, DMK, FDI, NFD ni TD0 (`Cannot create ... image files`).

Dans l'onglet « Conversion », le format est nécessaire pour passer d'un flux à une image secteur. Le détail est dans [Autres onglets](Autres-onglets).

**Onglet « Qualité & alignement »**

Il ne vérifie pas le format, mais il exige le module d'analyse (« Le module d'analyse SCP n'a pas pu être compilé (Add-Type). »). L'analyse estime la cellule à partir des intervalles de 3 à 5 µs, ceux de 2 cellules en double densité ; s'il y en a moins de 50, la piste est ILLISIBLE. Ces critères supposent une cellule de 1,5 à 2,5 µs : sur une disquette haute densité, dont les intervalles de 2 cellules durent 2 µs, ou sur une disquette GCR, le résultat n'a pas de sens. Le détail de la mesure est dans [Qualité et alignement](Qualité-et-alignement).

### Formats de la liste « Format : »

| Format | Disquette | Pour l'application |
|---|---|---|
| `amiga.amigados` | Amiga, 80 cylindres × 2 têtes × 11 secteurs | MFM double densité |
| `amiga.amigados_hd` | Amiga, 22 secteurs par piste | haute densité |
| `atarist.720`, `atarist.800`, `atarist.880` | Atari ST, 9, 10 ou 11 secteurs par piste | MFM double densité |
| `ibm.360` | PC 5,25", 40 cylindres × 2 têtes × 9 secteurs | MFM double densité |
| `ibm.720` | PC 3,5", 80 cylindres × 2 têtes × 9 secteurs, 250 kbit/s | MFM double densité |
| `ibm.1440` | PC 3,5", 80 cylindres × 2 têtes × 18 secteurs, 500 kbit/s | haute densité |
| `ibm.scan` | PC : gw cherche lui-même les secteurs IBM de chaque piste | toujours traité comme double densité |
| `commodore.1541` | Commodore 64, 40 cylindres, une face, cellule de 3,25 à 4 µs | GCR |
| `mac.800` | Macintosh 800 Ko | GCR |
| `raw.250` | piste brute, cellule de 2 µs | double densité |
| `raw.500` | piste brute, cellule de 1 µs | haute densité |
