# Écriture lente

## En bref

Une disquette a deux faces, écrites chacune par sa propre tête : la tête 0 et la tête 1. Les deux têtes d'un même lecteur ne se comportent pas toujours exactement pareil.

L'écriture lente écrit d'abord toute la face 0, puis toute la face 1, chacune avec sa propre précompensation, une petite correction de synchronisation mesurée pour ton lecteur. Elle relit ensuite tout le disque et réécrit les pistes faibles. C'est plus long, mais c'est le mode le plus sûr. C'est aussi celui qu'utilise la [restauration](Restaurer-une-disquette).

Pour les mots techniques, voir le [Glossaire](Glossaire).

## Rapide ou lente : que choisir ?

| Ta situation | Choix | Pourquoi |
|---|---|---|
| Tu débutes, ou tu hésites | « Écriture lente » | Le mode le plus sûr. Son seul inconvénient est la durée. |
| Disquette à conserver (jeu, disquette système) | « Écriture lente » | Chaque piste est relue après l'écriture, et les pistes faibles sont réécrites. |
| Les retries ou les pistes faibles touchent surtout une face (par exemple seulement des pistes en `.1` : `12.1`, `41.1`...) | « Écriture lente » | Chaque tête reçoit sa propre précompensation, calibrée pour elle. |
| Lecteur et disquettes en bon état, tu veux aller plus vite | « Écriture rapide » | Un seul passage sur le disque. gw vérifie quand même chaque piste. |
| Image haute densité (ADF HD, `ibm.1440`...) ou GCR (`commodore.1541`, `mac.800`, D64...) | « Écriture rapide » | Ni la calibration automatique ni le contrôle de toutes les pistes ne s'y appliquent : l'écriture lente n'ajouterait qu'un second passage. |
| Flux SCP ou RAW, par exemple d'une disquette protégée | Au choix | gw n'applique pas la précompensation à un flux : séparer les têtes n'apporte rien sur ce point. L'écriture lente garde le contrôle de toutes les pistes, mais une protection à bits faibles restera signalée faible. |
| Copier une disquette d'origine sur une vierge | Onglet « Restauration » | Il lit l'original, puis l'écrit en écriture lente avec des règles encore plus strictes. Voir [Restaurer une disquette](Restaurer-une-disquette). |
| Tu viens de changer de lecteur | Recalibrer d'abord | Les calibrations ne reconnaissent pas le lecteur physique. Voir « Si ça ne marche pas ». |

Les limites par format sont détaillées dans [Formats et limites](Formats-et-limites).

## Pas à pas

### Depuis la Bibliothèque (le plus simple)

1. Dans l'onglet « Bibliothèque », sélectionne l'image dans l'arborescence.
2. Insère la disquette à écrire. Son contenu sera remplacé.
3. Clique « Écriture lente ». L'application règle tout l'onglet Écriture pour toi et l'affiche.
4. Si aucune calibration par tête n'existe encore pour ce type d'image, la fenêtre « Calibration precomp » demande confirmation. Clique « OK » : la même disquette reçoit d'abord le motif de test de la calibration, puis l'image. Tu n'as pas besoin d'une seconde disquette.
5. Attends la fin. L'onglet « Qualité & alignement » s'ouvre avec le verdict du contrôle, par exemple « CONTRÔLE APRÈS ÉCRITURE : 160/160 pistes saines ».

### Depuis l'onglet Écriture

1. Choisis l'image dans « Image : ».
2. Coche « Écriture lente ». La case « Précompensation (--precomp) : » devient « Précomp. tête 0 (--precomp) : », et le champ « Précomp. tête 1 (--precomp) : » s'active juste en dessous.
3. Avec le profil « Auto (selon image) », les deux champs se remplissent seuls : avec les courbes calibrées par tête si elles existent, sinon avec le même profil pour les deux têtes. Le texte gris à droite du bouton « ÉCRIRE LA DISQUETTE » dit lequel des deux.
4. Si tu veux des profils par tête et qu'il n'y en a pas, lance d'abord « Calibrer » avec « Écriture lente » cochée.
5. Clique « ÉCRIRE LA DISQUETTE ». Ce bouton ne calibre jamais tout seul.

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
Écriture : aucune piste n'a nécessité de retry.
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
Écriture : aucune piste n'a nécessité de retry.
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

Et dans la sortie de gw :

- `Writing c=0-79:h=0` : gw confirme qu'il n'écrit que la tête 0, sur les cylindres 0 à 79 du format. La seconde commande annonce `h=1`.
- `Precomp MFM, 0-:70ns, 40-:100ns, 65-:140ns` : le profil compris par gw, palier par palier.
- Les pistes défilent en `T<cylindre>.<tête>` : `T0.0`, `T1.0`... `T79.0` pour la première commande, puis `T0.1`... `T79.1` pour la seconde. Le disque est donc parcouru deux fois.
- `All tracks verified` : toutes les pistes de cette commande ont été relues et reconnues par gw.
- `code retour : 0` : la commande s'est terminée sans erreur. Si la première échoue, la seconde n'est pas lancée.

Vient ensuite le contrôle : les 160 pistes (80 cylindres × 2 têtes) sont relues en une fois, trois tours chacune, puis classées saines, à surveiller ou critiques. Le verdict s'affiche dans l'onglet « Qualité & alignement ». Voir [Contrôle après écriture](Contrôle-après-écriture).

### Si une piste est faible au contrôle

Une piste faible est réécrite seule, par la commande de sa tête, avec la précompensation de cette tête. Par exemple, pour la piste 41 de la tête 1 :

```
Réécriture des pistes faibles, passe 1/3 : 41.1
>>> gw write --drive=A --pre-erase --erase-empty --retries=10 --format=amiga.amigados --precomp 0=70:40=100:65=140 --tracks=c=41:h=1 "D:\Amiga\Workbench 1.3.adf"
…
>>> gw read --drive=A --revs=3 --tracks=c=41:h=1 "…\GreaseweazleGUI\check-r1-0.scp"
```

`passe 1/3` : première des 3 « Passes de réécriture » autorisées. `--tracks=c=41:h=1` vise exactement cette piste. La relecture qui suit remesure cette seule piste.

### Première écriture lente depuis la Bibliothèque

Même image, cette fois avec le bouton « Écriture lente » de la Bibliothèque, sans calibration existante. Le journal commence ainsi :

```
Image sélectionnée : D:\Amiga\Workbench 1.3.adf
Écriture lente : image entière, profil Auto, pré-effacement, effacement des pistes vides, vérification gw, 10 retries, tête 0 puis tête 1, contrôle de toutes les pistes, 3 passes de réécriture.
Aucune calibration par tête pour la famille Standard 2 us : calibration automatique, puis écriture.
```

- La deuxième ligne liste les réglages posés dans l'onglet Écriture. « 10 retries » correspond au champ « Essais : ».
- La troisième dit pourquoi une calibration est nécessaire. « Standard 2 us » est la famille de l'image : celle des disquettes double densité dont la cellule, la durée d'un bit, est d'environ 2 µs. Un ADF en fait toujours partie.

La fenêtre « Calibration precomp » s'ouvre alors. Elle commence par « Calibration automatique avant l'écriture : la disquette insérée reçoit d'abord le motif de test, puis l'image. » Elle indique ensuite le lecteur et le mode (« test standard, un cylindre sur 10, une courbe par tête (écriture lente) »), les cylindres de test (`0,10,20,30,40,50,60,70,79`, deux faces, écrasés à chaque passe), une durée estimée et le nombre de passes. Clique « OK ».

Pendant la calibration, une barre de progression et le texte « Calibration : passe … » donnent la passe en cours et le temps restant estimé. Il faut compter quelques minutes en test standard. À la fin, le journal affiche le profil obtenu pour chaque tête, préfixé par `[tête 0]` ou `[tête 1]`, puis :

```
Profils par tête enregistrés dans la configuration et appliqués par le mode Auto en écriture lente à toute image Standard 2 us.
Calibration terminée : écriture de l'image avec le profil obtenu.
```

L'écriture enchaîne comme dans le premier exemple, mais chaque commande reçoit le profil calibré de sa tête. Les fois suivantes, pour toute image de la même famille, le bouton écrit directement, sans recalibrer.

## Si ça ne marche pas

- **« Écriture lente : le champ Pistes ne sélectionne ni la tête 0 ni la tête 1. »** : le champ « Pistes : » contient par exemple `h=2`. Vide-le, ou corrige `h=`.
- **« Écriture lente : nombre de faces de l'image inconnu (...) »** : pour une image IMG, ST, D64..., l'application ne sait pas si elle a une ou deux faces. Indique `h=0-1` (deux faces) ou `h=0` (une face) dans « Pistes : », ou décoche « Effacer les pistes vides ». Le bouton « Écriture lente » de la Bibliothèque la décoche tout seul dans ce cas.
- **« Écriture annulée : la calibration n'a pas été lancée. »** : tu as refusé la calibration. Rien n'a été écrit. Une calibration interrompue, ou sans mesure exploitable, annule aussi l'écriture.
- **La calibration s'arrête sur « le décalage ne varie pas avec la précompensation écrite, cette face n'a pas été écrite (tête ou circuit d'écriture défaillant ?) »** : une tête n'écrit pas. Rien n'est enregistré. Essaie une autre disquette ; si le message revient, la tête ou le lecteur est en cause.
- **Tu as changé de lecteur** : la calibration note la lettre du lecteur, mais ne peut pas reconnaître le lecteur physique. Coche « Écriture lente », puis clique « Calibrer » dans l'onglet Écriture pour recalibrer chaque tête.
- **Des pistes restent faibles après les 3 passes** : voir [Contrôle après écriture](Contrôle-après-écriture).

Autres cas : [Dépannage](Dépannage).

## Détails techniques

### Pourquoi deux commandes

gw n'applique `--precomp` que par cylindre : dans une même commande, les deux faces d'un cylindre reçoivent la même valeur. Écrire chaque tête par sa propre commande `gw write` est le seul moyen de donner à chaque tête sa propre précompensation. Le disque est balayé deux fois, d'où la durée.

### Règles

- Un champ de précompensation vide écrit la tête correspondante sans `--precomp`. La case placée devant le premier champ s'intitule « Précomp. tête 0 (--precomp) : » en écriture lente, mais elle vaut pour les deux têtes : décochée, aucune tête ne reçoit `--precomp`. Pour retirer la précompensation d'une seule tête, vide son champ en profil « Manuel », pour qu'il ne soit pas rempli de nouveau.
- Le champ « Pistes : » est respecté : `c=0-9:h=1` n'écrit que la tête 1. Les éléments `step`, `h0.off`, `h1.off` et `hswap` sont conservés dans les deux commandes. Un champ qui ne retient ni la tête 0 ni la tête 1, comme `h=2`, est refusé.
- Avec `hswap`, la tête logique 0 est écrite par la tête physique 1. Chaque tête logique reçoit donc le profil de la tête physique qui l'écrit : les champs « Précomp. tête 0 » et « Précomp. tête 1 » correspondent aux têtes physiques, celles que mesure la calibration.
- Sans `c=` dans le champ « Pistes : », gw garde ses cylindres par défaut, ceux du format, ou `c=0-81` sans format, comme pour une écriture normale.
- Sans `h=` dans le champ « Pistes : », les têtes écrites sont celles de l'image quand elle les déclare : IPF, HFE et ADF. Pour une image à une seule face, seule la tête de cette face est écrite, et le journal l'annonce (`Écriture lente : image à une seule face, seule la tête 0 est écrite.`). Pour les autres images (IMG, ST, D64...), le nombre de faces dépend du format : si « Effacer les pistes vides » est coché, l'écriture est refusée tant que `h=0-1` ou `h=0` n'est pas indiqué. Sinon gw effacerait toute la tête 1 d'un format simple face, par exemple la face B d'une disquette flippy.
- Si la commande de la tête 0 échoue ou reste incomplète, par exemple sur une disquette protégée en écriture, celle de la tête 1 n'est pas lancée.
- Avec « Contrôler toutes les pistes », le contrôle relit les pistes écrites par les deux commandes, et cumule leurs retries. Les réécritures de pistes faibles se font aussi tête par tête, chacune avec sa précompensation. Voir [Contrôle après écriture](Contrôle-après-écriture).

### Ce que règlent les boutons de la Bibliothèque

- **Réglages posés** : image entière, profil « Auto (selon image) », pré-effacement, effacement des pistes vides, vérification gw, 10 essais, précompensation transmise. « Écriture lente » : tête 0 puis tête 1, contrôle de toutes les pistes, 3 passes de réécriture. « Écriture rapide » : une commande pour les deux têtes, sans contrôle complet des pistes.
- **Options conservées** : les options de lecteur de l'onglet Écriture (flippy, densel, fake index, diskdefs, secteurs durs, TG43) décrivent le matériel et sont gardées, comme les éléments `step`, `h0.off`, `h1.off` et `hswap` du champ « Pistes : » ; seuls `c=` et `h=` sont retirés, puisque l'image est écrite entière. Le journal l'annonce : `Champ Pistes : éléments de lecteur conservés (...)`. Les relectures de calibration reprennent les options flippy, densel et fake index.
- **Calibration automatique** : « Écriture lente » calibre chaque tête quand la calibration par tête de la famille de l'image est absente, a été mesurée sur le contenu d'une image avant l'arrivée du motif de test, ou est antérieure à une calibration commune. « Écriture rapide » calibre de la même façon la courbe commune, si elle est absente ou mesurée sur le contenu d'une image. La calibration demande toujours confirmation et utilise le test choisi dans « Calibration précomp : ». La refuser, l'interrompre, ou une calibration sans mesure exploitable, annule l'écriture.
- **Faces inconnues** : si le nombre de faces de l'image est inconnu (IMG, ST, IMD, D64, SCP...), les deux boutons décochent « Effacer les pistes vides » : gw n'écrit alors que les pistes présentes dans l'image. Journal : `Nombre de faces de l'image inconnu : effacement des pistes vides désactivé (seules les pistes présentes dans l'image sont écrites).`
- **Image à une seule face** (IPF ou HFE qui le déclarent ; un ADF a toujours deux faces) : « Écriture rapide » place `h=0` ou `h=1` dans « Pistes : » ; « Écriture lente » n'écrit déjà que les faces de l'image.
- **Format** : un ADF est écrit en `amiga.amigados`, ou en `amiga.amigados_hd` pour un ADF haute densité, reconnu à sa taille. Une image secteur brute, IMG, IMA, ST ou DSK sans signature CPC, n'a pas de géométrie : gw exige son format. Le bouton la refuse avant toute calibration (fenêtre « Format requis ») tant qu'aucun format n'a été choisi pour elle dans l'onglet Écriture, où elle est déjà sélectionnée : choisis le format, puis clique de nouveau sur le bouton. Ce format n'est conservé que pour la même source : deux archives ZIP contenant un fichier de même nom ne le partagent pas. Les autres images (IMD, TD0, D88, D64, MSA, DSK CPC...) repassent en `(auto)` : gw déduit le format.
- **Écriture directe, sans calibration automatique** : flux SCP ou RAW ; image haute densité ; image dont la densité n'est pas établie, c'est-à-dire toute image autre qu'un ADF, un IPF, un HFE ou une image secteur brute avec un format choisi non GCR ; IPF ou HFE dont la cellule sort de 1 700 à 2 300 ns, plage que la calibration sait mesurer (HFE converti d'une image C64, par exemple) ; « Secteurs durs » ou « TG43 » cochés ; module d'analyse de flux indisponible. Le journal en donne la raison, par exemple `Image haute densité (...) : pas de calibration automatique, écriture avec le profil courant.` Liste complète et détail des critères : [Formats et limites](Formats-et-limites).

### Calibration par tête

Lancée avec « Écriture lente » cochée, la calibration mesure chaque tête séparément :

- Les trois passes de mesure restent communes, la même valeur étant écrite sur les deux faces, mais le décalage de pic est analysé face par face. Chaque tête obtient sa valeur interpolée et son incertitude par cylindre testé, puis sa courbe. La passe d'encadrement, si elle a lieu, écrit chaque tête avec ses propres valeurs.
- La passe de vérification écrit la tête 0 puis la tête 1, chacune avec son profil (`Calibration : passe de vérification 1/2, tête 0 puis tête 1, profils … et …`). Chaque courbe est corrigée d'après sa propre mesure. Une nouvelle passe revérifie les deux têtes si l'une a changé.
- Les deux courbes sont enregistrées pour la famille de l'image, sans toucher au profil commun. Le profil Auto les applique en écriture lente, tant qu'aucune calibration commune plus récente n'a été faite. Après un changement de lecteur suivi d'une calibration commune, l'écriture lente reprend le profil commun pour les deux têtes, et le texte gris à droite du bouton l'indique (`écriture lente : courbes par tête antérieures au profil commun, profil commun pour les deux têtes`).
- Une tête illisible, ou une tête dont le décalage ne suit pas la précompensation écrite, signe d'une tête ou d'un circuit d'écriture défaillant, interrompt la calibration sans rien enregistrer. Le motif de test ayant toujours deux faces, une image simple face peut servir à calibrer les deux têtes.
- Les calibrations ne sont pas liées à un lecteur physique : la courbe note la lettre du lecteur, mais aucun lecteur de disquette n'expose d'identifiant lisible. Après un changement de lecteur, recalibrer avec « Écriture lente » cochée.
- La restauration recalibre chaque tête en test fin quand les courbes par tête manquent, ont été mesurées sur le contenu d'une image, sont antérieures à une calibration commune, ont été mesurées sur un autre lecteur (autre lettre), ou n'ont pas convergé. Elle écrit avec 20 essais par piste et 5 passes de réécriture au plus. Voir [Restaurer une disquette](Restaurer-une-disquette).

Le principe de la calibration est détaillé dans [Précompensation et calibration](Précompensation-et-calibration).

### Courbe par tête

Quand « Écriture lente » est cochée et que les courbes par tête de la famille sont à jour, le bouton « Courbe » affiche les deux courbes, tête 0 en bleu et tête 1 en orange, avec le tableau des valeurs de chacune. Sinon, il affiche la courbe commune, s'il en existe une.

![Courbe par tête, données de simulation](images/courbe-par-tete.png)

*Exemple issu d'une calibration simulée : têtes identiques sauf un écart local de 10 ns sur la tête 0 au cylindre 40, en test standard.*
