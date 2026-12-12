# Configuration et fichiers

L'application enregistre seule vos réglages et vos calibrations dans `GreaseweazleGUI.json`, à côté de `GreaseweazleGUI.exe`. Cette page indique où se trouvent les fichiers qu'elle crée, et comment remettre les réglages à zéro, revenir à une calibration précédente, les copier sur un autre PC ou réparer un fichier endommagé. La partie [Détails techniques](#détails-techniques) décrit le contenu du fichier pour le lecteur curieux.

Ne confondez pas deux boutons. « Réinitialiser », en bas de la fenêtre, remet l'interface à zéro sans toucher à vos lecteurs ni aux calibrations. « Effacer les calibrations », dans les options avancées de l'onglet « Écriture », supprime toutes les courbes ; la copie de la configuration faite juste avant permet ensuite de revenir en arrière avec « Revenir à une calibration précédente… ».

## Où sont vos fichiers

| Élément | Emplacement |
|---|---|
| Réglages et calibrations | `GreaseweazleGUI.json`, dans le dossier de `GreaseweazleGUI.exe` et de `gw.exe` |
| Copie de secours de vos lecteurs nommés | `GreaseweazleGUI.json.lecteurs`, dans le même dossier : noms, connexions et lecteurs cibles (voir [Lecteurs `drives`](#lecteurs-drives)) |
| Copie de la configuration avant un choix sur des calibrations d'un autre calcul | `GreaseweazleGUI.json.calib-v<calcul>-avant-v<calcul actuel>.bak`, dans le même dossier (voir [Calibrations d'un autre calcul](#calibrations-dun-autre-calcul)) |
| Copies de la configuration avant le remplacement ou l'effacement d'une calibration complète, ou avant un retour à une calibration précédente | `GreaseweazleGUI.json.ref-<famille>-<AAAAMMJJ-HHMM>.bak`, dans le même dossier, 10 au plus (voir [Revenir à une calibration précédente](#revenir-à-une-calibration-précédente)) |
| Copies de la configuration avant de nommer, renommer ou supprimer un lecteur qui a des calibrations, ou d'annuler un recalage | `GreaseweazleGUI.json.lecteurs-<AAAAMMJJ-HHMMSS>.bak`, dans le même dossier, 5 au plus |
| Fichiers d'une restauration | « Dossier : » du cadre « 3. Sauvegarde (original lu, copie relue, rapport) », par défaut `Documents\Greaseweazle Studio\Restaurations` |
| Fichiers de travail : extractions ZIP, mesures, sondes, détection du format | `%TEMP%\GreaseweazleGUI` |
| Index de recherche de la Bibliothèque et empreintes de la liste de référence | `%LOCALAPPDATA%\GreaseweazleGUI` |
| Liste de référence (DAT) de la Bibliothèque | Le fichier que vous avez choisi par « Liste de référence… », là où il se trouve : l'application ne le copie pas |

Pour ouvrir un dossier en `%TEMP%` ou `%LOCALAPPDATA%`, collez son chemin dans la barre d'adresse de l'Explorateur de fichiers, puis appuyez sur Entrée. Le journal de démarrage affiche aussi ces deux dossiers, sur les lignes `Extraction  :` et `Index       :`.

## Enregistrer ou remettre à zéro les réglages

Les réglages sont enregistrés à chaque lancement d'une commande gw et à la fermeture de la fenêtre. Pour forcer un enregistrement, cliquez sur « Enregistrer » dans la barre du bas : le journal affiche `Paramètres enregistrés : ` suivi du chemin du fichier.

Depuis la 12.12, la page « Paramètres » montre les réglages durables par thème, avec leur description et un lien « modifié » pour chacun de ceux qui diffèrent de leur valeur par défaut : un clic sur ce lien remet ce seul réglage à sa valeur par défaut (voir [Paramètres](Autres-onglets#paramètres)).

![La page « Paramètres », thème « Écriture »](images/parametres.png)

*La page « Paramètres », thème « Écriture » : chaque réglage avec sa description.*

Pour revenir à toutes les valeurs par défaut :

1. Cliquez sur « Réinitialiser », dans la barre du bas, ou sur « Rétablir les réglages par défaut », en haut de la page « Paramètres » : c'est le même geste.
2. Confirmez par « Oui » dans la fenêtre « Réinitialiser les paramètres ».

Les champs reprennent leurs valeurs par défaut, et depuis la 12.11 la configuration est aussitôt réenregistrée : `Valeurs par défaut restaurées ; lecteurs et calibrations gardés, configuration réenregistrée.` Jusqu'à la 12.10, le fichier était supprimé. Vos lecteurs et leurs calibrations ne sont pas touchés : ils gardent leur nom, leur connexion, leurs courbes et leur lecteur cible ; le lecteur qui écrit revient à la connexion par défaut, `A`. Le réglage du jitter revient au préréglage Standard (120 / 250 ns), la [borne de précompensation](#régler-la-borne-de-précompensation) sur « Automatique », la [durée du préchauffage](#régler-la-durée-du-préchauffage) à 5 minutes, les options avancées de l'onglet « Écriture » à leur valeur par défaut, la fenêtre de la mesure à « Demander à chaque fois », et le nettoyage de la page « Outils » à 3 passes de 500 ms. La liste de référence de la Bibliothèque est retirée, sans que son fichier soit supprimé.

« Enregistrer » et « Réinitialiser » sont grisés pendant une commande gw et pendant toute une restauration.

**La page « Paramètres » et les onglets.** Chaque ligne de la page est liée au réglage qu'elle montre : un réglage changé dans la page l'est aussi dans son onglet, et l'inverse ; il n'y a qu'une valeur, enregistrée au même endroit du fichier. La page n'a aucun état propre à enregistrer.

## Effacer les calibrations

Le bouton « Effacer les calibrations », dans les options avancées de l'onglet « Écriture », supprime toutes les courbes, communes et par tête, de toutes les familles, haute densité comprise, et de tous les lecteurs, courbes croisées comprises. Il efface aussi les niveaux de la calibration rapide, la mémoire par marque de disquette, les facteurs mesurés sur l'image, les recalages des courbes croisées, la mémoire des dernières écritures pour un lecteur cible et les courbes d'un autre calcul en attente de votre choix, et remet les profils de famille à leurs valeurs d'origine. Les écritures suivantes reprennent le facteur 1 jusqu'à une nouvelle mesure sur l'image. Vos lecteurs nommés restent, sans calibration, et la confirmation le dit en tête. Le lecteur cible choisi pour chaque lecteur est gardé : les écritures précompensées pour un lecteur cible, hors profil « Manuel », et les restaurations en copie secteur pour lui sont refusées jusqu'à une nouvelle calibration croisée. L'application demande confirmation. S'il y a au moins une courbe, elle copie d'abord le fichier de configuration dans `GreaseweazleGUI.json.ref-<famille>-<date>.bak` : « Revenir à une calibration précédente… » en rétablit ensuite les courbes (voir [Revenir à une calibration précédente](#revenir-à-une-calibration-précédente)). La confirmation le rappelle. Le bouton est refusé pendant une calibration, une écriture, un préchauffage, une détection des lecteurs ou une mesure continue de la qualité.

La référence de l'onglet « Qualité & alignement » ne s'efface pas avec les calibrations, mais avec le bouton « Réinitialiser » de cet onglet. Une référence fixée avant la version 12.8.2 garde les scores de l'ancien calcul des erreurs et de la stabilité : après une nouvelle mesure, cliquez sur « Fixer comme référence ».

Après l'effacement, la prochaine restauration secteur par secteur en double densité commence par une calibration de chaque tête, en test fin. Avec « Test standard » ou « Test fin », la prochaine écriture « Rapide » ou « Soignée » de la page « Écrire » commence aussi par une calibration ; « ÉCRIRE LA DISQUETTE » écrit avec les profils d'origine, sans calibrer. Avec « Test rapide », l'écriture est refusée sans nouvelle calibration complète du lecteur, à faire depuis la carte « Calibrer le lecteur » de l'Accueil. Gardez une [disquette sacrifiée](Glossaire#disquette-sacrifiée) à portée de main, jamais un original. Voir [Effacer les calibrations](Précompensation-et-calibration#effacer-les-calibrations).

En haute densité, aucune écriture ne recalibre d'elle-même : une image haute densité reçoit le profil d'origine `0=70:40=100:65=140` jusqu'à une nouvelle calibration, depuis la carte « Calibrer le lecteur » de l'Accueil ou par « Calibrer ». S'il y avait une courbe haute densité, la confirmation le rappelle.

## Régler la borne de précompensation

La borne de précompensation est la plus forte valeur qu'une calibration peut donner à un cylindre, le [plafond](Glossaire#plafond-de-précompensation) de la courbe. Depuis la 12.11, elle se choisit dans les options avancées de l'onglet « Écriture », liste « Borne de précompensation : » : « Automatique (400 ns ; 470 ns en long track) », le choix par défaut, ou une valeur de 300 à 470 ns par pas de 10 ns, la même pour le standard et le long track. Ne la relevez que si le lecteur lui-même demande davantage (voir [La borne de précompensation](Précompensation-et-calibration#la-borne-de-précompensation)). La calibration haute densité en prend la moitié, 200 ns par défaut, de 150 à 235 ns : elle n'a pas de réglage propre.

Le choix est enregistré dans `GreaseweazleGUI.json`, section `write`, sous `precompMaxNs` et `precompMaxAuto`. Une valeur de la plage hors du pas de 10 ns se règle encore dans le fichier, application fermée, et la liste l'affiche telle quelle. Les courbes existantes gardent leurs valeurs et leur borne ; la nouvelle borne vaut pour les calibrations suivantes, rapides comprises. Recalibrez le long track pour profiter de sa borne de 470 ns.

**Configuration existante.** Une configuration qui porte 400 ns, la valeur écrite tant que la borne n'avait pas été changée, passe au réglage automatique : 400 ns en standard, 470 ns en long track. Une borne que vous aviez réglée dans le fichier, autre que 400 ns, reste une valeur choisie, la même en standard et en long track. Pour garder 400 ns en long track, choisissez « 400 ns » dans la liste.

Une valeur du fichier hors de la plage ou illisible est corrigée au démarrage, avec une ligne du journal (voir [En cas de problème](#en-cas-de-problème)). Une erreur de syntaxe, en revanche, rend tout le fichier illisible : il serait remplacé, calibrations comprises. « Réinitialiser » remet la borne sur « Automatique ». L'effet de la borne sur les courbes et sur la calibration rapide est décrit dans [Borne de précompensation](Calibration-détails-techniques#borne-de-précompensation).

## Régler la durée du préchauffage

Avant une calibration complète et avant une écriture lente, l'application préchauffe le lecteur par des lectures sans écriture, 5 minutes au plus par défaut (voir [Le préchauffage du lecteur](Écriture-lente#le-préchauffage-du-lecteur)). Tout se règle dans les options avancées de l'onglet « Écriture » (lien « Options avancées… », sous « ÉCRIRE LA DISQUETTE »), ou dans la page « Paramètres » : thème « Écriture » pour « Préchauffer le lecteur avant une écriture lente » et « Durée du préchauffage, en minutes », thème « Précompensation » pour « Préchauffer le lecteur avant une calibration complète » :

- le champ « Durée du préchauffage », de 0 à 30 minutes par pas de 0,5, « min au plus (0 : aucun préchauffage) » ; 0 supprime les deux préchauffages ;
- la case « Préchauffer le lecteur avant l'écriture lente (…) », pour l'écriture lente seulement ;
- la case « Préchauffer le lecteur avant la calibration complète (…) », pour la calibration complète. C'est le même réglage que la case de la fenêtre de la carte « Calibrer le lecteur ».

Les deux cases affichent la durée, par exemple « Préchauffer le lecteur avant l'écriture lente (3 min au plus de lecture sans écriture) ». À 0, elles deviennent inactives et affichent « (désactivé : durée du préchauffage à 0) ».

La durée est enregistrée dans `GreaseweazleGUI.json`, section `write`, sous `calWarmupMinutes`. Une valeur du fichier hors de la plage est ramenée à 0 ou à 30 minutes, et une valeur illisible remplacée par 5, avec une ligne du journal au démarrage (voir [En cas de problème](#en-cas-de-problème)). « Réinitialiser » remet la durée à 5 minutes et coche les deux cases.

## Revenir à une calibration précédente

Avant de remplacer une calibration complète existante, avant « Effacer les calibrations » et avant un retour à une calibration précédente qui remplace une courbe, l'application copie le fichier de configuration, octet pour octet, à côté de lui : `GreaseweazleGUI.json.ref-<famille>-<AAAAMMJJ-HHMM>.bak`. `<famille>` vaut `std` (double densité), `long` (long track) ou `hd` (haute densité), ou plusieurs familles séparées par `+` ; la date est celle de la calibration remplacée. Le journal l'annonce : `Configuration sauvegardée avant le remplacement de la référence … du … : …`. Les 10 copies les plus récentes sont gardées ; les plus anciennes sont supprimées, avec une ligne du journal.

Depuis la 12.11, le bouton à icône « Revenir à une calibration précédente… », à gauche de « Effacer les calibrations » dans les options avancées de l'onglet « Écriture », rétablit une calibration sans fermer l'application. Depuis la 12.12, le bouton « Calibration précédente… », en bas de la page « Lecteurs », ouvre la même fenêtre :

1. Cliquez sur l'un de ces boutons. La fenêtre « Revenir à une calibration précédente » liste, sous « Quelle calibration rétablir ? », les calibrations complètes trouvées dans les copies de la configuration (les 40 plus récentes, `GreaseweazleGUI.json.….bak` : copies `.ref-`, `.calib-`, `.lecteurs-` et vos propres copies de ce nom), différentes des courbes en place. Colonnes : « Calibration du », « Lecteur », « Famille », « Courbes », « Test », « Calcul », « Copie ».
2. Choisissez une ligne. Sous la liste, la fenêtre dit ce qui va changer : courbes à rétablir, courbes en place remplacées, courbes ajoutées. Pour une calibration faite avant que son lecteur soit nommé, ou sous un nom réattribué depuis, elle demande de confirmer que c'est bien ce lecteur.
3. Cliquez sur « Rétablir cette calibration ». L'état actuel est d'abord copié dans un fichier `….ref-….bak`, d'où ce retour s'annule de la même façon. Le journal confirme : `Calibration précédente rétablie : … (calibration du …, calcul …), lue dans …. Courbes remplacées : ….`

![La fenêtre Revenir à une calibration précédente, une ligne choisie](images/calibration-precedente.png)

*La fenêtre « Revenir à une calibration précédente » avec trois calibrations trouvées dans deux copies fictives de la configuration : la première ligne, une calibration commune en test fin du lecteur A, est choisie, et le texte sous la liste dit ce qui va changer.*

**Ce qui revient.** Seules les courbes de la ligne choisie changent. Les autres courbes, les réglages, la mémoire par marque et les facteurs mesurés ne changent pas ; les niveaux de la calibration rapide mesurés avec les courbes remplacées ne s'appliquent plus. Une calibration d'un autre calcul revient comme une courbe conservée, comme avec « Conserver ces courbes » au démarrage : une nouvelle calibration peut donner une courbe plus juste. Le bouton rétablit des courbes et n'en retire aucune : une courbe qu'un retour ajoute là où il n'y en avait aucune reste en place si vous annulez ce retour, et un retour qui ne remplace aucune courbe ne fait pas de copie. La copie faite avant un retour compte parmi les dix gardées : la plus ancienne peut être supprimée, jamais celle d'où vient la calibration rétablie. Après un retour depuis une copie `.ref-….bak`, la calibration complète suivante de ce lecteur, comme « Effacer les calibrations », peut remplacer cette copie, dont le nom porte la date de la calibration rétablie : copiez-la d'abord sous un autre nom si vous voulez garder ce qu'elle contient.

**Tout le fichier.** Pour retrouver aussi les niveaux, la mémoire par marque, les facteurs mesurés et les réglages de la copie :

1. Fermez Greaseweazle Studio : il réécrit le fichier à la fermeture.
2. Copiez `GreaseweazleGUI.json` dans un autre dossier, par précaution.
3. Copiez la sauvegarde voulue sur `GreaseweazleGUI.json`, en la renommant.
4. Relancez l'application : les courbes, les niveaux, les marques et les réglages de la sauvegarde reviennent.

Si une copie échoue avant un remplacement de calibration, le journal le signale par `Configuration non sauvegardée avant … : …`, et l'opération continue sans copie. Avant un retour à une calibration précédente, un échec de la copie annule le retour : rien n'est modifié.

## Nettoyer les fichiers de travail

1. Fermez Greaseweazle Studio.
2. Ouvrez `%TEMP%\GreaseweazleGUI` et supprimez les fichiers voulus. L'application recrée le dossier et ses fichiers au besoin.

Les fichiers d'une restauration ne sont pas des fichiers de travail : `<nom> - original` est la sauvegarde de votre disquette d'origine. Ne le supprimez que s'il ne vous est plus utile.

## Changer de PC ou de lecteur

**Autre PC.** Application fermée, copiez `GreaseweazleGUI.json`, et `GreaseweazleGUI.json.lecteurs` si vous avez nommé vos lecteurs, à côté de `GreaseweazleGUI.exe` sur le nouveau PC. Les calibrations du fichier y sont reprises sans question si l'application utilise le même calcul de calibration : même version, ou version plus récente tant que ce calcul n'a pas changé. Sinon, la fenêtre « Calibrations d'un autre calcul » s'ouvre au premier lancement. Les versions 12.1 à la première 12.3 publiée, en revanche, ne reprennent que les calibrations de leur propre version. Une version antérieure à la 12.7 ignore les courbes haute densité et la clé `levelBeforeWrite`, et les efface à son prochain enregistrement ; revenue en 12.7, la case de la mesure de la disquette est de nouveau cochée. Une version 12.7 ignore les nouveautés de la 12.8 et les efface à son prochain enregistrement : courbes adaptées par la calibration rapide, mémoire par marque, préchauffage de la calibration complète, liste de référence, choix de la carte « Calibrer le lecteur ». Elle repart aussi du format `amiga.amigados` pour la restauration et la comparaison, et du lecteur A pour la restauration. Une version 12.8.1 met de côté les courbes du calcul 12.8.2 et n'applique pas les facteurs mesurés par la 12.8.2 (voir le paragraphe « Version 12.8.1 qui relit le fichier » de [Facteurs mesurés driveFactors](#facteurs-mesurés-drivefactors)). Une 12.10 garde les calibrations des lecteurs nommés sans les employer (voir [Lecteurs `drives`](#lecteurs-drives)). Si ce PC utilise un autre lecteur de disquette, recalibrez.

**Autre lecteur.** Depuis la 12.10, chaque lecteur a ses propres courbes, rangées sous le lecteur qui écrit : sa connexion (`A`, `B`, `0`, `1`, `2` ou `3`), ou depuis la 12.11 le nom que vous lui avez donné. Aucun lecteur ne fournit d'identifiant lisible : l'application ne reconnaît pas le lecteur branché (voir [Courbes par lecteur](Précompensation-et-calibration#courbes-par-lecteur)).

- **Vous gardez l'ancien lecteur**, sur la même connexion ou une autre : nommez chacun dans la page « Lecteurs » (bouton « Changer » du bandeau). Les calibrations faites sans nom restent sous « A (sans nom) », par exemple ; « Donner un nom… » les range sous le nom de l'ancien lecteur, et « Ajouter un lecteur… » enregistre le nouveau, sans calibration. Choisissez ensuite le lecteur branché dans « Lecteur qui écrit les disquettes : », puis calibrez le nouveau. Voir [Lecteurs](Autres-onglets#lecteurs).
- **Sous une connexion encore sans calibration**, le nouveau lecteur écrit avec les profils d'origine, jamais avec la courbe d'un autre lecteur. La Bibliothèque, avec « Test standard » ou « Test fin », et la restauration secteur par secteur en double densité le calibrent à leur première écriture ; avec « Test rapide », la Bibliothèque et « ÉCRIRE LA DISQUETTE » refusent d'écrire jusqu'à sa calibration complète.
- **Sous la connexion d'un lecteur remplacé, sans nom**, il reprend les courbes de l'ancien sans que rien ne soit signalé : la restauration, en particulier, les réutilise telles quelles. Recalibrez-le comme ci-dessous, et refaites les calibrations croisées où il intervient.

Pour recalibrer chaque tête du nouveau lecteur :

1. Choisissez ce lecteur dans « Lecteur qui écrit les disquettes : » de la page « Lecteurs ».
2. Dans l'onglet « Écriture », choisissez dans « Image : » une image du type que vous écrivez, par exemple un ADF. Elle fixe la famille et le nombre de cylindres ; son contenu n'est pas écrit.
3. Cochez « Écriture lente » et choisissez « Test fin : tous les cylindres » dans « Calibration précomp : ».
4. Insérez une disquette sacrifiée, cliquez sur « Calibrer », puis sur « Lancer la calibration ». La fenêtre attend votre clic : une calibration seule ne démarre jamais d'elle-même.

La carte « Calibrer le lecteur » de la page « Accueil » fait la même calibration sans image, pour le type de disquette choisi (voir [Calibrer depuis l'Accueil](Précompensation-et-calibration#calibrer-depuis-laccueil)). Calibrer un lecteur ne remplace que ses courbes : celles des autres lecteurs ne changent pas.

Cette calibration par tête ne modifie pas la courbe commune, celle de l'écriture « Rapide ». Pour refaire aussi la courbe commune, lancez « Calibrer » avec « Écriture lente » décochée **avant** la calibration par tête. Une courbe commune plus récente rend en effet les courbes par tête périmées, et la restauration appliquerait alors la courbe commune aux deux têtes.

Autre solution : « Effacer les calibrations ». La restauration suivante en double densité calibre alors elle-même chaque tête, en test fin : sur la disquette de destination, ou sur une disquette sacrifiée si vous cochez la case de la fenêtre « Calibration precomp ». Cet effacement vaut pour tous les lecteurs : les courbes des autres lecteurs et les courbes croisées disparaissent aussi.

Les facteurs mesurés sur l'image, le lecteur cible choisi dans l'onglet « Écriture », les courbes croisées et leurs recalages sont eux aussi rattachés au lecteur. Un nouveau lecteur sans nom branché sous la même connexion reprendrait ceux de l'ancien : « Effacer les calibrations » efface les facteurs, les courbes croisées et les recalages, mais garde le choix du lecteur cible. Vérifiez ce choix dans la liste « Lecteur cible : », et refaites la calibration croisée pour ce lecteur (voir [Calibration croisée pour un lecteur cible](Précompensation-et-calibration#calibration-croisée-pour-un-lecteur-cible)).

## Les fichiers d'une restauration

Une disquette Amiga restaurée deux fois sous le nom « Workbench 1.3 », reconnue comme `amiga.amigados`, avec le dossier par défaut, laisse ces fichiers :

```
Documents\Greaseweazle Studio\Restaurations\
  Workbench 1.3 - original.adf
  Workbench 1.3 - copie relue.adf
  Workbench 1.3 - rapport.txt
  Workbench 1.3 (2) - original.adf
  Workbench 1.3 (2) - copie relue.adf
  Workbench 1.3 (2) - rapport.txt
```

| Fichier | Contenu |
|---|---|
| `<nom> - original.<ext>` | Lecture de la disquette d'origine : votre sauvegarde. `.adf` pour `amiga.*`, `.st` pour `atarist.*`, `.img` pour `ibm.*`, `.scp` en « Copie exacte du flux ». |
| `<nom> - lecture secteur incomplète.<ext>` | Lecture secteur gardée quand la détection automatique l'a relancée en copie exacte du flux, à cause de secteurs illisibles ou hors du format. |
| `<nom> - copie relue.<ext>` | Relecture de la copie, comparée à l'original secteur par secteur. Absente en copie exacte du flux. |
| `<nom> - rapport.txt` | Compte rendu : format détecté, lecteur, règles, état des huit étapes, contrôle et verdict. Son contenu est décrit dans [Restaurer une disquette](Restaurer-une-disquette). |
| `(2)`, `(3)`… | Suffixe ajouté quand une restauration du même nom existe déjà, quel que soit son mode : l'application n'écrase jamais une restauration précédente. |

Sans nom, les fichiers prennent la date et l'heure, par exemple `disquette 2026-10-15 14h05 - original.adf`. Les caractères interdits dans un nom de fichier Windows sont remplacés par `_`.

## Exemple : un extrait du fichier

Après la restauration ci-dessus, « Mode expert » décoché, `GreaseweazleGUI.json` contient notamment ceci (mise en forme simplifiée ; l'ordre des clés peut varier) :

```json
"global": {
    "drive": "A",
    "device": "",
    "time": false
},
"ui": {
    "expert": false,
    "homeCalFormat": "amiga.amigados",
    "homeCalHeads": true,
    "homeCalCyls": 0
},
"quality": {
    "jitterOk": 120,
    "jitterWatch": 250
},
"restore": {
    "folder": "D:\\Amiga\\Restaurations",
    "formatChoice": "auto"
}
```

| Clé | Signification |
|---|---|
| `global.drive` | Connexion du lecteur qui écrit, choisi dans « Lecteur qui écrit les disquettes : » de la page « Lecteurs », qui est aussi le lecteur de la restauration. Pour un lecteur nommé, c'est sa connexion ; le lecteur nommé retenu pour chaque connexion est dans le bloc `drives`. |
| `global.device` | Champ « Port COM : » de la page « Lecteurs » ; vide pour la détection automatique. |
| `global.time` | Case « Afficher les durées dans le journal » de la page « Paramètres », l'ancienne case « Chrono ». |
| `ui.expert` | Case « Mode expert » de la page « Paramètres » : `false` pour masquer les pages « Délais » et « Commande libre » et replier les options avancées de l'onglet « Écriture », `true` pour proposer ces deux pages et afficher ces options. Depuis la 12.12, toutes les autres pages sont proposées sans le mode expert. |
| `ui.homeCalFormat` | Dernier type de disquette choisi dans la fenêtre de la carte « Calibrer le lecteur », ici celui par défaut. |
| `ui.homeCalHeads`, `ui.homeCalCyls` | Case « Une courbe par tête (écriture lente et restauration) » de cette fenêtre, cochée par défaut, et nombre de cylindres retenu, 0 pour celui du type. |
| `quality.jitterOk`, `quality.jitterWatch` | [Réglage du jitter](Glossaire#réglage-du-jitter), en ns : préréglage Standard ici. |
| `restore.folder` | Dossier du cadre 3. Vide pour le dossier par défaut ; après une restauration, il contient le chemin complet du dossier utilisé. |
| `restore.formatChoice` | Choix de la liste « Format : » du cadre 1 : `auto` pour « Détection automatique (conseillée) », le défaut, `flux` pour la copie exacte du flux, sinon le nom du format. |

Le champ « Nom : » n'est pas enregistré : chaque restauration reçoit le sien, ou la date et l'heure. La clé `global.detectNone` des versions précédentes n'est plus écrite depuis la 12.11 ; une 12.10 la lit absente comme `false`.

## En cas de problème

| Situation | Que faire |
|---|---|
| `ERREUR sauvegarde configuration : ...` au journal | Le dossier de l'application n'est pas accessible en écriture (`C:\Program Files`, partage en lecture seule…). Déplacez `gw.exe`, ses fichiers et `GreaseweazleGUI.exe` dans un dossier accessible, par exemple `C:\greaseweazle-1.23\`. |
| `Configuration illisible, valeurs par défaut conservées : ...` au journal | Le fichier est endommagé, souvent après une modification manuelle. Il sera **remplacé**, calibrations comprises, au prochain enregistrement ou à la fermeture. Pour tenter de le réparer, copiez-le ailleurs avant de lancer une commande gw ou de fermer la fenêtre. |
| `Borne de précompensation réglée dans la configuration (precompMaxNs) : … ns, au lieu de 400 ns par défaut.` au démarrage | Rappel affiché à chaque démarrage tant que la borne choisie diffère de 400 ns. Rien à faire si vous l'avez choisie ; sinon, choisissez « Automatique » dans la liste « Borne de précompensation : » des options avancées (voir [Régler la borne de précompensation](#régler-la-borne-de-précompensation)). |
| `Borne de précompensation (precompMaxNs) de … ns ramenée à … ns : …` au démarrage | La valeur du fichier sort de la plage de 300 à 470 ns : l'application applique la limite la plus proche, et l'écrit à la place au prochain enregistrement. Corrigez la valeur si ce n'est pas celle que vous vouliez. |
| `Borne de précompensation (precompMaxNs) illisible (…) : 400 ns par défaut.` au démarrage | La valeur du fichier n'est pas un nombre, par exemple un mot ou `true`. L'application applique 400 ns, et l'écrit à la place au prochain enregistrement. Saisissez un nombre si vous voulez une autre borne. |
| `Préchauffage du lecteur (calWarmupMinutes) de … min ramené à … min : il va de 0 à 30 min.` au démarrage | La durée du fichier sort de la plage de 0 à 30 minutes : l'application applique la limite la plus proche, et l'écrit à la place au prochain enregistrement. Voir [Régler la durée du préchauffage](#régler-la-durée-du-préchauffage). |
| `Préchauffage du lecteur (calWarmupMinutes) illisible (…) : 5 min par défaut.` au démarrage | La valeur du fichier n'est pas un nombre, par exemple `"2,5"` entre guillemets ou `true`. L'application applique 5 minutes, et l'écrit à la place au prochain enregistrement. |
| « Mode expert » s'est coché seul | Vous avez ouvert la page « Délais » ou « Commande libre », qui le demandent, ou votre fichier vient d'une version sans section `ui`. Décochez-le si vous le souhaitez. |
| `%TEMP%\GreaseweazleGUI` occupe de plus en plus de place | Rien n'y est supprimé en fin d'opération. Videz-le, application fermée. |
| La fenêtre « Calibrations d'un autre calcul » s'ouvre après une mise à jour | Comportement normal : la configuration contient des courbes d'un autre calcul de calibration. Choisissez « Recalibrer (conseillé) », puis prévoyez une disquette sacrifiée pour la prochaine calibration, ou « Conserver ces courbes » (voir [Précompensation et calibration](Précompensation-et-calibration)). |
| Cette fenêtre revient à chaque démarrage | Vous l'avez fermée sans choisir, par « Fermer », la croix ou Échap. D'ici là, ces courbes ne servent pas, et les écritures se comportent comme après « Recalibrer (conseillé) » (voir [Calibrations d'un autre calcul](#calibrations-dun-autre-calcul)). Choisissez un bouton, ou cliquez sur « Effacer les calibrations ». |
| `Configuration d'une version antérieure : … courbe(s) de calibration rangée(s) par lecteur (…).` au premier démarrage de la 12.10 | Information : les courbes d'une configuration 12.9 sont rangées sous le lecteur qu'elles portent. Si vous aviez calibré deux lecteurs en 12.9, seule la dernière courbe de chaque famille existe : recalibrez l'autre lecteur (voir [Courbes par lecteur `driveCurves`](#courbes-par-lecteur-drivecurves)). |
| `Configuration : … lecteur(s) cible illisible(s) ou inconnu(s), ignoré(s).` au démarrage | Une entrée du bloc `targetDrive` est illisible, nomme la source elle-même ou un lecteur inconnu, souvent après une modification à la main. Le lecteur concerné écrit pour lui-même : choisissez de nouveau son lecteur cible dans l'onglet « Écriture » (voir [Lecteur cible `targetDrive`](#lecteur-cible-targetdrive)). |
| Un fichier `GreaseweazleGUI.json.calib-….bak` est apparu à côté de l'application | Copie de sécurité faite une fois avant le choix sur les anciennes calibrations. Une fois ce choix fait, vous pouvez la supprimer si vous ne comptez pas revenir à l'ancienne version. |
| `Lecteurs relus dans la copie de secours (…) : le fichier de configuration ne les contenait pas …` au démarrage | Le fichier a été enregistré par une version antérieure, ou une copie plus ancienne a été remise à sa place : vos lecteurs et leurs lecteurs cibles viennent de `GreaseweazleGUI.json.lecteurs`. Vérifiez le lecteur qui écrit et son lecteur cible, rappelés dans la pastille du bandeau ; la première opération vous fera confirmer le lecteur branché (voir [Lecteurs `drives`](#lecteurs-drives)). |
| Des fichiers `GreaseweazleGUI.json.lecteurs-….bak` sont apparus à côté de l'application | Copies faites avant de nommer, renommer ou supprimer un lecteur qui a des calibrations, ou d'annuler un recalage : les 5 plus récentes sont gardées. « Revenir à une calibration précédente… » sait y relire une calibration. Vous pouvez les supprimer si vous n'en avez plus besoin. |
| `Configuration : … recalage(s) de courbe croisée et … mémoire(s) d'écriture pour un lecteur cible illisibles, ignorés.` au démarrage | Une entrée des blocs `targetRecal` ou `lastTargetWrite` est illisible, souvent après une modification à la main : elle est ignorée. Le recalage reprend à la prochaine relecture admise (voir [Recalages `targetRecal` et mémoire `lastTargetWrite`](#recalages-targetrecal-et-mémoire-lasttargetwrite)). |
| Dans la page « Restauration », l'étape « Calibrer le lecteur si nécessaire » est en orange, marquée « ! » | La calibration utilisée mérite d'être refaite : autre lettre de lecteur, mesure sur le contenu d'une image, courbe non convergée, autre calcul conservé à votre demande, courbe au plafond de son calcul, ou courbe plus courte que l'image (« courbe de … cylindres pour une image de … »). Le journal affiche `Remarque sur cette calibration : ...`, suivi de la façon de la refaire. Après un changement de lecteur ou de PC, recalibrez avant la prochaine restauration (voir [Changer de PC ou de lecteur](#changer-de-pc-ou-de-lecteur)). |
| Des fichiers `GreaseweazleGUI.json.ref-….bak` sont apparus à côté de l'application | Copies de la configuration faites avant le remplacement d'une calibration complète, « Effacer les calibrations » ou un retour à une calibration précédente : les 10 plus récentes sont gardées. Elles permettent de [revenir à une calibration précédente](#revenir-à-une-calibration-précédente). Vous pouvez les supprimer si vous n'en avez plus besoin. |
| La restauration refuse de démarrer : `Dossier de sauvegarde inaccessible : ...` | Le dossier du cadre « 3. Sauvegarde (original lu, copie relue, rapport) » ne peut pas être créé. Choisissez-en un autre avec le bouton à droite du champ, ou videz le champ pour revenir au dossier par défaut. |

Les autres problèmes sont classés par situation dans [Dépannage](Dépannage).

## Détails techniques

### Fichiers créés par l'application

| Emplacement | Contenu |
|---|---|
| `GreaseweazleGUI.json`, à côté du script ou de l'exécutable | Configuration : options des onglets, état de la fenêtre, lecteurs nommés, profils et courbes calibrés de chaque lecteur, courbes croisées et leurs recalages compris, niveaux et formes de la calibration rapide, mémoire par marque de disquette, facteurs mesurés sur l'image, lecteur cible de chaque lecteur et dernière écriture pour chaque lecteur cible, borne de précompensation, durée du préchauffage, référence de « Qualité & alignement », mode expert, jitter, réglages de la restauration et de la comparaison, liste de référence de la Bibliothèque, derniers choix de la fenêtre de calibration de l'Accueil et de sa fenêtre de nettoyage. Le supprimer, application fermée, efface ces calibrations et cette référence. |
| `GreaseweazleGUI.json.ref-<famille>-<AAAAMMJJ-HHMM>.bak` | Copie de la configuration faite avant le remplacement d'une calibration complète existante, « Effacer les calibrations » ou un retour à une calibration précédente, 10 au plus. Relue, sans être modifiée, par « Revenir à une calibration précédente… » (voir [Revenir à une calibration précédente](#revenir-à-une-calibration-précédente)). |
| `GreaseweazleGUI.json.lecteurs-<AAAAMMJJ-HHMMSS>.bak` | Depuis la 12.11 : copie faite avant de nommer, renommer ou supprimer un lecteur qui a des calibrations, ou d'annuler un recalage, 5 au plus. Relue, comme les copies `.ref-`, par « Revenir à une calibration précédente… ». |
| `GreaseweazleGUI.json.lecteurs` | Depuis la 12.11 : copie de secours de vos lecteurs nommés et de leurs lecteurs cibles, écrite après un enregistrement réussi qui les change, jamais supprimée (voir [Lecteurs `drives`](#lecteurs-drives)). |
| `GreaseweazleGUI.json.calib-v<calcul>-avant-v<calcul actuel>.bak` ou `GreaseweazleGUI.json.calib-ancienne-avant-v<calcul actuel>.bak` | Copie de la configuration faite au chargement, avant tout enregistrement, quand elle contient des courbes d'un autre calcul. Créée une seule fois par nom, jamais remplacée, jamais relue. |
| `GreaseweazleGUI.json.calib-v<version>.bak` ou `GreaseweazleGUI.json.calib-ancienne.bak` | Copie faite par les versions 12.1 à la première 12.3 publiée, avant d'abandonner les calibrations d'une autre version. Seule `GreaseweazleGUI.json.calib-v12.2.bak` peut être relue (voir plus bas). |
| `%TEMP%\GreaseweazleGUI\` | Fichiers de travail, jamais supprimés : images extraites des archives ZIP ; images de comparaison `cmp-AAAAMMJJ-HHMMSS-reference.<ext>` et `cmp-AAAAMMJJ-HHMMSS-disquette.<ext>` ; flux de mesure `align.scp` ; motif de test `precomp-pattern.hfe` et relecture `precomp-calib.scp` ; relecture `contenu-mesure.scp` de la mesure de la disquette sur l'image (40 cylindres, deux têtes, 3 tours), qui garde la dernière passe ; image de géométrie `precomp-geometry.hfe` de la carte « Calibrer le lecteur » ; flux `check-r<passe>-<n>.scp` du contrôle après écriture ; sondes `restore-probe-AAAAMMJJ-HHMMSS.<ext>` ; fichiers de la détection du format `detect-AAAAMMJJ-HHMMSS.scp` (pistes 0.0 et 0.1), `-amiga.adf` (décodage AmigaDOS), `-boot.img` (secteur de démarrage) et `-sonde.scp` (cylindres 1, 40 et 79). Seules exceptions : les lectures de préchauffage `precomp-warmup.scp` (calibration) et `write-warmup.scp` (écriture lente), supprimées après chaque lecture. |
| `%LOCALAPPDATA%\GreaseweazleGUI\index-*.tsv` | Index de la Bibliothèque, un fichier par racine indexée. |
| `%LOCALAPPDATA%\GreaseweazleGUI\hash-*.tsv` | Empreintes des fichiers identifiés avec la liste de référence, un fichier par racine (16 premiers chiffres du MD5 de son chemin). Une ligne par fichier, ajoutée à sa première identification : chemin, taille, date, CRC-32, MD5, SHA-1. Un fichier modifié depuis, de même taille mais d'une autre date, est identifié de nouveau. |

Les autres fichiers à nom fixe (`align.scp`, `precomp-pattern.hfe`, `precomp-calib.scp`, `contenu-mesure.scp`, `precomp-geometry.hfe`, `check-*`) sont remplacés à chaque usage ; `precomp-calib.scp` et `contenu-mesure.scp` sont supprimés avant chaque relecture. Ceux qui portent la date et l'heure (`cmp-*`, `restore-probe-*`, `detect-*`) s'accumulent.

### Fichiers créés à votre demande

| Fichier | Origine |
|---|---|
| `<nom> - original.<ext>` | Restauration. Mode secteur : image lue avec `--format=<format> --revs=5 --retries=10 --seek-retries=2`. Copie exacte du flux : flux `.scp` lu avec `--revs=5`. |
| `<nom> - lecture secteur incomplète.<ext>` | Restauration en détection automatique : lecture secteur incomplète, renommée avant sa relance en copie exacte du flux. |
| `<nom> - copie relue.<ext>` | Restauration, mode secteur seulement : relecture de la copie avec `--retries=0`. |
| `<nom> - rapport.txt` | Restauration : écrit en UTF-8 avec BOM, y compris quand la restauration échoue ou est interrompue. |
| `restore-probe-AAAAMMJJ-HHMMSS.<ext>`, dans `%TEMP%\GreaseweazleGUI\` | Restauration : relecture du cylindre 0 de la destination en mode secteur, ou de la piste de l'empreinte en copie de flux, pour reconnaître l'original. |
| `gw-log-AAAAMMJJ-HHMMSS.txt` | Bouton « Exporter » de la barre du bas : contenu du journal, en UTF-8. La fenêtre d'enregistrement s'ouvre dans le dossier de l'application. |

Dossier des restaurations vide : `Documents\Greaseweazle Studio\Restaurations` (`Restorations` en anglais), sous le dossier Documents de Windows, éventuellement redirigé par OneDrive. Un chemin relatif est pris par rapport au dossier de l'application, et le dossier est créé s'il n'existe pas. Nom vide : `disquette AAAA-MM-JJ HHhMM` (`disk ...` en anglais). Tant qu'un fichier `<nom> - rapport.txt`, `<nom> - original.<ext>` ou `<nom> - lecture secteur incomplète.<ext>` existe déjà, quelle que soit l'extension (`.adf`, `.st`, `.img`, `.scp`), le nom reçoit le suffixe ` (2)`, ` (3)`…

### Enregistrement de la configuration

La configuration est enregistrée :

- à chaque lancement d'une commande gw, sauf pendant une restauration et pendant la recherche des connexions de la carte « Tester le Greaseweazle » ;
- après chaque geste de la fenêtre « Lecteurs », après un retour à une calibration précédente, après un recalage confirmé de la courbe croisée, et à la fin d'une écriture pour un lecteur cible gardée en mémoire, hors restauration ;
- après « Réinitialiser » ;
- à la fin d'une calibration menée à terme, hors restauration ;
- au clic sur « Refaire sur une autre disquette », avec la calibration d'avant la calibration A, puis quand vous conservez la courbe A ou abandonnez les deux. La courbe B est enregistrée à sa fin, comme toute calibration. Pendant la calibration B, la courbe A n'existe donc qu'en mémoire : si vous fermez l'application avant la fin de B, elle est perdue ;
- à la validation de la fenêtre « Réglage du jitter » ;
- à la fermeture de la fenêtre de la carte « Calibrer le lecteur », calibration lancée ou non ;
- par le bouton « Enregistrer » ;
- à la fermeture de la fenêtre.

Pendant une restauration, rien n'est enregistré : ses réglages temporaires de l'onglet « Écriture » ne doivent pas être retenus. La configuration est enregistrée à la fin de la restauration, réussie ou non, une fois l'onglet « Écriture » remis dans son état d'avant, avec les calibrations et les niveaux obtenus. Si vous fermez la fenêtre pendant une restauration, après confirmation, l'onglet « Écriture » est rétabli tel qu'avant la restauration, puis la configuration est enregistrée.

Depuis la 12.12, le préréglage qu'une écriture de la page « Écrire » applique à l'onglet « Écriture » y reste après l'opération, qu'elle ait réussi, échoué, été arrêtée ou refusée, et il est enregistré avec la configuration : vos réglages d'avant ne reviennent plus. Le journal le signale (« Bibliothèque : opération terminée. L'onglet Écriture garde l'image et les réglages de l'opération : …, …. »). Une image écrite depuis une archive ZIP reste aussi dans l'onglet : son fichier extrait est gardé dans le dossier temporaire, dans un sous-dossier propre à l'archive ; au démarrage, les images extraites lors des séances précédentes sont supprimées, sauf celle encore affichée dans l'onglet (voir [Ce que règlent les cartes Rapide et Soignée](Écriture#ce-que-règlent-les-cartes-rapide-et-soignée)). La restauration, elle, rétablit toujours l'onglet à sa fin.

« Réinitialiser » ne touche ni au Greaseweazle, ni aux images, ni à l'index de la Bibliothèque. Il conserve vos lecteurs nommés, les profils et courbes calibrés, courbes croisées et recalages compris, la mémoire par marque, les facteurs mesurés sur l'image, le lecteur cible choisi pour chaque lecteur, la mémoire des écritures pour un lecteur cible, la référence de « Qualité & alignement » et la case « Mode expert ». Le champ `--precomp` reprend le profil standard calibré. Il remet en revanche le lecteur qui écrit sur `A`, le jitter sur le préréglage Standard, la borne de précompensation sur « Automatique » (`precompMaxNs` à 400 ns, `precompMaxAuto` à vrai), la case « Corriger les zones écartées de l'attendu (lecteur cible) » sur cochée, depuis la 12.13 la case « Corriger une tête écartée de l'attendu (lecteur cible) » de la page « Paramètres » sur cochée, depuis la 12.14 la case « Adapter la précompensation à la longueur de chaque piste (images IPF) » sur cochée, le seuil de famille `precompThresholdNs` sur 1 950 ns, « Durée du préchauffage » sur 5 min, les cases « Préchauffer le lecteur avant l'écriture lente (…) », « Préchauffer le lecteur avant la calibration complète (…) » et « Mesurer la disquette avant l'écriture lente : … » sur cochées, le nettoyage de la page « Outils » sur 3 passes de 500 ms, et les formats de la restauration et de la comparaison sur la détection automatique. Il retire la liste de référence de la Bibliothèque, sans supprimer son fichier. Le type de la fenêtre de calibration de l'Accueil, ses choix et ceux de sa fenêtre de nettoyage reviennent aussi à leurs valeurs par défaut. Depuis la 12.11, la configuration est aussitôt réenregistrée ; jusqu'à la 12.10, le fichier était supprimé, et les calibrations n'étaient réécrites qu'au prochain enregistrement.

Un fichier illisible est ignoré au démarrage, et le journal le signale. Une valeur absente prend sa valeur par défaut : l'application lit ainsi le fichier d'une version précédente.

### Sections du fichier

| Section | Clés |
|---|---|
| `_comment`, `_saved` | Commentaire fixe et date du dernier enregistrement. |
| `window` | `width`, `height`, `split` (séparateur pages / journal), `maximized`, `logVisible`. Depuis la 12.12, la fenêtre s'ouvre en 1 000 × 700 pixels et fait au moins 964 × 620 pixels (816 × 620 jusqu'à la 12.11). Une largeur enregistrée de 800 pixels ou plus, mais sous ce minimum, est portée au minimum et la hauteur gardée ; une taille plus petite est ignorée. |
| `global` | `drive`, `device`, `time`. `detectNone`, de la recherche des lecteurs au démarrage retirée en 12.11, n'est plus écrite. |
| `drives` | Depuis la 12.11, au premier niveau : lecteurs nommés et dernier lecteur choisi par connexion, écrit seulement quand un lecteur a été enregistré (voir « Lecteurs `drives` » plus bas). |
| `library` | `root` (dossier racine), `imagesOnly`, `dat` (chemin de la liste de référence choisie par « Liste de référence… », vide par défaut). Depuis la 12.12 : `view`, l'affichage choisi dans « Affichage : » (`large`, le choix par défaut, `small`, `details` ou `tree` pour « Dossiers »), `paneW` et `filesH`, la largeur du panneau du jeu et la hauteur de la liste de ses fichiers réglées par les séparateurs (0 : taille automatique). La case « Aussi dans les dossiers » et les filtres de la liste ne sont pas enregistrés. |
| `write` | Onglet « Écriture » et calibrations (tableau suivant). |
| `read` | Page « Lecture / Dump » : `file`, `format`, `revs` (« Tours »), `retries` (« Essais »), `tracks`, `raw`, `reverse`, `densel`, `diskdefs`. |
| `convert` | `input`, `output`, `format`, `tracks`. |
| `compare` | `reference`, `formatChoice`, `retries`. `formatChoice` : `auto` (« (détection automatique) », par défaut), ou un format de gw choisi ou saisi dans la liste ; une valeur inconnue donne `auto`. L'ancienne clé `format` n'est plus écrite ni relue. |
| `align` | `head`, `cyls`, `revs`, `loop`, `pause`, `presetCode` (`quick`, `std`, `full` ou `custom`, lu en priorité), `preset` (texte traduit, gardé pour les versions précédentes), `guide`, `reference` (score par piste de la référence), `referenceLabel`, et depuis la 12.12 `targetJudge` (case « Juger pour le lecteur cible », `true` par défaut). Les scores de `reference` sont ceux du calcul de la version qui l'a fixée : une référence antérieure à la 12.8.2 n'est pas recalculée. Depuis la 12.14, seuls les scores chiffrés y sont enregistrés : une piste dont le score n'a pas pu être calculé n'y figure pas. L'assistant d'alignement, lui, n'enregistre rien : ni la case « En continu », ni la pause, ni ses résultats. |
| `tools` | `seek`, `eraseTracks`, `passes` et `linger` (nettoyage de la page « Outils » : 3 passes de 500 ms par défaut ; une configuration d'une version précédente restée à l'ancien défaut, 3 × 100 ms, passe à 3 × 500 ms, avec une ligne du journal), `pin`, `pinLevel`. Derniers choix de la fenêtre de nettoyage, enregistrés au lancement d'un nettoyage : `cleanWet` (disquette humide, `true` par défaut, sauf `false` explicite), `cleanCyls` (80 ou 40 pistes ; toute autre valeur donne 80), `cleanPreset` (durée : 0 Standard par défaut, 1 Courte, 2 Longue ; ramené entre 0 et 2). Le réglage de la page « Outils », choisi comme durée, ne modifie pas `cleanPreset`. |
| `delays` | Une entrée par délai de la page « Délais », avec `on` (case cochée) et `val`. |
| `free` | `command` (« Commande libre »), `helpAction`. |
| `ui` | `expert`. Section absente d'une configuration d'une version précédente : le mode expert est alors activé, pour ne rien changer aux habitudes. Une première installation, sans fichier, démarre sans. `homeCalFormat` : dernier type choisi dans la fenêtre de la carte « Calibrer le lecteur », `amiga.amigados` par défaut. C'est un nom de format de gw 1.23, ou l'un des types propres à l'application : `app.long` (« Amiga longues pistes (IPF, HFE) »), `app.flux` (flux) et `app.free` (géométrie libre). Un nom inconnu est ignoré, et le défaut conservé. `homeCalHeads` : case « Une courbe par tête (écriture lente et restauration) » de cette fenêtre, `true` par défaut. `homeCalCyls` : cylindres retenus dans cette fenêtre, de 0 à 84, 0 pour le nombre du type. |
| `quality` | `jitterOk` et `jitterWatch`, en ns, 120 et 250 par défaut. Au chargement, `jitterOk` est ramené entre 30 et 300, `jitterWatch` entre `jitterOk` + 10 et 600. |
| `restore` | `folder` (dossier vide par défaut) et `formatChoice` (`auto` par défaut, `flux`, ou un des 8 formats de la liste ; une valeur inconnue donne `auto`). Le lecteur de la restauration est `global.drive`. Les anciennes clés `source`, `target` et `format` ne sont plus relues, et disparaissent au premier enregistrement. |

### Section `write`

| Clé | Contenu |
|---|---|
| `precompStd`, `precompLong` | Profils communs des familles standard 2 µs et long track. Valeurs d'origine : `0=70:40=100:65=140` et `0=85:20=110:40=120:65=140`. La famille haute densité n'a pas de profil enregistré : son profil commun est celui de sa courbe commune `hd`, sinon le profil d'origine `0=70:40=100:65=140`. |
| `precompThresholdNs` | Seuil de cellule, 1 950 ns par défaut : une image à cellule plus courte relève de la famille long track. |
| `precompMaxNs` | Borne des valeurs calibrées, en ns, 400 par défaut, liste « Borne de précompensation : » des options avancées. Ramenée entre 300 et 470 au chargement ; champ absent ou valeur illisible : 400. Écrite à chaque enregistrement ; chaque courbe garde la sienne dans `maxNs`. Elle vaut pour la double densité et le long track ; la haute densité en prend la moitié, sans champ propre. Voir [Régler la borne de précompensation](#régler-la-borne-de-précompensation), et la raison de cette plage dans [Borne de précompensation](Calibration-détails-techniques#borne-de-précompensation). |
| `precompMaxAuto` | Depuis la 12.11 : `true` pour le réglage « Automatique » (400 ns en standard, 470 ns en long track ; `precompMaxNs` vaut alors 400), `false` pour une valeur choisie. À la relecture, 400 ns sans la clé ou avec la clé à `true` est le réglage automatique, 400 ns avec la clé à `false` est « 400 ns » choisi, et toute autre valeur est une valeur choisie, quoi que dise la clé. Une version antérieure ignore cette clé et lit 400 ns comme son défaut. |
| `zoneFix` | Depuis la 12.11 : case « Corriger les zones écartées de l'attendu (lecteur cible) », de nouveau `true` par défaut depuis la 12.13 (`false` en 12.12), y compris quand la clé est absente. Une version antérieure à la 12.11 l'ignore. |
| `zoneFixDef` | Depuis la 12.12 : marqueur `off`, écrit à chaque enregistrement. Sans lui, au premier lancement de la 12.12, la case est décochée une fois, même si elle était cochée, avec une ligne du journal ; votre choix est ensuite gardé. La 12.13 l'écrit toujours, sans s'en servir : une 12.12 relancée ne décoche pas la case. |
| `zoneFixDef1213` | Depuis la 12.13 : marqueur `on`, écrit à chaque enregistrement. Sans lui, au premier lancement de la 12.13, la case est cochée une fois, même si elle était décochée, avec une ligne du journal ; votre choix est ensuite gardé. Une version antérieure l'efface à son enregistrement : de retour en 12.13, une case décochée entre-temps est de nouveau cochée une fois. |
| `headFix` | Depuis la 12.13 : case « Corriger une tête écartée de l'attendu (lecteur cible) » de la page « Paramètres », `true` par défaut, y compris quand la clé est absente. Écrite à chaque enregistrement ; une version antérieure l'ignore. |
| `trackLenFix` | Depuis la 12.14 : case « Adapter la précompensation à la longueur de chaque piste (images IPF) » de la page « Paramètres », thème « Écriture », `true` par défaut, y compris quand la clé est absente. `false` : chaque piste d'une image IPF reçoit la précompensation de la famille de l'image, comme en 12.13 (voir [Précompensation selon la longueur de piste](Glossaire#précompensation-selon-la-longueur-de-piste)). Écrite à chaque enregistrement ; une version antérieure l'ignore. |
| `measureAsk` | Depuis la 12.12 : fenêtre « Mesure de la disquette », `ask` (« Demander à chaque fois », par défaut), `measure` (« Mesurer la disquette, sans demander ») ou `nomeasure` (« Écrire sans mesure, sans demander »). Posée par la case « Retenir ce choix et ne plus afficher cette fenêtre (modifiable dans Paramètres) », changée dans la page « Paramètres ». Une version antérieure l'ignore. |
| `calWarmupMinutes` | Champ « Durée du préchauffage » de l'onglet « Écriture », en minutes, décimales admises (`2.5`), 5 par défaut. Elle vaut pour la calibration complète et pour l'écriture lente ; 0 supprime les deux. Ramenée entre 0 et 30 au chargement, avec une ligne du journal ; valeur illisible : 5, signalée de même. Voir [Régler la durée du préchauffage](#régler-la-durée-du-préchauffage). |
| `slowWarmup` | Case « Préchauffer le lecteur avant l'écriture lente (…) », `true` par défaut. Sans effet quand `calWarmupMinutes` vaut 0 : la case est alors inactive. |
| `calibWarmup` | Case « Préchauffer le lecteur avant la calibration complète (…) », de l'onglet « Écriture » comme de la fenêtre de la carte « Calibrer le lecteur », `true` par défaut. Sans effet quand `calWarmupMinutes` vaut 0. |
| `levelBeforeWrite` | Case « Mesurer la disquette avant l'écriture lente (…) », `true` par défaut, y compris quand la clé est absente. Écrite à chaque enregistrement. Avec `calMode` à 2, la case est cochée et verrouillée : la disquette est toujours mesurée, la clé garde sa valeur pour les autres modes. Voir [La mesure de la disquette avant l'écriture](Écriture-lente#la-mesure-de-la-disquette-avant-lécriture). |
| `levelBeforeWriteMode` | Liste « Mesure : » de l'onglet « Écriture » : `content` pour « sur l'image à écrire (environ 12 min) », par défaut, y compris quand la clé est absente ou illisible, `quick` pour « rapide, au motif (1 à 2 min) », ou `complete` pour « complète, au motif (26 à 31 min) », la [mesure complète de cette disquette](Précompensation-et-calibration#la-mesure-complète-de-cette-disquette) avant une écriture lente. **Migration unique** : une configuration sans `contentCalc`, écrite par une version antérieure à la 12.8.1, passe de `quick` à `content`, avec une ligne du journal, parce que la 12.8 écrivait sa valeur par défaut à chaque enregistrement ; `complete`, choix explicite, est gardé. `contentCalc` est ensuite écrit, et la migration ne se refait pas. Une version 12.8 qui relit `content` le remplace par son défaut, `quick`. |
| `contentCalc` | Version de la mesure de la disquette sur l'image : `12.11` depuis la 12.11 (facteur réglé par l'asymétrie), `12.9` depuis la 12.9, `12.8.1` auparavant. Écrite à chaque enregistrement ; chaque facteur mesuré porte la sienne. Sa présence marque une configuration déjà passée par la 12.8.1. |
| `contentKMid`, `contentKLow` | Niveaux moyen et bas de la mesure sur l'image, en fraction de la courbe du lecteur : 0,6 et 0,25 par défaut. Ils ne se règlent que dans ce fichier, application fermée. Au chargement, `contentKMid` doit aller de 0,3 à 0,8, `contentKLow` de 0 à 0,5, et `contentKLow` rester inférieur d'au moins 0,2 à `contentKMid` ; sinon, les deux défauts sont repris, avec une ligne du journal. Le niveau bas est aussi le plus petit facteur mesurable. |
| `contentKeepMeasures` | Nombre de mesures sur l'image dont les relectures sont gardées, de 0 à 20, 5 par défaut ; 0 n'en garde aucune. Depuis la 12.9, les relectures de chaque passe, `contenu-AAAAMMJJ-HHMMSS-<lecteur>-p<n>.scp`, et un fichier JSON qui décrit la mesure sont gardés dans `%TEMP%\GreaseweazleGUI\mesures-image`, environ 330 Mo pour 5 mesures ; les plus anciens sont supprimés au lancement d'une mesure. |
| `driveFactors` | Facteurs mesurés sur l'image, un enregistrement par tête mesurée, 80 au plus (voir « Facteurs mesurés `driveFactors` » plus bas). |
| `targetDrive` | Lecteur cible choisi pour chaque lecteur qui écrit, liste « Lecteur cible : » de l'onglet « Écriture » : une entrée « lecteur source » → « lecteur cible » (voir « Lecteur cible `targetDrive` » plus bas). Remplace depuis la 12.10 le bloc `targetCorrection`. |
| `targetRecal`, `lastTargetWrite` | Depuis la 12.11 : recalages des courbes croisées et dernière écriture pour chaque lecteur cible, écrits seulement quand ils ont une entrée (voir « Recalages `targetRecal` et mémoire `lastTargetWrite` » plus bas). Depuis la 12.12, `targetRecal2` et `lastTargetWrite2`, ceux de la nouvelle règle ; l'ancien `targetRecal` est gardé tel quel pour une version précédente. |
| `calibCalc` | Version du calcul de calibration de l'application pour la double densité et le long track, `12.10`. Écrite à chaque enregistrement ; chaque courbe porte la sienne dans `calc`. Absente d'une configuration écrite par une version plus ancienne, y compris la première version 12.3 publiée. Le calcul haute densité, `12.7`, n'a pas de champ dans cette section : seules les courbes haute densité le portent, dans leur `calc`. |
| `calibVersion` | Version de Greaseweazle Studio qui a enregistré le fichier, par exemple `12.8`, pour information. Elle sert seulement à nommer la copie `.bak` quand les courbes mises de côté relèvent de plusieurs calculs ou d'un calcul inconnu, et à reconnaître une configuration de la première version 12.3 publiée. |
| `calibAlgo` | Famille de modèle des courbes, `seg1` (monotone par segments), pour information. |
| `driveCurves` | Depuis la 12.10, les courbes calibrées de tous les lecteurs, courbes croisées comprises, chacune sous sa clé « lecteur\|clé » : `A\|std`, `0\|std_h1`, `A>0\|std_h0`… (voir « Courbes par lecteur `driveCurves` » plus bas). C'est ce bloc que la 12.10 relit. |
| `precompCurves` | Courbes calibrées du lecteur qui écrit au moment de l'enregistrement, au format des versions précédentes, pour qu'une 12.9 relise la configuration : `std` et `long` (communes), `std_h0`, `std_h1`, `long_h0`, `long_h1` (par tête, [écriture lente](Écriture-lente)). Famille haute densité : `hd` (commune), `hd_h0` et `hd_h1` (par tête), écrites seulement quand la courbe existe : sans calibration haute densité, ces clés sont absentes. Une courbe d'un autre calcul en attente de votre choix y reste telle quelle, sans servir. La 12.10 ne lit ce bloc que dans une configuration sans `driveCurves`, écrite par une version antérieure. |
| `levelAlgo` | Format des résultats de la calibration rapide, toujours écrit `lvl1`, pour qu'une version 12.7 relise les enregistrements non adaptés. Au chargement, `lvl1` et `lvl2` sont acceptés ; toute autre valeur fait ignorer `levelShifts`. |
| `levelShifts` | Résultats de la calibration rapide (voir plus bas). |
| `levelBrand` | Dernière marque choisie dans le champ « Marque de la disquette insérée : », proposée par défaut à la calibration rapide suivante ; vide pour « (non précisée) ». |
| `levelBrands` | Mémoire par marque de disquette (voir plus bas). |
| `precomp`, `precomp1` | Champs `--precomp` de la tête 0 (ou commun) et de la tête 1. |
| `precompOn` | Case « Précompensation (--precomp) : ». |
| `precompProfileCode`, `precompProfile` | Profil : code `auto`, `std`, `long` ou `manual`, lu en priorité, et texte traduit (« Auto (selon image) », « Standard 2 us », « Long track 1,89 us » ou « Manuel »), gardé pour les versions précédentes et relu à défaut de code. |
| `slowWrite` | Case « Écriture lente ». |
| `postCheck`, `repairMax` | « Contrôler toutes les pistes » et « Passes de réécriture : », ramené entre 0 et 10 au chargement. |
| `calMode` | 0 « Test standard : 1 cylindre sur 10 », 1 « Test fin : tous les cylindres », 2 « Test rapide : niveau et forme par disquette ». |
| `preErase` | Case « Effacer avant d'écrire », `true` par défaut. La clé est celle de l'ancienne case « Pré-effacer chaque piste », dont elle garde la valeur. |
| `eraseMode` | `hfreq`, écrit à chaque enregistrement : il marque une configuration déjà passée par la 12.8.2. **Migration unique** : une configuration sans ce marqueur, avec `preErase` à `false`, voit la case recochée au chargement, avec une ligne du journal. Le choix suivant est gardé. |
| `eraseEmpty`, `noVerify`, `reverse`, `hardSectors`, `genTg43`, `retries`, `tracks`, `densel`, `fakeIndex`, `diskdefs`, `file`, `format` | Autres options de l'onglet « Écriture ». |

Le délai de 120 s de l'avertissement « Calibration precomp », appliqué seulement avec la case « Écriture sans surveillance » de l'onglet « Écriture », est fixé dans le code. Aucune clé n'enregistre ni ce délai, ni cette case, décochée à chaque démarrage, ni la case de la disquette sacrifiée, décochée à chaque ouverture de la fenêtre.

### Champs d'une courbe

| Champ | Contenu |
|---|---|
| `family`, `head`, `drive`, `date` | Famille, tête (courbe par tête seulement), lettre du lecteur qui a écrit le motif, date. |
| `target` | Depuis la 12.10 : lettre du lecteur qui a relu le motif, pour une courbe croisée ; vide pour une courbe ordinaire. |
| `model` | Modèle d'ajustement : `lin`, `inv`, `inv2`, `iso`, ou `seg` (monotone par segments), suivi de `+c` après des corrections locales. |
| `spec` | Profil `--precomp` obtenu. |
| `method` | `motif` pour le motif de test. Une courbe plus ancienne, mesurée sur le contenu d'une image, est refaite par les écritures « Rapide » et « Soignée », mais conservée par la restauration. |
| `values` | Valeur de chaque cylindre. |
| `cyls`, `ys`, `sig`, `kinds` | Mesures, avec leur incertitude et, pour les courbes récentes, leur nature (`outlier` pour un point isolé). |
| `res`, `converged` | Résidus de la dernière vérification, sans correction de dérive, et indicateur de convergence. Un [témoin de dérive](Glossaire#témoin-de-dérive) jugé sur sa première mesure garde le résidu de la vérification précédente. |
| `breaks` | Cylindres où le besoin change de sens : le pic, puis le creux s'il y a une remontée. Ce sont les traits en pointillés de la fenêtre « Courbe ». |
| `slope` | Pente moyenne mesurée, en ns de décalage par ns de précompensation, négative : la « Pente moyenne » du journal. |
| `bits` | Cellules par piste du motif de test, qui traduisent la densité de l'image : 101 344 pour un ADF, 202 688 pour un ADF haute densité, 200 000 pour un autre format à secteurs haute densité. Une courbe d'au moins 150 000 cellules est traitée comme une courbe haute densité. |
| `test` | `std` (test standard) ou `fine` (test fin). |
| `version` | Version de Greaseweazle Studio qui a produit la courbe. |
| `algo` | Famille de modèle, `seg1`, pour information. |
| `calc` | Calcul de calibration de la courbe : `12.10` pour une courbe double densité ou long track faite avec le calcul actuel, `12.7` pour une courbe haute densité (voir ci-dessous). |
| `keptFor` | Calcul pour lequel vous avez conservé une courbe d'un autre calcul, par exemple `12.8.2`, ou `12.7` pour une courbe haute densité ; vide sinon. |
| `contra` | Cylindres de la [zone non reproductible](Glossaire#zone-non-reproductible) de la courbe, où les deux vérifications se contredisent. Champ écrit seulement s'il y en a. La fenêtre « Courbe » les repère, et leur résidu est vide (`null`) dans `res` : aucune mesure n'a été faite à la valeur retenue. |
| `maxNs` | Borne des valeurs de la courbe, en ns : la valeur de `precompMaxNs` lors de la calibration, `400` par défaut, ou sa moitié pour une courbe haute densité, `200` par défaut. Absent, ou `null`, des courbes des calculs antérieurs, dont la borne vaut alors 300 ns. |

Une courbe sans `slope` ou sans `bits`, antérieure à la 12.3, ne peut pas servir de référence à la calibration rapide. Les champs `calc` et `keptFor` sont absents ou vides dans les courbes des versions antérieures et de la première version 12.3 publiée. Le champ `contra` n'existe pas dans les courbes des calculs antérieurs à 12.6.

Le champ `maxNs` fixe le plafond propre à chaque courbe. Une courbe conservée d'un calcul antérieur à la 12.4 garde ainsi son plafond de 300 ns, sans être recalculée. Changer `precompMaxNs` ne modifie de même ni les valeurs ni le `maxNs` d'une courbe enregistrée (voir [Borne de précompensation](Calibration-détails-techniques#borne-de-précompensation)). La fenêtre « Calibrations d'un autre calcul » et la restauration signalent une courbe qui atteint ce plafond (voir le paragraphe « Borne enregistrée » de [Bilan et enregistrement](Calibration-détails-techniques#bilan-et-enregistrement), dans les détails techniques de la calibration). Pour la calibration rapide, la zone terminale à cette borne est celle du [témoin du plafond](Glossaire#témoin-du-plafond).

### Enregistrements `levelShifts`

Chaque enregistrement décrit la dernière calibration rapide faite avec une courbe de référence, pour une tête :

| Champ | Contenu |
|---|---|
| `refKey`, `tag`, `head` | Courbe de référence (`std`, `long`, `std_h0`…). `tag` vaut `c` pour une courbe commune appliquée aux deux têtes ensemble, `0` ou `1` pour une tête, y compris une courbe commune mesurée tête par tête pendant une restauration. `head` vaut `null` seulement avec `c`. |
| `drive`, `date`, `refDate`, `refTest` | Lecteur et date de la mesure, date et type de test de la référence. |
| `delta`, `est`, `se`, `tau` | Niveau retenu en ns, niveau estimé, son incertitude et l'écart de forme. |
| `verdict`, `shape`, `reasons` | Verdict : `ok` (conforme), `approx` (approximative), `mismatch` (non conforme), `sat` (plafond atteint), `low` (plancher atteint) ou `few` (moins de 3 cylindres de niveau mesurés, sans majorité au plafond ni au plancher). `shape` garde le verdict de forme seul quand `verdict` vaut `sat`, `low` ou `few`. `reasons` : motifs d'une forme non conforme. |
| `conv`, `passes` | Niveau vérifié par une passe écrite (`true`) ou seulement estimé, et nombre de passes. |
| `cyls`, `zs`, `ds`, `sigs`, `kinds` | Mesures : cylindre, zéro mesuré, écart à la référence, incertitude et nature (`interp`, `extrap`, `cap`, `outlier`, `witness` pour un témoin de marche, `probe` pour le témoin du plafond). |
| `values`, `spec` | Courbe appliquée, une valeur par cylindre, et profil `--precomp` correspondant. |
| `sat`, `floor` | Cylindres où la référence décalée dépasse la borne actuelle, 400 ns par défaut, témoin du plafond compris quand son besoin la dépasse, ou descend sous 0 ns. Les valeurs d'une référence ramenées à une borne abaissée n'y figurent pas. |
| `hist` | Historique des niveaux vérifiés avec cette référence, 10 au plus : `date` et `delta`. |
| `version`, `algo`, `levelAlgo` | Version et famille de modèle (pour information), puis algorithme de niveau : `lvl1` pour un niveau seul, `lvl2` pour une courbe dont la forme a été adaptée à la disquette. |
| `s`, `b`, `model` | Forme adaptée (version 12.8) : échelle `s` et pente `b` ajoutées à la forme de la référence, et modèle retenu : `M0` (niveau seul), `Ms` (niveau et échelle), `Mb` (niveau et pente) ou `Msb` (les trois). Un enregistrement `lvl1` a `s` = `b` = 0 et `M0`. |
| `mode`, `brand`, `ctl`, `k` | Déroulement de la mesure, pour information (`lvl1` pour un niveau seul, `adapte` pour une forme adaptée, `refus` pour une adaptation refusée, entre autres), marque de la disquette choisie dans l'avertissement, cylindres de contrôle de la calibration rapide adaptative, et pente propre de la disquette en multiple de celle de la référence. |

Une [mesure complète de cette disquette](Précompensation-et-calibration#la-mesure-complète-de-cette-disquette) écrit, pour chaque tête, un enregistrement dont `model`, `mode`, `verdict` et `shape` valent `mesure`, avec `levelAlgo` à `lvl2`. `values` et `spec` y portent la courbe mesurée sur tous les cylindres, et `delta` l'écart moyen de cette disquette à la référence. Les courbes de `precompCurves` ne changent pas, et l'historique `hist` de la référence est gardé.

Au chargement, un enregistrement n'est repris que si sa courbe de référence existe encore avec la même date et le même lecteur, et si son `levelAlgo`, comme celui de la section `write`, vaut `lvl1` ou `lvl2`. Une version 12.7 relit les enregistrements `lvl1` et ignore les `lvl2`, qu'elle efface à son prochain enregistrement. L'enregistrement d'une référence d'un autre calcul est mis de côté avec elle, puis rétabli si vous la conservez. Une nouvelle calibration complète abandonne les enregistrements de la courbe qu'elle remplace. Ces données servent à l'affichage du niveau dans la fenêtre « Courbe », au niveau de départ de la mesure suivante et aux alertes de l'historique. Le fonctionnement de la calibration rapide est décrit dans [Précompensation et calibration](Précompensation-et-calibration).

### Mémoire par marque `levelBrands`

Chaque entrée retient, pour une marque de disquette nommée dans l'avertissement de la calibration rapide, la forme et le niveau mesurés avec une courbe de référence, pour une tête ([La mémoire par marque de disquette](Précompensation-et-calibration#la-mémoire-par-marque-de-disquette)). 30 entrées au plus sont gardées ; les plus anciennes sont supprimées.

| Champ | Contenu |
|---|---|
| `brand` | Nom de la marque, tel que vous l'avez saisi. |
| `drive`, `refKey`, `tag`, `head`, `family`, `refDate` | Lecteur, courbe de référence (`std_h0`…), tête, famille et date de la référence avec laquelle la marque a été mesurée. |
| `levelAlgo`, `model` | Toujours `lvl2`, et modèle de la forme (`M0`, `Ms`, `Mb` ou `Msb`), ou `Mc` pour une courbe complète. |
| `a`, `s`, `b`, `n` | Point de départ : niveau (médiane des niveaux), échelle et pente (médianes des formes), et nombre de niveaux retenus. |
| `date` | Date de la dernière mise à jour. |
| `levels`, `shapes` | Historique : 10 niveaux au plus (`date`, `delta`) et 5 formes au plus (`date`, `s`, `b`). |
| `curve`, `curveDate`, `curveCalc`, `curveMaxNs`, `curveSrc` | Entrée `Mc` seulement : courbe complète de la tête, une valeur par cylindre, mesurée par une [mesure complète de cette disquette](Précompensation-et-calibration#la-mesure-complète-de-cette-disquette), sa date, son calcul de calibration (`12.8.2`), sa borne (470 ns, ou precompMaxNs réglée sous 400) et son origine (`complete`). Les niveaux mesurés ensuite s'ajoutent à `levels`. Champs absents d'une entrée sans courbe. |

Une entrée ne sert de point de départ qu'avec la référence en place, même date et même famille. Après une nouvelle calibration complète, la marque est proposée « à remesurer (référence du lecteur changée) » et mesurée de nouveau. Une entrée illisible est ignorée au chargement, avec une ligne du journal. « Effacer les calibrations » efface toute la mémoire par marque ; « Réinitialiser » la garde. Une version 12.7 l'ignore, et l'efface à son prochain enregistrement. La version 12.8.1 ne change ni ces entrées ni leurs courbes complètes : le facteur du lecteur s'applique à la courbe d'une marque au moment de l'écriture. Une courbe complète dont `curveCalc` n'est pas le calcul actuel ne sert pas de point de départ : celles du calcul 12.6, mesurées avant la 12.8.2, sont à remesurer.

### Facteurs mesurés `driveFactors`

Chaque [mesure sur l'image](Précompensation-et-calibration#la-mesure-sur-limage-à-écrire) ajoute un enregistrement par tête mesurée. L'application garde, du plus récent au plus ancien, au plus 5 enregistrements par lecteur, famille, tête, marque et version de mesure, ceux d'état `mesure` d'abord, au plus 20 d'un autre calcul, et 80 en tout ; à ce dernier plafond, les 3 derniers enregistrements d'état `mesure` de chaque lecteur, famille, tête et marque du calcul actuel passent avant les autres. Le [facteur du lecteur](Précompensation-et-calibration#le-facteur-du-lecteur) pour une marque est la médiane des 3 derniers enregistrements d'état `mesure` de même `drive`, `family`, `head` et `brand` (casse et espaces des bords ignorés), de `contentCalc` et de `calc` actuels ; sans enregistrement de la marque, il vaut 1, jamais celui d'une autre marque.

| Champ | Contenu |
|---|---|
| `model`, `drive`, `family`, `head` | `contenu`, lettre du lecteur, famille (`std` ou `long`) et tête (0 ou 1). |
| `date`, `image` | Date de la mesure et nom du fichier image mesuré. |
| `k`, `kVertex`, `bound`, `flat` | Facteur mesuré, ramené de 0 à 2 (de 0 à 1 avant la 12.9) pour les états `mesure`, `haute` et `basse`, sinon optimum brut ; optimum brut de l'ajustement, `null` sans optimum ; borne dépassée (`high` au-delà de 2, `low` sous 0, sinon vide) ; marge plate (`true`). |
| `seK`, `b1`, `b2`, `gain`, `s` | Erreur-type du facteur ; coefficients de l'ajustement et gain de marge par rapport à k = 1 (ns) des versions 12.8.1 et 12.8.2, `null` depuis la 12.9 ; écart-type résiduel (ns). |
| `nCyl`, `nObs`, `nExcl` | Cylindres et pistes retenus par l'ajustement, pistes écartées de cette tête. |
| `levels` | Niveaux du plan, par exemple `[1, 0.6, 0.25]`. |
| `f` | Facteur appliqué à l'écriture qui a suivi la mesure. Le champ `dk` des enregistrements antérieurs à la 12.10 n'est plus lu ni écrit. |
| `values`, `spec` | Courbe écrite, une valeur par cylindre, et profil `--precomp` correspondant. |
| `refKey`, `refDate` | Courbe du lecteur utilisée (`std_h0`, ou `std` pour la courbe commune) et sa date. |
| `brand`, `etat` | Depuis la 12.9 : marque de la disquette, vide pour « (non précisée) » ; état de la tête, `mesure` (facteur déterminé, seul retenu pour le facteur du lecteur), `plate` (marge trop plate pour situer l'optimum), `peu` (facteur trop incertain), `haute` ou `basse` (optimum au-delà de 2 ou sous 0). |
| `q`, `tQ`, `chi2Ddl`, `nPass`, `zones` | Depuis la 12.9 : courbure commune de la marge (par ns) et son rapport à son erreur-type, dispersion des optimums par zone (χ² par degré de liberté), nombre de passes (3, ou 4 avec la quatrième), facteur de chaque zone de 5 cylindres (`z`, `k`). |
| `method`, `kAsym`, `seKAsym`, `sRelAsym`, `kMarge`, `etatMarge` | Depuis la 12.11 : méthode qui a donné `k` (`asym` pour l'asymétrie, `marge`), facteur par l'asymétrie, son erreur-type et la pente relative de l'asymétrie relue, puis facteur et état donnés par la marge. Pour `method` `asym`, `k` est admis jusqu'à 4. Dès qu'un enregistrement `asym` existe pour un lecteur, une famille, une tête et une marque, ceux de la marge sont écartés du facteur du lecteur. |
| `calc`, `contentCalc`, `version` | Calcul de calibration (`12.10`), version de la mesure (`12.11`) et version de l'application. |

Les nombres sont écrits en culture invariante, avec le point décimal, comme les courbes. Un enregistrement sans `drive` ou `family`, avec `head` autre que 0 ou 1, ou, sans état ou d'état `mesure`, `haute` ou `basse`, avec `k` illisible ou hors de 0 à 2, est ignoré au chargement, avec une ligne du journal. Un enregistrement d'un autre calcul de calibration ou d'une autre version de mesure reste dans le fichier, sans servir. C'est le cas des mesures faites avant la 12.9, de version de mesure `12.8.1`, et de celles faites avec la 12.9, de calcul `12.9`. Tant qu'un lecteur n'a, pour une famille et une tête, que de tels enregistrements, chaque démarrage le rappelle : `Facteurs de précompensation mesurés sur l'image : … mesure(s) du lecteur …, faite(s) avec un autre calcul de calibration, ne sont plus appliquées. …`, et pour ceux d'avant la 12.9 : `Facteurs mesurés sur l'image avant la 12.9 : le calcul a changé (marque, courbure en ns, facteur au-delà de 1), ils ne sont plus appliqués. …`. « Effacer les calibrations » efface tous les enregistrements ; « Réinitialiser » les garde.

**Version 12.8 qui relit le fichier.** Elle ignore `contentCalc`, `contentKMid`, `contentKLow` et `driveFactors`, et remet la liste « Mesure : » à « rapide ». Ces clés disparaissent à son premier enregistrement : les facteurs mesurés sont alors perdus. Une 12.8.1 réinstallée refait la migration de la liste.

**Version 12.8.1 qui relit le fichier.** Elle met de côté les courbes double densité et long track du calcul `12.8.2`, comme celles d'un autre calcul, et n'applique pas les facteurs mesurés par la 12.8.2. Sa case « Pré-effacer chaque piste » reprend `preErase`, avec le pré-effacement en continu. De retour en 12.8.2, une case décochée entre-temps est recochée une nouvelle fois, avec la même ligne du journal, et les facteurs mesurés par la 12.8.1 ne servent pas.

### Courbes par lecteur `driveCurves`

Depuis la 12.10, chaque courbe est rangée sous le lecteur qui l'a mesurée (voir [Courbes par lecteur](Précompensation-et-calibration#courbes-par-lecteur)). Le bloc `write.driveCurves` les contient toutes, de tous les lecteurs, sous une clé « lecteur|clé », et chaque courbe garde les champs décrits dans « Champs d'une courbe » ci-dessus. Par exemple, avec une courbe commune du lecteur A, une courbe par tête du lecteur 0 et une courbe croisée du lecteur A pour le lecteur 0 (mise en forme simplifiée ; l'ordre des clés peut varier) :

```json
"driveCurves": {
    "0|std_h0": { "family": "…", "head": 0, "drive": "0", "target": "", … },
    "0|std_h1": { "family": "…", "head": 1, "drive": "0", "target": "", … },
    "A>0|std_h0": { "family": "…", "head": 0, "drive": "A", "target": "0", … },
    "A>0|std_h1": { "family": "…", "head": 1, "drive": "A", "target": "0", … },
    "A|std": { "family": "…", "head": null, "drive": "A", "target": "", … }
},
"targetDrive": {
    "A": "0"
}
```

- **Clé ordinaire** : le lecteur, `A`, `B` ou `0` à `3`, ou depuis la 12.11 le nom d'un lecteur enregistré, puis la clé de la courbe, `std`, `long`, `hd`, `std_h0`… comme dans `precompCurves`.
- **Clé croisée** : « source>cible », puis la clé de la courbe. `A>0|std_h0` est la courbe croisée de la tête 0, en standard, pour les écritures du lecteur A destinées au lecteur 0 ; elle porte `drive` = `A` et `target` = `0`.
- **Au chargement**, une courbe ordinaire sans `drive` reçoit le lecteur de sa clé, et une courbe croisée sans `drive` ni `target` reçoit la source et la cible de la sienne ; un champ présent est gardé. Une courbe d'un autre calcul est mise de côté sous sa clé (voir « Calibrations d'un autre calcul » ci-dessous).
- **Bloc `precompCurves`.** Il reste écrit, mais ne contient plus que les courbes du lecteur qui écrit au moment de l'enregistrement : c'est ce qu'une 12.9 relit.

**Configuration d'une version antérieure.** Sans bloc `driveCurves`, chaque courbe de `precompCurves` est rangée sous le lecteur de son champ `drive`, ou sous `global.drive` si ce champ est vide, et le journal le dit : `Configuration d'une version antérieure : … courbe(s) de calibration rangée(s) par lecteur (…).` Une 12.9 n'avait qu'une courbe par famille : si vous aviez calibré deux lecteurs, seule la dernière courbe de chaque famille existe, et l'autre lecteur est à recalibrer.

**Version 12.9 qui relit le fichier.** Elle lit `precompCurves`, donc les seules courbes du lecteur qui écrivait au dernier enregistrement, et ignore `driveCurves` et `targetDrive`. Ces blocs disparaissent à son premier enregistrement : les courbes des autres lecteurs, les courbes croisées et le choix du lecteur cible sont alors perdus. Sa correction « lecteur cible » y vaut 0, le bloc `targetCorrection` n'existant plus.

### Lecteur cible `targetDrive`

Une entrée par lecteur qui écrit : la lettre du lecteur source, puis celle du lecteur cible choisi pour lui dans la liste « Lecteur cible : » de l'onglet « Écriture » (voir [Écrire pour un lecteur cible](Écriture#écrire-pour-un-lecteur-cible)). Un lecteur sans entrée écrit pour lui-même, « (même lecteur) ». Depuis la 12.11, source et cible peuvent être des lecteurs nommés. Une entrée illisible, dont la cible est la source elle-même, ou qui nomme un lecteur inconnu, est ignorée au chargement, avec une ligne du journal : `Configuration : … lecteur(s) cible illisible(s) ou inconnu(s), ignoré(s).` « Réinitialiser » et « Effacer les calibrations » gardent ce bloc.

**`targetCorrection`, jusqu'à la 12.9.** Ce bloc gardait la correction « lecteur cible » réglée à la main en 12.8.1 et 12.9, retirée depuis la 12.10. La 12.10 ne le lit ni ne l'écrit : il disparaît au premier enregistrement, et sa valeur n'est convertie en rien. Pour écrire une disquette destinée à un autre lecteur, faites une calibration croisée (voir [Calibration croisée pour un lecteur cible](Précompensation-et-calibration#calibration-croisée-pour-un-lecteur-cible)).

### Lecteurs `drives`

Depuis la 12.11, les lecteurs que vous nommez dans la fenêtre « Lecteurs » sont enregistrés dans le bloc `drives`, au premier niveau du fichier. Tant que vous n'enregistrez aucun lecteur, ce bloc n'est pas écrit et une 12.10 relit le fichier comme le sien : elle ignore les clés propres à la 12.11, comme `write.precompMaxAuto` ou `write.zoneFix`, et lit absente, comme `false`, la clé `global.detectNone`, qui n'est plus écrite. Par exemple, avec deux lecteurs sur la connexion `A` (noms et dates fictifs ; mise en forme simplifiée) :

```json
"drives": {
    "list": [
        { "id": "L…", "name": "Lecteur bureau", "conn": "A", "created": "2026-01-01 10:00:00", "from": "A", "at": "2026-01-01 10:00:00" },
        { "id": "L…", "name": "Lecteur atelier", "conn": "A", "created": "2026-01-01 10:05:00", "from": "", "at": "" }
    ],
    "last": { "A": "Lecteur atelier" }
}
```

| Champ | Contenu |
|---|---|
| `list` | Une fiche par lecteur, dans l'ordre de la liste : `id` (identifiant), `name` (nom, 24 caractères au plus), `conn` (connexion `A`, `B` ou `0` à `3` ; vide si elle est à préciser), `created` (date d'enregistrement), `from` et `at` (connexion dont il a repris les calibrations sans nom, et quand ; vides sinon). |
| `last` | Dernier lecteur nommé choisi comme lecteur qui écrit pour chaque connexion : l'application le reprend au démarrage. Sans entrée pour une connexion, il prend le premier lecteur enregistré sur elle ; le lecteur sans nom de la connexion seulement si aucun n'y est enregistré. |

Le nom d'un lecteur est son identité : il range ses courbes sous la clé « nom|clé » de `driveCurves` (« source>cible|clé » pour une courbe croisée), et ses niveaux, sa mémoire par marque, ses facteurs mesurés, son lecteur cible et ses recalages. Au chargement, une fiche au nom refusé ou en double est ignorée et comptée, et une connexion inconnue laisse la fiche sans connexion : ses courbes ne servent alors à aucun lecteur, et la carte « Lecteurs » de l'Accueil le signale jusqu'à ce que vous lui redonniez une connexion.

**Copie de secours.** Après chaque enregistrement réussi qui change vos lecteurs, l'application écrit aussi `GreaseweazleGUI.json.lecteurs` : noms, connexions et lecteurs cibles. Si le fichier de configuration ne contient plus de bloc `drives`, parce qu'une version antérieure l'a enregistré ou qu'une copie plus ancienne a été remise à sa place, vos lecteurs sont relus dans cette copie, et le journal le dit : `Lecteurs relus dans la copie de secours (…) : le fichier de configuration ne les contenait pas (…). …` La première écriture, calibration, mesure ou restauration vous demande alors de confirmer le lecteur branché. Ce fichier n'est jamais supprimé, et son nom ne finit pas par `.bak` : ni la rotation des copies, ni « Revenir à une calibration précédente… » ne le touchent.

**Copies avant un geste.** Avant de nommer, de renommer ou de supprimer un lecteur qui a des calibrations, ou d'annuler un recalage, l'application copie la configuration dans `GreaseweazleGUI.json.lecteurs-<AAAAMMJJ-HHMMSS>.bak` : `Configuration sauvegardée avant la modification des lecteurs : ….` Les 5 plus récentes sont gardées. Si la copie échoue, le geste est annulé et rien n'est changé.

**Version 12.10 qui relit le fichier.** Elle ignore le bloc `drives` et le perd si elle enregistre. Elle garde les calibrations des lecteurs nommés sans les employer (son bouton « Effacer les calibrations » les efface aussi) : sur une connexion dont vous avez nommé le lecteur, elle écrit avec le profil d'origine ou propose de calibrer, et elle oublie les lecteurs cibles choisis pour ces lecteurs. Pour qu'une 12.10 retrouve les calibrations d'un lecteur, retirez d'abord son nom (« Supprimer… », puis « Retirer seulement le nom », proposé quand sa connexion n'a pas déjà des calibrations sans nom). De retour en 12.11, vos lecteurs sont retrouvés grâce à la copie de secours, avec leurs lecteurs cibles, et avec leurs calibrations si la 12.10 ne les a pas effacées.

### Recalages `targetRecal` et mémoire `lastTargetWrite`

Depuis la 12.11, deux blocs de la section `write` servent au [recalage de la courbe croisée](Précompensation-et-calibration#recaler-la-courbe-croisée-sur-une-relecture-par-le-lecteur-cible). Ils ne sont écrits que quand ils ont une entrée ; une version antérieure les ignore.

**Depuis la 12.12**, la règle de la courbe écrite pour un lecteur cible change, et les blocs aussi : `targetRecal2`, qui porte en plus un champ `rule`, et `lastTargetWrite2`, construits comme les blocs ci-dessous, avec une seule entrée de recalage par tête. Sans eux, au premier démarrage, `targetRecal` est converti à la nouvelle règle : chaque écriture relue est décalée d'après le facteur k de sa disquette, et une écriture dont le k reste inconnu, ou dont les courbes manquent, est oubliée, jamais gardée non convertie ; le journal donne le nombre d'écritures converties et oubliées. `lastTargetWrite` est relu, mais sa mémoire n'apprend plus : sa relecture dit « écriture faite avec la règle d'une version précédente ». `targetRecal` est réécrit tel qu'il a été lu, pour qu'une version précédente retrouve ses recalages ; `targetRecal2` est alors écrit même vide. Depuis la 12.13, renommer un lecteur renomme aussi ses entrées de l'ancien bloc ; jusqu'à la 12.12, elles restaient sous l'ancien nom, et une version précédente relancée ne retrouvait plus ces recalages.

| Bloc | Contenu |
|---|---|
| `targetRecal` | Une entrée par courbe croisée et tête physique, clé « source>cible\|famille_hN » : `ns` (recalage, une décimale), `n` (écritures relues retenues, 5 au plus), `xDate` et `xKey` (date et clé de la courbe croisée qui l'a appris), `calc`, `at` (dernière relecture), et `items`, une ligne par écriture relue : `writeId`, `date`, `est` (estimation en ns), `pistes`, `nr` (relectures de cette écriture), `read`. |
| `lastTargetWrite` | La dernière écriture pour chaque lecteur cible, clé « source>cible » : `id`, `date`, `at`, `image` (nom du fichier, sans chemin), `prot` (depuis la 12.13 : pistes protégées contre la copie de l'image IPF écrite, « cylindre.tête », triées, que la mesure de qualité par le lecteur cible ne juge pas ; liste vide hors IPF ; une valeur mal formée est écartée au chargement ; une version antérieure ignore ce champ), `fam`, `slow`, `tracks`, `heads`, `verdict` (jugement de l'asymétrie au contrôle), `calc`, et par tête `h` : `phys`, `w` (courbe écrite), `o` et `oRecal` (recalage appliqué), `xDate`, `xKey`, `k`, `kSrc` (origine du facteur : `mesure`, `lecteur`, `defaut`, ou depuis la 12.13 `tete`, facteur repris de l'autre tête mesurée sur la disquette), `kMeasured`, `kLearn` (l'écriture peut apprendre le recalage), `zones` (cylindres corrigés par zone). Depuis la 12.14, `mix` : pistes de l'image IPF écrites avec une précompensation adaptée à leur longueur, « cylindre.tête », triées, que la relecture par le lecteur cible ne compte pas dans l'estimation du recalage ; liste vide sans elles ; une version antérieure ignore ce champ. |

Au chargement, le recalage est recalculé avec la règle actuelle à partir de ses `items`. Une entrée illisible est ignorée, avec une ligne du journal : `Configuration : … recalage(s) de courbe croisée et … mémoire(s) d'écriture pour un lecteur cible illisibles, ignorés.` « Effacer les calibrations » efface les deux blocs ; « Annuler le recalage… », dans la page ou la fenêtre « Lecteurs », retire le recalage d'une courbe croisée ; « Réinitialiser » les garde.

### Calibrations d'un autre calcul

Chaque courbe enregistre la version du calcul de calibration qui l'a produite (`calc`) : motif de test, mesure du décalage des pics, ajustement et vérification. Ce numéro, `12.10` actuellement, ne change que lorsque ce calcul change, pas à chaque version de l'application. Chaque calibration complète le rappelle dans son journal, juste après les valeurs de la courbe : `Courbe obtenue avec le calcul de calibration v12.10.` Le calcul 12.10 corrige à la vérification l'erreur de modèle aux forts besoins et mesure le long track à des niveaux proportionnés à la famille : les courbes double densité et long track des calculs précédents, 12.9 compris, sont donc mises de côté (voir [Calibrations d'un autre calcul](Précompensation-et-calibration#calibrations-dun-autre-calcul)).

La famille haute densité a son propre calcul, `12.7` actuellement, et son journal dit `v12.7`. Une courbe est reconnue comme haute densité à son motif, d'au moins 150 000 cellules (`bits`). Un changement de l'un des deux calculs ne met de côté que les courbes qui en relèvent.

Une courbe sans `calc` relève du calcul de la version qui l'a produite (`version`), car il changeait jusque-là avec chaque version. Une courbe de la première version 12.3 publiée relève donc du calcul 12.3, une courbe de la 12.2 ou d'avant d'un autre calcul, et une courbe sans `version` d'un calcul « antérieur à 12.1 ».

Au chargement de la configuration :

1. Une courbe est reprise si son calcul est le calcul actuel de sa famille, `12.10`, ou `12.7` pour une courbe haute densité, quelle que soit la version qui l'a faite. Elle l'est aussi si son `keptFor` vaut ce calcul. `calibVersion` et `calibAlgo` n'interviennent pas.
2. Une courbe d'un autre calcul est mise de côté, avec son profil de famille (`precompStd` ou `precompLong`, pour une courbe commune) et ses niveaux de calibration rapide. Le profil de famille reprend sa valeur d'origine. Sauf avec le profil « Manuel », `precomp` et `precomp1` reprennent le profil standard, d'origine sauf si la courbe commune standard est reprise.
3. La configuration est copiée, avant tout enregistrement, dans `GreaseweazleGUI.json.calib-v<calcul>-avant-v<calcul actuel>.bak`, par exemple `GreaseweazleGUI.json.calib-v12.9-avant-v12.10.bak`. `<calcul>` est celui des courbes mises de côté quand il est unique et connu. Sinon, c'est la valeur de `calibVersion`, ou `ancienne` dans une configuration sans `calibVersion` (version 12.0). La copie n'est faite que si le fichier n'existe pas encore ; le journal l'annonce par `Configuration sauvegardée avant le choix sur les anciennes calibrations : ...`.
4. Le journal liste les courbes mises de côté, en tête du journal : `Calibrations faites avec un autre calcul de calibration que le calcul actuel (v12.10) : ... Elles sont mises de côté jusqu'à votre choix.`
5. Un profil de famille calibré sans aucune courbe, laissé par une version antérieure à 12.1, reprend sa valeur d'origine : `Profil de famille calibré sans courbe (version antérieure à 12.1) : profil d'origine rétabli.`

La fenêtre « Calibrations d'un autre calcul » s'ouvre ensuite au démarrage. Ses boutons sont décrits dans [Précompensation et calibration](Précompensation-et-calibration). Leur effet sur le fichier :

| Réponse | Effet sur la configuration |
|---|---|
| « Recalibrer (conseillé) » | Courbes, profils de famille et niveaux mis de côté sont abandonnés ; les champs `--precomp` restent tels que le chargement les a remis. La configuration est enregistrée sans eux. Les courbes du calcul actuel, reprises au chargement, restent : courbes haute densité du calcul 12.7, courbes déjà refaites avec le calcul actuel, courbes croisées. Le journal nomme les unes et les autres : `Calibrations d'un autre calcul abandonnées : …. Ces courbes sont retirées et leurs profils reviennent aux valeurs d'origine ; recalibrez chaque lecteur concerné depuis la carte « Calibrer le lecteur » de l'Accueil (…).`, puis, s'il en reste, `Calibrations du calcul actuel gardées : ….` Ensuite, avec le profil Auto et « Test standard » ou « Test fin », les écritures « Rapide » et « Soignée » de la page « Écrire » calibrent d'abord le lecteur, et « ÉCRIRE LA DISQUETTE » écrit avec le profil d'origine, sans calibrer ; avec « Test rapide », l'écriture d'une image calibrable en double densité est refusée sans nouvelle calibration complète du lecteur ; une restauration secteur par secteur en double densité calibre d'abord chaque tête en test fin. Voir [Effacer les calibrations](Précompensation-et-calibration#effacer-les-calibrations). |
| « Conserver ces courbes » | Courbes, profils et niveaux sont rétablis, et chaque courbe reçoit `keptFor` = calcul actuel : elle sera reprise sans question tant que le calcul reste le même. Rien n'est recalculé : chaque courbe garde son `converged` et la borne de son calcul (`maxNs` absent : 300 ns). Sauf profil « Manuel », les champs `--precomp` reprennent leurs valeurs enregistrées, puis sont recalculés pour l'image choisie dans l'onglet « Écriture ». La configuration est enregistrée. |
| « Fermer », croix ou Échap | Décision remise au prochain démarrage. Les courbes restent dans la configuration, sans servir : d'ici là, les écritures se comportent comme après « Recalibrer (conseillé) ». Une nouvelle courbe remplace la courbe en attente de même nature, et « Effacer les calibrations » efface aussi les courbes en attente. |

**Configuration de la première version 12.3 publiée.** Cette version abandonnait les courbes de la 12.2 après avoir copié la configuration dans `GreaseweazleGUI.json.calib-v12.2.bak`. Si la configuration ne contient aucune courbe, porte `calibVersion` à `12.3` sans `calibCalc`, et que cette copie existe, ses courbes et profils de famille sont relus et proposés dans la même fenêtre. Le journal l'annonce par `Courbes de la version 12.2 relues dans la copie faite par la première version 12.3 : ...`. Aucune nouvelle copie n'est faite, et la fenêtre cite `GreaseweazleGUI.json.calib-v12.2.bak`. Si vous fermez la fenêtre sans choisir, les courbes 12.2 sont enregistrées dans la configuration : au démarrage suivant, elles sont traitées comme celles d'une configuration 12.2, avec la copie `GreaseweazleGUI.json.calib-v12.2-avant-v12.10.bak`. Si vous aviez déjà recalibré avec la première version 12.3, la configuration contient des courbes du calcul 12.3 : elles sont proposées comme toute courbe de ce calcul, et la copie n'est pas relue.

En dehors de ce cas, les copies `.bak` ne sont jamais relues.
