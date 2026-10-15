# Dépannage

## En bref

Cette page classe les problèmes par étape : avant de commencer, à la lecture, à l'écriture, pendant une restauration, une calibration ou le contrôle après écriture. Dans chaque tableau, la première colonne décrit ce que vous constatez, en termes simples ou avec le message exact de l'application ; la deuxième en donne la cause ; la troisième indique la marche à suivre. La plupart des problèmes viennent du montage (mauvais réglage « Lecteur : », disquette protégée, absence de disquette) et se règlent sans rien endommager. Pour un terme inconnu, consultez le [Glossaire](Glossaire).

## Pas à pas : trouver la cause

1. **Lisez le journal**, la zone noire en bas de la fenêtre. Chaque commande y commence par une ligne bleue `>>> gw ...` et se termine par `<<< Terminé (code retour : N, ...)`. Les lignes en rouge signalent une erreur, en orange un point à surveiller, en vert un succès.
2. **Repérez la première ligne rouge** après la commande : elle indique en général la cause. Les suivantes en sont souvent la conséquence.
3. **Recherchez ce message ou ce symptôme** dans la section qui correspond à l'opération en cours.
4. **Corrigez, puis relancez.** Si le journal n'est pas visible, cliquez sur « Afficher journal » dans la barre du bas.
5. **Pour demander de l'aide**, cliquez sur « Exporter » dans la barre du bas : le journal est enregistré dans un fichier texte que vous pouvez joindre à votre demande. Ne cliquez pas sur « Vider » auparavant : ce bouton efface le journal.

## Exemple : l'écriture s'arrête dès la première piste

Vous écrivez `Workbench 1.3.adf` avec le bouton « ÉCRIRE LA DISQUETTE » de l'onglet « Écriture », sur le lecteur `A`, avec les réglages par défaut et sans calibration préalable. L'écriture s'arrête presque immédiatement et le journal affiche :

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
| `>>> gw write ...` | La commande lancée : écrire (`write`) sur le lecteur A (`--drive=A`), en effaçant chaque piste avant de l'écrire (`--pre-erase`), en effaçant aussi les pistes absentes de l'image (`--erase-empty`), avec 10 essais par piste (`--retries=10`), la précompensation du profil d'origine (`--precomp ...`) et le format Amiga (`--format=amiga.amigados`). Le détail des options figure dans [Écriture](Écriture). |
| `Format amiga.amigados`, `Writing c=0-79:h=0-1` | gw confirme le format et annonce les pistes à écrire : cylindres 0 à 79, têtes 0 et 1, soit 160 pistes. |
| `Precomp MFM, 0-:70ns, ...` | gw confirme la précompensation : 70 ns à partir du cylindre 0, 100 ns à partir du 40, 140 ns à partir du 65. |
| `T0.0: Erasing Track` | gw commence par effacer la piste 0 de la tête 0 (`T` cylindre `.` tête). |
| `Command Failed: ...: Disk is Write Protected` | La carte refuse l'opération : la disquette est protégée en écriture. Le mot du milieu, remplacé ici par `...`, est le nom de l'ordre refusé par la carte. |
| `<<< Terminé (code retour : 0, ...)` | gw s'est arrêté **sans** signaler d'erreur (code 0) : c'est son comportement habituel après un `Command Failed`. |
| `ERREUR : opération incomplète, ...` | L'application a constaté que gw n'a pas imprimé son bilan d'écriture : elle signale l'arrêt prématuré et n'enchaîne pas le contrôle des pistes. |
| `Contrôle après écriture interrompu.` | Le contrôle de toutes les pistes, prévu après l'écriture (« Contrôler toutes les pistes » est coché par défaut), est annulé, puisque l'écriture n'est pas allée jusqu'au bout. |

**Solution** : éjectez la disquette, fermez sa fenêtre de protection (voir « Déverrouiller une disquette » plus bas), réinsérez-la et relancez l'écriture. Rien n'a été écrit sur la disquette.

## Avant de commencer

| Ce qui se passe | Pourquoi | Que faire |
|---|---|---|
| Le bandeau affiche « ● gw.exe introuvable » ; le journal de démarrage affiche `gw.exe      : ABSENT - place ce script dans le répertoire de gw.exe` | `GreaseweazleGUI.exe` (ou le script) n'est pas dans le dossier de `gw.exe`. L'application ne cherche `gw.exe` que dans son propre dossier. | Copiez `GreaseweazleGUI.exe` à côté de `gw.exe` et relancez-le depuis cet emplacement. Voir [Installation](Installation). |
| Windows affiche « Windows a protégé votre ordinateur » ; l'antivirus bloque l'exécutable | Faux positif fréquent sur les exécutables produits par PS2EXE, et signature non reconnue par Windows. | Cliquez sur « Informations complémentaires », puis sur « Exécuter quand même ». Vous pouvez aussi utiliser le script `GreaseweazleGUI.ps1`, identique. Procédure pas à pas dans [Installation](Installation). |
| La carte n'est pas trouvée : « Tester le Greaseweazle » affiche `Device:` puis `  Not found` ; une autre commande affiche `** FATAL ERROR:` puis `Cannot find the Greaseweazle device` | Windows ne voit pas la carte : câble USB de charge uniquement, port USB défaillant, carte mal branchée. | Essayez un autre câble USB de données et un autre port, branché directement sur le PC. Laissez « COM : » vide. Vérifiez que la carte apparaît dans le Gestionnaire de périphériques, rubrique « Ports (COM et LPT) ». Attention : `Not found` s'affiche avec le code retour 0. |
| Un port est saisi dans « COM : » : le test de la carte affiche `  Not found`, les autres commandes se terminent par `** FATAL ERROR:` avec un message sur ce port | Le port saisi n'existe pas, n'est pas celui de la carte, ou un autre programme l'utilise déjà (une deuxième fenêtre de Greaseweazle Studio, par exemple). | Videz le champ « COM : » pour revenir à la détection automatique, fermez les autres programmes qui utilisent la carte, puis testez de nouveau. |
| Le test de la carte affiche ses informations (`Model:`, `Firmware:`...), puis `** FATAL ERROR:` | gw cherche en ligne la dernière version du firmware et n'y parvient pas, par exemple sans accès à Internet. | Sans conséquence : la carte répond. Vous pouvez continuer. |
| `ERROR: Device firmware version ... is unsupported` ou `ERROR: Device is in Firmware Update Mode` | Le firmware de la carte est trop ancien pour cette version de gw, ou la carte est restée en mode mise à jour. | Cochez « Mode expert », puis cliquez sur le bouton « Mise à jour firmware » de l'onglet « Outils ». Ne débranchez pas la carte pendant l'opération. |
| Le lecteur ne s'allume pas, son moteur ne tourne pas, et le journal affiche `Command Failed:` avec `Track 0 not found` ou `No Index` | Mauvais réglage « Lecteur : » : la carte s'adresse à un lecteur qui n'existe pas. Ou lecteur non alimenté. | Lecteur de PC après la torsade d'une nappe de PC : `A` ; avant la torsade ou sur nappe droite : `B` ; lecteur Amiga ou Shugart sur nappe droite : `0`, `1` ou `2`. Le tableau complet figure dans [Installation](Installation). Vérifiez l'alimentation du lecteur. En restauration, ce sont les réglages « Lecteur : » des cadres 1 et 2 qui s'appliquent. |
| Le voyant du lecteur reste allumé en permanence, dès la mise sous tension | Le plus souvent, la nappe est branchée à l'envers d'un côté. | Débranchez tout et retournez la nappe sur le connecteur en cause : la broche 1 de la nappe (fil de couleur) doit aller sur la broche 1 de la carte et du lecteur. |
| Le journal affiche `Command Failed:` avec `No Index`, alors que le lecteur est bien choisi | Aucune disquette dans le lecteur, ou disquette mal enfoncée : le lecteur ne détecte aucun tour. | Insérez la disquette jusqu'au déclic et relancez. |
| `Command Failed:` avec `Disk is Write Protected` | La disquette est protégée en écriture. | Voir « Déverrouiller une disquette » ci-dessous. |
| Il manque des onglets (« Conversion », « Comparaison », « Outils », « Délais », « Commande libre ») | « Mode expert » est décoché : seuls les six onglets d'usage courant sont affichés. | Cochez « Mode expert » dans le bandeau. |
| Les onglets sont grisés | Une commande gw est en cours, ou une restauration : les autres onglets sont verrouillés jusqu'à la fin. | Attendez la fin, ou cliquez sur « Arrêter ». |
| L'interface est en anglais | La langue d'affichage de Windows n'est pas le français. | Lancez l'application avec `-Language fr` (voir [Installation](Installation)). |
| « Aide » ou F1 n'ouvre rien | L'aide est ce wiki, ouvert dans le navigateur par défaut. | Vérifiez qu'un navigateur est installé et que le PC a accès à Internet. |

### Déverrouiller une disquette

- **3,5"** : dans un coin, un petit volet coulissant ouvre ou ferme un trou carré. Trou **ouvert** (on voit à travers) = disquette protégée, l'écriture est refusée. Trou **fermé** = écriture autorisée. Faites glisser le volet avec un ongle ou la pointe d'un stylo. Les disquettes haute densité ont un second trou, sans volet, dans l'autre coin : il indique la densité, ne le bouchez pas.
- **5,25"** : une encoche sur le bord. Encoche **couverte** (par un autocollant) = protégée ; découverte = écriture autorisée. Certaines disquettes du commerce n'ont pas d'encoche du tout : l'écriture y est impossible.

Procédez à l'inverse pour protéger un original avant de le lire : ainsi, même une erreur de manipulation ne peut pas l'effacer.

## Lecture (onglet « Lecture / Dump »)

| Ce qui se passe | Pourquoi | Que faire |
|---|---|---|
| Des lignes `T12.0: Giving up: 2 sectors missing` en orange, puis un bilan comme `Found 1758 sectors of 1760 (99%)` | gw n'a pas réussi à lire tous les secteurs de certaines pistes, même après ses essais : disquette abîmée, têtes du lecteur sales. | Nettoyez les têtes (« Mode expert », onglet « Outils », « NETTOYER », avec une disquette de nettoyage), augmentez « Essais : » et relancez la lecture. Pour archiver une disquette difficile, lisez-la aussi en `.scp`, avec le format `(auto)` ou « Flux brut (--raw) » coché : le flux conserve alors tout ce que le lecteur voit. |
| Toutes les pistes, ou presque, se terminent par `Giving up` | Le format choisi ne correspond pas à la disquette (disquette de PC lue en `amiga.amigados`, par exemple), ou la disquette n'est pas formatée. | Choisissez le bon format dans « Format : ». En cas de doute, lisez-la en `.scp` avec le format `(auto)` : gw enregistre le flux sans chercher de secteurs. |
| `** FATAL ERROR:` puis `Sector image requires a disk format to be specified` | Une image `.img`, `.ima` ou `.st` n'indique pas sa géométrie : gw a besoin du format. Un `.adf` n'est pas concerné (format Amiga par défaut). | Choisissez le format dans « Format : », par exemple `ibm.1440` pour une disquette PC haute densité, puis relancez. |
| `** FATAL ERROR:` puis `...: Unrecognised file suffix '...'` | L'extension du fichier de « Sortie : » n'est pas un type d'image connu de gw. gw affiche ensuite la liste des extensions connues. | Corrigez l'extension : `.scp` pour archiver, `.adf` pour une disquette Amiga, par exemple. |
| Message « Indique un fichier de sortie. » | Le champ « Sortie : » est vide. | Indiquez le fichier à créer, par exemple `D:\Archives\Ma disquette.scp`. |
| Le journal affiche `Lecture : flux avec un format, sans « Flux brut » : ...` | Lu avec un format, un `.scp` ou un `.raw` contient un flux reconstitué à partir des secteurs décodés : les pistes protégées ou illisibles ne sont pas conservées telles quelles. | Pour conserver le flux réel du disque, cochez « Flux brut (--raw) ». |
| Le journal affiche `Lecture : image secteur, --raw ignoré (gw le refuse pour ce type de fichier).` | « Flux brut (--raw) » n'a pas de sens pour une image secteur (`.adf`, `.img`, `.ima`, `.st`, `.dsk`). | Aucune action requise : la lecture se poursuit sans cette option. |
| `ERREUR : opération incomplète, gw s'est arrêté après 0 piste(s) ...` | gw s'est arrêté avant d'avoir lu la moitié des pistes annoncées, souvent après un `Command Failed` : absence de disquette, mauvais lecteur. | Lisez la ligne `Command Failed` située juste au-dessus et consultez la section « Avant de commencer ». |

## Écriture (onglets « Écriture » et « Bibliothèque »)

| Ce qui se passe | Pourquoi | Que faire |
|---|---|---|
| L'écriture s'arrête dès la première piste ; `Command Failed:` avec `Disk is Write Protected`, puis « opération incomplète » | La disquette est protégée en écriture. gw s'arrête avec le code 0 après la première piste. | Déverrouillez la disquette (voir plus haut) et relancez. L'exemple en haut de page détaille ce cas. |
| `ERREUR : opération incomplète, ...` sans autre message | gw s'est arrêté avec le code 0 sans imprimer son bilan d'écriture. | Vérifiez le lecteur, le câble USB et l'alimentation, puis relancez. |
| Des lignes `T12.1: Writing Track (Verify Failure: Retry #1)` en orange | gw relit chaque piste après l'avoir écrite ; cette relecture a échoué, il réécrit donc la piste. | Aucune action requise si l'écriture se termine par `All tracks verified` : les essais ont suffi. |
| `** FATAL ERROR:` puis `Failed to verify Track 12.1` | Après tous ses essais, gw n'a pas réussi à relire correctement cette piste : disquette usée ou abîmée, têtes sales. | Essayez une autre disquette. Nettoyez les têtes. Vous pouvez aussi augmenter « Essais : ». |
| Le bouton « ÉCRIRE LA DISQUETTE » n'est pas visible | Fenêtre trop basse : l'onglet « Écriture » défile. | Faites défiler l'onglet, agrandissez la fenêtre, ou cliquez sur « Masquer journal ». |
| « Écriture rapide » ou « Écriture lente » : fenêtre « Format requis » | Image secteur brute, IMG, IMA, ST ou DSK sans signature CPC : gw exige le format. | Choisissez le format dans l'onglet « Écriture », où l'image est sélectionnée, puis cliquez de nouveau sur le bouton. |
| « Écriture rapide » ou « Écriture lente » sans calibration, avec `Densité de l'image non établie` ou `Cellule de l'image hors de la plage mesurable` | Image autre qu'ADF, IPF, HFE ou image secteur brute avec format : le bouton remet son format à `(auto)` et l'écrit avec le profil courant. IPF ou HFE dont la cellule sort de 1 700 à 2 300 ns, comme un HFE converti d'une image C64 : la calibration ne sait pas la mesurer. | Pour calibrer la famille standard, cliquez sur « Calibrer » dans l'onglet « Écriture » avec une image double densité de la même famille, un ADF par exemple. |
| « Écriture rapide » ou « Écriture lente » sans calibration : `Secteurs durs ou lecteur 8 pouces (TG43) : ...` | L'analyse de flux est calibrée pour le MFM double densité. | Aucune action requise : l'écriture s'effectue avec le profil courant. |
| « Écriture rapide » ou « Écriture lente » annulée : `Écriture annulée : ...` | La calibration automatique a été refusée, interrompue, ou n'a donné aucune mesure exploitable. Refusée signifie que vous avez cliqué sur « Annuler » dans la fenêtre « Calibration precomp », appuyé sur Échap ou fermé cette fenêtre : le journal affiche alors `Écriture annulée : la calibration n'a pas été lancée.` | Lisez le journal. Pour écrire, cliquez de nouveau sur le bouton, puis sur « Lancer la calibration » (voir « Calibration » plus bas). Sans module d'analyse SCP, les boutons écrivent sans calibration automatique (voir [Installation](Installation), « Détails techniques »). |
| « Écriture rapide » ou « Écriture lente » : `Écriture annulée : la disquette à écrire n'a pas été remise après la calibration.` | Vous aviez coché la case « J'ai inséré une disquette sacrifiée : me redemander la disquette à écrire après la calibration ». À la fin de la calibration, la boîte « Calibration precomp » s'est affichée (« Calibration terminée. », puis « Retire la disquette sacrifiée du lecteur A et insère la disquette à écrire, puis clique OK pour écrire l'image. ») et vous avez cliqué sur « Annuler ». La calibration est terminée et enregistrée : seule l'image n'a pas été écrite. | Retirez la disquette sacrifiée, insérez la disquette à écrire, puis cliquez de nouveau sur le même bouton. La calibration existe désormais : l'image est écrite directement, sans nouvelle calibration ni nouvel avertissement. |
| L'image a été écrite sur la disquette sacrifiée au lieu de la disquette à écrire | Vous avez cliqué sur « OK » dans la boîte « Calibration precomp » qui annonce « Calibration terminée. », sans changer de disquette. L'application ne vérifie pas quelle disquette se trouve dans le lecteur : elle écrit l'image sur la disquette insérée. | Insérez la disquette à écrire et cliquez de nouveau sur le même bouton : la calibration est enregistrée, l'image est écrite sans nouvelle calibration. La disquette sacrifiée contient maintenant l'image, mais son support a été sollicité par les passes de calibration. |
| `Écriture lente : le champ Pistes ne sélectionne ni la tête 0 ni la tête 1.` | Le champ « Pistes : » contient un `h=` sans tête 0 ni 1. | Corrigez-le ou videz-le. |
| `Écriture lente : nombre de faces de l'image inconnu (...)` | Image IMG, ST, D64... avec « Effacer les pistes vides » coché, depuis l'onglet « Écriture » : l'application ne sait pas si la tête 1 doit être écrite. | Indiquez `h=0-1` (double face) ou `h=0` (simple face) dans « Pistes : », ou décochez « Effacer les pistes vides ». Le bouton « Écriture lente » de la bibliothèque la décoche automatiquement. |
| En écriture lente, les profils par tête ne sont plus appliqués | Une calibration commune plus récente existe pour la famille : elle prime. | Recalibrez avec « Écriture lente » cochée pour retrouver des profils par tête ; le bouton « Écriture lente » de la bibliothèque le fait automatiquement. La restauration, elle, ne refait jamais une calibration existante : elle applique alors la calibration commune aux deux têtes (voir « Restauration » ci-dessous). |

## Restauration (onglet « Restauration »)

Le déroulement normal est décrit dans [Restaurer une disquette](Restaurer-une-disquette). Lorsqu'une restauration échoue, l'encadré de l'onglet affiche « RESTAURATION ÉCHOUÉE : » suivi de la raison, l'étape concernée prend le symbole ✗, et le rapport `<nom> - rapport.txt` conserve le détail (voir [Configuration et fichiers](Configuration-et-fichiers)). Si l'échec survient pendant la lecture, l'encadré ajoute « Rien n'a été écrit : la disquette de destination n'a pas été touchée. »

**Au démarrage**

| Ce qui se passe | Pourquoi | Que faire |
|---|---|---|
| « Une opération est déjà en cours : attends sa fin ou clique « Arrêter ». » | Une commande gw, une calibration, un contrôle ou une suite d'étapes est déjà en cours. | Attendez la fin, ou cliquez sur « Arrêter », puis relancez. |
| « Restauration impossible : le module d'analyse de flux n'a pas pu être compilé, ... » | Le contrôle strict des pistes repose sur un module compilé au démarrage, dont la compilation a échoué sur ce PC. | Voir [Installation](Installation), « Détails techniques ». Le module est nécessaire à la restauration. |
| « Restauration non prise en charge avec « Secteurs durs » ou « TG43 » cochés ... » | Ces options de l'onglet « Écriture » s'appliquent aussi à la restauration, dont le contrôle est calibré pour le MFM double densité. | Décochez « Secteurs durs (--hard-sectors) » et « TG43 lecteur 8 pouces (--gen-tg43) » dans les « Options avancées » de l'onglet « Écriture ». |
| « Dossier de sauvegarde inaccessible : ... » | Le dossier du cadre « 3. Sauvegarde de l'original » ne peut pas être créé : chemin invalide, lecteur absent ou droits insuffisants. | Choisissez un autre dossier, ou videz le champ pour revenir à `Documents\Greaseweazle Studio\Restaurations`. |

**Pendant la lecture de l'original** (rien n'est écrit sur la destination)

| Ce qui se passe | Pourquoi | Que faire |
|---|---|---|
| L'original est illisible : « N secteur(s) illisible(s) sur l'original (pistes ...) : une copie fidèle est impossible. ... » | Même après 3 séries de 10 essais, gw n'a pas lu certains secteurs ; il a mis à leur place le motif `-=[BAD SECTOR]=-`, que l'application détecte. Une copie en l'état reproduirait l'erreur : la restauration s'arrête donc avant toute écriture. | Nettoyez les têtes du lecteur et relancez. Si la disquette est protégée contre la copie, choisissez « Copie exacte du flux (disquette protégée ou format inconnu) » dans « Format : ». |
| « gw n'a imprimé aucun bilan de secteurs : format incorrect, ou disquette illisible ? » | Le format choisi ne correspond pas à la disquette, ou rien n'a pu être lu. | Vérifiez le « Format : » du cadre 1 (pour une disquette Amiga double densité : `amiga.amigados`). Pour un format absent de la liste, choisissez la copie exacte du flux. |
| « la lecture n'a produit aucun fichier (disquette absente ou lecteur incorrect ?) » | gw n'a rien enregistré. | Vérifiez que l'original est dans le lecteur du cadre 1 et que ce lecteur est le bon. |
| « opération gw incomplète : disquette protégée en écriture, absente, ou lecteur en défaut ? Voir le journal » | gw s'est arrêté avant la fin, le plus souvent après un `Command Failed` (`No Index` : absence de disquette ; `Track 0 not found` : mauvais lecteur). | Lisez la ligne `Command Failed` du journal et consultez la section « Avant de commencer ». |
| Copie de flux : « lecture sans données exploitables : N piste(s) critique(s) sur M. Disquette vierge, lecteurs inversés ou têtes sales ? » | Plus de la moitié des pistes lues sont critiques, ou aucune n'est saine : il n'y a rien d'exploitable à recopier. | Vérifiez que l'original se trouve bien dans le lecteur du cadre 1 et que les lecteurs des cadres 1 et 2 ne sont pas inversés. Nettoyez les têtes. |
| Copie de flux : « flux haute densité : une copie de flux ne pourrait pas être contrôlée. ... » | Une copie de flux haute densité ne serait vérifiée par aucun mécanisme : ni précompensation, ni vérification gw, ni contrôle des pistes. | Choisissez le format haute densité (`amiga.amigados_hd` ou `ibm.1440`) pour une copie vérifiée secteur par secteur. |

**Au changement de disquette et avant l'écriture**

| Ce qui se passe | Pourquoi | Que faire |
|---|---|---|
| La restauration attend, avec un encadré jaune et un son d'alerte | Comportement normal : la lecture est terminée, l'application attend la disquette de destination. | Retirez l'original, rangez-le, insérez la disquette de destination, puis cliquez sur « Continuer ». |
| Retour à l'encadré jaune avec « Aucune disquette lisible n'a été détectée dans le lecteur de destination. » | Avant d'écrire, l'application lit le cylindre 0 de la destination ; le lecteur n'a rien pu lire du tout (absence de disquette, disquette mal enfoncée, mauvais lecteur). Une disquette neuve jamais formatée ne provoque pas ce message. | Insérez la disquette jusqu'au déclic, vérifiez le réglage « Lecteur : » du cadre 2, puis cliquez sur « Continuer ». |
| « ATTENTION : la disquette insérée a le même contenu que l'original sur le cylindre 0, c'est probablement l'ORIGINAL. ... » | Le début de la disquette insérée est identique à l'original : l'application refuse d'écrire, pour ne pas effacer votre original. | Retirez-la, insérez la disquette de destination, puis cliquez sur « Continuer ». S'il s'agit d'une ancienne copie de la même disquette et que vous souhaitez la remplacer, cliquez sur « Écraser quand même ». |
| Copie de flux sur un seul lecteur : « Copie de flux : l'application ne peut pas vérifier que la disquette insérée n'est pas l'original. ... » | Sans format, il n'y a pas de secteurs à comparer : l'application vous demande de confirmer vous-même. | Répondez « Oui » uniquement si l'original est rangé et la destination insérée. « Non » vous ramène à l'encadré jaune. |
| La fenêtre « Calibration precomp » s'affiche avant l'écriture, avec un compte à rebours | Aucune calibration n'existe encore pour la famille de l'image : le journal affiche `Restauration : calibration par tête en test fin (aucune calibration existante).` C'est le seul cas où la restauration calibre le lecteur. | Lisez la fenêtre, puis cliquez sur « Lancer la calibration ». Pour épargner la disquette de destination, cochez d'abord la case « J'ai inséré une disquette sacrifiée : me redemander la disquette de destination après la calibration » et remplacez la destination par une disquette sacrifiée, jamais l'original. Sans réponse, la calibration démarre seule au bout de 120 s avec la disquette insérée. Détail de la fenêtre dans « Calibration » plus bas. |
| « RESTAURATION ÉCHOUÉE : l'écriture n'a pas démarré (calibration refusée ou annulée ? voir le journal) » | La fenêtre « Calibration precomp » s'est affichée et vous avez cliqué sur « Annuler », appuyé sur Échap ou fermé la fenêtre : sans aucune calibration pour la famille de l'image, la restauration n'écrit pas. Le journal affiche aussi `Écriture annulée : la calibration n'a pas été lancée.` | Relancez la restauration (l'original est relu : gardez-le à portée de main) et cliquez sur « Lancer la calibration ». La calibration écrit un motif de test sur la disquette insérée : sur la destination, qui sera de toute façon entièrement réécrite, ou sur une disquette sacrifiée si vous cochez la case. Vous pouvez aussi calibrer avant la restauration : lecteur de destination choisi dans « Lecteur : » du bandeau, onglet « Écriture », image de la même famille, « Écriture lente » cochée, bouton « Calibrer ». |
| Après la calibration, l'encadré jaune revient : « Calibration terminée. Retire la disquette sacrifiée du lecteur A et insère la disquette de DESTINATION : tout son contenu sera remplacé. Elle sera de nouveau vérifiée avant l'écriture. Puis clique « Continuer ». » | Comportement normal : vous aviez coché la case « J'ai inséré une disquette sacrifiée ... ». La calibration est terminée (journal `Restauration : calibration terminée sur la disquette sacrifiée.`) et l'étape « Changer de disquette » revient pour remettre la destination. | Retirez la disquette sacrifiée, insérez la disquette de destination, puis cliquez sur « Continuer ». L'application lit de nouveau le cylindre 0 de la disquette insérée (elle refuse l'original), puis écrit sans recalibrer. |
| La copie a été écrite sur la disquette sacrifiée | Vous avez cliqué sur « Continuer » sans remettre la destination. La vérification du cylindre 0 refuse seulement l'original : elle ne reconnaît pas une disquette sacrifiée, qui est donc acceptée comme destination. | Si la restauration a réussi, la disquette sacrifiée contient une copie valable, mais son support a été sollicité par les passes de calibration. Pour obtenir la copie sur la bonne disquette, relancez la restauration avec la disquette de destination : la calibration est enregistrée et ne sera pas refaite. |
| « RESTAURATION ÉCHOUÉE : opération gw incomplète : disquette protégée en écriture, absente, ou lecteur en défaut ? Voir le journal », pendant la calibration ou l'écriture | Le plus souvent, la disquette insérée est protégée en écriture : le journal montre `Command Failed:` avec `Disk is Write Protected`. Pendant la calibration, il s'agit de la destination, ou de la disquette sacrifiée si vous avez coché la case. | Déverrouillez la disquette en cause (voir « Déverrouiller une disquette ») et relancez toute la restauration : l'original est relu, gardez-le à portée de main. Les fichiers de la nouvelle tentative ne remplacent pas ceux de la première (suffixe « (2) » si vous reprenez le même nom). |

**Après l'écriture**

| Ce qui se passe | Pourquoi | Que faire |
|---|---|---|
| Étape « Calibrer le lecteur si nécessaire » marquée ! « faite, non convergée sur une tête : voir le journal » | La calibration d'une tête n'a pas atteint sa tolérance. La restauration continue : le contrôle et la comparaison jugent le résultat. | Si la restauration réussit, aucune action n'est requise. Sinon, voir « Calibration » plus bas. Les restaurations suivantes réutiliseront cette calibration sans la refaire : pour la refaire, cliquez sur « Calibrer » dans l'onglet « Écriture », « Écriture lente » cochée, avant la prochaine restauration. |
| Étape « Calibrer le lecteur si nécessaire » marquée ! avec une réserve, par exemple « calibration existante (par tête), pas de recalibration ; mesurée sur le lecteur A » | La restauration a utilisé la calibration existante sans la refaire, mais cette calibration présente une réserve : « mesurée sur le lecteur A » (un autre lecteur que celui de la destination), « non convergée », ou « mesurée sur le contenu d'une image, avant le motif de test » (ancienne méthode). Le journal l'indique aussi, par exemple : `Remarque sur cette calibration : mesurée sur le lecteur A. Pour la refaire, lance « Calibrer » dans l'onglet Écriture, « Écriture lente » cochée, avant la restauration.` Dans le rapport, l'étape est marquée `[!]`, suivie du même détail. | Si la restauration réussit, aucune action n'est requise. Sinon, ou pour lever la réserve, refaites la calibration avant la prochaine restauration : lecteur de destination choisi dans « Lecteur : » du bandeau, onglet « Écriture », image de la même famille, « Écriture lente » cochée, bouton « Calibrer ». À l'écran, le texte de l'étape peut être tronqué : survolez-la avec la souris pour l'afficher en entier. |
| Étape « Calibrer le lecteur si nécessaire » marquée ✓ « calibration existante (commune aux deux têtes), pas de recalibration » | La famille de l'image n'a qu'une calibration commune, ou ses courbes par tête sont antérieures à la calibration commune : la restauration applique la calibration commune aux deux têtes et ne la refait pas. | Aucune action requise. Pour obtenir une calibration par tête, cliquez sur « Calibrer » dans l'onglet « Écriture », « Écriture lente » cochée, avant la prochaine restauration. |
| « RESTAURATION ÉCHOUÉE : N piste(s) faible(s) : ... » | Après les 5 passes de réécriture, des pistes de la copie restent faibles : disquette de destination fatiguée. | Recommencez sur une autre disquette de destination. Si le problème persiste, nettoyez les têtes du lecteur. |
| « RESTAURATION ÉCHOUÉE : N secteur(s) différent(s) sur M, dont K non relu(s) du premier coup ; pistes ... » | La copie, relue sans nouvel essai, ne correspond pas à l'original sur ces secteurs. Une bonne copie doit se relire du premier coup. | Recommencez sur une autre disquette de destination ; nettoyez les têtes si le problème se répète. Les pistes en cause figurent dans le rapport. |
| « RESTAURATION ÉCHOUÉE : relecture de la copie impossible » | gw n'a rien enregistré à la relecture finale. | Vérifiez le lecteur et relancez ; le journal indique la cause. |
| « RESTAURATION ÉCHOUÉE : gw a retourné le code N, voir le journal » ou « erreur gw pendant le contrôle des pistes » | gw s'est arrêté sur une erreur, par exemple `Failed to verify Track ...` à l'écriture. | Lisez la première ligne rouge du journal et recherchez-la dans cette page. |
| « RESTAURATION ÉCHOUÉE : interrompue par l'utilisateur », « annulée par l'utilisateur » ou « fenêtre fermée pendant la restauration » | Vous avez cliqué sur « Arrêter » ou « Annuler », ou fermé la fenêtre en confirmant. | Si l'écriture avait commencé, la disquette de destination est incomplète : relancez une restauration. |
| « RESTAURATION ÉCHOUÉE : séquence arrêtée sans suite, voir le journal » | Un garde-fou de l'application a arrêté une suite d'étapes restée bloquée. | Relancez. Si cela se reproduit, exportez le journal (« Exporter ») et joignez-le à votre demande d'aide. |
| Copie de flux « RESTAURATION RÉUSSIE », mais la copie ne fonctionne pas sur la machine | Sans format, l'application vérifie la qualité de chaque piste, pas le contenu : seul un essai sur la machine d'origine permet de le confirmer. | Recommencez sur une autre disquette de destination. Si la disquette a un format connu, privilégiez la restauration secteur par secteur, qui compare la copie à l'original. |

## Calibration

| Ce qui se passe | Pourquoi | Que faire |
|---|---|---|
| La fenêtre « Calibration precomp » s'affiche avec un son d'alerte et une ligne orange « Sans réponse, la calibration démarre automatiquement dans 120 s. » | Comportement normal. Avant chaque calibration (bouton « Calibrer » de l'onglet « Écriture » ; « Écriture rapide » ou « Écriture lente » de la bibliothèque quand une calibration manque ou doit être refaite ; restauration sans calibration existante), l'application rappelle que la calibration écrit le motif de test sur les mêmes pistes à chaque passe : « Ces écritures répétées sollicitent le support magnétique et peuvent le fatiguer. » | Calibration seule : insérez une disquette sacrifiée (une disquette sans valeur que vous acceptez d'user, voir le [Glossaire](Glossaire)), puis cliquez sur « Lancer la calibration » ou appuyez sur Entrée. Avant une écriture : pour épargner la disquette, cochez la case « J'ai inséré une disquette sacrifiée : me redemander la disquette à écrire après la calibration » (pendant une restauration : « ... la disquette de destination ... »), remplacez la disquette par une disquette sacrifiée, jamais l'original, puis cliquez sur « Lancer la calibration » ; l'application vous redemande la bonne disquette à la fin. Pour renoncer : « Annuler », Échap ou la croix de la fenêtre. Voir [Précompensation et calibration](Précompensation-et-calibration). |
| La ligne orange devient « Compte à rebours arrêté : insère la disquette sacrifiée, puis clique « Lancer la calibration ». » | Vous avez coché la case « J'ai inséré une disquette sacrifiée ... » : l'application considère que vous êtes devant l'écran et ne lance plus la calibration d'elle-même, même si vous décochez ensuite la case. | Insérez la disquette sacrifiée, puis cliquez sur « Lancer la calibration ». Si vous décochez la case, la calibration utilise la disquette insérée et l'application ne vous redemande pas de disquette à la fin. Rien ne démarre sans votre clic. |
| Le journal affiche `Calibration : avertissement validé automatiquement après 120 s sans réponse.` | La fenêtre « Calibration precomp » est restée 120 s sans réponse, par exemple pendant votre absence : la calibration a démarré comme sur un clic sur « Lancer la calibration », avec la disquette insérée. Pendant une restauration, il s'agit de la disquette de destination ; depuis la bibliothèque, de la disquette à écrire ; avec « Calibrer », de la disquette présente dans le lecteur. | Restauration ou bibliothèque : aucune action requise si l'opération réussit. La disquette a reçu le motif de test à chaque passe, puis l'image, vérifiée comme d'habitude. Si l'écriture échoue ou si des pistes restent faibles, recommencez sur une autre disquette : la calibration est enregistrée et ne sera pas refaite. « Calibrer » seul : les cylindres de test de la disquette insérée ont été écrasés, son contenu d'origine y est perdu. Pour éviter ce cas, ne laissez jamais une disquette de valeur dans un lecteur sans la protéger en écriture (voir « Déverrouiller une disquette ») : gw refuse alors d'y écrire. |
| `Calibration precomp : aucune mesure exploitable, profil inchangé.` | Les cylindres de test n'ont pas pu être relus. | Utilisez une disquette double face en bon état. |
| En calibration par tête : `Calibration : le décalage ne varie pas avec la précompensation écrite, cette face n'a pas été écrite (tête ou circuit d'écriture défaillant ?).` | Cette tête n'a pas écrit : tête ou circuit d'écriture défaillant. | Faites contrôler le lecteur. Une calibration commune ne contourne pas le problème. |
| `Calibration impossible sur un flux (...)` | La calibration ne détermine pas la densité d'un flux. | Choisissez une image à bits ou à secteurs de la même famille : ADF, IPF, HFE, IMG. |
| `Calibration non prise en charge pour une image haute densité (...)` | Les profils calibrés sont ceux des familles double densité. Sont reconnus comme haute densité : format gw à 500 ou 1 000 kbit/s comme `_hd`, `.1440` ou `raw.500`, format implicite d'un HDM, XDF, FDI, DIM, DCP, D2M ou D4M, ADF HD, IMD à 500 kbit/s, image secteur brute d'au moins 1 200 000 octets, IPF ou HFE à cellule courte. | Aucune action requise : les boutons « Écriture rapide » et « Écriture lente » écrivent une image haute densité sans calibration. Voir [Formats et limites](Formats-et-limites). |
| Calibration « NON CONVERGÉE » | Le résidu reste hors tolérance après la dernière vérification aux cylindres cités dans le journal, ou ces cylindres n'ont pas pu y être relus (« non relu ») : la courbe ne suit pas la mesure, ou sa correction n'a pas été vérifiée. Les valeurs extrapolées ou plafonnées, signalées elles aussi, sont peu fiables. | Refaites un test fin sur la zone, ou essayez une autre disquette. Voir [Précompensation et calibration](Précompensation-et-calibration). |

## Contrôle après écriture

| Ce qui se passe | Pourquoi | Que faire |
|---|---|---|
| `Contrôle de toutes les pistes non applicable (...)` | Format haute densité, GCR, secteurs durs ou lecteur 8 pouces : l'analyse de flux est calibrée pour le MFM double densité. | Aucune action requise : l'écriture s'effectue sans ce contrôle. |
| `CONTRÔLE APRÈS ÉCRITURE : N/M pistes faibles, réécriture automatique non lancée (plus de la moitié des pistes)` | Format non MFM, disquette inadaptée ou lecteur en défaut. Aucune réécriture automatique n'est lancée. | Essayez une autre disquette, puis testez le lecteur dans l'onglet « Qualité & alignement ». |
| `CONTRÔLE APRÈS ÉCRITURE : N piste(s) encore faible(s) après P passe(s) de réécriture : ...` | Support fatigué. Une protection à bits faibles reste elle aussi signalée faible. | Réécrivez l'image sur une autre disquette. |
| `CONTRÔLE APRÈS ÉCRITURE interrompu par une erreur gw ...` | gw a échoué pendant une passe de réécriture : les pistes de la passe restent faibles ou non remesurées. | Lisez l'erreur gw dans le journal ; support fatigué ou lecteur en défaut. |

Le détail du contrôle et de ses seuils figure dans [Contrôle après écriture](Contrôle-après-écriture).

## En cas de problème

Si votre problème ne figure pas dans cette page :

1. Relisez le journal depuis la ligne `>>> gw ...` de la commande en cause.
2. Cliquez sur « Exporter » pour enregistrer le journal dans un fichier `gw-log-AAAAMMJJ-HHMMSS.txt`.
3. Pour une restauration, conservez aussi `<nom> - rapport.txt`.
4. Joignez ces fichiers à votre demande d'aide, avec la description de votre montage : modèle de carte, lecteur, nappe, réglage « Lecteur : ».

## Détails techniques

### Opération incomplète

gw s'arrête parfois avec le code 0 sans aller jusqu'au bout, par exemple après `Command Failed: ...: Disk is Write Protected` : il affiche l'erreur et rend la main sans code d'erreur. L'application le détecte ainsi :

- **écriture** : gw imprime toujours une ligne de bilan lorsqu'il va jusqu'au bout, vérification comprise (`All tracks verified`, `... tracks *not* verified (Reason: Verify ...)` ou `No tracks verified (Reason: Verify ...)`), quel que soit le nombre de pistes de l'image ; son absence avec le code 0 signale un arrêt prématuré ;
- **autres commandes** : moins de la moitié des pistes annoncées par la ligne `Reading`, `Writing` ou `Erasing` ont été vues.

Dans les deux cas, l'application affiche « ERREUR : opération incomplète, gw s'est arrêté après N piste(s) sur M annoncées avec le code 0. ... », vide la suite d'étapes prévue (contrôle, réécritures, calibration) et, pendant une restauration, l'arrête avec la raison « opération gw incomplète : disquette protégée en écriture, absente, ou lecteur en défaut ? Voir le journal ». Pendant la vérification de la destination d'une restauration, elle revient plutôt à l'encadré de changement de disquette.

### Avertissement avant une calibration

Toute calibration commence par la fenêtre « Calibration precomp » : bouton « Calibrer » de l'onglet « Écriture », boutons « Écriture rapide » et « Écriture lente » de la bibliothèque quand la calibration de la famille de l'image manque ou doit être refaite, restauration sans calibration existante.

- **Texte** : avant une écriture, « Calibration automatique avant l'écriture : la disquette insérée reçoit d'abord le motif de test, puis l'image. » ; puis la description de la calibration (lecteur, image, famille, cylindres de test, durée estimée) et « ATTENTION : la calibration écrit le motif de test sur les mêmes pistes à chaque passe (5 passes prévues). Ces écritures répétées sollicitent le support magnétique et peuvent le fatiguer. »
- **Calibration seule** (« Calibrer ») : « Insère de préférence une disquette sacrifiée (vierge ou sans valeur), puis valide. », sans case à cocher.
- **Avant une écriture** : « Pour épargner la disquette à écrire, coche la case ci-dessous (le compte à rebours s'arrête), remplace-la par une disquette sacrifiée (sans valeur, jamais l'original), puis clique « Lancer la calibration » : après la calibration, l'application te demandera de remettre la disquette à écrire. Sinon, la calibration utilise la disquette insérée. » (pendant une restauration : « la disquette de destination »), puis la case « J'ai inséré une disquette sacrifiée : me redemander la disquette à écrire après la calibration » (bibliothèque) ou « J'ai inséré une disquette sacrifiée : me redemander la disquette de destination après la calibration » (restauration).
- **Compte à rebours** : 120 s, y compris pour « Calibrer » seul. À zéro, la calibration démarre comme sur un clic sur « Lancer la calibration » (`Calibration : avertissement validé automatiquement après 120 s sans réponse.`), pour qu'une restauration ou une écriture lancée depuis la bibliothèque ne reste pas bloquée en votre absence. Cocher la case arrête le compte à rebours, qui ne reprend pas.
- **Boutons** : « Lancer la calibration » (Entrée) ; « Annuler » (Échap ou croix de la fenêtre), qui n'écrit rien. Avant une écriture, le journal affiche alors `Écriture annulée : la calibration n'a pas été lancée.`
- **Case cochée** : le journal affiche `Calibration sur une disquette sacrifiée : la disquette à écrire sera redemandée avant l'écriture.` (ou `la disquette de destination` pendant une restauration). La calibration est enregistrée dès qu'elle se termine, puis :
  - bibliothèque : une boîte « Calibration precomp », sans compte à rebours, demande de remettre la disquette à écrire ; « OK » écrit l'image sur la disquette insérée, « Annuler » n'écrit rien (`Écriture annulée : la disquette à écrire n'a pas été remise après la calibration.`) ;
  - restauration : l'étape « Changer de disquette » revient, « Continuer » relance la vérification du cylindre 0 (l'original est refusé), puis l'écriture, sans recalibrer.

La disquette sacrifiée n'est vérifiée à aucun moment avant la calibration : n'utilisez jamais l'original comme disquette sacrifiée. Quand la disquette est remise, seule la restauration vérifie la disquette insérée, et elle ne refuse que l'original : une disquette sacrifiée oubliée dans le lecteur reçoit l'image (bibliothèque) ou la copie (restauration).

### Calibration pendant une restauration

La restauration ne refait jamais une calibration existante. Pour la famille de l'image, elle utilise les courbes par tête si elles sont à jour (au moins aussi récentes que la calibration commune), sinon la courbe commune pour les deux têtes, selon la même règle que l'écriture lente. Elle ne calibre le lecteur, par tête et en test fin, que si la famille n'a aucune calibration.

| Situation | Étape « Calibrer le lecteur si nécessaire » | Journal |
|---|---|---|
| Courbes par tête à jour, sans réserve | ✓ « calibration existante (par tête), pas de recalibration » | `Restauration : calibration existante utilisée (par tête), le lecteur n'est pas recalibré.` |
| Courbe commune seulement, sans réserve | ✓ « calibration existante (commune aux deux têtes), pas de recalibration » | `Restauration : calibration existante utilisée (commune aux deux têtes), le lecteur n'est pas recalibré.` |
| Calibration existante avec réserve | ! même texte, suivi de la réserve, par exemple « ; mesurée sur le lecteur A » | Même ligne, puis `Remarque sur cette calibration : ...` |
| Aucune calibration | ✓ « faite (aucune calibration existante) », ou « faite sur une disquette sacrifiée (aucune calibration existante) » ; ! « faite, non convergée sur une tête : voir le journal » si une tête n'a pas convergé | `Restauration : calibration par tête en test fin (aucune calibration existante).` |
| Format haute densité ou copie de flux | – « non applicable ... » | Pas de calibration. |

Les réserves possibles sont « mesurée sur le lecteur A » (lecteur différent de celui de la destination), « non convergée » et « mesurée sur le contenu d'une image, avant le motif de test ». Elles sont seulement signalées : la calibration n'est pas refaite. Les boutons « Écriture rapide » et « Écriture lente » de la bibliothèque, eux, refont toujours une calibration mesurée sur le contenu d'une image, et l'écriture lente refait des courbes par tête antérieures à la calibration commune.

### Codes retour de gw

- `0` : pas d'erreur signalée. C'est aussi le cas après un `Command Failed:`, et pour `gw info` quand la carte n'est pas trouvée (`  Not found`).
- `1` : erreur fatale, affichée par `** FATAL ERROR:` suivi du message (`Cannot find the Greaseweazle device`, `Sector image requires a disk format to be specified`, `Failed to verify Track C.T`...), ou erreur de firmware (`ERROR: ...`).

Un code non nul interrompt la suite d'étapes en cours (« Séquence interrompue : gw a retourné une erreur. ») et, pendant une restauration, l'arrête (« gw a retourné le code N, voir le journal »).

### Messages de la carte

Une ligne `Command Failed: <ordre>: <raison>` donne l'ordre refusé par la carte (`Seek`, `ReadFlux`, `WriteFlux`...) et la raison. Raisons les plus courantes : `Track 0 not found` (le lecteur ne signale pas la piste 0 : mauvais réglage « Lecteur : », lecteur non alimenté ou nappe mal branchée), `No Index` (aucun signal de tour : absence de disquette, moteur arrêté), `Disk is Write Protected` (disquette protégée en écriture).

### Couleurs du journal

| Couleur | Lignes concernées |
|---|---|
| Bleu | Commandes lancées (`>>> gw ...`). |
| Rouge | `FATAL`, `ERREUR`, `ERROR`, `ÉCHEC`, `FAILED`, `Command Failed`, `Write Protect`, `CRITIQUE`, `ILLISIBLE`, `introuvable`, `not found`, code retour non nul, `support fatigué`, `réécriture automatique non lancée`, `RESTAURATION ÉCHOUÉE`. |
| Orange | `Verify Failure`, `Retry #`, `nécessité de nouveaux essais`, `À SURVEILLER`, `DIFFÉRENT`, `Interrompu`, `non applicable`, `réécriture automatique désactivée`, `non convergée`, `Valeurs peu fiables`, `Écart à la courbe`, `Giving up`. |
| Vert | `All tracks verified`, code retour 0, `SAIN`, `IDENTIQUE`, `EXCELLENT`, `aucune piste n'a nécessité de nouvel essai`, `RESTAURATION RÉUSSIE`. |
| Gris | Lignes de piste de gw (`T0.0: ...`). |

Les lignes de synthèse du contrôle (« Contrôle complet », « Remesure après réécriture ») restent en blanc, même lorsqu'elles comptent zéro piste critique.
