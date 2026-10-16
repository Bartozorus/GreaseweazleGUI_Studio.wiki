# Greaseweazle Studio

Greaseweazle Studio est une application Windows qui permet de lire, écrire, copier et vérifier des disquettes avec une carte Greaseweazle, sans saisir la moindre commande. Vous choisissez une tâche, l'application règle les options à votre place, et son journal indique à chaque étape ce qu'elle fait. Conçue d'abord pour les disquettes Amiga, elle accepte tous les formats pris en charge par Greaseweazle.

![L'onglet Accueil : huit cartes, une par tâche courante](images/accueil.png)

## Qu'est-ce qu'un Greaseweazle ?

Un Greaseweazle est une petite carte électronique conçue par Keir Fraser. D'un côté, elle se branche sur un port USB du PC ; de l'autre, sur un lecteur de disquette ordinaire. Elle lit et écrit le signal magnétique de la disquette tel quel, piste par piste. Elle permet ainsi de copier des disquettes que le PC ne sait pas lire seul, comme celles de l'Amiga, et même des disquettes protégées contre la copie.

La carte se pilote avec un programme en ligne de commande, `gw.exe`, les « Greaseweazle host tools ». Greaseweazle Studio est une interface graphique qui s'appuie sur `gw.exe` : chaque bouton construit la bonne commande `gw`, l'affiche dans le journal, puis la lance.

## Matériel et logiciels nécessaires

- Une carte Greaseweazle et son câble USB.
- Un lecteur de disquette, son alimentation, et une nappe 34 broches pour le relier à la carte. La nappe détermine le choix « Lecteur » en haut de la fenêtre :
  - nappe de PC avec torsade (twist) : lecteur « A » ou « B » ;
  - nappe droite, typique d'un lecteur Amiga : lecteur « 0 » à « 3 ».

  Au démarrage, l'application cherche le lecteur branché et le sélectionne d'elle-même.
- Des disquettes : celles à lire, et des disquettes vierges ou sans valeur pour écrire. Prévoyez si possible une disquette sans valeur réservée à la calibration du lecteur, la « disquette sacrifiée » : la calibration réécrit plusieurs fois les mêmes pistes et peut fatiguer la disquette qui la subit (voir le [Glossaire](Glossaire)).
- Un PC sous Windows 10 ou 11.
- `gw.exe`, à extraire de l'archive Windows d'une [release Greaseweazle](https://github.com/keirf/greaseweazle/releases). L'application est développée et testée avec la version 1.23. Greaseweazle Studio se place dans le même dossier que `gw.exe`.

La mise en place, pas à pas, est décrite sur la page [Installation](Installation).

## Ce que vous pouvez faire

L'onglet « Accueil » propose une carte par tâche courante. Un clic ouvre l'onglet correspondant, déjà configuré.

| Objectif | Carte de l'onglet Accueil | Guide |
|---|---|---|
| Copier une disquette d'origine, précieuse ou fatiguée, sur une disquette vierge, avec les contrôles les plus stricts | « Restaurer une disquette » | [Restaurer une disquette](Restaurer-une-disquette) |
| Écrire un fichier image (ADF, IPF, SCP...) sur une disquette, par exemple un jeu Amiga | « Écrire une image sur une disquette » | [Premiers pas](Premiers-pas) (exemple A), puis [Écrire une image](Écriture) |
| Sauvegarder une disquette dans un fichier : SCP pour archiver, ADF pour un émulateur | « Sauvegarder une disquette » | [Premiers pas](Premiers-pas) (exemple B), puis [Sauvegarder, convertir, comparer](Autres-onglets) |
| Vérifier l'état d'une disquette ou d'un lecteur, ou régler l'alignement d'un lecteur | « Vérifier une disquette ou un lecteur » | [Qualité et alignement](Qualité-et-alignement) |
| Vérifier que la carte répond et détecter les lecteurs branchés | « Tester le Greaseweazle » | [Premiers pas](Premiers-pas), puis [Sauvegarder, convertir, comparer](Autres-onglets) (section « Accueil ») |
| Lire l'aide en ligne | « Guide pas à pas » | ouvre [Premiers pas](Premiers-pas) |
| Choisir le jitter maximal d'une piste saine, donc le nombre de pistes que l'écriture lente réécrit | « Régler le jitter » | [Sauvegarder, convertir, comparer](Autres-onglets) (section « Accueil ») |
| Afficher la courbe de précompensation mesurée par la dernière calibration | « Courbe de calibration » | [Précompensation et calibration](Précompensation-et-calibration) |

Une image est un fichier qui contient tout le contenu d'une disquette. ADF, IPF et SCP sont des types d'images ; le [Glossaire](Glossaire) explique la différence.

## Par où commencer

1. Installez l'application : [Installation](Installation).
2. Suivez les [Premiers pas](Premiers-pas) : premier lancement, test de la carte, puis deux exemples complets, écrire un jeu Amiga et sauvegarder une disquette.
3. Pour un terme inconnu, consultez le [Glossaire](Glossaire) : il explique piste, cylindre, flux, précompensation et les autres termes.
4. Dans l'application, la touche F1 ou le bouton « Aide » ouvrent la page de ce wiki qui correspond à l'onglet affiché.
5. En cas de message d'erreur, consultez le [Dépannage](Dépannage).

Lors d'une première installation, seuls les six onglets du quotidien sont affichés. La case « Mode expert », en haut de la fenêtre, fait apparaître les onglets techniques : « Conversion », « Comparaison », « Outils », « Délais » et « Commande libre ».

## Toutes les pages

| Rubrique | Page | Contenu |
|---|---|---|
| Débuter | [Installation](Installation) | Prérequis, mise en place à côté de `gw.exe`, langue, SmartScreen |
| Débuter | [Premiers pas](Premiers-pas) | Premier lancement, test de la carte, deux exemples complets |
| Débuter | [Glossaire](Glossaire) | Les termes techniques expliqués simplement |
| Guides | [Écrire une image](Écriture) | Onglet Écriture : image, format, profil de précompensation, options |
| Guides | [Restaurer une disquette](Restaurer-une-disquette) | Copie d'une disquette d'origine sur une vierge, étape par étape |
| Guides | [Sauvegarder, convertir, comparer](Autres-onglets) | Accueil (test de la carte et des lecteurs, réglage du jitter, courbe de calibration), Bibliothèque, Lecture, Conversion, Comparaison, Outils, Délais, Commande libre |
| Guides | [Dépannage](Dépannage) | Messages fréquents et leurs causes |
| Avancé | [Précompensation et calibration](Précompensation-et-calibration) | Principe, calibration automatique, courbe par cylindre |
| Avancé | [Écriture lente](Écriture-lente) | Tête 0 puis tête 1, précompensation et calibration par tête |
| Avancé | [Contrôle après écriture](Contrôle-après-écriture) | Relecture de toutes les pistes, réécriture des pistes faibles |
| Avancé | [Qualité et alignement](Qualité-et-alignement) | Mesure de qualité de lecture, réglage d'un lecteur |
| Avancé | [Formats et limites](Formats-et-limites) | Ce que chaque fonction accepte : haute densité, GCR, secteurs durs, TG43 |
| Avancé | [Configuration et fichiers](Configuration-et-fichiers) | Fichier de configuration, fichiers temporaires, index |
| Développeurs | [Compilation et publication](Compilation-et-publication) | Build-Exe, signature, workflow de release |

## Téléchargement

Dernière version : page [Releases](https://github.com/Bartozorus/GreaseweazleGUI_Studio/releases). Chaque release contient l'exécutable `GreaseweazleGUI.exe` et le script `GreaseweazleGUI.ps1`, qui offrent exactement les mêmes fonctions : utilisez l'exécutable, ou le script si vous préférez lire le code que vous lancez. L'exécutable est signé avec le certificat auto-signé du projet : la signature garantit que le fichier n'a pas été modifié, mais Windows ne la reconnaît pas et SmartScreen peut tout de même afficher un avertissement : voir [Installation](Installation). Historique des versions : [CHANGELOG](https://github.com/Bartozorus/GreaseweazleGUI_Studio/blob/main/CHANGELOG.md).

## Détails techniques

- L'application tient dans un seul script PowerShell / WinForms, `GreaseweazleGUI.ps1`, également livré compilé en `GreaseweazleGUI.exe`. Elle pilote `gw.exe` pour lire, écrire, convertir et contrôler des disquettes.
- Les 13 actions de `gw` 1.23 sont accessibles : `info`, `read`, `write`, `convert`, `erase`, `clean`, `seek`, `delays`, `update`, `pin`, `reset`, `bandwidth`, `rpm`.
- Restauration : assistant de copie d'une disquette d'origine sur une disquette vierge, en huit étapes, avec les règles les plus strictes. Une calibration existante pour la famille de l'image, par tête ou commune aux deux têtes, y est toujours réutilisée, jamais refaite ; ses éventuelles réserves sont seulement signalées. Le lecteur n'est calibré, par tête en test fin, que si aucune calibration n'existe pour cette famille. Voir [Restaurer une disquette](Restaurer-une-disquette).
- Profil de précompensation déduit de l'image : IPF par les bits par piste, SCP par le flux, HFE par les bits par piste de sa table des pistes (HFE v3 : par le débit).
- Calibration automatique de la précompensation pour le lecteur d'écriture, avec une valeur par cylindre, commune aux deux têtes ou propre à chaque tête. Chaque calibration est précédée d'un avertissement sur l'usure du support, validé automatiquement au bout de 120 s sans réponse ; avant une écriture, il permet de calibrer sur une disquette sacrifiée, puis de remettre la disquette à écrire, avec le même délai. Un résultat de calibration douteux, par exemple non convergé, ouvre une fenêtre qui affiche la courbe et vous laisse décider, sans compte à rebours. En option, le test rapide mesure seulement le niveau de la courbe sur chaque disquette à écrire. Voir [Précompensation et calibration](Précompensation-et-calibration).
- Courbe de calibration « monotone par segments » : le besoin de précompensation peut changer de sens au plus deux fois d'un bord à l'autre du disque. En test standard, une anomalie de la courbe déclenche des mesures complémentaires sur les cylindres intermédiaires ; une mesure isolée, probable défaut ponctuel de la disquette de calibration, est écartée. La courbe s'affiche par le bouton « Courbe » de l'onglet Écriture ou la carte « Courbe de calibration » de l'Accueil : voir [Écrire une image](Écriture).
- Calibrations liées à la version : une courbe produite par une autre version de Greaseweazle Studio n'est jamais réutilisée. Après une mise à jour, la première écriture qui a besoin d'une calibration la refait.
- Contrôle de toutes les pistes après écriture et réécriture automatique des seules pistes faibles. Les seuils de jitter d'une piste saine se règlent depuis l'Accueil (carte « Régler le jitter ») : voir [Sauvegarder, convertir, comparer](Autres-onglets).
- Détection des lecteurs : au démarrage, l'application cherche le lecteur branché (A, B, 0 à 3), sans faire tourner le moteur ni écrire, et le sélectionne. Voir [Sauvegarder, convertir, comparer](Autres-onglets).
- Pistes non reproductibles : les pistes dont le contenu change d'un tour à l'autre (bits faibles d'une protection contre la copie) sont repérées dans l'onglet Qualité & alignement, avant l'écriture d'une image SCP et pendant une restauration en copie de flux, où elles ne sont jamais réécrites sur une disquette identique à l'original ; dans ce mode, une empreinte de l'original permet de le reconnaître dans le lecteur de destination. Voir [Restaurer une disquette](Restaurer-une-disquette) et [Écrire une image](Écriture).
- Bibliothèque d'images avec index persistant et recherche instantanée, archives ZIP lues à la volée, boutons « Écriture rapide » et « Écriture lente » avec calibration automatique.
- « Mode expert » décoché : six onglets (« Accueil », « Restauration », « Bibliothèque », « Écriture », « Lecture / Dump », « Qualité & alignement »). Coché : tous les onglets. Une fonction qui a besoin d'un onglet masqué active le mode expert.
- Aide en ligne : F1 ou bouton « Aide » ouvrent la page du wiki associée à l'onglet affiché.
- Interface en français ou en anglais, choisie d'après la langue de Windows.

## Remerciements

Merci à Keir Fraser pour [Greaseweazle](https://github.com/keirf/greaseweazle) et ses host tools : sans eux, cette application n'existerait pas.

Le code de Greaseweazle Studio a été entièrement écrit par **Claude**, l'assistant d'intelligence artificielle d'[Anthropic](https://www.anthropic.com/), utilisé avec Claude Code : l'application, ses scripts de compilation et de publication, et sa documentation. Bartozorus a défini les besoins, dirigé chaque évolution, testé l'application sur son matériel et décidé de ce qui était publié. Le mérite de l'écriture du code revient à Claude, qui en a été l'exécutant.

Merci, Claude.

## Licence

Code sous licence MIT. L'exécutable embarque le moteur d'exécution de PS2EXE, distribué sous Microsoft Limited Public License 1.1 ; le script `.ps1` n'en contient pas. Greaseweazle est un projet de Keir Fraser, dont les host tools sont dans le domaine public (Unlicense). Ce projet n'est pas affilié à Greaseweazle.
