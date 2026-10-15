# Dépannage

## En bref

Cette page range les problèmes par moment : avant de commencer, à la lecture, à l'écriture, pendant une restauration, une calibration ou le contrôle après écriture. Dans chaque tableau, la première colonne décrit ce que tu vois, avec tes mots ou avec le message exact de l'application ; la deuxième dit pourquoi ; la troisième dit quoi faire. La plupart des problèmes viennent du montage (mauvais réglage « Lecteur : », disquette protégée, pas de disquette) et se règlent sans rien casser. Un mot inconnu ? Le [Glossaire](Glossaire) l'explique.

## Pas à pas : trouver la cause

1. **Lis le journal**, la zone noire en bas de la fenêtre. Chaque commande y commence par une ligne bleue `>>> gw ...` et se termine par `<<< Terminé (code retour : N, ...)`. Les lignes en rouge signalent une erreur, en orange un point à surveiller, en vert un succès.
2. **Repère la première ligne rouge** après la commande : c'est en général la cause. Les suivantes en sont souvent la conséquence.
3. **Cherche ce message ou ce symptôme** dans la section qui correspond à ce que tu faisais.
4. **Corrige, puis relance.** Si le journal n'est pas visible, clique sur « Afficher journal » dans la barre du bas.
5. **Pour demander de l'aide**, clique sur « Exporter » dans la barre du bas : le journal est enregistré dans un fichier texte que tu peux joindre à ta question. Ne clique pas sur « Vider » avant : il efface le journal.

## Exemple : l'écriture s'arrête dès la première piste

Tu écris `Workbench 1.3.adf` avec le bouton « ÉCRIRE LA DISQUETTE » de l'onglet « Écriture », lecteur `A`, réglages par défaut et pas encore de calibration. L'écriture s'arrête presque tout de suite et le journal affiche :

```
>>> gw write --drive=A --pre-erase --erase-empty --retries=10 --precomp 0=70:40=100:65=140 --format=amiga.amigados "D:\Amiga\Workbench 1.3.adf"
Format amiga.amigados
Writing c=0-79:h=0-1
Precomp MFM, 0-:70ns, 40-:100ns, 65-:140ns
T0.0: Erasing Track
Command Failed: ...: Disk is Write Protected
<<< Terminé (code retour : 0, ...)
ERREUR : opération incomplète, gw s'est arrêté après 1 piste(s) sur 160 annoncées avec le code 0. Vérifier le lecteur, le câble USB et l'alimentation, puis relancer.
Contrôle après écriture interrompu.
```

| Ligne | Ce qu'elle veut dire |
|---|---|
| `>>> gw write ...` | La commande lancée : écrire (`write`) sur le lecteur A (`--drive=A`), en effaçant chaque piste avant de l'écrire (`--pre-erase`), en effaçant aussi les pistes absentes de l'image (`--erase-empty`), avec 10 essais par piste (`--retries=10`), la précompensation du profil d'origine (`--precomp ...`) et le format Amiga (`--format=amiga.amigados`). Le détail des options est dans [Écriture](Écriture). |
| `Format amiga.amigados`, `Writing c=0-79:h=0-1` | gw confirme le format et annonce les pistes à écrire : cylindres 0 à 79, têtes 0 et 1, soit 160 pistes. |
| `Precomp MFM, 0-:70ns, ...` | gw confirme la précompensation : 70 ns à partir du cylindre 0, 100 ns à partir du 40, 140 ns à partir du 65. |
| `T0.0: Erasing Track` | gw commence par effacer la piste 0 de la tête 0 (`T` cylindre `.` tête). |
| `Command Failed: ...: Disk is Write Protected` | La carte refuse : la disquette est protégée en écriture. Le mot du milieu, remplacé ici par `...`, est le nom de l'ordre refusé par la carte. |
| `<<< Terminé (code retour : 0, ...)` | gw s'est arrêté **sans** signaler d'erreur (code 0) : c'est sa façon de faire après un `Command Failed`. |
| `ERREUR : opération incomplète, ...` | L'application a remarqué que gw n'a pas imprimé son bilan d'écriture : elle signale l'arrêt prématuré et n'enchaîne pas le contrôle des pistes. |
| `Contrôle après écriture interrompu.` | Le contrôle de toutes les pistes, prévu après l'écriture (« Contrôler toutes les pistes » est coché par défaut), est annulé, puisque l'écriture n'est pas allée au bout. |

**Solution** : éjecte la disquette, ferme sa fenêtre de protection (voir « Déverrouiller une disquette » plus bas), réinsère-la et relance l'écriture. Rien n'a été écrit sur la disquette.

## Avant de commencer

| Ce qui se passe | Pourquoi | Que faire |
|---|---|---|
| Le bandeau affiche « ● gw.exe introuvable » ; le journal de démarrage affiche `gw.exe      : ABSENT - place ce script dans le répertoire de gw.exe` | `GreaseweazleGUI.exe` (ou le script) n'est pas dans le dossier de `gw.exe`. L'application ne cherche `gw.exe` que dans son propre dossier. | Copie `GreaseweazleGUI.exe` à côté de `gw.exe` et relance-le depuis là. Voir [Installation](Installation). |
| Windows affiche « Windows a protégé votre ordinateur » ; l'antivirus bloque l'exécutable | Faux positif fréquent sur les exécutables produits par PS2EXE, et signature non reconnue par Windows. | « Informations complémentaires », puis « Exécuter quand même ». Ou utilise le script `GreaseweazleGUI.ps1`, identique. Pas à pas dans [Installation](Installation). |
| La carte n'est pas trouvée : « Tester le Greaseweazle » affiche `Device:` puis `  Not found` ; une autre commande affiche `** FATAL ERROR:` puis `Cannot find the Greaseweazle device` | Windows ne voit pas la carte : câble USB de charge seulement, port USB défaillant, carte mal branchée. | Essaie un autre câble USB de données et un autre port, branché directement sur le PC. Laisse « COM : » vide. Vérifie que la carte apparaît dans le Gestionnaire de périphériques, rubrique « Ports (COM et LPT) ». Attention : `Not found` s'affiche avec le code retour 0. |
| Tu as saisi un port dans « COM : » : le test de la carte affiche `  Not found`, les autres commandes finissent par `** FATAL ERROR:` avec un message sur ce port | Le port saisi n'existe pas, n'est pas celui de la carte, ou un autre programme l'utilise déjà (une deuxième fenêtre de Greaseweazle Studio, par exemple). | Vide le champ « COM : » pour revenir à la détection automatique, ferme les autres programmes qui utilisent la carte, puis reteste. |
| Le test de la carte affiche ses informations (`Model:`, `Firmware:`...), puis `** FATAL ERROR:` | gw cherche en ligne la dernière version du firmware et n'y arrive pas, par exemple sans accès à Internet. | Rien de grave : la carte répond. Tu peux continuer. |
| `ERROR: Device firmware version ... is unsupported` ou `ERROR: Device is in Firmware Update Mode` | Le firmware de la carte est trop ancien pour cette version de gw, ou la carte est restée en mode mise à jour. | Coche « Mode expert », onglet « Outils », bouton « Mise à jour firmware ». Ne débranche pas la carte pendant l'opération. |
| Le lecteur ne s'allume pas, son moteur ne tourne pas, et le journal affiche `Command Failed:` avec `Track 0 not found` ou `No Index` | Mauvais réglage « Lecteur : » : la carte s'adresse à un lecteur qui n'existe pas. Ou lecteur non alimenté. | Lecteur de PC après la torsade d'une nappe de PC : `A` ; avant la torsade ou sur nappe droite : `B` ; lecteur Amiga ou Shugart sur nappe droite : `0`, `1` ou `2`. Le tableau complet est dans [Installation](Installation). Vérifie l'alimentation du lecteur. En restauration, ce sont les « Lecteur : » des cadres 1 et 2 qui comptent. |
| Le voyant du lecteur reste allumé en permanence, dès la mise sous tension | Le plus souvent, la nappe est branchée à l'envers d'un côté. | Débranche tout et retourne la nappe sur le connecteur fautif : la broche 1 de la nappe (fil de couleur) doit aller sur la broche 1 de la carte et du lecteur. |
| Le journal affiche `Command Failed:` avec `No Index`, le lecteur est bien choisi | Pas de disquette dans le lecteur, ou disquette mal enfoncée : le lecteur ne voit passer aucun tour. | Insère la disquette jusqu'au déclic et relance. |
| `Command Failed:` avec `Disk is Write Protected` | La disquette est protégée en écriture. | Voir « Déverrouiller une disquette » ci-dessous. |
| Il manque des onglets (« Conversion », « Comparaison », « Outils », « Délais », « Commande libre ») | « Mode expert » est décoché : seuls les six onglets du quotidien sont affichés. | Coche « Mode expert » dans le bandeau. |
| Les onglets sont grisés | Une commande gw est en cours, ou une restauration : les autres onglets sont verrouillés jusqu'à la fin. | Attends la fin, ou clique sur « Arrêter ». |
| L'interface est en anglais | La langue d'affichage de Windows n'est pas le français. | Lance l'application avec `-Language fr` (voir [Installation](Installation)). |
| « Aide » ou F1 n'ouvre rien | L'aide est ce wiki, ouvert dans le navigateur par défaut. | Vérifie qu'un navigateur est installé et que le PC a accès à Internet. |

### Déverrouiller une disquette

- **3,5"** : dans un coin, un petit volet coulissant ouvre ou ferme un trou carré. Trou **ouvert** (on voit à travers) = disquette protégée, l'écriture est refusée. Trou **fermé** = écriture autorisée. Fais glisser le volet avec un ongle ou la pointe d'un stylo. Les disquettes haute densité ont un second trou, sans volet, dans l'autre coin : il indique la densité, ne le bouche pas.
- **5,25"** : une encoche sur le bord. Encoche **couverte** (par un autocollant) = protégée ; découverte = écriture autorisée. Certaines disquettes du commerce n'ont pas d'encoche du tout : on ne peut pas écrire dessus.

Fais l'inverse pour protéger un original avant de le lire : ainsi, même une erreur de manipulation ne peut pas l'effacer.

## Lecture (onglet « Lecture / Dump »)

| Ce qui se passe | Pourquoi | Que faire |
|---|---|---|
| Des lignes `T12.0: Giving up: 2 sectors missing` en orange, puis un bilan comme `Found 1758 sectors of 1760 (99%)` | gw n'a pas réussi à lire tous les secteurs de certaines pistes, même après ses essais : disquette abîmée, têtes du lecteur sales. | Nettoie les têtes (« Mode expert », onglet « Outils », « NETTOYER », avec une disquette de nettoyage), augmente « Essais : » et relis. Pour archiver une disquette difficile, lis-la aussi en `.scp`, avec le format `(auto)` ou « Flux brut (--raw) » coché : le flux garde alors tout ce que le lecteur voit. |
| Toutes les pistes, ou presque, finissent par `Giving up` | Le format choisi ne correspond pas à la disquette (disquette de PC lue en `amiga.amigados`, par exemple), ou la disquette n'est pas formatée. | Choisis le bon format dans « Format : ». En cas de doute, lis-la en `.scp` avec le format `(auto)` : gw enregistre le flux sans chercher de secteurs. |
| `** FATAL ERROR:` puis `Sector image requires a disk format to be specified` | Une image `.img`, `.ima` ou `.st` ne dit pas sa géométrie : gw a besoin du format. Un `.adf` n'est pas concerné (format Amiga par défaut). | Choisis le format dans « Format : », par exemple `ibm.1440` pour une disquette PC haute densité, puis relance. |
| `** FATAL ERROR:` puis `...: Unrecognised file suffix '...'` | L'extension du fichier de « Sortie : » n'est pas un type d'image connu de gw. gw affiche ensuite la liste des extensions connues. | Corrige l'extension : `.scp` pour archiver, `.adf` pour une disquette Amiga, par exemple. |
| Message « Indique un fichier de sortie. » | Le champ « Sortie : » est vide. | Indique le fichier à créer, par exemple `D:\Archives\Ma disquette.scp`. |
| Le journal affiche `Lecture : flux avec un format, sans « Flux brut » : ...` | Lu avec un format, un `.scp` ou un `.raw` contient un flux reconstitué à partir des secteurs décodés : les pistes protégées ou illisibles ne sont pas conservées telles quelles. | Pour garder le flux réel du disque, coche « Flux brut (--raw) ». |
| Le journal affiche `Lecture : image secteur, --raw ignoré (gw le refuse pour ce type de fichier).` | « Flux brut (--raw) » n'a pas de sens pour une image secteur (`.adf`, `.img`, `.ima`, `.st`, `.dsk`). | Rien à faire : la lecture continue sans cette option. |
| `ERREUR : opération incomplète, gw s'est arrêté après 0 piste(s) ...` | gw s'est arrêté avant d'avoir lu la moitié des pistes annoncées, souvent après un `Command Failed` : pas de disquette, mauvais lecteur. | Lis la ligne `Command Failed` juste au-dessus et vois « Avant de commencer ». |

## Écriture (onglets « Écriture » et « Bibliothèque »)

| Ce qui se passe | Pourquoi | Que faire |
|---|---|---|
| L'écriture s'arrête dès la première piste ; `Command Failed:` avec `Disk is Write Protected`, puis « opération incomplète » | La disquette est protégée en écriture. gw s'arrête avec le code 0 après la première piste. | Déverrouille la disquette (voir plus haut) et relance. L'exemple en haut de page détaille ce cas. |
| `ERREUR : opération incomplète, ...` sans autre message | gw s'est arrêté avec le code 0 sans imprimer son bilan d'écriture. | Vérifie le lecteur, le câble USB et l'alimentation, puis relance. |
| Des lignes `T12.1: Writing Track (Verify Failure: Retry #1)` en orange | gw relit chaque piste après l'avoir écrite ; cette relecture a échoué, il réécrit la piste. | Rien à faire si l'écriture finit par `All tracks verified` : les essais ont suffi. |
| `** FATAL ERROR:` puis `Failed to verify Track 12.1` | Après tous ses essais, gw n'a pas réussi à relire correctement cette piste : disquette usée ou abîmée, têtes sales. | Essaie une autre disquette. Nettoie les têtes. Tu peux aussi augmenter « Essais : ». |
| Le bouton « ÉCRIRE LA DISQUETTE » n'est pas visible | Fenêtre trop basse : l'onglet « Écriture » défile. | Fais défiler l'onglet, agrandis la fenêtre, ou clique sur « Masquer journal ». |
| « Écriture rapide » ou « Écriture lente » : fenêtre « Format requis » | Image secteur brute, IMG, IMA, ST ou DSK sans signature CPC : gw exige le format. | Choisis le format dans l'onglet « Écriture », où l'image est sélectionnée, puis clique de nouveau sur le bouton. |
| « Écriture rapide » ou « Écriture lente » sans calibration, avec `Densité de l'image non établie` ou `Cellule de l'image hors de la plage mesurable` | Image autre qu'ADF, IPF, HFE ou image secteur brute avec format : le bouton remet son format à `(auto)` et l'écrit avec le profil courant. IPF ou HFE dont la cellule sort de 1 700 à 2 300 ns, comme un HFE converti d'une image C64 : la calibration ne sait pas la mesurer. | Pour calibrer la famille standard, clique sur « Calibrer » dans l'onglet « Écriture » avec une image double densité de la même famille, un ADF par exemple. |
| « Écriture rapide » ou « Écriture lente » sans calibration : `Secteurs durs ou lecteur 8 pouces (TG43) : ...` | L'analyse de flux est calibrée pour le MFM double densité. | Rien à faire : l'écriture se fait avec le profil courant. |
| « Écriture rapide » ou « Écriture lente » annulée : `Écriture annulée : ...` | La calibration automatique a été refusée, interrompue, ou n'a donné aucune mesure exploitable. | Lis le journal. Sans module d'analyse SCP, les boutons écrivent sans calibration automatique (voir [Installation](Installation), « Détails techniques »). |
| `Écriture lente : le champ Pistes ne sélectionne ni la tête 0 ni la tête 1.` | Le champ « Pistes : » contient un `h=` sans tête 0 ni 1. | Corrige-le ou vide-le. |
| `Écriture lente : nombre de faces de l'image inconnu (...)` | Image IMG, ST, D64... avec « Effacer les pistes vides » coché, depuis l'onglet « Écriture » : l'application ne sait pas si la tête 1 doit être écrite. | Indique `h=0-1` (double face) ou `h=0` (simple face) dans « Pistes : », ou décoche « Effacer les pistes vides ». Le bouton « Écriture lente » de la bibliothèque la décoche lui-même. |
| En écriture lente, les profils par tête ne sont plus appliqués | Une calibration commune plus récente existe pour la famille : elle prime. | Recalibre avec « Écriture lente » cochée pour retrouver des profils par tête ; le bouton « Écriture lente » de la bibliothèque le fait automatiquement. |

## Restauration (onglet « Restauration »)

Le déroulement normal est décrit dans [Restaurer une disquette](Restaurer-une-disquette). Quand une restauration échoue, l'encadré de l'onglet affiche « RESTAURATION ÉCHOUÉE : » suivi de la raison, l'étape concernée prend le symbole ✗, et le rapport `<nom> - rapport.txt` garde le détail (voir [Configuration et fichiers](Configuration-et-fichiers)). Si l'échec a lieu pendant la lecture, l'encadré ajoute « Rien n'a été écrit : la disquette de destination n'a pas été touchée. »

**Au démarrage**

| Ce qui se passe | Pourquoi | Que faire |
|---|---|---|
| « Une opération est déjà en cours : attends sa fin ou clique « Arrêter ». » | Une commande gw, une calibration, un contrôle ou une suite d'étapes tourne déjà. | Attends la fin, ou clique sur « Arrêter », puis relance. |
| « Restauration impossible : le module d'analyse de flux n'a pas pu être compilé, ... » | Le contrôle strict des pistes repose sur un module compilé au démarrage, qui a échoué sur ce PC. | Voir [Installation](Installation), « Détails techniques ». Le module est nécessaire à la restauration. |
| « Restauration non prise en charge avec « Secteurs durs » ou « TG43 » cochés ... » | Ces options de l'onglet « Écriture » s'appliquent aussi à la restauration, dont le contrôle est calibré pour le MFM double densité. | Décoche « Secteurs durs (--hard-sectors) » et « TG43 lecteur 8 pouces (--gen-tg43) » dans les « Options avancées » de l'onglet « Écriture ». |
| « Dossier de sauvegarde inaccessible : ... » | Le dossier du cadre « 3. Sauvegarde de l'original » ne peut pas être créé : chemin invalide, lecteur absent ou droits insuffisants. | Choisis un autre dossier, ou vide le champ pour revenir à `Documents\Greaseweazle Studio\Restaurations`. |

**Pendant la lecture de l'original** (rien n'est écrit sur la destination)

| Ce qui se passe | Pourquoi | Que faire |
|---|---|---|
| L'original est illisible : « N secteur(s) illisible(s) sur l'original (pistes ...) : une copie fidèle est impossible. ... » | Même après 3 séries de 10 essais, gw n'a pas lu certains secteurs ; il a mis à leur place le motif `-=[BAD SECTOR]=-`, que l'application détecte. Copier tel quel reproduirait l'erreur, la restauration s'arrête donc avant toute écriture. | Nettoie les têtes du lecteur et relance. Si la disquette est protégée contre la copie, choisis « Copie exacte du flux (disquette protégée ou format inconnu) » dans « Format : ». |
| « gw n'a imprimé aucun bilan de secteurs : format incorrect, ou disquette illisible ? » | Le format choisi ne correspond pas à la disquette, ou rien n'a pu être lu. | Vérifie le « Format : » du cadre 1 (une disquette Amiga double densité : `amiga.amigados`). Pour un format absent de la liste, choisis la copie exacte du flux. |
| « la lecture n'a produit aucun fichier (disquette absente ou lecteur incorrect ?) » | gw n'a rien enregistré. | Vérifie que l'original est dans le lecteur du cadre 1 et que ce lecteur est le bon. |
| « opération gw incomplète : disquette protégée en écriture, absente, ou lecteur en défaut ? Voir le journal » | gw s'est arrêté avant la fin, le plus souvent après un `Command Failed` (`No Index` : pas de disquette ; `Track 0 not found` : mauvais lecteur). | Lis la ligne `Command Failed` du journal et vois « Avant de commencer ». |
| Copie de flux : « lecture sans données exploitables : N piste(s) critique(s) sur M. Disquette vierge, lecteurs inversés ou têtes sales ? » | Plus de la moitié des pistes lues sont critiques, ou aucune n'est saine : il n'y a rien d'exploitable à recopier. | Vérifie que c'est bien l'original qui est dans le lecteur du cadre 1 et que les lecteurs des cadres 1 et 2 ne sont pas inversés. Nettoie les têtes. |
| Copie de flux : « flux haute densité : une copie de flux ne pourrait pas être contrôlée. ... » | Une copie de flux haute densité ne serait vérifiée par rien : ni précompensation, ni vérification gw, ni contrôle des pistes. | Choisis le format haute densité (`amiga.amigados_hd` ou `ibm.1440`) pour une copie vérifiée secteur par secteur. |

**Au changement de disquette et avant l'écriture**

| Ce qui se passe | Pourquoi | Que faire |
|---|---|---|
| La restauration attend, avec un encadré jaune et un son d'alerte | C'est normal : la lecture est finie, l'application attend la disquette de destination. | Retire l'original, range-le, insère la disquette de destination, puis clique sur « Continuer ». |
| Retour à l'encadré jaune avec « Aucune disquette lisible n'a été détectée dans le lecteur de destination. » | Avant d'écrire, l'application lit le cylindre 0 de la destination ; le lecteur n'a rien pu lire du tout (pas de disquette, disquette mal enfoncée, mauvais lecteur). Une disquette neuve jamais formatée ne provoque pas ce message. | Insère la disquette jusqu'au déclic, vérifie le « Lecteur : » du cadre 2, puis « Continuer ». |
| « ATTENTION : la disquette insérée a le même contenu que l'original sur le cylindre 0, c'est probablement l'ORIGINAL. ... » | Le début de la disquette insérée est identique à l'original : l'application refuse d'écrire, pour ne pas effacer ton original. | Retire-la et insère la disquette de destination, puis « Continuer ». Si c'est une ancienne copie de la même disquette que tu veux remplacer, clique sur « Écraser quand même ». |
| Copie de flux sur un seul lecteur : « Copie de flux : l'application ne peut pas vérifier que la disquette insérée n'est pas l'original. ... » | Sans format, il n'y a pas de secteurs à comparer : l'application te demande de confirmer toi-même. | Réponds « Oui » seulement si l'original est rangé et la destination insérée. « Non » te ramène à l'encadré jaune. |
| « RESTAURATION ÉCHOUÉE : l'écriture n'a pas démarré (calibration refusée ou annulée ? voir le journal) » | La fenêtre « Calibration precomp » s'est affichée et tu as cliqué sur « Annuler » : sans calibration à jour, la restauration n'écrit pas. Le journal affiche aussi `Écriture annulée : la calibration n'a pas été lancée.` | Relance la restauration et accepte la calibration. Elle écrit un motif de test sur la disquette de destination, qui sera de toute façon entièrement réécrite. |
| « RESTAURATION ÉCHOUÉE : opération gw incomplète : disquette protégée en écriture, absente, ou lecteur en défaut ? Voir le journal », pendant la calibration ou l'écriture | Le plus souvent, la disquette de destination est protégée en écriture : le journal montre `Command Failed:` avec `Disk is Write Protected`. | Déverrouille la destination (voir « Déverrouiller une disquette ») et relance toute la restauration : l'original est relu, garde-le à portée de main. Les fichiers de la nouvelle tentative ne remplacent pas ceux de la première (suffixe « (2) » si tu reprends le même nom). |

**Après l'écriture**

| Ce qui se passe | Pourquoi | Que faire |
|---|---|---|
| Étape « Calibrer le lecteur, tête par tête » marquée ! « faite, non convergée sur une tête : voir le journal » | La calibration d'une tête n'a pas atteint sa tolérance. La restauration continue : le contrôle et la comparaison jugent le résultat. | Si la restauration réussit, rien à faire. Sinon, voir « Calibration » plus bas. |
| « RESTAURATION ÉCHOUÉE : N piste(s) faible(s) : ... » | Après les 5 passes de réécriture, des pistes de la copie restent faibles : disquette de destination fatiguée. | Recommence sur une autre disquette de destination. Si le problème persiste, nettoie les têtes du lecteur. |
| « RESTAURATION ÉCHOUÉE : N secteur(s) différent(s) sur M, dont K non relu(s) du premier coup ; pistes ... » | La copie, relue sans nouvel essai, ne correspond pas à l'original sur ces secteurs. Une bonne copie doit se relire du premier coup. | Recommence sur une autre disquette de destination ; nettoie les têtes si cela se répète. Les pistes en cause sont dans le rapport. |
| « RESTAURATION ÉCHOUÉE : relecture de la copie impossible » | gw n'a rien enregistré à la relecture finale. | Vérifie le lecteur et relance ; le journal donne la cause. |
| « RESTAURATION ÉCHOUÉE : gw a retourné le code N, voir le journal » ou « erreur gw pendant le contrôle des pistes » | gw s'est arrêté sur une erreur, par exemple `Failed to verify Track ...` à l'écriture. | Lis la première ligne rouge du journal et cherche-la dans cette page. |
| « RESTAURATION ÉCHOUÉE : interrompue par l'utilisateur », « annulée par l'utilisateur » ou « fenêtre fermée pendant la restauration » | Tu as cliqué sur « Arrêter » ou « Annuler », ou fermé la fenêtre en confirmant. | Si l'écriture avait commencé, la disquette de destination est incomplète : relance une restauration. |
| « RESTAURATION ÉCHOUÉE : séquence arrêtée sans suite, voir le journal » | Un garde-fou de l'application a arrêté une suite d'étapes restée bloquée. | Relance. Si cela se reproduit, exporte le journal (« Exporter ») et joins-le à ta demande d'aide. |
| Copie de flux « RESTAURATION RÉUSSIE », mais la copie ne fonctionne pas sur la machine | Sans format, l'application vérifie la qualité de chaque piste, pas le contenu : seul l'essai sur la machine d'origine le confirme. | Recommence sur une autre disquette de destination. Si la disquette a un format connu, préfère la restauration secteur par secteur, qui compare la copie à l'original. |

## Calibration

| Ce qui se passe | Pourquoi | Que faire |
|---|---|---|
| `Calibration precomp : aucune mesure exploitable, profil inchangé.` | Les cylindres de test n'ont pas pu être relus. | Utilise une disquette double face en bon état. |
| En calibration par tête : `Calibration : le décalage ne varie pas avec la précompensation écrite, cette face n'a pas été écrite (tête ou circuit d'écriture défaillant ?).` | Cette tête n'a pas écrit : tête ou circuit d'écriture défaillant. | Fais contrôler le lecteur. Une calibration commune ne contourne pas le problème. |
| `Calibration impossible sur un flux (...)` | La calibration ne détermine pas la densité d'un flux. | Choisis une image à bits ou à secteurs de la même famille : ADF, IPF, HFE, IMG. |
| `Calibration non prise en charge pour une image haute densité (...)` | Les profils calibrés sont ceux des familles double densité. Sont reconnus comme haute densité : format gw à 500 ou 1 000 kbit/s comme `_hd`, `.1440` ou `raw.500`, format implicite d'un HDM, XDF, FDI, DIM, DCP, D2M ou D4M, ADF HD, IMD à 500 kbit/s, image secteur brute d'au moins 1 200 000 octets, IPF ou HFE à cellule courte. | Rien à faire : les boutons « Écriture rapide » et « Écriture lente » écrivent une image haute densité sans calibration. Voir [Formats et limites](Formats-et-limites). |
| Calibration « NON CONVERGÉE » | Le résidu reste hors tolérance après la dernière vérification aux cylindres cités dans le journal, ou ces cylindres n'ont pas pu y être relus (« non relu ») : la courbe ne suit pas la mesure, ou sa correction n'a pas été vérifiée. Les valeurs extrapolées ou plafonnées, signalées aussi, sont peu fiables. | Refais un test fin sur la zone, ou essaie une autre disquette. Voir [Précompensation et calibration](Précompensation-et-calibration). |

## Contrôle après écriture

| Ce qui se passe | Pourquoi | Que faire |
|---|---|---|
| `Contrôle de toutes les pistes non applicable (...)` | Format haute densité, GCR, secteurs durs ou lecteur 8 pouces : l'analyse de flux est calibrée pour le MFM double densité. | Rien à faire : l'écriture se fait sans ce contrôle. |
| `CONTRÔLE APRÈS ÉCRITURE : N/M pistes faibles, réécriture automatique non lancée (plus de la moitié des pistes)` | Format non MFM, disquette inadaptée ou lecteur en défaut. Aucune réécriture automatique n'est lancée. | Essaie une autre disquette, puis teste le lecteur dans l'onglet « Qualité & alignement ». |
| `CONTRÔLE APRÈS ÉCRITURE : N piste(s) encore faible(s) après P passe(s) de réécriture : ...` | Support fatigué. Une protection à bits faibles reste elle aussi signalée faible. | Réécris sur une autre disquette. |
| `CONTRÔLE APRÈS ÉCRITURE interrompu par une erreur gw ...` | gw a échoué pendant une passe de réécriture : les pistes de la passe restent faibles ou non remesurées. | Lis l'erreur gw dans le journal ; support fatigué ou lecteur en défaut. |

Le détail du contrôle et de ses seuils est dans [Contrôle après écriture](Contrôle-après-écriture).

## Si ça ne marche pas

Ton problème n'est pas dans cette page ?

1. Relis le journal depuis la ligne `>>> gw ...` de la commande en cause.
2. Clique sur « Exporter » pour enregistrer le journal dans un fichier `gw-log-AAAAMMJJ-HHMMSS.txt`.
3. Pour une restauration, garde aussi `<nom> - rapport.txt`.
4. Joins ces fichiers à ta demande d'aide, avec ton montage : modèle de carte, lecteur, nappe, réglage « Lecteur : ».

## Détails techniques

### Opération incomplète

gw s'arrête parfois avec le code 0 sans aller au bout, par exemple après `Command Failed: ...: Disk is Write Protected` : il affiche l'erreur et rend la main sans code d'erreur. L'application le détecte ainsi :

- **écriture** : gw imprime toujours une ligne de bilan quand il va au bout, vérification comprise (`All tracks verified`, `... tracks *not* verified (Reason: Verify ...)` ou `No tracks verified (Reason: Verify ...)`), quel que soit le nombre de pistes de l'image ; son absence avec le code 0 signale un arrêt prématuré ;
- **autres commandes** : moins de la moitié des pistes annoncées par la ligne `Reading`, `Writing` ou `Erasing` ont été vues.

Dans les deux cas, l'application affiche « ERREUR : opération incomplète, gw s'est arrêté après N piste(s) sur M annoncées avec le code 0. ... », vide la suite d'étapes prévue (contrôle, réécritures, calibration) et, pendant une restauration, l'arrête avec la raison « opération gw incomplète : disquette protégée en écriture, absente, ou lecteur en défaut ? Voir le journal ». Pendant la vérification de la destination d'une restauration, elle revient plutôt à l'encadré de changement de disquette.

### Codes retour de gw

- `0` : pas d'erreur signalée. C'est aussi le cas après un `Command Failed:`, et pour `gw info` quand la carte n'est pas trouvée (`  Not found`).
- `1` : erreur fatale, affichée par `** FATAL ERROR:` suivi du message (`Cannot find the Greaseweazle device`, `Sector image requires a disk format to be specified`, `Failed to verify Track C.T`...), ou erreur de firmware (`ERROR: ...`).

Un code non nul interrompt la suite d'étapes en cours (« Séquence interrompue : gw a retourné une erreur. ») et, pendant une restauration, l'arrête (« gw a retourné le code N, voir le journal »).

### Messages de la carte

Une ligne `Command Failed: <ordre>: <raison>` donne l'ordre refusé par la carte (`Seek`, `ReadFlux`, `WriteFlux`...) et la raison. Raisons les plus courantes : `Track 0 not found` (le lecteur ne signale pas la piste 0 : mauvais réglage « Lecteur : », lecteur non alimenté ou nappe mal branchée), `No Index` (aucun signal de tour : pas de disquette, moteur arrêté), `Disk is Write Protected` (disquette protégée en écriture).

### Couleurs du journal

| Couleur | Lignes concernées |
|---|---|
| Bleu | Commandes lancées (`>>> gw ...`). |
| Rouge | `FATAL`, `ERREUR`, `ERROR`, `ÉCHEC`, `FAILED`, `Command Failed`, `Write Protect`, `CRITIQUE`, `ILLISIBLE`, `introuvable`, `not found`, code retour non nul, `support fatigué`, `réécriture automatique non lancée`, `RESTAURATION ÉCHOUÉE`. |
| Orange | `Verify Failure`, `Retry #`, `retries`, `À SURVEILLER`, `DIFFÉRENT`, `Interrompu`, `non applicable`, `réécriture automatique désactivée`, `non convergée`, `Valeurs peu fiables`, `Écart à la courbe`, `Giving up`. |
| Vert | `All tracks verified`, code retour 0, `SAIN`, `IDENTIQUE`, `EXCELLENT`, `aucune piste n'a nécessité de retry`, `RESTAURATION RÉUSSIE`. |
| Gris | Lignes de piste de gw (`T0.0: ...`). |

Les lignes de synthèse du contrôle (« Contrôle complet », « Remesure après réécriture ») restent en blanc, même quand elles comptent zéro piste critique.
