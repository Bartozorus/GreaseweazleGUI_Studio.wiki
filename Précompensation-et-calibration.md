# Précompensation et calibration

## Principe

À la lecture d'une disquette MFM, une transition magnétique est repoussée par sa voisine la plus proche : un intervalle court encadré par deux longs est lu trop long, un intervalle de trois cellules encadré par deux courts est lu trop court. C'est le décalage de pic. La précompensation, `--precomp` de `gw write`, décale à l'écriture les transitions concernées pour compenser. Le besoin croît vers les cylindres intérieurs, où la densité linéaire des bits est la plus forte.

Un profil s'écrit `cylindre=nanosecondes`, avec des entrées séparées par `:`. Chaque entrée vaut pour son cylindre et les suivants : `0=70:40=100:65=140` applique 70 ns aux cylindres 0 à 39, 100 ns de 40 à 64, puis 140 ns. gw n'applique la précompensation qu'aux images à bits ou à secteurs, jamais aux flux SCP ou RAW. Dans une même commande, la valeur est commune aux deux faces : pour une valeur par tête, voir [Écriture lente](Écriture-lente).

## Calibration automatique

La ligne « Calibration précomp » de l'onglet Écriture détermine le profil adapté au lecteur d'écriture, sans réglage manuel.

1. Choisir l'image à écrire. Ses pistes servent de motif de test et son nombre de cylindres est lu dans le fichier : taille d'un ADF, enregistrements d'un IPF, en-tête d'un HFE, 80 à défaut. Il faut une image à bits ou à secteurs.
2. Choisir le test :
   - **standard** : un cylindre sur dix plus le dernier, quelques minutes ;
   - **fin** : tous les cylindres, un quart d'heure environ.
3. Insérer une disquette vierge ou sans valeur, cliquer « Calibrer » et confirmer. Les cylindres de test, deux faces, sont écrasés à chaque passe.

Déroulement :

- **Passes de mesure.** Trois passes écrivent les cylindres de test avec une précompensation unique de 0, 100 puis 200 ns, et les relisent en flux sur trois tours. L'analyse mesure le décalage de pic résiduel, signé : positif, la précompensation est insuffisante ; négatif, excessive ; nul, idéale.
- **Droite par cylindre.** Le décalage étant linéaire en la précompensation écrite, une droite par cylindre testé donne la valeur qui l'annule, avec son incertitude.
- **Courbe.** Une courbe croissante vers l'intérieur est ajustée sur ces valeurs, pondérées par leur incertitude. Trois formes sont essayées : linéaire en cylindre, en 1/rayon et en 1/rayon². Si aucune n'explique les mesures, par exemple un lecteur au comportement en coude, les mesures lissées sont interpolées de façon monotone. La courbe est évaluée pour chaque cylindre de l'image : une valeur entière en nanosecondes par cylindre, y compris entre les cylindres testés.
- **Vérification.** Une passe écrit le profil obtenu et mesure le résidu. Aux cylindres hors tolérance, 4 ns, la courbe est corrigée localement, puis une dernière passe vérifie.

La calibration compte quatre à cinq passes. Une barre de progression globale affiche la passe en cours, la phase et le temps restant estimé.

Le profil obtenu remplace celui de la famille de l'image, standard 2 µs ou long track 1,89 µs. Il est enregistré dans la configuration, et le profil Auto l'applique ensuite à toute image de la même famille. Si la case « Écriture lente » est cochée, la calibration enregistre à la place une courbe par tête et laisse le profil commun inchangé ; cette case est conservée d'une session à l'autre, voir [Écriture lente](Écriture-lente). Le bouton Arrêter interrompt la calibration sans modifier le profil.

## Fenêtre « Courbe »

Le bouton « Courbe » affiche la courbe de la famille de l'image courante. Elle s'ouvre aussi en fin de calibration. On y trouve :

- les mesures par cylindre testé, avec leur incertitude ;
- la courbe retenue, une valeur par cylindre ;
- le profil `--precomp` correspondant ;
- le tableau des valeurs par cylindre, copiable.

## Limites

- **Anomalie d'un seul cylindre.** En test standard, une anomalie située sur un cylindre non testé passe inaperçue. Sur un cylindre testé, elle est mesurée, mais sa correction est interpolée sur les cylindres voisins non testés. Seul le test fin mesure chaque cylindre. Dans les deux cas, la courbe reste croissante : une anomalie ponctuelle est lissée sur ses voisins, pas reproduite telle quelle.
- **Format.** La mesure est calibrée pour le MFM double densité.
- **Lisibilité.** Une disquette illisible sur les cylindres de test ne donne aucune mesure exploitable ; le profil reste alors inchangé.
