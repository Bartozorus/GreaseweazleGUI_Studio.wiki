# Autres onglets

## En bref

Cette page présente les onglets qui n'ont pas de page à eux :
- « Bibliothèque » : retrouver une image disque dans tes dossiers, archives ZIP comprises, et l'écrire sur une disquette en un clic ;
- « Lecture / Dump » : sauvegarder une disquette dans un fichier ;
- les onglets du mode expert, « Conversion », « Comparaison », « Outils », « Délais » et « Commande libre », décrits dans la section « Mode expert » plus bas.

Le bouton « Aide » du bandeau, ou la touche F1, ouvre cette page depuis chacun de ces onglets. Les autres onglets ont leur page : [Restaurer une disquette](Restaurer-une-disquette), [Écriture](Écriture), [Qualité et alignement](Qualité-et-alignement). Les mots techniques sont définis dans le [Glossaire](Glossaire).

## Bibliothèque

### En bref

La bibliothèque affiche le contenu d'un dossier d'images disque, que tu choisis une fois pour toutes : la « racine ». Elle ouvre les archives ZIP sans les extraire, cherche un nom au fil de la frappe, et écrit l'image choisie avec les bons réglages grâce aux boutons « Écriture rapide » et « Écriture lente ». La carte « Écrire une image sur une disquette » de l'onglet « Accueil » mène ici.

### Pas à pas

1. Ouvre l'onglet « Bibliothèque », ou clique la carte « Écrire une image sur une disquette » de l'onglet « Accueil ».
2. À droite du champ « Racine : », clique le bouton dossier (infobulle « Choisir le dossier racine ») et choisis le dossier qui contient tes images, par exemple `D:\Amiga`. L'arborescence s'affiche, et le compteur indique « N élément(s) ». La première fois, l'application construit un index du dossier en arrière-plan ; le journal affiche « Bibliothèque : indexation de D:\Amiga en arrière-plan... ». Le bouton voisin (infobulle « Actualiser l'arborescence ») recharge l'affichage.
3. Déplie les dossiers, ou tape un nom dans « Recherche : » (« Nom d'image à rechercher ») : une fois l'index construit, les résultats arrivent au fil de la frappe ; avant, appuie sur Entrée. Plusieurs mots sont tous exigés, par exemple `monkey 2 fr` (l'exemple de l'infobulle). Vide le champ pour revenir à l'arborescence.
4. Coche « Images seulement » pour masquer tout ce qui n'est pas une image disque. Les archives ZIP restent affichées : une fois dépliées, elles ne listent que leurs images, ou « (aucune image) ».
5. Clique une image. Le cadre de droite affiche son type, sa taille et son chemin, et les boutons « Écriture rapide » et « Écriture lente » deviennent actifs.
6. Insère la disquette de destination (tout son contenu sera remplacé), vérifie le « Lecteur » du bandeau, puis clique :
   - « Écriture lente » pour une copie soignée : la tête 0 puis la tête 1, chacune avec son réglage, puis le contrôle de toutes les pistes et la réécriture des pistes faibles, 3 passes au plus ;
   - « Écriture rapide » pour aller plus vite : une seule passe, les deux têtes ensemble, sans contrôle complet.
7. L'application bascule sur l'onglet « Écriture » pour que tu suives l'opération. Si le lecteur n'a pas encore été calibré pour ce type d'image, elle te propose d'abord une calibration : la disquette reçoit un motif de test, puis l'image. Voir [Écriture lente](Écriture-lente) et [Précompensation et calibration](Précompensation-et-calibration).

Pour un document rangé avec tes images (notice, scan de la boîte...), sélectionne-le puis clique « Ouvrir (application par défaut) ». « Ouvrir le dossier » ouvre l'Explorateur Windows sur le fichier sélectionné.

### Exemple : écrire le Workbench 1.3

Racine `D:\Amiga`, recherche `workbench`. Dans la liste apparaît `Workbench 1.3.adf  (880 Ko)`. Un clic dessus remplit le cadre de droite :

```
Image disquette (.adf)
Taille : 880 Ko
D:\Amiga\Workbench 1.3.adf
```

Un ADF de disquette Amiga double densité fait toujours 901 120 octets (80 cylindres × 2 têtes × 11 secteurs × 512 octets), affichés 880 Ko. Clic sur « Écriture lente » ; le journal écrit :

```
Image sélectionnée : D:\Amiga\Workbench 1.3.adf
Écriture lente : image entière, profil Auto, pré-effacement, effacement des pistes vides, vérification gw, 10 retries, tête 0 puis tête 1, contrôle de toutes les pistes, 3 passes de réécriture.
```

La première ligne confirme le fichier. La seconde résume les réglages appliqués dans l'onglet « Écriture » : l'image entière est écrite, la précompensation (une correction de l'écriture, voir le [Glossaire](Glossaire)) est choisie automatiquement, chaque piste est effacée avant d'être écrite, les pistes vides de l'image sont effacées aussi, gw relit chaque piste et la réécrit jusqu'à 10 fois si la relecture échoue, puis l'application contrôle toutes les pistes. La suite se passe dans l'onglet « Écriture » : voir [Écriture lente](Écriture-lente).

Si l'image est dans une archive, par exemple `Workbench.zip`, déplie l'archive et clique l'image : le cadre affiche « Dans l'archive : Workbench.zip », « Entrée : Workbench 1.3.adf », la taille et « Extrait dans un dossier temporaire avant usage. ». Au clic sur un bouton d'écriture, le journal ajoute « Extrait : Workbench 1.3.adf -> C:\Users\<toi>\AppData\Local\Temp\GreaseweazleGUI\Workbench 1.3.adf ».

### Si ça ne marche pas

- **Les boutons d'écriture restent grisés.** La sélection n'est pas une image : dossier, document, archive ZIP non dépliée ou « (aucune image) ».
- **Le compteur affiche « racine introuvable ».** Le dossier racine a été déplacé, renommé, ou le disque qui le contient est débranché.
- **Une image ajoutée récemment n'apparaît pas dans la recherche.** Clique « Réindexer » : l'index est reconstruit en arrière-plan.
- **Message « Format requis ».** Image secteur sans géométrie (IMG, IMA, ST, DSK) : gw doit connaître son format. Choisis-le dans « Format » de l'onglet « Écriture », où l'image est déjà sélectionnée, puis clique de nouveau le bouton de la bibliothèque.
- **« ZIP illisible (...) » dans le journal.** L'archive est endommagée ou n'est pas un vrai ZIP.

Autres cas : [Dépannage](Dépannage).

### Détails techniques

- **Index.** Un index persistant de la racine est construit en arrière-plan, un fichier par racine dans `%LOCALAPPDATA%\GreaseweazleGUI\index-*.tsv`, puis rechargé aux lancements suivants. « Réindexer » le reconstruit, à faire après l'ajout ou le déplacement de fichiers. Pendant la construction, le compteur affiche « indexation : N fichiers... », puis le journal « Bibliothèque : index construit, N fichiers en S s. » ; l'infobulle du compteur donne la date de construction.
- **Recherche.** Elle porte sur le chemin relatif à la racine, noms de dossiers compris, sans distinction de casse ; tous les mots sont exigés. Elle part 350 ms après la dernière frappe si l'index est prêt, ou tout de suite avec Entrée ou le bouton loupe (« Chercher ») ; lancée pendant l'indexation, elle s'affiche à la fin de celle-ci. Au plus 2 000 résultats sont affichés (« 2000 premiers sur N »). Si le module d'index (C#) n'a pas pu être compilé, la recherche ne part qu'avec Entrée ou la loupe, parcourt les dossiers à chaque fois, plus lentement, et cherche le texte saisi d'un seul bloc dans les noms de fichiers.
- **Archives ZIP.** Elles sont parcourues à la volée, sans extraction préalable. Une entrée n'est extraite dans `%TEMP%\GreaseweazleGUI` qu'au moment de l'utiliser, et ce dossier n'est pas vidé ensuite.
- **Filtre.** « Images seulement » masque les fichiers qui ne sont pas des images disque, à l'exception des archives ZIP.
- **Extensions reconnues comme images**, d'après la liste de `gw write --help` en 1.23 : a2r, adf, ads, adm, adl, ctr, d1m, d2m, d4m, d64, d71, d81, d88, dcp, dim, dmk, do, dsd, dsk, edsk, fd, fdi, hdm, hfe, ima, img, imd, ipf, mgt, msa, nfd, nsi, po, raw, sf7, scp, ssd, st, td0, xdf.
- **Documents associés.** Les fichiers txt, pdf, jpg, jpeg, png, gif, nfo et md s'ouvrent dans l'application par défaut de Windows.
- **Écriture rapide et Écriture lente.** Elles écrivent l'image sélectionnée avec les paramètres adaptés : image entière, profil de précompensation Auto, pré-effacement, effacement des pistes vides, vérification gw, 10 retries. Rapide : une commande pour les deux têtes, sans contrôle complet. Lente : tête 0 puis tête 1, contrôle de toutes les pistes, 3 passes de réécriture. Une calibration automatique est lancée, après confirmation, si elle manque pour la famille de l'image : commune en rapide, par tête en lente.
  - Format : un ADF reçoit `amiga.amigados`, ou `amiga.amigados_hd` d'après sa taille. Une image secteur brute (IMG, IMA, ST, DSK sans signature CPC) exige d'abord un format choisi dans l'onglet « Écriture » ; ce format est conservé seulement si la source est la même (même fichier, ou même archive et même entrée). Les autres images passent en `(auto)` : gw déduit le format.
  - Les options de lecteur de l'onglet « Écriture » (flippy, densel, fake index, diskdefs, secteurs durs, TG43) sont conservées, comme les éléments `step`, `h0.off`, `h1.off` et `hswap` du champ « Pistes ».
  - Nombre de faces de l'image inconnu : « Effacer les pistes vides » est décoché. Image à une seule face en écriture rapide : seule sa tête est écrite.
  - Cas sans calibration automatique (flux SCP, haute densité, secteurs durs, TG43...) : voir [Écriture lente](Écriture-lente) et [Formats et limites](Formats-et-limites).

## Lecture / Dump

### En bref

« Lecture / Dump » lit une disquette et l'enregistre dans un fichier. Deux usages :
- **archiver** : un fichier `.scp` garde le [flux](Glossaire), c'est-à-dire le signal magnétique tel qu'il a été lu, tour après tour. C'est la copie la plus fidèle, protections contre la copie comprises, à condition de cocher « Flux brut (--raw) » si tu choisis un format ;
- **jouer dans un émulateur** : un fichier `.adf` (Amiga) ne garde que les données des secteurs, ce que lisent les émulateurs.

La carte « Sauvegarder une disquette » de l'onglet « Accueil » mène ici. Pour copier une disquette directement sur une autre, l'onglet « Restauration » fait tout de bout en bout : voir [Restaurer une disquette](Restaurer-une-disquette).

### Pas à pas

1. Protège l'original en écriture : sur une 3,5", ouvre la fenêtre de protection ; sur une 5,25", couvre l'encoche. Une lecture n'écrit rien, mais une fausse manœuvre est vite arrivée.
2. Choisis le « Lecteur » dans le bandeau : A ou B pour une nappe PC avec twist, 0, 1 ou 2 pour une nappe droite (lecteur Amiga typique). « COM » vide : détection automatique.
3. Dans « Sortie : », clique le bouton dossier, choisis le type de fichier (« Flux SCP (préservation) », « ADF (AmigaDOS) », « Kryoflux stream », « HFE ») et donne un nom. La fenêtre de Windows demande confirmation avant de remplacer un fichier existant ; un nom tapé directement dans le champ est remplacé sans question.
4. « Format » : le format de la disquette, par exemple `amiga.amigados` pour une disquette Amiga double densité. Avec un format, gw vérifie chaque secteur et relit les pistes incomplètes. « (auto) » lit le flux sans rien décoder. En choisissant un fichier `.adf` avec le bouton dossier, le format `amiga.amigados` se remplit tout seul ; un autre type de fichier remet « Format » sur « (auto) » : choisis donc la sortie avant le format.
5. « Tours » : nombre de rotations lues par piste, 5 par défaut, recommandé pour un archivage SCP.
6. « Essais » : nombre de relectures d'une piste dont des secteurs manquent, 10 par défaut. Il ne sert qu'avec un format.
7. « Pistes » : laisse vide (« vide = toutes ») pour toute la disquette.
8. « Flux brut (--raw) » : c'est toi qui choisis, l'application ne l'ajoute jamais d'elle-même. Coche-le pour un `.scp` ou un `.raw` lu avec un format : le fichier garde le flux réel, et le format sert seulement à contrôler les secteurs et à relire les pistes incomplètes. Sans lui, gw enregistre un flux reconstitué à partir des secteurs décodés, et le journal t'en avertit. Il est ignoré pour une image secteur (`.adf`, `.img`, `.ima`, `.st`, `.dsk`). « Face B flippy (--reverse) », « Densel » et « Diskdefs » ne servent que dans des cas particuliers (voir les détails techniques).
9. Clique « LIRE LA DISQUETTE » et suis le journal.

### Exemple : sauvegarder une disquette Amiga en SCP

Réglages : « Lecteur » A, « Sortie » `D:\Archives\Ma disquette.scp` (type « Flux SCP (préservation) »), « Format » `amiga.amigados` choisi dans la liste, « Tours » 5, « Essais » 10, « Pistes » vide, « Flux brut (--raw) » coché. Clic sur « LIRE LA DISQUETTE ».

**Le journal :**

```
>>> gw read --drive=A --revs=5 --retries=10 --raw --format=amiga.amigados "D:\Archives\Ma disquette.scp"
Reading c=0-79:h=0-1 revs=5
Format amiga.amigados
T0.0: AmigaDOS (11/11 sectors) from Raw Flux (...)
T0.1: AmigaDOS (11/11 sectors) from Raw Flux (...)
...
T79.1: AmigaDOS (11/11 sectors) from Raw Flux (...)
Cyl-> 0         1         2   ...
H. S: 0123456789012345678901234...
0. 0: .........................
...
1.10: .........................
Found 1760 sectors of 1760 (100%)
<<< Terminé (code retour : 0, ... s, ... ligne(s) reçues)
```

Ligne par ligne :
- `>>> gw read ...` : la commande lancée. `--drive=A` vient du bandeau ; `--revs=5` de « Tours » ; `--retries=10` de « Essais » ; `--raw` vient de « Flux brut (--raw) » et enregistre le flux réel ; `--format=amiga.amigados` sert à vérifier les secteurs et à relire les pistes incomplètes ; le fichier à créer vient en dernier.
- `Reading c=0-79:h=0-1 revs=5` : gw va lire les cylindres 0 à 79 sur les têtes 0 et 1, 5 tours par piste. `Format amiga.amigados` confirme le format.
- `T0.0: AmigaDOS (11/11 sectors) from Raw Flux (...)` : piste 0 (cylindre 0, tête 0) : les 11 secteurs AmigaDOS de la piste ont été décodés. Entre parenthèses, gw indique le nombre de transitions et la durée lue.
- La grille `Cyl->` / `H. S:` résume la lecture : une ligne par tête et par secteur (`0. 0` = tête 0, secteur 0 ; `1.10` = tête 1, secteur 10), une colonne par cylindre ; un point `.` est un secteur lu, un `X` un secteur manquant. Les lignes réelles vont jusqu'au cylindre 79.
- `Found 1760 sectors of 1760 (100%)` : les 1 760 secteurs de la disquette (80 × 2 × 11) ont été lus.
- `<<< Terminé (code retour : 0, ...)` : gw a fini sans erreur.

Si une piste résiste, gw la relit et le note : `T0.0: AmigaDOS (9/11 sectors) from Raw Flux (...) (Retry #1.1)`, jusqu'à `(Retry #1.10)` avec 10 essais, puis `T0.0: Giving up: 2 sectors missing` s'il manque toujours 2 secteurs. Le flux de la piste est enregistré quand même, et `Found` passe sous 100 %.

Si tu laisses « Flux brut (--raw) » décoché, la commande n'a pas `--raw` et le journal commence par : « Lecture : flux avec un format, sans « Flux brut » : gw enregistre un flux reconstitué à partir des secteurs décodés ; les pistes protégées ou illisibles ne sont pas conservées telles quelles. Coche « Flux brut (--raw) » pour garder le flux réel. » Le fichier contient alors des pistes recalculées, pas le signal lu (voir les détails techniques).

### Variante : disquette protégée ou de format inconnu

Laisse « Format » sur « (auto) » et décoche « Flux brut (--raw) », inutile ici. La commande devient `gw read --drive=A --revs=5 --retries=10 "D:\Archives\Ma disquette.scp"`, sans `--raw` (un `.scp` sans format est déjà un flux brut), et chaque piste s'affiche `T0.0: Raw Flux (...)`. gw ne vérifie rien et ne relit rien : « Essais » est sans effet, mais les pistes de protection sont enregistrées telles quelles, sans perdre de temps en relectures inutiles. Sans format, gw lit les cylindres 0 à 81.

### Variante : un ADF pour un émulateur

« Sortie » `D:\Archives\Ma disquette.adf`, choisi avec le bouton dossier : le format `amiga.amigados` se remplit tout seul. La commande devient `gw read --drive=A --revs=5 --retries=10 --format=amiga.amigados "D:\Archives\Ma disquette.adf"`. Si « Flux brut (--raw) » est coché, le journal écrit « Lecture : image secteur, --raw ignoré (gw le refuse pour ce type de fichier). ». Le fichier fait 901 120 octets. Pour avoir les deux, archive et émulateur, lis la disquette une seule fois en SCP, puis convertis le SCP en ADF dans l'onglet « Conversion » (mode expert).

### Si ça ne marche pas

- **« Indique un fichier de sortie. »** Le champ « Sortie » est vide.
- **`Sector image requires a disk format to be specified`.** Fichier `.img`, `.ima`, `.st` ou `.dsk` avec le format « (auto) » : choisis le format de la disquette.
- **`Giving up: N sectors missing`, `Found` sous 100 %.** Nettoie les têtes (onglet « Outils », « NETTOYER », en mode expert), relance avec plus d'« Essais », essaie un autre lecteur, ou mesure la disquette dans [Qualité et alignement](Qualité-et-alignement). Dans un ADF, chaque secteur manquant est rempli du motif `-=[BAD SECTOR]=-` : préfère un SCP pour une disquette fatiguée. Sur une disquette protégée, c'est normal : utilise « (auto) ».
- **`Bad Kryoflux image name pattern`.** Un flux Kryoflux est une série de fichiers, un par piste : le nom doit se terminer par deux chiffres, un point, la tête et `.raw`, par exemple `D:\Archives\Ma disquette\track00.0.raw`.
- **`Command Failed: ...` ou « ERREUR : opération incomplète ».** Voir [Dépannage](Dépannage).

### Détails techniques

Options de `gw read`, dans l'ordre où l'application les passe :

| Réglage | Option gw | Remarques |
|---|---|---|
| « Lecteur », « COM » du bandeau | `--drive=`, `--device=` | `--device` seulement si « COM » est rempli |
| « Tours » (1 à 30) | `--revs=` | toujours transmis : il remplace le 1,1 tour par défaut de gw pour `amiga.amigados` |
| « Essais » (0 à 50) | `--retries=` | toujours transmis ; gw n'en fait rien sans format. L'onglet n'envoie pas `--seek-retries` (la restauration, elle, en ajoute 2) |
| « Flux brut (--raw) » | `--raw` | règles ci-dessous |
| « Face B flippy (--reverse) » | `--reverse` | face B d'une disquette flippy (5,25" retournée) : le flux est lu à l'envers |
| « Format » | `--format=` | omis pour « (auto) » ; saisie libre possible |
| « Pistes » | `--tracks=` | par exemple `c=0-79:h=0-1` ; vide : toutes les pistes du format, ou `c=0-81:h=0-1` sans format |
| « Densel » | `--densel=H` ou `L` | force le signal de densité du lecteur (broche 2) ; « (non) » le laisse au lecteur |
| « Diskdefs » | `--diskdefs="..."` | fichier de définitions de formats personnalisés ; vide : formats intégrés à gw |
| « Sortie » | fichier | son extension fixe le type d'image |

- **`--raw` au choix** : l'application ne l'ajoute jamais d'elle-même. Pour un `.scp` ou un `.raw` lu avec un format sans « Flux brut (--raw) », le journal avertit (« Lecture : flux avec un format, sans « Flux brut » : ... »). Sans `--raw`, gw émet la piste décodée, re-synthétisée en piste propre : les secteurs manquants y deviennent des secteurs valides contenant `-=[BAD SECTOR]=-` (checksums recalculés), et toute conversion ou écriture ultérieure afficherait 100 %.
- **`--raw` ignoré** pour une image secteur (`.adf`, `.img`, `.ima`, `.st`, `.dsk`) : gw ne peut pas y écrire de flux. Un `.adf` sans format est lu en `amiga.amigados`, le format par défaut de gw pour ce type ; les autres images secteur exigent un format.
- **Essais avec `--raw`** : à chaque relecture, gw ajoute les tours relus au flux de la piste. Un SCP déclare cependant dans son en-tête un nombre de tours unique, le plus petit de toutes les pistes, et ne relit que ces tours : les tours ajoutés par les essais sont écrits dans le fichier mais ignorés à la relecture, et la ligne `Found` reflète les relectures, pas le contenu du fichier.
- **Relectures** (avec un format) : jusqu'à « Essais » relectures physiques de `max(Tours, 3)` tours, soit 5 avec le réglage par défaut ; les secteurs bons s'accumulent d'une relecture à l'autre.
- **Kryoflux** : un fichier par piste, nommé `<préfixe>NN.T.raw`.

## Mode expert

La case « Mode expert », en haut à droite du bandeau, choisit les onglets affichés :
- **décochée** : les six onglets utiles au quotidien, « Accueil », « Restauration », « Bibliothèque », « Écriture », « Lecture / Dump » et « Qualité & alignement » ;
- **cochée** : tous les onglets. « Conversion » et « Comparaison » s'insèrent après « Lecture / Dump » ; « Outils », « Délais » et « Commande libre » suivent « Qualité & alignement ».

Une première installation démarre sans le mode expert. Une configuration venue d'une version précédente, qui ne connaissait pas ce réglage, l'active, pour ne rien changer à tes habitudes. Le choix est enregistré dans la configuration. Si une fonction a besoin d'un onglet masqué, l'application coche la case d'elle-même. Pendant une restauration, la case est verrouillée.

### Conversion

#### En bref

« Conversion » transforme un fichier image en un autre format, sans lecteur ni disquette. Usage typique : tirer un ADF pour un émulateur d'un SCP d'archive.

#### Pas à pas

1. Coche « Mode expert », puis ouvre l'onglet « Conversion ».
2. « Source : » : le fichier à convertir (bouton dossier).
3. « Destination : » : le fichier à créer ; son extension fixe le type. En choisissant un `.adf` avec le bouton dossier, le format `amiga.amigados` se remplit tout seul.
4. « Format : » : le format de décodage, nécessaire pour passer d'un flux (SCP, RAW) à une image secteur (ADF).
5. « Pistes : » : vide pour toutes.
6. Clique « CONVERTIR ».

#### Exemple : du SCP à l'ADF

« Source » `D:\Archives\Ma disquette.scp` (le fichier de l'exemple « Lecture / Dump »), « Destination » `D:\Archives\Ma disquette.adf` choisi avec le bouton dossier, « Format » rempli tout seul avec `amiga.amigados`. Clic sur « CONVERTIR » :

```
>>> gw convert --format=amiga.amigados "D:\Archives\Ma disquette.scp" "D:\Archives\Ma disquette.adf"
Format amiga.amigados
Converting c=0-79:h=0-1 -> c=0-79:h=0-1
T0.0: AmigaDOS (11/11 sectors) from Raw Flux (...)
...
T79.1: AmigaDOS (11/11 sectors) from Raw Flux (...)
(grille Cyl-> / H. S: comme en lecture)
Found 1760 sectors of 1760 (100%)
<<< Terminé (code retour : 0, ... s, ... ligne(s) reçues)
```

- `gw convert` : pas de `--drive` ni de `--device`, la conversion ne touche pas au Greaseweazle. Viennent ensuite le format, puis la source et la destination.
- `Converting c=0-79:h=0-1 -> c=0-79:h=0-1` : pistes lues dans la source, puis pistes écrites dans la destination.
- `T0.0: AmigaDOS (11/11 sectors) from Raw Flux (...)` : la piste 0 du flux a été décodée, 11 secteurs sur 11.
- `Found 1760 sectors of 1760 (100%)` : l'ADF est complet, 901 120 octets.

#### Si ça ne marche pas

- **« Fichier source introuvable. »** ou **« Indique un fichier de destination. »** : vérifie les deux champs.
- **`Sector image requires a disk format to be specified`.** Destination `.img`, `.st`... avec « (auto) » : choisis le format.
- **`Found` sous 100 %.** Le flux contient des secteurs illisibles : ils sont remplis de `-=[BAD SECTOR]=-` dans l'ADF. Sur une disquette protégée, les pistes de protection ne se décodent pas en AmigaDOS (`0/11 sectors`) : l'ADF ne peut pas les contenir, garde le SCP.

#### Détails techniques

Commande : `gw convert [--format=F] [--tracks=T] "source" "destination"`. Sans format, gw prend le format par défaut de la source, puis celui de la destination (`amiga.amigados` pour un `.adf`). « Pistes » limite les pistes lues et converties. Un fichier destination existant est remplacé ; la fenêtre « Enregistrer sous » de Windows demande confirmation.

### Comparaison

#### En bref

« Comparaison » vérifie qu'une disquette contient exactement les mêmes données qu'un fichier image : par exemple juste après l'avoir écrite. La disquette est lue, décodée, puis comparée octet par octet à l'image.

#### Pas à pas

1. Coche « Mode expert », puis ouvre l'onglet « Comparaison ».
2. « Référence : » : l'image de référence (ADF, IPF, SCP...). « Reprendre l'image de l'onglet Écriture » recopie l'image de l'onglet « Écriture » et son format.
3. « Format : » : le format de décodage commun, `amiga.amigados` par défaut. Il n'y a pas de « (auto) » ici.
4. « Essais : » : relectures d'une piste incomplète, 10 par défaut.
5. Insère la disquette, vérifie le « Lecteur » du bandeau, clique « COMPARER LA DISQUETTE ».

#### Exemple : vérifier un Workbench fraîchement écrit

Après avoir écrit `D:\Amiga\Workbench 1.3.adf`, clic sur « Reprendre l'image de l'onglet Écriture » (Référence et Format `amiga.amigados` remplis), « Essais » 10, clic sur « COMPARER LA DISQUETTE ». Le journal :

```
=== Comparaison : Workbench 1.3.adf (amiga.amigados) ===
Référence déjà au format décodé : copiée sans conversion.
>>> gw read --drive=A --retries=10 --format=amiga.amigados "C:\Users\<toi>\AppData\Local\Temp\GreaseweazleGUI\cmp-AAAAMMJJ-HHMMSS-disquette.adf"
Reading c=0-79:h=0-1 revs=1.1
Format amiga.amigados
T0.0: AmigaDOS (11/11 sectors) from Raw Flux (...)
...
Found 1760 sectors of 1760 (100%)
<<< Terminé (code retour : 0, ... s, ... ligne(s) reçues)
Comparaison : IDENTIQUE (901120 octets)
```

- `Référence déjà au format décodé` : la référence est déjà un ADF, elle est copiée telle quelle. Un IPF ou un SCP serait d'abord converti par `gw convert`.
- `gw read ... --format=amiga.amigados` : la disquette est lue et décodée dans un ADF temporaire. `revs=1.1` : sans « Tours » ici, gw lit 1,1 tour par piste, sa valeur par défaut pour ce format.
- `Comparaison : IDENTIQUE` : les deux fichiers sont identiques.

Le cadre de l'onglet affiche :

```
Référence : Workbench 1.3.adf
Format    : amiga.amigados
Taille    : référence 901120 o / disquette 901120 o
SHA1 ref  : <empreinte>
SHA1 disq : <empreinte>

RÉSULTAT : IDENTIQUE - la disquette correspond octet pour octet à la référence
           sur l'ensemble des pistes décodables au format amiga.amigados.

Fichiers décodés conservés :
  C:\Users\<toi>\AppData\Local\Temp\GreaseweazleGUI\cmp-AAAAMMJJ-HHMMSS-reference.adf
  C:\Users\<toi>\AppData\Local\Temp\GreaseweazleGUI\cmp-AAAAMMJJ-HHMMSS-disquette.adf
```

Les deux empreintes SHA1 (une signature calculée sur tout le fichier) sont égales quand les fichiers sont identiques. En cas d'écart, le résultat devient « RÉSULTAT : DIFFÉRENT - <n> octet(s) sur <n> secteur(s) / <total> », suivi de « Pistes en écart (<n>) : » et, pour chaque piste, d'une ligne « Cyl <c> Head <t> (piste <p>) secteurs : <liste> ».

#### Si ça ne marche pas

- **« Image de référence introuvable. »** ou **« Choisis un format de décodage. »** : vérifie les deux champs.
- **« (tailles différentes : vérifier le format de décodage) ».** Le format ne correspond pas à la disquette ou à la référence (DD au lieu de HD, par exemple).
- **Tous les secteurs d'une piste diffèrent.** La piste est probablement illisible ou non AmigaDOS (protection). Quelques secteurs isolés : support marginal, mesure-le dans [Qualité et alignement](Qualité-et-alignement).
- **« ÉCHEC : gw a retourné le code N. Voir le journal. »** La conversion ou la lecture a échoué : lis le journal.

#### Détails techniques

La référence est convertie par gw dans le format de décodage choisi (`gw convert --format=F`), sauf si son extension est déjà celle du format décodé : `.adf` pour `amiga.*`, `.st` pour `atarist.*`, `.img` pour les autres. La disquette est lue dans ce même format (`gw read --drive --retries --format`, sans `--revs`), puis les deux fichiers sont comparés octet par octet, par secteurs de 512 octets. Les écarts sont regroupés par piste pour `amiga.amigados` (11 secteurs par piste), `amiga.amigados_hd` (22), `ibm.360`, `ibm.720` et `atarist.720` (9), `atarist.800` (10), `atarist.880` (11), `ibm.1440` (18) ; pour les autres formats, la liste donne les secteurs logiques et leur position (offset), 40 au plus. Au plus 60 pistes sont listées. Les fichiers décodés restent dans `%TEMP%\GreaseweazleGUI`.

Seules les pistes décodables dans ce format sont comparées : les pistes de protection d'un IPF, non AmigaDOS, n'apparaissent pas. Un flux brut SCP n'est jamais identique d'une lecture à l'autre : il n'existe donc pas de comparaison bit à bit au niveau du flux.

### Outils

#### En bref

« Outils » teste la carte et le lecteur, et regroupe les commandes de maintenance de gw. Trois boutons demandent une attention particulière : « EFFACER » (irréversible), « NETTOYER » (avec une disquette de nettoyage seulement) et « Mise à jour firmware » (ne pas débrancher).

#### Pas à pas

Coche « Mode expert », ouvre l'onglet « Outils », choisis le lecteur et le port COM dans le bandeau, puis clique le bouton voulu. Chaque bouton lance une commande gw, affichée dans le journal après `>>>` :

| Bouton | Commande | À quoi ça sert |
|---|---|---|
| « Tester la carte (info) » | `gw info` (+ `--device=` si « COM » est rempli) | vérifie que la carte répond ; c'est aussi la carte « Tester le Greaseweazle » de l'accueil |
| « Mesurer la vitesse (rpm) » | `gw rpm --drive=A` | vitesse de rotation du lecteur, une disquette insérée |
| « Débit USB (bandwidth) » | `gw bandwidth` | débit de la liaison USB entre le PC et la carte |
| « Réinitialiser la carte (reset) » | `gw reset` | remet la carte dans son état de démarrage |
| « Mise à jour firmware » | `gw update`, après confirmation | installe le dernier firmware de la carte |
| « Seek » (« Seek cylindre : ») | `gw seek --drive=A <cylindre>` | déplace la tête sur un cylindre, sans lire ni écrire |
| « EFFACER » (« Erase tracks : ») | `gw erase --drive=A [--tracks=...]`, après confirmation | efface la disquette, ou les pistes indiquées |
| « NETTOYER » (« Clean passes : », « linger : ») | `gw clean --drive=A --passes=3 --linger=100` | nettoie les têtes avec une disquette de nettoyage |
| « Appliquer » (« Pin : ») | `gw pin --drive=A <broche> <H ou L>` | voir l'avertissement ci-dessous |

> **Opérations à risque.**
>
> - **« EFFACER »** efface pour de bon. L'application demande confirmation (« Confirmation effacement ») : « Opération IRRÉVERSIBLE : TOUTE la disquette dans le lecteur A sera effacée. Continuer ? », ou « les pistes ... » si « Erase tracks » est rempli. Vérifie le lecteur du bandeau et la disquette insérée avant de répondre « Oui ».
> - **« NETTOYER »** frotte les têtes contre la disquette insérée. L'application rappelle : « Insère une DISQUETTE DE NETTOYAGE (jamais une disquette de données) puis valide. » Une disquette de données serait abîmée.
> - **« Mise à jour firmware »** : « Mettre à jour le firmware du Greaseweazle ? Ne pas débrancher pendant l'opération. » gw télécharge le dernier firmware sur Internet, il faut donc une connexion.
> - **« Appliquer » (Pin)** ne fonctionne pas avec les versions actuelles de gw : depuis gw 0.28, la commande attend `pin set` ou `pin get`, et gw répond `usage: gw pin get|set [-h] ...` sans rien changer. Pour régler une broche, passe par la « Commande libre », par exemple `pin set 2 L`.

#### Exemple : tester la carte et le lecteur

1. Clic sur « Tester la carte (info) » : le journal affiche `>>> gw info`, puis `Host Tools:` (la version de gw), `Device:` et, en dessous, `Port:`, `Model:`, `MCU:`, `Firmware:`, `Serial:` et `USB:`. Si la carte n'est pas trouvée, `Device:` est suivi de `Not found`. Si un firmware plus récent existe, gw ajoute `*** New firmware version ... is available`.
2. Insère une disquette, clic sur « Mesurer la vitesse (rpm) » : `>>> gw rpm --drive=A` puis une ligne `Rate: ... rpm ; Period: ... ms`, la vitesse de rotation et la durée d'un tour. Un lecteur 3,5" standard tourne à 300 tr/min, soit 200 ms par tour. Pour plusieurs mesures d'affilée, utilise la « Commande libre » (exemple plus bas).

#### Si ça ne marche pas

- **`Not found` après `Device:`.** La carte n'est pas détectée : câble USB, pilote, ou port COM erroné dans le bandeau (vide-le pour la détection automatique). Voir [Dépannage](Dépannage).
- **`Rate:` très loin de 300 rpm** sur un lecteur 3,5". Courroie ou moteur fatigué, ou mauvais lecteur choisi.
- **`**WARNING** BELOW REQUIRED MIN.`** après « Débit USB (bandwidth) ». La liaison USB est trop lente : branche la carte directement sur le PC, sans hub, et change de câble.
- **« Seek » avec une valeur négative est refusé.** L'infobulle évoque des valeurs négatives pour un lecteur flippy, mais gw les refuse depuis la version 1.10. Au-delà de 83, gw demande une confirmation au clavier (`Seek to extreme cylinder ..., Yes/No?`) que l'application ne peut pas lui transmettre : reste entre 0 et 83.
- **`usage: gw pin get|set [-h] ...`** après « Appliquer » : voir l'avertissement plus haut.

#### Détails techniques

- `gw info` n'utilise que `--device` ; `rpm`, `seek`, `erase`, `clean` et `pin` reçoivent `--drive` et `--device` du bandeau ; `bandwidth`, `reset` et `update` ne reçoivent rien. Pour savoir si un firmware plus récent existe, `gw info` interroge GitHub.
- `gw bandwidth` affiche les débits minimal, moyen et maximal en écriture (`Write Bandwidth`) et en lecture (`Read Bandwidth`), en Mbit/s, puis `Estimated Consistent Min. Bandwidth`.
- `gw reset` remet la carte dans son état de démarrage. Depuis gw 1.21, il conserve les délais modifiés dans l'onglet « Délais » ; `gw reset --delays`, à taper dans la « Commande libre », les remet aussi aux valeurs d'usine.
- `gw update` télécharge le dernier firmware publié. Messages possibles : `Updating Main Firmware to version ...` puis `Done.` ; `** SKIPPING UPDATE:` si la carte est déjà à jour ; `** Unplug device and remove the Update Jumper` sur un modèle qui demande un cavalier de mise à jour.
- « Seek cylindre » : de -8 à 85 dans l'interface ; gw 1.23 n'accepte que les valeurs positives et demande confirmation au-delà de 83. Le moteur du lecteur n'est pas mis en marche.
- « Erase tracks » : spécification de pistes facultative (`c=0-9:h=0`, par exemple) ; vide, gw efface `c=0-81:h=0-1`. gw affiche `Erasing ...` puis une ligne `T<c>.<t>: Erasing Track` par piste.
- « Clean passes » (1 à 20, 3 par défaut) et « linger » (0 à 5 000 ms, 100 par défaut, temps de contact par pas) : gw balaie les cylindres en zigzag ; chaque passe s'affiche `Pass 0:` suivi des cylindres parcourus.
- « Pin » : broche 1 à 34 (2 par défaut), niveau H ou L.

### Délais

#### En bref

« Délais » règle les temporisations de la carte Greaseweazle : attente après un pas de la tête, démarrage du moteur, etc. N'y touche que si un lecteur, souvent ancien, échoue à se positionner (`Track 0 not found`, déplacements de tête en échec).

#### Pas à pas

1. Coche « Mode expert », puis ouvre l'onglet « Délais ».
2. Clique « Afficher les délais actuels » : `gw delays` liste les valeurs de la carte.
3. Coche la case du délai à modifier (le champ devient actif) et saisis la valeur. Les valeurs pré-remplies sont les valeurs d'usine, à titre indicatif.
4. Clique « Appliquer les valeurs cochées ». Seuls les délais cochés sont transmis.

#### Exemple : un lecteur qui ne trouve pas la piste 0

Une lecture échoue sur une erreur contenant `Track 0 not found`. La note de l'onglet conseille d'augmenter Step (20 000 à 40 000 µs), puis Settle (40 ms).
1. Clic sur « Afficher les délais actuels » : `>>> gw delays`, puis une ligne par délai : `Select Delay:`, `Step Delay:`, `Settle Time:`, `Motor Delay:`, `Watchdog:` et, selon le firmware, `Pre-Write:`, `Post-Write:`, `Index Mask:`.
2. Coche « Step Delay (us) : », saisis 20000, clic sur « Appliquer les valeurs cochées » : `>>> gw delays --step=20000`, puis la liste à jour, avec `Step Delay:` à `20000us`.
3. Relance la lecture. Si l'erreur persiste, essaie une valeur plus grande, puis coche « Settle Time (ms) : » avec 40.

#### Si ça ne marche pas

- **« Coche au moins un paramètre à modifier. »** Aucune case n'est cochée.
- **`Option --pre-write requires updated firmware`** (ou `--post-write`, `--index-mask`). Le firmware de la carte ne connaît pas ce délai : mets-le à jour (« Outils », « Mise à jour firmware ») ou décoche la case.

#### Détails techniques

Réglage des délais du Greaseweazle avec `gw delays` ; chaque délai n'est transmis que si sa case est cochée.

| Champ | Option gw | Valeur d'usine indiquée | Rôle (aide de gw) |
|---|---|---|---|
| « Select Delay (us) : » | `--select` | 10 µs | attente après la sélection du lecteur |
| « Step Delay (us) : » | `--step` | 10 000 µs | attente après chaque pas de la tête |
| « Settle Time (ms) : » | `--settle` | 15 ms | attente après la fin d'un déplacement de tête |
| « Motor Delay (ms) : » | `--motor` | 750 ms | attente après le démarrage du moteur |
| « Watchdog (ms) : » | `--watchdog` | 10 000 ms | inactivité après laquelle les lecteurs sont désélectionnés et les moteurs arrêtés |
| « Pre-Write (us) : » | `--pre-write` | 100 µs | délai minimal entre un changement de piste et le début d'une écriture |
| « Post-Write (us) : » | `--post-write` | 1 000 µs | délai minimal entre la fin d'une écriture et un changement de piste |
| « Index Mask (us) : » | `--index-mask` | 200 µs | masquage après une impulsion d'index |

La note de l'onglet indique que les modifications ne survivent pas à un reset ni à un débranchement du Greaseweazle. Avec gw 1.21 et suivants, le bouton « Réinitialiser la carte (reset) » (`gw reset`) les conserve ; seul `gw reset --delays` les remet aux valeurs d'usine.

### Commande libre

#### En bref

« Commande libre » lance n'importe quelle commande gw que tu tapes toi-même. Utile pour une option que l'interface ne propose pas.

#### Pas à pas

1. Coche « Mode expert », puis ouvre l'onglet « Commande libre ».
2. Dans « Arguments passés à gw (sans "gw") : », tape la commande sans le mot `gw`.
3. Clique « EXÉCUTER ».

Pour l'aide de gw : « gw help » liste les commandes ; choisis une commande dans la liste (info, read, write, convert, erase, clean, seek, delays, update, pin, reset, bandwidth, rpm) puis clique « --help » pour ses options.

**Important** : l'application ne complète pas la ligne. Le lecteur et le port COM du bandeau ne sont **pas** ajoutés : sans `--drive=`, gw utilise le lecteur A.

#### Exemple : mesurer la vitesse sur cinq tours

Lecteur Amiga sur nappe droite. Tape `rpm --drive=0 --nr=5`, clique « EXÉCUTER » :

```
>>> gw rpm --drive=0 --nr=5
Rate: ... rpm ; Period: ... ms
(cinq lignes en tout)
***
FASTEST:  Rate: ... rpm ; Period: ... ms
Ar.Mean:  Rate: ... rpm ; Period: ... ms
Median:   Rate: ... rpm ; Period: ... ms
SLOWEST:  Rate: ... rpm ; Period: ... ms
```

`--drive=0` désigne le lecteur 0 (nappe droite), `--nr=5` demande cinq mesures. Une ligne par tour mesuré, puis la plus rapide (`FASTEST`), la moyenne (`Ar.Mean`), la médiane (`Median`) et la plus lente (`SLOWEST`). Un écart important entre la plus rapide et la plus lente trahit une rotation irrégulière.

Le champ contient au départ un exemple à adapter : `write --pre-erase --erase-empty --retries=10 --precomp 40=140 "jeu.ipf"`. Il écrit `jeu.ipf` en effaçant chaque piste avant de l'écrire (`--pre-erase`), en effaçant aussi les pistes vides (`--erase-empty`), avec jusqu'à 10 réécritures d'une piste dont la vérification échoue (`--retries=10`) et une précompensation de 140 ns à partir du cylindre 40 (`--precomp 40=140`). Il n'a pas de `--drive` : il écrirait sur le lecteur A.

#### Si ça ne marche pas

- **La commande agit sur le mauvais lecteur.** Ajoute `--drive=` (et `--device=` si besoin).
- **La commande ne se termine pas, ou s'arrête sur une question.** gw pose parfois une question au clavier (par exemple `seek` au-delà du cylindre 83) : l'application ne peut pas y répondre. Interromps avec « Arrêter ».

#### Détails techniques

N'importe quelle ligne de commande `gw`, avec une aide par action. La ligne est transmise telle quelle à `gw.exe`, guillemets compris. Seule la case « Chrono » du bandeau s'applique : elle ajoute `--time` en tête, et gw affiche alors le temps écoulé.
