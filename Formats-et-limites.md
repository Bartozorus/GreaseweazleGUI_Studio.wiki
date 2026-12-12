# Formats et limites

Greaseweazle Studio écrit presque toutes les images que gw connaît. Ses mesures, en revanche, sont conçues pour le [MFM](Glossaire#mfm) double densité des disquettes Amiga, Atari ST et PC 720 Ko. Le contrôle de toutes les pistes, l'onglet « Qualité & alignement » et une partie de la restauration ne valent que pour lui. La calibration vaut aussi pour le MFM haute densité à 300 tr/min : Amiga HD, PC 1,44 Mo et une dizaine d'autres formats.

Pour une autre disquette (haute densité, FM, GCR, secteurs durs, lecteur 8 pouces), l'application écrit quand même. Elle saute ou refuse alors les mesures qui ne s'appliquent pas, et le journal ou un message en donne la raison. Depuis la 12.10, une image FM, GCR ou à codage propre au système est écrite sans précompensation, qui ne vaut que pour le MFM (voir [Codage de l'image](#codage-de-limage)). Une protection à [bits faibles](Glossaire#bits-faibles-et-zone-instable) n'est reproduite que depuis un IPF, un HFE v3 ou un EDSK : depuis un flux, gw la fige.

## Savoir ce qui s'applique

1. Dans la page « Bibliothèque », cliquez sur le jeu, puis sur l'image dans la liste de ses fichiers. Le panneau du jeu affiche son format et sa taille, par exemple « ADF, 880 Ko », et, pour un IPF ou un ADF, ce que dit le fichier lui-même.
2. Cherchez sa ligne dans le tableau [Écrire une image](#écrire-une-image), ou dans [Copier ou mesurer une disquette](#copier-ou-mesurer-une-disquette) pour une restauration ou une mesure.
3. Lancez l'opération. Une fonction qui ne s'applique pas est annoncée au journal, avec la raison entre parenthèses : « Image haute densité (…) », « Image … en codage … », « Densité de l'image non établie (…) » ou « Contrôle de toutes les pistes non applicable (…) ».

Pour la calibration, la fenêtre de la carte « Calibrer le lecteur » de l'Accueil répond aussi : elle donne, pour chaque format de gw 1.23, sa famille de calibration ou la raison pour laquelle il n'est pas calibrable (voir [Formats gw et calibration](#formats-gw-et-calibration)).

### Écrire une image

| Image | « Calibrer » | « Rapide » et « Soignée » (page « Écrire ») | « Contrôler toutes les pistes » |
|---|---|---|---|
| ADF double densité (880 Ko) | accepté | calibrent si besoin, puis écrivent | fait |
| IPF ou HFE en MFM double densité, long track compris | accepté | calibrent si besoin, puis écrivent | fait |
| IMG, IMA, ST, DSK sans signature Amstrad CPC | accepté, sur les cylindres du format choisi (35 au moins) ; à partir de 1 200 000 octets, seulement avec un format haute densité calibrable, `ibm.1440` par exemple | format choisi : calibrent si besoin, puis écrivent ; sans format : refusent (« Format requis ») | fait |
| Format gw choisi en FM, GCR ou à codage propre (M2FM, Data General), secteurs durs North Star en FM compris | refusé | écrivent sans calibration ni précompensation | désactivé pour le FM et le GCR, fait pour un codage propre (non détecté) |
| Format gw choisi non calibrable pour une autre raison : secteurs durs en MFM, 360 tr/min, balayage… | refusé | écrivent sans calibration, avec le profil courant | désactivé pour la haute densité, fait sinon |
| Format à piste 0 en FM : `tsc.flex.dsdd`, `tsc.flex.ssdd`, `olivetti.m20` | accepté | calibrent si besoin, puis écrivent | désactivé |
| Autres images double densité en MFM : IMD, TD0, D88, MSA, DSK CPC… | accepté | écrivent sans calibration | fait |
| Image FM reconnue à son extension ou à son en-tête : Acorn DFS (`.ssd`, `.dsd`), HFE en FM, IMD ou D88 en FM | refusé | écrivent sans calibration ni précompensation | désactivé |
| Flux : SCP, RAW, A2R, CTR | refusé | écrivent sans calibration ni mesure de la disquette ; sans format, gw n'applique pas la précompensation, et `--precomp` n'est pas transmis | fait, sauf SCP haute densité |
| Image haute densité calibrable : ADF HD, image avec un format haute densité calibrable, choisi ou déduit de l'extension (`ibm.1440`, D2M…), IPF ou HFE de cellule 900 à 1 100 ns | accepté, famille Haute densité 1 us | écrivent sans calibration automatique, avec la courbe haute densité en profil Auto, sinon le profil d'origine | désactivé |
| Autre image haute densité : format à 360 tr/min (HDM, XDF, FDI, DIM, DCP compris), très haute densité (D4M compris) ou codage propre, MSA de 1 200 000 octets ou plus, IMD à 500 kbit/s, IPF ou HFE de cellule inférieure à 1 500 ns hors de 900 à 1 100 ns | refusé | écrivent sans calibration, avec le profil d'origine en profil Auto | désactivé |
| Image ou format GCR : D64, D71, DO, PO, HFE en GCR, `commodore.1541`, `mac.800`… | refusé | écrivent sans calibration ni précompensation | désactivé |
| Image GCR dont le codage n'est pas lu : G64, NIB, WOZ | accepté, mais inutile (motif MFM à 2 µs) | écrivent sans calibration, avec la précompensation du MFM | désactivé |
| IPF ou HFE à cellule hors de 900 à 1 100 ns et de 1 700 à 2 300 ns, sans être haute densité | refusé | écrivent sans calibration | fait (non détecté) |
| Toute image avec « Secteurs durs » ou « TG43 » cochés | refusé | écrivent sans calibration | désactivé |

Si le module d'analyse de flux n'a pas pu être compilé au démarrage (voir [Installation](Installation)), « Calibrer » est refusé, les écritures « Rapide » et « Soignée » écrivent sans calibration et le contrôle des pistes est ignoré.

Avant d'écrire une image `.scp`, l'application y cherche des pistes à bits faibles. Si elle en trouve, elle demande confirmation (voir [Protections à bits faibles](#protections-à-bits-faibles)).

L'effacement haute fréquence qui précède l'écriture ne vaut que pour une image double densité dont l'application connaît les pistes. Les autres images gardent le pré-effacement de chaque piste : voir [Effacement avant l'écriture](#effacement-avant-lécriture).

### Copier ou mesurer une disquette

| Disquette | « Format : » de la page « Restauration » | Restauration | « Qualité & alignement » |
|---|---|---|---|
| Amiga double densité | « Détection automatique (conseillée) », ou `amiga.amigados` | les huit étapes | mesure valable |
| Atari ST | détection automatique sur critère positif (secteur de démarrage), ou `atarist.720`, `atarist.800` ou `atarist.880` | les huit étapes | mesure valable |
| PC double densité | détection automatique (« 9 secteurs de 512 octets, format PC »), ou `ibm.360` ou `ibm.720` | les huit étapes | mesure valable |
| Amiga ou PC haute densité | détection automatique, ou `amiga.amigados_hd` ou `ibm.1440` | calibration et contrôle des pistes non applicables, comparaison faite ; la copie reçoit la courbe haute densité si elle existe | résultat sans valeur |
| Protégée, ou format MFM double densité absent de la liste | détection automatique (copie exacte du flux d'office), ou « Copie exacte du flux (disquette protégée ou format inconnu) » | sonde par empreinte si une piste de l'original s'y prête, contrôle des pistes ; ni calibration, ni mesure de la destination, ni comparaison ; pistes à bits faibles signalées, non reproductibles | mesure valable ; pistes de protection possibles en CRITIQUE ou « (zone instable) » |
| Protégée par des pistes longues aux secteurs tous lisibles | « Copie exacte du flux (disquette protégée ou format inconnu) », à choisir vous-même : la détection ne reconnaît pas cette protection | comme ci-dessus | mesure valable |
| Protégée et haute densité | aucun choix ne convient | la détection s'arrête avant toute écriture, la copie de flux à l'étape 2 | résultat sans valeur |
| GCR : Commodore 64, Apple II, Mac | aucun choix ne convient | la copie de flux juge le GCR comme du MFM : résultat sans valeur | résultat sans valeur |
| Secteurs durs, lecteur 8 pouces | aucun choix ne convient | refusée si « Secteurs durs » ou « TG43 » est coché | non prévu |

La détection automatique des disquettes PC et Atari ST a été vérifiée sur des flux de test et sur des images Atari ST, mais pas encore sur une vraie disquette. Ses règles sont dans [Restaurer une disquette](Restaurer-une-disquette#détection-automatique-du-format).

La page « Comparaison » (Disquettes > Comparer) accepte tous les formats de gw, et détecte le format par défaut d'après la référence. Elle ne compare que les pistes que ce format sait décoder : les pistes de protection d'un IPF n'y figurent pas. La comparaison porte sur les secteurs décodés, car deux lectures d'un même flux ne sont jamais identiques bit à bit. Pour un ADF de plus de 80 cylindres, gw ne relit que les 80 cylindres du format : les suivants sont signalés en réserve.

## Exemples

### Un ADF haute densité en écriture « Soignée »

Vous sélectionnez `D:\Amiga\Disque HD.adf` (« ADF, 1,7 Mo » dans le panneau du jeu, avec « ADF haute densité (bloc racine 1760) » pour un ADF AmigaDOS) dans la « Bibliothèque », cliquez sur « Écrire sur disquette », puis écrivez avec « Soignée ». Extrait du journal :

```
Écriture lente : image entière, profil Auto, effacement avant l'écriture (haute fréquence en double densité, pré-effacement en haute densité), effacement des pistes vides, tête 0 puis tête 1, contrôle de toutes les pistes, 3 passes de réécriture ; vérification du contenu par l'application quand elle s'applique, sinon vérification gw, 10 essais.
Profil precomp : Auto : image haute densité (format haute densité amiga.amigados_hd) -> profil d'origine Haute densité 1 us (0=70:40=100:65=140), non calibré : calibrez le lecteur en haute densité (carte « Calibrer le lecteur » de l'Accueil) …
Image haute densité (format haute densité amiga.amigados_hd) : pas de calibration par tête à jour pour la famille Haute densité 1 us (aucune courbe) : écriture avec le profil 0=70:40=100:65=140, sans calibration automatique (jamais en haute densité). Pour calibrer : carte « Calibrer le lecteur » de l'Accueil, ou bouton « Calibrer » de l'onglet Écriture, avec une disquette haute densité sacrifiée.
Écriture lente : 2 commande(s) gw write, tête 0 puis tête 1 ; precomp tête 0 : 0=70:40=100:65=140 ; tête 1 : 0=70:40=100:65=140
Contrôle de toutes les pistes non applicable (format haute densité amiga.amigados_hd) : l'analyse de flux est calibrée pour le MFM double densité. Écriture sans contrôle.
>>> gw write --drive=A --pre-erase --erase-empty --retries=10 --format=amiga.amigados_hd --precomp 0=70:40=100:65=140 --tracks=h=0 "D:\Amiga\Disque HD.adf"
...
All tracks verified
```

- Le fichier fait 1 802 240 octets : l'application choisit `amiga.amigados_hd`, reconnu comme haute densité et calibrable. Aucune calibration n'a lieu pourtant : une image haute densité n'est jamais calibrée automatiquement.
- Sans courbe haute densité, les deux têtes reçoivent le profil d'origine haute densité, `0=70:40=100:65=140`. Les courbes double densité du lecteur ne s'appliquent jamais à une image haute densité (voir [Détection de la haute densité](#détection-de-la-haute-densité)).
- Après une calibration haute densité par tête, le profil Auto applique ces courbes, et le journal le dit : `Image haute densité (format haute densité amiga.amigados_hd) : calibration par tête de la famille Haute densité 1 us du … appliquée par le mode Auto ; jamais de calibration automatique en haute densité.` La marche à suivre est dans [Précompensation et calibration](Précompensation-et-calibration#calibrer-en-haute-densité).
- Le contrôle de toutes les pistes est sauté. `All tracks verified` signale la [vérification gw](Glossaire#vérification-gw), seul contrôle d'une image haute densité.
- La commande garde `--pre-erase` : en haute densité, gw efface chaque piste juste avant de l'écrire, sans effacement haute fréquence préalable.

### Une image PC `.img` sans format

Dans la Bibliothèque, vous choisissez `D:\PC\Utilitaires.img` (« IMG, 720 Ko »), cliquez sur « Écrire sur disquette », choisissez « Rapide » dans la page « Écrire », puis cliquez sur « ÉCRIRE LA DISQUETTE ». Le journal affiche « Nombre de faces de l'image inconnu : effacement des pistes vides désactivé (seules les pistes présentes dans l'image sont écrites). », puis la fenêtre « Format requis » s'ouvre :

```
Image secteur sans géométrie (.img) : gw exige le format.
Choisir le format dans l'onglet Écriture, puis relancer l'écriture.
```

Un `.img` contient les secteurs bout à bout, sans dire combien il y en a par piste. L'onglet « Écriture » a déjà reçu votre image. Ouvrez-le par « Régler les options… » de la carte « Sur mesure », choisissez `ibm.720` dans « Format : », revenez à la page « Écrire » par la bande de titre, puis cliquez de nouveau sur « ÉCRIRE LA DISQUETTE » avec « Rapide » : le format est conservé pour ce fichier.

Si le lecteur n'a pas encore de calibration commune pour cette famille, le journal annonce « Aucune calibration commune pour la famille Standard 2 us : calibration automatique, puis écriture. ». L'avertissement « Calibration precomp » vous propose alors de calibrer sur une [disquette sacrifiée](Glossaire#disquette-sacrifiée). Il attend votre clic, sauf avec la case « Écriture sans surveillance » de l'onglet « Écriture » : sans réponse, la calibration démarre alors au bout de 120 s sur la disquette insérée. La fenêtre de fin de calibration, elle, attend toujours votre clic, sans compte à rebours. La marche à suivre est dans [Précompensation et calibration](Précompensation-et-calibration).

La commande finale ne contient pas `--erase-empty`, qui effacerait la face 1 d'une image simple face. `--precomp` reçoit le profil standard, d'origine ou calibré. La commande `gw write` suit l'effacement haute fréquence des 160 pistes du format `ibm.720`, que l'image va recevoir :

```
>>> gw erase --drive=A --hfreq --tracks=c=0-79:h=0-1
…
>>> gw write --drive=A --retries=10 --precomp 0=70:40=100:65=140 --format=ibm.720 "D:\PC\Utilitaires.img"
```

### Restaurer une disquette Amiga haute densité

La pastille du bandeau indique « Écrit : A ». Dans la page « Restauration », vous choisissez `amiga.amigados_hd` dans « Format : » ; la détection automatique reconnaîtrait aussi ce format. Vous saisissez « Disque HD » dans « Nom : », puis cliquez sur « RESTAURER LA DISQUETTE ». En fin de restauration, l'infobulle des étapes, comme le rapport, donne :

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
- Les deux étapes marquées « – » ne s'appliquent pas à la haute densité, et le rapport les marque `[-]`. La restauration ne calibre jamais en haute densité. La copie reçoit les courbes par tête de la famille « Haute densité 1 us » si elles sont à jour, sinon sa courbe commune, sinon le profil d'origine `0=70:40=100:65=140`, jamais une courbe double densité. gw vérifie chaque piste juste après l'avoir écrite.
- « identique, 3520 secteurs » : la copie, relue sans nouvel essai, est identique à l'original secteur par secteur.

Le verdict « RESTAURATION RÉUSSIE » précise que le contrôle des pistes ne s'applique pas à ce format.

## En cas de problème

| Situation | Que faire |
|---|---|
| « Calibration non prise en charge pour cette image haute densité (…) » | Seule la haute densité MFM à 1 µs par cellule et à 300 tr/min se calibre. Pour une image IMG, IMA, ST ou DSK jugée haute densité à sa taille (« image secteur de … octets »), choisissez son format, `ibm.1440` par exemple : elle devient calibrable. Les écritures « Rapide » et « Soignée » de la page « Écrire » écrivent cette image sans calibration. |
| « Auto : image haute densité (…) -> profil d'origine Haute densité 1 us (…), non calibré : … » dans le texte gris de l'onglet « Écriture » | L'image est calibrable, mais aucune courbe haute densité n'existe. Calibrez le lecteur sur une disquette haute densité sacrifiée (voir [Précompensation et calibration](Précompensation-et-calibration#calibrer-en-haute-densité)), ou écrivez avec ce profil d'origine. |
| « Auto : image haute densité (…) -> profil d'origine … : calibration non disponible pour cette image » | Cette image haute densité n'est pas calibrable, et ne reçoit jamais une courbe calibrée. Pour une image IMG, IMA, ST ou DSK sans format haute densité, choisissez son format, `ibm.1440` par exemple : elle devient calibrable. Pour une autre valeur, choisissez « Manuel » dans « Profil précomp. : » et saisissez-la. |
| « Calibration impossible sur un flux (.scp) : … » | Calibrez avec une image à bits ou à secteurs de la même famille, par exemple un ADF pour une disquette Amiga. |
| « Calibration non prise en charge pour le format … : … » | Rien : la calibration ne sait pas mesurer ce format. Les écritures « Rapide » et « Soignée » de la page « Écrire » l'écrivent sans calibration (voir [Formats gw et calibration](#formats-gw-et-calibration)) ; un format FM, GCR ou à codage propre est de plus écrit sans précompensation (voir [Codage de l'image](#codage-de-limage)). |
| « Image … en codage … : pas de calibration (elle ne mesure que le MFM), écriture sans précompensation. » | Rien : l'image est reconnue FM, GCR ou à codage propre à son extension ou à son en-tête, et elle est écrite sans précompensation (voir [Codage de l'image](#codage-de-limage)). Pour en appliquer une quand même, choisissez « Manuel » dans « Profil précomp. : ». |
| « Contrôle de toutes les pistes non applicable (format FM …) », « (image FM …) » ou « (piste 0 en FM, format …) » | Rien : le contrôle jugerait ces pistes FM avec les critères du MFM. L'image est écrite sans contrôle. |
| Fenêtre « Format requis » | Choisissez le format dans « Format : » de l'onglet « Écriture », puis relancez. |
| Fenêtre « Protection contre la copie » avant d'écrire un `.scp` | L'image contient des bits faibles que gw figera : la protection risque de ne pas fonctionner sur la copie. Cochez la case et cliquez sur « Écrire quand même » seulement pour une disquette vierge ou sans valeur, jamais pour un original. |
| « Plus de la moitié des pistes sont faibles (…) » sur une image non MFM non détectée (lecteur 8 pouces sans « TG43 », HFE dont l'en-tête ne donne pas le codage, flux SCP en GCR ou en FM) | Décochez « Contrôler toutes les pistes » pour cette image. |
| La restauration refuse de démarrer avec « Secteurs durs » ou « TG43 » | Décochez ces cases dans les « Options avancées » de l'onglet « Écriture ». |

Les autres messages sont décrits dans [Dépannage](Dépannage).

## Détails techniques

Le texte entre parenthèses dans le journal reprend la raison exacte retenue par l'application.

### Détection de la haute densité

La haute densité a sa propre famille de calibration, « Haute densité 1 us », séparée des familles double densité, standard 2 µs et long track 1,89 µs. La détection sert à la calibration, au profil Auto, aux écritures « Rapide » et « Soignée » de la page « Écrire », au contrôle des pistes, à la restauration et à l'effacement avant l'écriture. Une image est haute densité dès qu'une de ces règles s'applique, dans cet ordre :

1. **Format.** Avec `(auto)`, l'application prend le format implicite de gw pour l'extension : `pc98.2hd` pour HDM, XDF, FDI, DIM et DCP, `commodore.cmd.fd2000.hd` pour D2M, `commodore.cmd.fd4000.ed` pour D4M. Un format est haute densité si son nom finit par `_hd`, `dshd_` suivi d'un nombre, `.1200`, `.1440`, `.1600`, `.1680`, `.dmf`, `.2880`, `.2hd`, `.2hs`, `.hd` ou `.ed`, s'il commence par `luxor.1000.` ou `hp.mmfm.`, ou s'il vaut `raw.500` ou `raw.1000`. Raison : `format haute densité <format>`.
2. **ADF** dont la taille est un multiple de 22 528 octets (2 têtes × 22 secteurs × 512) et dépasse 946 176 octets (84 cylindres double densité) : `ADF haute densité`. Un ADF HD standard fait 1 802 240 octets.
3. **Image secteur brute** IMG, IMA, ST, DSK ou MSA d'au moins 1 200 000 octets : `image secteur de <taille> octets`. Une image PC de 1,44 Mo (1 474 560 octets) est haute densité, une de 720 Ko (737 280 octets) ne l'est pas.
4. **IMD** dont la première piste est à 500 kbit/s (mode 0 ou 3 de l'en-tête de piste) : `image IMD à 500 kbit/s`.
5. **IPF ou HFE** à cellule inférieure à 1 500 ns : `image haute densité, cellule <n> ns`. Depuis la 12.10, la cellule d'un HFE en FM ou Apple II, enregistré à double débit, est comptée à sa valeur réelle d'après l'octet d'encodage de l'en-tête : ces images ne passent plus pour haute densité (voir [Codage de l'image](#codage-de-limage)).
6. **Flux SCP**, pour le contrôle des pistes, la restauration et l'effacement avant l'écriture seulement : la première piste d'au moins 1 000 intervalles compte, au premier tour, plus de 20 % d'intervalles entre 0,5 et 2,6 µs : `flux SCP haute densité`.

**Haute densité calibrable.** Une image haute densité entre dans la famille « Haute densité 1 us » si son format, choisi ou implicite (règle 1), est calibrable dans la table de gw 1.23 (voir [Formats gw et calibration](#formats-gw-et-calibration)). Le format l'emporte : un format non calibrable rend l'image non calibrable. Sans format de la table, l'image est calibrable si c'est un ADF haute densité, ou un IPF ou un HFE de cellule comprise entre 900 et 1 100 ns. Une image secteur brute ou un IMD reconnus à leur taille ou à leur débit (règles 3 et 4) ne sont pas calibrables : choisissez le format d'une image IMG, IMA, ST ou DSK, `ibm.1440` par exemple, pour la rendre calibrable. Un HFE haute densité à 360 tr/min se lit à 1 200 ns : il ne l'est pas non plus.

**Profil Auto.** Une image haute densité calibrable reçoit la courbe de la famille « Haute densité 1 us » : la courbe commune, ou les courbes par tête en écriture lente si elles sont à jour. Sans courbe, elle reçoit le profil d'origine haute densité, `0=70:40=100:65=140`. Une image haute densité non calibrable (règles 1 à 5) reçoit le profil d'origine de sa famille double densité : `0=70:40=100:65=140` en standard, `0=85:20=110:40=120:65=140` en long track, pour un IPF ou un HFE à cellule inférieure à 1 950 ns. Aucune image haute densité ne reçoit une courbe double densité. Ces courbes peuvent atteindre la borne de précompensation, 400 ns par défaut et jusqu'à 470 ns si vous la relevez, bien trop pour une cellule de 1 µs ([Configuration et fichiers](Configuration-et-fichiers#régler-la-borne-de-précompensation)).

- Sans courbes par tête, le même profil vaut pour les deux têtes, écriture lente et restauration comprises. Le texte gris de l'onglet « Écriture » et le journal l'annoncent : « Auto : image haute densité (…) -> … ».
- Un format haute densité choisi après l'image est pris en compte dès son choix (texte gris, champs, bouton « Courbe ») ; revenu en double densité, le format rétablit le profil double densité.
- « Standard 2 us » et « Long track 1,89 us » forcent le profil de la famille, calibré compris, même pour une image haute densité. « Manuel » ne modifie jamais les champs : choisissez-le pour une autre valeur.

### Codage de l'image

Depuis la 12.10, l'application reconnaît le codage d'une image à écrire : MFM, FM, GCR, codage propre au système (M2FM, Data General) ou piste 0 en FM. Elle le cherche dans cet ordre :

1. **Format choisi** dans « Format : », s'il est dans la table de gw 1.23 : le codage de ce format.
2. **Format que gw déduit de l'extension**, sans format choisi : `.d64` (`commodore.1541`), `.d71` (`commodore.1571`), `.do` (`apple2.appledos.140`), `.po` (`apple2.prodos.140`), `.ssd` (`acorn.dfs.ss`), `.dsd` (`acorn.dfs.ds`), `.ads`, `.adm` et `.adl` (Acorn ADFS, en MFM), `.fd` (`thomson.1s320`), `.sf7` (`sega.sf7000`), `.mgt` (`ibm.800`), et les extensions haute densité de la [détection](#détection-de-la-haute-densité).
3. **En-tête de l'image** : l'octet d'encodage d'un HFE (FM, GCR Apple II, Macintosh ou Commodore, M2FM ou MFM ; la valeur par défaut que gw écrit laisse le codage inconnu), le mode de la première piste d'un IMD, le drapeau de densité du premier secteur d'un D88.

Sans indication, le codage est inconnu et l'image est traitée comme du MFM, comme jusqu'à la 12.9 : ADF, IPF, image secteur avec un format MFM, G64, NIB ou WOZ, flux.

| Codage reconnu | Précompensation | « Calibrer », calibration automatique et mesure de la disquette | « Contrôler toutes les pistes » |
|---|---|---|---|
| FM : `acorn.dfs.*`, `atari.90`, `thomson.1s80`, `northstar.fm.*`…, HFE, IMD ou D88 en FM | aucune | refusés | désactivé (`format FM …`, `image FM …`) |
| GCR : `commodore.1541`, `commodore.1571`, `mac.*`, `apple2.*`, D64, D71, DO, PO, HFE en GCR | aucune | refusés | désactivé (`format GCR …`, `image GCR …`) |
| Codage propre : `dec.rx02`, `datageneral.2f`, `hp.mmfm.*`, HFE en M2FM | aucune | refusés | actif (non détecté) |
| Piste 0 en FM : `tsc.flex.dsdd`, `tsc.flex.ssdd`, `olivetti.m20` | comme en MFM | acceptés | désactivé (`piste 0 en FM, format …`) |
| Secteurs durs en MFM : `micropolis.*`, `northstar.mfm.*` | comme en MFM | refusés (secteurs durs) | désactivé si la case « Secteurs durs » est cochée |

**Sans précompensation.** La précompensation de gw et la courbe du lecteur ne valent que pour le MFM. Pour une image FM, GCR ou à codage propre, `--precomp` n'est pas transmis, en profil « Auto (selon image) » comme avec un profil forcé, et aucune calibration ni mesure de la disquette ne précède l'écriture : `Image … en codage … : pas de calibration (elle ne mesure que le MFM), écriture sans précompensation.`, puis `Image … en codage … (…) : écrite sans précompensation, --precomp n'est pas transmis. …`, où la parenthèse donne l'origine du codage : format choisi, format déduit de l'extension, ou en-tête. Seul le profil « Manuel » transmet son champ tel quel, de préférence avec `type=fm` ou `type=gcr`. Jusqu'à la 12.9, ces images recevaient la précompensation du MFM. Voir [Images FM, GCR et codages propres](Écriture#images-fm-gcr-et-codages-propres).

**HFE en FM ou Apple II.** Par convention du format HFE, ces images sont enregistrées à double débit. L'application lit l'octet d'encodage de l'en-tête : la cellule est comptée à sa valeur réelle, le double de celle des bits du fichier, et l'image n'est plus prise pour une image haute densité ; son codage est reconnu. Jusqu'à la 12.9, la cellule était comptée moitié trop courte. Un HFE en MFM, ou dont l'octet d'encodage a la valeur par défaut que gw écrit, est traité comme avant.

### Détection du GCR

- Format dont le nom commence par `commodore.1541`, `commodore.1571`, `mac.` ou `apple2.`, choisi ou déduit de l'extension `.d64`, `.d71`, `.do` ou `.po` : `format GCR <format>` ou `image GCR <extension>`.
- En-tête d'un HFE dont l'octet d'encodage désigne un codage Apple II, Macintosh ou Commodore : `image GCR .hfe`.
- Extension `.g64`, `.nib` ou `.woz`, ou extension `.d64`, `.d71`, `.do` ou `.po` avec un format MFM choisi : `image GCR <extension>`, pour le contrôle des pistes seulement.

Ces règles désactivent le contrôle des pistes. Une image ou un format GCR est écrit sans précompensation, sans calibration automatique ni mesure de la disquette (voir [Codage de l'image](#codage-de-limage)). « Calibrer » refuse un format GCR choisi, « Calibration non prise en charge pour le format … : codage GCR … : la calibration ne mesure que le codage MFM ; l'image est écrite sans précompensation. », et, depuis la 12.10, une image GCR reconnue à son extension ou à l'en-tête d'un HFE : « Image … en codage GCR : pas de calibration (elle ne mesure que le MFM), écriture sans précompensation. » Un G64, NIB ou WOZ, dont le codage n'est pas lu, reste accepté par « Calibrer », qui enregistre alors pour la famille standard une courbe mesurée sur un motif MFM à 2 µs, et il est écrit avec la précompensation du MFM. Rien ne détecte le GCR dans un flux SCP.

### Secteurs durs et TG43

Les cases « Secteurs durs (--hard-sectors) » et « TG43 lecteur 8 pouces (--gen-tg43) » des « Options avancées » de l'onglet « Écriture » décrivent un matériel que l'analyse de flux ne sait pas mesurer. Cochées, elles ont ces effets :

- « Calibrer » refuse : « Calibration non prise en charge avec secteurs durs ou lecteur 8 pouces (TG43) : l'analyse de flux est calibrée pour le MFM double densité. »
- Les écritures « Rapide » et « Soignée » de la page « Écrire » écrivent sans calibration : « Secteurs durs ou lecteur 8 pouces (TG43) : pas de calibration automatique, écriture avec le profil courant. »
- Le contrôle est désactivé, avec la raison `secteurs durs` ou `lecteur 8 pouces (TG43)`.
- La restauration refuse de démarrer.

Un lecteur 8 pouces utilisé sans la case « TG43 » n'est pas détecté : le contrôle reste actif.

Les formats à secteurs durs de la table de gw suivent le codage de leur famille à l'écriture : `northstar.fm.ss` et `northstar.fm.ds` en FM, sans précompensation ; `micropolis.*`, `northstar.mfm.ss` et `northstar.mfm.ds` en MFM, avec précompensation, comme avant. La carte « Calibrer le lecteur » donne pour les premiers la raison « disquette à secteurs durs en codage FM : calibration non prise en charge ; l'image est écrite sans précompensation » (voir [Codage de l'image](#codage-de-limage)).

### Plage de cellule mesurable

L'analyse de flux estime la cellule à partir des intervalles de 2 cellules compris entre 3 et 5 µs, soit une cellule de 1,5 à 2,5 µs. L'application retient une marge de 1 700 à 2 300 ns en double densité, et de 900 à 1 100 ns en haute densité : à 1 µs par cellule, les intervalles de 3 à 5 µs sont ceux de 4 cellules, ce qui admet une cellule de 750 à 1 250 ns. Pour un IPF, la cellule vaut 200 ms divisés par la médiane des bits par piste des enregistrements `IMGE`. Pour un HFE, elle se déduit de la médiane des longueurs de sa table des pistes, ou de 400 × débit pour un HFE v3 ou une table inexploitable. Pour un HFE en FM ou Apple II, enregistré à double débit, la valeur obtenue est doublée (voir [Codage de l'image](#codage-de-limage)).

| Cellule de l'IPF ou du HFE | Conséquence |
|---|---|
| sous 1 500 ns | image haute densité (voir plus haut) ; calibrable de 900 à 1 100 ns |
| hors de 900 à 1 100 ns et de 1 700 à 2 300 ns | « Calibrer » refuse (« Calibration non prise en charge : cellule de l'image de … ns, hors des plages mesurables (900 à 1 100 ns en haute densité, 1 700 à 2 300 ns en double densité). ») ; les écritures « Rapide » et « Soignée » écrivent sans calibration ; le contrôle des pistes n'utilise pas cette règle |
| sous 1 950 ns | famille long track ; seuil réglé par la clé `precompThresholdNs` (voir [Configuration et fichiers](Configuration-et-fichiers)) |

**Pistes d'une autre longueur dans un IPF.** La famille d'un IPF se décide sur sa cellule médiane, mais certaines de ses pistes peuvent avoir une autre longueur : le cylindre 0 de longueur standard d'une image à longues pistes, ou la longue piste d'une protection dans une image standard. Le cas n'est pas rare dans les images IPF. Depuis la 12.14, en profil « Auto (selon image) » et en double densité, chacune de ces pistes reçoit à l'écriture la précompensation de sa propre longueur, calculée d'après les courbes des deux familles, et la mesure de la disquette sur l'image ne les compte pas. Il faut une courbe pour chacune des deux familles, standard et long track (courbes croisées pour un lecteur cible) ; la case « Adapter la précompensation à la longueur de chaque piste (images IPF) » de la page « Paramètres », cochée par défaut, active la règle. Voir [Précompensation selon la longueur de chaque piste](Écriture#précompensation-selon-la-longueur-de-chaque-piste-images-ipf).

### Formats gw et calibration

L'application embarque la table des 141 formats de gw 1.23. Elle en tire, pour chaque format, s'il est calibrable, avec les mêmes règles pour la carte « Calibrer le lecteur », le bouton « Calibrer » et les écritures « Rapide » et « Soignée » de la page « Écrire ». Un format n'est pas calibrable dès qu'une de ces règles s'applique, dans cet ordre :

| Règle | Raison affichée (début) | Exemples |
|---|---|---|
| Format de balayage | « format de balayage » | `ibm.scan` |
| Codage GCR Macintosh | « codage GCR Macintosh à zones de vitesse : la calibration ne mesure que le codage MFM ; l'image est écrite sans précompensation » | `mac.800` |
| Codage GCR Commodore ou Apple II | « codage GCR Commodore ou Apple II (lecteur 5,25 pouces) : la calibration ne mesure que le codage MFM ; l'image est écrite sans précompensation » | `commodore.1541`, `apple2.prodos.140` |
| Codage FM | « codage FM : la calibration ne mesure que le codage MFM, et la précompensation de gw n'agit pas de la même façon en FM ; l'image est écrite sans précompensation » | `acorn.dfs.ss`, `atari.90`, `thomson.1s80` |
| Codage propre au système | « codage propre au système (M2FM, Data General) : la calibration ne mesure que le codage MFM ; l'image est écrite sans précompensation » | `dec.rx02`, `datageneral.2f`, `hp.mmfm.9885` |
| Secteurs durs en FM | « disquette à secteurs durs en codage FM : calibration non prise en charge ; l'image est écrite sans précompensation » | `northstar.fm.ss`, `northstar.fm.ds` |
| Secteurs durs en MFM | « disquette à secteurs durs : calibration non prise en charge » | `micropolis.48tpi.ds`, `northstar.mfm.ds` |
| Très haute densité : débit de 900 kbit/s et plus, ou nom en `.2880` ou `.ed` | « très haute densité (ED) : cellule de 500 ns, trop courte pour l'analyse de la calibration (900 à 1 100 ns en haute densité) » | `ibm.2880`, `commodore.cmd.fd4000.ed` |
| Haute densité à 360 tr/min | « disquette 5,25 pouces haute densité à 360 tr/min : calibration pas encore validée sur un lecteur réel (lecteur 5,25 pouces haute densité nécessaire) » | `ibm.1200`, `pc98.2hd`, `luxor.1000.data` |
| Haute densité à une autre vitesse que 300 tr/min | « format haute densité à … tr/min : la calibration haute densité suppose un lecteur à 300 tr/min » | aucun format de la table |
| Double densité à une autre vitesse que 300 tr/min | « format à … tr/min en double densité : aucune famille de calibration à cette vitesse » | `pc98.2dd` |
| Piste brute d'une autre cellule que 2 µs, hors haute densité | « cellule de … ns, hors des plages mesurables (900 à 1 100 ns en haute densité, 1 700 à 2 300 ns en double densité) » | `raw.125` |

Avec le profil « Manuel » et la case « Précompensation (--precomp) : » cochée, « Calibrer » affiche ces raisons sans la fin « ; l'image est écrite sans précompensation » : le champ est transmis tel quel. La carte de l'Accueil donne toujours la raison complète.

Un format est haute densité s'il suit la règle 1 de la [détection](#détection-de-la-haute-densité), ou si son débit atteint 450 kbit/s. Les formats haute densité qui passent ces règles, MFM à 1 µs par cellule et à 300 tr/min, sont calibrés dans la famille Haute densité 1 us : ce sont `amiga.amigados_hd`, `ibm.1440`, `ibm.1680`, `ibm.dmf`, `acorn.adfs.1600`, `akai.1600`, `ensoniq.1600`, `gem.1600`, `commodore.cmd.fd2000.hd`, les quatre `mm1.os9.80dshd_…`, `pc98.2hs` et `raw.500`. Leur motif compte 200 000 cellules par piste, et 202 688 pour `amiga.amigados_hd`. La fenêtre de la carte leur ajoute une note : il faut une disquette HD, avec son trou de densité, et un lecteur haute densité, et les réglages de cette calibration sont provisoires.

Les autres formats sont calibrés dans la famille Standard 2 us, avec un motif de 100 000 cellules par piste, soit 2 µs par cellule, et de 101 344 cellules pour `amiga.amigados`. La fenêtre de la carte ajoute des notes pour quatre cas :

- **Débit de 260 ou 261 kbit/s** : `atari.130`, `atarist.440` et `atarist.880`. Ces formats sont calibrés et écrits avec la courbe Standard 2 us, mesurée à 2 µs par cellule ; la note donne l'écart de densité, 4 % ou 4,4 %.
- **Piste 0 en FM, les autres en MFM** : `tsc.flex.dsdd`, `tsc.flex.ssdd` et `olivetti.m20`. La piste 0 n'est pas mesurée, et la courbe s'y applique telle quelle. Le contrôle de toutes les pistes est désactivé pour ces formats.
- **Simple face** : la calibration écrit aussi la face 1, il faut donc un lecteur double face.
- **Nombre de cylindres différent de 80** : celui de la définition de gw, 35 au moins pour la calibration.

Trois types d'image sans format gw complètent la liste de la carte : « Amiga longues pistes (IPF, HFE) », calibré dans la famille long track ; « Flux : SCP, RAW, KF, A2R, CTR » et « Géométrie libre : IMD, TD0, D88, MSA, DSK CPC », non calibrables. La carte en donne la raison : un flux est écrit tel quel sans format choisi, et, avec un format choisi, gw le décode et l'écrit avec la précompensation de sa famille ; une image à géométrie libre reçoit la courbe Standard 2 us (MFM), ou aucune précompensation pour un IMD ou un D88 en FM, dont le codage est lu dans l'en-tête.

**Format choisi non calibrable.** « Calibrer » refuse : « Calibration non prise en charge pour le format … : … ». Pour un format FM, GCR ou à codage propre, les écritures « Rapide » et « Soignée » de la page « Écrire » écrivent sans calibration ni précompensation : « Image … en codage … : pas de calibration (elle ne mesure que le MFM), écriture sans précompensation. » Pour les autres, ils écrivent sans calibration, avec le profil courant : « Format … non calibrable (…) : pas de calibration automatique, écriture avec le profil courant. » ; un format haute densité donne la ligne « Image haute densité (…) : pas de calibration automatique, écriture avec le profil courant. ». En profil « Auto (selon image) », le profil courant d'une image secteur qui n'est pas haute densité reste celui de la famille Standard 2 us, calibré s'il existe. Choisissez « Manuel » dans « Profil précomp. : » pour une autre valeur.

**Cylindres d'une image secteur.** Pour une image IMG, IMA, ST ou DSK sans géométrie, la calibration prend les cylindres de la définition du format gw choisi, 35 au moins : 40 pour `ibm.360`, 35 pour `epson.qx10.booter`, qui en a 15. Le journal l'indique, par exemple `Cylindres de test : 0,10,20,30,39 (40 cylindres d'après le format ibm.360)`, ou `Cylindres de test : … (35 cylindres pour le format epson.qx10.booter : 15 dans la définition de gw, 35 au moins pour la calibration)`. Sans format, elle en prend 80 : `Cylindres de test : 0,10,20,30,40,50,60,70,79 (80 cylindres par défaut, nombre non lisible dans l'image)`.

**Limites.**

- **Table de gw 1.23.** Un format ajouté depuis à gw, ou défini dans un fichier diskdefs, est absent de la table. La carte ne le propose pas, et les règles ci-dessus ne s'y appliquent pas : « Calibrer » l'accepte, sur 80 cylindres pour une image sans géométrie.
- **Simple face.** Un format simple face est calibré sur les deux faces : il faut un lecteur double face.
- **Atari à 260 et 261 kbit/s.** La courbe est mesurée à 2 µs par cellule, et non à la densité réelle du format.
- **40 pistes en double pas.** Une disquette 40 pistes écrite dans un lecteur 80 pistes en double pas (`step` du champ « Pistes : ») n'est pas prise en charge : la calibration n'applique pas ce double pas.
- **Haute densité.** Les réglages de sa calibration sont provisoires. La haute densité à 360 tr/min n'est pas calibrable, faute de validation sur un lecteur réel.
- **Une courbe par famille et par lecteur.** La courbe calibrée d'un lecteur sert à tous les formats de sa famille, pour ce lecteur seulement (voir [Courbes par lecteur](Précompensation-et-calibration#courbes-par-lecteur)). Calibrer un type de 40 cylindres remplace la courbe de 80 de ce lecteur ; l'écriture « Rapide » ou « Soignée » suivante d'une image de 80 cylindres recalibre alors le lecteur (voir [Précompensation et calibration](Précompensation-et-calibration#le-principe)).

### Protections à bits faibles

Certaines protections reposent sur des **bits faibles** : une zone de la piste se relit différemment à chaque tour. Ce que gw en écrit dépend de la source :

| Source | Ce que gw écrit |
|---|---|
| IPF, HFE v3, EDSK | Zone reproduite. Ces images décrivent leurs zones faibles (bibliothèque CAPS pour l'IPF, opcode `Rand` du HFE v3, secteur en plusieurs copies de l'EDSK). gw écrit chaque zone sans flux, une transition toutes les 32 cellules, et le lecteur la relit différemment à chaque tour. |
| Flux SCP ou KryoFlux | Zone figée. gw n'écrit que le premier tour : la zone ne change plus sur la copie, et la protection risque de ne pas fonctionner. La restauration en copie de flux a la même limite. |

**Détection.** L'application compare les tours d'une piste par blocs de 32 intervalles. Un bloc est instable s'il manque dans au moins deux autres tours. Une piste qui compte au moins 3 blocs instables consécutifs, avec au plus un quart de blocs instables, est dite **non reproductible** : bits faibles d'une protection probable, ou défaut localisé du support.

Cette détection a des limites. Elle ne porte que sur un flux lu ou enregistré sur plusieurs tours, et seulement sur les pistes à cellule estimée de 1 700 à 2 300 ns. À l'écriture d'une image, seuls les fichiers `.scp` sont analysés : un flux RAW, A2R ou CTR, une image IPF, HFE ou ADF n'est pas examiné, et un SCP d'un seul tour ne permet aucune détection.

**Dans l'onglet « Qualité & alignement ».** Une piste à zone instable est au moins À SURVEILLER, avec la mention « (zone instable) » : sur une disquette inconnue, la mesure ne distingue pas une protection d'un défaut. Des pistes touchées sur au moins trois cylindres consécutifs d'une même face désignent plutôt un défaut du support. Le détail est dans [Qualité et alignement](Qualité-et-alignement).

**Écriture d'une image SCP**, par « ÉCRIRE LA DISQUETTE », de l'onglet « Écriture » ou de la page « Écrire ». L'image est d'abord analysée en quelques secondes (« Analyse de l'image flux... » dans la barre d'état), et le résultat sert tant que le fichier ne change pas. Si des pistes changent d'un tour à l'autre, la fenêtre « Protection contre la copie » demande confirmation : cochez « La disquette du lecteur … n'est pas une disquette d'origine », puis cliquez sur « Écrire quand même » ; « Fermer » n'écrit rien. Les pistes déjà critiques ou illisibles dans l'image, jugées aux seuils Standard, sont signalées au journal sans question. Le contrôle après écriture relit ces deux sortes de pistes, mais ne les réécrit pas et ne les compte pas parmi les pistes saines. Il traite de même les pistes [déjà hors norme](Glossaire#piste-déjà-hors-norme), qui ont déjà plus de 2 erreurs par tour dans l'image, une protection Copylock par exemple : une écriture ratée sur ces pistes n'est donc pas détectée. Le détail est dans [Écriture](Écriture#image-scp-à-pistes-non-reproductibles).

**Zone instable relue sur la copie.** Le contrôle après écriture applique la même détection à la disquette écrite, lue sur 3 tours. Il juge chaque zone instable d'après ce que la source peut contenir :

| Source de la piste | Zone instable sur la copie |
|---|---|
| Source sans zone faible : image secteur (ADF, IMG, ST…), HFE v1 ou v2, piste stable d'un SCP analysé ; en restauration, piste stable de l'original en flux, ou toute piste en mode secteur | défaut de la copie : piste au moins À SURVEILLER, réécrite comme une piste faible |
| Source qui peut en porter : IPF, HFE v3, EDSK, flux RAW, KF, A2R ou CTR, SCP non analysable ; piste à courte zone instable ou à stabilité non mesurée dans la source | « NON JUGÉE (zone instable) » : ni réécrite ni comptée parmi les pistes saines |
| Piste non reproductible, déjà critique ou déjà hors norme dans le SCP ou dans l'original | ni réécrite ni comptée, même SAINE |

Le type d'un HFE ou d'un DSK se lit dans l'en-tête (`HXCHFEV3` pour un HFE v3, `EXTENDED CPC DSK` pour un EDSK). Un en-tête illisible fait traiter le fichier, par prudence, comme une source qui peut porter des zones faibles. Seule la zone instable échappe au jugement : une piste qui dépasse par ailleurs un seuil d'erreurs, de trous, de stabilité ou de jitter est réécrite comme d'habitude, sauf si elle est non reproductible, déjà critique ou déjà hors norme dans la source. Voir [Contrôle après écriture](Contrôle-après-écriture).

**Restauration.** En copie exacte du flux, l'original est lu sur 5 tours et analysé de la même façon. Ses pistes non reproductibles sont signalées à l'étape 2, puis listées sur la ligne `Instables` du rapport. Le contrôle ne les compte pas, et un verdict favorable devient « RESTAURATION RÉUSSIE (avec réserve : protection non reproductible) ». Il ne réécrit pas non plus les pistes déjà hors norme de l'original, Copylock par exemple, et ne les compte pas. « Écraser quand même » ne réécrit jamais un cylindre qui porte une piste non reproductible, déjà critique ou déjà hors norme : ces cylindres sont préservés (ligne `Préservés` du rapport), et l'écrasement est refusé si tous devaient l'être. En mode secteur, aucune analyse du flux n'a lieu : une protection à bits faibles n'est ni détectée ni recopiée, et la confirmation d'« Écraser quand même » prévient qu'une protection de la disquette insérée serait définitivement détruite. Des secteurs illisibles regroupés sur une ou deux pistes déclenchent toutefois un message de protection probable, qui conseille la copie exacte du flux. En détection automatique, une piste 0.0 ou 0.1 incomplète, ou une lecture secteur incomplète, mène d'office à la copie exacte du flux. Voir [Restaurer une disquette](Restaurer-une-disquette).

### Image secteur sans géométrie

Les fichiers `.img`, `.ima` et `.st`, et un `.dsk` qui ne commence ni par `MV - CPC` ni par `EXTENDED CPC DSK`, n'ont pas de géométrie. gw exige alors `--format`, sinon il répond `Sector image requires a disk format to be specified`. Les écritures « Rapide » et « Soignée » de la page « Écrire » refusent l'écriture, avant toute calibration, tant qu'aucun format n'est choisi. Le format n'est conservé que pour la même source : le même fichier, ou la même entrée de la même archive ZIP.

### Effacement avant l'écriture

En double densité, l'effacement haute fréquence vise exactement les pistes que gw va écrire : voir [L'effacement avant l'écriture](Écriture#leffacement-avant-lécriture). L'application part des pistes du format, choisi ou implicite (`amiga.amigados` pour un ADF), ou de `c=0-81:h=0-1` sans format. Elle n'en garde que les pistes présentes dans l'image, et celles que retiennent `c=` et `h=` dans « Pistes : ». Quand elle ne peut pas connaître ces pistes, l'écriture garde le pré-effacement de chaque piste, avec la ligne `Effacement avant l'écriture : pistes de l'image … inconnues, …`.

| Image double densité | Effacement avant l'écriture |
|---|---|
| ADF, IPF, HFE, SCP | haute fréquence, pistes lues dans le fichier |
| MSA (Atari ST), DSK et EDSK (Amstrad CPC) | haute fréquence, pistes lues dans l'en-tête |
| Autre image avec un format choisi dans « Format : » (IMG, IMA, ST…) | haute fréquence, pistes du format |
| Sans format choisi : IMD, TD0, D88, DMK, D64, D71, D81, flux RAW, A2R ou CTR | pré-effacement : pistes inconnues |
| Format absent de la table de gw 1.23 (fichier diskdefs) | pré-effacement : pistes inconnues |
| Flux SCP quand le module d'analyse manque | pré-effacement : densité inconnue |

- Une image haute densité garde toujours le pré-effacement, sans ligne au journal. Les options « Secteurs durs », « TG43 » et « Densel : » l'imposent à toute image.
- Un MSA de plus de 12 secteurs par piste, ou un DSK dont une piste dépasse 6 656 octets, garde aussi le pré-effacement : ses pistes sont celles d'une disquette haute densité. Le journal affiche alors la ligne des pistes inconnues, sauf si la taille du fichier suffit à reconnaître la haute densité.
- Les écritures « Rapide » et « Soignée » de la page « Écrire » remettent le format à `(auto)` pour toutes ces images, IMD, TD0, D88 ou D64 par exemple : elles y gardent donc le pré-effacement.
- Sans `c=` dans « Pistes : », les cylindres de l'image au-delà du format, ou au-delà du cylindre 81 sans format, ne sont pas effacés : gw ne les écrit pas.
- Les pistes absentes de l'image ne sont pas effacées en haute fréquence. Si « Effacer les pistes vides » est cochée, gw les efface en continu.

### Ce que chaque fonction vérifie

**Bouton « Calibrer »**. Il vérifie, dans cet ordre : module d'analyse de flux compilé, `gw.exe` présent, image choisie, image qui n'est pas un flux (`.scp`, `.raw`, `.kf`, `.a2r`, `.ctr`), image haute densité seulement si elle est calibrable, ni « Secteurs durs » ni « TG43 », pour un IPF ou un HFE, cellule de 900 à 1 100 ns ou de 1 700 à 2 300 ns, et format gw choisi calibrable (voir [Formats gw et calibration](#formats-gw-et-calibration)). Sans image, il répond « Choisissez d'abord l'image à écrire : elle fixe la famille (cellule) et le nombre de cylindres de la calibration. » Tout le reste est accepté. Le motif de test prend la densité de l'image pour un ADF, un IPF ou un HFE, et 2 µs par cellule pour les autres, 1 µs en haute densité. En test rapide, une image haute densité est refusée : « Calibration rapide non applicable à cette image : la haute densité n'a pas encore de calibration rapide : faites une calibration complète. » Le nombre de cylindres est lu dans un ADF, un IPF ou un HFE. Pour une autre image, c'est celui de la définition du format gw choisi, 35 au moins, sinon 80. Il est borné de 2 à 84. La carte « Calibrer le lecteur » applique les mêmes contrôles au type de disquette choisi.

**« Rapide » et « Soignée » (page « Écrire »)**

Ces deux cartes ont remplacé en 12.12 les boutons « Écriture rapide » et « Écriture lente » de la Bibliothèque, avec les mêmes règles. Au lancement, l'écriture règle d'abord l'onglet « Écriture » : `amiga.amigados` ou `amiga.amigados_hd` pour un ADF selon sa taille, format conservé pour une image secteur sans géométrie de la même source, `(auto)` pour toute autre image. Il vérifie ensuite, dans cet ordre :

1. Image secteur sans géométrie et sans format : fenêtre « Format requis », rien n'est écrit.
2. Flux `.scp`, `.raw`, `.kf`, `.a2r`, `.ctr` : écriture directe.
3. Image FM, GCR ou à codage propre, reconnue au format choisi, à l'extension ou à l'en-tête (voir [Codage de l'image](#codage-de-limage)) : écriture sans calibration, sans mesure de la disquette et sans précompensation : « Image … en codage … : pas de calibration (elle ne mesure que le MFM), écriture sans précompensation. »
4. Image haute densité : écriture sans calibration automatique. Une image calibrable reçoit la courbe de la famille Haute densité 1 us si elle existe, sinon le profil d'origine, et le journal dit lequel (voir [Précompensation et calibration](Précompensation-et-calibration#calibrer-en-haute-densité)). Une image non calibrable est écrite avec le profil courant : « Image haute densité (…) : pas de calibration automatique, écriture avec le profil courant. »
5. « Secteurs durs » ou « TG43 » cochés, format gw choisi non calibrable pour une autre raison, densité non établie, IPF ou HFE à cellule hors plage, module d'analyse indisponible : écriture sans calibration, avec une ligne de journal qui donne la raison. Pour un format non calibrable : « Format … non calibrable (…) : pas de calibration automatique, écriture avec le profil courant. » La densité n'est établie que pour un ADF, un IPF, un HFE ou une image avec un format choisi. Pour un IMD, TD0, D88, D64, MSA ou DSK CPC, l'écriture remet le format à `(auto)`.
6. Sinon, calibration si besoin, puis écriture. En écriture lente, une calibration par tête existante est suivie de la mesure de la disquette à écrire, si la case « Mesurer la disquette avant l'écriture lente (…) » est cochée. Par défaut, cette mesure se fait sur le contenu même de l'image, pour les images double densité MFM seulement : ADF, IPF, HFE, images secteur Amiga, PC et Atari ST avec leur format. Elle ne se fait ni en haute densité, ni pour une image flux, FM ou GCR, ni pour une image à une seule face : voir [Limites de la mesure sur l'image](Précompensation-et-calibration#limites-de-la-mesure-sur-limage).

Pour l'étape 6, « Rapide » cherche la calibration commune, « Soignée » la calibration par tête. Le lecteur est calibré si elle manque, si elle a été mesurée sur le contenu d'une image avant le motif de test, ou, par tête, si elle est antérieure à la calibration commune. Il l'est aussi si la courbe a plus de 4 cylindres de moins que l'image : une courbe de 40 cylindres, faite pour une image `ibm.360`, est refaite avant d'écrire un ADF de 80 cylindres. Une courbe plus longue que l'image est gardée. Une calibration d'un autre calcul compte comme manquante, sauf si vous l'avez conservée au démarrage. Une calibration existante non convergée, ou conservée d'un autre calcul, est utilisée telle quelle, avec un rappel au journal.

Avec « Test rapide : niveau et forme par disquette », une calibration existante n'est pas refaite : son niveau, et sa forme si elle diffère, sont mesurés sur la disquette à écrire. Une image hors du domaine de la référence est écrite avec la courbe du lecteur, sans mesure du niveau, sauf si la référence a plus de 4 cylindres de moins que l'image : l'écriture est alors refusée. Sans référence utilisable (aucune calibration complète de la famille, autre lecteur, référence trop courte…), l'écriture est refusée : rien n'est écrit ni calibré, et l'application propose d'afficher la carte « Calibrer le lecteur » de l'Accueil. L'avertissement, la fenêtre de décision et le test rapide sont décrits dans [Précompensation et calibration](Précompensation-et-calibration).

Le bouton « ÉCRIRE LA DISQUETTE » de l'onglet « Écriture » ne fait jamais de calibration complète. Il n'applique ces vérifications que pour décider de la mesure de la disquette : avant une écriture lente avec la case de la mesure, et avant toute écriture, rapide ou lente, au « Test rapide », qui refuse alors l'écriture sans référence utilisable, comme la page « Écrire ». Une image écartée par l'une des étapes 1 à 5 est écrite sans mesure (voir [La mesure de la disquette avant l'écriture](Écriture-lente#la-mesure-de-la-disquette-avant-lécriture)). Seul le contrôle des pistes, s'il est coché, suit les règles ci-dessous.

**Contrôle de toutes les pistes**

Il est désactivé, avec « Contrôle de toutes les pistes non applicable (…) : l'analyse de flux est calibrée pour le MFM double densité. Écriture sans contrôle. », pour ces raisons, dans cet ordre : secteurs durs, TG43, haute densité (règles 1 à 5), image ou format GCR (`format GCR …`, `image GCR …`), image ou format FM (`format FM …`, `image FM …`), piste 0 en FM (`piste 0 en FM, format …`), extension `.g64`, `.nib` ou `.woz`, flux SCP haute densité (voir [Codage de l'image](#codage-de-limage)). Pour une image FM, GCR ou à piste 0 en FM, les critères du MFM jugeraient ces pistes à tort ; jusqu'à la 12.9, une image FM reconnue à son extension ou à son en-tête n'était pas bloquée. Sans module d'analyse, il est ignoré : « Contrôle après écriture : module d'analyse SCP indisponible, contrôle ignoré. »

Au premier contrôle d'au moins 20 pistes, si plus de la moitié sont faibles, aucune réécriture n'est lancée (« Plus de la moitié des pistes sont faibles (…) : … »). Ce garde-fou couvre les cas non détectés : lecteur 8 pouces sans TG43, IPF non MFM, HFE dont l'en-tête ne donne pas le codage, flux SCP en GCR ou en FM. Il utilise les seuils de jitter Standard, quel que soit le [réglage du jitter](Glossaire#réglage-du-jitter).

**Restauration**

Elle refuse de démarrer si une opération est en cours, si `gw.exe` est introuvable, si le module d'analyse n'est pas compilé, ou si « Secteurs durs » ou « TG43 » est coché. Les options « Face B flippy (--reverse) », « Densel : » et « Fake index : » de l'onglet « Écriture » s'appliquent à ses lectures et écritures, détection du format comprise, de même que `step`, `hswap`, `h0.off` et `h1.off` du champ « Pistes : ».

En mode secteur, une courbe qui a plus de 4 cylindres de moins que l'original est signalée à l'étape « Calibrer le lecteur si nécessaire », sans recalibration : « courbe de … cylindres pour une image de … ». Avec un format haute densité, les étapes « Calibrer le lecteur si nécessaire » et « Contrôler toutes les pistes » sont non applicables. La copie reçoit la courbe haute densité si le format est calibrable et qu'elle existe, sinon le profil d'origine ; elle est vérifiée par gw, puis comparée à l'original. En copie exacte du flux, l'original est lu sans format en `.scp` de 5 tours. La calibration et la comparaison sont alors non applicables, la copie ne reçoit ni précompensation ni vérification gw, et la destination est sondée par l'[empreinte](Glossaire#empreinte-dune-piste) d'une piste, si une piste de l'original s'y prête. Comme la recherche des zones instables, l'empreinte ne retient qu'une piste à cellule estimée de 1 700 à 2 300 ns. L'étape 2 juge chaque piste aux critères du MFM double densité. Elle s'arrête sur un flux haute densité, si aucune piste n'est saine ou si plus de la moitié sont critiques : une disquette GCR, jugée comme du MFM, peut ainsi arrêter la restauration avec « lecture sans données exploitables : … ». Le déroulement complet est dans [Restaurer une disquette](Restaurer-une-disquette).

**Comparaison**

Par défaut, « (détection automatique) » déduit le format de la référence : ADF par sa taille, ST, IMG et IMA par leur secteur de démarrage ou leur taille, IPF, SCP et HFE par un décodage de leurs pistes 0.0 et 0.1. Une autre extension, ou une référence non reconnue, demande de choisir le format. Tout format de gw peut aussi être choisi ou saisi. La référence est convertie par `gw convert --format=<format>`, ou copiée si elle a déjà l'extension du fichier décodé (`.adf` pour `amiga.*`, `.st` pour `atarist.*`, `.img` pour les autres). Les lectures de la disquette reprennent les options de lecteur de l'onglet « Écriture ». Les secteurs en écart sont regroupés par piste d'après la géométrie du format ; pour un format inconnu, la liste donne au plus 40 numéros de secteur logique. Des secteurs illisibles des deux côtés ne sont pas comptés comme identiques : le résultat devient « IDENTIQUE SUR LES SECTEURS LUS ».

**Bibliothèque**

- **IPF** : le bloc INFO, en tête du fichier, donne la structure (publication SPS, IPF utilisateur de disk-analyse, encodeur inconnu), la plate-forme et la date. Un bloc INFO au CRC faux signale un fichier altéré ou incomplet. Une structure SPS est un indice d'origine, pas une preuve.
- **ADF** : le bloc de démarrage et le bloc racine donnent le type de système de fichiers, le nom du volume et « amorçable » ; un bloc de démarrage non-DOS désigne un chargeur propre, souvent protégé.
- **Archives ZIP** : entrées lues à la volée ; empreintes lues dans le répertoire central, sans décompression. Les archives ZIP64 ne sont pas prises en charge par l'identification. Une image extraite pour l'écriture est contrôlée contre la taille et le CRC-32 de l'archive.
- **Liste de référence** : Logiqx XML ou clrmamepro ; aucune liste n'est fournie. Voir [Rubriques et pages](Autres-onglets#la-liste-de-référence).

**Lecture / Dump**

- Sortie `.scp` ou `.raw` avec un format : sans « Flux brut (--raw) », gw enregistre un flux reconstitué à partir des secteurs décodés, sans conserver telles quelles les pistes protégées ou illisibles. L'application ne coche jamais cette case d'elle-même.
- Sortie `.adf`, `.img`, `.ima`, `.st` ou `.dsk` : `--raw` est ignoré, car gw le refuse pour une image secteur. Sans format, gw prend `amiga.amigados` pour un `.adf` et refuse un `.img`, `.ima` ou `.st`.
- Sortie `.raw` (KryoFlux) : nom de la forme `nom00.0.raw`, un fichier par piste.
- gw ne sait pas créer d'image IPF, CTR, A2R, D88, DCP, DIM, DMK, FDI, NFD ni TD0 (`Cannot create ... image files`).

Dans la page « Conversion », le format est nécessaire pour passer d'un flux à une image secteur. Le détail est dans [Rubriques et pages](Autres-onglets).

**Onglet « Qualité & alignement »**

Il ne vérifie pas le format, mais il exige le module d'analyse (« Le module d'analyse SCP n'a pas pu être compilé (Add-Type). »). L'analyse estime la cellule à partir des intervalles de 3 à 5 µs, ceux de 2 cellules en double densité ; s'il y en a moins de 50, la piste est ILLISIBLE. Ces critères supposent une cellule de 1,5 à 2,5 µs : sur une disquette haute densité, dont les intervalles de 2 cellules durent 2 µs, ou sur une disquette GCR, le résultat n'a pas de sens. Le détail de la mesure est dans [Qualité et alignement](Qualité-et-alignement).

### Formats de la liste « Format : »

| Format | Disquette | Pour l'application |
|---|---|---|
| `amiga.amigados` | Amiga, 80 cylindres × 2 têtes × 11 secteurs | MFM double densité |
| `amiga.amigados_hd` | Amiga, 22 secteurs par piste | haute densité, calibrable (Haute densité 1 us) |
| `atarist.720`, `atarist.800`, `atarist.880` | Atari ST, 9, 10 ou 11 secteurs par piste | MFM double densité ; `atarist.880`, à 261 kbit/s, est calibré à 2 µs par cellule |
| `ibm.360` | PC 5,25", 40 cylindres × 2 têtes × 9 secteurs | MFM double densité, calibré sur 40 cylindres |
| `ibm.720` | PC 3,5", 80 cylindres × 2 têtes × 9 secteurs, 250 kbit/s | MFM double densité |
| `ibm.1440` | PC 3,5", 80 cylindres × 2 têtes × 18 secteurs, 500 kbit/s | haute densité, calibrable (Haute densité 1 us) |
| `ibm.scan` | PC : gw cherche lui-même les secteurs IBM de chaque piste | toujours traité comme double densité ; non calibrable (format de balayage) |
| `commodore.1541` | Commodore 64, 40 cylindres, une face, cellule de 3,25 à 4 µs | GCR, écrit sans précompensation |
| `mac.800` | Macintosh 800 Ko | GCR, écrit sans précompensation |
| `raw.250` | piste brute, cellule de 2 µs | double densité |
| `raw.500` | piste brute, cellule de 1 µs | haute densité, calibrable (Haute densité 1 us) |
