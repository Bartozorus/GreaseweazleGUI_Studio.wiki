# Greaseweazle Studio

Greaseweazle Studio est une application Windows qui pilote une carte Greaseweazle pour écrire, sauvegarder, restaurer et vérifier des disquettes, sans saisir de commande. Vous choisissez une tâche : l'application règle les options, lance les commandes et note chaque étape dans son journal. Conçue d'abord pour l'Amiga, elle accepte tous les formats pris en charge par Greaseweazle.

Ce wiki décrit la version 12.14. Les nouveautés de chaque version sont dans le [CHANGELOG](https://github.com/Bartozorus/GreaseweazleGUI_Studio/blob/main/CHANGELOG.md). Depuis la 12.12, un rail de navigation, à gauche de la fenêtre, remplace la rangée d'onglets : si vous connaissez une version précédente, [Où sont passés les onglets ?](Premiers-pas#où-sont-passés-les-onglets-) dit où trouver chaque page.

![La page « Accueil » : une carte par tâche courante](images/accueil.png)

*La page « Accueil » : le rail de navigation à gauche, la pastille du matériel en haut à droite et une carte par tâche courante.*

## Le Greaseweazle

Le Greaseweazle est une carte électronique conçue par Keir Fraser. Elle se branche d'un côté sur un port USB du PC, de l'autre sur un lecteur de disquette ordinaire, et lit ou écrit le signal magnétique tel quel, piste par piste. Elle copie ainsi des disquettes que le PC ne sait pas lire seul, comme celles de l'Amiga, et même des disquettes protégées contre la copie.

La carte se pilote avec `gw.exe`, les « Greaseweazle host tools », en ligne de commande. Greaseweazle Studio s'appuie sur `gw.exe` : chaque bouton construit la commande `gw`, l'affiche dans le journal, puis la lance.

## Ce qu'il vous faut

- Une carte Greaseweazle et son câble USB.
- Un lecteur de disquette, son alimentation et une nappe 34 broches. Sur une nappe de PC avec torsade (twist), le lecteur est « A » ou « B ». Sur une nappe droite, typique d'un lecteur Amiga, il est « 0 » à « 3 ». Choisissez-le dans la page « Lecteurs », liste « Lecteur qui écrit les disquettes : » : l'application ne reconnaît pas le lecteur branché, mais vous pouvez nommer vos lecteurs.
- Des disquettes : celles à lire, des vierges pour écrire et, si possible, une disquette sans valeur réservée à la calibration du lecteur, la [disquette sacrifiée](Glossaire). La calibration réécrit plusieurs fois les mêmes pistes et peut fatiguer la disquette qui la subit.
- Pour l'entretien du lecteur, une disquette de nettoyage, jamais une vraie disquette : voir [Nettoyer les têtes](Nettoyer-les-têtes).
- Un PC sous Windows 10 ou 11.
- `gw.exe`, tiré de l'archive Windows d'une [release Greaseweazle](https://github.com/keirf/greaseweazle/releases). L'application est développée et testée avec la version 1.23, et se place dans le même dossier que `gw.exe`.

## Par où commencer

1. Installez l'application : [Installation](Installation).
2. Suivez les [Premiers pas](Premiers-pas) : premier lancement, test de la carte, puis deux exemples complets, écrire un jeu Amiga et sauvegarder une disquette.
3. Dans l'application, la touche F1 ou le bouton « Aide » ouvrent la page de ce wiki qui correspond à la page affichée.
4. Pour un terme inconnu, consultez le [Glossaire](Glossaire). Pour un message d'erreur, consultez le [Dépannage](Dépannage).

Le rail, à gauche de la fenêtre, mène à cinq rubriques : « Accueil », « Bibliothèque », « Disquettes », « Lecteurs » et « Paramètres » ; « Journal », en bas du rail, affiche ou masque le journal. Toutes les pages sont proposées sans le mode expert, sauf « Délais » et « Commande libre », qui l'activent d'elles-mêmes quand vous les ouvrez : voir [Se repérer dans la fenêtre](Premiers-pas#se-repérer-dans-la-fenêtre).

## Que voulez-vous faire ?

Le chemin se lit depuis le rail : « Disquettes > Vérifier » signifie « cliquez sur Disquettes dans le rail, puis sur la carte Vérifier ».

| Objectif | Où, dans l'application | Guide |
|---|---|---|
| Copier une disquette d'origine, précieuse ou fatiguée, sur une disquette vierge, avec les contrôles les plus stricts | Disquettes > Restaurer | [Restaurer une disquette](Restaurer-une-disquette) |
| Écrire un jeu de la Bibliothèque (ADF, IPF, SCP...) sur une disquette, par exemple un jeu Amiga | Bibliothèque, puis « Écrire sur disquette » | [Premiers pas](Premiers-pas) (exemple A), puis [Écrire une image](Écriture) |
| Écrire une image choisie dans un fichier, en réglant chaque option | Disquettes, lien « Écrire une image choisie dans un fichier… » | [Écrire une image](Écriture#avec-le-bouton--écrire-la-disquette-) |
| Sauvegarder une disquette dans un fichier : SCP pour archiver, ADF pour un émulateur | Disquettes > Sauvegarder | [Premiers pas](Premiers-pas) (exemple B), puis [Rubriques et pages](Autres-onglets) |
| Vérifier l'état d'une disquette ou d'un lecteur, régler l'alignement d'un lecteur | Disquettes > Vérifier | [Qualité et alignement](Qualité-et-alignement) |
| Régler le capteur de piste 0 d'un lecteur démonté, puis contrôler qu'il lit les bons cylindres | Lecteurs, bouton « Assistant d'alignement… » | [Assistant d'alignement](Assistant-d'alignement) |
| Comparer une disquette à une image, convertir une image | Disquettes > Comparer, Disquettes > Convertir | [Rubriques et pages](Autres-onglets#pages-techniques) |
| Vérifier que la carte répond et voir quelles connexions répondent | Lecteurs, bouton « Tester le Greaseweazle » | [Premiers pas](Premiers-pas) |
| Nommer vos lecteurs de disquette, choisir le lecteur qui lira vos disquettes, voir et gérer leurs calibrations | Lecteurs | [Lecteurs](Autres-onglets#lecteurs) |
| Calibrer le lecteur pour un type de disquette, double ou haute densité, sans image, ou afficher la courbe de ce type | Lecteurs, bouton « Calibrer le lecteur qui écrit… » | [Calibrer depuis l'Accueil](Précompensation-et-calibration#calibrer-depuis-laccueil) |
| Choisir le jitter maximal d'une piste saine, donc le nombre de pistes que l'écriture lente réécrit | Paramètres, thème « Contrôle et qualité » | [Qualité et alignement](Qualité-et-alignement#régler-le-jitter) |
| Changer un réglage durable de l'application, ou les rétablir tous | Paramètres | [Paramètres](Autres-onglets#paramètres) |
| Nettoyer les têtes du lecteur avec une disquette de nettoyage | Disquettes > Nettoyer | [Nettoyer les têtes](Nettoyer-les-têtes) |
| Comprendre la calibration du lecteur et ses résultats | — | [Précompensation et calibration](Précompensation-et-calibration) |
| Effacer une disquette, mettre à jour le firmware, envoyer une commande gw | Lecteurs, liens « Outils de la carte et du lecteur… » et « Commande libre… » | [Rubriques et pages](Autres-onglets#pages-techniques) |
| Savoir ce qu'une fonction accepte : haute densité, GCR, secteurs durs, TG43 | — | [Formats et limites](Formats-et-limites) |

Les cartes de la page « Accueil » restent un raccourci vers les tâches courantes : voir [Les cartes de l'Accueil](Premiers-pas#les-cartes-de-laccueil).

Une image est un fichier qui contient tout le contenu d'une disquette. ADF, IPF et SCP sont des types d'images, que le [Glossaire](Glossaire) distingue.

## Ce que fait l'application

- **Navigation par un rail.** Depuis la 12.12, un rail à gauche de la fenêtre mène aux cinq rubriques, et une bande au-dessus de chaque page donne son titre et ramène à la page d'entrée de sa rubrique. Pendant une écriture, une lecture, une mesure ou une calibration, vous pouvez ouvrir une autre page : l'entrée « En cours… » du rail ramène à l'opération : [Se repérer dans la fenêtre](Premiers-pas#se-repérer-dans-la-fenêtre).
- **Écriture d'un jeu en trois étapes.** Dans la Bibliothèque, « Écrire sur disquette » ouvre la page « Écrire » : les lecteurs et la disquette, la façon d'écrire (« Rapide », « Soignée » ou « Sur mesure »), puis « Ce qui va se passer », une ligne par étape. Pendant l'écriture, chaque étape est cochée quand elle est faite ; un écran de fin donne le résultat, la carte des pistes et la suite à donner : [La page « Écrire »](Écriture#la-page--écrire-). L'onglet « Écriture » garde toutes les options pour une écriture réglée à la main : [Écrire une image](Écriture).
- **Écriture contrôlée.** L'écriture « Soignée », dite écriture lente dans l'onglet « Écriture », écrit chaque face avec sa propre précompensation, relit toutes les pistes et réécrit seulement les pistes faibles : [Écriture lente](Écriture-lente), [Contrôle après écriture](Contrôle-après-écriture).
- **Contenu vérifié par l'application.** Depuis la 12.12, le contrôle compare chaque piste relue au flux que gw tire de l'image. Pour une image ADF, et pour les pistes ordinaires d'une image IPF, cette comparaison décide : une piste dont le contenu diffère de l'image est réécrite, et déclarée illisible si elle diffère encore après la dernière passe : [Vérification du contenu](Contrôle-après-écriture#vérification-du-contenu).
- **Écriture pour un lecteur cible : tête entière corrigée.** Depuis la 12.13, quand le facteur de la disquette d'une tête n'a pas été mesuré, ou seulement par la marge, et que le contrôle relit toute cette tête écartée de l'attendu, ses pistes sont réécrites avec une précompensation corrigée, gardée seulement si la relecture se rapproche de l'attendu. Le score compte la tendance de chaque tête. Voir [Contrôle après écriture](Contrôle-après-écriture#correction-dune-tête-entière-écartée-de-lattendu).
- **Bibliothèque triable par colonne.** Depuis la 12.13, en affichage « Détails », un clic sur un en-tête trie la liste des jeux par cette colonne. Voir [Rubriques et pages](Autres-onglets#la-liste-des-jeux).
- **Précompensation selon la longueur de chaque piste d'une image IPF.** Depuis la 12.14, une piste qui n'a pas la longueur des autres pistes de l'image, souvent le cylindre 0 d'une image à longues pistes ou la longue piste d'une protection, reçoit la précompensation de sa propre longueur, calculée d'après les courbes des familles standard et long track ; les autres pistes ne changent pas. Une ligne du journal donne les pistes adaptées. Réglage : case « Adapter la précompensation à la longueur de chaque piste (images IPF) » de la page « Paramètres », cochée par défaut : [Écrire une image](Écriture).
- **Assistant d'alignement.** Depuis la 12.14, une page de la rubrique « Lecteurs » aide à régler un lecteur après un démontage : contrôle du capteur de piste 0 et de sa répétabilité, rappel sur l'alignement des têtes, puis contrôle final des cylindres lus par les deux têtes, du bord au centre. L'assistant ne fait que lire une disquette de référence au format standard : [Assistant d'alignement](Assistant-d'alignement).
- **Effacement avant l'écriture.** Sur une disquette double densité, l'application efface d'abord en haute fréquence les pistes à écrire, avec le lecteur qui écrit, puis écrit sans pré-effacement. Écrite par un lecteur haute densité, la disquette se relit ainsi avec plus de marge sur un lecteur double densité, celui d'un Amiga par exemple : [L'effacement avant l'écriture](Écriture#leffacement-avant-lécriture).
- **Préchauffage du lecteur.** Avant une calibration complète ou une écriture lente, l'application relit la disquette insérée sans rien y écrire, 5 minutes au plus par défaut. Le lecteur atteint ainsi sa température de fonctionnement, qui modifie le besoin de précompensation. Le préchauffage est réduit, ou sauté, si le lecteur vient de travailler : [Écriture lente](Écriture-lente#le-préchauffage-du-lecteur), [Précompensation et calibration](Précompensation-et-calibration#le-préchauffage-du-lecteur).
- **Calibration du lecteur.** L'application mesure la précompensation de votre lecteur cylindre par cylindre, en une courbe commune aux deux têtes ou une courbe par tête. La courbe est vérifiée par une nouvelle écriture. Quand une seconde vérification a lieu, la dérive du lecteur entre les deux est mesurée, pour ne pas être prise pour un défaut de la courbe. Si les deux vérifications se contredisent sur une zone, la courbe y prend une valeur médiane, et la zone est signalée comme non reproductible. Un avertissement sur l'usure du support précède chaque calibration, et un résultat douteux vous est soumis avec sa courbe. Quand quelques cylindres restent non convergés à la dernière vérification, ils sont corrigés et relus automatiquement, une fois. En option, le test rapide mesure le niveau de la courbe sur chaque disquette à écrire et, en écriture lente, adapte sa forme à une disquette d'une autre marque, avec une mémoire par marque. La carte « Calibrer le lecteur » de l'Accueil calibre un type de disquette sans image, et l'Accueil affiche la progression de toute calibration : [Précompensation et calibration](Précompensation-et-calibration). Chaque lecteur a ses propres courbes, et le lecteur qui écrit le fait avec les siennes : [Courbes par lecteur](Précompensation-et-calibration#courbes-par-lecteur). Une calibration interrompue par une erreur de gw ou par « Arrêter » se reprend à l'étape atteinte, tant que l'application reste ouverte.
- **Écriture pour un autre lecteur.** Pour une disquette écrite par un lecteur et lue par un autre, par exemple écrite avec un lecteur de PC pour le lecteur d'un Amiga, la calibration croisée mesure la courbe à écrire : le premier lecteur écrit le motif de test, le second le relit, et vous déplacez la disquette de l'un à l'autre à chaque demande. Le lecteur qui lira la disquette se choisit dans « Les disquettes seront lues par : » de la page « Lecteurs », dans « La disquette sera lue par : » de la page « Écrire » ou dans la liste « Lecteur cible : » de l'onglet « Écriture » : c'est le même choix. L'écriture applique ensuite son facteur, cylindre par cylindre, à la courbe de la disquette mesurée par le lecteur qui écrit. Le contrôle après écriture juge l'asymétrie par rapport à celle qu'une telle écriture fait attendre, et une relecture par le lecteur cible peut recaler la courbe croisée, de 32 ns au plus par tête depuis la 12.14 (16 ns avant) ; le recalage n'est proposé que s'il change la valeur d'une tête d'au moins 2 ns : [Calibration croisée pour un lecteur cible](Précompensation-et-calibration#calibration-croisée-pour-un-lecteur-cible).
- **Mesure de la disquette avant l'écriture lente.** Quand le lecteur est calibré, l'application mesure d'abord la disquette à écrire. Par défaut, depuis la version 12.8.1, elle écrit une partie du contenu même de l'image à trois niveaux de la courbe du lecteur et la relit ; depuis la 12.11, elle retient pour chaque tête le facteur où l'asymétrie relue s'annule, puis écrit l'image avec ce facteur, en 12 minutes environ ; ce facteur est mémorisé pour le lecteur et la marque de la disquette : [La mesure sur l'image à écrire](Précompensation-et-calibration#la-mesure-sur-limage-à-écrire). Avec « rapide, au motif », l'application mesure sur le motif de test le niveau de précompensation de chaque tête et l'état de la surface. Avec « complète, au motif (26 à 31 min) » dans la liste « Mesure : », la disquette est mesurée sur tous ses cylindres, sans modifier la référence du lecteur, et sa courbe peut être mémorisée pour sa marque : [La mesure complète de cette disquette](Précompensation-et-calibration#la-mesure-complète-de-cette-disquette). Une disquette nettement défectueuse est signalée avant l'écriture de l'image : [La mesure de la disquette avant l'écriture](Écriture-lente#la-mesure-de-la-disquette-avant-lécriture). Depuis la 12.12, la fenêtre « Mesure de la disquette » peut retenir votre réponse, et l'analyse de chaque passe de la mesure ne fige plus la fenêtre.
- **Contrôle de la disquette de calibration.** La première passe d'une calibration complète relit le motif de test qu'elle vient d'écrire. Elle repère une disquette défectueuse et un lecteur qui ne tourne pas à la vitesse du type choisi. Un défaut marqué ouvre la fenêtre « Contrôle de surface », qui attend votre décision.
- **Refaire sur une autre disquette.** Après un résultat douteux qui peut venir du support, la même calibration se refait sur une autre disquette sacrifiée. Les deux courbes sont comparées face par face, et vous choisissez celle à conserver.
- **Calibration haute densité.** Les disquettes haute densité MFM à 300 tr/min, Amiga HD et PC 1,44 Mo entre autres, se calibrent depuis la carte « Calibrer le lecteur » ou le bouton « Calibrer » : [Calibrer en haute densité](Précompensation-et-calibration#calibrer-en-haute-densité). Leur écriture ne calibre jamais automatiquement : [Formats et limites](Formats-et-limites).
- **Calibrations et mises à jour.** Une courbe reste valable tant que le calcul de calibration ne change pas. La double densité et la haute densité ont chacune leur calcul. S'il change, au démarrage, l'application vous propose de recalibrer ou de conserver l'ancienne courbe. Le bouton « Revenir à une calibration précédente… » rétablit une calibration gardée dans les copies de la configuration : [Configuration et fichiers](Configuration-et-fichiers#revenir-à-une-calibration-précédente).
- **Restauration.** Un assistant en huit étapes lit une disquette d'origine, puis écrit et contrôle la copie avec les règles les plus strictes, avec un seul lecteur. Il détecte le format de l'original, Amiga, PC ou Atari ST, et copie en copie exacte du flux une disquette probablement protégée ou d'un format inconnu. Une calibration existante y est toujours réutilisée, jamais refaite. En mode secteur et en double densité, son niveau est seulement mesuré sur la disquette de destination, par défaut. Le lecteur n'est calibré, par tête et en test fin, que si aucune calibration n'existe pour la famille de l'image, et jamais en haute densité : [Restaurer une disquette](Restaurer-une-disquette).
- **Protections contre la copie.** Les pistes dont le contenu change d'un tour à l'autre sont repérées dans l'onglet « Qualité & alignement », avant l'écriture d'une image SCP et pendant une restauration en copie de flux. Dans ce mode, elles ne sont jamais réécrites sur une disquette identique à l'original, et une empreinte de l'original permet de le reconnaître s'il est encore dans le lecteur au moment d'écrire la copie : [Restaurer une disquette](Restaurer-une-disquette). Le contrôle de la copie ne réécrit pas non plus les pistes [déjà hors norme](Glossaire#piste-déjà-hors-norme) dans l'original ou dans l'image SCP, une protection Copylock par exemple.
- **Bibliothèque.** Vos jeux, dès l'ouverture de la page, en grandes icônes, en petites icônes ou en détails ; un jeu réunit ses variantes, ses langues et ses disquettes. Archives ZIP comprises, avec un index pour la recherche instantanée et un panneau du jeu choisi. Une liste de référence DAT, que vous importez, dit chaque image officielle, modifiée ou inconnue : [Bibliothèque](Autres-onglets#bibliothèque). Le bouton « Écrire sur disquette » ouvre la page « Écrire », avec calibration automatique si nécessaire, sauf en haute densité : [Écrire une image](Écriture).
- **Profil de précompensation automatique**, déduit de l'image : IPF et HFE par les bits par piste (HFE v3 par le débit), SCP par le flux. Une image haute densité calibrable reçoit la courbe haute densité, ou à défaut son profil d'origine. Une image flux écrite sans format ne reçoit pas de précompensation : gw ne l'applique pas à un flux. Une image FM ou GCR est écrite sans précompensation, sauf avec le profil Manuel : la précompensation ne vaut que pour le MFM ([Codage de l'image](Formats-et-limites#codage-de-limage)).
- **Qualité d'une disquette.** L'onglet « Qualité & alignement » (Disquettes > Vérifier) note chaque piste et résume le résultat sur une carte : score, tendance et état du support. Depuis la 12.12, le score et le niveau affichés sont ceux de la pire piste lisible, le score moyen restant affiché à côté. Quand le lecteur qui mesure a un lecteur cible, la mesure peut être jugée pour celui-ci. La colonne « Asym. » dit par son signe si les intervalles longs sont relus trop longs ou trop courts ; depuis la 12.14, elle montre « - » sur une piste presque vide, dont l'asymétrie n'est pas mesurée. Depuis la 12.14 aussi, une piste qui ne porte aucun signal reconnaissable, souvent une piste jamais formatée en fin de disquette, est affichée « SANS SIGNAL » et n'est pas jugée : elle ne fait plus juger toute la disquette « SUPPORT CRITIQUE ». Le tableau des pistes s'exporte en CSV ou se copie dans le presse-papiers : [Qualité et alignement](Qualité-et-alignement).
- **Lecteurs nommés.** Donnez un nom à chacun de vos lecteurs de disquette, même quand plusieurs se branchent l'un après l'autre sur la même connexion : chacun garde ses calibrations. La page « Lecteurs » réunit le lecteur qui écrit, celui qui lira, vos lecteurs enregistrés et leurs calibrations : choisissez-y le lecteur branché. Son bouton « Tester le Greaseweazle » dit quelles connexions répondent, sans faire tourner le moteur ni écrire. Depuis la 12.12, une pastille du bandeau rappelle l'état de `gw.exe`, le lecteur qui écrit et celui qui lira ; un clic sur elle, ou sur « Changer », ouvre cette page : [Lecteurs](Autres-onglets#lecteurs).
- **Paramètres.** Les réglages durables sont réunis par thème dans la page « Paramètres », chacun avec sa description, un lien « modifié » et une recherche : [Paramètres](Autres-onglets#paramètres).
- **Nettoyage des têtes.** Une procédure en cinq étapes illustrées, avec une disquette de nettoyage et un avertissement contre l'emploi d'une vraie disquette : [Nettoyer les têtes](Nettoyer-les-têtes).
- **Toutes les actions de gw 1.23** : `info`, `read`, `write`, `convert`, `erase`, `clean`, `seek`, `delays`, `update`, `pin`, `reset`, `bandwidth`, `rpm`.
- **Interface** en français ou en anglais, choisie d'après la langue de Windows.

## Toutes les pages

| Rubrique | Page | Contenu |
|---|---|---|
| Débuter | [Installation](Installation) | Prérequis, mise en place à côté de `gw.exe`, langue, mises à jour, SmartScreen |
| Débuter | [Premiers pas](Premiers-pas) | Premier lancement, le rail et les rubriques, test de la carte, deux exemples complets |
| Débuter | [Glossaire](Glossaire) | Les termes techniques en une définition courte |
| Guides | [Écrire une image](Écriture) | Page « Écrire », onglet « Écriture » |
| Guides | [Restaurer une disquette](Restaurer-une-disquette) | Copie d'une disquette d'origine sur une vierge, étape par étape |
| Guides | [Rubriques et pages](Autres-onglets) | Accueil, Bibliothèque, Disquettes, Lecteurs, Paramètres, Lecture / Dump et pages techniques |
| Guides | [Nettoyer les têtes](Nettoyer-les-têtes) | Disquette de nettoyage, procédure en cinq étapes, réglages, arrêt et séchage |
| Guides | [Assistant d'alignement](Assistant-d'alignement) | Capteur de piste 0, répétabilité et contrôle final d'un lecteur après un démontage |
| Guides | [Dépannage](Dépannage) | Symptômes, causes et solutions |
| Avancé | [Précompensation et calibration](Précompensation-et-calibration) | Principe, calibration du lecteur, contrôle de surface, haute densité, courbe, fenêtres de décision, comparaison de deux calibrations |
| Avancé | [Détails techniques de la calibration](Calibration-détails-techniques) | Algorithmes et seuils de la calibration |
| Avancé | [Écriture lente](Écriture-lente) | Tête 0 puis tête 1, précompensation et calibration par tête |
| Avancé | [Contrôle après écriture](Contrôle-après-écriture) | Relecture de toutes les pistes, réécriture des pistes faibles |
| Avancé | [Qualité et alignement](Qualité-et-alignement) | Mesure de la qualité de lecture, réglage d'un lecteur |
| Avancé | [Formats et limites](Formats-et-limites) | Ce que chaque fonction accepte : haute densité, GCR, secteurs durs, TG43 |
| Avancé | [Configuration et fichiers](Configuration-et-fichiers) | Fichier de configuration, copies de sauvegarde, fichiers temporaires, index |
| Développeurs | [Compilation et publication](Compilation-et-publication) | Modules de la source et assemblage, tests hors ligne, Build-Exe, signature, workflows de tests et de release |

## Téléchargement

La dernière version se trouve sur la page [Releases](https://github.com/Bartozorus/GreaseweazleGUI_Studio/releases). L'application est livrée en un seul script PowerShell / WinForms, `GreaseweazleGUI.ps1`, assemblé à partir des modules du dépôt, et compilé en `GreaseweazleGUI.exe`. Chaque release contient les deux fichiers, qui offrent exactement les mêmes fonctions. Utilisez l'exécutable, ou le script si vous préférez lire le code que vous lancez.

L'exécutable est signé avec le certificat auto-signé du projet. La signature garantit que le fichier n'a pas été modifié, mais Windows ne la reconnaît pas, et SmartScreen peut tout de même afficher un avertissement : voir [Installation](Installation). L'historique des versions est dans le [CHANGELOG](https://github.com/Bartozorus/GreaseweazleGUI_Studio/blob/main/CHANGELOG.md).

## Remerciements

Merci à Keir Fraser pour [Greaseweazle](https://github.com/keirf/greaseweazle) et ses host tools : sans eux, cette application n'existerait pas.

Le code de Greaseweazle Studio a été entièrement écrit par **Claude**, l'assistant d'intelligence artificielle d'[Anthropic](https://www.anthropic.com/), utilisé avec Claude Code : l'application, ses scripts de compilation et de publication, et sa documentation. Bartozorus a défini les besoins, dirigé chaque évolution, testé l'application sur son matériel et décidé de ce qui était publié. Le mérite de l'écriture du code revient à Claude, qui en a été l'exécutant.

Merci, Claude.

## Licence

Code sous licence MIT. L'exécutable embarque le moteur d'exécution de PS2EXE, distribué sous Microsoft Limited Public License 1.1 ; le script `.ps1` n'en contient pas. Greaseweazle est un projet de Keir Fraser, dont les host tools sont dans le domaine public (Unlicense). Ce projet n'est pas affilié à Greaseweazle.
